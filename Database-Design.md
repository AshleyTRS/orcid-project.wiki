# Database Architecture Overview

The system employs MongoDB Atlas as a cloud-hosted NoSQL database for persistent storage. All harvested data is stored remotely, and no application data is written to the local filesystem. This architectural choice ensures environment independence, supports pause-and-resume execution, and facilitates scalability.

MongoDB was selected due to its document-oriented data model, which aligns naturally with the JSON responses returned by the ORCID Public API. Since ORCID data is inherently hierarchical and semi-structured, a document-based database allows for flexible schema representation without requiring rigid relational modeling.

The database serves as the persistent backbone of the harvesting pipeline, storing researcher profiles, scholarly works, and query partition state.

---

# Data Modeling Strategy

The database design follows a reference-based document model. Rather than embedding scholarly works directly within researcher documents, the system maintains separate collections for researchers and works. This design prevents excessive document growth, avoids MongoDB’s document size limitations, and improves scalability when researchers have numerous publications.

Relationships between researchers and works are established logically via the ORCID iD, which functions as a stable global identifier. Although MongoDB does not enforce foreign key constraints, referential consistency is maintained through indexed fields and controlled insertion logic.

The system follows an insert-only persistence model. Existing documents are not updated except for the `harvested` status flag in the researcher collection. Duplicate prevention is enforced at the database level through unique indexes.

---

# Collections Overview

## The `orcids` Collection

The `orcids` collection stores researcher profiles retrieved from the ORCID expanded-search endpoint. Not all fields returned by the API are persisted; instead, a curated subset of relevant attributes is stored to reduce redundancy and control storage size.

Each document represents a single researcher and contains identifying metadata necessary for subsequent work retrieval. The collection also maintains a `harvested` boolean flag that indicates whether the researcher’s scholarly works have already been processed. This flag enables resumable harvesting without reprocessing completed profiles.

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
  "discovered_at": "2026-02-05T02:33:23.061Z",
  "harvested": false
}
```

The `discovered_at` field records when the profile was identified, while the `harvested` field tracks processing state.

---

## The `works` Collection

The `works` collection stores scholarly contributions associated with ORCID profiles. Each document corresponds to a single work and is linked to a researcher via the `orcid_id` field.

The system stores structured metadata extracted from the ORCID work endpoint rather than persisting the full API response. This design ensures clarity, queryability, and reduced storage overhead.

An example document is shown below:

```json
{
  "orcid_id": "0009-0004-3286-0993",
  "put_code": 201231712,
  "title": "Design of a recursive algorithm for DFA implementation: computational complexity analysis",
  "journal_title": "International Journal of Combinatorial Optimization Problems and Informatics",
  "publication_year": 2026,
  "type": "journal-article",
  "external_ids": [
    {
      "type": "doi",
      "value": "10.61467/2007.1558.2026.v17i1.1172"
    }
  ],
  "contributors": [
    {
      "credit_name": "Ashley Torres-Pérez",
      "normalized_name": "ashley torres perez",
      "tokens": ["ashley", "torres", "perez"],
      "orcid_id": null,
      "role": "author",
      "sequence": null
    }
  ],
  "visibility": "public",
  "harvested_at": "2026-02-14T00:05:53.237Z"
}
```

The `put_code` uniquely identifies a work within a specific ORCID profile. The `harvested_at` timestamp records when the work was retrieved. Contributor information is normalized to facilitate future querying and analysis.

---

## The `partitions` Collection

The `partitions` collection tracks search partitions generated during the alphabetical subdivision process. Because the ORCID Public API limits search results to 10,000 entries per query, large institutional queries are recursively segmented.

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

This collection enables deterministic search coverage and prevents reprocessing of completed partitions.

---

# Indexing Strategy

Indexing plays a central role in ensuring data integrity and query performance.

In the orcids collection, a unique index is created on the orcid_id field. This guarantees that duplicate researcher profiles cannot be inserted. An additional index on the harvested field enables efficient selection of unprocessed profiles.

In the works collection, a compound unique index is defined on the pair (orcid_id, put_code). This ensures that each work associated with a researcher is stored exactly once. Additional indexes are created on orcid_id, external_ids.value, contributors.normalized_name, and contributors.orcid_id. These indexes support efficient querying by researcher, DOI, contributor name, and contributor identifier.

In the partitions collection, a compound unique index on (base_query, prefix) prevents duplicate partition definitions. An index on the status field enables efficient retrieval of pending or completed partitions.

Through these indexing strategies, the database enforces idempotency, improves lookup performance, and supports scalable querying.

