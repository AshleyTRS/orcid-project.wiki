# Database Architecture Overview

The system employs MongoDB Atlas as a cloud-hosted NoSQL database for persistent storage. All harvested data is stored remotely, and apart from optional backups and reports no application data is written to the local filesystem. This architectural choice ensures environment independence, supports pause-and-resume execution, and facilitates scalability.

MongoDB was selected due to its document-oriented data model, which aligns naturally with the JSON responses returned by the ORCID Public API and the OpenAlex API. Since ORCID and OpenAlex data are inherently hierarchical and semi-structured, a document-based database allows for flexible schema representation without requiring rigid relational modeling.

The database serves as the persistent backbone of the pipeline, storing researcher profiles, scholarly works, query partition state, the enrichment queue, and OpenAlex metadata. It is also the only channel through which the pipeline stages and the web application exchange data.

---

# Data Modeling Strategy

The database design follows a reference-based document model. Rather than embedding scholarly works directly within researcher documents, the system maintains separate collections for researchers and works. This design prevents excessive document growth, avoids MongoDB's document size limitations, and improves scalability when researchers have numerous publications.

Relationships between researchers and works are established logically via the ORCID iD, which functions as a stable global identifier. Relationships between works and OpenAlex metadata are established via the DOI. Although MongoDB does not enforce foreign key constraints, referential consistency is maintained through indexed fields and controlled insertion logic.

The system follows an insert-then-derive persistence model. The harvesting and enrichment stages insert documents and update only their own processing state (the `harvested` flag of researchers, the `status` of partitions and queued DOIs). The schema migrations then add derived fields to `works` and `orcids` in bulk. No stage deletes documents. Duplicate prevention is enforced at the database level through unique indexes.

---

# Collections Overview

The database contains five collections. Document counts were measured on 17 October 2026.

| Collection | Documents | Content |
| --- | --- | --- |
| `orcids` | 5,386 | Researcher profiles: names, affiliations, harvest state, counts, UAEH flag |
| `works` | 34,662 | One document per ORCID work entry, extended by the migrations |
| `works_metadata` | 12,632 | OpenAlex metadata, one document per DOI and source |
| `metadata_queue` | 13,473 | DOIs pending or processed for enrichment |
| `partitions` | 26 | State of the partitioned ORCID search queries |

```mermaid
erDiagram

    PARTITIONS ||--o{ ORCIDS : "discovers"
    ORCIDS ||--o{ WORKS : "owns (orcid_id)"
    ORCIDS }o--o{ WORKS : "is linked contributor of"
    WORKS }o--o| WORKS_METADATA : "matched by doi"
    METADATA_QUEUE ||--o| WORKS_METADATA : "produces"

    ORCIDS {
        string orcid_id PK
        string given_names
        string family_names
        array institution_names
        date discovered_at
        boolean harvested
        boolean uaeh_affiliated
        int works_count
        int unique_works_count
    }

    WORKS {
        string orcid_id FK
        int put_code
        string title
        int publication_year
        string doi
        string work_key
        string orcid_group
        boolean uaeh_work
        date harvested_at
    }

    WORKS_METADATA {
        string doi PK
        string source
        string openalex_id
        object open_access
        date harvested_at
    }

    METADATA_QUEUE {
        string doi
        string source
        string status
        int attempts
    }

    PARTITIONS {
        string base_query
        string prefix
        int depth
        string status
    }
```

The diagram shows how the collections refer to each other. Each search partition yields researcher profiles. A profile owns the work records harvested from its ORCID record and is linked, through `contributors.orcid_id`, to work records on other researchers' ORCID records. A work record with a DOI matches at most one OpenAlex document, which the enrichment queue produced.

## The `orcids` Collection

The `orcids` collection stores researcher profiles retrieved from the ORCID expanded-search endpoint. Not all fields returned by the API are persisted; instead, a curated subset of relevant attributes is stored to reduce redundancy and control storage size.

Each document represents a single researcher and contains identifying metadata necessary for subsequent work retrieval. The collection also maintains a `harvested` boolean flag that indicates whether the researcher's scholarly works have already been processed. This flag enables resumable harvesting without reprocessing completed profiles.

An example document is shown below:

```json
{
  "orcid_id": "0009-0004-3286-0993",
  "given_names": "Ashley",
  "family_names": "Torres Perez",
  "credit_name": null,
  "other_names": [],
  "emails": [],
  "institution_names": [
    "Universidad Autónoma del Estado de Hidalgo"
  ],
  "uaeh_affiliated": true,
  "discovered_at": "2026-02-05T02:33:23.061Z",
  "harvested": true,
  "works_harvested_at": "2026-03-06T21:42:03.592Z",
  "works_count": 1,
  "unique_works_count": 1
}
```

The fields are written at different stages:

- `discovered_at`, `harvested: false` and `uaeh_affiliated` are written when the profile is discovered. The affiliation flag is recomputed by the `flag_affiliation` migration.
- `harvested: true`, `works_harvested_at` and `works_count` are written when the researcher's works are harvested. `works_count` is the number of stored work records, duplicates included.
- `unique_works_count` is the number of distinct works associated with the researcher. It is computed at the end of each works harvest and by the `add_work_key` migration, and it is the figure that the web application displays and sorts by.

E-mail addresses are stored as returned by the API but are never read by the analytics or returned by the web application.

---

## The `works` Collection

The `works` collection stores scholarly contributions associated with ORCID profiles. Each document corresponds to a single ORCID work entry, identified by the pair (`orcid_id`, `put_code`), and is linked to the researcher who owns the record via the `orcid_id` field.

A publication can therefore be stored several times: once on the record of every co-author who has an ORCID iD, and often several times on one record, because ORCID keeps one entry per source that imported it. The `work_key` field identifies all records of the same publication. This is explained in [Work Identity and Affiliation](https://github.com/AshleyTRS/orcid-project/wiki/Work-Identity-and-Affiliation).

The system stores structured metadata extracted from the ORCID work endpoint rather than persisting the full API response. This design ensures clarity, queryability, and reduced storage overhead.

An example document, after harvesting, enrichment and the migrations, is shown below. The contributor list and the arrays `topics`, `keywords` and `concepts` are abbreviated to their first entry.

```json
{
  "orcid_id": "0009-0004-3286-0993",
  "put_code": 203941193,
  "title": "Design of a recursive algorithm for DFA implementation: computational complexity analysis",
  "journal_title": "International Journal of Combinatorial Optimization Problems and Informatics",
  "publication_year": 2026,
  "type": "journal-article",
  "external_ids": [
    {
      "type": "doi",
      "value": "10.61467/2007.1558.2026.v17i1.1172",
      "relationship": "self"
    }
  ],
  "contributors": [
    {
      "credit_name": "Ashley Torres-Pérez",
      "normalized_name": "ashley torres perez",
      "tokens": ["ashley", "torres", "perez"],
      "orcid_id": "0009-0004-3286-0993",
      "role": "author",
      "sequence": null
    }
  ],
  "visibility": "public",
  "harvested_at": "2026-03-06T21:42:03.426Z",
  "orcid_group": "0009-0004-3286-0993:203941193",
  "doi": "10.61467/2007.1558.2026.v17i1.1172",
  "work_key": "doi:10.61467/2007.1558.2026.v17i1.1172",
  "topics": [
    {
      "id": "https://openalex.org/T12002",
      "display_name": "Computability, Logic, AI Algorithms",
      "subfield": { "display_name": "Computational Theory and Mathematics" },
      "field": { "display_name": "Computer Science" },
      "domain": { "display_name": "Physical Sciences" }
    }
  ],
  "keywords": [
    {
      "id": "https://openalex.org/keywords/computational-complexity-theory",
      "display_name": "Computational complexity theory"
    }
  ],
  "concepts": [
    {
      "id": "https://openalex.org/C179799912",
      "display_name": "Computational complexity theory",
      "level": 2
    }
  ],
  "is_oa": true,
  "oa_url": "https://ijcopi.org/ojs/article/download/1172/505",
  "institutions": [{ "name": "Universidad Autónoma del Estado de Hidalgo" }],
  "uaeh_work": true,
  "author_count": 3
}
```

The two co-authors of this work also hold ORCID iDs, and `link_contributors` matched their credited names to their stored profiles. The same publication is therefore expected on their records too, under the same `work_key`.

The `put_code` uniquely identifies a work within a specific ORCID profile. The `harvested_at` timestamp records when the work was retrieved. Contributor information is normalized to facilitate querying and linking.

The fields beyond those returned by ORCID are added as follows:

| Field | Added by | Description |
| --- | --- | --- |
| `orcid_group` | harvester and `add_orcid_groups` | ORCID's group of the owner's entries that share an identifier: the owner's ORCID iD and the group's smallest `put_code` |
| `external_ids[].relationship` | harvester and `add_orcid_groups` | `self` for an identifier of the work, `part-of` for that of the containing journal or book |
| `doi` | `migrate_doi` | The work's own DOI, for direct lookup and joins |
| `concepts`, `keywords`, `topics` | `merge_metadata` | OpenAlex classifications, copied to avoid joins during analysis |
| `is_oa`, `oa_url` | `merge_open_access` | Open-access status and best open-access location |
| `institutions` | `enrich_institutions` | Affiliations of the record owner, as objects with a `name` field |
| `contributors[].orcid_id` | harvester and `link_contributors` | Link from a contributor to a stored profile |
| `work_key` | harvester and `add_work_key` | Identifier shared by all records of the same publication |
| `uaeh_work` | harvester and `flag_affiliation` | Whether a UAEH researcher owns or is a linked contributor on a record of the work |
| `author_count` | `add_author_count` | Number of contributors |

---

## The `partitions` Collection

The `partitions` collection tracks search partitions generated during the [alphabetical subdivision process](https://github.com/AshleyTRS/orcid-project/wiki/Project-Architecture#querypartition-logic-layer-helper). Because the ORCID Public API limits search results to 10,000 entries per query, large institutional queries are recursively segmented.

Each partition document records the base query, the alphabetical prefix, the recursion depth, and the execution status.

An example document is shown below:

```json
{
  "prefix": "c",
  "base_query": "(current-institution-affiliation-name:\"Universidad Autónoma del Estado de Hidalgo\" OR \"Universidad Autonoma del Estado de Hidalgo\" OR \"UNIVERSIDAD AUTÓNOMA DEL ESTADO DE HIDALGO\")",
  "depth": 1,
  "status": "done"
}
```

The 26 stored partitions all belong to this original seed query, and none of its first-letter partitions exceeded the 10,000-result limit, so no partition deeper than one letter was needed. In ORCID's query syntax this query restricts only the first spelling to the affiliation field; the other two match any text on a profile. The seed has since been replaced by `affiliation-org-name:("Universidad Autónoma del Estado de Hidalgo" OR "Universidad Autonoma del Estado de Hidalgo" OR "UAEH")`, and profiles discovered by the original query are filtered by the affiliation flag (see [Work Identity and Affiliation](https://github.com/AshleyTRS/orcid-project/wiki/Work-Identity-and-Affiliation#uaeh-affiliation)).

A partition is created with status `pending`, set to `processing` when the discovery engine takes it from the queue, and set to `done` once its profiles are stored or it has been split into longer prefixes. Partitions are added with an upsert, so seeding the same base query twice creates no duplicates.

This collection enables deterministic search coverage and prevents reprocessing of completed partitions.

---

## The `metadata_queue` Collection

The `metadata_queue` collection holds one task per distinct DOI to be enriched. It is filled from the `works` collection at the start of each enrichment run; DOIs already queued are rejected by the unique index, so only new DOIs are added.

```json
{
  "doi": "10.61467/2007.1558.2026.v17i1.1172",
  "source": "openalex",
  "status": "done",
  "attempts": 0,
  "created_at": "2026-03-08T23:17:25.374Z"
}
```

A task moves from `pending` to `processing` when it is taken in a batch, and then to `done` or `failed`. A failure increments `attempts`. Only `pending` tasks are selected, so failed tasks are not retried automatically. On 17 October 2026 the queue held 12,632 `done` tasks (one per `works_metadata` document), 838 `failed` tasks (DOIs for which OpenAlex returned no record, or whose batch request failed), and 3 `pending` tasks. The `source` field allows further metadata sources to share the queue.

---

## The `works_metadata` Collection

The `works_metadata` collection stores the normalized OpenAlex record of each DOI. Documents are upserted by the pair (`doi`, `source`), so a repeated enrichment refreshes a record instead of duplicating it.

```json
{
  "source": "openalex",
  "doi": "10.61467/2007.1558.2026.v17i1.1172",
  "openalex_id": "https://openalex.org/W7117973910",
  "pdf_url": "https://ijcopi.org/ojs/article/download/1172/505",
  "open_access": {
    "is_oa": true,
    "oa_status": "diamond",
    "oa_url": "https://ijcopi.org/ojs/article/download/1172/505",
    "any_repository_has_fulltext": false
  },
  "topics": ["..."],
  "keywords": ["..."],
  "concepts": ["..."],
  "abstract": "Computational complexity, in its practical application, quantifies the time and ...",
  "harvested_at": "2026-03-08T23:49:00.866Z"
}
```

The analysis does not read this collection directly. The `merge_metadata` and `merge_open_access` migrations copy the classifications and the open-access fields into the matching works. The reconstructed `abstract` is stored for future use and is not yet displayed. See [Data Enrichment](https://github.com/AshleyTRS/orcid-project/wiki/Data-Enrichment).

---

# Indexing Strategy

Indexing plays a central role in ensuring data integrity and query performance. Storage classes create their indexes when they are instantiated, and the migrations create the indexes used by the analytical queries.

In the `orcids` collection, a unique index is created on the `orcid_id` field. This guarantees that duplicate researcher profiles cannot be inserted. An additional index on the `harvested` field enables efficient selection of unprocessed profiles. The compound indexes (`unique_works_count` descending, `orcid_id`) and (`uaeh_affiliated`, `unique_works_count` descending, `orcid_id`) support the researcher listing of the search page, which is sorted by number of distinct works.

In the `works` collection, a compound unique index is defined on the pair `(orcid_id, put_code)`. This ensures that each work entry associated with a researcher is stored exactly once. The harvester also creates indexes on `orcid_id`, `external_ids.value` and `contributors.orcid_id`. The `add_work_key` migration adds `work_key` and (`orcid_id`, `work_key`), which group duplicate records into works. The `create_indexes` migration adds the indexes used by filters and statistics: `doi`, `publication_year`, `type`, `author_count`, (`publication_year`, `type`), (`orcid_id`, `publication_year`), (`contributors.orcid_id`, `publication_year`), `institutions.name`, `topics.display_name` and `concepts.display_name`. Most of these are sparse, so documents without the field are not indexed.

In the `partitions` collection, a compound unique index on `(base_query, prefix)` prevents duplicate partition definitions. An index on the `status` field enables efficient retrieval of pending or completed partitions.

In the `metadata_queue` collection, a unique index on (`doi`, `source`) prevents a DOI from being queued twice, and an index on (`status`, `source`) supports the selection of pending tasks. In `works_metadata`, a unique index on (`doi`, `source`) supports the upsert.

Through these indexing strategies, the database enforces idempotency, improves lookup performance, and supports scalable querying.

---

# Relationship Modeling

The relationship between researchers and works is modeled through logical referencing via the `orcid_id` field. While MongoDB does not provide native foreign key enforcement, referential consistency is preserved through controlled insertion order and unique indexing.

A second relationship links researchers to works on other researchers' records. When a contributor of a work can be matched to a stored profile, the contributor entry receives that profile's ORCID iD. A researcher's works are therefore the works on their own record together with the works on which they are a linked contributor, each counted once.

Works are not embedded within researcher documents to avoid excessive document growth and to maintain scalability. Since a researcher may have a large number of publications (hundreds or even thousands), embedding would increase document size and complicate incremental updates.

The relationship between works and OpenAlex metadata is modeled through the DOI. Because the analytical queries need the metadata on every work, the migrations copy it into the work documents instead of joining collections at query time.

By separating collections, the system achieves a scalable and query-efficient structure.

---

# Data Integrity and Consistency

Data integrity is maintained through unique indexing and controlled insertion logic. Write operations occur only after successful API retrieval. If an error occurs during API communication, no database write is performed.

The harvesting stages process records sequentially, partially as a consequence of API rate limit compliance. This sequential execution simplifies consistency management and reduces the likelihood of partial write anomalies.

The migrations write in bulk and only to the documents whose values change. Every migration is idempotent: executing it again on data it has already processed changes nothing. Derived fields that span researchers (`work_key`, `unique_works_count`, `uaeh_work`) are always recomputed over the whole collection.

Transactions are not currently implemented. However, the insert-only policy of the harvesters, the uniqueness constraints, and the idempotent migrations mitigate the risk of inconsistent states.

The `harvested` flag in the `orcids` collection allows the system to resume execution safely without reprocessing previously handled profiles.

---

# Scalability Considerations

The separation of researchers, works, partitions, queued DOIs and metadata into distinct collections improves horizontal scalability and reduces document size constraints. MongoDB Atlas provides cloud-managed infrastructure that supports scaling independently of the execution environment.

Indexing on frequently queried fields ensures that lookups remain efficient even as the dataset grows. With the current data volume the search, filter and author queries complete in well under a second.

---

# Known Limitations

The current database design does not implement versioning, soft deletion, or audit logging. Retry-based consistency mechanisms are not implemented, and cross-collection transactional guarantees are not enforced.

These limitations represent potential areas for architectural enhancement in future iterations. Although, it is best advised to implement cross-collection transactions first. Currently the insertion schema relies on work documents being inserted first and the researcher's `harvested` flag being set to `true` afterwards. If the insertion of one or more work documents for a single ORCID succeeds but updating the `harvested` field fails, the researcher is harvested again in the next run; the unique index rejects the repeated works, but the run spends API requests on them. With transactions, both insert and update operations would be wrapped into an atomic operation, meaning that if one operation fails, the database automatically performs a rollback. If both operations succeed, the database commits them.

Further limitations concern specific fields:

- No index covers `uaeh_work`, which every works query filters on, nor `topics.field.display_name`, which the subject filter uses. Free-text search uses unanchored regular expressions, which cannot use an index.
- `WorkStorage` creates an index on `contributors.normalized_name` whenever the harvester runs, and the `drop_unused_indexes` migration removes it again because no query uses it.
- Copying OpenAlex metadata into the works means that a new enrichment is visible in the works only after the migrations are executed again.
- `institutions` records the affiliations of the record owner at harvest time, not the affiliation stated on each publication.
