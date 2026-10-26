# Overview

Two questions determine every figure the system reports: which records describe the same publication, and which researchers and works belong to UAEH. This page explains how the system answers each question, why the answer is stored rather than computed at query time, and what the answers changed in the data.

Both rules are defined once, in `src/works/work_key.py` and `src/orcid/affiliation.py`, and their results are stored as fields (`work_key`, `uaeh_affiliated`, `uaeh_work`). The harvester, the migrations, the web application and the report functions all use these definitions, so a record is identified, flagged and counted identically at harvest time, during migration, and at query time.

Figures on this page were measured on 17 October 2026.

---

# Work Identity

## The Problem

ORCID stores one work entry for each source that contributes a publication to a researcher's record. A publication imported from Scopus, from Crossref and by manual entry therefore appears three times on one record, with three `put_code` values. The same publication also appears on the record of every co-author who has an ORCID iD. The `works` collection stores one document per entry, so the number of documents greatly exceeds the number of publications.

| Measure | Value |
| --- | --- |
| Work records | 34,662 |
| Distinct (researcher, work) pairs | 28,321 |
| Records that repeat a work already on the same researcher's record | 6,341 |
| Further records that repeat a work held on another researcher's record | 6,947 |
| Distinct works | 21,374 |

Before October 2026 the search page displayed `orcids.works_count`, which counts records, and ranked researchers by it. One researcher was displayed with 202 publications, and three of the ten highest-ranked researchers held their position because of duplicate records.

## The Solution

Every document of `works` carries a `work_key`. Documents that share a key describe the same publication, and every statistic counts distinct keys.

The function `assign_work_keys()` clusters the whole collection with a union-find structure. Links are transitive: if record A is linked to B and B to C, all three form one work. Links are applied in the following order:

```mermaid
flowchart TD
    A["All works documents"] --> B["1. Shared self identifier<br/>DOI, EID, WoS UID, PMID, PMC,<br/>arXiv, handle, URN, DNB, Lens, bibcode"]
    B --> C["2. Same orcid_group<br/>and equal or similar titles"]
    C --> D["3. Same normalized title<br/>and years at most 1 apart<br/>or one year unknown"]
    D --> E["4. One researcher's titles<br/>within max(2, n/30) character edits,<br/>same numbers and Roman numerals"]
    E --> F{"Cluster has a DOI?"}
    F -- yes --> G["doi:&lt;smallest DOI&gt;"]
    F -- no --> H{"Any title?"}
    H -- yes --> I["smallest title:... key"]
    H -- no --> J["put:&lt;orcid&gt;:&lt;put_code&gt;"]
    X["Guards applied to every link:<br/>part-of identifiers never link;<br/>DOIs of a record listing more than 2 DOIs never link;<br/>title links never join two clusters that both have DOIs;<br/>a no-DOI record matching several DOI works stays separate"] -.-> B & C & D & E
```

1. **Identifiers.** Two records that share an identifier of the work itself are one work. Identifiers marked `part-of` (the ISSN of the journal, the ISBN or DOI of the book that contains a chapter) never link. A record that lists more than two DOIs, typically an author who pasted several DOIs into one entry, contributes none of them.

2. **ORCID groups.** ORCID groups an author's entries that share any self identifier. Authors frequently mark a journal ISSN, a book ISBN or a placeholder URL as `self`, so a group links two records only when their titles are equal, or at least 80 percent similar with compatible years.

3. **Titles.** Two records with the same normalized title link when their publication years are at most one year apart, or when either year is unknown. Titles are normalized by removing markup, decoding HTML entities, removing diacritics, case-folding and replacing punctuation with spaces. Inline tags such as `<inf>` are removed without a space, because they occur inside words (`AgSbS<inf>2</inf>`). Titles of 40 or more characters link across researchers; shorter titles link only within one researcher's record, so generic titles such as "Editorial" are never merged across researchers.

4. **Typing errors.** Within one researcher's record, titles of at least 20 characters link when they differ by at most max(2, ⌊n/30⌋) character edits, where n is the title length, provided their numbers and Roman numerals are identical ("vol ii" and "vol iii" remain distinct). A 90-character title therefore tolerates three edits.

Title links never join two clusters that both carry DOIs, because different DOIs with one title are mostly a preprint and its article, separately published translations, or errata. Normalization is performed in Python rather than in the database, because MongoDB's `$toLower` folds only ASCII characters and could not merge `POLÍTICA` and `política`.

A finished cluster is named by its smallest DOI (`doi:10.1016/...`), or, without a DOI, by its smallest normalized title (`title:...`), or, without a title, by the owner and `put_code` of its single record (`put:<orcid>:<put_code>`).

## Counting

`unique_works_count` in `orcids` is the number of distinct keys among the works on the researcher's own record and the works on other records that list the researcher as a linked contributor. The author profile page lists the same set, so the search page, the profile statistics and the works list report the same figure. `works_count` keeps its original meaning, the number of stored records.

Aggregations that count works insert the stages returned by `unique_works_stages()`, which keep one document per `work_key`, or per pair of `orcid_id` and `work_key` for counts attributed to record owners.

## Alternatives Considered

| Alternative | Reason for rejection |
| --- | --- |
| Deleting duplicate records | `put_code` is ORCID's identifier, and a later harvest recreates every deleted entry. Duplicates also hold complementary fields, such as the journal title on one copy and the open-access location on another. |
| A MongoDB view that groups works | A view relocates the grouping to every query, cannot be indexed after the grouping stage, and provides no stored count by which researchers can be sorted. |
| Computing the key inside each aggregation pipeline | This duplicated the rule in every query, could not fold non-ASCII case, and could not link records across researchers. |
| Clustering within each researcher's record only | This was the implementation of 3 October 2026. It left copies of a work on co-authors' records unlinked whenever their DOI or title differed slightly, so network edges and author statistics disagreed. |

## Results

The 34,662 records formed 21,374 distinct works: 13,370 named by DOI and 8,004 by title. The researcher previously displayed with 202 publications is displayed with 101, which counts both their own records and the works on which they are a linked contributor. The publication with DOI `10.1016/j.hydromet.2020.105456`, held as four records on two researchers' profiles, forms one work.

The title rules were validated against DOIs (validation V1): with every identifier removed, they reproduced the DOI clusters with a pairwise precision of 96.0% and a recall of 94.5%. The procedure and full results are given in [Testing and Verification](https://github.com/AshleyTRS/orcid-project/wiki/Testing-and-Verification#v1-work-identity-against-dois).

## Maintenance

The harvester gives each new record a provisional key computed from that record alone, and recomputes all keys over the whole collection at the end of each run. The `add_work_key` migration, step 6 of the sequence, recomputes them again after contributor linking. A record without a key is treated as a work of its own by the author queries and excluded by the search and network queries.

---

# UAEH Affiliation

## The Problem

The original seed query of profile discovery had the form `current-institution-affiliation-name:"A" OR "B" OR "C"`. In ORCID's query syntax only `"A"` is restricted to the field; `"B"` and `"C"` match any text on a profile, including biographies, keywords and work titles. The `orcids` collection therefore contains researchers who merely mention the university.

## The Solution

```mermaid
flowchart LR
    subgraph Rules["src/orcid/affiliation.py"]
        R1["is_uaeh_institution()<br/>normalized name matches a UAEH spelling"]
    end
    subgraph Writers["Where flags are written"]
        W1["OrcidStorage.save_orcids<br/>new profiles"]
        W2["flag_affiliation migration<br/>all profiles and works"]
        W3["WorkHarvester<br/>end of each run"]
    end
    subgraph Flags["Stored flags"]
        F1["orcids.uaeh_affiliated"]
        F2["works.uaeh_work<br/>same value on every record of a work_key"]
    end
    subgraph Readers["Where flags are applied"]
        U1["find_unharvested<br/>only affiliated profiles are harvested"]
        U2["works search, filter options,<br/>per-year counts, reports"]
        U3["author listings and author endpoints<br/>404 for non-affiliated researchers"]
    end

    R1 --> W1 & W2
    W1 & W2 --> F1
    W2 & W3 --> F2
    F1 --> U1 & U3
    F2 --> U2 & U3
```

The affiliation rule is defined once, and its results are stored as two flags that every query then reads.

A researcher is affiliated when one of their listed institutions matches a UAEH spelling after normalization (lower case, accents and punctuation removed). The recognised spellings include "Universidad Autónoma del Estado de Hidalgo", "Autonomous University of Hidalgo State", "UAEH" and observed misspellings such as "Universida Autonoma del Estado de Hidalgo". Other institutions named after Hidalgo, such as the Universidad Michoacana de San Nicolás de Hidalgo or El Colegio del Estado de Hidalgo, do not match.

A work is a UAEH work when a UAEH researcher owns one of its records or is a linked contributor on one. The flag is set on every record of the work, so all copies of a publication are treated alike.

Non-affiliated researchers are kept in the database and hidden: every listing, statistic and author endpoint is restricted to researchers with `uaeh_affiliated` and to works with `uaeh_work`. Only affiliated researchers are selected for works harvesting. The co-authorship network uses only UAEH works but keeps outside co-authors of those works as nodes, because they are part of the collaborations.

The seed query now places every spelling inside `affiliation-org-name:(...)`. The migration option `flag_affiliation --verify-live` re-checks researchers whose stored institutions do not mention UAEH against the affiliation sections of their current ORCID record, and adds any UAEH institution found there before the flags are set.

## Results

| Measure | Value |
| --- | --- |
| Affiliated researchers | 5,094 of 5,386 |
| Records with `uaeh_work` | 29,948 of 34,662 |
| Distinct UAEH works | 17,701 of 21,374 |

The flag was cross-checked against the institution that OpenAlex records on each publication. OpenAlex places 85.1% of the matched UAEH researchers at UAEH on at least one of their works, and 80.2% of their authorships with a stated institution name UAEH (see [Testing and Verification](https://github.com/AshleyTRS/orcid-project/wiki/Testing-and-Verification#openalex-cross-check-of-the-affiliation-flag)).

---

# Known Limitations

- Title matching requires equal normalized titles, or titles of one researcher that differ by a few characters. Records of one work whose titles differ in wording remain separate; validation V1 found 9.1% of the works with several records split by the title rules.
- Records of one work occasionally disagree on the year. Year-based counts assign such a work to the latest of its years within the requested range, so the count of a year can vary slightly with the range requested.
- Versions of a work with distinct DOIs (for example, a preprint and the published article) are counted as distinct works.
- Affiliation is taken from the researcher's ORCID profile at harvest time, not from the affiliation stated on each publication, and does not record changes over time. A researcher who left UAEH and removed it from their profile is not counted.
- Most profiles name the university without the institute or school, so sub-institution filters return only the works whose affiliation text names that unit.
