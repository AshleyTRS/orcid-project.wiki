# Overview

The records produced by harvesting and enrichment are not yet ready for analysis. A publication is stored once per ORCID work entry, the DOI is nested inside an array, OpenAlex metadata lives in a separate collection, co-authors are identified only by name, and the database contains researchers who merely mention the university. The `src/data_migration` package transforms these records into the analysis-ready form used by the analytics functions and the web application.

Each migration adds or corrects fields in `works` and `orcids`, or maintains indexes. The complete sequence is executed with:

```bash
python -m src.data_migration.run_all
```

The sequence should be executed after every harvest or enrichment run, before the data is analysed. It modifies the database named by `DB_NAME` in `.env`, so a backup should be created first (see [Backup and Restoration](https://github.com/AshleyTRS/orcid-project/wiki/Backup-and-Restoration)).

---

# Design Principles

The migrations follow four principles.

**Fixed order.** Later migrations read fields written by earlier ones, so the sequence is always executed through `run_all.py`, which calls them in a fixed order.

**Uniform interface.** Every migration is a function that receives the collections it needs and returns a status dictionary, either `{"status": "success", ...}` with counts, or `{"status": "error", "message": ...}`. The runner logs each result and continues after a failure. Because collections are passed in rather than opened inside the function, the unit tests can replace them with in-memory stand-ins.

**Idempotency.** Every migration can be executed again on data it has already processed without changing it. Most write only the documents whose values change, in bulk.

**Non-destructive changes.** Migrations add or update fields and indexes. No migration deletes documents. Duplicate records in particular are kept and linked through `work_key` rather than removed, because `put_code` is ORCID's identifier and a later harvest would recreate any deleted entry.

---

# Dependencies

```mermaid
flowchart TD
    H["Harvested works and profiles"]
    EN["OpenAlex enrichment<br/>(works_metadata)"]
    G["add_orcid_groups<br/>(prerequisite, ORCID API)"]
    S1["1. migrate_doi"]
    S2["2. merge_metadata"]
    S3["3. merge_open_access"]
    S4["4. enrich_institutions"]
    S5["5. link_contributors"]
    S6["6. add_work_key"]
    S7["7. flag_affiliation"]
    S8["8. add_author_count"]
    S9["9. create_indexes"]
    S10["10. drop_unused_indexes"]

    H --> G --> S1
    H --> S4 & S5 & S8
    S1 --> S2 & S3
    EN --> S2 & S3
    S1 --> S6
    G --> S6
    S5 --> S6 --> S7
    S1 & S2 & S3 & S4 & S5 & S6 & S7 & S8 --> S9 --> S10
```

The diagram shows which migration reads the output of which. Arrows point from a producer to a consumer. `add_orcid_groups` supplies the identifier relationships that `migrate_doi` and `add_work_key` read. `add_work_key` needs both the DOIs of step 1 and the contributor links of step 5, and `flag_affiliation` assigns flags per `work_key`, so it follows step 6. The numbered order of `run_all.py` is one order that satisfies every arrow.

---

# The Sequence

| Step | Migration | Reads | Writes |
| --- | --- | --- | --- |
| Prerequisite | `add_orcid_groups` | ORCID API | `works.orcid_group`, `works.external_ids[].relationship` |
| 1 | `migrate_doi` | `works.external_ids` | `works.doi` |
| 2 | `merge_metadata` | `works_metadata` | `works.concepts`, `works.keywords`, `works.topics` |
| 3 | `merge_open_access` | `works_metadata.open_access` | `works.is_oa`, `works.oa_url` |
| 4 | `enrich_institutions` | `orcids.institution_names` | `works.institutions` |
| 5 | `link_contributors` | `orcids` names, `works.contributors` | `works.contributors[].orcid_id` |
| 6 | `add_work_key` | `works`, `orcids` | `works.work_key`, `orcids.unique_works_count`, indexes |
| 7 | `flag_affiliation` | `orcids.institution_names`, `works` | `orcids.uaeh_affiliated`, `works.uaeh_work`, index |
| 8 | `add_author_count` | `works.contributors` | `works.author_count` |
| 9 | `create_indexes` | none | Indexes on `works` |
| 10 | `drop_unused_indexes` | none | Removes obsolete indexes |

## Prerequisite: `add_orcid_groups`

```bash
python -m src.data_migration.add_orcid_groups
```

ORCID groups a researcher's entries that share a self identifier, and marks each external identifier as `self` (it identifies the work) or `part-of` (the ISSN of the journal, or the ISBN or DOI of the containing book). Works harvested before October 2026 lack both values. This migration fetches each researcher's work summaries, with one ORCID request per researcher, and stores the group as `orcid_group` (the owner's ORCID iD and the smallest `put_code` of the group) and the relationship on each entry of `external_ids`.

It is not part of `run_all.py` because it calls the ORCID API, using `ACCESS_TOKEN`. Works harvested later already carry both values, so the migration is needed only once for older data. Records that are no longer on the researcher's ORCID record are counted and left unchanged. The status is `partial` when the request for some researchers failed; their iDs are listed in `failed_authors`, and a repeated execution retries them.

## 1. `migrate_doi`

Copies the first DOI of `external_ids` whose relationship is `self` into a top-level `doi` field, so that DOIs can be indexed and matched without traversing the array. A DOI marked `part-of`, such as the DOI of the book that contains a chapter, is skipped, and a stored `doi` without a self DOI behind it is removed. Identifiers stored before relationships were recorded count as `self`. The value is copied as stored; normalization for matching takes place in `add_work_key`.

## 2. `merge_metadata`

For each work with a DOI, copies `concepts`, `keywords` and `topics` from the matching `works_metadata` document, so that queries can filter and group by subject without joining collections. Works without a DOI, and works whose DOI was not found in OpenAlex, receive no metadata.

## 3. `merge_open_access`

For each work with a DOI, copies `is_oa` and, when present, `oa_url` from the `open_access` object of the matching `works_metadata` document. The metadata is read in one query and only changed works are written, in bulk. The step takes about 3 seconds, and a repeated execution writes nothing.

## 4. `enrich_institutions`

Copies the affiliations listed on the record owner's ORCID profile (`institution_names`) into each work as `institutions`, an array of objects with a `name` field. This allows the institute filter to run against the works collection alone. The field describes the researcher's affiliations at harvest time, not the affiliation stated on the publication.

## 5. `link_contributors`

ORCID lists co-authors by their credited name, and only occasionally with their ORCID iD. This migration builds a map from the normalized full names of stored profiles to ORCID iDs and assigns the matching ORCID iD to contributors that have none. Both sides are normalized by `src/works/names.py`: accents are removed, case is folded, hyphens and commas become spaces, and other punctuation is dropped, so "García-López" and "Garcia Lopez" match.

Three rules prevent incorrect links:

- A name shared by two or more profiles is ambiguous and is not used. The data contains 30 such names, each shared by two profiles; in most pairs both profiles share an affiliation and one lists no works, which indicates one researcher holding two ORCID iDs.
- A contributor that already carries an ORCID iD is never changed.
- Matching requires the complete normalized name.

Before October 2026 the two sides were normalized differently, so names with accents or hyphens never matched. Applying the correction on 3 October 2026 produced the following changes:

| Measure | Before | After |
| --- | --- | --- |
| Contributor entries linked to a profile | 19,961 | 37,601 |
| Work records with a linked contributor | 9,710 | 15,444 |
| Profiles linked as a contributor | 1,561 | 2,236 |
| Profiles with accented or hyphenated names linked | 688 of 2,822 (24.4 percent) | 1,363 of 2,822 (48.3 percent) |
| Profiles with unaccented names linked | 873 of 2,564 (34.0 percent) | 873 of 2,564 (34.0 percent) |

All new links concern profiles with accented or hyphenated names, which confirms that the correction removed the bias against them without creating links elsewhere.

Validated against contributor iDs supplied by ORCID (validation V2), the name rule assigned the correct iD in 99.6% of its links and recovered 77.2% of the contributors whose iD belongs to a stored profile (see [Testing and Verification](https://github.com/AshleyTRS/orcid-project/wiki/Testing-and-Verification#v2-contributor-linking-against-orcid-supplied-identifiers)).

## 6. `add_work_key`

Clusters all works documents into works and stores the cluster's name as `work_key`. It also creates the indexes `work_key` and (`orcid_id`, `work_key`) on `works` and (`unique_works_count` descending, `orcid_id`) on `orcids`, and recomputes `orcids.unique_works_count`. Clusters span researchers, so keys are always computed over the whole collection. Only documents whose key or count changes are written. The status reports the number of documents, distinct works and duplicate documents. The clustering rules are explained in [Work Identity and Affiliation](https://github.com/AshleyTRS/orcid-project/wiki/Work-Identity-and-Affiliation#work-identity).

## 7. `flag_affiliation`

Sets `orcids.uaeh_affiliated` from each researcher's `institution_names`, then sets `works.uaeh_work` on every record of each work that an affiliated researcher owns or is linked to as a contributor. It also creates the index (`uaeh_affiliated`, `unique_works_count` descending, `orcid_id`) on `orcids`, which the researcher listing uses.

```bash
python -m src.data_migration.flag_affiliation --verify-live
```

With `--verify-live`, researchers whose stored institutions do not mention UAEH are first checked against their current ORCID record (employments, education, qualifications, invited positions, distinctions, memberships and services). The UAEH institutions found there are added to `institution_names` before flagging. This option issues one ORCID request per unmatched researcher. The rules are explained in [Work Identity and Affiliation](https://github.com/AshleyTRS/orcid-project/wiki/Work-Identity-and-Affiliation#uaeh-affiliation).

## 8. `add_author_count`

Stores the length of the `contributors` array as `author_count`, so that aggregations can filter and average by number of contributors without computing array sizes.

## 9. `create_indexes`

Creates the indexes used by the analytical queries on `works`: `doi`, `publication_year`, `type`, `author_count`, (`publication_year`, `type`), (`orcid_id`, `publication_year`), `contributors.orcid_id`, (`contributors.orcid_id`, `publication_year`), `institutions.name`, `topics.display_name`, `concepts.display_name` and `orcid_id`. Most are sparse, so documents without the field are not indexed.

## 10. `drop_unused_indexes`

Removes the index on `contributors.normalized_name`, which no query uses. Absent indexes are skipped.

---

# Execution

```mermaid
sequenceDiagram
    participant O as Operator
    participant R as MigrationRunner
    participant M as Migration function
    participant D as MongoDB

    O->>R: python -m src.data_migration.run_all
    R->>D: connect (MONGO_CONN, DB_NAME)
    loop steps 1 to 10
        R->>M: call with required collections
        M->>D: read, bulk write changed documents
        alt success
            M-->>R: {"status": "success", counts}
        else exception
            M-->>R: {"status": "error", "message"}
        end
        R->>R: log result, continue
    end
    R-->>O: summary, exit code 0 or 1
```

The runner calls each migration in turn and records its status. A failure is logged and the next step still runs; the process exits with code 1 if any step failed.

## Individual Migrations

Each module can be executed on its own, for example to repeat one step after a correction. The dependencies above must already be satisfied.

| Command | Runs |
| --- | --- |
| `python -m src.data_migration.add_orcid_groups` | `add_orcid_groups` |
| `python -m src.data_migration.migrate_doi` | `migrate_doi` |
| `python -m src.data_migration.enrich_institutions` | `enrich_institutions` |
| `python -m src.data_migration.link_contributors` | `link_contributors` |
| `python -m src.data_migration.add_work_key` | `add_work_key` |
| `python -m src.data_migration.flag_affiliation` | `flag_affiliation` |
| `python -m src.data_migration.add_author_count` | `add_author_count` |
| `python -m src.data_migration.create_indexes` | `create_indexes` |
| `python -m src.data_migration.drop_unused_indexes` | `drop_unused_indexes` |
| `python -m src.data_migration.merge_metadata` | `check_works_count` (see below) |

Steps 2 and 3 are defined in the module `merge_metadata` and have no command of their own; they run as part of the sequence.

## Maintenance Function

`check_works_count(orcids, works)` in `merge_metadata.py` sets `orcids.works_count` to the number of stored records of each profile and then recomputes `unique_works_count` for every researcher. It is executed with `python -m src.data_migration.merge_metadata`.

---

# Changing or Adding a Migration

A change to an existing migration should be applied in four steps:

1. Run the unit tests: `python -m pytest tests/data_migration/ -v`.
2. Create a backup.
3. Point `DB_NAME` in `.env` to a test copy of the database and execute the sequence.
4. Inspect the results, restore `DB_NAME`, and execute the sequence against the production database.

A new migration requires:

1. A module `src/data_migration/<name>.py` with a function that receives the required collections and returns a status dictionary, and a `__main__` block if the step should be executable on its own.
2. Registration of the function in `MigrationRunner.run_all()` in `run_all.py`, at the position its dependencies require.
3. A test file `tests/data_migration/test_<name>.py`, and an update of `test_run_all.py`, which asserts the number of migrations (see [Testing and Verification](https://github.com/AshleyTRS/orcid-project/wiki/Testing-and-Verification)).
4. An update of the dependency diagram and the sequence table in this page and in the repository's [migration guide](https://github.com/AshleyTRS/orcid-project/blob/master/src/data_migration/README.md).

---

# Troubleshooting

| Symptom | Cause and remedy |
| --- | --- |
| `ModuleNotFoundError: No module named 'src'` | The command was executed outside the project root or without `-m`. Execute `python -m src.data_migration.<module>` from the project root. |
| `Missing MONGO_CONN or DB_NAME environment variables` | The `.env` file is absent or incomplete. |
| One step reports `error` and the others succeed | The runner continues after failures by design. Correct the cause given in the log and execute the failed step on its own, or the sequence again. |
| `add_orcid_groups` reports `partial` | Requests for some researchers failed; their iDs are listed in `failed_authors`. Execute the migration again. |
| Unique works counts are outdated after a harvest | Execute the sequence, or `python -m src.data_migration.add_work_key`. |
| A researcher is missing from every listing | The researcher is not flagged as affiliated. Check `institution_names`, or execute `flag_affiliation --verify-live`. |
| Open-access buttons do not reflect a new enrichment | Execute the sequence, which includes `merge_open_access` as step 3. |

---

# Known Limitations

- Contributor linking compares complete normalized names. A contributor credited in another form (for example "Ramírez-Cruz, E.S.", or with initials or inverted order) remains unlinked, and a researcher outside the stored profiles with exactly the name of a stored researcher would be linked to that researcher.
- `institutions` and `uaeh_affiliated` reflect the affiliations on the researcher's ORCID profile at harvest time, not the affiliation stated on each publication, and do not record changes over time.
- The migrations are not wrapped in transactions. A step that fails part-way leaves the documents it has already written updated; re-executing the step completes it.
