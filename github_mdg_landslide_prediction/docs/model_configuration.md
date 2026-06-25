# Model Configuration Template

This document summarizes the major model configuration groups used by MDG. Detailed implementation-specific parameters that depend on dataset scale are reported in the manuscript or can be provided upon reasonable request.

## Data and Split

| Key | Default | Meaning |
|---|---:|---|
| `train_ratio` | `0.70` | Chronological training ratio. |
| `val_ratio` | `0.10` | Chronological validation ratio. |
| `test_ratio` | `0.20` | Chronological test ratio. |
| `lookback` | `8` | Number of historical acquisition steps used as model input. |
| `horizon` | `1` | One-step-ahead prediction horizon. |

## Temporal Decomposition

| Key | Default | Meaning |
|---|---:|---|
| `use_temporal_decomposition` | `true` | Represent displacement as trend, periodic, and residual components. |

## Graph Priors

MDG uses three static priors and one sample-level dynamic graph:

| Key | Default | Meaning |
|---|---:|---|
| `physical_distance` | `true` | Use node spatial distance to form a physical relation prior. |
| `data_correlation` | `true` | Use deformation and hydro-climatic similarity to form a data relation prior. |
| `mechanism_similarity` | `true` | Use deformation-mechanism similarity to form a mechanism relation prior. |
| `use_sample_dynamic_graph` | `true` | Adapt node relations according to the current deformation state. |

## Gating and Propagation

| Key | Default | Meaning |
|---|---:|---|
| `use_component_guided_propagation` | `true` | Propagate trend, periodic, and residual information with component awareness. |
| `use_gated_fusion` | `true` | Control the contribution of graph messages to reduce negative transfer. |

## Training Summary

| Key | Default | Meaning |
|---|---:|---|
| `temporal_encoder` | `GRU` | Temporal encoder used in the MDG framework. |
| `hidden_dim` | `64` | Representative hidden dimension used in the configuration template. |
| `dropout` | `0.05` | Dropout rate used in the configuration template. |
| `optimizer` | `Adam` | Optimizer used for model training. |
| `learning_rate` | `1.0e-4` | Learning rate used in the configuration template. |
| `batch_size` | `16` | Batch size used in the configuration template. |
| `early_stopping` | `true` | Validation-based model selection is used. |

## Reported Metrics

The paper reports MAE, RMSE, and R^2 for cumulative displacement prediction. Additional diagnostic metrics can be used internally, but they are not required to understand the public configuration template.
