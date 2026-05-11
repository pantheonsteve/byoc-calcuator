# BYOC Logs Sizing Formulas

This file contains the precise math for sizing a BYOC Logs cluster. Read it before producing recommendations. All baseline numbers come from https://docs.datadoghq.com/byoc-logs/operate/sizing/.

## Two sizing philosophies

There are two valid ways to frame a sizing recommendation, and the skill supports both via a toggle. Pick the one the user prefers; if they don't say, default to capacity-headroom (it's how experienced practitioners actually communicate).

### Input-padding (formula-driven)
"The customer says 25 TB/day. Apply a 1.5x peak multiplier and a 1.4x conservative posture multiplier to get 52.5 TB/day equivalent demand. Size the cluster to handle that." This is what the doc's worked example does. It's defensible and reproducible, but it can feel arbitrary — the multipliers are guesses about future load.

### Capacity-headroom (capacity-driven)
"The customer's sustained rate is X MB/s. I'm recommending N pods of size Y, which gives a total capacity of Z MB/s — that's K times the sustained rate, leaving headroom for peaks and growth. Adjust if K doesn't match the customer's appetite." This is how experienced practitioners communicate recommendations. It surfaces the headroom factor explicitly so the SE/customer can judge whether it's enough, rather than burying assumptions in input multipliers.

Both philosophies arrive at similar pod counts when calibrated to the same headroom target. The difference is *what the SE thinks about*: input padding asks "is my multiplier right?" and capacity-headroom asks "is 2x enough headroom?"

## Step 1: Convert daily volume to sustained MB/s

```
sustained_MB_per_sec = (daily_TB × 1,000,000) / 86,400
```

Quick reference:
- 1 TB/day  ≈ 11.6 MB/s
- 5 TB/day  ≈ 57.9 MB/s
- 10 TB/day ≈ 115.7 MB/s
- 25 TB/day ≈ 289.4 MB/s
- 50 TB/day ≈ 578.7 MB/s

## Step 2: Apply peak multiplier

```
peak_MB_per_sec = sustained_MB_per_sec × peak_multiplier
```

Default peak multiplier is **1.5x** (typical diurnal traffic pattern). If the customer has a known burst profile (e.g., Black Friday e-commerce, batch job kickoffs), use their number. If they say "very spiky," use 2.0x.

Sizing should be done against `peak_MB_per_sec`, not sustained — a cluster that can't handle peak will drop logs or back-pressure the agents.

## Step 3: Calculate raw indexer vCPU need

The doc baseline is **5 MB/s per indexer vCPU**.

```
raw_indexer_vcpus = peak_MB_per_sec / 5
```

## Step 4: Apply sizing posture multiplier

This is where lean/balanced/conservative diverges. The multiplier reflects how much headroom is built in beyond the bare-minimum throughput math.

| Posture | Multiplier | Rationale |
| --- | --- | --- |
| **Lean** | 1.15x | Minimal headroom. Only use if customer is cost-sensitive and OK with re-sizing if they grow. Matches the doc's worked example closely. |
| **Balanced** | 1.4x | Comfortable headroom for normal growth and minor traffic surprises. **Default recommendation.** |
| **Conservative** | 1.75x | Significant headroom. Use for customers with unpredictable workloads, regulated industries, or first-deployment risk aversion. |

```
sized_indexer_vcpus = raw_indexer_vcpus × posture_multiplier
```

## Step 5: Apply HA / redundancy

Default is **N+1** for indexers — one extra pod beyond what throughput requires, so a single pod loss doesn't degrade ingestion. For customers who want zonal redundancy, recommend N+1 *per AZ* and call out that this multiplies the pod count.

The actual pod count depends on the Helm tier you pick (see Step 7) — divide `sized_indexer_vcpus` by the per-pod vCPU of your chosen tier, round up, then add 1 for N+1.

```
indexer_pod_count = ceil(sized_indexer_vcpus / per_pod_vcpu) + 1
```

## Step 6: Indexer memory and storage

**Memory:** 4 GB RAM per vCPU. This is fixed by the doc and matches all Helm tiers, so it falls out automatically once you pick a tier.

**Storage per pod:** at least 250 GB network-attached block storage (EBS gp3 / Azure Managed Disk / GCP Persistent Disk). Don't use ephemeral SSDs — the WAL is not replicated and you'll lose minutes of data on disk failure.

**Disk I/O:** ~20 MB/s per vCPU (≈320 IOPS per vCPU on EBS at 64 KB block size). For gp3, this is well under the 3,000 IOPS baseline, so default gp3 is fine for most clusters.

## Step 7: Pick the indexer Helm tier

Helm tiers (from the doc):

| Size    | vCPUs | Memory  |
| ------- | ----- | ------- |
| medium  | 1     | 4 GB    |
| large   | 2     | 8 GB    |
| xlarge  | 4     | 16 GB   |
| 2xlarge | 8     | 32 GB   |
| 4xlarge | 16    | 64 GB   |
| 6xlarge | 24    | 96 GB   |
| 8xlarge | 32    | 128 GB  |

**Picking strategy:** the goal is "enough pods that losing one isn't catastrophic, but not so many that operations become a chore." A target of **4–6 throughput pods** (before the +1 for HA) hits this sweet spot for most clusters. A single pod failure costs 17–25% of capacity — recoverable, not catastrophic.

The algorithm:

1. Find the smallest tier where `sized_vcpus / tier_vcpu` lands between 4 and 6. That's your tier.
2. If even the smallest tier (large = 2 vCPU) gives you fewer than 4 pods at this volume, that's fine — small clusters genuinely don't need 4 pods. Use whatever pod count the math produces, with a minimum of 2 throughput pods + 1 HA = 3 total.
3. If even the largest tier (8xlarge = 32 vCPU) gives you more than 6 pods, you've hit the **high-scale regime** — see Step 7b.

The doc enforces a **minimum pod size of 2 vCPUs / 8 GB RAM** for indexers — never go below `large` for production.

### Step 7b: High-scale regime (when pod count balloons)

If the math produces more than ~6 throughput pods at the 8xlarge ceiling, the customer is operating at a scale where the standard sizing guidance starts to break down. This typically kicks in around **20+ TB/day** for indexers, sooner for aggregation-heavy searchers.

At this scale, just adding more pods isn't the right answer alone. Flag this clearly in the output and recommend the customer engage with Datadog architects for:

- **Multi-cluster sharding** — splitting log streams by service/team/index across separate BYOC deployments.
- **Searcher tier separation** — running dedicated searcher pools for different query workloads (e.g., dashboards vs. ad-hoc).
- **Object storage tiering strategy** — at this volume, retention costs dominate and need careful tier planning.

The skill should still produce a number (you have to size *something*), but the output **must** include a clear callout that the cluster is in the high-scale regime and the recommendation is a starting point, not a final architecture. This applies to both internal and customer-facing summaries — at this scale, the customer absolutely benefits from knowing this is a non-trivial deployment.

A reasonable upper bound for a single-cluster recommendation is **8 pods per role** (8 indexers + 8 searchers + overhead). Beyond that, the recommendation should be "split this into multiple clusters, here's a starting allocation."

## Step 8: Searcher sizing

Default rule from the doc: **~2x the indexer vCPU total**. But — this is the area where real-world practice diverges most from the doc.

**The honest reality:** searcher need is *highly* workload-dependent. Real-world recommendations from experienced practitioners often land at 0.5–1.0x indexer count, not 2x, with explicit instructions to "start here and monitor." The 2x figure in the doc is a safety baseline; real deployments routinely run leaner once query patterns are observed.

**How the skill should handle this:**

1. Calculate the searcher recommendation using the workload multiplier table below (this is the doc-aligned, conservative baseline).
2. **Always frame the searcher number as a starting point**, not a final spec — both in internal and customer modes. Use language like "start at N replicas and scale based on observed query latency/CPU."
3. In internal mode, explicitly note: "Real-world deployments often run searchers at 0.5–1x indexer count once query patterns are observed. The number above is the doc's conservative starting point."

| Workload profile | Searcher multiplier (doc baseline) | Real-world starting point | RAM |
| --- | --- | --- | --- |
| Term-query heavy | 1.5x indexer vCPUs | 0.5–0.8x | 4 GB/vCPU |
| Balanced (default) | 2.0x indexer vCPUs | 0.8–1.0x | 4 GB/vCPU |
| Aggregation-heavy | 2.5x indexer vCPUs | 1.0–1.5x | 6 GB/vCPU |

Searchers also follow the same Helm tier table. Pick a tier the same way as indexers — favor a few mid-sized pods over many tiny ones.

## Step 9: Fixed overhead (Other services)

These scale based on cluster volume. The doc's baseline numbers are right for small/medium clusters; real-world deployments at 50+ TB/day double them.

**Small/medium clusters (<50 TB/day):**

| Service       | vCPUs | RAM  | Replicas | Total |
| ------------- | ----- | ---- | -------- | ----- |
| Control Plane | 2     | 4 GB | 1        | 2 vCPU / 4 GB |
| Metastore     | 2     | 4 GB | 2        | 4 vCPU / 8 GB |
| Janitor       | 2     | 4 GB | 1        | 2 vCPU / 4 GB |
| **Total**     |       |      |          | **8 vCPU / 16 GB** |

**Large clusters (≥50 TB/day):** double the per-replica resources. This matches what experienced practitioners deploy.

| Service       | vCPUs | RAM  | Replicas | Total |
| ------------- | ----- | ---- | -------- | ----- |
| Control Plane | 4     | 8 GB | 1        | 4 vCPU / 8 GB |
| Metastore     | 4     | 8 GB | 2        | 8 vCPU / 16 GB |
| Janitor       | 4     | 8 GB | 1        | 4 vCPU / 8 GB |
| **Total**     |       |      |          | **16 vCPU / 32 GB** |

## Step 10: Postgres

| Cluster size | Postgres recommendation | AWS RDS instance |
| --- | --- | --- |
| <50 TB/day  | 1 vCPU / 4 GB RAM, Multi-AZ | `db.t4g.medium` |
| ≥50 TB/day  | 4 vCPU / 16 GB RAM, Multi-AZ | `db.m7g.xlarge` or `db.r7g.large` |

Always recommend Multi-AZ — Postgres outage = control plane outage. The bump at 50+ TB/day reflects real-world practice; metastore query rate scales with searcher pod count, and bigger clusters drive more concurrent metadata operations.

## Step 11: Total cluster summary

```
total_vcpus  = (indexer_pod_count × per_pod_indexer_vcpu)
             + (searcher_pod_count × per_pod_searcher_vcpu)
             + 8  // fixed overhead
             + 1  // postgres

total_ram_gb = (indexer_pod_count × per_pod_indexer_ram)
             + (searcher_pod_count × per_pod_searcher_ram)
             + 16  // fixed overhead
             + 4   // postgres

total_disk_gb = indexer_pod_count × 250  // minimum per pod
```

Note: object storage (S3 / Azure Blob / GCS) is separate and effectively unbounded — it grows with retention. Estimate roughly:

```
object_storage_GB = daily_TB × 1000 × retention_days × compression_ratio
```

Compression for log data is typically **5–10x** depending on log structure (JSON-heavy logs compress better than free-form text). That maps to a compression ratio of **0.10 to 0.20** of raw volume. **Use 0.15 as a balanced default** — it's the midpoint of practitioner-observed ranges. Use 0.20 for free-form/binary-ish logs, 0.10 for structured JSON.

## Worked example (matching the doc)

**Input:** 1 TB/day, balanced posture, no peak provided

1. Sustained: 11.6 MB/s
2. Peak (1.5x): 17.4 MB/s
3. Raw indexer vCPUs: 17.4 / 5 = 3.48
4. Balanced multiplier: 3.48 × 1.4 = 4.87 vCPUs
5. Pick `large` tier (2 vCPU/pod): ceil(4.87/2) = 3 pods, +1 for N+1 = **4 large indexer pods** (8 vCPU / 32 GB total)
6. Searchers: 8 × 2.0 = 16 vCPUs → 4 `large` pods or 2 `xlarge` pods
7. Plus 8 vCPU/16 GB overhead, plus Postgres

**Compare to doc's example** (which uses no peak multiplier and no N+1): 3 vCPU / 12 GB / 200 GB disk single pod. That's a *lean, no-HA* baseline. Our balanced+HA recommendation is more realistic for a real deployment.
