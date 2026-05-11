# Helm Chart References

Direct links to the BYOC Logs (CloudPrem) Helm chart configuration. **Surface these in internal-mode summaries only** — customers don't need the GitHub spelunking.

## Repository
- Main repo: https://github.com/DataDog/helm-charts
- Chart path: `charts/cloudprem/`

## Key files

| Component | File | Direct link |
| --- | --- | --- |
| Main values | `values.yaml` | https://github.com/DataDog/helm-charts/blob/main/charts/cloudprem/values.yaml |
| Sizing tier definitions | `sizing-map.yaml` | https://github.com/DataDog/helm-charts/blob/main/charts/cloudprem/sizing-map.yaml |

## Specific config sections

These line numbers are stable enough at the time of writing; if a customer reports stale links, point them at the file and the section name.

| Component | Section in values.yaml | Reference link |
| --- | --- | --- |
| Indexers | `indexer:` block | https://github.com/DataDog/helm-charts/blob/main/charts/cloudprem/values.yaml#L299 |
| Searchers | `searcher:` block | https://github.com/DataDog/helm-charts/blob/main/charts/cloudprem/values.yaml#L153 |
| Control Plane | `controlPlane:` block | https://github.com/DataDog/helm-charts/blob/main/charts/cloudprem/values.yaml#L538 |
| Metastore | `metastore:` block | https://github.com/DataDog/helm-charts/blob/main/charts/cloudprem/values.yaml#L450 |
| Janitor | `janitor:` block | https://github.com/DataDog/helm-charts/blob/main/charts/cloudprem/values.yaml#L622 |

## Sizing tier reference

The `podSize` parameter (used in `indexer.podSize` and `searcher.podSize`) maps to entries in `sizing-map.yaml`. The 4xlarge entry, which is the most commonly recommended tier for production deployments, is at:

https://github.com/DataDog/helm-charts/blob/main/charts/cloudprem/sizing-map.yaml#L101

## How to surface in output

In internal-mode summaries, include a "Helm chart references" section like:

```
## Helm chart references
- Indexer config: helm-charts/cloudprem/values.yaml#L299
- Searcher config: helm-charts/cloudprem/values.yaml#L153
- Supporting services: Control Plane (#L538), Metastore (#L450), Janitor (#L622)
- Sizing tier definitions: helm-charts/cloudprem/sizing-map.yaml
```

Don't paste the full URLs in customer-facing output — they're noise for someone who isn't going to be editing the chart themselves.
