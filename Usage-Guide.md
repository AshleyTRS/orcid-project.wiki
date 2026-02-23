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

## Harvest ORCID Profiles

```bash
python -m scripts.harvest_orcids
```

This script:

- Retrieves ORCID researcher profiles using a partition-based search strategy.

- Recursively subdivides oversized partitions.

- Stores discovered ORCID profiles in the `orcids` collection.

- Tracks partition processing state in the `partitions` collection.

After successful execution:

- The `orcids` collection should contain discovered researcher documents.

- The `partitions` collection should reflect completed processing.

---

## Harvest Scholarly Works

```bash
python -m scripts.harvest_works
```

This script:

- Iterates sequentially over stored ORCID records.

- Retrieves individual works using the ORCID API.

- Inserts normalized `work` documents into the works collection.

- Applies a delay between each work request to respect API limits.

After successful execution:

- The `works` collection should be populated.

- ORCID documents may contain updated harvesting metadata (e.g., work counts, timestamps).

---

# Runtime Characteristics

System runtime depends primarily on:

- Number of ORCID search results

- Number of works per researcher

- API rate-limit delay

- Sequential execution model

## ORCID Profile Harvesting Runtime

During profile discovery, the delay is applied after each page request of up to 1000 results. For a total of `N` results, the number of required pages is approximately `N / 1000`. The delay cost is therefore proportional to the number of pages multiplied by `0.1` seconds.

Approximate lower-bound runtime due solely to enforced delay:

- 10³ results → ~0.1 seconds

- 10⁴ results → ~1 second

- 10⁶ results → ~100 seconds

- 10⁸ results → ~10,000 seconds (~2.8 hours)

These estimates exclude network latency and database write overhead. In practice, total runtime will be moderately higher.

Partition subdivision adds computational overhead, but this cost is negligible compared to API interaction time.

---

## Works Harvesting

Works are retrieved sequentially per researcher. A delay of `0.1` seconds is applied after each individual work request.

If:

- `R` = number of researchers

- `W` = average works per researcher

Total work requests ≈ `R × W`
Delay time ≈ `(R × W) × 0.1` seconds

Example estimates:

- 10 researchers × 20 works → ~20 seconds

- 1,000 researchers × 20 works → ~33 minutes

- 10,000 researchers × 20 works → ~5.5 hours

- 1,000,000 researchers × 20 works → ~23 days

At large scales, the works harvesting phase dominates total runtime. The system is therefore optimized for institutional-scale datasets rather than global-scale harvesting.

---

# Error Handling and Continuation

The system includes structured exception handling mechanisms. API errors are caught, warnings are printed to the console, and execution continues with remaining items. This design prevents total pipeline failure due to individual malformed records or transient network interruptions.

Because execution state is stored in the database, partial progress is preserved even if the script is terminated prematurely.

---

# Expected Database State After Execution

After execution of the profile harvesting script, the `orcids` collection should contain discovered researcher documents and the `partitions` collection should indicate completed processing.

After execution of the works harvesting script, the `works` collection should contain normalized scholarly work documents, and corresponding ORCID records may include updated harvesting metadata.

---

# Operational Considerations

The system is intentionally sequential to preserve simplicity, determinism, and API compliance. Parallelization is not implemented in order to avoid exceeding ORCID rate limits.

Runtime scales linearly with total API calls. Harvesting extremely large datasets may require extended continuous execution.

The system is best suited for institutional subsets, focused query scopes, and controlled academic evaluation scenarios where reproducibility and architectural clarity are prioritized over maximal throughput.


