# Overview

The pipeline never deletes documents, but the schema migrations update tens of thousands of documents in bulk. A backup should therefore be taken before running the migrations or any other operation that modifies many documents. Two scripts back up the database named by `DB_NAME` in `.env`. Both write to a timestamped subdirectory of `backups/` in the project root, which is excluded from version control, and both only read from the database.

| Script | Method | Format |
| --- | --- | --- |
| `scripts/db_dumps/dump_database.py` | MongoDB Database Tools (`mongodump`) | BSON with metadata |
| `scripts/db_dumps/dump_database_pymongo.py` | PyMongo | JSON, one file per collection |

---

# Choosing a Method

```mermaid
flowchart TD
    D{"Must the files be<br/>human-readable?"} -- yes --> C["dump_database_pymongo.py<br/>JSON, no external tools"]
    D -- no --> A{"Is mongodump installed<br/>or installable?"}
    A -- yes --> B["dump_database.py<br/>BSON, types and indexes preserved"]
    A -- no --> C
```

`dump_database.py` is the recommended method because it preserves BSON types and index definitions and restores with a single command. `dump_database_pymongo.py` serves environments without the MongoDB Database Tools, or cases in which the content must be read as text.

| Property | `mongodump` | PyMongo |
| --- | --- | --- |
| Speed on large collections | Higher | Lower |
| File size | Smaller (BSON) | Larger (JSON) |
| External dependency | MongoDB Database Tools | None |
| Human-readable | No | Yes |
| BSON types and indexes preserved | Yes | No |
| Restoration | `mongorestore` | Custom script |

---

# Backup and Restoration Flow

```mermaid
sequenceDiagram
    actor O as Operator
    participant S as Backup script
    participant D as MongoDB Atlas
    participant F as backups/ directory

    O->>S: python scripts/db_dumps/dump_database.py
    S->>D: mongodump --db=DB_NAME (or PyMongo find per collection)
    D-->>S: documents of every collection
    S->>F: write <DB_NAME>_backup_<timestamp>/
    S-->>O: backup path
    Note over O,D: migrations or other bulk changes run here
    opt restoration required
        O->>D: mongorestore (or custom insert script) from backups/
        O->>D: python -m src.data_migration.run_all to recreate indexes
    end
```

The diagram shows a backup taken before a modification and the optional restoration afterwards. Restoration is performed by the operator with the commands below.

---

# The `mongodump` Method

The MongoDB Database Tools must be installed and `mongodump` must be on the system path.

| Platform | Installation |
| --- | --- |
| Windows | Installer from <https://www.mongodb.com/docs/database-tools/installation/> |
| macOS | `brew install mongodb-database-tools` |
| Ubuntu or Debian | `sudo apt-get install mongodb-database-tools` (from the MongoDB package repository) |

```bash
python scripts/db_dumps/dump_database.py
```

```txt
backups/
  <DB_NAME>_backup_<YYYYMMDD_HHMMSS>/
    <DB_NAME>/
      works.bson
      works.metadata.json
      orcids.bson
      ...
```

The script invokes `mongodump --db=<DB_NAME> --out=<backup directory>` and does not write the connection string to its log. `mongodump` preserves every BSON type (for example `ObjectId` and dates) and the index definitions, produces compact files, and suits large databases.

---

# The PyMongo Method

This method requires nothing beyond the project dependencies.

```bash
python scripts/db_dumps/dump_database_pymongo.py
```

```txt
backups/
  <DB_NAME>_backup_pymongo_<YYYYMMDD_HHMMSS>/
    metadata.json          collection names and document counts
    works.json
    orcids.json
    works_metadata.json
    ...
```

The files are human-readable and require no external tools. JSON is larger than BSON and slower to produce for large collections. `ObjectId` values and dates are written as strings, index definitions are not saved, and restoration requires a script.

---

# Restoration

## From a `mongodump` Backup

```bash
# Entire database
mongorestore --uri="<MONGO_CONN>" --db=<DB_NAME> ./backups/<DB_NAME>_backup_<timestamp>/<DB_NAME>

# One collection
mongorestore --uri="<MONGO_CONN>" --db=<DB_NAME> --collection=works \
  ./backups/<DB_NAME>_backup_<timestamp>/<DB_NAME>/works.bson
```

Adding `--drop` replaces existing collections instead of inserting into them.

## From a PyMongo Backup

Identifiers and dates are restored as strings unless they are converted explicitly.

```python
import json
from pymongo import MongoClient

with open("backups/<backup directory>/works.json", encoding="utf-8") as f:
    documents = json.load(f)

client = MongoClient("<MONGO_CONN>")
client["<DB_NAME>"].works.insert_many(documents)
```

The indexes used by the application are recreated by `python -m src.data_migration.run_all`.

---

# Testing Against a Copy

A restored backup also serves as a test database. Restoring it under another name and pointing `DB_NAME` in `.env` to that name allows a changed migration to be executed and inspected without touching the production data (see [Data Preparation and Migrations](https://github.com/AshleyTRS/orcid-project/wiki/Data-Preparation-and-Migrations#changing-or-adding-a-migration)).

---

# Known Limitations

- Backups are written to the local filesystem of the machine that runs the script and are not copied elsewhere automatically.
- The PyMongo method loses BSON types and index definitions, so a database restored from it differs from the original until types are converted and the migrations are executed.
- Neither script runs on a schedule; a backup is taken only when the operator runs it.
