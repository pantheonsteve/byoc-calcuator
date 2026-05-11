# Calibration: 90 TB/day Real-World Reference

This is a calibration check for the skill — a real recommendation produced by an experienced practitioner for a 90 TB/day PoC. **Run the skill on this scenario after each iteration** and compare against these numbers. The skill doesn't have to match exactly — practitioners make judgment calls — but big divergences should be principled.

## Inputs
- Daily volume: **90 TB/day** (1,044 MB/s sustained)
- Cloud: not specified (the reference uses generic vCPU/RAM)
- Posture: closest to "conservative" (1.84x headroom factor in the reference)
- Query workload: balanced/unspecified — practitioner says "start at 20 replicas and monitor"

## Reference recommendation

### Indexers
- **25 pods × 4xlarge** (16 vCPU / 64 GB) — note: 4xlarge, NOT 8xlarge despite massive scale
- 24 × 16 × 5 = **2000 MB/s capacity** vs. 1044 MB/s needed = ~1.92x headroom
- Storage: **200 GiB per pod**, local SSD or sufficient IOPS (5,120 IOPS needed per pod)

### Searchers
- **20 pods × 4xlarge** (16 vCPU / 64 GB)
- Searchers are 0.8x the indexer pod count — NOT 2x. The practitioner explicitly says "start at 20 replicas and monitor."

### Supporting services (each 4 vCPU / 8 GB, double the doc baseline)
- Control Plane: 1 replica × 4 vCPU / 8 GB
- Metastore: 2 replicas × 4 vCPU / 8 GB
- Janitor: 1 replica × 4 vCPU / 8 GB

### Postgres
- **4 vCPU / 16 GB** (4x the doc baseline of 1 vCPU / 4 GB)

### Object storage (MinIO referenced)
- Raw: 90 TB × 30 days = 2,700 TB
- Compressed footprint: **5–10x compression** → 270–540 TB (compression ratio 0.10–0.20)

## Calibration checks (after each iteration)

When running the skill on 90 TB/day, conservative posture, balanced query, 30-day retention, the output should:

1. **Indexer total vCPU:** within 20% of 400 (target 320-480 vCPU). Real ref = 400.
2. **Indexer pod size:** prefer 4xlarge or 6xlarge over 8xlarge — at scale, smaller pods are operationally preferable.
3. **Searcher total vCPU:** the skill will likely overshoot here because the doc says 2x and the practitioner uses ~0.8x. **This is a known divergence.** The skill should at minimum flag in internal mode that searcher counts are workload-dependent and the customer should "start at this number and monitor." Acceptable range: skill output up to 800 vCPU is OK if it's flagged as workload-dependent.
4. **Storage per pod:** acceptable to be 200-250 GB. Real ref uses 200; doc says 250.
5. **Supporting services / Postgres:** at 50+ TB/day, supporting services and Postgres should scale up beyond the doc's small-cluster baseline.
6. **High-scale flag:** must trigger at 90 TB/day.
7. **Object storage estimate:** the compression range 0.10-0.20 is real; default of 0.2 is the conservative end.

## What the skill should produce in internal mode

The internal summary for 90 TB should include language like:
- "Indexer pod count is sized to give ~2x headroom over sustained ingestion at the recommended capacity."
- "Searcher count is a starting point — actual need depends on query workload, concurrency, and time windows scanned. Recommend starting here and monitoring."
- Helm chart line-links for indexer / searcher / supporting service config.
- High-scale callout pointing toward multi-cluster sharding consideration.

## Notes on philosophy divergence

The reference uses a **capacity-headroom** framing rather than an **input-padding** framing:
- **Input-padding** (skill's default): "Apply 1.75x conservative multiplier to peak ingestion = 1827 MB/s of theoretical need, size for that."
- **Capacity-headroom** (real-world): "Recommend N pods, show that the resulting capacity is X MB/s — which is 2x your sustained rate, leaving room for peaks."

Both arrive at similar numbers; the framings differ in what they ask the SE to think about. The skill should support both via a toggle.
