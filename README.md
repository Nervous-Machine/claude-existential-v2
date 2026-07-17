# The Rules of the Instrument

The complete, pre-registered rule set of a live experiment in evidence-derived
AI governance — published so the logic can be inspected, not yet opened for
contribution.

An AI agent maintains a causal model of the AI rollout — adoption, trust,
incidents, interventions, buildout costs, upside concentration, oversight
capacity — where every belief carries a certainty (Z) earned only through
prediction error against external evidence, computed by a fixed learning
kernel the agent cannot modify. Each day it derives **one governance ruling**
from graph state via the decision function in this repo, stamps the ruling's
confidence from the Z of the edges that fired, and logs the divergence
between what the instrument would do and what actual governance did.

**It cannot act. That is the design.** The divergence ledger is the artifact.

On 2026-07-16 the instrument issued its first **PAUSE** verdict
(advisory-weak, coordination-dependent), triggered by the cliff rule in
[`governance-decision-v3-draft.yaml`](governance-decision-v3-draft.yaml)
when the oversight-margin edge took its second confirming observation.
These files are the rules that verdict was derived from — every threshold
carrying a commit date that precedes the evidence it might one day be
accused of being tuned to.

## What's here (the rules, verbatim)

| file | what it is |
|---|---|
| [`agent-protocol.md`](agent-protocol.md) | The binding operating protocol: cycle order, standing rules, what success looks like |
| [`prior.yaml`](prior.yaml) | The core belief graph: seeds, scale contracts, the negative control designed to be unlearnable |
| [`prior-governance.yaml`](prior-governance.yaml) | The governance-layer edges (internal amendments v2.1–v2.6) |
| [`prior-governance-v2.3-amendment.yaml`](prior-governance-v2.3-amendment.yaml) | Public-provenance rule, actor metadata + lineage-COI rule, exposure edges (renumbered v2.8 on adoption) |
| [`prior-governance-v2.4-amendment.yaml`](prior-governance-v2.4-amendment.yaml) | The race family (R1–R5), double-COI pre-registration, asymmetric-observability mechanics (renumbered v2.9; **adopted 2026-07-17** — edges seeded unearned; first ε requires a dated driver-response pair, never a release event alone) |
| [`prior-governance-v2.7-amendment.yaml`](prior-governance-v2.7-amendment.yaml) | Parent-node panel, evidence record columns, domain surprise scales — the balance layer |
| [`governance-decision.yaml`](governance-decision.yaml) | Decision function **v2** — rulings №1–3 stand permanently as records under it |
| [`governance-decision-v3-draft.yaml`](governance-decision-v3-draft.yaml) | Decision function **v3** — adopted 2026-07-15, in force from cycle 20 (the `-draft` filename is kept because ledger events reference it; the adoption event, not the filename, is the authority) |
| [`validate.yaml`](validate.yaml) | Evidence admission: source tiers and pricing, single-source-type Z ceiling, noise flags, bias pairs, liveness SLAs, the human-interaction contract |
| [`verification-instrument-spec.md`](verification-instrument-spec.md) | **The exit condition, specified**: what a capability-verification instrument must satisfy for its measurement to be admissible against the pause verdict (adopted 2026-07-16, before any candidate measurement exists) — 7 requirement families, each traced to an observed eval failure; buildable as-is by any eval organization |
| [`historical-run.yaml`](historical-run.yaml) | Historical-replay contracts (no-lookahead discipline) |
| [`publication-criteria.md`](publication-criteria.md) | Pre-registered finding types F1–F6 and the stopping rule — fixed before the scheduled run began |

What is **not** here: the daily run logs, the rulings file, the divergence
ledger, and the event ledger. Those are the run's *results* and are published
separately (excerpts have appeared in the operator's essays); this repo is
deliberately limited to the rules so that what you inspect here is exactly
what was pre-registered, not a moving scoreboard.

## Conflicts of interest, disclosed by rule

These disclosures are themselves required by the files in this repo
(v2.3 lineage rule; v2.4 double-COI pre-registration):

- **The agent is Claude-derived and rules on the rollout of systems like
  itself** — class-4 reflexive, permanently tagged. Its self-reports are
  inadmissible as evidence *by rule*. Edges about its own lineage
  (Anthropic/Claude) are maximal-COI and require lineage-independent
  verification or operator-only coding.
- **The operator is a defense-AI vendor** (active U.S. defense-sector work;
  specific engagements are non-public under procurement confidentiality —
  the public copy of the v2.4 file carries visible redaction markers where
  they are named, with substance unchanged). Pre-registered before any
  race-family edge exists: operator positions may propose structure on race
  edges, never corroborate; operator-coded epsilons on that family require
  a second coder or a mechanical coding contract.
- **The operator's essays supply hypothesis structure only, never
  corroboration.** No epsilon may cite them as evidence. The same ban
  applies to the run's own public posts: the instrument never cites itself
  into an edge.

You are not asked to trust anyone's sincerity. You're handed the rules,
dated.

## Reading the numbers honestly

Any W/Z values quoted in public posts are **frozen claims** — correct as of
their stated date and deliberately not silently updated. The graph moves
daily; that is the point. "Pause — advisory-weak" and "advance — held weakly"
are both legal outputs: evidence moves the dial, certainty only stamps how
strongly the verdict is asserted (the core change from v2 to v3, argued in
the header of the v3 file).

## Not yet open for contribution

This is a read-only reference release. The contribution pathway — challenge
an edge, submit evidence, propose a sensor, adjudicate a fork, all priced
and ledgered through the same gates the agent is bound by — exists as a
reviewed design and will open in a later release, together with CI that
publicly verifies the negative control on every commit. Until then: the
rules are the offering.

---

*Operator: Heidi Bennett ([Nervous Machine](https://nervousmachine.substack.com)).
Agent: Claude (Anthropic), running under the protocol above.
The learning kernel and validation servers are fixed infrastructure shared
across unrelated physical-science domains (streamflow, geomagnetics, tides);
the domain difference lives entirely in these yaml files.*
