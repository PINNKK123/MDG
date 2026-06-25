# Conceptual Pseudocode

This document gives a compact conceptual view of the MDG pipeline. It provides a high-level workflow for understanding the MDG implementation and reproducing the main experimental protocol.

## Training Pipeline

```text
Input:
  CSV with Date, node_i, hydro-climatic factors, optional components
  configuration dictionary cfg

1. Load CSV:
   df, node_cols, climate_cols = load_csv_data(csv_path)

2. Chronological split:
   train = first 70%
   val   = next 10%
   test  = last 20%

3. Prepare data:
   - decompose displacement into trend, periodic, residual
   - build physical graph A_phys
   - build data graph A_data
   - build mechanism graph A_mech

4. Build MDG:
   model = MDG framework with temporal, graph, and gated fusion modules

5. Train:
   for epoch in 1 ... max_epochs:
       for batch in train_loader:
           pred = model(batch, priors=[A_phys, A_data, A_mech])
           loss = prediction loss + optional regularization terms
           update model parameters

       evaluate on validation set
       select model according to validation performance

6. Test:
   predict on test set
   compute MAE, RMSE, and R^2
```

## Model Forward Pass

```text
Input:
  trend history X_tr
  periodic history X_pe
  residual history X_rs
  hydro-climatic history C
  static priors A_phys, A_data, A_mech

1. Encode each component:
   h_tr = TemporalEncoder(X_tr, C)
   h_pe = TemporalEncoder(X_pe, C)
   h_rs = TemporalEncoder(X_rs, C)

2. Build graph context:
   context = statistics of recent trend, periodic, residual,
             total displacement rate, acceleration, and time interval

3. Generate sample-level dynamic graph:
   Q = Linear(h_seed)
   K = Linear(h_seed)
   A_dyn = softmax(Q K^T / temperature)
   A_dyn = top-k(A_dyn) under physical support

4. Fuse static and dynamic relations:
   A_data' = (1 - g_dyn) * A_data + g_dyn * A_dyn
   alpha = softmax(MLP(context, climate_state))
   A_mix = alpha_phys * A_phys
         + alpha_data * A_data'
         + alpha_mech * A_mech

5. Graph propagation:
   message = A_mix * h_component
   gated_message = Gate(h_component, message)

6. Component-wise residual correction:
   trend correction    = f_tr(h_tr, gated_message)
   periodic correction = f_pe(h_pe, gated_message)
   residual correction = f_rs(h_rs, gated_message)

7. Prediction:
   delta_pred = fused temporal and graph-informed correction

   total_pred = last_total + delta_pred

Output:
  predicted cumulative displacement
  predicted displacement increment
  graph weights and explainability tensors
```

## Structural Ablation Logic

```text
MDG-full:
  keep all modules

Static-graph MDG:
  remove the sample-level dynamic graph

Distance-prior MDG:
  use physical-distance relation only

Unified-propagation MDG:
  use one shared propagation path for all components

Gate-free MDG:
  remove graph and prediction gates
```
