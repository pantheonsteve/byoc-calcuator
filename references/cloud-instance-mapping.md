# Cloud Instance Type Mapping

Maps Helm sizing tiers to specific cloud instance types on AWS, Azure, and GCP. These are starting recommendations — customers may have organizational preferences (graviton-only, reserved instances, sustained-use discounts) that override these.

## Selection principles

- **Compute-optimized over general-purpose** for indexers and searchers — they're CPU-bound on ingestion and query work, not memory-bound.
- **ARM (Graviton/Ampere) where available** — better price-performance for log indexing workloads, which compile cleanly on ARM. Recommend ARM as the default when the customer has no x86 dependency.
- **gp3 / Premium SSD / Balanced PD** for indexer disks — SSD-backed, network-attached, redundant.
- **Avoid burstable instance families** (t3, B-series, e2-small) for indexers and searchers — sustained CPU work will exhaust burst credits.

## Indexer instance recommendations

| Helm tier | vCPU/RAM | AWS (Graviton) | AWS (x86) | Azure | GCP |
| --- | --- | --- | --- | --- | --- |
| large    | 2 / 8 GB    | `c7g.large`     | `c7i.large`     | `Standard_D2as_v5`  | `c4-standard-2`  |
| xlarge   | 4 / 16 GB   | `c7g.xlarge`    | `c7i.xlarge`    | `Standard_D4as_v5`  | `c4-standard-4`  |
| 2xlarge  | 8 / 32 GB   | `c7g.2xlarge`   | `c7i.2xlarge`   | `Standard_D8as_v5`  | `c4-standard-8`  |
| 4xlarge  | 16 / 64 GB  | `c7g.4xlarge`   | `c7i.4xlarge`   | `Standard_D16as_v5` | `c4-standard-16` |
| 6xlarge  | 24 / 96 GB  | `c7g.8xlarge` (oversize RAM) | `c7i.8xlarge` | `Standard_D32as_v5` (oversize) | `c4-standard-32` (oversize) |
| 8xlarge  | 32 / 128 GB | `c7g.8xlarge`   | `c7i.8xlarge`   | `Standard_D32as_v5` | `c4-standard-32` |

Note: cloud instance families typically come in 2/4/8/16/32 vCPU sizes, so the 6xlarge Helm tier (24 vCPU) doesn't have an exact match — you either oversize to 32 vCPU or run two 4xlarge-equivalent pods.

## Searcher instance recommendations

Searchers benefit from more RAM than indexers when the workload is aggregation-heavy. For balanced/term-heavy workloads, the same compute-optimized families above work fine. For aggregation-heavy workloads, switch to general-purpose or memory-optimized:

| Workload | AWS (Graviton) | AWS (x86) | Azure | GCP |
| --- | --- | --- | --- | --- |
| Term-heavy / balanced | Same as indexer | Same as indexer | Same as indexer | Same as indexer |
| Aggregation-heavy | `m7g.*` (general) or `r7g.*` (memory) | `m7i.*` or `r7i.*` | `Standard_E*as_v5` | `n4-highmem-*` |

## Indexer disk recommendations

| Cloud | Disk type | Notes |
| --- | --- | --- |
| AWS  | `gp3`, 250 GB minimum, 3000 IOPS baseline | Default IOPS more than covers the 320 IOPS/vCPU requirement. Bump throughput if cluster exceeds 200 MB/s/vCPU. |
| Azure | Premium SSD v2 or P15 (Premium SSD), 256 GB | P15 gives 1100 IOPS baseline, sufficient for most. Premium SSD v2 lets you tune IOPS/throughput independently. |
| GCP  | Hyperdisk Balanced or `pd-ssd`, 250 GB | Hyperdisk Balanced is the modern default; pd-ssd works for smaller clusters. |

**Never use ephemeral / instance-store SSDs** (EC2 i-series instance store, Azure ephemeral OS disk, GCP local SSD). The doc is explicit: WAL is not replicated, so disk failure means data loss.

## Postgres recommendations

| Cloud | Service | Default size | HA configuration |
| --- | --- | --- | --- |
| AWS   | RDS for PostgreSQL    | `db.t4g.medium` (2 vCPU / 4 GB) | Multi-AZ enabled, single standby |
| Azure | Azure Database for PostgreSQL — Flexible Server | `Standard_B2s` or `Standard_D2as_v5` | Zone-redundant HA |
| GCP   | Cloud SQL for PostgreSQL | `db-custom-2-4096` or `db-perf-optimized-N-2` | Regional (multi-zone) availability |

`t4g.medium` is the doc's specific recommendation for AWS. The other clouds don't have a directly-named recommendation — these are equivalents.

## Object storage

| Cloud | Service | Notes |
| --- | --- | --- |
| AWS   | S3 (Standard or Intelligent-Tiering) | Intelligent-Tiering recommended for retention >30 days |
| Azure | Blob Storage (Hot or Cool tier) | Cool tier for older splits if access pattern is read-rare |
| GCP   | Cloud Storage (Standard or Nearline) | Nearline for older splits |

Object storage cost dominates retention cost at scale. For 50 TB/day at 30-day retention with 0.2 compression, that's ~300 TB stored — a meaningful line item.

## Network egress note

Datadog Agents send logs to indexers within the customer's VPC, so ingestion is intra-VPC (free or cheap). The main egress cost is metadata/control-plane traffic to Datadog, which is small. Object storage traffic stays intra-region. Cross-AZ traffic for HA replicas is the main thing to flag — recommend keeping the cluster in a single region with multi-AZ for HA.
