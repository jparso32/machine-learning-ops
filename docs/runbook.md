<!-- PROVIDED: copy this file to docs/runbook.md and fill in every placeholder.
     Written for a teammate who is woken up at 3 am: exact commands, no theory. -->

# Runbook: credit-risk service

Team: 2 · Service: https://credit-risk-api-7b7so7xvaa-uc.a.run.app · Project: credit-risk-team2 · Bucket: credit-risk-models-team2

## Who and where

**On call:** Rithvik is first; Jayden and Govardhan are backup. Whoever
is on call owns the incident until it is handed over in writing (section 4). Credit-risk
or policy questions, such as changing the threshold or pausing the model, are decided by
the whole team, never by one person at 3 am.

| What | Where |
|---|---|
| Cloud Run service (metrics, revisions, logs) | https://console.cloud.google.com/run/detail/us-central1/credit-risk-api/metrics?project=credit-risk-team2 |
| Drift alerts (Logs Explorer) | https://console.cloud.google.com/logs/query;query=jsonPayload.event%3D%22drift_alert%22?project=credit-risk-team2 (query: `jsonPayload.event="drift_alert"`) |
| Service errors (Logs Explorer) | query: `resource.type="cloud_run_revision" AND resource.labels.service_name="credit-risk-api" AND severity>=ERROR` |
| Cloud Build history (retrain builds) | https://console.cloud.google.com/cloud-build/builds?project=credit-risk-team2 |
| Model bundles (`models/v1/`, `models/v2/`, …) | https://console.cloud.google.com/storage/browser/credit-risk-models-team2/models?project=credit-risk-team2 |
| Last drift check, cooldown state | `gs://credit-risk-models-team2/monitoring/last_check.json`, `monitoring/state.json` |
| Scheduler job | https://console.cloud.google.com/cloudscheduler?project=credit-risk-team2 (`drift-check`, hourly, us-central1) |

Settings for every Cloud Shell session (run these first):

```bash
gcloud config set project credit-risk-team2
REGION=us-central1
BUCKET=credit-risk-models-team2
URL=$(gcloud run services describe credit-risk-api --region=$REGION --format='value(status.url)')
echo $BUCKET $URL
```

## 1. A drift alert fires

**How you notice it:** a `drift_alert` entry (severity WARNING) shows up in Logs Explorer,
and a new retrain build appears in Cloud Build history. The drift-check function runs at
minute 0 of every hour. It fires when a watched feature has PSI ≥ 0.25, when a watched
feature's missing share rises by ≥ 10 points over training, or when score PSI ≥ 0.25. It
only judges windows with at least 100 predictions in the last 60 minutes.

**First three checks:**

1. **Which features, how much.**

   ```bash
   gcloud storage cat gs://$BUCKET/monitoring/last_check.json
   ```

   Read `alerts`: the feature names, their PSI, and their missing shares.
2. **Missing shares.** If a feature's missing share jumped (as `EXT_SOURCE_3` did in batch
   2: 20% → 54%), that is a broken feed or join upstream, not new applicants.
3. **Data bug or real change?** Look at whether related features moved together.
   - Income PSI is high and `CREDIT_INCOME_RATIO` and `ANNUITY_INCOME_RATIO` rose by about
     the inverse of the income drop (incomes −30% → ratios +43%): treat it as a **units or
     scaling bug** in the income field.
   - Several unrelated features shifted gradually, missing shares are normal, and the
     source system confirms the values: treat it as a **real change in applicants**.

**Let the retrain go ahead** only for a real change in applicants. The retrain build gates
the challenger itself and promotes only if it passes (Week 7: it decided `keep`).

**Stop it** when it looks like a data bug. Training on broken rows builds the bug into the
model (see [decision_record.md](decision_record.md)):

```bash
gcloud builds list --ongoing                         # find the retrain build ID
gcloud builds cancel <BUILD_ID>
gcloud scheduler jobs pause drift-check --location=$REGION   # no new checks or builds
```

Restart the checks once the upstream fix is confirmed. The cooldown blocks a new build for
6 hours, so clear it only if you want one right away:

```bash
gcloud scheduler jobs resume drift-check --location=$REGION
gcloud storage rm gs://$BUCKET/monitoring/state.json
```

**Whom you tell:** the team channel straight away, with the feature names and PSI values.
For a data bug, also tell the owner of that data source (the income field, or the
external-score feed for `EXT_SOURCE_*`). Do not change the threshold.

## 2. The service is slow or failing

**What "slow" means for us:** Week 5 measured p95 **90 ms** (p50 74 ms, max 100 ms). A cold
first request took 172 ms. Act when **p95 > 500 ms** or the **5xx rate > 1%** over 5
minutes.

**Where to look:**
- **Cloud Run → credit-risk-api → Metrics:** request latency, request count by response
  code, container instance count.
- **Logs** (or run the commands below).

```bash
gcloud run services describe credit-risk-api --region=$REGION \
    --format='value(status.latestReadyRevisionName,status.traffic)'
gcloud run revisions list --service=credit-risk-api --region=$REGION --limit=5
gcloud logging read 'resource.type="cloud_run_revision" AND resource.labels.service_name="credit-risk-api" AND severity>=WARNING' \
    --freshness=1h --limit=50
curl -s $URL/health
curl -s $URL/model-info
```

| Cause | How you recognise it | What to do |
|---|---|---|
| Cold starts | Slow only on the first request after idle time (min instances is 0); `/health` is fine afterwards | Usually nothing. If it keeps hurting callers: `gcloud run services update credit-risk-api --region=$REGION --min-instances=1` (this costs money while idle; set it back to 0 afterwards) |
| Bad bundle | New revision "container failed to start", `/health` says `model_loaded: false`, or errors began right after a `MODEL_BUCKET` change | Roll back to the previous folder (section 3). Check `gcloud storage ls gs://$BUCKET/models/vN/` lists exactly the bundle files at the top level |
| Instance limit | Instance count stuck at 2 (our max, concurrency 10), latency rises with traffic, 429/503 responses | `gcloud run services update credit-risk-api --region=$REGION --max-instances=4`. Tell the team, because this raises the cost ceiling |
| Bad deploy (code) | Errors began with a new revision that did not change `MODEL_BUCKET` | Send traffic back to the previous revision: `gcloud run services update-traffic credit-risk-api --region=$REGION --to-revisions=<previous revision>=100` |

## 3. A bad model is serving: roll back

Put back version N (today the champion is **v1**, threshold 0.085):

1. **Laptop** (moves the registry alias and rewrites `models/`):

   ```bash
   python run.py rollback --version 1
   ```

2. **Cloud Shell** (point the service at that version's folder; no rebuild, no new image):

   ```bash
   gcloud storage ls gs://$BUCKET/models/v1/
   gcloud run services update credit-risk-api --region=$REGION \
       --update-env-vars=MODEL_BUCKET=gs://$BUCKET/models/v1
   ```

3. **Check it worked:**

   ```bash
   curl -s $URL/model-info     # must say "version":"1" and threshold 0.085
   curl -s $URL/health         # status ok, model_loaded true
   ```

   If `/model-info` still shows the old version, you are reading the old revision. Wait 30
   seconds and try again.

**How long:** about **1 minute** from the `update` command until `/model-info` shows
version 1. The rollback was practised on 2026-11-23 (it is in `reports/champion.json`
history).

## 4. After an incident

Within a day, write a short entry in `docs/incidents.md` (add it to the repository in a
pull request), with:

- **When:** start, detection, and resolution times (UTC), and how it was detected (alert,
  caller, metrics).
- **What happened:** the impact (requests failed or slow, decisions made by the wrong
  model or on broken inputs, and for how long), and the version serving before and after.
- **Evidence:** the `last_check.json` contents, the build ID, the revision names, and the
  links to the log queries.
- **What we did:** the exact commands, and who ran them.
- **Root cause, and the follow-up:** for example a new alert, a test, input validation at
  the API, or an updated threshold in `config/alerts.yaml`. Each follow-up gets an owner
  and a GitHub issue.

If decisions were made on broken inputs (such as the batch 2 income bug), list the affected
applicants' `SK_ID_CURR` range or time window so their decisions can be reviewed. Do not
put applicant features in the repository.
