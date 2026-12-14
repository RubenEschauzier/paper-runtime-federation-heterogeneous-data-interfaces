# TODO

## Make this database framing (VLDB)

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

## Address this
The main risks, in order of severity
1. Reviewers may see it as a Semantic Web paper.
Solid pods, link traversal, Comunica, SolidBench and dereferencing IRIs all point that way. A VLDB reviewer may conclude "ISWC paper, wrong venue". To counter this:

Lead with data spaces, data markets and agents. Put Solid in the system and evaluation sections only, as one instance.
Present FedShop first and SolidBench second.
Phrase everything in terms of conjunctive queries and sources first, and RDF second. You already say this in the intro, but the formalism and the evaluation don't follow it yet.
2. The theory is shallow, and the semantics may look rigged.
This is the biggest danger.

Theorem th:undetermined is a two-source adversary argument. A DB theory reviewer will say it's obvious that you can't know what is in data you haven't read.
The claim-delegation theorem is close to true by definition. If the semantics says claimed triples exist only at the claimant, delegating to the claimant is correct by construction. Expect the review "the authors redefine the answer so that the optimisation becomes correct."
To defend against this, add at least one non-trivial result:

A necessity or optimality result (you already have the todo). One version: any semantics that allows join pushdown under incomplete discovery, and agrees with standard semantics when no claims are made, must be non-monotone. A stronger version: claim semantics is in some sense the least deviation from standard semantics that allows it.
A characterisation of which sub-queries can be delegated under a given set of claims, such as maximal delegable fragments, plus the complexity of finding them.
A correctness result for execution: the STeM routing with exclusion masks produces every solution exactly once, even while composites join at runtime. This is real systems theory, and you've listed it as a todo.
3. Related work from the DB community.
DB reviewers will immediately think of the following, and the related-work section is currently a stub:

Local completeness and the local closed-world assumption. Levy 1996 is already in your intro, but you need to set yourself apart from it explicitly.
Completeness statements. Razniewski and Nutt's line of work.
Source descriptions in data integration. LAV/GAV and the Information Manifold.
Answering queries using views under the open-world assumption.
Partition pruning and data ownership in distributed DBMSs.
Your distinguishing argument should be: sources are discovered at runtime, claims are declared by publishers and bounded by admissibility, and you use them for pushdown during execution, not for deciding completeness. Make that argument in so many words.

4. The evaluation.

Baselines. All the baselines are configurations of your own engine, and reviewers will flag this. Two additions matter most:
FedX, CostFed or similar in the setting where all endpoints are known upfront.
"Discover everything first, then federate classically." This is the obvious alternative a reviewer will propose. Showing where your approach wins, and where the two cross over as the federation grows, would carry a lot of weight.
The semantic effect is never exercised. "The benchmark data respects the claims" means you never measure what happens when claims cut data. You also never measure how often non-monotonicity actually retracts results. Add at least one experiment where claims are violated and measure retractions and how quickly answers become stable.
Gains of 1.3× to 2× on average are modest. Back them with request counts or bytes transferred, which don't depend on the engine, and with the scaling trend, so that "it's a JavaScript engine" isn't a valid objection.
5. Who would actually publish claims?
Namespace claims are natural for Solid. For the web-shop example, a reviewer will ask whether manufacturers really use product IRIs inside their own namespace. A paragraph on incentives and adoption, plus a real-data check (your Web Data Commons idea), would address this.

### How other papers do it:
Use database names for the problem: join pushdown, partition pruning without a catalogue, and query answering over sources discovered at runtime. Present local completeness as the theory you are extending. Present Solid as one example application.
A possible database hook to look into: the CALM theorem (consistency as logical monotonicity) from Hellerstein's group. Your result that delegation under incomplete discovery requires non-monotonicity has a similar flavour. If the connection holds up, framing the result that way would give DB reviewers a familiar reference point. I haven't checked whether a formal link exists.
Evaluation: this is where you differ most from Lusail. Add FedX or Lusail-style baselines, the "discover everything first, then federate" baseline, and real data such as your Web Data Commons idea. FedShop and SolidBench are synthetic and small per source, which works against you here.
