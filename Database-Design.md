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

The `discovered_at` field records when the profile was identified, while the harvested field tracks processing state.