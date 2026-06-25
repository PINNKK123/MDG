# Train/Validation/Test Split

MDG uses a chronological split because landslide displacement prediction is a time-series forecasting task. The default split is:

| Subset | Ratio | Time segment |
|---|---:|---|
| Training | 70% | Earliest observations |
| Validation | 10% | Middle observations after training |
| Test | 20% | Latest observations |

For a sequence with `T` acquisition dates:

```text
train_end = floor(T * train_ratio)
val_end   = floor(T * (train_ratio + val_ratio))

train = [0, train_end)
val   = [train_end, val_end)
test  = [val_end, T)
```

The conceptual split protocol is:

```text
sort observations by Date
use the earliest 70% for training
use the next 10% for validation
use the latest 20% for testing
```

## Forecasting Protocol

The model uses a lookback window of historical observations to predict the next acquisition step:

```text
X_t = observations from [t - lookback + 1, ..., t]
y_t = displacement at t + horizon
```

Default values:

```yaml
lookback: 8
horizon: 1
```

The validation set is used for model selection. The test set remains unseen during training and validation.

## Time-order Control

The experimental protocol follows the time order of the InSAR acquisition sequence:

- Time ordering is preserved.
- No random temporal shuffling is used.
- The test set is evaluated only after model selection.

All normalization parameters and preprocessing statistics should be fitted using the training set only and then applied to the validation and test sets. Static graph priors are estimated from the training period, while sample-level dynamic graphs are generated only from the current historical input window.
