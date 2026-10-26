# Overview

This section describes the technical requirements and configuration steps necessary to deploy and execute the UAEH Researchers Network. The system is designed to be reproducible across environments and relies on explicit configuration through environment variables rather than hardcoded credentials.

The system depends on four external components: the Python runtime environment, the ORCID Public API, the OpenAlex API, and a cloud-hosted MongoDB Atlas database. Proper configuration of the Python environment, the ORCID credentials and the database is required prior to execution. OpenAlex requires no credentials.

---

# System Requirements

The system requires Python version 3.12 or later. Development and execution have been tested with Python 3.13.2. Because the system interacts with the ORCID and OpenAlex APIs and a remote MongoDB Atlas instance, a stable internet connection is necessary.

The project depends on the following third-party libraries, pinned in `requirements.txt`:

| Library | Version | Purpose |
| --- | --- | --- |
| `requests` | 2.32.5 | HTTP communication with the ORCID and OpenAlex APIs |
| `pymongo` | 4.16.0 | MongoDB access |
| `dnspython` | 2.8.0 | DNS resolution for MongoDB Atlas (`mongodb+srv://`) connection strings |
| `python-dotenv` | 1.2.1 | Loading of environment variables |
| `Flask` | 3.0.0 | Web application and HTTP API |
| `Flask-CORS` | 4.0.0 | Cross-origin request headers for the HTTP API |

The web pages load Chart.js 4.4.0 and D3.js 7 from public CDNs, so the browser that displays them also requires internet access.

The following tools are optional:

- `pytest` and `pytest-cov`, to run the unit tests (see [Testing and Verification](https://github.com/AshleyTRS/orcid-project/wiki/Testing-and-Verification)).
- The MongoDB Database Tools (`mongodump`, `mongorestore`), for binary backups (see [Backup and Restoration](https://github.com/AshleyTRS/orcid-project/wiki/Backup-and-Restoration)).

In addition, the user must obtain valid [ORCID API credentials](https://info.orcid.org/documentation/integration-guide/registering-a-public-api-client/) and create a MongoDB Atlas database instance prior to execution.

---

# Repository Acquisition

The source code is hosted in a public GitHub repository. To obtain a local copy of the project, clone the repository and navigate to the project root directory:

```bash
git clone https://github.com/AshleyTRS/orcid-project.git
cd orcid-project
```

All subsequent commands must be executed from the project root directory to ensure proper module resolution.

---

# Python Environment Configuration

The system should be executed within an isolated Python virtual environment. The use of a virtual environment ensures dependency isolation, prevents version conflicts with system-wide packages, and enhances reproducibility across machines.

On Windows systems, the virtual environment may be created and activated as follows:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1      # PowerShell
venv\Scripts\activate.bat        # Command Prompt
```

On Linux or macOS systems, activation is performed using:

```bash
python -m venv venv
source venv/bin/activate
```

Once the virtual environment is active, project dependencies must be installed using the provided requirements file:

```bash
pip install -r requirements.txt
```

This step installs all necessary third-party libraries required for API communication, database interaction, environment variable management and the web application.

---

# ORCID API Configuration

The system interacts exclusively with the ORCID Public API using machine-to-machine communication. Access to the API requires registration with ORCID and the acquisition of an access token via two-legged OAuth authorization.

To obtain an access token, a user must create a free ORCID account and register an application in the [ORCID developer tools](https://orcid.org/developer-tools). Using the assigned client credentials (client ID and client secret), a token may be requested directly from the ORCID API. The system requires a `/read-public` scope token in order to retrieve researcher profiles and associated works. Below is an example Python script to obtain the public access token for the ORCID API. Note that you must first add your client credentials to the `.env` file as `CLIENT_ID` and `CLIENT_SECRET`; these two variables are used only by this script.

```python
import requests
from dotenv import load_dotenv
import os

load_dotenv()

TOKEN_URL = "https://orcid.org/oauth/token"

CLIENT_ID = os.getenv("CLIENT_ID")
CLIENT_SECRET = os.getenv("CLIENT_SECRET")

payload = {
    "client_id": CLIENT_ID,
    "client_secret": CLIENT_SECRET,
    "grant_type": "client_credentials",
    "scope": "/read-public"
}

headers = {
    "Accept": "application/json"
}

response = requests.post(TOKEN_URL, data=payload, headers=headers)

if response.status_code == 200:
    token_data = response.json()
    print("Access token obtained!")
    print("Access token:", token_data["access_token"])
    print("Expires in:", token_data["expires_in"])
else:
    print("Failed to obtain token")
    print("Status code:", response.status_code)
    print(response.text)
```

The ORCID Public API enforces usage constraints, including limits on requests per second, burst capacity, and daily read quotas per client identifier. The client layer of the system incorporates rate limiting logic to remain compliant with these constraints. However, the user remains responsible for monitoring usage quotas associated with their credentials.

---

# OpenAlex API

The enrichment stage queries the public [OpenAlex](https://openalex.org/) works endpoint. OpenAlex requires no account or token, and no configuration is necessary. The client spaces its requests by 0.1 seconds, which keeps it within the published limit of ten requests per second.

---

# MongoDB Atlas Configuration

All persistent data generated by the pipeline is stored in MongoDB Atlas, a managed cloud database service. Apart from optional backups and reports, no application data is written to the local filesystem.

Prior to execution, a MongoDB Atlas cluster must be created and configured. The user must define a database and configure network access rules to allow connections from the execution environment. Database credentials must be generated and stored securely.

Collections and their indexes are created automatically on first use. No manual schema setup is required. The collections are described in [Database Design](https://github.com/AshleyTRS/orcid-project/wiki/Database-Design).

The use of a cloud-hosted database ensures that harvested data is environment-independent and accessible across execution sessions. This design choice also supports pause-and-resume functionality, as processing state is maintained in persistent storage.

---

# Environment Variables

System configuration is managed through environment variables defined in a `.env` file located in the project root directory. This approach ensures that sensitive credentials are not embedded directly in the source code and allows for environment-specific configuration without modifying application logic. The `.env` file is excluded from version control.

The `.env` file must contain the following variables:

```bash
ACCESS_TOKEN=<your-orcid-access-token>
MONGO_CONN=<your-mongo-db-connection-string>
DB_PASSWORD=<your-mongo-db-password>
DB_NAME=<your-mongo-db-name>
```

The `ACCESS_TOKEN` variable stores the ORCID API token required for authenticated requests. The `MONGO_CONN` variable defines the complete MongoDB Atlas connection string, including the user name and password. `DB_NAME` specifies the logical database in which collections will be created. `DB_PASSWORD` is listed for reference only: no module reads it, because the password is already part of `MONGO_CONN`.

Not every component requires every variable:

| Component | Variables read |
| --- | --- |
| Profile discovery and works harvesting | `ACCESS_TOKEN`, `MONGO_CONN`, `DB_NAME` |
| `add_orcid_groups` migration and `flag_affiliation --verify-live` | `ACCESS_TOKEN`, `MONGO_CONN`, `DB_NAME` |
| Enrichment, other migrations, web application, reports, backups | `MONGO_CONN`, `DB_NAME` |

Values may vary depending on the user's MongoDB Atlas configuration and ORCID credentials.

---

# Execution Overview

After environment configuration is complete, the system may be executed using the Python module interface. The command-line workflows are located in the `scripts` directory and in the `src/data_migration` package; the web application is started from `run.py`.

| Stage | Command |
| --- | --- |
| 1. Researcher profile discovery | `python -m scripts.harvest_orcids` |
| 2. Scholarly work harvesting | `python -m scripts.harvest_works` |
| 3. OpenAlex enrichment | `python -m scripts.enrich_data_openalex` |
| 4. Data preparation | `python -m src.data_migration.run_all` |
| 5. Web application | `python run.py` |

Profile discovery asks which seed query to use when it starts. Work harvesting assumes that researcher profiles have already been stored, and each later stage reads what the previous ones wrote. The stages are described in detail in the [Usage Guide](https://github.com/AshleyTRS/orcid-project/wiki/Usage-Guide).

To allow the works of every researcher to be retrieved again, the following command marks all profiles as not harvested. It does not delete any document:

```bash
python -m scripts.reset_orcids
```

**Execution must always be initiated from the project root directory.**

---

# Reproducibility Considerations

The system has been designed to support reproducible execution across environments. Dependency isolation through virtual environments with pinned versions, configuration via environment variables, and cloud-based persistence collectively ensure that the pipeline can be replicated without altering source code.

Because processing state is stored in MongoDB Atlas, every stage can be paused and resumed without reprocessing previously harvested data, and every migration can be executed again without changing data it has already processed.

This design supports long-running institutional data acquisition processes while maintaining operational stability.
