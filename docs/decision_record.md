<!-- PROVIDED: copy this file to docs/decision_record.md and fill in every placeholder.
     Use reports/retrain/outcomes.md and reports/retrain/comparison.md. -->

# Champion / challenger decision record (Week 7)

Team: 2 · Date: 11/29 · Decided by: Rithvik

## 1. What the outcomes showed

Live model: version 1, threshold 0.085. Real outcomes joined to the predictions the service
logged ([outcomes.md](../reports/retrain/outcomes.md)):

| Applicants | n | Default rate | AUC | Cost per applicant | Approval | Bad rate among approved |
|---|---|---|---|---|---|---|
| validation | 1000 | 8.1% | 0.736 | 0.564 | 72.9% | 4.7% |
| batch 1 | 986 | 9.9% | 0.737 | 0.649 | 72.0% | 5.9% |
| batch 2 | 1000 | 16.0% | 0.704 | 0.908 | 69.1% | 10.0% |

Batch 1 ranks applicants as well as validation did (AUC 0.737). It costs a little more,
+0.085 per applicant or **85 cost units per 1,000 applicants**, because its default rate
is higher. Batch 2 is much worse. AUC falls 0.032 to 0.704, just above our 0.70 floor.
Cost rises to 0.908, +0.344 per applicant, which is **344 extra cost units per 1,000
applicants**. That is above our 0.70 gate limit and above the 0.81 cost of approving
everyone. The bad rate among approved applicants more than doubles, from 4.7% to 10.0%. The
default rate doubled (8.1% → 16.0%), but the mean score barely moved (0.081 → 0.089). So
the model did not see the extra risk.

In Week 6, before outcomes, the monitoring showed batch 1 as clean (score PSI 0.009, no
drifted features). For batch 2 it flagged major drift on four inputs: `AMT_INCOME_TOTAL`
(PSI 1.10, mean income −31%), `EXT_SOURCE_3` (missing 20% → 54%), and the two income
ratios. It saw nothing alarming in the outputs: approval was 69.1% (−3.8 points) and score
PSI was 0.012, so our output alert would not have fired. What it missed is the cost. Drift
measures can show that the inputs changed, but not that decisions got worse. Only the
outcomes showed that batch 2 roughly doubled the bad rate and pushed the cost past our
limit.

## 2. The challenger

**Version 2** (`models:/credit-risk@challenger`, run `ce10970d…`). It uses the champion's
recipe unchanged: the same `hist_gradient_boosting` hyperparameters, isotonic calibration,
164 features, and costs 10 : 1. It was trained on **5,436 rows (511 defaults)**: the
original 4,000-row training split plus 1,436 labelled production applicants from batches
1 and 2. The other 564 production applicants (72 defaults) were held out as the "recent"
test slice. CV AUC is 0.735 ± 0.029. Its threshold was re-chosen for its own scores:
**0.075**.

Why use production applicants at all: they are the population the model now scores, with
real outcomes. A model that never sees them cannot learn the higher default rate or the
new mix of applicants.

The risk with batch 2 is that what we found wrong with it looks like a **data problem, not
a new population**. Incomes are scaled down by about 30% (the ratios rise by the matching
~43%), and `EXT_SOURCE_3` is missing for more than half of the batch. That points to an
upstream scaling bug and a failing feed or join. Training on these rows teaches the model
that low recorded income and a missing external score are normal and go with a high
default rate. If the pipeline is fixed, that learned relationship is wrong for clean data.
If the pipeline is not fixed, we have built a bug into the model instead of fixing it. The
model tests show exactly this (section 4).

## 3. The comparison

Each model at its own threshold. Differences are challenger minus champion, with 95% paired
bootstrap intervals ([comparison.md](../reports/retrain/comparison.md)).

| Slice | Model | AUC | Cost | Approval | Bad rate approved |
|---|---|---|---|---|---|
| validation (1000, 81 defaults) | champion v1 | 0.736 | 0.564 | 72.9% | 4.7% |
| | challenger v2 | 0.743 | 0.531 | 55.3% | 2.7% |
| | **difference** | **+0.008 [−0.021, +0.038]** | **−0.033 [−0.124, +0.062]** | | |
| recent (564, 72 defaults) | champion v1 | 0.744 | 0.668 | 69.1% | 6.4% |
| | challenger v2 | 0.729 | 0.704 | 48.0% | 5.9% |
| | **difference** | **−0.014 [−0.041, +0.016]** | **+0.035 [−0.089, +0.133]** | | |

**None of the four differences is real.** Every interval contains zero. The challenger is
slightly better on validation and slightly worse on the recent slice, and both could be
chance with only 72–81 defaulters per slice. The one large difference is in policy, not
quality: at 0.075 the challenger approves far fewer applicants (55% vs 73% on validation,
48% vs 69% on recent). It lowers the bad rate by turning down many more good payers, and
the total cost ends up about the same.

Each model uses its own threshold because each threshold minimises cost for that model's
scores. The two models are calibrated on different data, so the same probability means
something slightly different for each. Running the challenger at 0.085 would test it with
a cut-off chosen for another model and would bias the comparison. The fair question is:
what does each model cost when it is used the way it would be used in production?

## 4. The gate

Week 4 gate ([config/gate.yaml](../config/gate.yaml)), applied to the challenger on the
validation slice:

| Rule | Limit | Challenger | Result |
|---|---|---|---|
| AUC floor | ≥ 0.70 | 0.743 | pass |
| Cost limit | ≤ 0.70 | 0.531 | pass |
| AUC drop vs champion | ≤ 0.02 | +0.008 (no drop) | pass |
| Failing model tests | ≤ 0 | 1 | **FAIL** |

Model tests: 2 passed, 1 failed, 1 xfail. The champion has 2 passed, 0 failed, 2 xfail. The
"failure" is an **unexpected pass**. `test_higher_income_does_not_raise_risk` is marked
`xfail(strict=True)` because the champion makes 24 applicants riskier when their income
rises by 50%. The challenger passes it, and strict mode counts an XPASS as a failure. We
confirmed this by running `pytest tests/model` with `MODEL_UNDER_TEST=reports/retrain/challenger.json`:
the result was `XPASS(strict)` on the income test, and the gender test still xfails.

What it means: the challenger's behaviour on income really is different. That is not
evidence that the known problem was fixed. We changed nothing to fix it: no monotonic
constraint, no feature change. The likeliest cause is batch 2, where recorded incomes are
lower and defaults are higher, which pushes the model towards "lower income = riskier." The
model learned this from data we believe is corrupted. The gate did what it is meant to do:
behaviour changed without explanation, so a person has to look before it ships. The gender
test still fails for both models, so neither one fixes that problem.

## 5. The decision

**Decision:** KEEP version 1

We followed our rule ([decision.json](../reports/retrain/decision.json): `keep`, reason
"gate: 1 model tests failed, limit 0") and did not overrule it. Even without the gate,
promoting would not be justified. No difference in AUC or cost is real on either slice.
The challenger is slightly worse on the recent slice, the one that most resembles today's
traffic. It would cut approvals by about 20 points. And part of what it learned comes from
batch 2 rows we believe are broken. Swapping models would not fix the batch 2 cost; fixing
the income and `EXT_SOURCE_3` inputs upstream would.

What would change our mind: (1) the income and `EXT_SOURCE_3` problems are fixed or
explained, and a challenger retrained on clean (or corrected) production data passes the
gate; (2) a larger recent slice with matured outcomes shows a cost or AUC improvement whose
interval excludes zero; (3) the income test passing is reviewed and explained, for example
by a deliberate monotonic constraint on income, so that we can remove its `xfail` on purpose
instead of by accident.

## 6. What we did

No promotion. Version 1 stayed champion and the service stayed on it.

On the laptop:

```bash
python run.py outcomes      # reports/retrain/outcomes.md
python run.py champion      # trains + registers v2 as @challenger, writes comparison.md and decision.json (KEEP)
python run.py rollback --version 1   # rehearsal; recorded in reports/champion.json history (2026-11-23 20:07 UTC)
```

In Cloud Shell, we gave the champion its own folder and pointed the service at it. There
was no export or upload of v2, because nothing was promoted:

```bash
gcloud storage cp gs://$BUCKET/model.joblib gs://$BUCKET/model_info.json \
    gs://$BUCKET/feature_store.parquet gs://$BUCKET/models/v1/
gcloud run services update credit-risk-api --region=$REGION \
    --update-env-vars=MODEL_BUCKET=gs://$BUCKET/models/v1
curl -s $URL/model-info
```

The automated retrain build (Wednesday, see [automation.md](automation.md)) reached the
same decision, `keep`.

**Serving now:** version **1**, threshold **0.085**, loaded from
`gs://credit-risk-models-team2/models/v1`. We checked it with `curl -s $URL/model-info`,
which returned `"version":"1"` and the 0.085 threshold.

**How to roll back:** `python run.py rollback --version N` on the laptop moves the alias and
`models/`. Then `gcloud run services update credit-risk-api --region=$REGION
--update-env-vars=MODEL_BUCKET=gs://$BUCKET/models/vN` points the service at the old
folder. There is no rebuild and no new image: Cloud Run starts a new revision that
downloads that folder's bundle. It takes **about 1 minute** until `/model-info` reports
the old version. Wait about 30 seconds more if it still shows the previous revision.
