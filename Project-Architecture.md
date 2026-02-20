# Project Architecture

## 1. Architectural Overview

The ORCID Institutional Data Harvesting System is implemented as a script-driven, modular data harvesting architecture.  
The system interacts exclusively with the ORCID Public API and persists harvested data in a cloud-hosted MongoDB Atlas database.

The architecture is organized into distinct layers in order to ensure separation of concerns, extensibility, and reproducibility. Each layer encapsulates a specific responsibility within the data acquisition pipeline.

The system operates as a continuously running harvester that can be paused and resumed without data loss. State is preserved in the database to enable incremental processing.

---

## 2. High-Level Architectural Model

The system follows a layered architecture composed of:

- **Entry Point Layer (Scripts)**
- **Logic Layer (Orchestration and Harvesting)**
- **Client Layer (API Communication)**
- **Storage Layer (MongoDB Atlas Persistence)**

All layers are loosely coupled, and dependencies are injected explicitly to maintain modularity.

---

## 3. Conceptual System Diagram

```mermaid
flowchart LR
    A[Execution Scripts] --> B[Logic Layer]
    B --> C[ORCID Client Layer]
    C --> D[ORCID Public API]
    B --> E[Storage Layer]
    E --> F[(MongoDB Atlas)]
