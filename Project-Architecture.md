# Architectural Overview

The UAEH Researchers Network is implemented as a script-driven, modular data pipeline with a read-only web application on top of it.
The pipeline interacts exclusively with the ORCID Public API and the OpenAlex API and persists all data in a cloud-hosted MongoDB Atlas database.

The architecture is organized into distinct layers in order to ensure separation of concerns, extensibility, and reproducibility. Each layer encapsulates a specific responsibility within the data acquisition, preparation, and presentation pipeline.

Every stage of the pipeline can be paused and resumed without data loss. State is preserved in the database to enable incremental processing, and no stage calls another directly: each reads the output of the previous stages from the database.

---

# High-Level Architectural Model

The system follows a layered architecture composed of:

- **Entry Point Layer (Scripts and `run.py`)**
- **Logic Layer (Discovery, Harvesting, Enrichment and Migrations)**
- **Client Layer (ORCID and OpenAlex API Communication)**
- **Storage Layer (MongoDB Atlas Persistence)**
- **Presentation Layer (Analytics, Co-authorship Network and Flask Application)**

All layers are loosely coupled, and dependencies are injected explicitly to maintain modularity.

---

# Conceptual System Diagram

```mermaid
flowchart LR
    A[Execution Scripts] --> B[Logic Layer]
    B --> C[Client Layer]
    C --> D[ORCID Public API]
    C --> G[OpenAlex API]
    B --> E[Storage Layer]
    E --> F[(MongoDB Atlas)]
    F --> P[Presentation Layer]
    P --> U[Browser]
```

## Explanation

1. Scripts serve as entry points for each pipeline stage.

2. The Logic Layer coordinates discovery, harvesting, enrichment and data preparation.

3. The Client Layer handles ORCID and OpenAlex API interaction.

4. The Storage Layer manages database persistence.

5. MongoDB Atlas stores all persistent data.

6. The Presentation Layer reads the prepared data and serves it to the browser. It never contacts the external APIs.

No local persistent storage is used, apart from optional backups and reports.

---

# Execution Model

The pipeline is purely script-driven. Four entry points produce and prepare the data, and a fifth serves it:

- `scripts/harvest_orcids.py` uses the `expanded-search` endpoint, which retrieves ORCID identifiers and summary profile data matching the provided filters.

```bash
https://pub.orcid.org/v3.0/expanded-search/
```

- `scripts/harvest_works.py` uses the record and work endpoints to retrieve scholarly works for previously stored ORCID profiles.

```bash
https://pub.orcid.org/v3.0/<ORCID-Identifier>/record
https://pub.orcid.org/v3.0/<ORCID-Identifier>/work/<put-code>
```

- `scripts/enrich_data_openalex.py` queries the OpenAlex works endpoint with up to 25 DOIs per request.

```bash
https://api.openalex.org/works?filter=doi:<doi-1>|<doi-2>|...
```

- `src/data_migration/run_all.py` executes the schema migrations against the database. Only the separate `add_orcid_groups` migration calls the ORCID API (`/<ORCID-Identifier>/works`).

- `run.py` starts the Flask web application.

Scripts may run independently. However, each assumes that the previous stages have stored their data: `harvest_works.py` needs stored profiles, enrichment needs stored works, and the web application needs the fields written by the migrations.

## Stages and Phases

This wiki and the repository documentation organize the pipeline by the five commands an operator runs (stages). The research article on the project organizes the same pipeline by method into six phases, splitting the migrations by purpose and treating the web application as the phase that computes indicators. The commands and their order are identical:

| Stage (wiki) | Command | Phase (article) |
| --- | --- | --- |
| 1. Profile discovery | `python -m scripts.harvest_orcids` | 1. Profile discovery |
| 2. Works harvesting | `python -m scripts.harvest_works` | 2. Works harvesting |
| 3. Enrichment | `python -m scripts.enrich_data_openalex` | 3. Enrichment |
| 4. Data preparation | `python -m src.data_migration.run_all` | 4. Integration (migrations 1 to 5 and 8) and 5. Entity resolution and validation (migrations 6 and 7, validation scripts) |
| 5. Web application | `python run.py` | 6. Indicators and network |

---

# Technical Component Architecture

```mermaid
flowchart TD

    subgraph Entry Points
        S1[harvest_orcids.py]
        S2[harvest_works.py]
        S3[enrich_data_openalex.py]
        S4[run_all.py]
        S5[run.py]
    end

    subgraph Logic Layer
        DE[DiscoveryEngine]
        QP[QueryPartition]
        WH[WorkHarvester]
        MH[MetadataHarvester]
        MS[MetadataSelector]
        N[OpenAlexNormalizer]
        MIG[Migration functions]
    end

    subgraph Shared Definitions
        WK[work_key.py]
        AF[affiliation.py]
        NM[names.py]
    end

    subgraph Client Layer
        OSC[OrcidSearchClient]
        OAC[OpenAlexClient]
    end

    subgraph Storage Layer
        ST[OrcidStorage, PartitionStorage,<br/>WorkStorage, MetadataStorage]
    end

    subgraph Presentation Layer
        AN[analytics]
        CO[coauthorship]
        APP[Flask app]
    end

    subgraph External
        API[ORCID Public API]
        OA[OpenAlex API]
        DB[(MongoDB Atlas)]
    end

    S1 --> DE
    DE --> QP
    DE --> OSC
    DE --> ST

    S2 --> WH
    WH --> OSC
    WH --> ST
    WH --> WK & AF & NM

    S3 --> MS & MH
    MH --> OAC & N & ST

    S4 --> MIG
    MIG --> WK & AF & NM

    S5 --> APP
    APP --> AN & CO
    AN --> WK & AF

    OSC --> API
    OAC --> OA
    ST --> DB
    MIG --> DB
    AN & CO --> DB
```

---

## Component Responsibilities

### OrcidSearchClient (Client Layer)

The `OrcidSearchClient` is responsible for all direct interaction with the ORCID Public API. It encapsulates the construction and execution of HTTP requests and abstracts API communication from the rest of the system. The client constructs properly formatted queries targeting the `expanded-search` endpoint, and requests individual records, work summaries and works, depending on the execution context. It manages pagination (pages of 1,000 results) in order to retrieve complete result sets within API constraints and applies a delay of 0.1 seconds after each page and each record or work request to comply with ORCID's usage policies. Furthermore, the client issues a lightweight count request (`rows=0`) before each search, so that the logic layer can decide whether a query exceeds the 10,000-result limitation imposed by the API. By isolating API communication within a dedicated component, the system ensures that external dependencies are cleanly separated from the main logic.

---

### DiscoveryEngine (Logic Layer)

The `DiscoveryEngine` coordinates the institutional search process and governs the execution strategy for large-scale profile retrieval. Its primary responsibility is to determine how search queries should be structured and executed in order to comply with ORCID's result limitations. It seeds one partition per initial letter of the family name and processes the partition queue breadth first. When a partition exceeds the 10,000-result cap, the engine replaces it with partitions that have one more prefix letter. In this manner, it decomposes a potentially unbounded institutional query into safe and manageable units. The engine also coordinates the interaction between the client layer and the storage layer, ensuring that retrieved ORCID identifiers and associated metadata are persisted appropriately. It serves as the central decision-making component in the profile harvesting workflow.

---

### QueryPartition (Logic Layer Helper)

The `QueryPartition` component supports the search process by implementing a deterministic partitioning strategy based on alphabetical prefixes of researcher family names. Given that the ORCID Public API truncates results beyond 10,000 entries per query, this class enables systematic subdivision of large search spaces. A partition `a` becomes `aa` to `az`, `aa` becomes `aaa` to `aaz`, and so on, until the result count falls within acceptable bounds. The use of alphabetical segmentation ensures reproducibility and complete coverage of the institutional search domain. This component functions as a helper to the discovery engine, providing the algorithmic mechanism necessary to overcome API-imposed search constraints.

---

### WorkHarvester (Logic Layer)

The `WorkHarvester` is responsible for retrieving scholarly works associated with previously stored ORCID profiles. It selects the profiles that are flagged as UAEH-affiliated and have not yet been harvested, requests the record of each one to obtain its list of work entries (`put_code` values grouped as ORCID groups them), and then requests each work. The component ensures that only profiles not yet processed are selected, thereby enabling the system to resume execution without duplicating effort. Each work is parsed into a structured document with normalized contributor names, the relationship of each external identifier (`self` or `part-of`), the ORCID group, and a provisional `work_key`, and is forwarded to the storage layer for persistence.

Because a new record can be a copy of a work already held on another researcher's record, the harvester recomputes work identity, unique works counts and UAEH work flags over the whole collection once at the end of each run in which at least one profile was harvested. The `WorkHarvester` thus implements the second phase of the data pipeline, transforming stored researcher identifiers into complete scholarly output records.

---

### Enrichment Components (Logic and Client Layers)

The enrichment stage consists of five small classes. `MetadataSelector` maintains a queue of DOIs in the `metadata_queue` collection. `OpenAlexClient` requests up to 25 DOIs per call from OpenAlex. `OpenAlexNormalizer` reduces each OpenAlex record to the fields the project uses, with `AbstractReconstructor` rebuilding the abstract from OpenAlex's inverted index. `MetadataStorage` upserts the result into `works_metadata`, and `MetadataHarvester` orchestrates the loop. The stage is described in [Data Enrichment](https://github.com/AshleyTRS/orcid-project/wiki/Data-Enrichment).

---

### Schema Migrations (Logic Layer)

The `src/data_migration` package contains ten migration functions, executed in a fixed order by `run_all.py`, that derive the fields required for analysis and write them back into `orcids` and `works`: top-level DOIs, OpenAlex classifications, open-access status, affiliations, contributor links, work identity, UAEH flags, author counts and indexes. Every migration receives the collections it needs, returns a status dictionary, and can be executed again safely. The migrations are described in [Data Preparation and Migrations](https://github.com/AshleyTRS/orcid-project/wiki/Data-Preparation-and-Migrations).

---

### Shared Definitions

Four modules are shared definitions that several layers must apply identically:

- `src/works/work_key.py` defines when two records describe the same publication.
- `src/orcid/affiliation.py` defines which researchers and works belong to UAEH.
- `src/works/names.py` defines how person names are normalized for comparison.
- `src/db/MongoConnection.py` defines the database connection and the names of the five collections.

The harvester, the migrations, the analytics and the web application all import these modules, so a record is identified, flagged and counted identically at harvest time, during migration, and at query time. The rules are explained in [Work Identity and Affiliation](https://github.com/AshleyTRS/orcid-project/wiki/Work-Identity-and-Affiliation).

---

### Storage Layer

The storage layer encapsulates all interactions with the MongoDB Atlas database and is responsible for persistent data management. It provides an abstraction over database operations, preventing higher-level components from directly interacting with the database driver. The system maintains separate collections for researcher profiles, scholarly works, query partition tracking, the enrichment queue, and OpenAlex metadata. Relationships between collections are established through indexed identifiers (ORCID iD and DOI), ensuring referential consistency and efficient lookup operations. The harvesting classes perform insert-only operations and rely on database indexing to prevent duplicate entries. Additionally, the layer maintains state information that enables every stage to pause and resume without reprocessing previously handled data.

---

### Presentation Layer

The presentation layer reads only the `orcids` and `works` collections. The `src/analytics` package contains the MongoDB aggregation pipelines of the search page, the filter options, the author pages and the report script. The `src/coauthorship` package builds the co-authorship network and describes the connected group around a researcher. The Flask application in `src/app` serves six HTML pages and thirteen JSON endpoints. These components are described in [Web Application and API](https://github.com/AshleyTRS/orcid-project/wiki/Web-Application-and-API) and [Co-authorship Network](https://github.com/AshleyTRS/orcid-project/wiki/Co-authorship-Network).

---

# Data Flow

The system follows a strictly sequential pipeline:

1. Search ORCID profiles by institutional criteria and flag each profile as UAEH-affiliated or not.

2. Store ORCID identifiers and metadata.

3. Retrieve works for each stored, affiliated ORCID.

4. Store works in a separate collection.

5. Queue the distinct DOIs of the works and retrieve their OpenAlex metadata.

6. Run the migrations, which copy the metadata into the works and derive the fields used by the analysis.

7. Serve the prepared data through the web application.

There is no re-querying of previously processed profiles, partitions or DOIs. The harvesting process can be paused and resumed, as the database tracks which profiles, partitions and DOIs have already been processed.

---

# API Constraints and Rate Limiting

The system complies with ORCID Public API constraints:

- 12 requests per second

- 40 burst capacity

- 100,000 reads per day (per Client ID)

If burst limits are exceeded, the API returns HTTP 503 responses.
If daily quota is exceeded, further requests are blocked until reset.

OpenAlex allows ten requests per second for anonymous clients. Both clients apply a fixed delay of 0.1 seconds after each request. During works harvesting the harvester adds its own delay of 0.1 seconds after each work, so successive work requests are about 0.2 seconds apart.

Rate limiting logic is implemented in the client layer. However, automatic retry mechanisms are not currently implemented.

---

# Design Decisions

## Script-Driven Architecture

The pipeline is intentionally designed as a batch-oriented tool rather than a web service. This reduces architectural complexity and aligns with institutional data extraction workflows. The web application is a separate, read-only consumer of the prepared data.

## Layered Modularity

Separation of concerns enables:

- Independent testing

- Clear responsibility boundaries

- Easier future extension

- Each layer avoids direct coupling with others.

## Dependency Injection

Clients and storage components are injected into logic classes, which supports modularity, decoupling, and improved testability. Migrations receive the collections they operate on, which allows the unit tests to replace them with in-memory stand-ins.

## Cloud-Based Persistence

MongoDB Atlas was selected to avoid local storage dependency, enable remote access and scalability, and ensure persistence independent of execution environment.

## Query Partitioning Strategy

Due to the 10,000-result cap per query at the ORCID-retrieval stage, alphabetical partitioning was implemented. This approach ensures full institutional coverage, API-compliant query sizes, and a deterministic, reproducible execution.

## Derived Fields Instead of Joins

OpenAlex classifications, open-access status, affiliations and author counts are copied into each work by the migrations. This duplicates some data, but it allows every analytical query to run against a single collection without `$lookup` stages.

## Single Definitions of Identity and Affiliation

Work identity and UAEH affiliation are each defined in one module and stored as fields (`work_key`, `uaeh_affiliated`, `uaeh_work`). Queries read the stored fields instead of recomputing the rules, which keeps every page and report consistent and allows the fields to be indexed.

## Server-Side Search and On-Demand Network Generation

Search, filtering, and pagination are performed by the database, so the size of a response is independent of the size of the collection. The co-authorship network, the most expensive operation of the application, is built only when the user requests it.

---

# Architectural Strengths

The system demonstrates a modular and extensible design in which responsibilities are clearly divided across independent components. Data acquisition, partition management, enrichment, data preparation, persistence, and presentation are implemented as separate modules, reducing coupling and improving maintainability. This separation of concerns allows individual components to evolve without requiring structural changes to the entire system.

Every stage of the pipeline is designed to be resumable. Processing state is persisted in the database, enabling safe interruption and continuation without loss of progress. This characteristic is particularly important for long-running data acquisition tasks and contributes to operational robustness.

API interactions are implemented with explicit rate-limit compliance. A controlled delay is enforced between requests to ensure adherence to ORCID and OpenAlex API constraints. This prevents service disruption and promotes predictable runtime behavior.

Data integrity is reinforced through database-level indexing strategies that prevent duplicate entries. Unique and compound indexes enforce consistency constraints directly within the persistence layer, reducing reliance on application-level validation and strengthening overall system reliability.

Counting is consistent across the system. Because work identity and affiliation are defined once and stored, the search page, the author profile, the works list, the network and the reports report the same figures for the same researcher.

The data preparation stage is covered by 138 unit tests that run without a database in under one second, and the matching rules are validated against independent identifiers (see [Testing and Verification](https://github.com/AshleyTRS/orcid-project/wiki/Testing-and-Verification#validation-of-the-matching-rules)).

---

# Known Limitations

The current implementation does not include automatic retry logic for transient API failures. While exceptions are caught and reported, failed requests are not retried with backoff strategies. This may result in incomplete harvesting under unstable network conditions. ORCID requests also set no timeout, so a connection that stops responding blocks the run until it is interrupted.

Logging is not uniform. The enrichment pipeline, the migrations and the analytics use Python's `logging` module, while the ORCID harvesting scripts write to the console with `print`. This is sufficient for evaluation and controlled execution but may limit observability in production-scale deployments.

The persistence model follows an insert-then-derive strategy. Harvesting inserts documents and the migrations later update derived fields in bulk. Multi-document transactions are not used, so a failure between an insert and a derived update leaves the derived fields outdated until the migrations are executed again. Re-executing them restores a consistent state.

The web application is intended for a trusted network. It performs no authentication and applies no rate limiting, and it runs on Flask's development server.

These limitations represent deliberate simplifications aligned with the project's academic and evaluative objectives. They also identify clear opportunities for future enhancement. Further observations on the web client are listed in [Web Application and API](https://github.com/AshleyTRS/orcid-project/wiki/Web-Application-and-API#known-limitations).

---

# Architectural Classification

From a structural perspective, the system can be characterized as a layered batch-processing architecture. Responsibilities are distributed across clearly defined layers, including data acquisition, partition control, enrichment, data preparation, processing orchestration, persistence, and presentation.

It also qualifies as an API-driven data acquisition system, as its primary function is structured retrieval and normalization of external data under controlled rate constraints.

Finally, the system operates as a continuously resumable harvesting pipeline with a read-only analytical front end. Processing state is externally persisted, enabling deterministic continuation and supporting long-running institutional-scale data collection tasks.
