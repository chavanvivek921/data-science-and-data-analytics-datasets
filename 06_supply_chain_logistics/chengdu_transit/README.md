# Public Transportation Infrastructure Coupled Networks

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/documents/public-transportation-infrastructure-coupled-networks) · [10.21227/dnrh-tx25](https://doi.org/10.21227/dnrh-tx25) · [Download instructions and references](source.md)

**Supply chain and logistics** · Advanced · ZIP with CSV

The Chengdu bus and metro network connects adjacent stops on included lines. The source excludes selected low-density services.

| File coverage | Features or structure |
| --- | --- |
| 1,407 bus and 16 subway lines | Route lists and GeoJSON |

The published graph size refers to a derived network. Raw route files contain ordered stop lists.

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| Station | node key |
| Adjacent station | node key |
| Link | graph edge |

## Practice project

**How concentrated is connectivity among stops?**

Track mean degree and connected component count.

- **Python** — Construct an undirected graph and inspect isolated components.
- **SQL** — Union both edge directions and count distinct neighbors per node.
- **Power BI** — Stop connectivity histogram and high-degree stops. Include the observation count and active filters.

## License and access

Subscription · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Link only under the collection policy for subscription files. [Review provenance and usage conditions](source.md).
