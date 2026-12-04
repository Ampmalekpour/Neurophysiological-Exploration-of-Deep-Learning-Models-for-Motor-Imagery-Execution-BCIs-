# Results report — EEGConformer/HGD

Generated 2026-12-01 19:06 from the saved `results.json` files. TOST margin ±6 percentage points. Results folder: `<class>/results_session/`.

## 2class

### T1. Test accuracy (%) per subject — chance 50.0%

Protocol: train on the official HGD training runs (last 25% = validation, chronological), refit on all training runs, test once on the official test runs. Subject accuracy = seed ensemble (mean softmax of 3 seeds); single seeds in T6. SD = across subjects (n = 14). Random = mean of the random-montage draws.

| Method | S01 | S02 | S03 | S04 | S05 | S06 | S07 | S08 | S09 | S10 | S11 | S12 | S13 | S14 | Mean | SD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 22ch | 81.25 | 93.75 | 96.25 | 98.75 | 92.50 | 91.25 | 83.75 | 91.25 | 82.50 | 100.00 | 70.00 | 98.75 | 82.50 | 97.50 | 90.00 | 8.77 |
| Ours | 78.75 | 93.75 | 97.50 | 97.50 | 87.50 | 88.75 | 82.50 | 91.25 | 80.00 | 98.75 | 66.25 | 100.00 | 85.00 | 98.75 | 89.02 | 9.80 |
| CSP | 78.75 | 92.50 | 96.25 | 98.75 | 88.75 | 87.50 | 75.00 | 81.25 | 83.75 | 97.50 | 65.00 | 98.75 | 80.00 | 98.75 | 87.32 | 10.49 |
| RLF | 78.75 | 92.50 | 95.00 | 98.75 | 88.75 | 86.25 | 77.50 | 85.00 | 77.50 | 100.00 | 70.00 | 100.00 | 87.50 | 97.50 | 88.21 | 9.63 |
| MI | 70.00 | 91.25 | 95.00 | 98.75 | 87.50 | 87.50 | 62.50 | 86.25 | 70.00 | 98.75 | 60.00 | 90.00 | 78.75 | 97.50 | 83.84 | 13.34 |
| Fixed sensorimotor | 78.75 | 87.50 | 95.00 | 97.50 | 83.75 | 83.75 | 78.75 | 82.50 | 77.50 | 100.00 | 72.50 | 100.00 | 80.00 | 91.25 | 86.34 | 8.99 |
| ERD-only | 81.25 | 92.50 | 96.25 | 97.50 | 87.50 | 88.75 | 70.00 | 83.75 | 81.25 | 96.25 | 67.50 | 97.50 | 86.25 | 98.75 | 87.50 | 10.02 |
| Random (mean of draws) | 74.75 | 92.25 | 93.25 | 98.50 | 88.75 | 88.25 | 67.75 | 80.50 | 73.25 | 98.25 | 65.00 | 98.75 | 80.00 | 96.75 | 85.43 | 11.81 |

### T0. Data used per subject

Trials after the class selection of this experiment (training trials include the validation part, which is also used to fit the final model; the test trials are never used for any choice).

| Subject | Training trials (incl. validation) | Validation trials | Test trials | Test trials per class | Majority-class test accuracy (%) | Chance (%) |
|---|---|---|---|---|---|---|
| S01 | 160 | 40 | 80 | left_hand 40, right_hand 40 | 50.00 | 50.00 |
| S02 | 406 | 102 | 80 | left_hand 40, right_hand 40 | 50.00 | 50.00 |
| S03 | 440 | 110 | 80 | left_hand 40, right_hand 40 | 50.00 | 50.00 |
| S04 | 448 | 112 | 80 | left_hand 40, right_hand 40 | 50.00 | 50.00 |
| S05 | 360 | 90 | 80 | left_hand 40, right_hand 40 | 50.00 | 50.00 |
| S06 | 440 | 110 | 80 | left_hand 40, right_hand 40 | 50.00 | 50.00 |
| S07 | 440 | 110 | 80 | left_hand 40, right_hand 40 | 50.00 | 50.00 |
| S08 | 328 | 82 | 80 | left_hand 40, right_hand 40 | 50.00 | 50.00 |
| S09 | 440 | 110 | 80 | left_hand 40, right_hand 40 | 50.00 | 50.00 |
| S10 | 440 | 110 | 80 | left_hand 40, right_hand 40 | 50.00 | 50.00 |
| S11 | 440 | 110 | 80 | left_hand 40, right_hand 40 | 50.00 | 50.00 |
| S12 | 440 | 110 | 80 | left_hand 40, right_hand 40 | 50.00 | 50.00 |
| S13 | 400 | 100 | 80 | left_hand 40, right_hand 40 | 50.00 | 50.00 |
| S14 | 440 | 110 | 80 | left_hand 40, right_hand 40 | 50.00 | 50.00 |

### T2. Montages and profiles

Full list per subject in `T2_montages.csv` (all 12-channel montages are leave-one-subject-out).

| Method | Distinct montages across subjects | Most frequent montage |
|---|---|---|
| Ours | 14 | C3 C4 C1 C2 CP3 FC2 FCz CP2 FC4 Pz CP1 Cz |
| CSP | 14 | C4 CP2 CP3 CP4 C3 CP1 CP6 C6 C2 C1 CP5 FC5 |
| RLF | 14 | CP3 C4 CP2 C2 FC2 FCz CP1 C3 CP4 FC3 CP5 Cz |
| MI | 14 | CPz CP2 FC3 FCz FC6 FC4 CP1 C6 C2 FC5 C3 Pz |
| Fixed sensorimotor | 1 | FC3 FC1 FC2 FC4 C3 C1 Cz C2 C4 CP3 CPz CP4 |
| ERD-only | 13 | C4 C2 C1 C3 CP3 CP1 CP2 Pz CP6 CP4 CP5 CPz |

### T3. Equivalence of each 12-channel montage with all 22 channels (paired TOST)

Difference = montage − 22ch, in percentage points. Equivalent means the 90% CI lies inside the margin; it does not mean identical accuracy.

| Method | n | Mean diff (pp) | SD | 90% CI | TOST p | Equivalent (±6 pp) | Worst subject (pp) | Subjects losing >6 pp | Equivalent at margins (pp) |
|---|---|---|---|---|---|---|---|---|---|
| Ours | 14 | -0.98 | 2.15 | [-2.00, +0.03] | <0.0001 | yes | -5.00 | 0 | 2,3,4,5,6,8,10 |
| CSP | 14 | -2.68 | 3.43 | [-4.30, -1.06] | 0.0015 | yes | -10.00 | 2 | 5,6,8,10 |
| RLF | 14 | -1.79 | 3.20 | [-3.30, -0.27] | 0.0001 | yes | -6.25 | 2 | 4,5,6,8,10 |
| MI | 14 | -6.16 | 5.99 | [-9.00, -3.32] | 0.5392 | no | -21.25 | 5 | 10 |
| Fixed sensorimotor | 14 | -3.66 | 3.65 | [-5.39, -1.93] | 0.0161 | yes | -8.75 | 5 | 6,8,10 |
| ERD-only | 14 | -2.50 | 4.22 | [-4.50, -0.50] | 0.0042 | yes | -13.75 | 2 | 5,6,8,10 |
| Random (mean of draws) | 14 | -4.57 | 4.61 | [-6.75, -2.39] | 0.1335 | no | -16.00 | 4 | 8,10 |

### T4. Saliency montage (Ours) vs every other 12-channel montage

Positive = Ours more accurate. Holm correction across the comparisons in this table.

| Ours vs | n | Mean diff (pp) | 95% CI | paired t p | Holm | Wilcoxon p | Holm | Ours better / tie / worse |
|---|---|---|---|---|---|---|---|---|
| CSP | 14 | +1.70 | [-0.38, +3.77] | 0.1005 | 0.3014 | 0.1306 | 0.3919 | 9 / 2 / 3 |
| RLF | 14 | +0.80 | [-0.81, +2.42] | 0.3024 | 0.3561 | 0.3251 | 0.6502 | 7 / 2 / 5 |
| MI | 14 | +5.18 | [+1.89, +8.47] | 0.0047 | 0.0283 | 0.0041 | 0.0249 | 11 / 2 / 1 |
| Fixed sensorimotor | 14 | +2.68 | [+0.40, +4.96] | 0.0247 | 0.0989 | 0.0363 | 0.1452 | 9 / 3 / 2 |
| ERD-only | 14 | +1.52 | [-0.79, +3.82] | 0.1780 | 0.3561 | 0.3300 | 0.6502 | 6 / 4 / 4 |
| Random (mean of draws) | 14 | +3.59 | [+0.96, +6.22] | 0.0113 | 0.0566 | 0.0052 | 0.0258 | 12 / 0 / 2 |

### T5. Confusion, class balance and majority baseline (chance 50.0%)

Pooled over all subjects, folds and seeds; full matrices in `T5_confusion_matrices.csv`, per subject in `T5_confusion_per_subject.csv`. The last column flags models that collapsed to one class.

| Method | Pooled acc | Per-class recall | Predicted share per class | Mean majority-class acc | Folds predicting one class ≥90% |
|---|---|---|---|---|---|
| 22ch | 90.00 | left_hand 91.2, right_hand 88.8 | left_hand 51.2, right_hand 48.8 | 50.00 | 0 / 14 |
| Ours | 89.02 | left_hand 89.5, right_hand 88.6 | left_hand 50.4, right_hand 49.6 | 50.00 | 0 / 14 |
| CSP | 87.32 | left_hand 89.3, right_hand 85.4 | left_hand 52.0, right_hand 48.0 | 50.00 | 0 / 14 |
| RLF | 88.21 | left_hand 88.8, right_hand 87.7 | left_hand 50.5, right_hand 49.5 | 50.00 | 0 / 14 |
| MI | 83.84 | left_hand 80.0, right_hand 87.7 | left_hand 46.2, right_hand 53.8 | 50.00 | 0 / 14 |
| Fixed sensorimotor | 86.34 | left_hand 86.2, right_hand 86.4 | left_hand 49.9, right_hand 50.1 | 50.00 | 0 / 14 |
| ERD-only | 87.50 | left_hand 87.1, right_hand 87.9 | left_hand 49.6, right_hand 50.4 | 50.00 | 0 / 14 |
| Random (mean of draws) | 85.43 | left_hand 85.3, right_hand 85.5 | left_hand 49.9, right_hand 50.1 | 50.00 | 0 / 70 |

### T6. Seed stability

Grand mean of each single seed, before the seed ensemble used in T1.

| Method | Seeds | Grand mean per seed (%) | Mean across seeds | SD across seeds |
|---|---|---|---|---|
| 22ch | 3 | 42: 85.54, 43: 90.00, 44: 90.45 | 88.66 | 2.72 |
| Ours | 3 | 42: 88.48, 43: 87.68, 44: 87.86 | 88.01 | 0.42 |
| CSP | 3 | 42: 86.79, 43: 85.98, 44: 85.18 | 85.98 | 0.80 |
| RLF | 3 | 42: 86.88, 43: 86.96, 44: 86.61 | 86.82 | 0.19 |
| MI | 3 | 42: 83.39, 43: 82.59, 44: 83.93 | 83.30 | 0.67 |
| Fixed sensorimotor | 3 | 42: 84.82, 43: 87.14, 44: 86.25 | 86.07 | 1.17 |
| ERD-only | 3 | 42: 86.34, 43: 86.88, 44: 87.77 | 86.99 | 0.72 |
| Random (mean of draws) | 3 | 42: 84.95, 43: 84.21, 44: 84.18 | 84.45 | 0.43 |

### T7. Saliency vs ERD/ERS alignment (participant level)

magnitude / class_specific / lateralisation compare unsigned saliency with desynchronisation strength (−ERD) and are sign-invariant; `legacy_signed_LR` is the old statistic, shown only for comparison (its sign is not interpretable). Mean and CI via Fisher z. Per-subject values: `results/full22/alignment_metrics.json`.

| Attribution | Metric | Mean r (Fisher) | 95% CI | SD of r | n subjects |
|---|---|---|---|---|---|
| grad | magnitude_pearson | 0.342 | [0.207, 0.463] | 0.221 | 14 |
| grad | class_specific_pearson | 0.363 | [0.269, 0.450] | 0.151 | 14 |
| grad | lateralisation_pearson | -0.138 | [-0.285, 0.016] | 0.252 | 14 |
| grad | magnitude_spearman | 0.370 | [0.209, 0.512] | 0.271 | 14 |
| grad | class_specific_spearman | 0.424 | [0.323, 0.516] | 0.158 | 14 |
| grad | lateralisation_spearman | -0.117 | [-0.277, 0.050] | 0.273 | 14 |
| grad | legacy_signed_LR_pearson | 0.074 | [-0.048, 0.195] | 0.200 | 14 |
| grad_x_input | magnitude_pearson | 0.275 | [0.115, 0.421] | 0.258 | 14 |
| grad_x_input | class_specific_pearson | 0.248 | [0.117, 0.370] | 0.214 | 14 |
| grad_x_input | lateralisation_pearson | -0.066 | [-0.218, 0.088] | 0.250 | 14 |
| grad_x_input | magnitude_spearman | 0.304 | [0.130, 0.459] | 0.290 | 14 |
| grad_x_input | class_specific_spearman | 0.301 | [0.164, 0.427] | 0.226 | 14 |
| grad_x_input | lateralisation_spearman | -0.016 | [-0.148, 0.117] | 0.222 | 14 |
| grad_x_input | legacy_signed_LR_pearson | 0.024 | [-0.106, 0.153] | 0.214 | 14 |
| integrated_gradients | magnitude_pearson | 0.191 | [0.061, 0.314] | 0.208 | 14 |
| integrated_gradients | class_specific_pearson | 0.187 | [0.074, 0.296] | 0.188 | 14 |
| integrated_gradients | lateralisation_pearson | -0.085 | [-0.357, 0.200] | 0.433 | 14 |
| integrated_gradients | magnitude_spearman | 0.205 | [0.071, 0.331] | 0.220 | 14 |
| integrated_gradients | class_specific_spearman | 0.220 | [0.088, 0.345] | 0.214 | 14 |
| integrated_gradients | lateralisation_spearman | -0.104 | [-0.376, 0.183] | 0.430 | 14 |
| integrated_gradients | legacy_signed_LR_pearson | -0.026 | [-0.205, 0.153] | 0.289 | 14 |
| smoothgrad | magnitude_pearson | 0.341 | [0.207, 0.463] | 0.222 | 14 |
| smoothgrad | class_specific_pearson | 0.364 | [0.270, 0.451] | 0.150 | 14 |
| smoothgrad | lateralisation_pearson | -0.152 | [-0.300, 0.004] | 0.254 | 14 |
| smoothgrad | magnitude_spearman | 0.373 | [0.213, 0.513] | 0.270 | 14 |
| smoothgrad | class_specific_spearman | 0.424 | [0.322, 0.517] | 0.159 | 14 |
| smoothgrad | lateralisation_spearman | -0.123 | [-0.282, 0.043] | 0.271 | 14 |
| smoothgrad | legacy_signed_LR_pearson | 0.078 | [-0.044, 0.197] | 0.198 | 14 |

### T7b. Correlations as computed by the original scripts

corr(saliency, ERD_L / ERD_R / ERD_(L−R) / ERD_comb) and corr(saliency, plain-gradient saliency), participant level. Kept so the earlier numbers can be compared; an unsigned map is correlated with a signed one, so the sign is not 'agreement' (use T7).

| Attribution | Correlation | Mean r (Fisher) | 95% CI | n subjects |
|---|---|---|---|---|
| grad | ERD_L_pearson | -0.377 | [-0.466, -0.280] | 14 |
| grad | ERD_L_spearman | -0.406 | [-0.509, -0.291] | 14 |
| grad | ERD_R_pearson | -0.356 | [-0.446, -0.258] | 14 |
| grad | ERD_R_spearman | -0.431 | [-0.524, -0.327] | 14 |
| grad | ERD_LR_pearson | 0.074 | [-0.048, 0.195] | 14 |
| grad | ERD_LR_spearman | 0.104 | [-0.025, 0.229] | 14 |
| grad | ERD_comb_pearson | -0.377 | [-0.469, -0.277] | 14 |
| grad | ERD_comb_spearman | -0.446 | [-0.537, -0.345] | 14 |
| grad | vs_grad_pearson | 1.000 | [1.000, 1.000] | 14 |
| grad | vs_grad_spearman | 1.000 | [1.000, 1.000] | 14 |
| grad_x_input | ERD_L_pearson | -0.270 | [-0.404, -0.125] | 14 |
| grad_x_input | ERD_L_spearman | -0.298 | [-0.437, -0.145] | 14 |
| grad_x_input | ERD_R_pearson | -0.239 | [-0.365, -0.104] | 14 |
| grad_x_input | ERD_R_spearman | -0.322 | [-0.446, -0.186] | 14 |
| grad_x_input | ERD_LR_pearson | 0.024 | [-0.106, 0.153] | 14 |
| grad_x_input | ERD_LR_spearman | 0.045 | [-0.082, 0.171] | 14 |
| grad_x_input | ERD_comb_pearson | -0.265 | [-0.396, -0.123] | 14 |
| grad_x_input | ERD_comb_spearman | -0.340 | [-0.466, -0.201] | 14 |
| grad_x_input | vs_grad_pearson | 0.977 | [0.952, 0.989] | 14 |
| grad_x_input | vs_grad_spearman | 0.965 | [0.937, 0.981] | 14 |
| integrated_gradients | ERD_L_pearson | -0.178 | [-0.286, -0.066] | 14 |
| integrated_gradients | ERD_L_spearman | -0.195 | [-0.327, -0.056] | 14 |
| integrated_gradients | ERD_R_pearson | -0.147 | [-0.269, -0.020] | 14 |
| integrated_gradients | ERD_R_spearman | -0.189 | [-0.323, -0.048] | 14 |
| integrated_gradients | ERD_LR_pearson | -0.026 | [-0.205, 0.153] | 14 |
| integrated_gradients | ERD_LR_spearman | -0.032 | [-0.213, 0.150] | 14 |
| integrated_gradients | ERD_comb_pearson | -0.173 | [-0.291, -0.049] | 14 |
| integrated_gradients | ERD_comb_spearman | -0.211 | [-0.349, -0.064] | 14 |
| integrated_gradients | vs_grad_pearson | 0.879 | [0.804, 0.926] | 14 |
| integrated_gradients | vs_grad_spearman | 0.826 | [0.745, 0.884] | 14 |
| smoothgrad | ERD_L_pearson | -0.377 | [-0.466, -0.279] | 14 |
| smoothgrad | ERD_L_spearman | -0.409 | [-0.512, -0.295] | 14 |
| smoothgrad | ERD_R_pearson | -0.357 | [-0.446, -0.261] | 14 |
| smoothgrad | ERD_R_spearman | -0.431 | [-0.525, -0.328] | 14 |
| smoothgrad | ERD_LR_pearson | 0.078 | [-0.044, 0.197] | 14 |
| smoothgrad | ERD_LR_spearman | 0.101 | [-0.029, 0.227] | 14 |
| smoothgrad | ERD_comb_pearson | -0.378 | [-0.470, -0.278] | 14 |
| smoothgrad | ERD_comb_spearman | -0.448 | [-0.538, -0.347] | 14 |
| smoothgrad | vs_grad_pearson | 1.000 | [1.000, 1.000] | 14 |
| smoothgrad | vs_grad_spearman | 1.000 | [0.998, 1.000] | 14 |

### T10. EXPLORATORY: saliency vs other physiological maps

Curiosity only — not used for any choice; the paper's alignment is T7. Saliency = mean of the four attribution maps (`mean4`); per method in `T10_physiology_all_methods.csv`. r = corr(saliency, map), |map| = corr(saliency, |map|), class-specific = mean of corr(saliency_L, |map_L|) and corr(saliency_R, |map_R|). Fisher-z mean over subjects. Group maps: `figures/physiology_maps_group.png`.

| Map | Pearson r | 95% CI | Pearson r (|map|) | Spearman r | Spearman r (|map|) | n |
|---|---|---|---|---|---|---|
| ERD_theta_L | -0.099 | [-0.252, 0.059] | 0.115 | -0.110 | 0.145 | 14 |
| ERD_theta_R | -0.022 | [-0.197, 0.155] | 0.122 | -0.055 | 0.097 | 14 |
| ERD_theta_mag | 0.122 | [-0.041, 0.279] | 0.122 | 0.146 | 0.146 | 14 |
| ERD_mu_L | -0.273 | [-0.371, -0.168] | 0.171 | -0.304 | 0.191 | 14 |
| ERD_mu_R | -0.245 | [-0.337, -0.148] | 0.167 | -0.333 | 0.213 | 14 |
| ERD_mu_mag | 0.164 | [0.025, 0.297] | 0.164 | 0.186 | 0.186 | 14 |
| ERD_beta_L | -0.316 | [-0.395, -0.232] | 0.323 | -0.346 | 0.344 | 14 |
| ERD_beta_R | -0.301 | [-0.377, -0.220] | 0.294 | -0.388 | 0.339 | 14 |
| ERD_beta_mag | 0.311 | [0.198, 0.416] | 0.311 | 0.347 | 0.347 | 14 |
| ERS_beta_rebound_L | -0.082 | [-0.274, 0.117] | 0.165 | -0.103 | 0.178 | 14 |
| ERS_beta_rebound_R | -0.135 | [-0.265, 0.001] | 0.185 | -0.199 | 0.233 | 14 |
| ERS_beta_rebound_mag | 0.190 | [0.060, 0.313] | 0.190 | 0.216 | 0.216 | 14 |
| ERD_lowgamma_L | -0.227 | [-0.339, -0.109] | 0.224 | -0.293 | 0.246 | 14 |
| ERD_lowgamma_R | -0.243 | [-0.374, -0.103] | 0.218 | -0.310 | 0.227 | 14 |
| ERD_lowgamma_mag | 0.208 | [0.075, 0.334] | 0.208 | 0.253 | 0.253 | 14 |
| ERD_highgamma_L | 0.063 | [-0.102, 0.224] | 0.093 | 0.082 | 0.077 | 14 |
| ERD_highgamma_R | 0.133 | [-0.021, 0.280] | 0.005 | 0.140 | -0.020 | 14 |
| ERD_highgamma_mag | 0.029 | [-0.097, 0.154] | 0.029 | 0.026 | 0.026 | 14 |
| logpow_8_30 | -0.072 | [-0.183, 0.040] | -0.191 | -0.196 | -0.226 | 14 |
| r2_signed | 0.026 | [-0.112, 0.163] | 0.151 | 0.051 | 0.145 | 14 |
| r2_abs | 0.151 | [0.030, 0.267] | 0.151 | 0.145 | 0.145 | 14 |
| TFR_ERD_dB_L | -0.370 | [-0.468, -0.262] | 0.366 | -0.388 | 0.375 | 14 |
| TFR_ERD_dB_R | -0.342 | [-0.432, -0.244] | 0.321 | -0.403 | 0.348 | 14 |
| TFR_ERD_dB_mag | 0.341 | [0.199, 0.469] | 0.341 | 0.373 | 0.373 | 14 |
| ITC_4_30 | -0.009 | [-0.148, 0.131] | -0.009 | -0.008 | -0.008 | 14 |
| ERP_abs_0.2_0.8 | -0.189 | [-0.330, -0.041] | -0.189 | -0.198 | -0.198 | 14 |
| SlowPot_0.5_3 | -0.100 | [-0.273, 0.078] | 0.018 | -0.085 | 0.026 | 14 |
| ERD_beta_classspecific | — | — | 0.312 [0.222, 0.396] | — | 0.345 | 14 |
| ERD_highgamma_classspecific | — | — | 0.044 [-0.071, 0.157] | — | 0.027 | 14 |
| ERD_lowgamma_classspecific | — | — | 0.216 [0.101, 0.326] | — | 0.232 | 14 |
| ERD_mu_classspecific | — | — | 0.167 [0.035, 0.293] | — | 0.207 | 14 |
| ERD_theta_classspecific | — | — | 0.105 [-0.036, 0.242] | — | 0.113 | 14 |
| ERS_beta_rebound_classspecific | — | — | 0.177 [0.056, 0.292] | — | 0.203 | 14 |
| TFR_ERD_dB_classspecific | — | — | 0.346 [0.230, 0.452] | — | 0.366 | 14 |

### T8a. Faithfulness: deletion test on the test trials

Accuracy drop (intact − channels removed), mean ± SD across subjects. Ranking from validation saliency; removal = channel set to its standardised mean. A faithful ranking gives the largest drop for top-ranked channels.

| Removed channels k | Drop: top-ranked (pp) | Drop: random (pp) | Drop: bottom-ranked (pp) | top vs random p | top vs bottom p |
|---|---|---|---|---|---|
| 2 | +17.62 ± 10.51 | +12.14 ± 5.95 | +4.11 ± 4.07 | 0.0082 | 0.0001 |
| 4 | +25.36 ± 11.25 | +18.98 ± 6.96 | +8.72 ± 7.21 | 0.0043 | <0.0001 |
| 6 | +31.31 ± 9.18 | +24.31 ± 5.91 | +12.86 ± 9.74 | 0.0001 | <0.0001 |

### T8b. Model-randomisation sanity check

Similarity between saliency of the trained model and of an untrained model. High values mean the map reflects the input more than what the network learned.

| Attribution | Spearman(trained, untrained model) | 95% CI | n subjects |
|---|---|---|---|
| grad | 0.042 | [0.002, 0.081] | 14 |
| grad_x_input | 0.004 | [-0.040, 0.049] | 14 |
| integrated_gradients | -0.005 | [-0.058, 0.049] | 14 |
| smoothgrad | 0.039 | [-0.001, 0.080] | 14 |

### T9. Configuration

Full snapshot: `T9_config.json`.

Training profile chosen on validation data only, leave-one-subject-out (unanimous: True): S01=song2022, S02=song2022, S03=song2022, S04=song2022, S05=song2022, S06=song2022, S07=song2022, S08=song2022, S09=song2022, S10=song2022, S11=song2022, S12=song2022, S13=song2022, S14=song2022

| Profile | Mean validation accuracy (%) |
|---|---|
| original | 85.86 |
| song2022 | 93.10 |

```
model: "EEGConformer"
dataset: "Schirrmeister2017"
sfreq_hz: "per profile (profiles[*].sfreq)"
profiles: {"original": {"sfreq": 500, "band_hz": [4.0, 125.0], "iir": {"order": 4, "ftype": "butter"}, "window_s": [0.0, 4.0], "norm": "ems", "car": true, "lr": 0.001, "weight_decay": 0.0001, "scheduler": "plateau", "plateau_factor": 0.5, "plateau_patience": 10, "max_epochs": 100, "patience": 100, "batch_size": 32, "label_smoothing": 0.0, "grad_clip": null, "dropout": 0.6, "augment": "sr", "select_on": "val_acc", "min_select_epoch": 20}, "song2022": {"sfreq": 250, "band_hz": [4.0, 40.0], "iir": {"order": 4, "ftype": "butter"}, "window_s": [0.0, 4.0], "norm": "ems", "car": true, "lr": 0.0002, "weight_decay": 0.0, "scheduler": "none", "plateau_factor": 0.5, "plateau_patience": 10, "max_epochs": 300, "patience": 100, "batch_size": 72, "label_smoothing": 0.0, "grad_clip": null, "dropout": 0.6, "augment": "sr", "select_on": "val_acc", "min_select_epoch": 20, "betas": [0.5, 0.999]}, "song2022_wide": {"sfreq": 250, "band_hz": [4.0, 100.0], "iir": {"order": 4, "ftype": "butter"}, "window_s": [0.0, 4.0], "norm": "ems", "car": true, "lr": 0.0002, "weight_decay": 0.0, "scheduler": "none", "plateau_factor": 0.5, "plateau_patience": 10, "max_epochs": 300, "patience": 100, "batch_size": 72, "label_smoothing": 0.0, "grad_clip": null, "dropout": 0.6, "augment": "sr", "select_on": "val_acc", "min_select_epoch": 20, "betas": [0.5, 0.999]}}
checkpoint_rule: "lowest validation loss, early stopping with patience; refit keeps final weights"
folds: "train on the official HGD training runs (last 25% = validation, chronological), refit on all training runs, test once on the official test runs"
seeds: [42, 43, 44]
```

## 4class

### T1. Test accuracy (%) per subject — chance 25.0%

Protocol: train on the official HGD training runs (last 25% = validation, chronological), refit on all training runs, test once on the official test runs. Subject accuracy = seed ensemble (mean softmax of 3 seeds); single seeds in T6. SD = across subjects (n = 14). Random = mean of the random-montage draws.

| Method | S01 | S02 | S03 | S04 | S05 | S06 | S07 | S08 | S09 | S10 | S11 | S12 | S13 | S14 | Mean | SD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 22ch | 88.12 | 89.38 | 96.25 | 98.12 | 90.62 | 91.88 | 89.38 | 94.38 | 80.62 | 95.62 | 80.62 | 84.38 | 92.50 | 98.12 | 90.71 | 5.80 |
| Ours | 85.00 | 89.38 | 96.88 | 96.25 | 93.12 | 91.88 | 85.00 | 96.88 | 76.25 | 89.38 | 76.88 | 90.62 | 89.38 | 93.12 | 89.29 | 6.58 |
| CSP | 82.50 | 83.12 | 94.38 | 91.25 | 89.38 | 88.75 | 84.38 | 90.00 | 70.62 | 91.88 | 73.12 | 90.62 | 86.88 | 92.50 | 86.38 | 7.10 |
| RLF | 83.75 | 83.12 | 96.25 | 98.12 | 91.25 | 92.50 | 85.00 | 91.25 | 75.00 | 91.88 | 76.25 | 90.62 | 88.12 | 94.38 | 88.39 | 6.96 |
| MI | 82.50 | 78.12 | 95.00 | 96.25 | 91.88 | 90.62 | 81.25 | 91.88 | 73.12 | 92.50 | 80.00 | 92.50 | 86.88 | 90.00 | 87.32 | 7.08 |
| Fixed sensorimotor | 81.88 | 80.00 | 95.62 | 96.88 | 88.75 | 92.50 | 85.00 | 94.38 | 78.75 | 90.00 | 78.75 | 91.88 | 90.00 | 90.00 | 88.17 | 6.24 |
| ERD-only | 78.75 | 86.25 | 92.50 | 94.38 | 92.50 | 78.75 | 73.75 | 90.62 | 76.88 | 92.50 | 78.12 | 88.12 | 85.00 | 90.62 | 85.62 | 7.04 |
| Random (mean of draws) | 76.62 | 83.38 | 94.62 | 95.62 | 91.38 | 89.75 | 79.38 | 88.38 | 71.25 | 92.12 | 76.00 | 89.75 | 85.88 | 93.25 | 86.24 | 7.72 |

### T0. Data used per subject

Trials after the class selection of this experiment (training trials include the validation part, which is also used to fit the final model; the test trials are never used for any choice).

| Subject | Training trials (incl. validation) | Validation trials | Test trials | Test trials per class | Majority-class test accuracy (%) | Chance (%) |
|---|---|---|---|---|---|---|
| S01 | 320 | 80 | 160 | feet 40, left_hand 40, rest 40, right_hand 40 | 25.00 | 25.00 |
| S02 | 813 | 203 | 160 | feet 40, left_hand 40, rest 40, right_hand 40 | 25.00 | 25.00 |
| S03 | 880 | 220 | 160 | feet 40, left_hand 40, rest 40, right_hand 40 | 25.00 | 25.00 |
| S04 | 897 | 224 | 160 | feet 40, left_hand 40, rest 40, right_hand 40 | 25.00 | 25.00 |
| S05 | 720 | 180 | 160 | feet 40, left_hand 40, rest 40, right_hand 40 | 25.00 | 25.00 |
| S06 | 880 | 220 | 160 | feet 40, left_hand 40, rest 40, right_hand 40 | 25.00 | 25.00 |
| S07 | 880 | 220 | 160 | feet 40, left_hand 40, rest 40, right_hand 40 | 25.00 | 25.00 |
| S08 | 654 | 164 | 160 | feet 40, left_hand 40, rest 40, right_hand 40 | 25.00 | 25.00 |
| S09 | 880 | 220 | 160 | feet 40, left_hand 40, rest 40, right_hand 40 | 25.00 | 25.00 |
| S10 | 880 | 220 | 160 | feet 40, left_hand 40, rest 40, right_hand 40 | 25.00 | 25.00 |
| S11 | 880 | 220 | 160 | feet 40, left_hand 40, rest 40, right_hand 40 | 25.00 | 25.00 |
| S12 | 880 | 220 | 160 | feet 40, left_hand 40, rest 40, right_hand 40 | 25.00 | 25.00 |
| S13 | 800 | 200 | 160 | feet 40, left_hand 40, rest 40, right_hand 40 | 25.00 | 25.00 |
| S14 | 880 | 220 | 160 | feet 40, left_hand 40, rest 40, right_hand 40 | 25.00 | 25.00 |

### T2. Montages and profiles

Full list per subject in `T2_montages.csv` (all 12-channel montages are leave-one-subject-out).

| Method | Distinct montages across subjects | Most frequent montage |
|---|---|---|
| Ours | 13 | C4 Cz C3 C1 C2 CP3 CPz CP2 Pz CP1 FC2 FC1 |
| CSP | 14 | C3 C4 CP3 CP2 CP1 C1 C2 FCz FC1 FC2 FC3 CP4 |
| RLF | 14 | C3 C4 CP3 C1 C2 Cz CP2 FCz FC1 CP4 CP1 Pz |
| MI | 12 | C3 C4 C1 CP3 C2 FCz Cz FC1 FC2 CP1 CP4 FC3 |
| Fixed sensorimotor | 1 | FC3 FC1 FC2 FC4 C3 C1 Cz C2 C4 CP3 CPz CP4 |
| ERD-only | 13 | C4 C2 C1 C3 CP3 CP1 CP2 Pz CP6 CP4 CP5 CPz |

### T3. Equivalence of each 12-channel montage with all 22 channels (paired TOST)

Difference = montage − 22ch, in percentage points. Equivalent means the 90% CI lies inside the margin; it does not mean identical accuracy.

| Method | n | Mean diff (pp) | SD | 90% CI | TOST p | Equivalent (±6 pp) | Worst subject (pp) | Subjects losing >6 pp | Equivalent at margins (pp) |
|---|---|---|---|---|---|---|---|---|---|
| Ours | 14 | -1.43 | 3.54 | [-3.10, +0.25] | 0.0002 | yes | -6.25 | 1 | 4,5,6,8,10 |
| CSP | 14 | -4.33 | 3.79 | [-6.13, -2.53] | 0.0618 | no | -10.00 | 4 | 8,10 |
| RLF | 14 | -2.32 | 3.39 | [-3.93, -0.72] | 0.0007 | yes | -6.25 | 1 | 4,5,6,8,10 |
| MI | 14 | -3.39 | 4.86 | [-5.70, -1.09] | 0.0331 | yes | -11.25 | 4 | 6,8,10 |
| Fixed sensorimotor | 14 | -2.54 | 4.19 | [-4.53, -0.56] | 0.0044 | yes | -9.38 | 3 | 5,6,8,10 |
| ERD-only | 14 | -5.09 | 5.22 | [-7.56, -2.62] | 0.2625 | no | -15.62 | 5 | 8,10 |
| Random (mean of draws) | 14 | -4.47 | 4.44 | [-6.57, -2.37] | 0.1103 | no | -11.50 | 5 | 8,10 |

### T4. Saliency montage (Ours) vs every other 12-channel montage

Positive = Ours more accurate. Holm correction across the comparisons in this table.

| Ours vs | n | Mean diff (pp) | 95% CI | paired t p | Holm | Wilcoxon p | Holm | Ours better / tie / worse |
|---|---|---|---|---|---|---|---|---|
| CSP | 14 | +2.90 | [+1.39, +4.41] | 0.0011 | 0.0068 | 0.0029 | 0.0176 | 12 / 1 / 1 |
| RLF | 14 | +0.89 | [-0.54, +2.33] | 0.2017 | 0.4035 | 0.2887 | 0.5773 | 8 / 2 / 4 |
| MI | 14 | +1.96 | [-0.14, +4.07] | 0.0653 | 0.1960 | 0.0795 | 0.2385 | 10 / 1 / 3 |
| Fixed sensorimotor | 14 | +1.12 | [-0.71, +2.94] | 0.2091 | 0.4035 | 0.3099 | 0.5773 | 6 / 1 / 7 |
| ERD-only | 14 | +3.66 | [+1.05, +6.27] | 0.0096 | 0.0386 | 0.0120 | 0.0479 | 11 / 0 / 3 |
| Random (mean of draws) | 14 | +3.04 | [+1.15, +4.94] | 0.0041 | 0.0205 | 0.0063 | 0.0315 | 12 / 0 / 2 |

### T5. Confusion, class balance and majority baseline (chance 25.0%)

Pooled over all subjects, folds and seeds; full matrices in `T5_confusion_matrices.csv`, per subject in `T5_confusion_per_subject.csv`. The last column flags models that collapsed to one class.

| Method | Pooled acc | Per-class recall | Predicted share per class | Mean majority-class acc | Folds predicting one class ≥90% |
|---|---|---|---|---|---|
| 22ch | 90.71 | feet 89.5, left_hand 91.2, rest 92.0, right_hand 90.2 | feet 24.1, left_hand 25.6, rest 25.0, right_hand 25.3 | 25.00 | 0 / 14 |
| Ours | 89.29 | feet 90.7, left_hand 88.4, rest 89.8, right_hand 88.2 | feet 24.8, left_hand 25.7, rest 24.2, right_hand 25.3 | 25.00 | 0 / 14 |
| CSP | 86.38 | feet 86.8, left_hand 85.2, rest 85.7, right_hand 87.9 | feet 25.0, left_hand 25.0, rest 23.5, right_hand 26.5 | 25.00 | 0 / 14 |
| RLF | 88.39 | feet 92.3, left_hand 86.2, rest 87.3, right_hand 87.7 | feet 25.9, left_hand 25.4, rest 22.9, right_hand 25.8 | 25.00 | 0 / 14 |
| MI | 87.32 | feet 91.4, left_hand 86.1, rest 86.2, right_hand 85.5 | feet 25.8, left_hand 25.6, rest 22.9, right_hand 25.8 | 25.00 | 0 / 14 |
| Fixed sensorimotor | 88.17 | feet 90.4, left_hand 88.4, rest 87.0, right_hand 87.0 | feet 25.8, left_hand 25.7, rest 23.3, right_hand 25.1 | 25.00 | 0 / 14 |
| ERD-only | 85.62 | feet 90.2, left_hand 87.0, rest 80.0, right_hand 85.4 | feet 27.4, left_hand 25.8, rest 21.2, right_hand 25.5 | 25.00 | 0 / 14 |
| Random (mean of draws) | 86.24 | feet 88.3, left_hand 84.5, rest 86.2, right_hand 86.0 | feet 25.1, left_hand 25.2, rest 23.4, right_hand 26.3 | 25.00 | 0 / 70 |

### T6. Seed stability

Grand mean of each single seed, before the seed ensemble used in T1.

| Method | Seeds | Grand mean per seed (%) | Mean across seeds | SD across seeds |
|---|---|---|---|---|
| 22ch | 3 | 42: 89.02, 43: 88.97, 44: 87.95 | 88.65 | 0.61 |
| Ours | 3 | 42: 87.90, 43: 87.19, 44: 85.40 | 86.83 | 1.29 |
| CSP | 3 | 42: 85.18, 43: 83.79, 44: 84.73 | 84.57 | 0.71 |
| RLF | 3 | 42: 86.03, 43: 87.63, 44: 87.10 | 86.92 | 0.82 |
| MI | 3 | 42: 85.71, 43: 85.89, 44: 87.95 | 86.52 | 1.24 |
| Fixed sensorimotor | 3 | 42: 87.28, 43: 87.41, 44: 87.28 | 87.32 | 0.08 |
| ERD-only | 1 | 42: 85.62 | 85.62 | — |
| Random (mean of draws) | 3 | 42: 84.40, 43: 84.54, 44: 84.89 | 84.61 | 0.25 |

### T7. Saliency vs ERD/ERS alignment (participant level)

magnitude / class_specific / lateralisation compare unsigned saliency with desynchronisation strength (−ERD) and are sign-invariant; `legacy_signed_LR` is the old statistic, shown only for comparison (its sign is not interpretable). Mean and CI via Fisher z. Per-subject values: `results/full22/alignment_metrics.json`.

| Attribution | Metric | Mean r (Fisher) | 95% CI | SD of r | n subjects |
|---|---|---|---|---|---|
| grad | magnitude_pearson | 0.223 | [0.054, 0.380] | 0.259 | 14 |
| grad | class_specific_pearson | 0.353 | [0.233, 0.462] | 0.188 | 14 |
| grad | lateralisation_pearson | -0.149 | [-0.300, 0.008] | 0.258 | 14 |
| grad | magnitude_spearman | 0.300 | [0.132, 0.451] | 0.253 | 14 |
| grad | class_specific_spearman | 0.425 | [0.296, 0.540] | 0.192 | 14 |
| grad | lateralisation_spearman | -0.148 | [-0.290, -0.001] | 0.246 | 14 |
| grad | legacy_signed_LR_pearson | 0.056 | [-0.104, 0.213] | 0.260 | 14 |
| grad_x_input | magnitude_pearson | 0.200 | [0.045, 0.346] | 0.241 | 14 |
| grad_x_input | class_specific_pearson | 0.246 | [0.105, 0.377] | 0.220 | 14 |
| grad_x_input | lateralisation_pearson | -0.062 | [-0.195, 0.074] | 0.227 | 14 |
| grad_x_input | magnitude_spearman | 0.262 | [0.115, 0.398] | 0.225 | 14 |
| grad_x_input | class_specific_spearman | 0.322 | [0.160, 0.466] | 0.243 | 14 |
| grad_x_input | lateralisation_spearman | -0.069 | [-0.199, 0.063] | 0.220 | 14 |
| grad_x_input | legacy_signed_LR_pearson | 0.045 | [-0.110, 0.199] | 0.256 | 14 |
| integrated_gradients | magnitude_pearson | 0.231 | [0.068, 0.382] | 0.256 | 14 |
| integrated_gradients | class_specific_pearson | 0.193 | [0.048, 0.331] | 0.237 | 14 |
| integrated_gradients | lateralisation_pearson | -0.124 | [-0.264, 0.020] | 0.241 | 14 |
| integrated_gradients | magnitude_spearman | 0.299 | [0.140, 0.443] | 0.245 | 14 |
| integrated_gradients | class_specific_spearman | 0.261 | [0.097, 0.411] | 0.257 | 14 |
| integrated_gradients | lateralisation_spearman | -0.098 | [-0.238, 0.046] | 0.240 | 14 |
| integrated_gradients | legacy_signed_LR_pearson | -0.051 | [-0.174, 0.074] | 0.208 | 14 |
| smoothgrad | magnitude_pearson | 0.215 | [0.046, 0.371] | 0.258 | 14 |
| smoothgrad | class_specific_pearson | 0.347 | [0.225, 0.458] | 0.191 | 14 |
| smoothgrad | lateralisation_pearson | -0.144 | [-0.301, 0.020] | 0.268 | 14 |
| smoothgrad | magnitude_spearman | 0.290 | [0.124, 0.439] | 0.250 | 14 |
| smoothgrad | class_specific_spearman | 0.422 | [0.289, 0.539] | 0.196 | 14 |
| smoothgrad | lateralisation_spearman | -0.159 | [-0.301, -0.011] | 0.247 | 14 |
| smoothgrad | legacy_signed_LR_pearson | 0.053 | [-0.106, 0.210] | 0.261 | 14 |

### T7b. Correlations as computed by the original scripts

corr(saliency, ERD_L / ERD_R / ERD_(L−R) / ERD_comb) and corr(saliency, plain-gradient saliency), participant level. Kept so the earlier numbers can be compared; an unsigned map is correlated with a signed one, so the sign is not 'agreement' (use T7).

| Attribution | Correlation | Mean r (Fisher) | 95% CI | n subjects |
|---|---|---|---|---|
| grad | ERD_L_pearson | -0.276 | [-0.424, -0.115] | 14 |
| grad | ERD_L_spearman | -0.376 | [-0.505, -0.231] | 14 |
| grad | ERD_R_pearson | -0.255 | [-0.422, -0.072] | 14 |
| grad | ERD_R_spearman | -0.374 | [-0.524, -0.202] | 14 |
| grad | ERD_LR_pearson | 0.056 | [-0.104, 0.213] | 14 |
| grad | ERD_LR_spearman | 0.033 | [-0.124, 0.188] | 14 |
| grad | ERD_comb_pearson | -0.266 | [-0.429, -0.087] | 14 |
| grad | ERD_comb_spearman | -0.401 | [-0.540, -0.240] | 14 |
| grad | vs_grad_pearson | 1.000 | [1.000, 1.000] | 14 |
| grad | vs_grad_spearman | 1.000 | [1.000, 1.000] | 14 |
| grad_x_input | ERD_L_pearson | -0.238 | [-0.383, -0.081] | 14 |
| grad_x_input | ERD_L_spearman | -0.312 | [-0.435, -0.178] | 14 |
| grad_x_input | ERD_R_pearson | -0.216 | [-0.379, -0.039] | 14 |
| grad_x_input | ERD_R_spearman | -0.306 | [-0.451, -0.146] | 14 |
| grad_x_input | ERD_LR_pearson | 0.045 | [-0.110, 0.199] | 14 |
| grad_x_input | ERD_LR_spearman | 0.029 | [-0.114, 0.171] | 14 |
| grad_x_input | ERD_comb_pearson | -0.227 | [-0.388, -0.053] | 14 |
| grad_x_input | ERD_comb_spearman | -0.336 | [-0.469, -0.187] | 14 |
| grad_x_input | vs_grad_pearson | 0.992 | [0.988, 0.994] | 14 |
| grad_x_input | vs_grad_spearman | 0.978 | [0.966, 0.985] | 14 |
| integrated_gradients | ERD_L_pearson | -0.246 | [-0.399, -0.081] | 14 |
| integrated_gradients | ERD_L_spearman | -0.335 | [-0.481, -0.170] | 14 |
| integrated_gradients | ERD_R_pearson | -0.187 | [-0.332, -0.034] | 14 |
| integrated_gradients | ERD_R_spearman | -0.302 | [-0.439, -0.151] | 14 |
| integrated_gradients | ERD_LR_pearson | -0.051 | [-0.174, 0.074] | 14 |
| integrated_gradients | ERD_LR_spearman | -0.045 | [-0.174, 0.085] | 14 |
| integrated_gradients | ERD_comb_pearson | -0.219 | [-0.368, -0.059] | 14 |
| integrated_gradients | ERD_comb_spearman | -0.339 | [-0.485, -0.173] | 14 |
| integrated_gradients | vs_grad_pearson | 0.865 | [0.782, 0.918] | 14 |
| integrated_gradients | vs_grad_spearman | 0.820 | [0.732, 0.882] | 14 |
| smoothgrad | ERD_L_pearson | -0.266 | [-0.416, -0.101] | 14 |
| smoothgrad | ERD_L_spearman | -0.369 | [-0.500, -0.221] | 14 |
| smoothgrad | ERD_R_pearson | -0.245 | [-0.414, -0.060] | 14 |
| smoothgrad | ERD_R_spearman | -0.363 | [-0.512, -0.192] | 14 |
| smoothgrad | ERD_LR_pearson | 0.053 | [-0.106, 0.210] | 14 |
| smoothgrad | ERD_LR_spearman | 0.031 | [-0.126, 0.187] | 14 |
| smoothgrad | ERD_comb_pearson | -0.256 | [-0.421, -0.074] | 14 |
| smoothgrad | ERD_comb_spearman | -0.391 | [-0.532, -0.230] | 14 |
| smoothgrad | vs_grad_pearson | 0.999 | [0.999, 1.000] | 14 |
| smoothgrad | vs_grad_spearman | 0.999 | [0.994, 1.000] | 14 |

### T10. EXPLORATORY: saliency vs other physiological maps

Curiosity only — not used for any choice; the paper's alignment is T7. Saliency = mean of the four attribution maps (`mean4`); per method in `T10_physiology_all_methods.csv`. r = corr(saliency, map), |map| = corr(saliency, |map|), class-specific = mean of corr(saliency_L, |map_L|) and corr(saliency_R, |map_R|). Fisher-z mean over subjects. Group maps: `figures/physiology_maps_group.png`.

| Map | Pearson r | 95% CI | Pearson r (|map|) | Spearman r | Spearman r (|map|) | n |
|---|---|---|---|---|---|---|
| ERD_theta_L | -0.007 | [-0.143, 0.129] | 0.039 | -0.075 | 0.101 | 14 |
| ERD_theta_R | 0.006 | [-0.158, 0.170] | 0.001 | -0.031 | 0.046 | 14 |
| ERD_theta_mag | 0.041 | [-0.136, 0.215] | 0.041 | 0.113 | 0.113 | 14 |
| ERD_mu_L | -0.246 | [-0.391, -0.088] | 0.164 | -0.289 | 0.222 | 14 |
| ERD_mu_R | -0.213 | [-0.372, -0.042] | 0.115 | -0.297 | 0.186 | 14 |
| ERD_mu_mag | 0.134 | [-0.045, 0.304] | 0.134 | 0.213 | 0.213 | 14 |
| ERD_beta_L | -0.213 | [-0.345, -0.073] | 0.241 | -0.360 | 0.371 | 14 |
| ERD_beta_R | -0.187 | [-0.341, -0.024] | 0.233 | -0.388 | 0.390 | 14 |
| ERD_beta_mag | 0.246 | [0.090, 0.391] | 0.246 | 0.383 | 0.383 | 14 |
| ERS_beta_rebound_L | -0.047 | [-0.227, 0.135] | 0.056 | -0.146 | 0.129 | 14 |
| ERS_beta_rebound_R | -0.087 | [-0.257, 0.089] | 0.124 | -0.215 | 0.215 | 14 |
| ERS_beta_rebound_mag | 0.099 | [-0.085, 0.276] | 0.099 | 0.195 | 0.195 | 14 |
| ERD_lowgamma_L | -0.088 | [-0.229, 0.058] | 0.070 | -0.220 | 0.153 | 14 |
| ERD_lowgamma_R | -0.101 | [-0.286, 0.091] | 0.073 | -0.251 | 0.191 | 14 |
| ERD_lowgamma_mag | 0.057 | [-0.083, 0.195] | 0.057 | 0.192 | 0.192 | 14 |
| ERD_highgamma_L | 0.136 | [-0.018, 0.283] | 0.026 | 0.153 | -0.030 | 14 |
| ERD_highgamma_R | 0.195 | [0.055, 0.328] | -0.018 | 0.205 | 0.009 | 14 |
| ERD_highgamma_mag | -0.005 | [-0.173, 0.163] | -0.005 | 0.008 | 0.008 | 14 |
| logpow_8_30 | -0.350 | [-0.515, -0.161] | -0.159 | -0.351 | -0.231 | 14 |
| r2_signed | 0.022 | [-0.095, 0.139] | 0.057 | 0.053 | 0.104 | 14 |
| r2_abs | 0.057 | [-0.051, 0.164] | 0.057 | 0.104 | 0.104 | 14 |
| TFR_ERD_dB_L | -0.293 | [-0.435, -0.136] | 0.300 | -0.374 | 0.362 | 14 |
| TFR_ERD_dB_R | -0.273 | [-0.429, -0.101] | 0.293 | -0.364 | 0.351 | 14 |
| TFR_ERD_dB_mag | 0.304 | [0.135, 0.455] | 0.304 | 0.383 | 0.383 | 14 |
| ITC_4_30 | -0.214 | [-0.369, -0.047] | -0.214 | -0.106 | -0.106 | 14 |
| ERP_abs_0.2_0.8 | -0.230 | [-0.381, -0.067] | -0.230 | -0.178 | -0.178 | 14 |
| SlowPot_0.5_3 | -0.035 | [-0.197, 0.128] | -0.184 | -0.013 | -0.122 | 14 |
| ERD_beta_classspecific | — | — | 0.317 [0.209, 0.417] | — | 0.387 | 14 |
| ERD_highgamma_classspecific | — | — | 0.034 [-0.117, 0.184] | — | 0.004 | 14 |
| ERD_lowgamma_classspecific | — | — | 0.162 [0.045, 0.275] | — | 0.224 | 14 |
| ERD_mu_classspecific | — | — | 0.200 [0.039, 0.350] | — | 0.208 | 14 |
| ERD_theta_classspecific | — | — | 0.079 [-0.074, 0.227] | — | 0.089 | 14 |
| ERS_beta_rebound_classspecific | — | — | 0.129 [-0.019, 0.271] | — | 0.176 | 14 |
| TFR_ERD_dB_classspecific | — | — | 0.347 [0.226, 0.457] | — | 0.365 | 14 |

### T8a. Faithfulness: deletion test on the test trials

Accuracy drop (intact − channels removed), mean ± SD across subjects. Ranking from validation saliency; removal = channel set to its standardised mean. A faithful ranking gives the largest drop for top-ranked channels.

| Removed channels k | Drop: top-ranked (pp) | Drop: random (pp) | Drop: bottom-ranked (pp) | top vs random p | top vs bottom p |
|---|---|---|---|---|---|
| 2 | +31.24 ± 11.46 | +15.19 ± 5.63 | +8.14 ± 7.23 | <0.0001 | <0.0001 |
| 4 | +44.21 ± 12.41 | +29.15 ± 6.80 | +16.46 ± 11.12 | 0.0002 | <0.0001 |
| 6 | +48.96 ± 9.08 | +37.19 ± 7.33 | +26.00 ± 10.51 | <0.0001 | <0.0001 |

### T8b. Model-randomisation sanity check

Similarity between saliency of the trained model and of an untrained model. High values mean the map reflects the input more than what the network learned.

| Attribution | Spearman(trained, untrained model) | 95% CI | n subjects |
|---|---|---|---|
| grad | -0.058 | [-0.119, 0.002] | 14 |
| grad_x_input | -0.075 | [-0.135, -0.015] | 14 |
| integrated_gradients | -0.029 | [-0.086, 0.028] | 14 |
| smoothgrad | -0.056 | [-0.112, 0.001] | 14 |

### T9. Configuration

Full snapshot: `T9_config.json`.

Training profile chosen on validation data only, leave-one-subject-out (unanimous: True): S01=song2022, S02=song2022, S03=song2022, S04=song2022, S05=song2022, S06=song2022, S07=song2022, S08=song2022, S09=song2022, S10=song2022, S11=song2022, S12=song2022, S13=song2022, S14=song2022

| Profile | Mean validation accuracy (%) |
|---|---|
| original | 81.52 |
| song2022 | 91.10 |

```
model: "EEGConformer"
dataset: "Schirrmeister2017"
sfreq_hz: "per profile (profiles[*].sfreq)"
profiles: {"original": {"sfreq": 500, "band_hz": [4.0, 125.0], "iir": {"order": 4, "ftype": "butter"}, "window_s": [0.0, 4.0], "norm": "ems", "car": true, "lr": 0.001, "weight_decay": 0.0001, "scheduler": "plateau", "plateau_factor": 0.5, "plateau_patience": 10, "max_epochs": 100, "patience": 100, "batch_size": 32, "label_smoothing": 0.0, "grad_clip": null, "dropout": 0.5, "augment": "sr", "select_on": "val_acc", "min_select_epoch": 20}, "song2022": {"sfreq": 250, "band_hz": [4.0, 40.0], "iir": {"order": 4, "ftype": "butter"}, "window_s": [0.0, 4.0], "norm": "ems", "car": true, "lr": 0.0002, "weight_decay": 0.0, "scheduler": "none", "plateau_factor": 0.5, "plateau_patience": 10, "max_epochs": 300, "patience": 100, "batch_size": 72, "label_smoothing": 0.0, "grad_clip": null, "dropout": 0.5, "augment": "sr", "select_on": "val_acc", "min_select_epoch": 20, "betas": [0.5, 0.999]}, "song2022_wide": {"sfreq": 250, "band_hz": [4.0, 100.0], "iir": {"order": 4, "ftype": "butter"}, "window_s": [0.0, 4.0], "norm": "ems", "car": true, "lr": 0.0002, "weight_decay": 0.0, "scheduler": "none", "plateau_factor": 0.5, "plateau_patience": 10, "max_epochs": 300, "patience": 100, "batch_size": 72, "label_smoothing": 0.0, "grad_clip": null, "dropout": 0.5, "augment": "sr", "select_on": "val_acc", "min_select_epoch": 20, "betas": [0.5, 0.999]}}
checkpoint_rule: "lowest validation loss, early stopping with patience; refit keeps final weights"
folds: "train on the official HGD training runs (last 25% = validation, chronological), refit on all training runs, test once on the official test runs"
seeds: [42, 43, 44]
```
