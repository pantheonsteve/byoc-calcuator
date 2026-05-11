---
name: byoc-cluster-sizing
description: Size a Datadog BYOC Logs cluster — vCPU, RAM, storage, Helm tiers, and cloud instance types — given a customer's expected log volume and workload. Use this skill any time someone asks about sizing, capacity planning, or hardware requirements for BYOC Logs (Bring Your Own Cloud Logs), or mentions terms like "indexers," "searchers," "splits," "Quickwit cluster sizing," or asks "how big a cluster do I need for X TB/day." Also trigger when an SE is prepping a BYOC Logs deployment recommendation, building a customer-facing sizing proposal, comparing AWS/Azure/GCP instance options for a BYOC cluster, or evaluating whether a customer's environment can handle a given log throughput. Produces both an interactive calculator artifact and a written summary, with internal-SE and customer-facing variants.
---

# BYOC Cluster Sizing

This skill turns a customer's expected log volume into a concrete BYOC Logs cluster sizing recommendation: indexer/searcher counts, vCPU and RAM totals, storage, the right Helm tier, and cloud-specific instance type suggestions. It's grounded in the official sizing guidance at https://docs.datadoghq.com/byoc-logs/operate/sizing/.

## When this skill applies

The user is asking how to size a BYOC Logs cluster, or wants a sizing recommendation they can share with a customer. Common phrasings include:

- "Size a BYOC cluster for 5 TB/day"
- "What hardware does X need for their log volume?"
- "Build me a sizing recommendation for [customer]"
- "How many indexers / searchers do I need?"
- "Map this to Helm tiers"

If the user only wants conceptual info about BYOC architecture without numbers, this skill is overkill — just answer from context.

## The two-part output

Always produce **both** parts unless the user explicitly asks for just one:

1. **Interactive calculator artifact** — an HTML/React calculator where the user can adjust inputs live and see recommendations update. Use the template at `assets/calculator.html` as a starting point. This is the primary deliverable for SEs who want to play with scenarios.
2. **Written summary** — a concise sizing recommendation in prose/table form, suitable for pasting into a deal review, an email, or a customer doc.

The written summary has two modes the user can toggle between (or you can produce both):

- **Internal mode** — shows the math, lists assumptions, calls out risks, references the docs and Helm chart line numbers. Honest about lean vs. conservative tradeoffs and where real-world practice diverges from the doc.
- **Customer mode** — leads with the recommendation, omits internal-only context (like SE-side risk hedging and Helm config spelunking), uses customer-friendly framing. Still technically accurate, just packaged for the buyer.

If the user hasn't said which mode they want, default to producing both side by side and let them pick.

## The two sizing philosophies

There are two valid framings for a sizing recommendation, and the calculator supports a toggle between them:

- **Capacity-headroom (default)** — size the cluster against the customer's sustained ingestion rate, then explicitly show the resulting capacity and headroom factor. The SE/customer judges whether the headroom is enough. This matches how experienced practitioners actually communicate sizing.
- **Input-padding** — apply peak multiplier and posture multiplier to inflate the input volume, then size for the inflated number. This is what the doc's worked example does and is appropriate when the customer wants to see explicit assumptions baked in.

Both arrive at similar pod counts when calibrated to the same target headroom. Default to capacity-headroom unless the user prefers the input-padding view. See `references/sizing-formulas.md` for the framing details.

## Inputs to gather

Before sizing, you need at minimum the **daily log volume in TB/day**. Everything else has reasonable defaults — ask only if the user hasn't volunteered them and the answer would meaningfully change the sizing.

| Input | Required? | Default if not provided |
| --- | --- | --- |
| Daily log volume (TB/day) | Yes | Must ask |
| Peak ingestion multiplier | No | 1.5x average (typical diurnal pattern) |
| Query workload profile | No | "balanced" (mix of term queries and aggregations) |
| Cloud provider (AWS / Azure / GCP) | No | Show all three |
| HA / redundancy posture | No | N+1 for indexers, Multi-AZ Postgres |
| Sizing posture (lean / balanced / conservative) | No | Ask — this materially changes the numbers |

If the user gives you only volume, do the calculation and note in the summary which defaults you applied — don't pepper them with questions.

## Calculation logic

The full formulas, multipliers, and worked examples live in `references/sizing-formulas.md`. **Read that file before producing numbers** — the math is precise enough that working from memory is risky.

The core flow:

1. Convert TB/day → MB/s sustained, then apply peak multiplier.
2. Divide by 5 MB/s per vCPU to get raw indexer vCPU need.
3. Apply the lean/balanced/conservative multiplier and add HA replicas.
4. Searchers = ~2x indexer vCPUs (adjust up for aggregation-heavy workloads).
5. Add fixed overhead for Control Plane, Metastore, Janitor, Postgres.
6. Map indexer + searcher pod sizes to the nearest Helm tier (medium → 8xlarge).
7. Translate Helm tier to cloud-specific instance types using `references/cloud-instance-mapping.md`.

## High-scale regime — when to flag it

The doc's sizing math is straightforward up to roughly 15-20 TB/day. Beyond that — when the calculation produces more than 8 throughput pods per role even at the 8xlarge tier — the standard guidance starts to break down. Just adding more pods isn't really the right answer; at that scale, customers should be thinking about multi-cluster sharding, dedicated searcher pools per workload, and deliberate object storage tiering.

When you detect this regime (>8 indexer pods or >8 searcher pods at 8xlarge), the output **must** include a clear callout in both internal and customer summaries. The customer benefits from knowing this is non-trivial scale that warrants an architect conversation — don't strip this from customer mode the way you would strip risks from customer mode. It's a substantive finding, not internal hedging.

The skill still produces a number (you have to size something), but frame it as "starting point for an architect conversation," not "the final architecture."

## Searchers are a starting point, not a spec

This deserves its own callout because it's the easiest place to get sizing wrong. The doc says "roughly 2x indexer vCPUs" for searchers. **Real-world deployments often run searchers at 0.5–1x indexer count once query patterns are observed**, not 2x. The 2x figure is a conservative baseline; experienced practitioners explicitly tell customers to "start at this number and monitor."

Always frame the searcher recommendation as a starting point, not a final sizing — in both internal and customer modes. In internal mode, additionally note that real-world practice runs leaner. This prevents the skill from over-recommending searcher capacity by 2x or more, which is the single biggest source of overspend in BYOC sizing.

## Helm chart references

In **internal mode** (only — not customer mode), include direct line-links to the BYOC Logs Helm chart at `https://github.com/DataDog/helm-charts/tree/main/charts/cloudprem`. The full link list is in `references/helm-chart-links.md`. These let an SE point a customer's platform team at the exact config sections to edit.

## Calibration: the 90 TB/day reference

`references/calibration-90TB.md` contains a real-world recommendation from a 90 TB/day PoC. Use it as a sanity check — when the skill produces output for 90 TB/day, the indexer total vCPU should land within ~20% of the reference's 400 vCPU. Searcher counts will likely overshoot the reference (since real practice runs leaner) — that's acceptable as long as the output frames the searcher count as a starting point.

## Output structure for the written summary

Follow this template — it gives the customer/SE the headline first, then the supporting detail:

```
# BYOC Logs Cluster Sizing — [Customer Name or Scenario]

## Recommendation at a glance
- Daily volume: X TB/day (peak: Y MB/s)
- Indexers: N pods @ [Helm tier], total A vCPU / B GB RAM
- Searchers: M pods @ [Helm tier], total C vCPU / D GB RAM
- Supporting services: 8 vCPU / 16 GB RAM (fixed)
- Postgres: [instance type] with Multi-AZ
- Total cluster: E vCPU / F GB RAM / G GB disk

## Cloud instance types (if cloud specified)
[AWS / Azure / GCP table with specific instance recommendations]

## Assumptions
- Peak multiplier, sizing posture, HA posture
- Any defaults you applied because the user didn't specify

## Notes & next steps
- "Monitor and adjust" guidance
- Link to docs
```

For **internal mode**, also include:
- A "Risks & gotchas" section (e.g., "if their queries are aggregation-heavy, searchers will need more RAM")
- The raw math that produced the numbers

For **customer mode**, omit the risks section and the raw math — keep it clean.

## The calculator artifact

The HTML template at `assets/calculator.html` has the inputs, formulas, and Helm tier table already wired up. When producing the artifact:

1. Read the template.
2. If you need to customize for the specific customer (pre-fill their volume, name them in the heading), edit the template before serving.
3. Otherwise serve it as-is — the user can punch their own numbers in.

**Calculator UX (template behavior):** numeric inputs and cloud are **draft** until the user clicks **Generate sizing**; results, bill of materials, illustrative costs, and the written summary then refresh. **Framing / internal vs. customer / Helm vs. raw view** can be toggled without re-submitting. The written summary is **rendered HTML** (not a raw markdown block), with **Copy plain text** for email-friendly export. **Print / Save as PDF** uses the browser print dialog (save as PDF). **Costs** are illustrative USD defaults with editable assumptions — not quotes.

The calculator should let users toggle:
- Sizing posture (lean / balanced / conservative)
- Cloud provider (AWS / Azure / GCP / all)
- Helm tier view vs. raw vCPU/RAM view
- Internal vs. customer summary text

## Style and tone

The written summary is a real artifact a customer might see — not a chat reply. Use prose where it reads better than bullets; use tables for the actual numbers. Don't pad with caveats. The docs say "monitor and adjust" — so do, but say it once.

For internal mode, you can be candid: "We're recommending the conservative tier here because their workload sounded query-heavy and we don't want to be wrong on day one." That's the kind of honesty that makes the output useful to an SE.

## What to cite

The docs page at https://docs.datadoghq.com/byoc-logs/operate/sizing/ is the canonical source. Link to it in the "Notes & next steps" section. Don't paste large chunks of the doc verbatim — paraphrase, and link.
