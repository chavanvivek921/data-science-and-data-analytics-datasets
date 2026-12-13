# Conveyor Blockages at a Food Logistics Warehouse

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/documents/conveyor-blockages-food-logistics-warehouse) · [10.21227/e3b2-q809](https://doi.org/10.21227/e3b2-q809) · [Download instructions and references](source.md)

**Supply chain and logistics** · Intermediate · CSV

A food warehouse recorded box arrivals and available cranes. The event clock may be offset for anonymity.

| File coverage | Features or structure |
| --- | --- |
| 177,185 events | 4 columns |

Each row records the arrival of one box. Use relative timestamps to measure gaps.

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| timestamp | relative time |
| SKU | product key |
| Lane | category |
| StackerCranes | list of available crane and warehouse pairs |

## Practice project

**Which lanes face arrival bursts during low crane availability?**

Track peak arrivals per interval and share of events with no available crane.

- **Python** — Replay arrivals in time order and estimate rolling demand against available capacity.
- **SQL** — Calculate interarrival gaps with LAG partitioned by lane.
- **Power BI** — Lane-by-interval heatmap with crane availability. Include the observation count and active filters.

## License and access

Subscription · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Link only under the collection policy for subscription files. [Review provenance and usage conditions](source.md).
