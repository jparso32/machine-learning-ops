<!-- PROVIDED: EVERY team member copies this file to docs/reflections/<your-name>.md and
     writes their own (300-600 words). Individual: not written together. -->

# Individual reflection

Name: Jayden · Team: 2

## What I built

I built the Week 3 models, cross-validation, MLflow tracking, Optuna tuning and cost-based threshold, and the Week 4 Cloud Build CI pipeline and quality gate. I also built the Week 5 FastAPI service, the Week 6 prediction logging and PSI code, and the Week 7 drift-check function and automated retrain pipeline.

## The hardest problem I solved

The cloud retrain build could not reliably read the champion's `MODEL_BUCKET` folder, because I had parsed the Cloud Run config with an inline `python3 -c` inside the gcloud step. I traced it in the Cloud Build logs and fixed it by saving the service JSON and parsing it in the retrain step, which fails loudly if the value is missing (PR #11). Next time I would run each build step once by hand in the cloud before wiring up the trigger.

## Something I understand now that I did not in Week 1

A model needs a quality gate, because "it trained and the AUC looks fine" is not enough. In Week 7 the challenger cleared the AUC and cost thresholds, but the gate still blocked it because a strict model test caught behaviour that changed without explanation.

## How the team worked

Requiring the CI check on `main` and working in one pull request per feature kept the repository working the whole time. Handoffs between weeks were sometimes rough because context lived in one person's head, so in a future team I would write short handoff notes and pair across week boundaries.
