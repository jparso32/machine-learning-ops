<!-- PROVIDED: EVERY team member copies this file to docs/reflections/<your-name>.md and
     writes their own (300-600 words). Individual: not written together. -->

# Individual reflection

Name: Govardhan · Team: 2

## What I built

In Week 5 I built the container, pinned the runtime, deployed the API to Cloud Run, and measured live latency (p95 about 90 ms). In Week 6 I wrote the monitoring report, the SHAP explanations for declined applicants, the fairness tables and plots with Wilson intervals, and the Wednesday checkpoint.

## The hardest problem I solved

When it was time to deploy, the original serialised model artifact from Week 3 was not available locally. I refitted it with the same specification, calibration, split and seed, and verified that AUC, Brier score, cost and reject rate matched the recorded values exactly before shipping it. Next time I would store every model bundle in the bucket or registry from day one, not on a laptop.

## Something I understand now that I did not in Week 1

Removing a column does not remove the information: a model predicting gender from the other 163 features reached AUC 0.863, mainly through income, credit-to-income ratio and age. Dropping `CODE_GENDER` alone would hide the problem rather than fix it, so fairness has to be measured by group after any change.

## How the team worked

Having each person own a week's deliverables, with the CI check guarding `main`, meant we always had a working system. We did not review each other's work enough before deadlines, so in a future team I would schedule a mid-week review of every PR.
