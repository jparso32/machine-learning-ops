<!-- PROVIDED: EVERY team member copies this file to docs/reflections/<your-name>.md and
     writes their own (300-600 words). Individual: not written together. -->

# Individual reflection

Name: Rithvik · Team: 2

## What I built

I built the Week 1 sample and table summary, the Week 2 feature pipeline (bureau, bureau balance, POS/cash and previous-application aggregates with validation), and the Week 4 unit, data and model tests, including marking the gender and income failures as strict xfails. In Weeks 6–7 I ran the drift report on the live logs, finished the fairness analysis, model card and alerts, and ran the outcomes, challenger and champion/challenger decision.

## The hardest problem I solved

The challenger failed the gate with "1 model test failed" even though the champion's tests were clean, and running `pytest tests/model` against the challenger showed the income test, a known failure, had unexpectedly passed (strict XPASS), most likely because it learned "low income = risky" from the broken batch 2 incomes. Next time I would have the gate record which test changed, not just a count.

## Something I understand now that I did not in Week 1

Scores can look fine while decisions go wrong: in batch 2 the score PSI was only 0.012, yet once outcomes arrived the cost had jumped from 0.564 to 0.908 per applicant. Output monitoring alone would have missed it, and only the per-feature input checks caught the income and `EXT_SOURCE_3` problems.

## How the team worked

Splitting ownership by week and merging through pull requests with a required CI check worked well, because nothing reached `main` without passing tests. What did not work was that work bunched up near deadlines and one person often carried a whole week, so next time I would set up a shared task board and have a second person review every PR.
