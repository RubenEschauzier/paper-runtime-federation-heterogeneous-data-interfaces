# TODO

## Bury the Semantic Web framing (VLDB)

Graph data stays. The Semantic Web / Linked Data framing should recede.

| Where | What | Suggestion |
|---|---|---|
| evaluation | "Solid" 29× | Most visible signal. Introduce SolidBench once as a benchmark of decentralised personal data stores, then say "data stores"/"pods". Keep "Solid" only for benchmark and server names. |
| intro, authority paragraph | Hogan, Harth & Speiser, subwebs, "the source its IRI dereferences to" | Compress the three into one sentence about graph-data federations. Lead with DB work on source authority and copying (data fusion, truth discovery). |
| namespace_claims / preliminaries | IRI 9×, "dereference" | Fine, formal and expected for graph data. At most define a namespace as an identifier prefix on first use. |
| discovery_settings | "Linked Data" 1× | Replace with "graph data on the Web" or drop. |
| related work | Linked Data, Web of Data, ontology hijacking | Belongs here. Group under a heading like "Authority in graph-data federations". |

Keep: "graph data", "triples", "BGPs", "knowledge graphs" in the title, "namespace".

Framing moves:

1. Describe discovery generically everywhere (references in the data, registries, search), as the intro already does. Link traversal is one discovery mechanism, not the paradigm.
2. RDF is the instance, not the setting. Move the generality sentence (results hold for conjunctive queries over any addressable federation) up, right after runtime federation is defined.
