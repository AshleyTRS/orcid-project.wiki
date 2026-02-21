# Installation and Environment Configuration

## Introduction

This section describes the technical requirements and configuration steps necessary to deploy and execute the ORCID Institutional Data Harvesting System. The system is designed to be reproducible across environments and relies on explicit configuration through environment variables rather than hardcoded credentials.

The harvesting workflow depends on three external components: the Python runtime environment, the ORCID Public API, and a cloud-hosted MongoDB Atlas database. Proper configuration of these components is required prior to execution.

---

## 2. System Requirements

The system requires Python version 3.12 or later. Execution has been tested with Python 3.13. Because the system interacts with the ORCID Public API and a remote MongoDB Atlas instance, a stable internet connection is necessary.

In addition, the user must obtain valid ORCID API credentials and create a MongoDB Atlas database instance prior to execution.

---

## 3. Repository Acquisition

The source code is hosted in a public version-controlled repository. To obtain a local copy of the project, clone the repository and navigate to the project root directory:

```bash
git clone https://github.com/AshleyTRS/orcid-project.git
cd orcid-project
