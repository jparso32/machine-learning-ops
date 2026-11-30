<!-- PROVIDED: copy this file to docs/final_report.md and fill in every placeholder.
     About 1,500-2,500 words. Link the weekly documents instead of repeating them. -->

# Final report: a production credit-risk system

Team: Rithvik, Jayden, Govardhan · Repository: https://github.com/jparso32/machine-learning-ops · Service (https://credit-risk-api-7b7so7xvaa-uc.a.run.app)

## 1. The problem and the decision

**Who uses it, for what decision.** Loan officers at a consumer lender score a new cash or
consumer loan application before deciding to approve or reject it. The model estimates the
probability that the applicant will have payment difficulties (`TARGET = 1` in the Home
Credit data). Above a threshold, the application is recommended for rejection; below it,
for approval. The model **supports** an officer and does not decide alone. Declines and
borderline cases should be reviewable, and the applicant should get reasons. See
[problem.md](problem.md) and [model_card.md](model_card.md).

**The costs.** Approving someone who defaults costs **10** units. Rejecting someone who
would have repaid costs **1** unit. With calibrated probabilities, the break-even risk is
1/11 ≈ 9.1%, so the model should reject at far lower scores than 0.5.

**How success is measured.**

- The primary business metric is **expected cost per applicant** at our threshold. It
  must beat approving everyone (0.81) and rejecting everyone (0.919).
- **ROC-AUC** measures ranking, and we always report it with its 95% interval.
- PR-AUC and KS are secondary.
- Accuracy is useless here: only 8.1% default, so "approve everyone" is 91.9% accurate.
- In production, success also means a service that answers fast and reliably, the ability
  to detect when the data or the outcomes change, and a model that does not treat
  protected groups unfairly.

## 2. The system

| # | Part | Week | Command / service |
|---|---|---|---|
| 1 | Kaggle download, 5,000-applicant stratified sample (seed 42) with all related history | 1 | `python run.py sample` |
| 2 | Problem statement, data card, logistic-regression baseline | 1 | `python run.py baseline` → `reports/metrics.json` |
| 3 | Feature table: application fields + aggregates from bureau, bureau balance, previous applications, POS/cash, installments, credit cards, and ratio features (164 features), with a leakage table | 2 | `python run.py features` → `data/features/features.parquet`; [leakage_table.md](leakage_table.md) |
| 4 | Experiments tracked in MLflow on a fixed 4,000 / 1,000 split; Optuna tuning; cost-based threshold; isotonic calibration; registry (`models:/credit-risk@staging`) | 3 | `python run.py train --all`, `tune`, `threshold`, `final` |
| 5 | Data, unit and model-behaviour tests; quality gate (`config/gate.yaml`); CI on every pull request; branch protection on `main` | 4 | `python run.py ci`; Cloud Build trigger `pr-checks` |
| 6 | Model bundle export; FastAPI service (`/health`, `/model-info`, `/predict`) in Docker on Cloud Run, reading the bundle from a private bucket | 5 | `python run.py export`, `serve`, `latency`; Cloud Run `credit-risk-api`, bucket `credit-risk-models-team2` |
| 7 | Prediction logging to Cloud Logging; drift report (PSI, KS, Evidently); SHAP explanations; fairness tables; model card | 6 | `python run.py send`, `monitor`, `explain`, `fairness` |
| 8 | Real outcomes; champion / challenger with versioned bundles (`models/vN/`); promote / rollback | 7 | `python run.py outcomes`, `champion`, `promote`, `rollback` |
| 9 | Automated loop: Cloud Scheduler (hourly) → drift-check function → retrain trigger (Cloud Build) → gate → promote or keep | 7 | Scheduler `drift-check`, function `drift-check`, trigger `retrain` (`cloudbuild_retrain.yaml`); [automation.md](automation.md) |

```
Kaggle ──► sample ──► features ──► train/tune (MLflow) ──► calibrate + threshold ──► registry
                                                                                    │
     PR ──► Cloud Build: lint ► tests ► quality gate ──► merge to main             ▼
                                                                    export ──► gs://…/models/vN/
                                                                                    │
  callers ──► Cloud Run API (MODEL_BUCKET=…/models/vN) ──► Cloud Logging (prediction logs)
                                                                                    │
     Cloud Scheduler (hourly) ──► drift-check function ──► alert? ──► Cloud Build retrain
                                                                        │
                                              gate + decision ──► promote (switch folder) / keep
```

## 3. The model

The full story is in [experiment_notes.md](experiment_notes.md) and
[modeling_report.md](modeling_report.md).

**Baseline → features.** A logistic regression on the application table reached
validation AUC **0.710** [0.651, 0.767]. Adding the aggregated history features (Week 2)
lifted the logistic regression to a CV AUC of 0.723 and a validation AUC of 0.727. Every
feature was checked for leakage: the question is whether its value is known when the
applicant applies.

**Trees and boosting.** An unlimited decision tree memorised the training data (train AUC
1.000, CV 0.542). A tuned tree (depth 5, min leaf 50) reached CV 0.697. Default histogram
gradient boosting reached CV 0.725 but still overfit (train AUC ≈ 1.0). The one-setting
variations moved CV AUC by less than the fold standard deviation. So we chose settings by
CV on the training split only and never by validation AUC.

**Tuning, calibration, threshold.**

- **Tuning:** Optuna, 30 trials, with the best at trial 27. It chose a heavily regularised
  booster: learning rate 0.016, 200 iterations, 4 leaves, at least 181 samples per leaf.
  CV AUC was **0.748 ± 0.019**.
- **Calibration:** isotonic, which lowered the Brier score slightly (0.0695 → 0.0691) and
  made the mean prediction (0.081) match the default rate (8.1%).
- **Threshold:** chosen on calibrated **out-of-fold training scores**, not on validation.
  The 10:1 cost minimum is at **0.085**, close to the 0.091 break-even.

**Final numbers** (1,000 validation applicants, 81 defaulters):

| | Value |
|---|---|
| ROC-AUC [95% CI] | **0.736 [0.682, 0.789]** |
| PR-AUC / KS | 0.213 / 0.337 |
| Cost per applicant at 0.085 | **0.564** (vs 0.800 at 0.5, 0.810 approve-all, 0.919 reject-all) |
| Approval rate | 72.9% |
| vs tuned tree | +0.033 AUC, paired CI [−0.023, +0.093]: not conclusive |

The cost result is the strong one: 0.564 against 0.81 is a 30% reduction. The AUC
advantage over simpler models cannot be separated from chance with 81 defaulters. We kept
boosting for its better CV and cost. The price is a larger model (246 KB vs 18 KB) and
lower transparency.

**Serving today:** `credit-risk` **version 1**, threshold **0.085**, loaded by Cloud Run
from `gs://credit-risk-models-team2/models/v1` and confirmed with `/model-info`. Version 2
was trained in Week 7 but **not promoted** (section 4).

## 4. Running it in production

**The API.** FastAPI in a pinned Python 3.12 slim image, running on Cloud Run: 1 vCPU,
1 GiB, concurrency 10, between 0 and 2 instances. A private service account reads the
bundle from the bucket. `/predict` takes an `SK_ID_CURR` and optional income, credit or
annuity amounts; it recomputes the dependent ratios. Invalid input returns 422 and unknown
applicants return 404. Measured from a laptop over the network, warm requests had **p50
74 ms and p95 90 ms** (max 100 ms, 0 errors). The first request after 20 idle minutes took
172 ms. See [api.md](api.md) and [deployment.md](deployment.md).

**CI and the quality gate.** Every pull request to `main` runs Cloud Build: install →
Ruff → pytest (data, unit and model-behaviour tests) → quality gate. Branch protection
requires the check to pass. The gate requires:

- validation AUC ≥ 0.70
- cost ≤ 0.70
- an AUC drop of at most 0.02 against the registered model
- zero failing model tests

Known model failures are marked `xfail(strict=True)` and documented, so they cannot be
hidden, and they also cannot pass silently. We demonstrated a red build being blocked from
merging. See [ci_report.md](ci_report.md) and [test_findings.md](test_findings.md).

**Monitoring and batch 2.** Each prediction is logged as structured JSON (inputs, score,
decision, version) to Cloud Logging. Drift is measured against the 4,000 training rows.

- **Batch 1** looked like training data: score PSI 0.009, and no feature reached PSI 0.10.
- **Batch 2** had **four features with major drift**:
  - `AMT_INCOME_TOTAL`: PSI 1.10, mean income −31%
  - `ANNUITY_INCOME_RATIO` and `CREDIT_INCOME_RATIO`: both +43%, exactly what a 30% drop in
    the income field would cause
  - `EXT_SOURCE_3`: missing share 20% → 54%

We read batch 2 as an upstream data problem, not new applicants: an income scaling bug
and a failing external-score feed. The outputs hardly moved (score PSI 0.012, approval
−3.8 points), so an output-only alert would have missed it. See
[monitoring_report.md](monitoring_report.md).

**Real performance once the outcomes arrived.**

| | Default rate | AUC | Cost | Bad rate among approved |
|---|---|---|---|---|
| validation | 8.1% | 0.736 | 0.564 | 4.7% |
| batch 1 | 9.9% | 0.737 | 0.649 | 5.9% |
| batch 2 | 16.0% | 0.704 | **0.908** | **10.0%** |

Batch 2 doubled the default rate and cost **344 more units per 1,000 applicants**. That is
above our 0.70 cost limit and worse than approving everyone. The mean score rose only from
0.081 to 0.089, so the model did not see the extra risk.

**Champion / challenger.** We retrained the same recipe on 5,436 rows: the 4,000 training
rows plus 1,436 labelled production applicants. That gave **version 2**, threshold 0.075.
We held out 564 recent applicants as a second test slice.

- **No difference is real.** On validation the challenger was +0.008 AUC [−0.021, +0.038]
  and −0.033 cost [−0.124, +0.062]. On the recent slice it was −0.014 AUC
  [−0.041, +0.016] and +0.035 cost [−0.089, +0.133].
- **It would approve far fewer people:** 55% vs 73% on validation.
- **The gate failed it** on one model test. The income-monotonicity test, a documented
  known failure, *unexpectedly passed*. The likely reason is that the challenger learned
  "low income = risky" from the broken batch 2 incomes.

Decision: **KEEP version 1**. Swapping models would not fix bad inputs; fixing the inputs
would. See [decision_record.md](decision_record.md).

**The automated loop.** Cloud Scheduler calls a private drift-check function every hour.
The function:

1. reads the last 60 minutes of prediction logs (at least 100 needed);
2. checks the top 20 SHAP features plus the four batch 2 features for PSI ≥ 0.25 or a
   missing-share rise of ≥ 10 points, and checks score PSI ≥ 0.25;
3. on an alert, logs a `drift_alert` and starts the `retrain` Cloud Build trigger, with a
   6-hour cooldown.

The build retrains, compares, gates and decides. It only switches Cloud Run's
`MODEL_BUCKET` folder if the decision is to promote. In our rehearsal (batch 3, incomes
×0.7), the income and ratio alerts fired, the build ran, and it decided **keep**.

- **Rollback:** pointing the service back at `models/v1`, which takes about a minute with
  no rebuild. See [runbook.md](runbook.md).
- **Cost:** $0.08 of usage in 30 days, all covered by the free tier, so $0 billed. See
  [cost_note.md](cost_note.md).

## 5. Responsible AI

**Explanations.** SHAP on the boosting model shows that the external credit scores
(`EXT_SOURCE_2`, `EXT_SOURCE_3`, `EXT_SOURCE_1`) dominate, followed by employment length
and the share of previously refused applications. Each declined applicant gets their top
three risk-raising reasons, each with their own value and a typical value. The caveats:

- The leading reasons are opaque third-party scores that an applicant cannot easily check
  or correct.
- A missing score is not evidence of anything.
- One explanation listed gender as a factor, which should never be a reason.

**Fairness findings** (validation, threshold 0.085). See
[fairness_analysis.md](fairness_analysis.md).

- **Gender.** Men are approved less often (65.6% vs 76.5%). Part of this follows the base
  rate: 13.0% vs 5.7% defaults. But among **good payers**, men are declined 31.2% of the
  time vs 21.2% for women. The intervals do not overlap, so the gap is real.
- **Age.** Approval rises from 57.3% (18–29) to 89.5% (60+). Good payers aged 18–29 are
  declined 41.7% of the time vs 9.3% for 60+. The model is well calibrated within every age
  band, so the gap follows the base rates. This is the calibration vs equal-error-rate
  trade-off, which is a policy question.
- **TPR gaps:** none can be told apart from chance. Every age band has fewer than 30
  defaulters (60+ has 6).

**Proxies.** `CODE_GENDER` and `DAYS_BIRTH` are direct model features, and the model
behaviour test confirms it: flipping gender changes scores by up to 0.10. The other 163
features predict gender with **AUC 0.863**, led by income, credit-to-income ratio, age and
`EXT_SOURCE_1`. Removing the gender column would not remove gender information.

**Before a real lender used it, we would require:**

1. Removing `CODE_GENDER`, deciding with legal review how age may be used, retraining, and
   re-running the fairness analysis by group. Fairness must be measured, not assumed.
2. Validation on far more data. The full 300,000-applicant dataset would support TPR
   comparisons; our 5,000-row sample cannot.
3. The income-monotonicity problem resolved on purpose, for example with a monotonic
   constraint, and both known model-test failures fixed.
4. Human review of every decline, adverse-action reasons the applicant can act on, and an
   appeal path.
5. Input validation at the API (income units and ranges, required external scores), so a
   batch 2-style bug is rejected before scoring.
6. Ongoing monitoring of outcomes and fairness by group, including a small randomised
   approval sample, because outcomes are only ever observed for approved applicants.

See [model_card.md](model_card.md).

## 6. What went wrong, and what we learned

**1. We lost the trained model file and had to rebuild it.** The original serialised
artifact from Week 3 was not available locally when we needed to export it. We refitted the
same specification, calibration, split and seed. We then verified that validation AUC,
Brier score, mean prediction, cost and reject rate reproduced the recorded values exactly,
and recorded the rebuild in `reports/final_model.json` (`artifact_rebuild`).
*Lesson:* a model that exists only on one laptop does not exist. Store bundles in the
registry or the bucket, and keep training reproducible enough to rebuild and verify a
model. From Week 7, every version has its own folder in the bucket.

**2. A bug in the cloud retrain pipeline.** The first `cloudbuild_retrain.yaml` read the
current champion's folder by piping `gcloud run services describe` into an inline
`python3 -c` in the gcloud step. We fixed it by saving the service JSON and parsing it in
the retrain step, whose image already has Python. The fix also fails loudly if
`MODEL_BUCKET` is missing (PR #11).
*Lesson:* every build step runs in a different container, and a pipeline that works on a
laptop is untested until it has run in the cloud. Run it by hand once before automating
it, as we did, and make failures explicit, not silent.

**3. A wrong assumption: watching the outputs would tell us when the model goes wrong.**
In Week 6 we expected that a real problem would move the score distribution or the approval
rate. In batch 2 it hardly did (score PSI 0.012). Yet outcomes later showed the cost rising
from 0.564 to 0.908. Only the input checks (feature PSI and missing shares) caught it.
*Lesson:* monitor inputs per feature, including missingness. KS on non-missing values
missed `EXT_SOURCE_3` completely. And drift only says that something changed; only outcomes
say whether it hurt. We added the four batch 2 features to the automated watch list.

**4. Another wrong assumption: retraining on recent data is always an improvement.** The
challenger learned from the broken batch 2 rows. The only sign was a strict-xfail test that
unexpectedly passed. Had we marked known failures as plain `skip`, or allowed unexpected
passes, the gate would have let a model with unexplained new behaviour through.
*Lesson:* fix data bugs upstream before retraining, and make tests strict in both
directions.

**5. A slow and leaky step: getting logs and builds.**

- **Incomplete logs.** Batch 1 sent 1,000 requests that all returned HTTP 200, but only 986
  predictions reached our log export. We never established why, and every batch 1 figure
  rests on 986.
- **Slow builds.** The retrain build takes 8–12 minutes, most of it `pip install`, which
  made each test of the loop slow.

*Lesson:* reconcile request counts with log counts (we proposed a 99% completeness alert),
and cache dependencies in a prebuilt image.

## 7. Next steps

With another month, in priority order:

1. **Fix the inputs, not the model.** Add schema and range validation at the API (income
   units, required external scores) and a missingness alert that routes affected
   applications to manual review. Find and fix the batch 2 income scaling and the
   `EXT_SOURCE_3` feed.
2. **Fairer model.** Remove `CODE_GENDER`, decide on age with legal input, and add a
   monotonic constraint on income. Retrain on the full 300,000-applicant data, which gives
   tighter intervals and reliable per-group TPRs. Then re-run fairness and the age proxy
   check.
3. **Safer rollout.** Require human approval before an automated promotion and send a
   small share of traffic to a new model before switching everyone (a canary). Report
   alerts and build results to the team channel, not only to the logs.
4. **An outcome pipeline.** Join matured repayment outcomes to the logged decisions
   automatically, so that realised AUC, cost and per-group error rates are computed every
   month (alert 7 in the monitoring report). Add a small randomised approval sample to
   measure wrongly declined applicants.
5. **Operational hardening.** Add log-count reconciliation, a cached build image, Cloud
   Monitoring alert policies for latency and errors, and a rehearsed and timed rollback
   recorded in the runbook.
