# Track B implementation notes

The repository now contains two explicitly separated experiments.

## Track A: Beta evidence baseline

`bayesian_mvp.py` starts every learner/concept pair with `Beta(1,1)` and updates the observed correct-response rate. Its output is a response-probability evidence benchmark. It should not be interpreted as a posterior probability of latent mastery.

## Track B: latent-mastery model

`mastery_bn.py` estimates a latent mastery probability

\[
K_{i,c}\in\{0,1\}
\]

for learner `i` and concept `c`, with mastery-conditioned response rates

\[
\theta_M\sim\operatorname{Beta}(8,2),
\qquad
\theta_{\neg M}\sim\operatorname{Beta}(9,11).
\]

The prior means are 0.80 and 0.45 respectively. Given `x` correct responses from `n` questions, Track B calculates a Beta-binomial marginal likelihood under each latent state and uses Bayes' rule to update `P(K=1)`.

### Mastery-prior source ordering

For a concept, Track B uses:

1. the equal-weight average of the familiarity-mapped prior and education prior when both are configured;
2. the available familiarity or education prior when only one exists;
3. a prerequisite-informed prior using current/latest prerequisite posteriors when neither profile source exists;
4. neutral root prior 0.50 when there is no prerequisite evidence.

Familiarity mappings are `unfamiliar`=0.15, `vaguely_familiar`=0.35, `familiar`=0.60, and `confident`=0.80; `not_sure` has no familiarity prior. The education keys match the generated cohort labels: `primary`, `lower_secondary`, `upper_secondary`, `undergraduate`, `postgraduate`, and `adult_continuing_education`. Equal weighting is a transparent modelling choice rather than an empirically established optimum.

Later assessment blocks use the latest concept posterior as the current state estimate. Earlier attempts remain in history and are not added into a retake's new score.

`Beta(1,1)` remains the neutral prior for the Track A response-probability baseline. Track B uses differing conditional Beta priors because identical conditional models would make the mastery states observationally indistinguishable. These assumptions are explicit and should be recalibrated from real assessment data.

## Action policy

The score band is derived from the observed score and produces available options:

- `strong` (80%+): continue or optional extension;
- `ready` (70–<80%): practice, view summary, or retake;
- `progressing` (50–<70%): practice, view summary, or retake;
- `developing` (30–<50%): view summary or review course;
- `very_low` (<30%): review course or view summary.

These are options, not forced actions. A future learner-interaction table should record the selected action separately from the options offered.

## Retest timing and graph traversal

A high-confidence advanced result checks the latest available evidence for each graph ancestor, including evidence recorded in an earlier assessment block. If the latest prerequisite posterior remains below 0.50, that weak prerequisite's most recent row receives `prerequisite_gap_flag=true`, its actions include `retake_test`, and the advanced concept plus first trigger block are recorded. Each learner/prerequisite pair triggers at most once; later blocks do not repeat the same recommendation. This is a review action, not an automatic rewrite of mastery evidence.

## Synthetic familiarity signal

The generator samples each concept's self-reported familiarity conditional on evaluation-only baseline hidden mastery, with overlapping rating distributions so the rating remains noisy. The default `informative` scenario associates higher self-ratings with a higher chance of baseline mastery. Generator options `uninformative`, `misleading`, and `permuted` provide directional, null-signal, inverse-signal, and learner-concept misalignment sanity checks. The baseline hidden labels are never supplied to the inference functions.

The experiment runner also creates controlled familiarity variants from the same cohort ratings, so the four signal scenarios use the same assessment outcomes and learner-held-out split. This makes the scenario comparison paired and reproducible.

## Conditional response-rate Beta sensitivity

`track_b_prior_experiments.py` compares the default likelihood priors with distributions retaining the same conditional response means but changing concentration:

| Variant | Mastered response prior | Non-mastered response prior | Interpretation |
|---|---:|---:|---|
| diffuse | `Beta(4,1)` | `Beta(4.5,5.5)` | Same means, less concentration |
| default | `Beta(8,2)` | `Beta(9,11)` | Current Track B settings |
| concentrated | `Beta(16,4)` | `Beta(18,22)` | Same means, more concentration |

This isolates the effect of conditional-response uncertainty from the means. Prior-only metrics are computed without score updates; post-baseline metrics use the Beta-binomial update and latest earlier prerequisite evidence. The runner also reports observed correct rates by held-out hidden mastery state against the respective conditional prior means; those labels are evaluation-only.

## Prior and signal experiments

Run the learner-held-out comparison with:

```bash
python3 track_b_prior_experiments.py --data-dir data/synthetic
```

The output includes neutral, familiarity-only, education-only, and combined/prerequisite-informed priors; compressed and expanded familiarity mappings; four familiarity signal scenarios; and three response-Beta concentration settings. The test split is by learner, not by question. Hidden mastery is loaded only to calculate evaluation metrics. The scores are synthetic simulator diagnostics, not evidence of real-world prior validity or predictive performance. The generator is intentionally related to the tested signals, so success alone is not validation.

## Synthetic assessment assumptions

Question difficulty affects simulated correctness: introductory, standard, and challenging questions shift response probabilities. Baseline score bands influence later simulated learning response. These are explicit simulator assumptions for software testing, not empirical estimates, and must be calibrated or replaced using real pilot data before making claims about learner mastery.
