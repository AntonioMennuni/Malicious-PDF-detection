# Project Plan — Malicious PDF Detection

## 1. Dataset facts
- 110,844 rows × 137 columns: `class` (0 = benign, 1 = malicious), `filename` (SHA-256 identifier, **drop**), and 135 numeric features.
- Feature groups: text metadata (43), PDF identifiers (15), positions (15), PDF structure (16), dates/times (12), images (8), obfuscated markers (7), page boxes (7), lengths (6), ratios (4), file (2).
- Class balance (raw): 60,631 benign / 50,213 malicious (55/45), so the data is only mildly imbalanced.
- **No NaN**, but **-1 is used as a sentinel** for "absent" (for example in `pos_*`, `*_ts`, `*_tz`). Up to about 70% of rows have -1 in the date and position fields. Treat it as missing information, not as a value.
- **5 constant columns** to drop: `count_objstm_obs`, `createdate_dot`, `moddate_dot`, `pdfid0_dot`, `pdfid1_dot`.
- **19,813 duplicate feature vectors** (25,468 rows are involved in duplication, **99% of them malicious**). After deduplication the balance becomes 60,511 / 30,520 (about 66/34). No duplicate group has conflicting labels. This is a key leakage risk.
- Extremely heavy-tailed features (`size`, `ratio_size_*` up to 5e13, `image_totalpx`, `len_*`). These need a log transform and robust scaling for distance- and gradient-based models.
- 32 feature pairs have |r| > 0.95 (for example `count_obj` and `count_endobj`; the ts / version_ratio pairs; avg/min/max triplets).
- The strongest single correlations with `class` are `pdfid*_len`, `pdfid*_num`, `producer_uc` and `pos_*` (|r| about 0.5–0.65). Expect very high scores. **Discuss shortcut and dataset bias** (for example, the absence of a PDF ID may reflect the collection source rather than maliciousness).

## 1b. Decisions from the preliminary analysis (notes.txt, verified on the data)
- Drop `filename` (unique hash), the 5 constant columns and `count_box_overlap`, using an unsupervised near-constant rule (top-value frequency ≥ 99.95%).
- Keep each `count_X` together with its `count_X_obs`: a non-zero obfuscated count means about 100% malicious (99.6–100% after dedup; rare, about 1% of rows), against 21–94% for the plain counts. Obfuscation adds information, but it is not proof.
- `count_js` vs `count_javascript`: raw r = 0.9997, but this comes from extreme outliers. On the log scale r = 0.93, and about 2.7k rows have one marker without the other, so **keep both**. The fold-fitted correlation filter decides the redundancy for KNN/SVM.
- Author/creator/producer: describe how the PDF was generated; an empty field is strongly linked to malicious files. Treat this as a *shortcut* risk, not leakage.
- `pos_*` and the date `-1` values mean "not available" and are informative. Trees keep `-1`; KNN/SVM get `has_*` indicators plus imputation.
- Remove duplicate feature vectors before splitting (the main real leakage risk).
- Models: Decision Tree, Random Forest, KNN, SVM (+ Dummy baseline). Nested CV estimates performance; the final model is tuned again and fitted on all the data.

## 2. Admin and timeline (adapt the dates to the chosen exam session)
- [ ] **Week 0:** email the professors with the dataset and problem before starting. Subject: `[AI4Cybersec 931II AY]: Final project - <name>`. To: francesco.marcelloni@unipi.it, fabrizio.ruffini@unipi.it. Decide on a team of 1 or 2.
- [ ] Week 1: environment, data acquisition, EDA (steps 0–2).
- [ ] Week 2: preprocessing plus a baseline CV pipeline (step 3).
- [ ] Week 3: three or more models, tuning, statistical tests (steps 4–5).
- [ ] Week 4: error analysis, explainability, literature comparison, demo (steps 6–7, bonus).
- [ ] Week 5: slides (12–18), rehearse to ≤ 15 min, backup slides with formulas.
- [ ] **Submit the notebook and slides ≥ 48 h before the exam.** Optional: send a 1-page NotebookLM experiment report for +1 point.

## 3. Environment
- [ ] Create a venv and pin `requirements.txt`: pandas, numpy, scipy, scikit-learn, imbalanced-learn, matplotlib, seaborn, openpyxl, shap. Optional: xgboost/lightgbm, streamlit or gradio. (Currently only scipy is installed.)
- [ ] Project layout: `notebooks/pdf_malware_detection.ipynb` (main deliverable), `src/` (helpers), `figures/`, `results/`, `slides/`, `app/` (bonus demo).
- [ ] Fix `SEED = 42` everywhere. Run the notebook end-to-end from a clean kernel before submission (malus: code that crashes).

## 4. Notebook structure (mirrors the guideline steps)

### Step 0 — Goal definition
- Task: **binary classification of PDF files as benign or malicious from static structural and metadata features**, for use as a fast pre-filter in email gateways, sandboxes, and AV.
- Inputs: 130 usable static features. Target: `class`.
- Metrics: **F1 for the malicious class (primary)**, recall/TPR (missed malware is costly), precision/FPR (alert fatigue), ROC-AUC, PR-AUC, MCC, and the confusion matrix. Justify why accuracy alone is not enough.
- Expected performance: the literature on PDFrate-style features reports more than 99% accuracy. Set the target at F1 ≥ 0.98, and require the model to clearly beat a `DummyClassifier` baseline.
- Know the formulas: precision, recall, F1, FPR, ROC construction, AUC, MCC.

### Step 1 — Data acquisition
- Source: the CSV derived from the dataset in Trad et al. (GitHub link in the dictionary). The features follow Smutz & Stavrou (GMU-CS-TR-2012-5). Verify and cite the original collection (likely Contagio, VirusTotal or CIC-Evasive-PDFMal2022; **confirm from the repo/paper**).
- Limitations: features were already extracted (no raw PDFs); the extraction rules are not fully documented; the ratio directions are inverted relative to the paper; there are sentinel values; the collection time span and sources are unknown (possible sampling bias); the label does not indicate evasion.
- Metadata: load the xlsx into a DataFrame and use `Group` to drive EDA and knowledge-driven selection.

### Step 2 — Exploratory data analysis (visual + numerical)
- [ ] Shape, dtypes, `describe()`, unique counts; flag constant and binary columns.
- [ ] Missing values: NaN check (none). Then quantify the **-1 sentinels per feature and per class** with a heatmap or bar chart, and test whether missingness itself predicts the class.
- [ ] Duplicates: exact row duplicates (0), feature-vector duplicates (19,813), their class breakdown, and the label consistency of duplicate groups. **Decide on a policy (see Step 3).**
- [ ] Class balance: bar chart before and after deduplication. Discuss whether rebalancing is needed (mild imbalance means class weights are probably enough; test SMOTE as an experiment).
- [ ] Distributions: histograms/KDEs on a log1p scale, split by class, for the key features from each group. Boxplots by class.
- [ ] Outliers: IQR/z-score counts per feature, plus Isolation Forest/LOF as in Lab8. Discuss that in malware, outliers are often the signal (huge sizes, odd ratios), so **flag them but do not delete them**. Cap extreme values (winsorize) only for linear and NN models, and justify the choice.
- [ ] Correlations: Spearman heatmap (robust to skew) ordered by group; list the |r| > 0.95 pairs; feature–target correlation and mutual information ranking (computed on training data only when it drives selection).
- [ ] Optional: 2-D PCA or t-SNE projection coloured by class to show separability.
- [ ] Feature meaning: a short table of the most important features with domain explanations (/JS, /JavaScript, /OpenAction and /AA, /AcroForm, obfuscated markers, multiple %%EOF meaning incremental updates, missing PDF ID).

### Step 3 — Preprocessing (everything that learns from data goes inside the CV pipeline)
- [x] **Drop identifier:** remove `filename`. It is a SHA-256 hash, unique per row, so a model could only memorise it.
- [x] **Drop near-constant columns** with an *unsupervised* rule: top-value frequency ≥ 99.95%. This removes `count_objstm_obs`, `createdate_dot`, `moddate_dot`, `pdfid0_dot`, `pdfid1_dot` (constant) and `count_box_overlap` (99.96% zeros). The rule looks at no labels, so it causes no leakage; the decision is not justified by the class split.
- [x] **Duplicates (main leakage risk):** drop duplicate feature vectors (keep first) *before* any split, so identical rows cannot sit in both train and test folds. This leaves 91,031 rows, 60,511 benign and 30,520 malicious (66/34). No duplicate group has conflicting labels. Ablation in Step 5: keep all rows with `StratifiedGroupKFold`.
- [x] **Sentinel `-1` handling depends on the model family:**
  - sentinel fields: `pos_{acroform,box,image,page}_{min,avg,max}`, `createdate_{ts,tz,version_ratio}`, `moddate_{ts,tz,version_ratio}`;
  - trees (DT, RF): keep `-1` as is. One split isolates "absent", and absence is informative (63% of rows without images are malicious vs 6% with images);
  - distance and margin models (KNN, SVM): add 6 indicators `has_pos_acroform`, `has_pos_box`, `has_pos_image`, `has_pos_page`, `has_createdate`, `has_moddate`; set `-1` to NaN; impute the training-fold median. Otherwise "absent" (-1) would sit one unit away from "at the start of the file" (0).
- [x] **Domain transforms (KNN/SVM only):**
  - timestamps → calendar year, clipped to [1993, 2030] (PDF dates from 1993; values outside are corrupted);
  - timezone offsets → hours;
  - signed `log1p` on heavy-tailed counts, lengths, sizes and ratios (values reach about 5e13).
- [x] **Redundancy (KNN/SVM only):** `CorrelationFilter` inside the pipeline drops one feature from every pair with |r| > 0.95, fitted on the training fold. On the training folds it drops about 14 features (for example `count_obj`→`count_endobj`, `count_stream`→`count_endstream`, the pdfid1_* copies of pdfid0_*, and `pos_acroform_min/max`). It does **not** drop `count_js`/`count_javascript`, whose log-scale correlation is 0.93. Trees keep all features.
- [x] **Scaling:** `StandardScaler` after the log transform, for KNN and SVM only. Trees are scale-invariant, so they get none (malus otherwise).
- [ ] **Data-driven selection (Step 4 experiment):** `SelectKBest(mutual_info_classif)` with k tuned in the inner CV, plus a plot of F1 vs k.
- [x] **Rebalancing:** the deduplicated data is 66/34, a moderate imbalance. Use `class_weight='balanced'` for DT, RF and SVM. KNN has no class weights, so compare plain KNN with `RandomUnderSampler` and `SMOTE` inside an `ImbPipeline` (Step 4/5 ablation), and discuss the result whichever way it goes.
- [x] Re-run EDA after preprocessing on a training fold: no NaN, train-fold mean ≈ 0 and std ≈ 1, and distributions after the log transform.

**Leakage vs shortcut (terminology):**
- *Leakage* means information from the test fold or the label reaching training: duplicates across folds, or scalers, selectors and SMOTE fitted outside the folds. Prevent it with dedup and pipelines.
- *Shortcut* means features that reflect how the collection was built rather than maliciousness, such as empty author/creator/producer fields (85% malicious when `producer` is empty vs 9% when filled, deduplicated data) or PDF-ID lengths. These are not leakage. Test them in Step 6 by retraining without the metadata and PDF-ID groups.

### Step 4 — Modelling (4 models + baselines)
- [ ] Baselines: `DummyClassifier(most_frequent)` (the explicit better-than-chance check) and optionally `LogisticRegression` (cheap, interpretable linear reference).
- [ ] M1 **Decision Tree**: raw features, `class_weight='balanced'`; interpretable; Gini/entropy.
- [ ] M2 **Random Forest**: raw features, bagging plus feature subsampling; robust to scale, outliers and sentinels.
- [ ] M3 **KNN**: distance-based preprocessor; slow at prediction time on about 82k training rows; k and the distance weighting are tuned.
- [ ] M4 **SVM**: distance-based preprocessor. An RBF kernel on about 82k rows inside nested CV is too costly, so use `LinearSVC` and an RBF approximation (`Nystroem` + `LinearSVC`); exact RBF `SVC` only on a stratified subsample if needed, stated explicitly.
- [ ] For each model, be ready to explain the intuition, the maths and the pros and cons (oral exam format).

### Step 4.1 — Experimental protocol
- [ ] **Nested CV for performance estimation:**
  - outer loop: `StratifiedKFold(10, shuffle, seed)`;
  - inner loop: `StratifiedKFold(3)` inside `RandomizedSearchCV`/`GridSearchCV` that optimises F1;
  - the outer test fold never touches tuning, preprocessing fits or resampling.
- [ ] **Model comparison** uses the 10 paired outer-fold scores per model.
- [ ] **Final model:** tune the winning model's hyperparameters once more with CV on the *whole* deduplicated dataset, then fit it on all of it with the best configuration and save it (`joblib`) for the demo and explainability. That fit gives no score; its expected performance is the nested-CV estimate.
- [ ] Use `cross_validate` with scoring = {f1, recall, precision, roc_auc, average_precision, accuracy, mcc}; record fit and predict times.
- [ ] Leakage checklist: dedup before splitting; all imputers, log, correlation filter, scalers, selectors and samplers inside the pipeline; `filename` dropped; no target-derived features.

### Step 4.2 — Hyperparameter optimisation
- [ ] DT: max_depth {5, 10, 20, None}, min_samples_leaf {1, 5, 20}, criterion {gini, entropy}.
- [ ] RF: n_estimators {200, 400}, max_depth {None, 20, 40}, min_samples_leaf {1, 2, 5}, max_features {sqrt, log2, 0.3}.
- [ ] KNN: n_neighbors {3, 5, 11, 21}, weights {uniform, distance}, p {1, 2}.
- [ ] SVM: C (log grid 1e-3 to 1e2); Nystroem gamma and n_components {300, 1000}.
- [ ] Method: RandomizedSearchCV (n_iter ≈ 20–30) or a small grid, optimising F1. Report the search space, the sampling strategy, the chosen configuration per outer fold and its stability. Subsample the inner searches for KNN/SVM if run time is a problem, and say so.

### Step 5 — Evaluation and statistical comparison
- [ ] Table of mean ± std for every metric per model, and boxplots of the per-fold F1/AUC (as in the example slides).
- [ ] ROC and precision–recall curves for all models on the same axes (out-of-fold `cross_val_predict` probabilities).
- [ ] **Wilcoxon signed-rank** test on the paired per-fold F1 scores for each pair of models (course standard). Add a **Friedman** test with a Nemenyi/Holm post-hoc for more than 2 models, and optionally the corrected resampled t-test (Nadeau–Bengio). Report the p-values in a pairwise matrix and state the significance level α = 0.05.
- [ ] Ablations, each with a statistical test: dedup vs no dedup; with vs without the log transform; with vs without SMOTE; all features vs SelectKBest; with vs without the sentinel indicators.
- [ ] Threshold analysis: choose an operating point (for example FPR ≤ 0.1%) and report the TPR at that point, which is relevant for SOC deployment.

### Step 6 — Results, error analysis, literature
- [ ] Interpret the results in the security domain: what an FN costs (missed malware) versus an FP (blocked document), and the cost of inference.
- [ ] Error analysis: inspect the FN/FP rows. Which features differ from the correctly classified ones (for example, malicious files with no JS or no obfuscation, and benign files with forms or JS)? Check the per-group feature distributions of the errors and whether the errors cluster (k-means on the errors, from Lab6).
- [ ] Shortcut check (not leakage): retrain without the PDF-ID and text-metadata groups (keeping structural features only) and compare. Empty producer/creator/author fields and PDF-ID lengths may reflect how the collection was built, not maliciousness.
- [ ] Robustness (optional): evaluate on evasive-style perturbations, or simulate an attacker who adds benign metadata. Discuss mimicry attacks on PDFrate (Šrndić & Laskov 2014).
- [ ] Literature comparison: Smutz & Stavrou 2012 (PDFrate), Šrndić & Laskov (Hidost / mimicry), Maiorca et al. (Lux0R / evasion), Trad et al. (adversarial/evasive PDFs), CIC-Evasive-PDFMal2022 (Issakhani et al. 2022). Compare their reported accuracy/F1 with ours and explain the differences (deduplication, feature set, data source, evaluation protocol).

### Step 7 — Conclusions
- [ ] Main findings vs the goal; the best model with statistical support; which features matter most.
- [ ] Limitations: static features only, unknown collection bias, duplicate-heavy malicious class, vulnerability to adversarial evasion, no temporal split (concept drift).
- [ ] Future work: a temporal or source-based split, raw-PDF feature extraction for new samples, adversarial training, deep models on byte or structure graphs, combining with dynamic analysis.

## 5. Bonus items (planned)
- [ ] **Explainability:** global feature importance (RF impurity and permutation importance), SHAP summary and dependence plots, local SHAP/LIME explanations for one TP, FP and FN each; a shallow decision tree visualised as human-readable rules.
- [ ] **Real-time demo:** a small Streamlit/Gradio app (or CLI) that loads the saved pipeline (`joblib`) and classifies a row/feature vector live, showing the probability and top SHAP reasons. Stretch goal: extract features from an uploaded PDF with a simple pdfid-style parser for the main marker counts.

## 6. Presentation (12–18 slides, ≤ 15 min)
1. Title (project, date, names)
2. Context and goal; metrics; outline
3. Dataset source, size, feature groups, limitations
4. EDA: class balance, sentinels/missingness, duplicates
5. EDA: distributions (log), outliers, correlations
6. Preprocessing: dedup, sentinel handling, log + scaling, rationale
7. Feature selection (knowledge- and data-driven) and the k-selection plot
8. Rebalancing decision and its result
9. Models (DT, RF, KNN, SVM + Dummy baseline) and why each was chosen; tree vs distance preprocessing
10. Protocol: stratified 10-fold, nested tuning, leakage prevention
11. Hyperparameter search spaces and chosen configurations
12. Results table and per-fold boxplots
13. ROC/PR curves and the Wilcoxon/Friedman p-value matrix
14. Error analysis and shortcut check
15. Explainability (SHAP) and the demo
16. Literature comparison, conclusions, limitations, next steps
17. References
- Backup slides: formulas (precision, recall, F1, MCC, ROC/AUC, logistic loss, Gini/entropy, MLP, SMOTE, Wilcoxon), ablation tables, extra plots.

## 7. Oral-exam preparation checklist
- [ ] Be able to justify every choice: why dedup, why log, why RobustScaler, why class weights over SMOTE (or the reverse), why 10 folds, why Wilcoxon.
- [ ] Explain every plot (how a ROC curve is built from thresholds, what a boxplot shows) and every metric mathematically.
- [ ] Review the course topics beyond the project: k-means/DBSCAN/k-prototypes, outlier detection, text-mining steps, time series/LSTM, logistic regression, decision-tree entropy (intuition → maths → pros and cons).
- [ ] Rehearse the talk with a timer and make sure both team members can present every part.

## 8. Final deliverables
- [ ] `pdf_malware_detection.ipynb`: clean, commented, runs top to bottom, with markdown explaining each decision.
- [ ] Slides (PDF + source).
- [ ] `requirements.txt`, saved model, demo app, `README.md` with run instructions.
- [ ] Optional: NotebookLM learning report (1 page).
- [ ] Submit ≥ 48 h before the exam.
