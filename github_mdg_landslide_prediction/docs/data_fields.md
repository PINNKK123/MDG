# Node-level Data Fields

The input data are stored as a CSV file. Each row corresponds to one InSAR acquisition date, and each `node_i` column corresponds to the cumulative displacement of one spatial node.

## Required Fields

| Field | Type | Unit | Description |
|---|---|---:|---|
| `Date` | date/string | - | Acquisition date. |
| `node_i` | float | mm | Cumulative displacement of node `i`. Examples: `node_1`, `node_2`, `node_57`. |

The node IDs do not need to be continuous. For example, a 57-node dataset can contain `node_1` to `node_48` and `node_50` to `node_57` if one node is excluded.

## Hydro-climatic Fields

The following fields were used in the experiments.

| Group | Field | Unit | Meaning |
|---|---|---:|---|
| External triggering factor | `Daily_Rainfall_mm` | mm | Daily rainfall. |
| External triggering factor | `Temperature_C` | degrees Celsius | Air temperature. |
| External triggering factor | `3days_Cumulative_Rainfall_mm` | mm | 3-day cumulative rainfall. |
| External triggering factor | `7days_Cumulative_Rainfall_mm` | mm | 7-day cumulative rainfall. |
| External triggering factor | `12days_Cumulative_Rainfall_mm` | mm | 12-day cumulative rainfall. |
| External triggering factor | `24days_Cumulative_Rainfall_mm` | mm | 24-day cumulative rainfall. |
| External triggering factor | `Antecedent_Precipitation_Index` | - | Antecedent precipitation index. |
| Internal seepage proxy | `Soil_Moisture_L1_0-7cm` | volumetric ratio | Soil moisture at 0-7 cm. |
| Internal seepage proxy | `Soil_Moisture_L2_7-28cm` | volumetric ratio | Soil moisture at 7-28 cm. |
| Internal seepage proxy | `Soil_Moisture_L1_12D_Delta` | volumetric ratio | 12-day change in shallow soil moisture. |
| Internal seepage proxy | `Soil_Moisture_L2_12D_Delta` | volumetric ratio | 12-day change in deeper soil moisture. |
| Internal seepage proxy | `Soil_Moisture_Shallow_Avg` | volumetric ratio | Mean shallow soil moisture. |

## Optional Decomposition Fields

If available, the data table can include decomposed displacement components:

| Field pattern | Type | Unit | Description |
|---|---|---:|---|
| `trend_node_i` | float | mm | Trend component of `node_i`. |
| `periodic_node_i` | float | mm | Periodic component of `node_i`. |
| `residual_node_i` | float | mm | Residual component of `node_i`. |

For every `node_i`, the recommended optional decomposition fields are:

```text
trend_node_i
periodic_node_i
residual_node_i
```

If these fields are not provided, the framework can estimate component representations internally.

## Node Metadata

Physical graph construction uses node centroid coordinates or equivalent pixel-derived spatial information. A metadata schema is provided in `data/node_metadata_schema.csv`.

Recommended metadata fields:

| Field | Description |
|---|---|
| `node_id` | Integer node ID matching `node_i`. |
| `x` or `lon` | Horizontal coordinate or longitude. |
| `y` or `lat` | Vertical coordinate or latitude. |
| `pixel_count` | Number of InSAR pixels represented by the node. |

The full node coordinates, deformation-unit boundaries, and processed node-level data used in the paper are not included in this public repository and are available from the corresponding author upon reasonable request.
