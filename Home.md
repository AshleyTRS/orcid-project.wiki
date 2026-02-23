Welcome to the orcid-project wiki!

# ORCID Data Harvesting System

## Overview

This project implements a modular, API-based system for the retrieval, processing, and storage of researcher profiles and their publications from the ORCID public API.  

The system is designed to support institutional-level analysis by enabling targeted harvesting of researcher data associated with a specific academic institution. It provides a structured workflow that separates data acquisition, transformation, and persistence into clearly defined components.

The primary objective of the system is to reduce the operational overhead associated with extracting institution-specific information from a globally aggregated platform such as ORCID.

---

## Problem Context

ORCID functions as a global registry of researcher identifiers and research or scholarly contributions. While this global scope ensures comprehensive coverage, it also introduces significant complexity when attempting to isolate data relevant to a single research institution.

Institutional reporting, research evaluation, and analytics require:

- Identification of researchers affiliated with the institution  
- Retrieval of associated scholarly works  
- Structured storage of harvested data  
- Reproducible execution of the data collection process  

This system addresses these requirements through a controlled and extensible harvesting workflow.

---

## System Objectives

The project is guided by the following objectives:

1. **Institution-Centric Data Collection**  
   Enable independent institutions to collect data relevant to their own researchers.

2. **Modular Architecture**  
   Separate API interaction, data parsing, data harvesting logic (querying and segmentation), and database operations.

3. **Reproducibility**  
   Ensure that the data harvesting process can be re-executed under controlled conditions.

4. **Cloud-Based Persistence**  
   Store all persistent data in a managed MongoDB Atlas instance, avoiding local storage dependencies.

5. **Scalability and Extensibility**  
   Facilitate future expansion, including additional filters, data enrichment, or analytics modules.

---

## Core Components

The project is structured around the following high-level components:

- **Search Client**  
  Interfaces with the ORCID API to identify researcher profiles. 

- **Researcher Profiles Collector Module**
  Orchestrates the processes associated with retrieving, collecting, parsing, and storing researcher profiles. 

- **Work Harvesting Module**  
  Retrieves scholarly works associated with stored ORCID identifiers.

- **API Response Parser**
  Analyzes and tokenizes responses retrieved from the the ORCID database.

- **Storage Layer**  
  Handles persistence operations using MongoDB Atlas.

- **Execution Scripts**  
  Provide clear entry points for each stage of the workflow.

Each component is designed to operate independently while contributing to a unified data pipeline.

---

## High-Level Workflow

1. Query ORCID for researcher identifiers associated with the target institution.
2. Store researcher metadata in the database.
3. Retrieve scholarly works for each stored researcher.
4. Persist structured work data in MongoDB.
5. Enable re-execution or incremental updates when necessary.

This process ensures controlled data acquisition while maintaining traceability and modularity.

---

## Intended Audience

This project is intended for academic evaluation, institutional research offices, and technical reviewers.

The documentation emphasizes architectural clarity, explicit design decisions, and reproducible execution in order to facilitate technical assessment.

---

## Navigation
 
- [Project Architecture](https://github.com/AshleyTRS/orcid-project/wiki/Project-Architecture)
- [Installation and Environment Configuration](https://github.com/AshleyTRS/orcid-project/wiki/Installation-and-Environment-Configuration)
- [Usage Guide](https://github.com/AshleyTRS/orcid-project/wiki/Usage-Guide)
- [Database Design](https://github.com/AshleyTRS/orcid-project/wiki/Database-Design)

Each section of this Wiki provides progressively deeper technical detail regarding the system’s implementation and design decisions.
