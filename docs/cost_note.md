<!-- PROVIDED: copy this file to docs/cost_note.md and fill in every placeholder.
     Source: Google Cloud Console -> Billing -> Reports (filter: this project; group by
     service; the last 30 days). Include a screenshot in docs/ if you like. -->

# Cost note

Team: 2 · Project: credit-risk-team2 · Period: Last 30 days (October 31 – November 29, 2026)

## What we spent

Source: Billing → Reports, grouped by service, last 30 days. "Usage cost" is the list-price
value of what we used. Free-tier "other savings" cancel all of it, so every subtotal is
$0.00.

| Service | Cost so far | What used it |
|---|---|---|
| Cloud Run | $0.00 ($0.05 usage − $0.05 savings) | the API (deployed Nov 14) |
| Cloud Run Functions | $0.00 ($0.03 usage − $0.03 savings) | the drift-check function (deployed Nov 25), billed as its own line |
| Cloud Build | $0.00 (not listed: inside the free build minutes) | CI on every pull request, the retrain builds |
| Artifact Registry | $0.00 (not listed: inside the free storage) | the API images |
| Cloud Storage | $0.00 ($0.00 usage) | the bundles, the training data |
| Cloud Logging | $0.00 (not listed: inside the free 50 GiB) | the prediction logs |
| Cloud Scheduler | $0.00 (not listed: one job, inside the free jobs) | the hourly check |
| Total | **$0.00** ($0.08 usage, all covered by free tier) | **$0.00 of $300 credits used; $300.00 remaining** |

The forecast for the same period is also $0.00. The previous period (October 1–30) was
$0.00 too, because the project had no usage before November.

## What it would cost per month

**As it runs now** (the hourly check, a few retrains, batch-sized traffic). We extrapolate
from the usage we were charged:

- Cloud Run: $0.05 over about 15 days (Nov 14–29) → about **$0.10 / month**
- Cloud Run Functions: $0.03 over about 4 days (Nov 25–29, including the rehearsal) →
  about **$0.25 / month** (720 hourly checks)
- Storage, Build, Registry, Logging, Scheduler: **≈ $0**, all within the free tiers
- **Total ≈ $0.35 / month at list price, $0 billed**

**A real lender, 10,000 applications a day** (≈ 300,000 / month). The estimates use list
prices as we understand them (check the pricing pages); free tiers are ignored to show the
true cost.

| Cost | Grows with traffic? | Arithmetic | ≈ / month |
|---|---|---|---|
| Cloud Run API (1 vCPU, 1 GiB, ~0.1 s per request) | yes | 300,000 × 0.1 s = 30,000 vCPU-s × $0.000024 = $0.72; 30,000 GiB-s × $0.0000025 = $0.08; requests 0.3 M × $0.40/M = $0.12 | **$0.92** |
| Cloud Logging (one entry per prediction, ~5.5 KB with 164 features) | yes | 300,000 × 5.5 KB ≈ 1.65 GB × $0.50/GiB | $0.80 |
| Cloud Build (say 30 CI runs × 3 min + 4 retrains × 12 min) | no (per change and per alert) | 138 min × $0.006/min | $0.83 |
| Drift-check function (hourly; reads ~420 predictions per run instead of a few) | slightly | about 720 runs, ~2× today's | $0.50 |
| Artifact Registry (a few images, ~2 GB) | no | 2 GB × $0.10 | $0.20 |
| Cloud Storage (bundles + training data, < 1 GB) | slowly | 1 GB × $0.02 | $0.02 |
| Cloud Scheduler (1 job) | no | 1 × $0.10 | $0.10 |
| **Total** | | | **≈ $3.40** |

The costs that grow with traffic are Cloud Run requests and compute, and the prediction
logs. Build, Registry, Scheduler and Storage are roughly fixed. The **largest** at this
volume is **Cloud Run**, with Build and Logging close behind. Most of it would still fit
in the free tiers (180,000 vCPU-s, 2 M requests, 50 GiB of logs, 2,500 build-minutes).

The cost that would actually dominate is one we deliberately avoided: a lender would want
no cold starts, so **min instances = 1**. One instance always on is 30 days × 86,400 s =
2.59 M s. At the active rate that is 2.59 M × ($0.000024 + $0.0000025) ≈ **$69 / month**.
Idle-instance pricing is cheaper, but it is still far larger than everything else combined.

## How we kept it cheap

- **Min instances 0**: we pay nothing while nobody calls the API. The cost is a cold start,
  about 172 ms on the first request against about 74 ms typical.
- **Max instances 2, concurrency 10, 1 vCPU / 1 GiB**: a traffic spike or a runaway loop
  cannot scale the bill up.
- **Budget alert**: $25 on this project, with emails at 50%, 90% and 100%, long before the
  $300 credit is at risk.
- **Drift check**: hourly instead of continuous, with a minimum of 100 requests per window
  and a **6-hour cooldown**, so a single drift event starts one retrain build, not one per
  hour. It can be paused with `gcloud scheduler jobs pause drift-check`.
- **Small artifacts**: the model bundles in Cloud Storage are a few hundred KB each.
  Promoting or rolling back changes only an environment variable, with no new image build.

**The one change that would save the most:** at our volume, nothing; we already pay $0.
For a real lender, it would be **logging fewer feature values per prediction**: the top-20
SHAP features plus the watched drift features, not all 164, with the full row kept
elsewhere if it must be. That cuts the one cost that grows with traffic and is not
compute, roughly by 8×. If min instances were raised to 1, the biggest saving would come
from keeping it at 1 (not more) and letting idle-instance pricing apply, or from setting
min instances only during business hours.
