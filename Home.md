Welcome to the orcid-project wiki!

# UAEH Researchers Network

## Overview

This project implements a modular, API-based system for the retrieval, enrichment, storage and analysis of researcher profiles and their publications. Researcher profiles and works are harvested from the ORCID Public API, works that carry a DOI are enriched with OpenAlex metadata, and the resulting dataset is presented through a web application with researcher and work search, author profiles and an interactive co-authorship network.

The system is designed to support institutional-level analysis by enabling targeted harvesting of researcher data associated with a specific academic institution, the Universidad Autónoma del Estado de Hidalgo (UAEH). It provides a structured workflow that separates data acquisition, enrichment, preparation, and presentation into clearly defined components.

The primary objective of the system is to reduce the operational overhead associated with extracting institution-specific information from globally aggregated platforms such as ORCID and OpenAlex.

---

## Problem Context

ORCID functions as a global registry of researcher identifiers and research or scholarly contributions. OpenAlex is an open catalogue of scholarly works, authors and institutions. While this global scope ensures comprehensive coverage, it also introduces significant complexity when attempting to isolate data relevant to a single research institution.

Institutional reporting, research evaluation, and analytics require:

- Identification of researchers affiliated with the institution
- Retrieval of associated scholarly works
- Enrichment of those works with subject classifications and open-access status
- Recognition of records that describe the same publication
- Structured storage of harvested data
- Reproducible execution of the data collection process
- Accessible presentation of the results

This system addresses these requirements through a controlled and extensible pipeline.

---

## System Objectives

The project is guided by the following objectives:

1. **Institution-Centric Data Collection**
   Enable independent institutions to collect data relevant to their own researchers.

2. **Modular Architecture**
   Separate API interaction, data parsing, data harvesting logic (querying and segmentation), enrichment, data preparation, database operations, and presentation.

3. **Reproducibility**
   Ensure that every stage of the pipeline can be re-executed under controlled conditions without duplicating data.

4. **Cloud-Based Persistence**
   Store all persistent data in a managed MongoDB Atlas instance, avoiding local storage dependencies.

5. **Accurate Counting**
   Count distinct publications rather than database records, and restrict all statistics to researchers and works that belong to the institution.

6. **Scalability and Extensibility**
   Facilitate future expansion, including additional filters, metadata sources, or analytics modules.

---

## Core Components

The project is structured around the following high-level components:

- **Search Client**
  Interfaces with the ORCID API to identify researcher profiles and retrieve their works.

- **Discovery Engine**
  Orchestrates the partitioned search that retrieves, parses, and stores researcher profiles.

- **Work Harvesting Module**
  Retrieves scholarly works associated with stored ORCID identifiers.

- **Enrichment Module**
  Queries OpenAlex by DOI for topics, concepts, keywords, abstracts and open-access locations.

- **Schema Migrations**
  Transform the harvested records into an analysis-ready dataset: they identify records that describe the same publication, link co-authors to stored profiles, and flag UAEH researchers and works.

- **Analytics Module**
  Computes statistics through MongoDB aggregation pipelines.

- **Co-authorship Network Module**
  Builds the collaboration graph of UAEH researchers and describes its connected groups.

- **Web Application**
  A Flask application that serves the search, author, network and collaboration pages and their JSON API.

- **Storage Layer**
  Handles persistence operations using MongoDB Atlas.

- **Execution Scripts**
  Provide clear entry points for each stage of the workflow.

Each component is designed to operate independently while contributing to a unified data pipeline.

---

## High-Level Workflow

```mermaid
flowchart LR
    subgraph External["External services"]
        ORCID[("ORCID Public API")]
        OA[("OpenAlex API")]
    end
    subgraph Pipeline["Command-line pipeline"]
        S1["1. Profile discovery"]
        S2["2. Works harvesting"]
        S3["3. Enrichment"]
        S4["4. Schema migrations"]
    end
    DB[("MongoDB Atlas")]
    WEB["5. Web application"]

    ORCID --> S1 --> DB
    ORCID --> S2 --> DB
    OA --> S3 --> DB
    DB <--> S4
    DB --> WEB
```

1. Query ORCID for researcher profiles associated with the target institution and store them.
2. Retrieve the scholarly works of each stored researcher.
3. Enrich works that carry a DOI with OpenAlex metadata.
4. Run the schema migrations that prepare the data for analysis.
5. Explore the data through the web application or the report script.

Every stage communicates with the others exclusively through the database. Each stage can therefore be paused, resumed, or re-executed independently. The web application only reads from the database and never contacts ORCID or OpenAlex.

---

## The Dataset at a Glance

On 17 October 2026 the database held 5,386 researcher profiles, of which 5,094 are affiliated with UAEH, and 34,662 work records describing 21,374 distinct works. 17,701 of these works have at least one UAEH author. The difference between records and works is explained in [Work Identity and Affiliation](https://github.com/AshleyTRS/orcid-project/wiki/Work-Identity-and-Affiliation).

---

## Intended Audience

This project is intended for academic evaluation, institutional research offices, and technical reviewers.

The documentation emphasizes architectural clarity, explicit design decisions, and reproducible execution in order to facilitate technical assessment.

---

## Navigation

**Getting started**

- [Installation and Environment Configuration](https://github.com/AshleyTRS/orcid-project/wiki/Installation-and-Environment-Configuration)
- [Usage Guide](https://github.com/AshleyTRS/orcid-project/wiki/Usage-Guide)

**Design**

- [Project Architecture](https://github.com/AshleyTRS/orcid-project/wiki/Project-Architecture)
- [Database Design](https://github.com/AshleyTRS/orcid-project/wiki/Database-Design)
- [Work Identity and Affiliation](https://github.com/AshleyTRS/orcid-project/wiki/Work-Identity-and-Affiliation)

**Pipeline stages**

- [Data Enrichment](https://github.com/AshleyTRS/orcid-project/wiki/Data-Enrichment)
- [Data Preparation and Migrations](https://github.com/AshleyTRS/orcid-project/wiki/Data-Preparation-and-Migrations)

**Presentation**

- [Web Application and API](https://github.com/AshleyTRS/orcid-project/wiki/Web-Application-and-API)
- [Co-authorship Network](https://github.com/AshleyTRS/orcid-project/wiki/Co-authorship-Network)

**Operations**

- [Testing and Verification](https://github.com/AshleyTRS/orcid-project/wiki/Testing-and-Verification)
- [Backup and Restoration](https://github.com/AshleyTRS/orcid-project/wiki/Backup-and-Restoration)

Each section of this Wiki provides progressively deeper technical detail regarding the system's implementation and design decisions. The repository's [README](https://github.com/AshleyTRS/orcid-project/blob/master/README.md) and [documentation index](https://github.com/AshleyTRS/orcid-project/blob/master/DOCUMENTATION_INDEX.md) contain the complete reference material.
