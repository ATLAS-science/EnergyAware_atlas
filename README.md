# Energy-aware Systems Authors Atlas

**Open the atlas: https://atlas-science.github.io/EnergyAware_atlas/**

A map of the people of **Energy-aware Systems, the Workshop on Energy-aware Systems and Methods**: a workshop of the German societies GI and ITG on computers and networks that use less energy.

- Every circle is a person who took part in Energy-aware Systems.
- A line joins two people who wrote a paper together; a thicker line means more joint papers.

Click a circle to see what the person did at Energy-aware Systems.
Type a name or a word of a title in the search box.

## Where it meets

Energy-aware Systems has its own organizers. Its third edition met with ARCS 2010.

| Host | Conference | Years in this atlas |
|---|---|---|
| ARCS | International Conference on Architecture of Computing Systems | 2010 |

## Where the data come from

- The papers come from dblp (https://dblp.org/db/conf/arcs/). Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- **Not complete yet**: the other editions.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
