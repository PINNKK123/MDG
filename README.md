[README.md](https://github.com/user-attachments/files/29326907/README.md)
# MDG Landslide Deformation Prediction

This repository provides supplementary materials for the **Multi-relational Dynamic Graph (MDG)** framework for InSAR time-series landslide deformation prediction.

The repository is intended for manuscript review and reproducibility description. It contains the model concept, configuration template, data schema, node metadata schema, train/validation/test protocol, and high-level pseudocode. It should be cited as a location for **code skeleton, model configuration, data schema, and reproducibility documents**.

## Repository Structure

```text
.
|-- configs/
|   |-- mdg_default.yaml
|   `-- ablation_57nodes.yaml
|-- data/
|   |-- README.md
|   |-- example_schema.csv
|   `-- node_metadata_schema.csv
|-- docs/
|   |-- data_fields.md
|   |-- model_configuration.md
|   |-- pseudocode.md
|   `-- train_val_test_split.md
`-- src/
    `-- mdg_landslide/
        |-- __init__.py
        `-- conceptual_mdg.py
```

## Model Overview

MDG predicts one-step-ahead cumulative landslide deformation for multiple spatial nodes. For each node, the displacement sequence is represented through trend, periodic, and residual components. Spatial interaction is described by multi-relation graph priors and a sample-level dynamic relation.

The main conceptual modules are:

- **Physical graph**: centroid-distance prior between InSAR nodes.
- **Data graph**: displacement and hydro-climatic correlation prior.
- **Mechanism graph**: deformation-mechanism similarity prior.
- **Sample-level dynamic graph**: adaptive relation inferred from the current deformation state.
- **Component-guided propagation**: separate treatment of trend, periodic, and residual information.
- **Gated fusion**: controlled fusion of temporal and graph information.

## Data Format

The expected node-level data format is a CSV file with:

- `Date`: acquisition date.
- `node_i`: cumulative displacement of node `i` in millimeters.
- Hydro-climatic factors such as rainfall, cumulative rainfall, temperature, and soil moisture.
- Optional decomposition columns: `trend_node_i`, `periodic_node_i`, `residual_node_i`.

A minimal structural example is provided in [data/example_schema.csv](data/example_schema.csv). Node metadata format is provided in [data/node_metadata_schema.csv](data/node_metadata_schema.csv). Detailed field descriptions are in [docs/data_fields.md](docs/data_fields.md).

## Train/Validation/Test Split

The default protocol uses chronological splitting:

- Training: 70%
- Validation: 10%
- Test: 20%

No random shuffling is applied across time. The test set is always the last temporal segment. See [docs/train_val_test_split.md](docs/train_val_test_split.md).

## Configuration Template

The high-level model configuration is stored in [configs/mdg_default.yaml](configs/mdg_default.yaml). It records only the main experimental protocol and model modules:

- `lookback: 8`
- `horizon: 1`
- `train_ratio: 0.70`
- `val_ratio: 0.10`
- `test_ratio: 0.20`
- temporal decomposition
- multi-relation graph priors
- sample-level dynamic graph
- component-guided propagation
- gated fusion
- optimizer: Adam
- learning rate: `1.0e-4`
- batch size: `16`
- hidden dimension: `64`
- dropout: `0.05`

See [docs/model_configuration.md](docs/model_configuration.md) for details.

## Ablation Variants

The recommended structural ablation settings are:

| Variant | Removed or constrained module | Purpose |
|---|---|---|
| `MDG-full` | None | Full model |
| `Static-graph MDG` | Sample-level dynamic graph | Tests the contribution of dynamic graph adaptation |
| `Distance-prior MDG` | Data/mechanism relation priors | Tests whether multi-relation priors outperform distance-only graphs |
| `Unified-propagation MDG` | Component-wise graph propagation | Tests the contribution of component-wise graph propagation |
| `Gate-free MDG` | Dynamic graph and spatial propagation gates | Tests whether gates suppress negative transfer |

## Pseudocode

High-level training and model-forward pseudocode is provided in [docs/pseudocode.md](docs/pseudocode.md). The file is intentionally conceptual and describes the workflow without implementation-specific details.

## Data and Code Availability Scope

This repository should be cited as the location of **code concept, model configuration, data schema, node metadata schema, and reproducibility documentation**.

The full node-level data, node metadata used in the paper, raw InSAR products, and site-specific training scripts are not included in this public repository due to data size and project-specific processing constraints. They are available from the corresponding author upon reasonable request, subject to data-use constraints.

Suggested data/code availability wording:

```text
The model configuration, conceptual code skeleton, data schema, and reproducibility documents related to this study are available at https://github.com/PINNKK123/MDG. The Sentinel-1 SAR data used in this study are publicly available from the Alaska Satellite Facility. The DEM and climate-hydrological data are available from publicly accessible data sources. The remaining data that support the findings of this study are available from the corresponding author upon reasonable request.
```

Tested documentation environment: Python 3.10. The conceptual source file uses only the Python standard library.
