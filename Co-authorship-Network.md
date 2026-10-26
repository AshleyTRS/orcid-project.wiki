# Overview

The co-authorship network shows who publishes with whom among UAEH researchers. A node represents a researcher identified by an ORCID iD; an edge joins two researchers who share at least one work. Node size is the researcher's number of works in the selection, and edge weight is the number of works the two researchers share.

The network is built by the `src/coauthorship` package, served through `GET /api/coauthorship` and `GET /api/stats`, and drawn on the `/network` page. The details of one connected group, a constellation, are served through `GET /api/coauthorship/constellation` and shown on the `/network/collaboration` page.

---

# Components

```mermaid
classDiagram
    class CoauthorshipAggregator {
        +get_network_data(start_year, end_year, types, subjects, keywords, institutes) dict
    }
    class MongoDBNetworkExtractor {
        +extract_network(start_year, end_year, ...) NetworkData
    }
    class CoauthorshipNetworkBuilder {
        +publications: dict
        +add_document(document)
        +build() NetworkData
    }
    class Publication {
        +doi: str
        +authors: set
        +year: int
        +get_coauthor_pairs() list
    }
    class NetworkData {
        +nodes: list
        +edges: list
        +get_stats() dict
    }
    class Node {
        +id: str
        +publications: int
    }
    class Edge {
        +source: str
        +target: str
        +weight: int
    }
    class constellation {
        <<module>>
        +get_constellation(db, orcid_id, start_year, end_year, ...) dict
    }
    class aggregations {
        <<module>>
        +build_works_match(...) dict
    }

    CoauthorshipAggregator --> MongoDBNetworkExtractor : uses
    MongoDBNetworkExtractor --> CoauthorshipNetworkBuilder : feeds documents
    MongoDBNetworkExtractor --> aggregations : filter definition
    CoauthorshipNetworkBuilder "1" *-- "many" Publication : keyed by work_key
    CoauthorshipNetworkBuilder --> NetworkData : builds
    NetworkData "1" *-- "many" Node
    NetworkData "1" *-- "many" Edge
    constellation --> aggregations : filter definition
```

`CoauthorshipAggregator` is the entry point used by the API: it validates the year range and delegates to `MongoDBNetworkExtractor`, which queries the database and passes each document to `CoauthorshipNetworkBuilder`. The builder holds one `Publication` per `work_key` and produces a `NetworkData` of nodes and edges. The `constellation` module works independently of these classes; it shares only the filter definition `build_works_match` from the analytics package, so the network and its constellations select the same works.

---

# Network Construction

```mermaid
sequenceDiagram
    participant F as Flask /api/coauthorship
    participant A as CoauthorshipAggregator
    participant X as MongoDBNetworkExtractor
    participant D as MongoDB
    participant B as CoauthorshipNetworkBuilder

    F->>A: get_network_data(years, filters)
    A->>A: validate year range
    A->>X: extract_network(years, filters)
    X->>D: aggregate: build_works_match, project 5 fields
    loop each document
        D-->>X: work_key, doi, orcid_id, year, contributor iDs
        X->>B: add_document(document)
        B->>B: merge into Publication by work_key
    end
    X->>B: build()
    B->>B: count works per author
    B->>B: count shared works per author pair
    B-->>A: NetworkData
    A-->>F: {"nodes": [...], "edges": [...]}
```

A network request proceeds in four steps.

1. **Selection.** The extractor matches works with `build_works_match()`, which admits only UAEH works with a `work_key` and applies the year range (2020 to 2026 by default) and the optional type, subject, keyword and institute filters. Only `work_key`, `doi`, `orcid_id`, `publication_year` and `contributors.orcid_id` are read.

2. **Merging.** The builder merges records by `work_key`, because a publication is stored once per co-author with an ORCID iD and often several times on one record.

3. **Authors.** The authors of a publication are the owners of its records and every contributor with a linked ORCID iD. This includes co-authors outside UAEH; contributors without an ORCID iD are absent.

4. **Counts and weights.** Each publication adds one to the count of each of its authors and one to the weight of the edge between every pair of them. Pairs are formed from the sorted author list, so each edge is counted once.

Researchers whose works in the selection are all single-authored appear as nodes without edges; `get_stats()` reports their number as `solo_authors`.

The response has the following form:

```json
{
  "nodes": [{"id": "0000-0001-2345-6789", "publications": 5}],
  "edges": [{"source": "0000-0001-2345-6789", "target": "0000-0002-3456-7890", "weight": 3}]
}
```

---

# Constellations

A constellation is the connected component of the network that contains a given researcher: every researcher reachable through shared works under the same filters. Clicking a node on the network page opens the collaboration page for that researcher.

```mermaid
flowchart TD
    A["Match works with build_works_match"] --> B["Author set per work_key<br/>(owners and linked contributors)"]
    B --> C{"Focus researcher<br/>on any work?"}
    C -- no --> N["Return None (HTTP 404)"]
    C -- yes --> D["Breadth-first search from the focus<br/>over works with two or more authors"]
    D --> E["Members, shared works,<br/>collaborating pairs"]
    E --> F["Select listed entries:<br/>all of the focus researcher's,<br/>200 newest other works,<br/>300 strongest other pairs"]
    F --> G["Load details of listed works,<br/>topic and type totals of all shared works,<br/>names of listed members"]
    G --> H["Return members, pairs, works,<br/>per-year, topics, types, stats"]
```

`get_constellation()` first reduces each matching work to its set of authors and returns nothing when the focus researcher has no matching work. A breadth-first search over works with at least two authors then finds every researcher reachable from the focus researcher. With broad filters most researchers can fall into one large group, so the lists are capped: they always contain every work and pair that involves the focus researcher, plus the newest 200 other works and the strongest 300 other pairs. Statistics, works per year, topics and types always describe the whole group.

Member names come from the stored profile or, for researchers outside the dataset, from the name under which they are credited most often; `in_dataset` indicates whether the researcher has an author page. For a researcher without co-authors in the selection, the works list contains the researcher's own works. The page offers a whole-constellation view and a direct-collaborators view.

## Navigation Between the Network and a Constellation

```mermaid
sequenceDiagram
    actor U as User
    participant N as Network page
    participant S as Browser storage
    participant C as Collaboration page
    participant F as Flask

    U->>N: choose filters, Generate
    N->>F: GET /api/coauthorship?filters
    F-->>N: nodes and edges
    N->>N: history.replaceState(filters)
    U->>N: click a node
    N->>S: save layout (sessionStorage)
    N->>C: navigate to /network/collaboration?orcid=...&filters
    C->>S: record constellation as viewed (localStorage)
    C->>F: GET /api/coauthorship/constellation?orcid=...&filters
    F-->>C: members, pairs, works, totals
    U->>C: Back
    C->>N: return to network page
    N->>S: restore layout, read viewed set
    N->>U: same graph, viewed constellations shaded
```

The network page stores its filters in the address and its node positions in `sessionStorage`, so returning restores the same graph without a new layout. The collaboration page records the opened researcher in `localStorage`, and the network page shades every constellation that contains a recorded researcher in violet, with rings and a legend.

---

# On-Demand Generation

The network page loads no data when it opens. The graph is built only when the user requests it, and the option lists of the filters are loaded when each list is first opened. Building the network is the most expensive operation of the application, and a narrower selection yields both a faster response and a more legible graph.

---

# Performance

The cost of a request grows with the number of selected works and, for publications with many authors, with the square of the number of authors, because every pair of authors forms an edge. One publication in the dataset lists 231 linked authors and contributes 26,565 pairs.

Profiling of the unfiltered network for 2020 to 2025 on 3 October 2026 (4,321 authors, 40,678 collaborations) located two sources of cost:

| Cause | Correction | Effect |
| --- | --- | --- |
| `NetworkData.get_stats()` scanned every edge for every node to count authors without collaborations (about 176 million comparisons) and was called twice per request | Collect connected authors in a set once, which is linear in nodes and edges | About 20 seconds removed |
| The query transferred complete contributor objects | Project only `contributors.orcid_id` | Database transfer reduced from about 7 to about 2 seconds |

The server time fell from 34 seconds to about 3.5 seconds with identical output. On 17 October 2026 the unfiltered network for 2020 to 2026 (4,518 nodes, 43,307 edges, 3.7 MB of JSON) was built in 6.6 seconds, measured from a client outside the database's network; repeated measurements vary mainly with the database round trip. The Computer Science network (575 nodes, 1,052 edges) was built in 0.6 seconds. Parsing and drawing in the browser take about 50 milliseconds.

---

# Rendering

The graph is drawn on a single canvas element instead of one SVG element per node and edge. Each frame consists of a few batched drawing operations, redrawing is limited to one frame per animation tick, and hit testing uses a quadtree. Nodes are sized by publication count and edges by collaboration count.

---

# Usage from Python

```python
import os
from dotenv import load_dotenv
from src.db.MongoConnection import MongoConnection
from src.coauthorship.coauthorship_aggregator import CoauthorshipAggregator
from src.coauthorship.constellation import get_constellation

load_dotenv()
mongo = MongoConnection(os.getenv("MONGO_CONN"), os.getenv("DB_NAME"))

network = CoauthorshipAggregator(mongo.db).get_network_data(
    2020, 2025, subjects=["Computer Science"], types=["journal-article"]
)
print(len(network["nodes"]), "researchers,", len(network["edges"]), "collaborating pairs")

group = get_constellation(mongo.db, "0000-0003-0475-7003", 2020, 2025)
print(group["stats"] if group else "no matching works")

mongo.close()
```

`get_network_data()` raises `ValueError` if the start year is later than the end year or if either year lies outside 1900 to 2100.

`scripts/coauthorship_api.py` is an earlier standalone Flask server for the network. It is superseded by `run.py`, which serves the network endpoints together with the other pages and the current filters.

---

# Known Limitations

| Area | Observation | Possible improvement |
| --- | --- | --- |
| Coverage | Co-authors without an ORCID iD, or whose name could not be linked to a stored profile, are absent from the graph | Match contributors on family name and initials, with the ambiguity rules already applied to full names |
| Versions | Records of one publication that do not share a `work_key` (for example, distinct DOIs of a preprint and the published article) are treated as separate publications | Kept by design, because title links never join two records with different DOIs (see [Work Identity and Affiliation](https://github.com/AshleyTRS/orcid-project/wiki/Work-Identity-and-Affiliation#work-identity)) |
| Layout | After the layout settles, part of the graph lies outside the visible area, because unconnected groups drift apart | Fit the view to the graph once the layout settles, and add a weak attraction towards the centre |
| Response size | The unfiltered network response is 3.7 MB of uncompressed JSON | Compress responses and cache networks per filter combination |
| Labels | Nodes on the network page are labelled by ORCID iD; names appear only on the collaboration page | Include researcher names in the network response |
