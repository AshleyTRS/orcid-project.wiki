# Overview

This document describes how to operate the ORCID harvesting system in a reproducible and transparent manner. The system is designed for continuous execution with pause and resume capabilities, and follows a staged harvesting workflow.

The intended audience includes academic evaluators, institutional research offices, and technical reviewers. The guide emphasizes clarity of execution, expected system behavior, and runtime characteristics.

The harvesting process consists of two primary phases:

1. Discovery of ORCID researcher profiles

2. Retrieval of scholarly works associated with stored ORCID records

An optional reset operation allows reprocessing of researcher work metadata without repeating profile discovery.

---

# Operational Model

The system is designed as a continuously running pipeline. It processes partitions in a queue-based breadth-first manner until all partitions have been evaluated. The execution can be safely interrupted and resumed because processing state is persisted in the database.

Partitioning ensures that ORCID API result limits are respected. If a search query exceeds the API threshold (10,000 results), it is recursively subdivided until each partition falls within acceptable bounds.

All API interactions include controlled delay intervals to respect ORCID rate limits. These delays directly influence total runtime and are discussed in detail below.

---

# Typical Execution Workflow

A standard execution follows these steps:

1. Configure the development environment and activate the virtual environment.

2. Configure environment variables in the .env file.

3. Run the ORCID profile harvesting process.

4. Run the works harvesting process.

5. Analyze the database.

6. Optionally reset harvested state if reprocessing is required.

Partitioning is handled internally by the query partition model and requires no manual intervention.

---

# Script Execution

All scripts must be executed from the project root directory to ensure correct module resolution.