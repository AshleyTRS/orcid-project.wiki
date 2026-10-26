# Overview

ORCID records describe what a researcher published, but not what the publication is about or whether it can be read freely. The enrichment stage fills this gap by querying [OpenAlex](https://openalex.org/), an open catalogue of scholarly works, for every work that carries a DOI. The stage adds subject classifications (topics, concepts and keywords), open-access status and location, and a plain-text abstract.

Enrichment is the third stage of the pipeline. It reads the `works` collection, writes the `metadata_queue` and `works_metadata` collections, and never modifies the works themselves. The schema migrations later copy the enriched fields into the works (see [Data Preparation and Migrations](https://github.com/AshleyTRS/orcid-project/wiki/Data-Preparation-and-Migrations)).

```bash
python -m scripts.enrich_data_openalex
```

OpenAlex requires no account or token.

---

# Why the DOI

The DOI is the only identifier that ORCID and OpenAlex share reliably. Matching by title would require fuzzy comparison against a catalogue of hundreds of millions of works and would produce false matches. Works without a DOI are therefore not enriched. On 17 October 2026, 9,553 of the 34,662 work records (27.6 percent) had no DOI of their own, and analyses of subjects or open access describe the DOI-bearing subset.

---

# Components

```mermaid
flowchart LR
    S["enrich_data_openalex.py"] --> Q["MetadataSelector<br/>DOI queue"]
    S --> H["MetadataHarvester<br/>orchestration"]
    H --> Q
    H --> C["OpenAlexClient<br/>HTTP requests"]
    H --> N["OpenAlexNormalizer"]
    N --> A["AbstractReconstructor"]
    H --> M["MetadataStorage"]
    C --> OA[("OpenAlex API")]
    Q --> D1[("metadata_queue")]
    M --> D2[("works_metadata")]
```

The stage follows the same layered design as the harvesting stages. Each class has one responsibility, and all of them are injected into `MetadataHarvester` by the entry script.

### MetadataSelector

`MetadataSelector` maintains the queue of DOIs in `metadata_queue`. Its `populate_from_works` method reads every work, takes the first DOI listed in its external identifiers, normalizes it (removing `https://doi.org/` and similar prefixes, trimming whitespace and lower-casing), and inserts one `pending` task per distinct DOI. A unique index on (`doi`, `source`) rejects DOIs that were queued in an earlier run, so only new DOIs are added. `get_batch` returns up to 25 pending tasks and marks them `processing`; `mark_done` and `mark_failed` record the outcome, and a failure increments the task's `attempts` counter.

### OpenAlexClient

`OpenAlexClient` issues one request per batch to the OpenAlex works endpoint, combining the DOIs into a single filter:

```bash
https://api.openalex.org/works?filter=doi:<doi-1>|<doi-2>|...|<doi-25>
```

Each DOI is URL-encoded, because DOIs may contain characters such as commas that would otherwise break the filter. Requests time out after 10 seconds and are followed by a delay of 0.1 seconds, which keeps the client within OpenAlex's limit of ten requests per second. Network and protocol errors are logged and raised to the harvester.

### OpenAlexNormalizer and AbstractReconstructor

`OpenAlexNormalizer` reduces each OpenAlex record to the fields the project uses: the normalized DOI, the OpenAlex identifier, `topics`, `keywords`, `concepts`, the `open_access` object, the PDF address of the best open-access location, and the abstract.

OpenAlex does not distribute abstracts as text. It distributes an inverted index that maps each word to the positions at which it occurs. `AbstractReconstructor` places every word at its positions and joins them in order, which restores the original text. Malformed indexes yield no abstract instead of an error.

### MetadataStorage

`MetadataStorage` upserts each normalized record into `works_metadata`, keyed by (`doi`, `source`), and stamps it with `harvested_at`. Because the write is an upsert, a later enrichment of the same DOI refreshes the record instead of duplicating it.

---

# Processing Flow

```mermaid
sequenceDiagram
    participant S as enrich_data_openalex.py
    participant Q as MetadataSelector
    participant H as MetadataHarvester
    participant C as OpenAlexClient
    participant O as OpenAlex API
    participant N as OpenAlexNormalizer
    participant M as MetadataStorage

    S->>Q: populate_from_works()
    Note over Q: one pending task per new distinct DOI
    S->>H: run()
    loop while pending tasks remain
        H->>Q: get_batch(size 25)
        H->>C: fetch_batch_by_doi(dois)
        C->>O: GET /works?filter=doi:a|b|...
        O-->>C: matching works
        loop each result
            H->>N: normalize(result)
            H->>M: insert_metadata (upsert by DOI and source)
        end
        H->>Q: mark_done or mark_failed
    end
```

The harvester takes a batch, requests it, and matches each result back to its task by normalized DOI. A task whose result was stored is marked `done`. A task for which OpenAlex returned no record, or whose result could not be normalized or stored, is marked `failed`. If the whole request fails, every task of the batch is marked `failed`. In every case the loop continues with the next batch, so a failure never stops the run. The loop ends when no pending task remains.

If the run is interrupted, the tasks of the batch in progress remain in the `processing` state and are not selected again by a later run.

---

# Stored Fields and Their Use

| Field of `works_metadata` | Content | Used by |
| --- | --- | --- |
| `topics` | OpenAlex topics, each with its subfield, field and domain | Subject filter, topic facets and summaries (copied to works by `merge_metadata`) |
| `keywords` | OpenAlex keywords with scores | Keyword filter (copied to works by `merge_metadata`) |
| `concepts` | OpenAlex concepts with level and score | Copied to works by `merge_metadata`; indexed for future analyses |
| `open_access` | `is_oa`, `oa_status`, `oa_url`, `any_repository_has_fulltext` | Open-access statistics, filter and PDF button (copied to works as `is_oa` and `oa_url` by `merge_open_access`) |
| `pdf_url` | PDF address of the best open-access location | Stored; not yet used |
| `abstract` | Reconstructed plain-text abstract | Stored; not yet displayed |
| `openalex_id` | OpenAlex work identifier | Traceability |

The subject filter of the search page and the network page uses the `field` level of the topic hierarchy (for example, "Computer Science"), while the author pages use the topic itself.

---

# Results

On 17 October 2026 the queue held 13,473 distinct DOIs: 12,632 were enriched, 838 had failed, and 3 were pending. 19,878 work records (57.3 percent) carried OpenAlex topics after the migrations. The gap has three causes: the 9,553 records without a DOI, the DOIs that OpenAlex did not return, and 3,904 records (2,769 works) whose metadata was retrieved but not copied, because their stored DOI is not normalized (see Known Limitations).

---

# Extensibility

The `source` field in both collections allows further metadata sources to be added without changing the schema. A new source requires a client and a normalizer that produce the same document structure; the selector, the harvester and the storage class can be reused unchanged, and the queue keeps the tasks of each source apart.

---

# Known Limitations

- The DOIs in `works_metadata` are normalized (prefix removed, trimmed, lower-cased), but the `merge_metadata` and `merge_open_access` migrations look them up with the work's `doi` exactly as stored. On 25 October 2026, 4,229 records stored their DOI with leading spaces, a `https://doi.org/` prefix or upper-case letters, and 3,904 of them (2,769 distinct works) therefore received no topics, keywords or open-access status although OpenAlex had returned their metadata.
- Failed tasks are not retried automatically. Retrying them requires setting their status back to `pending`.
- Tasks left in the `processing` state by an interrupted run are not resumed.
- `populate_from_works` takes the first DOI of a work's external identifiers without checking its relationship, so a book chapter can be queued with the DOI of the containing book. The `migrate_doi` migration later stores only the work's own DOI, so such metadata is not copied into the chapter.
- Enriched metadata reflects OpenAlex at the time of the run. Changes made in OpenAlex afterwards are reflected only after a new enrichment of the DOI, and DOIs already marked `done` are not requested again.
- About 37 percent of the stored open-access locations point directly to a PDF or download; the others point to landing pages.
