# Overview

The web application presents the prepared dataset. It is a Flask application defined in `src/app/__init__.py` and started from the project root with:

```bash
python run.py
```

The server listens on `http://127.0.0.1:5000` in debug mode. It serves six HTML pages and thirteen JSON endpoints, reads only the `orcids` and `works` collections, and never contacts ORCID or OpenAlex. The application performs no authentication and applies no rate limiting; it is intended for use on a trusted network.

---

# Pages

| Page | Address | Content |
| --- | --- | --- |
| Search | `/` | Researcher and work search with filters and summary charts |
| Author profile | `/author/<orcid>` | Profile, statistics, works per year, top collaborators and works of one researcher |
| Author works | `/author/<orcid>/works` | The researcher's works filtered by topic, type, year and open access |
| Co-authorship network | `/network` | Filtered collaboration graph, built on request |
| Collaboration | `/network/collaboration?orcid=<orcid>&...` | Constellation of one researcher: members, pairs, shared works, topics |
| API viewer | `/json_view` | Raw JSON output of the co-authorship endpoint |

Pages are rendered by Jinja2 without data and then load their content from the JSON endpoints. The pages share a header template (`templates/_header.html`) and one stylesheet (`static/styles/main.css`); the two author pages share `static/js/author-common.js`. Charts are drawn with Chart.js and the network with D3.js, both loaded from public CDNs.

---

# Application Structure

```mermaid
flowchart LR
    subgraph Pages
        P1["/ (search)"]
        P2["/author/&lt;orcid&gt;"]
        P3["/author/&lt;orcid&gt;/works"]
        P4["/network"]
        P5["/network/collaboration"]
    end
    subgraph Endpoints["JSON endpoints"]
        E1["/api/authors"]
        E2["/api/works"]
        E3["/api/publications-per-year"]
        E4["/api/keywords, /api/work-types,<br/>/api/subjects"]
        E5["/api/authors/&lt;orcid&gt;"]
        E6["/api/authors/&lt;orcid&gt;/works"]
        E7["/api/authors/&lt;orcid&gt;/facets"]
        E8["/api/coauthorship, /api/stats"]
        E9["/api/coauthorship/constellation"]
    end
    subgraph Modules
        M1["analytics/aggregations.py"]
        M2["analytics/author_profile.py"]
        M3["coauthorship/coauthorship_aggregator.py"]
        M4["coauthorship/constellation.py"]
    end

    P1 --> E1 & E2 & E3 & E4
    P2 --> E5 & E6 & E7
    P3 --> E5 & E6 & E7
    P4 --> E4 & E8
    P5 --> E9
    E1 & E2 & E3 & E4 --> M1
    E5 & E6 & E7 --> M2
    E8 --> M3
    E9 --> M4
```

The diagram maps each page to the endpoints it calls and each endpoint to the module that answers it. The search page and the network page share the filter option endpoints, and the two author pages share the three author endpoints. The Flask routes only validate parameters and serialize results; all queries are implemented in the `src/analytics` and `src/coauthorship` packages.

---

# JSON API

All endpoints accept only `GET` requests and return JSON encoded in UTF-8. Cross-origin requests are permitted (Flask-CORS).

| Endpoint | Purpose |
| --- | --- |
| `GET /health` | Availability check; does not contact the database |
| `GET /api/authors` | Search and list researchers (`q`, `institute`, `page`, `limit`) |
| `GET /api/authors/<orcid>` | Profile and statistics of one researcher |
| `GET /api/authors/<orcid>/works` | Works of one researcher, filtered, sorted and paginated |
| `GET /api/authors/<orcid>/facets` | Filter options of one researcher's works, with counts |
| `GET /api/works` | Search and list works (`q`, `start_year`, `end_year`, `keyword`, `institute`, `page`, `limit`) |
| `GET /api/publications-per-year` | Number of works per publication year |
| `GET /api/keywords` | Most frequent keywords |
| `GET /api/work-types` | Publication types with work counts |
| `GET /api/subjects` | Subjects (OpenAlex topic fields) with work counts |
| `GET /api/coauthorship` | Co-authorship network |
| `GET /api/coauthorship/constellation` | Connected group around one researcher |
| `GET /api/stats` | Statistics of a co-authorship network |

The parameters, response fields and error messages of every endpoint are specified in the repository's [API reference](https://github.com/AshleyTRS/orcid-project/blob/master/API_REFERENCE.md). The following conventions apply to all of them.

**Scope of the data.** Every endpoint is restricted to UAEH: researcher endpoints return only researchers with `uaeh_affiliated`, and work counts include only works with `uaeh_work`. The network endpoints use only UAEH works but include every ORCID-identified co-author of those works.

**Counting of works.** Every endpoint counts distinct works, identified by `work_key`, rather than database records (see [Work Identity and Affiliation](https://github.com/AshleyTRS/orcid-project/wiki/Work-Identity-and-Affiliation)).

**Pagination.** Paginated endpoints accept `page` (1-based) and `limit`, and return `data`, `page`, `has_next` and `total`. Values of `page` below 1 are treated as 1, and `limit` is clamped, generally to the range 1 to 100.

**Repeatable parameters.** Filters such as `keyword`, `type`, `subject`, `topic` and `institute` may be given several times. A work matches if it has any of the given values, and different parameters are combined with a logical AND.

**Errors.** Errors are returned as `{"error": "<message>"}` with status 400 for a malformed or out-of-range parameter, 404 for a researcher who does not exist, is not affiliated with UAEH, or has no matching works, and 500 for a failed database query. E-mail addresses stored in profiles are never returned.

An example request and response:

```bash
curl "http://127.0.0.1:5000/api/authors?q=garcia&limit=2"
```

```json
{
  "data": [
    {"orcid_id": "0000-0002-7405-4883", "given_names": "LAURA GEMMA", "family_names": "FLORES GARCIA", "count": 199},
    {"orcid_id": "0000-0003-3860-7054", "given_names": "OCTAVIANO", "family_names": "GARCIA ROBELO", "count": 141}
  ],
  "page": 1,
  "has_next": true,
  "total": 277
}
```

---

# Search

## Server-Side Search and Filtering

Search and filtering are performed by the database. The client sends the query text and the active filters with every request, and the server returns one page of results and the total number of matches.

```mermaid
sequenceDiagram
    actor U as User
    participant B as Search page
    participant F as Flask /api/works
    participant A as aggregations.py
    participant D as MongoDB

    U->>B: types query, selects filters
    B->>B: assign request sequence number n
    B->>F: GET /api/works?q=...&page=1&limit=50
    F->>F: validate page, limit, years
    F->>A: all_works_details_paginated(...)
    A->>A: build_works_match: terms, filters, uaeh_work
    A->>D: aggregate: match, group by work_key, sort, facet
    D-->>A: one page and total
    A-->>F: data, page, has_next, total
    F-->>B: JSON
    alt n is the latest request
        B->>U: render results
    else a newer request exists
        B->>B: discard response
    end
```

The server validates the parameters, builds a single `$match` document, and lets the database group records into works, sort, paginate and count in one aggregation. The browser applies a response only if no newer request has been issued since.

- **Researchers** are matched on given names, family names, credit name and ORCID iD; **works** on title, normalized contributor names and DOI.
- The query is truncated to 200 characters and split into at most ten terms, and every term must match at least one field, so "Garcia Lirios" matches a researcher whose given and family names hold the two terms.
- Matching ignores accents and case. Each vowel and the letters `n`, `c` and `y` are replaced by a character class of their accented variants, and all other input is escaped, so characters with a meaning in regular expressions are matched literally.
- `build_works_match()` combines the text query with the year, keyword, type, subject and institute filters. The works search and the co-authorship network share it, so both interpret filters identically.

## Pagination

Results are paginated by the database (`$skip` and `$limit` within a `$facet` that also returns the total), so the size of a response is independent of the size of the collection. The page size is limited to 1 to 100, responses contain only the displayed fields, and each request replaces the visible page. These decisions date from the first refactoring of the search page in April 2026, which replaced the loading of every author and work at start-up.

---

# Author Pages

The author profile shows a researcher's name, other credited names, affiliations, statistics (distinct works, open-access works, co-authors, first and last year), a works-per-year chart, the most frequent topics and types, the five collaborators with the most shared works, and a paginated list of works. The author works page adds a filter panel with every topic, type and year of the researcher's works and an open-access filter.

A researcher's works are the UAEH works on the researcher's own ORCID record together with those on other records that list the researcher as a linked contributor, each counted once. The same definition determines `orcids.unique_works_count`, so the search page, the profile and the works list report the same number.

The filter panel is computed so that each facet is counted with all other filters applied and its own filter omitted. After a topic is selected, the other topics therefore remain visible with the counts they would add. The author works page issues its three requests (profile, facets and works) in parallel.

The author pages show a PDF button only when the stored open-access link points directly to a document: the path ends in `.pdf` or contains `/pdf` or `/download`. About 37 percent of the stored links satisfy this condition; the others lead to landing pages, which remain reachable through the DOI link of the title.

---

# Client Design

## Visual Design

The interface uses a minimal style with a blue palette (primary colour `#1E40AF` on slate neutrals), the Inter typeface, flat surfaces with 1-pixel borders and restrained motion. Colours, spacing and type are CSS custom properties in `static/styles/main.css`, which every page shares; components never hard-code colours.

## Robustness of Requests

- **Superseded requests.** Each request receives a sequence number, and a response is applied only if no newer request has been issued. Rapid changes of mode or filters therefore always display the result of the last action.
- **Escaping.** All database values are escaped before insertion into the page, and actions are attached through event delegation. A title containing markup is displayed as text.
- **External links.** Open-access and DOI links accept only `http` and `https`, open in a new tab with `rel="noopener noreferrer"`, and state this in their accessible name.

## State in the Address and in the Browser

| Page | State in the address | State in the browser |
| --- | --- | --- |
| Author profile | Page number, sort order, open-access filter | None |
| Author works | Topics, types, year range, open access, page, sort | None |
| Network | All filters of the generated graph | Node positions (`sessionStorage`), viewed constellations (`localStorage`, last 20 networks) |
| Collaboration | Researcher, network filters, selected view | None |

Every view can therefore be shared by its address, and the back and forward buttons restore the previous state. Browser storage holds only conveniences; when it is unavailable, the pages work without them.

## Accessibility

Interactive elements are native buttons, links and form controls, reachable by keyboard and with visible focus indicators. Text meets a contrast ratio of 4.5:1. On small screens interactive targets are at least 44 pixels high. Animations are suppressed when the operating system requests reduced motion. The works-per-year chart of the author profile is accompanied by a text summary of its peak and range.

---

# Known Limitations

| Area | Observation | Possible improvement |
| --- | --- | --- |
| Search page summary cards | "Top Institutions", "Authors by Sub-Institution", "Publication Types" and "Top Research Topics" display placeholder figures | Back the cards with the existing aggregation functions |
| Search page actions | The Sort button and the View More button of works are placeholders | Implement sorting and a work detail view |
| Index for `uaeh_work` | No index covers `uaeh_work`, which every works query filters on | Add compound indexes that begin with `uaeh_work` where measurements justify them |
| Favicon | No page declares an icon, so browsers receive a 404 response for `/favicon.ico` | Add an icon link to the shared header |
| Deployment | The application runs on Flask's development server in debug mode, without authentication | Serve it through a production WSGI server before exposing it beyond a trusted network |

Limitations of the network page are listed in [Co-authorship Network](https://github.com/AshleyTRS/orcid-project/wiki/Co-authorship-Network#known-limitations).
