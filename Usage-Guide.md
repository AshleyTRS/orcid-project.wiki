# Overview

This document describes how to operate the UAEH Researchers Network in a reproducible and transparent manner. The pipeline is designed for continuous execution with pause and resume capabilities, and follows a staged workflow.

The intended audience includes academic evaluators, institutional research offices, and technical reviewers. The guide emphasizes clarity of execution, expected system behavior, and runtime characteristics.

The workflow consists of five stages:

1. Discovery of ORCID researcher profiles

2. Retrieval of scholarly works associated with stored ORCID records

3. Enrichment of works with OpenAlex metadata

4. Preparation of the data for analysis (schema migrations)

5. Presentation through the web application

An optional reset operation allows reprocessing of researcher work metadata without repeating profile discovery. Auxiliary scripts produce reports and database backups.

---

# Operational Model

The pipeline is designed as a sequence of independently restartable stages. Profile discovery processes partitions in a queue-based breadth-first manner until all partitions have been evaluated. Works harvesting processes every affiliated profile that has not yet been harvested. Enrichment processes every queued DOI that is still pending. Each of these stages can be safely interrupted and resumed because processing state is persisted in the database.

Partitioning ensures that ORCID API result limits are respected. If a search query exceeds the API threshold (10,000 results), it is recursively subdivided until each partition falls within acceptable bounds.

All API interactions include controlled delay intervals to respect ORCID and OpenAlex rate limits. These delays directly influence total runtime and are discussed in detail below.

The schema migrations and the web application do not contact any external API (with the single exception of the `add_orcid_groups` prerequisite and the `--verify-live` option of `flag_affiliation`).

---

# Typical Execution Workflow

A standard execution follows these steps:

1. Configure the development environment and activate the virtual environment.

2. Configure environment variables in the `.env` file.

3. Run the ORCID profile harvesting process.

4. Run the works harvesting process.

5. Run the OpenAlex enrichment process.

6. Create a backup of the database, then run the migration sequence.

7. Start the web application, or generate a report.

8. Optionally reset harvested state if reprocessing is required.

Partitioning, work identity, and affiliation flags are handled internally and require no manual intervention. The migration sequence should be executed after every harvest or enrichment run, before the data is analysed.

```mermaid
flowchart LR
    A["harvest_orcids"] --> B["harvest_works"] --> C["enrich_data_openalex"] --> D["backup"] --> E["run_all"] --> F["run.py"]
    E --> G["analyze_publications.py"]
```

---

# Script Execution

All scripts must be executed from the project root directory to ensure correct module resolution.

## Harvest ORCID Profiles

```bash
python -m scripts.harvest_orcids
```

When it starts, the script lists the available seed queries and waits for a number to be entered:

```txt
Select query
1. affiliation-org-name:("Universidad Autónoma del Estado de Hidalgo" OR "Universidad Autonoma del Estado de Hidalgo" OR "UAEH")
2. current-institution-affiliation-name:"Centro de Investigacion en Tecnologias de Informacion y Sistemas"
3. current-institution-affiliation-name:"Universidad Autónoma del Estado de Hidalgo" AND given-names:Ashley
4. current-institution-affiliation-name:"UAEH"
```

Option 1 is the institutional query. Options 2 to 4 are narrower queries used for testing. The seed queries are defined in `scripts/harvest_orcids.py`; another institution can be targeted by editing them.

This script:

- Retrieves ORCID researcher profiles using a partition-based search strategy.

- Recursively subdivides oversized partitions.

- Stores discovered ORCID profiles in the `orcids` collection, each flagged as UAEH-affiliated or not according to its listed institutions.

- Tracks partition processing state in the `partitions` collection.

After successful execution:

- The `orcids` collection should contain discovered researcher documents.

- The `partitions` collection should reflect completed processing (every partition with status `done`).

Profiles that are already stored are skipped, so the script can be executed again with a different seed query to add researchers.

---

## Harvest Scholarly Works

```bash
python -m scripts.harvest_works
```

This script:

- Iterates sequentially over stored ORCID records that are flagged as UAEH-affiliated and not yet harvested.

- Retrieves the list of work entries of each record, then each individual work, using the ORCID API.

- Inserts normalized `work` documents into the `works` collection.

- Applies a delay between requests to respect API limits.

- Marks each processed researcher as harvested and stores the number of stored records as `works_count`.

- At the end of the run, if any researcher was harvested, recomputes work identity (`work_key`), unique works counts, and UAEH work flags over the whole collection.

After successful execution:

- The `works` collection should be populated.

- ORCID documents should carry `harvested: true`, `works_harvested_at`, `works_count`, and an updated `unique_works_count`.

---

## Enrich Works with OpenAlex Metadata

```bash
python -m scripts.enrich_data_openalex
```

This script:

- Adds the distinct DOIs of all stored works to the `metadata_queue` collection. DOIs that are already queued are skipped.

- Requests OpenAlex metadata in batches of up to 25 DOIs.

- Normalizes each result (topics, concepts, keywords, open-access status, reconstructed abstract) and stores it in `works_metadata`.

- Marks each queued DOI as `done` or `failed`.

After successful execution:

- The `works_metadata` collection should contain one document per DOI found in OpenAlex.

- The `metadata_queue` collection should contain no `pending` tasks.

The metadata becomes visible in the works, and therefore in the web application, only after the migration sequence has been executed. See [Data Enrichment](https://github.com/AshleyTRS/orcid-project/wiki/Data-Enrichment).

---

## Prepare the Data for Analysis

Works harvested before October 2026 lack ORCID's grouping and identifier relationships. These are fetched once with the following command, which issues one ORCID request per researcher:

```bash
python -m src.data_migration.add_orcid_groups
```

The migration sequence is then executed:

```bash
python -m src.data_migration.run_all
```

The runner executes ten migrations in a fixed order, logs the result of each, and continues after a failure. The process exits with code 1 if any step failed. Every migration can be re-executed safely. A backup should be created first (see [Backup and Restoration](https://github.com/AshleyTRS/orcid-project/wiki/Backup-and-Restoration)).

After successful execution, the works carry the derived fields listed in [Database Design](https://github.com/AshleyTRS/orcid-project/wiki/Database-Design#the-works-collection). The individual migrations and their dependencies are described in [Data Preparation and Migrations](https://github.com/AshleyTRS/orcid-project/wiki/Data-Preparation-and-Migrations).

---

## Run the Web Application

```bash
python run.py
```

This starts the Flask development server in debug mode at `http://127.0.0.1:5000`. Python files and templates reload when they change, and `Ctrl+C` stops the server. The application offers the following pages:

| Page | Address | Content |
| --- | --- | --- |
| Search | `/` | Researcher and work search with filters and summary charts |
| Author profile | `/author/<orcid>` | Profile, statistics, top collaborators and works of one researcher |
| Author works | `/author/<orcid>/works` | The researcher's works filtered by topic, type, year and open access |
| Co-authorship network | `/network` | Filtered collaboration graph, built on request |
| Collaboration | `/network/collaboration?orcid=<orcid>&...` | Constellation of one researcher: members, pairs, shared works, topics |
| API viewer | `/json_view` | Raw JSON output of the co-authorship endpoint |

See [Web Application and API](https://github.com/AshleyTRS/orcid-project/wiki/Web-Application-and-API).

---

## Auxiliary Scripts

| Command | Purpose |
| --- | --- |
| `python scripts/analyze_publications.py` | Prints publication statistics and writes them to `reports/publication_analysis.json` |
| `python scripts/db_dumps/dump_database.py` | Creates a `mongodump` backup in `backups/` (requires the MongoDB Database Tools) |
| `python scripts/db_dumps/dump_database_pymongo.py` | Creates a JSON backup of every collection in `backups/` |
| `python -m scripts.validate_matching` | Validates work identity against DOIs (V1) and contributor linking against ORCID-supplied iDs (V2); writes `reports/validation.json` |
| `python -m scripts.crosscheck_affiliation fetch` then `analyze` | Cross-checks the UAEH affiliation flag against OpenAlex authorships; caches responses and results in `reports/crosscheck_affiliation/` |
| `python -m scripts.reset_orcids` | Marks all profiles as not harvested so that the works harvest retrieves their works again |
| `python scripts/coauthorship_api.py` | Earlier standalone network server, superseded by `run.py` |

The report contains publications per year, per institution and year, and per type; the researchers with the most works on their own record; the most frequent contributors; and a summary of the number of works, contributors per work, and year range. All figures count distinct UAEH works.

---

## Reset Harvested State

```bash
python -m scripts.reset_orcids
```

The reset sets `harvested` to `false` on every profile and removes `works_count` and `works_harvested_at`. It deletes no works. In the next works harvest, the unique index on (`orcid_id`, `put_code`) rejects every entry that is already stored, so only entries added to ORCID since the previous harvest are inserted. The reset is therefore the way to pick up new publications of known researchers, at the cost of one request per work entry on every record.

---

# Runtime Characteristics

System runtime depends primarily on:

- Number of ORCID search results

- Number of works per researcher

- Number of distinct DOIs

- API rate-limit delay

- Sequential execution model

## ORCID Profile Harvesting Runtime

During profile discovery, the delay is applied after each page request of up to 1000 results. For a total of `N` results, the number of required pages is approximately `N / 1000`. The delay cost is therefore proportional to the number of pages multiplied by `0.1` seconds. Each partition also issues one count request, which is not followed by a delay.

Approximate lower-bound runtime due solely to enforced delay:

- 10³ results → ~0.1 seconds

- 10⁴ results → ~1 second

- 10⁶ results → ~100 seconds

- 10⁸ results → ~10,000 seconds (~2.8 hours)

These estimates exclude network latency and database write overhead. In practice, total runtime will be moderately higher.

Partition subdivision adds computational overhead, but this cost is negligible compared to API interaction time.

---

## Works Harvesting

Works are retrieved sequentially per researcher. The client applies a delay of `0.1` seconds after each request, and the harvester applies a further `0.1` seconds after each work, so each work costs about `0.2` seconds of enforced delay. Each researcher also costs one record request (`0.1` seconds).

If:

- `R` = number of researchers

- `W` = average works per researcher

Total work requests ≈ `R × W`
Delay time ≈ `(R × W) × 0.2 + R × 0.1` seconds

Example estimates:

- 10 researchers × 20 works → ~41 seconds

- 1,000 researchers × 20 works → ~68 minutes

- 10,000 researchers × 20 works → ~11.4 hours

- 1,000,000 researchers × 20 works → ~47 days

For the current dataset, with 34,662 work records across 5,094 affiliated researchers, the enforced delay alone amounts to about two hours.

At large scales, the works harvesting phase dominates total runtime. The system is therefore optimized for institutional-scale datasets rather than global-scale harvesting.

---

## Enrichment

Enrichment issues one request per batch of 25 DOIs, followed by a delay of `0.1` seconds. For `D` distinct DOIs the enforced delay is about `(D / 25) × 0.1` seconds. The current dataset's 13,473 queued DOIs require 539 requests, or about one minute of enforced delay; network latency and database writes account for most of the actual runtime.

---

## Migrations

The migrations read and write the database in bulk and do not call external APIs. Their runtime is dominated by database round trips and grows linearly with the size of the collections. `merge_open_access`, for example, takes about 3 seconds on the current dataset, and a repeated execution writes nothing. The `add_orcid_groups` prerequisite issues one ORCID request per researcher and is subject to the same delay as works harvesting.

---

# Error Handling and Continuation

The system includes structured exception handling mechanisms. API errors are caught, warnings are printed to the console, and execution continues with remaining items. This design prevents total pipeline failure due to individual malformed records or transient network interruptions.

- During works harvesting, a failed work request is reported and the remaining works of the researcher are still retrieved. The researcher is nevertheless marked as harvested, so the missing work is retrieved only after a reset. A failure of the record request skips the researcher, who remains unharvested and is retried in the next run.
- During enrichment, a failed batch marks its DOIs as `failed` and the run continues. Failed tasks are not retried automatically.
- During the migrations, a failed step is reported and the remaining steps still run.

Because execution state is stored in the database, partial progress is preserved even if a script is terminated prematurely.

---

# Expected Database State After Execution

After execution of the profile harvesting script, the `orcids` collection should contain discovered researcher documents and the `partitions` collection should indicate completed processing.

After execution of the works harvesting script, the `works` collection should contain normalized scholarly work documents, each with a provisional `work_key`, and the corresponding ORCID records should be marked as harvested.

After execution of the enrichment script, the `works_metadata` collection should contain the OpenAlex record of each DOI found, and the `metadata_queue` collection should contain no pending tasks.

After execution of the migration sequence, the works should carry their DOI, OpenAlex classifications, open-access status, affiliations, contributor links, final `work_key`, UAEH flag and author count, and every researcher should carry an up-to-date `unique_works_count` and `uaeh_affiliated` flag.

---

# Operational Considerations

The pipeline is intentionally sequential to preserve simplicity, determinism, and API compliance. Parallelization is not implemented in order to avoid exceeding ORCID rate limits.

Runtime scales linearly with total API calls. Harvesting extremely large datasets may require extended continuous execution.

The web application runs on Flask's development server, performs no authentication, and is intended for use on a trusted network.

The system is best suited for institutional subsets, focused query scopes, and controlled academic evaluation scenarios where reproducibility and architectural clarity are prioritized over maximal throughput.
