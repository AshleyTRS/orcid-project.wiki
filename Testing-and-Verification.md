# Overview

The system is verified at two levels. Consistency checks show that the rules are applied as written: an automated unit test suite for the data preparation logic, browser verification of the web pages during development, and checks of the data itself after each migration. Validation checks show whether the rules are correct, by comparing their output with independent evidence: DOIs for work identity, ORCID-supplied identifiers for contributor linking, and OpenAlex authorships for the affiliation flag. This page describes each of them and how to run them.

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

These checks show that the rules are applied consistently. They do not show that the rules are correct, which is the purpose of the validation checks below.

---

# Validation of the Matching Rules

Two automatic checks compare the matching rules with an independent identifier, using the measures of Xu et al. (2020): pairwise precision and recall, **lumping** (the share of produced clusters that mix two or more reference works) and **splitting** (the share of reference works with several records that the rules divide). Both are computed by one read-only script:

```bash
python -m scripts.validate_matching
```

The script writes its results to `reports/validation.json`. V2 reads the backup of 19 March 2026 (`backups/orcid_discovery_backup_pymongo_20260319_190413/works.json`); another backup can be given with `--backup`. The figures below were computed on 25 October 2026.

```mermaid
flowchart TD
    subgraph V1["V1: work identity"]
        A1["Records with exactly one self DOI<br/>25,057 records"] --> A2["Reference: one work per DOI<br/>13,386 works"]
        A1 --> A3["Remove every identifier<br/>and the ORCID group"]
        A3 --> A4["Cluster with the title rules alone"]
        A2 & A4 --> A5["Pairwise precision and recall,<br/>lumping, splitting"]
    end
    subgraph V2["V2: contributor linking"]
        B1["Backup of 19 March 2026<br/>(before the first migration)"] --> B2["13,572 contributor iDs,<br/>all supplied by ORCID"]
        B2 --> B3["Hide each iD and apply<br/>the name rule"]
        B3 --> B4["Compare predicted and hidden iD:<br/>precision, recall"]
    end
```

## V1: Work Identity Against DOIs

The 25,057 records with exactly one self DOI were selected, and their DOIs defined 13,386 reference works. Every identifier and the ORCID group were then removed from these records, because ORCID groups are derived from identifiers, and the stripped records were clustered with the title rules alone. The result estimates how accurately the title rules cluster the 9,553 records without a DOI, under the assumption that their titles are of similar quality.

| Measure | Value |
| --- | --- |
| Records with one self DOI / reference works | 25,057 / 13,386 |
| Clusters produced by the title rules | 13,841 |
| Pairs sharing a DOI / pairs joined by the rules / correct pairs | 24,079 / 23,691 / 22,754 |
| Pairwise precision / recall / F1 | 96.0% / 94.5% / 95.3% |
| Lumping: clusters mixing two or more DOIs | 162 of 13,841 (1.2%) |
| Splitting: reference works divided by the rules | 541 of 5,918 (9.1%) |

The reference is slightly strict. With identifiers removed, the guard that prevents a title link between two DOI-bearing works cannot act, and two records of one publication with different DOIs count as an error.

## V2: Contributor Linking Against ORCID-Supplied Identifiers

The backup of 19 March 2026 was made before the first migration ran, so every contributor iD in it came from ORCID itself and can serve as labeled data (Kim & Owen-Smith, 2021). Each iD was hidden, the name rule was applied with the current index of 5,326 unambiguous names, and the predicted iD was compared with the hidden one. Precision is the share of correct predictions; recall is measured over the contributors whose iD belongs to a stored profile, since only those can be linked.

| Measure | All entries | Excluding the record owner |
| --- | --- | --- |
| Contributor entries with an ORCID-supplied iD | 13,572 | 8,483 |
| Whose iD belongs to a stored profile | 8,282 | 3,193 |
| Linked by the name rule | 6,423 | 2,254 |
| Correct / incorrect | 6,395 / 28 | 2,227 / 27 |
| Precision | 99.6% | 98.8% |
| Recall over stored profiles | 77.2% | 69.8% |

A further 120 entries carried one of the 30 ambiguous names and were left unlinked by design. The recall reflects the rule's exclusion of names credited by initials or in a different order.

## Linked Authors per Work

The same script reports the number of linked ORCID authors per UAEH work of 2020 to 2026. The median work has 1 linked author, the 99th percentile 8 and the maximum 231. The 18 works with more than 10 linked authors produce 59.4% of all author-pair incidences, and the single work with 231 authors produces 51.1%, which is why collaboration indicators are also reported for works with at most 10 linked authors.

---

# OpenAlex Cross-Check of the Affiliation Flag

The affiliation flag rests on the institutions of the ORCID profile. It was checked against the institution that OpenAlex records on each publication:

```bash
python -m scripts.crosscheck_affiliation fetch     # request authorships, resumable
python -m scripts.crosscheck_affiliation analyze   # compute agreement offline
```

Authorships are not stored in the project database, so `fetch` requests them anew: the UAEH works of 2020 to 2026 with a DOI (7,174 works) were requested in 72 filtered requests of up to 100 DOIs, keeping only the DOI and the authorships. Responses are cached in `reports/crosscheck_affiliation/`. For each work, the authorship of each UAEH researcher is located by ORCID iD, not by name, and agrees with the flag when its institutions include UAEH, identified by its OpenAlex identifier (`I104854061`) and not by the name text. The check was run on 25 October 2026.

```mermaid
flowchart TD
    A["UAEH works 2020 to 2026 with a DOI<br/>7,174"] --> B{"Found in OpenAlex?"}
    B -- "no: 201" --> X1["Not compared"]
    B -- "yes: 6,973" --> C["Pairs of a UAEH researcher and a work<br/>12,804"]
    C --> D{"Researcher's ORCID iD<br/>in the authorships?"}
    D -- "no: 540" --> X2["Not compared"]
    D -- "yes: 12,264" --> E{"Institutions of<br/>that authorship"}
    E -- "include UAEH: 9,075" --> F1["Agrees"]
    E -- "other only: 2,243" --> F2["Disagrees"]
    E -- "none: 946" --> X3["Not compared"]
```

| Measure | Value |
| --- | --- |
| Works with a DOI / found in OpenAlex | 7,174 / 6,973 (97.2%) |
| Works with at least one authorship at UAEH | 4,617 of 6,973 (66.2%) |
| Pairs of a UAEH researcher and a work | 12,804 |
| Pairs whose researcher appears in the OpenAlex authorships | 12,264 (95.8%) |
| Authorship at UAEH / other institutions only / no institution | 9,075 / 2,243 / 946 |
| Agreement among pairs with an institution | 9,075 of 11,318 (80.2%) |
| Matched researchers with an institution, placed at UAEH on at least one work | 1,522 of 1,789 (85.1%) |

The two sources measure different things. ORCID gives the affiliations a researcher listed at harvest time, whereas OpenAlex gives the affiliation printed on each publication, so a researcher who published elsewhere before joining UAEH, or a student who published with another institution, disagrees without being wrongly flagged. OpenAlex's own parsing of affiliation strings is a further source of disagreement. The flag therefore agrees with publication-level evidence for most researchers, although it cannot replace that evidence. The flag was not checked manually.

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
- The validation checks need data that the repository does not contain: V2 needs a backup taken before the first migration, and the cross-check needs network access to OpenAlex. Their results describe the data of 25 October 2026 and change if the data are harvested again.
- The affiliation flag has no manual validation; the OpenAlex cross-check covers only works with a DOI.
