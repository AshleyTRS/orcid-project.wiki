# Overview

The system is verified in three ways: an automated unit test suite for the data preparation logic, browser verification of the web pages during development, and checks of the data itself after each migration. This page describes each of them and how to run the unit tests.

---

# Unit Test Suite

The project contains 138 unit tests in three locations. They replace MongoDB with in-memory stand-ins, so they require no database connection and no network access. The complete suite runs in under one second.

| Location | Tests | Subject |
| --- | --- | --- |
| `tests/data_migration/` | 124 | Schema migrations in `src/data_migration/` and work identity in `src/works/work_key.py` |
| `tests/coauthorship/` | 6 | Constellation details in `src/coauthorship/constellation.py` |
| `tests/test_affiliation.py` | 8 | UAEH affiliation rules in `src/orcid/affiliation.py` and the `flag_affiliation` migration |

The tests verify transformation logic: the fields written, the handling of missing and malformed values, error reporting, the clustering and affiliation rules, and the orchestration of the migration sequence. They do not verify behaviour that depends on a real MongoDB server, such as index usage or the evaluation of complex aggregation pipelines.

```mermaid
flowchart LR
    subgraph Tests
        T1["tests/data_migration/test_*.py"]
        T2["tests/coauthorship/test_constellation.py"]
        T3["tests/test_affiliation.py"]
    end
    subgraph Doubles["Test doubles"]
        C["conftest.py<br/>mock_collection, sample documents"]
        P["unittest.mock.patch<br/>bulk writes and pipelines"]
        F["FakeDB, FakeCollection<br/>(in test_constellation.py)"]
        M["MagicMock collections"]
    end
    subgraph Code["Code under test"]
        S1["src/data_migration/*"]
        S2["src/works/work_key.py"]
        S3["src/coauthorship/constellation.py"]
        S4["src/orcid/affiliation.py"]
    end

    T1 --> C & P
    T1 --> S1 & S2
    T2 --> F --> S3
    T3 --> M --> S4
    T3 --> S1
```

The migration tests rely on the shared fixtures in `conftest.py` and patch the functions that issue bulk writes or aggregation pipelines. The constellation tests define their own minimal database stand-in, and the affiliation tests use `MagicMock` collections. The work identity rules are pure functions and are tested without any double. This is possible because every migration receives its collections as arguments instead of opening a connection itself.

---

# Running the Tests

The tests require `pytest`, and coverage reports additionally require `pytest-cov`:

```bash
pip install pytest pytest-cov
```

All commands are executed from the project root with `python -m pytest`, which places the project root on the module search path so that `src` can be imported.

| Purpose | Command |
| --- | --- |
| Run all unit tests | `python -m pytest tests/data_migration/ tests/coauthorship/ tests/test_affiliation.py -v` |
| Run one file | `python -m pytest tests/data_migration/test_add_work_key.py -v` |
| Run one class or test | `python -m pytest tests/data_migration/test_migrate_doi.py::TestMigrateDOI -v` |
| Run tests matching a name | `python -m pytest tests/data_migration/ -k "doi" -v` |
| Show output of `print` | add `-s` |
| Coverage report | `python -m pytest tests/data_migration/ tests/coauthorship/ tests/test_affiliation.py --cov=src.data_migration --cov=src.works.work_key --cov=src.orcid.affiliation --cov=src.coauthorship.constellation --cov-report=html` |

Expected result of the complete run:

```txt
138 passed in 0.56s
```

The coverage report is written to `htmlcov/index.html`.

**The unit test locations must always be named explicitly.** The other files in `tests/` (`test_mongo_conn.py`, `test_unique_dois.py`, `get_orcid.py`, `harvest_works_test.py`, `search_orcids_test.py`) are manual scripts that connect to the configured database or to the ORCID API when imported. Running `pytest tests/` would execute them.

---

# Test Files

| File | Tests | Subject |
| --- | --- | --- |
| `data_migration/test_migrate_doi.py` | 7 | Extraction of the DOI from `external_ids` into `doi` |
| `data_migration/test_merge_metadata.py` | 6 | Copying of OpenAlex `concepts`, `keywords` and `topics` into works |
| `data_migration/test_merge_open_access.py` | 5 | Copying of open-access status and location; unchanged data writes nothing |
| `data_migration/test_enrich_institutions.py` | 5 | Copying of ORCID affiliations into works as `institutions` |
| `data_migration/test_link_contributors.py` | 22 | Shared name normalization, ambiguous names, preservation of existing links |
| `data_migration/test_add_orcid_groups.py` | 9 | Parsing of ORCID work groups, backfill of `orcid_group` and relationships, groups stored by the harvester |
| `data_migration/test_add_work_key.py` | 37 | Work identity rules and the `add_work_key` migration |
| `data_migration/test_add_author_count.py` | 8 | Computation of `author_count` |
| `data_migration/test_create_indexes.py` | 11 | Creation of single, compound and sparse indexes |
| `data_migration/test_drop_unused_indexes.py` | 7 | Removal of obsolete indexes and handling of absent ones |
| `data_migration/test_run_all.py` | 7 | Execution order, result reporting and continuation after failures |
| `coauthorship/test_constellation.py` | 6 | Connected components; members, pairs and shared works; member counts and names; focus researcher listed first; unknown researcher |
| `test_affiliation.py` | 8 | Recognition of UAEH spellings and exclusion of other Hidalgo institutions; flagging of researchers and works; live check; error status |
| Total | 138 | |

The work identity tests form the largest group, because the clustering rules determine every count in the system. They verify DOI and title normalization, provisional keys, every linking rule and guard (year tolerance, shared Scopus identifiers across researchers, ORCID groups with similar titles, part-of identifiers, records listing many DOIs, typing errors, numbers and Roman numerals, different DOIs never merging on title), that keys are independent of input order, and the aggregation stages that keep one document per work.

## Fixtures

`tests/data_migration/conftest.py` provides an in-memory `mock_collection` that supports `find`, `insert_one` with duplicate key detection, `update_one` with upsert, `count_documents`, a subset of `aggregate`, and index management; a factory for further collections; and sample documents with the structure of the production collections. Documents and indexes are held in `mock_collection._documents` and `mock_collection._indexes`, which tests may inspect directly:

```python
def test_doi_is_extracted(mock_collection):
    mock_collection._documents[1] = {
        "_id": 1,
        "external_ids": [{"type": "doi", "value": "10.1000/test"}],
    }

    result = migrate_doi(mock_collection)

    assert result["status"] == "success"
```

When a new migration is added, a test file `test_<migration>.py` must cover the fields written, missing or malformed input, and the error status, and `test_run_all.py::TestMigrationRunner::test_run_all_migrations_success` must patch the new migration and update its expected totals, which currently assert ten migrations.

---

# Browser Verification

During development the pages were exercised in Google Chrome through Playwright: search by button and keyboard, every filter, pagination, rapid mode changes, markup injected into queries, network generation, navigation to collaboration pages and back, the author pages with their filters and deep links, and layouts at a width of 375 pixels. These scripts are not part of the repository.

---

# Data Checks

The work identity and affiliation migrations were verified against the production data in three ways:

- **Re-execution.** A second execution of each migration changed no document, which confirms idempotency.
- **Agreement between pages.** For a sample of researchers, the count on the search page, the profile statistics and the length of the works list were compared and found equal.
- **Inspection of individual publications.** The records of selected publications were inspected to confirm that they share one `work_key`, for example the four records of DOI `10.1016/j.hydromet.2020.105456` on two researchers' profiles.

Changes with a large effect were applied only after a complete backup, and their effect was measured before and after (see the contributor linking figures in [Data Preparation and Migrations](https://github.com/AshleyTRS/orcid-project/wiki/Data-Preparation-and-Migrations#5-link_contributors)).

---

# Troubleshooting

| Symptom | Cause and remedy |
| --- | --- |
| `ModuleNotFoundError: No module named 'src'` | The tests were started with `pytest` from another directory. Run `python -m pytest` from the project root. |
| `ModuleNotFoundError: No module named 'pytest'` | Install `pytest` in the active virtual environment. |
| Tests attempt a database connection | `pytest` was run on `tests/` instead of the unit test locations. |
| `test_run_all_migrations_success` fails after adding a migration | The new migration is not patched in that test, or the expected total was not updated. |

---

# Known Limitations

- The harvesting, enrichment, analytics and Flask layers have no automated tests. The manual scripts in `tests/` connect to the live database or ORCID API and print their results, but contain no assertions.
- Aggregation pipelines are not evaluated by the in-memory stand-ins. Covering them requires integration tests against a MongoDB instance.
- The browser verification scripts are not part of the repository and are not repeatable automatically.
