# Activity Prediction — Project Summary

**Challenge:** OpenADMET PXR Induction Challenge

Our submission approaches PXR induction prediction as part of a broader ADMET modeling problem rather than as an isolated single-endpoint regression task. We integrated the three PXR-relevant endpoints into an established multi-task ADMET pipeline, jointly training them with 22 additional ADMET assays as a unified 25-task problem. We then ensembled five complementary backbone architectures and applied a conservative nearest-analog residual correction calibrated on the released Phase-1 labels.

The final submitted model achieves an estimated **RAE of 0.5605** under scaffold-clustered cross-validation, our proxy for generalization to the held-back analog set.

---

## 1. Data Curation

The challenge provided five source tables: a dose-response dataset (`drc`, 4,139 pEC50 measurements), a PXR-null counter-assay dataset (2,859 measurements), a single-concentration screen (10,870 compounds across four concentrations), and two lower-purity datasets (`crude`, `mu_scale`). Based on signal quality, redundancy, and mechanistic relevance, we reduced these sources to three training tasks.

### PXR_pEC50 — Primary Task

**N = 4,139**

The raw `pEC50` value from the dose-response dataset was used directly as the primary label. We evaluated batch-centering, corresponding to the baseline model’s on-the-fly normalization strategy, but rejected it because it substantially degraded performance by collapsing the native target scale. Therefore, the original pEC50 scale was preserved.

This is the challenge-scored endpoint, evaluated using RAE.

### PXR_null_pEC50 — Auxiliary Task

**N = 2,859**

The PXR-null counter-assay pEC50 was modeled as an independent auxiliary endpoint rather than converted into a selectivity difference against the primary dose-response signal. The primary and null signals showed only weak correlation, indicating that non-specific activity provides complementary information rather than redundant supervision.

When selectivity information is needed, it can be recovered post hoc as the difference between the predicted primary and null heads.

### PXR_screen_log2fc — Auxiliary Task

**N ≈ 10,747**

For the single-concentration screen, we used the `log2_fc_estimate` at **8.251 µM**, averaged per compound across the assay library. Concentrations were not pooled because the fold-change signal is dose-dependent. Mixing concentrations or using a maximum-over-concentration label degraded the potency relationship.

The 8.251 µM condition provided the best balance between signal alignment and assay breadth. It correlated strongly with true potency, while higher concentrations showed saturation and increased contamination from non-specific or cytotoxic activity. This endpoint therefore served as a broad, well-aligned auxiliary task for multi-task transfer.

### Excluded Low-Purity Sets

The `crude` and `mu_scale` datasets were not used as direct training heads. These measurements share the same endpoint as the primary PXR_pEC50 task and are therefore redundant rather than complementary. Given their smaller size and lower measurement purity, including them as additional heads was expected to introduce more noise than useful signal. They were retained only for downstream correction-anchor ablations.

### Leakage Control

All SMILES strings were canonicalized with RDKit before overlap checks. After canonicalization, the Phase-1 evaluation set showed zero overlap with the 4,139-compound primary training set and zero train/test overlap within each task. Canonicalization was essential because raw string matching can miss tautomeric or kekulé-level duplicates.

---

## 2. Modeling Approach: 25-Task Multi-Task Learning

Instead of training a PXR-only model, we merged the three curated PXR tasks with the 22-task TDC ADMET benchmark, producing a single 25-task multi-task learning problem. This design allows data-rich ADMET assays to support representation learning for the more data-limited PXR endpoints.

### Mechanistically Motivated Task Grouping

PXR activation is closely linked to drug–drug interaction liability through transcriptional induction of enzymes such as CYP3A4 and CYP2C9. Accordingly, the three PXR tasks were assigned to the same task group as CYP-Veith, hERG, and P-gp assays, expanding that group from five to eight tasks.

The rationale was that large CYP-related datasets could transfer chemically and mechanistically relevant information into the sparse PXR endpoints through a shared group representation.

### Heterogeneous Dataset Loader

A unified data loader joined the 22 TDC ADMET tasks and the 3 PXR tasks by canonical SMILES using an outer merge. The resulting training table contained 25 task columns. Missing labels were explicitly masked out of the loss, enabling datasets with different sizes and coverage patterns to be trained jointly in a single run.

---

## 3. Backbone Models and Standalone Performance

We trained 25 models in total: five backbone architectures, each trained with five random seeds for 100 epochs. Standalone performance was evaluated on the released Phase-1 set of 253 compounds using the official RAE metric. MAP denotes our joint-fusion model that combines CheMeleon, GraphMVP, and MoLFormer representations into a single multi-modal predictor.

| Architecture       |                                                            Training Regime | 5-Seed Mean RAE | Interpretation                                   |
| ------------------ | -------------------------------------------------------------------------: | --------------: | ------------------------------------------------ |
| MTL-MAP            | Joint fusion of CheMeleon, GraphMVP, and MoLFormer + Kendall uncertainty weighting |      **0.6158** | Best single model; strongest multi-modal synergy |
| MTL-Chemprop/D-MPNN |                                      Graph-only, trained from scratch |          0.6260 | Strong learned molecular representation          |
| STL-CheMeleon      |                                           Pretrained model + per-task head |          0.6262 | Stable low-variance specialist                   |
| MTL-GraphMVP       |                      Synthetic graph representation + Kendall uncertainty weighting |          0.6440 | Stable graph-based transfer                      |
| MTL-MoLFormer      |                             Embedding-only + Kendall uncertainty weighting |          0.7248 | Weakest; affected by cross-task interference     |

---

## 4. Ensemble Strategy: Validation-Weighted Blend

Rather than using an equal-weight ensemble, we fit non-negative simplex weights on the held-out validation split, where all five backbone predictions were available. The optimization used a nested out-of-fold procedure aligned with our ADMET leaderboard workflow.

Because RAE is equivalent to mean absolute error divided by a fixed constant on a fixed evaluation set, minimizing validation MAE gives the RAE-optimal blend. Importantly, ensemble weights were learned only from validation data and not from the Phase-1 evaluation set.

| Base Model      | Ensemble Weight |
| --------------- | --------------: |
| CheMeleon (STL) |       **0.519** |
| MAP             |           0.186 |
| Chemprop/D-MPNN |           0.170 |
| GraphMVP        |           0.110 |
| MoLFormer       |       **0.015** |

The per-task specialist received the largest weight, while the weakest backbone was automatically reduced to a near-zero contribution.

```text
Best single model (MAP)          RAE 0.6158
Equal 5-model blend              RAE 0.6119
──────────────────────────────────────────
Validation-weighted 5-blend      RAE 0.5884
```

The validation-weighted blend was therefore used as the ensemble baseline for subsequent calibration.

---

## 5. Post-Hoc Calibration Using Released Phase-1 Labels

After the Phase-1 labels were released, we chose not to retrain the full multi-task model. Incorporating Phase-1 directly into multi-task training would have removed our only out-of-distribution proxy, increased the risk of task interference, and made it harder to estimate generalization to the held-back analog set.

Instead, we treated Phase-1 as a calibration set and evaluated post-processing strategies using scaffold-clustered cross-validation. The 253 Phase-1 compounds themselves were overwritten with their released true labels in the final submission, while the model’s generalization behavior was estimated on scaffold-held-out Phase-1 folds.

### Data Hygiene

All candidate correction pools were canonicalized before use. Three collisions between the low-purity anchor set and the blind test set were identified and removed. Measurement-quality-based reliability weights were assigned to candidate anchors. Phase-1-to-training leakage was re-checked and confirmed to be zero.

### Ensemble Reweighting

We first tested whether refitting ensemble weights with Phase-1 information could improve generalization. This strategy worsened the scaffold-CV estimate, indicating that the original five-model blend had already saturated the available global reweighting signal. The remaining error was therefore unlikely to be recoverable through another global blend.

### Nearest-Analog Residual Correction

The decisive improvement came from a nearest-analog residual correction applied on top of the ensemble prediction. For each compound, the correction term was computed from the residuals of its nearest training analogs, weighted by ECFP4 Tanimoto similarity and anchor reliability.

Hyperparameters were selected using nested scaffold cross-validation with leakage-free base predictions. The selected configuration was intentionally conservative: only the closest analogs above a similarity threshold contributed to the correction. This produced a smooth and stable validation response, supporting a genuine local-bias correction rather than noise fitting.

This step improved RAE from **0.5884** to **0.5660**.

### Low-Purity Anchors

We then added 438 down-weighted low-purity measurements as additional correction anchors. Using the same optimal hyperparameters, this further improved the scaffold-CV estimate to **0.5605**. Because the optimal settings did not change, this gain was interpreted as a robust benefit from additional local residual anchors rather than a post hoc hyperparameter artifact.

### Rejected Higher-Complexity Calibration

A richer local linear recalibration model was also evaluated under the same scaffold-CV gate. It worsened the estimate to **0.5812**, suggesting that the residual signal is local and analog-specific rather than a stable linear trend across neighboring compounds. Given the limited size of the 253-compound calibration set, the simpler correction generalized better.

A paired bootstrap analysis with 2,000 resamples supported the improvement of the final model over the ensemble baseline, with a probability of improvement of **0.996** and a 95% confidence interval of **+0.0277 [0.0075, 0.0478]**.

---

## 6. Final Submitted Model

The final submission consists of:

1. the validation-weighted five-model ensemble;
2. nearest-analog residual correction using high-reliability anchors;
3. additional down-weighted low-purity anchors for local correction;
4. released true labels for the 253 Phase-1 compounds where applicable.

### Phase-1 Scaffold-CV Estimate

**N = 253**

| Metric     | Final Submission | Ensemble Baseline |
| ---------- | ---------------: | ----------------: |
| RAE ↓      |       **0.5605** |            0.5884 |
| MAE ↓      |       **0.4477** |            0.4699 |
| RMSE ↓     |       **0.6482** |            0.6860 |
| R² ↑       |       **0.6055** |            0.5581 |
| Pearson r  |           0.8008 |            0.7899 |
| Spearman ρ |           0.8337 |            0.8265 |

RAE, MAE, and R² improved together, indicating that the RAE gain is not a scale artifact. Spearman correlation improved only modestly, which is consistent with the purpose of the correction: reducing local absolute-value bias rather than primarily changing compound ranking.

Relative to the validation-weighted ensemble baseline, the post-hoc correction reduced RAE by **4.7%** without retraining.

The final submission passed all format checks: 513 activity rows, no missing values, no duplicate entries, fully matched identifiers, and predictions within the required range.


---

## 7. References

1. Burns, J.; Zalte, A.; Green, W. **Descriptor-based Foundation Models for Molecular Property Prediction.** arXiv:2506.15792, 2025. Used as the reference for CheMeleon.
2. Liu, S.; Wang, H.; Liu, W.; Lasenby, J.; Guo, H.; Tang, J. **Pre-training Molecular Graph Representation with 3D Geometry.** arXiv:2110.07728, 2021. Used as the reference for GraphMVP.
3. Ross, J.; Belgodere, B.; Chenthamarakshan, V.; Padhi, I.; Mroueh, Y.; Das, P. **Large-Scale Chemical Language Representations Capture Molecular Structure and Properties.** arXiv:2106.09553, 2021. Used as the reference for MoLFormer.
4. Yang, K.; Swanson, K.; Jin, W.; Coley, C.; Eiden, P.; Gao, H.; Guzman-Perez, A.; Hopper, T.; Kelley, B.; Mathea, M.; Palmer, A.; Settels, V.; Jaakkola, T.; Jensen, K.; Barzilay, R. **Analyzing Learned Molecular Representations for Property Prediction.** arXiv:1904.01561, 2019. Used as the reference for Chemprop / D-MPNN.

