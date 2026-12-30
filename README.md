# TODO

3. Related work from the DB community.
DB reviewers will immediately think of the following, and the related-work section is currently a stub:

Local completeness and the local closed-world assumption. Levy 1996 is already in your intro, but you need to set yourself apart from it explicitly.
Completeness statements. Razniewski and Nutt's line of work.
Source descriptions in data integration. LAV/GAV and the Information Manifold.
Answering queries using views under the open-world assumption.
Partition pruning and data ownership in distributed DBMSs.
Your distinguishing argument should be: sources are discovered at runtime, claims are declared by publishers and bounded by admissibility, and you use them for pushdown during execution, not for deciding completeness. Make that argument in so many words.

What I'd change
Open with the database problem: "join pushdown needs exclusivity, and exclusivity can't be verified when members are unknown." RDF is then the instantiation.
Add a short relational example in Section 3, such as a supplier claiming all rows with its key prefix. This backs up your claim that the results go beyond RDF, and can fill the "relational literature" TODO in Section 3.1.
Connect to database concepts in related work: horizontal partitioning, partition pruning, co-located joins, local completeness [26] and answering queries using views [17].
Keep Solid, link traversal and Skolem IRIs out of the abstract and introduction.
Finish the TODO on Hose's group. It is directly relevant, and Katja Hose is one of the Volume 20 editors-in-chief, so the gap would be noticed.

# Plan: claim violations, planner section and namespace claims

Parts 1-4 cover claim violations (engine, data, experiment, paper). Parts 5 (planner) and 6 (namespace claims) are separate, paper-only tasks.

## Goal (Parts 1-4)
Show what happens when stores publish claimed triples that the claimant does **not** hold (Assumption 3 violated).

The engine will:
1. stop using such triples once it knows they are invalid,
2. **flag** already delivered answers that used them, without withdrawing them,
3. let us count how often this happens.

The main results are (a) wrong answers prevented by claims, and (b) early answers later flagged as invalid.

## Terms
- `K_c`: subjects claimed by composite `c` (its namespace).
- **Local source for `c`**: `c` itself, or a document whose IRI lies in `c`'s namespace. This relies on the Section 4 assumption that `c` aggregates every document in its namespace.
- **Foreign triple**: subject in `K_c`, but not from a local source for `c`.
- **Stale triple**: a foreign triple that `c` does not hold.
- A foreign triple that `c` also holds is only a redundant copy. It must never be flagged.

## Part 1: Engine

### Check first
- [ ] Can each tuple in a base SteM be traced to its source (document or endpoint IRI)?
- [ ] Can a complete solution be traced to the base tuples it was built from?
- [ ] Are single-pattern requests to `c` always sent unfiltered and read to the end? The plan depends on this.
- [ ] Where are duplicate mappings removed, and where are claimed tuples filtered before the build phase?

### Tuple states
| State | Meaning |
|---|---|
| `unclaimed` | No known composite claims the subject |
| `pending` | Foreign, claimant known, claimant's answer not fully read |
| `confirmed` | Came from a local source, or `c` returned the same triple |
| `stale` | Foreign, and absent from `c`'s complete answer for that pattern |

### Tasks
- [ ] **Store provenance** for each base tuple: whether it has a local source, and which sources delivered it.
- [ ] **New tuples, claim known:** drop foreign triples before the build. If `c` holds the triple, its pattern answer supplies it. Apply this to answers from other endpoints too, not only to documents.
- [ ] **Old tuples, when a claim registers:** set stored foreign tuples with a subject in `K_c` to `pending`.
- [ ] **Confirm:** when `c` returns the same triple, set it to `confirmed`. Tuples from delegated sub-queries also confirm the triples they contain.
- [ ] **Mark stale:** when `c`'s answer for the pattern is complete, set the remaining `pending` tuples to `stale`. Do not do this if the request failed or was truncated; leave them `pending` and log it.
- [ ] **Stop using stale tuples:** probes skip them, and unfinished partial results containing one are dropped.
- [ ] **Flag delivered answers** that contain a stale tuple. Do not withdraw them.
- [ ] **Add a switch** to turn all of this off, to measure overhead.

### Pitfalls
- **Duplicates:** a foreign copy may arrive first and be stored; the claimant's copy is then removed as a duplicate. That second arrival must still confirm the stored tuple.
- **Confirm before filtering:** claimed tuples can be filtered before the build phase. Confirmation must happen before that filter, or it is never seen.
- **Keep the original timestamp** when confirming. F3 and the pruning rule depend on it.
- **F1-F3 are not enough:** they let base results through when all parts were stored before the claim, and they only cover delegated blocks.
- **No alternative derivations to track:** a full BGP solution determines its triples, so one stale triple makes that solution invalid. Do the flagging before projection.
- **LIMIT / DISTINCT:** a stale answer can displace or hide a valid one. Blocking operators should drop flagged solutions before output. Evaluate LIMIT queries without LIMIT, or exclude them and say so.

### Unit tests
- [ ] Stale triple arrives before the claim: answer delivered, then flagged.
- [ ] Stale triple arrives after the claim: never used.
- [ ] Redundant copy arrives before the claim: answer delivered, never flagged.
- [ ] Stale triple in the second pattern of a chain.
- [ ] Stale triple in a pattern outside any delegated block.
- [ ] Stale triple delivered by another composite's endpoint.
- [ ] Claimant request fails: nothing is marked stale.

## Part 2: Data
- [ ] Start from the default FedShop-discovery data and use a fixed random seed.
- [ ] Select 0%, 10% and 50% of the **products** (claimed by their brand) that the queries touch. By default, stores only publish `listing listingOf product` and never state anything about the product itself, so the benchmark has no such violations yet.
- [ ] For each, let a store state a **conflicting** product property, with the brand's product IRI as subject, that the brand does not hold: `<brand product IRI> property "old value"`. Do not use price or stock: those belong to the listing, which the store itself claims.
- [ ] Put it in another store, in a document or endpoint the query already reaches. Include stores known upfront, so some stale triples arrive before the claim.
- [ ] Use predicates that occur in the queries, with values that can pass their joins and filters. Otherwise nothing changes.
- [ ] Add **no new links**: use literals or IRIs that are already reachable, so the reachable set stays the same.
- [ ] Update both the documents and the endpoint data of the store.
- [ ] Verify that no injected triple is held by its claimant.
- [ ] Verify that the claimant is reached for every affected query. Otherwise its claim does not apply and the original answer is not the correct one.

If these checks pass, the **original benchmark answer is the ground truth** under claim semantics.

## Part 3: Experiment
| Configuration | Purpose |
|---|---|
| Composite sources, checks off | Wrong answers without the new checks |
| Composite sources, checks on | The proposed engine |
| Pattern-only, checks off | Answers under standard semantics |

Use the same instances, warm-up, repetitions and timeouts as the main FedShop experiment.

Report per injection rate:
- [ ] Wrong answers under standard semantics (% of delivered answers)
- [ ] Answers delivered and later flagged (%), and affected queries
- [ ] Time between delivery and flagging (median)
- [ ] Precision and recall of the **unflagged** answers at the end; expected 100% / 100% for completed queries
- [ ] Time to whole answer, checks on vs off. The 0% rate shows the pure overhead.

If precision or recall is below 100%, find the cause before writing anything.

## Part 4: Paper
- [ ] **Section 5, Assumption 3:** use it for the exactly-once theorem only, then say how the engine handles violations.
- [ ] **Section 5.1.2, after F1-F3:** add the paragraph below.
- [ ] **Section 6:** one paragraph and one three-row table (0%, 10%, 50%).
- [ ] **Section 3.3:** point to the measured numbers.
- [ ] **Wording:** say "flags delivered answers as invalid", not "retracts".

Draft for Section 5.1.2 (use only once implemented and tested):

> **Claim violations.** Without Assumption 3, a source may state a claimed triple that its claimant does not hold. Once the claim of c is registered, the engine discards new triples with a subject in K_c unless they come from c or a document in its namespace. Such triples stored earlier are checked against the answer of c to the same pattern, which the engine already requests for discovery. Those that c does not return are excluded from further joins, and delivered answers that use them are flagged as invalid. We leave it to the consumer to discard flagged answers.

## Part 5: Planner section (paper only)
**No engine changes.** Describe the existing planner; do not modify or refactor it. This part is independent of Parts 1-4.

**Where:** Section 5.1, just before 5.1.1 Routing. Section 4.1 already refers to the planner there. The supported query fragment goes in Section 5.3.

**Length:** one paragraph of about 8-10 lines, plus two sentences in Section 5.3.

- [ ] Read the planner code and list the five stages: input, decision made, output. Take these from the code; do not guess.
- [ ] Describe what each stage **decides**, not its classes or interfaces. Give the modularity at most half a sentence.
- [ ] Make sure the text answers:
  - [ ] Which sub-queries are candidates for delegation (stars, two-pattern chains, attached patterns)?
  - [ ] When a composite is discovered, how is it decided what to send to it, and whether to contact it at all?
  - [ ] Is every discovered composite contacted for a star with an unbound subject?
  - [ ] When is a bind join used (point to Section 5.2)?
  - [ ] How does the eddy choose the next SteM (routing policy)?
  - [ ] Are links into claimed namespaces still followed?
- [ ] State which operators can be delegated and how the others (OPTIONAL, UNION, ORDER BY, LIMIT) are evaluated.
- [ ] Check that the text agrees with Section 4.1, Section 5.2 and the "decide" step in Figure 1.

Draft for Section 5.1 (replace everything in brackets with what the code does):

> **Selecting sub-queries.** The planner decides in five stages which sub-queries to delegate. Before execution, it [stage 1: e.g. enumerates candidate stars and two-pattern chains of B]. When a composite c is discovered, it [stage 2], [stage 3] and [stage 4]. Finally, it [stage 5]. Single patterns are always requested as well, as their matches drive discovery (Section 5.2). The eddy routes tuples by [routing policy]. Each stage can be replaced independently, for example by a cost-based one.

Draft for Section 5.3:

> Delegation applies to the BGPs of a query. [Other operators are evaluated locally over the BGP results], and blocking operators such as ORDER BY produce output only once [discovery completes].

## Part 6: Namespace claims vs. the motivating example (paper only)
**Problem.** A namespace claim only covers triples whose *subject* lies in the claimant's namespace. The introduction promises more than that:
- **Stale reseller data:** if a reseller describes a product under its own IRI or a blank node, the manufacturer's claim does not exclude that copy.
- **Silenced criticism:** if a shop claims its namespace, a third party's triple with the shop as subject (e.g. a rating attached directly to it) no longer counts.
- **Undefined term:** `ns(c)` is never defined precisely.

**Approach.** Keep the shopping example, but make its data model explicit, and state the limits openly.

### Tasks
- [ ] **Introduction, example:** use the benchmark's model. A store publishes a listing under its own IRI (`listing listingOf product`), with price and stock on the listing. The product has the *manufacturer's IRI*. A store that repeats specifications uses that IRI as subject, and those are the statements a claim excludes. Mention schema.org only if the example still matches how that data is published (often blank nodes or own IRIs).
- [ ] **Introduction, reviews:** say that a review has its own IRI at the review site and points to the store. The review site then claims it, so the store cannot suppress it.
- [x] **Products in FedShop-discovery:** stores use `listing listingOf product`, which fits the example.
- [ ] **Reviews in FedShop-discovery:** check that a review has its own IRI and points to what it rates. If not, adjust the example rather than the benchmark.
- [ ] **Section 4, define `ns(c)`** as the IRI of `c` used as a prefix, see below.
- [ ] **Section 4, add a limitations paragraph** (draft below) covering:
  - [ ] copies under other IRIs
  - [ ] third-party statements about a claimed subject
  - [ ] data whose subjects lie outside the IRI of the composite that serves it
- [ ] **Section 3.1:** check that the manufacturer example uses the same wording as the introduction.
- [ ] **Everywhere:** replace "protects from resellers or competitors" with what is guaranteed: other sources' statements about subjects in the claimed namespace are disregarded.

### Decision: `ns(c)` is the IRI of `c`, used as a prefix
This is what the engine does: a composite with IRI `http://host/alice/` may claim every subject starting with `http://host/alice/`. It depends only on the identity of `c`, as Definition 8 requires, so a composite cannot claim data outside its own IRI.

- [ ] Section 4: replace "With ns(c) the namespace of the IRI of c" by the draft below.
- [ ] Section 4: **keep** "rho_c depends only on the identity of c, so the engine knows it as soon as it discovers c". It is correct under this definition.
- [ ] Section 4: keep the condition for Assumption 2, worded as "no composite's IRI is a prefix of another's".
- [ ] Code: check that the prefix ends in `/` or `#`. Otherwise `http://host/alice` also matches `http://host/alice2/...`.
- [ ] Code: check whether the composite's IRI differs from the URL that queries are sent to (e.g. `http://host/alice/sparql`). If so, say in Section 5.3 that the endpoint URL comes from the composite's metadata.
- [ ] Section 6.1: say that every document links to its composite. This link is *discovery* (how `c` is found), not *admissibility* (what `c` may claim).

Draft for Section 4:

> With ns(c) the set of IRIs that start with the IRI of c, [formula], and a composite that declares a claim always claims its whole namespace, sigma_c = rho_c. [...] How composites are advertised is out of scope.

Draft for Section 6.1 (check against the benchmark):

> The IRI of each composite is the root of its data store, and every document links to the composite that aggregates it, through which the engine discovers it.

**Nested namespaces:** excluded by assumption (no composite's IRI is a prefix of another's). A composite claims its whole namespace or nothing. Do not use "the longest prefix wins": the inner composite may not be discovered yet.

Draft for the introduction:

> A store publishes its own listings, with their price and stock, and links each to the product by the IRI its manufacturer assigned. It may also repeat specifications about that product, which can be outdated. Reviews have their own IRIs at the review site and point to the store they rate.

Draft for Section 4:

> **Scope of namespace claims.** Namespace claims govern statements about the subjects in a namespace. A source that describes the same product under its own IRI makes statements about a different subject, which remain unaffected. Third parties can still publish statements about a claimed entity through resources of their own, such as a review that points to a store, but not with the entity itself as subject. A composite cannot claim data whose subjects lie outside its own IRI, which it can still serve without a claim.

## Part 7: Small paper fixes
- [ ] Theorem 5: list Assumption 3 as a hypothesis, and state that only correct answers are emitted.
- [ ] Theorem 5, completeness: state that single patterns are also requested from composites. A composite may aggregate documents that are not reachable otherwise.
- [ ] Contributions: "any semantics guaranteeing such delegation" also needs "and preserving the standard answer when nothing is claimed".
- [ ] Section 6.2: Say that FedShop queries under 1 s get slower (0.90x).
- [ ] Instance count: 78 in Section 6.1, 80 in Section 6.3.

## Done when
- [ ] The example, Section 3.1, Section 4 and the benchmark all use the same data model, and `ns(c)` is defined as the IRI of `c` used as a prefix, in both paper and code.
- [ ] The planner paragraph is in Section 5.1, has no brackets left, and matches the code.
- [ ] All unit tests pass.
- [ ] At 0% injection, answers are identical to the main experiment.
- [ ] At 10% and 50%, unflagged answers equal the ground truth for completed queries.
- [ ] Breaker only do this when I give go-ahead.
- [ ] The table and paragraphs are in the paper.
- [ ] Generator script, seed and raw results are in the public repository.


### How other papers do it:
Use database names for the problem: join pushdown, partition pruning without a catalogue, and query answering over sources discovered at runtime. Present local completeness as the theory you are extending. Present Solid as one example application.
A possible database hook to look into: the CALM theorem (consistency as logical monotonicity) from Hellerstein's group. Your result that delegation under incomplete discovery requires non-monotonicity has a similar flavour. If the connection holds up, framing the result that way would give DB reviewers a familiar reference point. I haven't checked whether a formal link exists.
Evaluation: this is where you differ most from Lusail. Add FedX or Lusail-style baselines, the "discover everything first, then federate" baseline, and real data such as your Web Data Commons idea. FedShop and SolidBench are synthetic and small per source, which works against you here.
