# gist at a glance

![gist overview: Intentions and agreements; Actors and things; Activity and content; Structure](overview.svg)

Drawn from gist 14.1.0, Semantic Arts. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| Intentions and agreements | Commitment (3), Agreement (3), Specification (7), Other intentions (5) |
| Actors and things | Organization (5), Physical item (4), Geographic location (6), Intellectual property (2) |
| Activity and content | Event (11), Content (10), Template (2) |
| Structure | Category (14), Composite (8), Component (4), Magnitude (2) |

## Relationships on the map

- Commitment → `hasGiver` → Organization
- Agreement → `hasParty` → Organization
- Other intentions → `allows` → Category
- Content → `goesToAgent` → Organization
- Geographic location → `isGovernedBy` → Organization
- Component → `isMemberOf` → Composite
- Content → `isRenderedOn` → Category

## Try a query

This lists the largest class families. It works in any SPARQL 1.1 tool.

```sparql
# The classes with the most direct subclasses: a quick way to see how an ontology is organized.
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?children (SAMPLE(STR(?l)) AS ?label) ?class WHERE {
  { SELECT ?class (COUNT(DISTINCT ?child) AS ?children) WHERE {
      ?child rdfs:subClassOf ?class FILTER(isIRI(?class) && isIRI(?child))
    } GROUP BY ?class ORDER BY DESC(?children) LIMIT 12 }
  OPTIONAL { ?class rdfs:label|skos:prefLabel ?l FILTER(LANG(?l) = "" || LANGMATCHES(LANG(?l), "en")) }
} GROUP BY ?class ?children ORDER BY DESC(?children) ?class
```

## Browse the graph

[`webvowl/`](webvowl/) holds a static [WebVOWL](https://github.com/VisualDataWeb/WebVOWL) graph of the main terms. It needs no server code. From the repository root:

```bash
python -m http.server -d docs/overview/webvowl 8000
```

Then open <http://localhost:8000>. It also works as it is on GitHub Pages. WebVOWL keeps its MIT license.
