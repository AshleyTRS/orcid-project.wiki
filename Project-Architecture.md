# Architectural Overview

The ORCID Data Harvesting System is implemented as a script-driven, modular data harvesting architecture.  
The system interacts exclusively with the ORCID Public API and persists harvested data in a cloud-hosted MongoDB Atlas database.

The architecture is organized into distinct layers in order to ensure separation of concerns, extensibility, and reproducibility. Each layer encapsulates a specific responsibility within the data acquisition pipeline.

The system operates as a continuously running harvester that can be paused and resumed without data loss. State is preserved in the database to enable incremental processing.

---

# High-Level Architectural Model

The system follows a layered architecture composed of:

- **Entry Point Layer (Scripts)**
- **Logic Layer (Orchestration and Harvesting)**
- **Client Layer (API Communication)**
- **Storage Layer (MongoDB Atlas Persistence)**

All layers are loosely coupled, and dependencies are injected explicitly to maintain modularity.

---

# Conceptual System Diagram

```mermaid
flowchart LR
    A[Execution Scripts] --> B[Logic Layer]
    B --> C[ORCID Client Layer]
    C --> D[ORCID Public API]
    B --> E[Storage Layer]
    E --> F[(MongoDB Atlas)]
```

## Explanation

1. Scripts serve as entry points.

2. The Logic Layer coordinates operations.

3. The Client Layer handles ORCID API interaction.

4. The Storage Layer manages database persistence.

5. MongoDB Atlas stores all persistent data.

No local persistent storage is used.

---

# Execution Model

The system is purely script-driven. Two primary entry points exist:
- The `harvest_orcids.py` uses `expanded-search` endpoint, which retrieves ORCID identifiers associated with provided filters.

```bash
https://pub.orcid.org/v3.0/expanded-search/
```

- The `harvest_works.py` uses the following entry point to retrieve scholarly works for previously stored ORCID profiles.

```bash
https://pub.orcid.org/v3.0/<ORCID-Identifier>
```

Scripts may run independently. However, `harvest_works.py` assumes that researcher profiles have already been stored in the database.

---

# Technical Component Architecture

```mermaid
flowchart TD

    subgraph Entry Points
        S1[harvest_orcids.py]
        S2[harvest_works.py]
    end

    subgraph Logic Layer
        O[Orchestrator]
        WH[WorkHarvester]
        QP[QueryPartition]
    end

    subgraph Client Layer
        OSC[OrcidSearchClient]
    end

    subgraph Storage Layer
        MS[Mongo Storage Classes]
    end

    subgraph External
        API[ORCID Public API]
        DB[(MongoDB Atlas)]
    end

    S1 --> O
    O --> QP
    O --> OSC
    OSC --> API
    O --> MS
    MS --> DB

    S2 --> WH
    WH --> OSC
    WH --> MS
```

---

# Component Responsibilities

## OrcidSearchClient (Client Layer)

---

# Data Flow

The system follows a strictly sequential pipeline:

1. Search ORCID profiles by institutional criteria.

2. Store ORCID identifiers and metadata.

3. Retrieve works for each stored ORCID.

4. Store works in a separate collection.

There is no re-querying of previously processed profiles. The harvesting process can be paused and resumed, as the database tracks which profiles have already been processed.

# API Constraints and Rate Limiting

The system complies with ORCID Public API constraints:

- 12 requests per second

- 40 burst capacity

- 100,000 reads per day (per Client ID)

If burst limits are exceeded, the API returns HTTP 503 responses.
If daily quota is exceeded, further requests are blocked until reset.

Rate limiting logic is implemented in the client layer. However, automatic retry mechanisms are not currently implemented.

---

# Design Decisions

## Script-Driven Architecture

The system is intentionally designed as a batch-oriented harvesting tool rather than a web service. This reduces architectural complexity and aligns with institutional data extraction workflows.

## Layered Modularity

Separation of concerns enables:

- Independent testing

- Clear responsibility boundaries

- Easier future extension

- Each layer avoids direct coupling with others.

## Dependency Injection

Clients and storage components are injected into logic classes, which supports modularity, decoupling, and improved testability.

## Cloud-Based Persistence

MongoDB Atlas was selected to avoid local storage dependency, enable remote access and scalability, and ensure persistence independent of execution environment.

## Query Partitioning Strategy

Due to the 10,000-result cap per query at the ORCID-retrieval stage, alphabetical partitioning was implemented. This approach ensures full institutional coverage, API-compliant query sizes, and a deterministic, reproducible execution.

--- 

# Architectural Strengths

- Modular and extensible design

- Clear separation of concerns

- Resume-capable harvesting

- Rate-limit compliant API interaction

- Duplicate prevention via database indexing

---

# Known Limitations

- No automatic retry logic on transient failures.

- No structured logging framework.

- Insert-only persistence model.

These limitations represent potential areas for future improvement.

---

# Architectural Classification

The system can be characterized as:

- A layered batch-processing architecture

- API-driven data acquisition system

- Continuously resumable harvesting pipeline