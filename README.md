# Project 12 — Membership inference attacks on a text classifier, and defences (SMS Spam Collection)

*Privacy-Preserving NLP · Université Paris Cité · project in pairs · ≈ 10 hours*

**Links to the course.** Session 3 (membership inference, DP-SGD as a defence, what ε means empirically); Session 1 (inference risks).

**Compute.** CPU.

**Notebook.** `P12-sms-membership-inference.ipynb` (baseline + tasks + report questions).

## Context

Membership inference asks whether a given record was used to train a model. It is the basic test of training-data leakage, the empirical counterpart of the DP guarantee, and the building block of extraction and unlearning audits. The state of the art moved from global thresholds and shadow models to per-example calibrated attacks (LiRA), and from AUC to the true-positive rate at very low false-positive rates.

## Research question

How much membership information does an overfitted spam filter leak, which attack measures it best, and what do regularisation and DP cost to remove it?

## Dataset

**SMS Spam Collection** (Almeida & Gómez Hidalgo, 2011), UCI ML Repository: 5,574 English SMS labelled ham/spam. Link: <https://archive.ics.uci.edu/dataset/228/sms+spam+collection>. Licence: CC BY 4.0.

Put the files under `data/` next to the notebook, or set the environment variable `PRIVNLP_DATA` to your data folder. If the files are missing, the notebook runs on a small synthetic stand-in with the same schema (`SMOKE_TEST = True`), which only shows that the code runs. All reported results must come from the real data.

## What the baseline does

Disjoint pools for target members, target non-members and the attacker's shadow data. A weakly regularised TF-IDF logistic-regression target. A loss-threshold attack (Yeom et al.) and a shadow-model attack (Shokri et al.) with a gradient-boosting attack model. Metrics: AUC, TPR at 1 % and 0.1 % FPR, and maximum advantage. A first defence: L2 regularisation.

## Your tasks

- **Core:** a LiRA-style per-example calibrated attack with many shadow models.
- **Core:** which messages are most exposed and why.
- **Core:** DP training at several ε, compared with the theoretical bound on the advantage.
- **Improvement:** a label-only attack.
- **Improvement:** a neural target model.
- **Stretch:** canaries and the link with extraction (project 13).

Core tasks are required. Then choose at least one improvement task. The notebook gives a skeleton cell for each task and more detail on what is expected.

## Questions to answer in the report

1. Why is ROC AUC alone a misleading measure of membership-inference risk (Carlini et al. 2022)? Use your TPR@low-FPR numbers.
2. When is *membership* itself sensitive information? Give an example in NLP (think about the dataset a model was trained on).
3. Is the theoretical DP bound tight against your attacks? What does the gap mean?
4. Rank the defences you tested by privacy gain per point of accuracy lost. Which would you recommend for a spam filter trained on users' SMS?

## Suggested 10-hour plan

| Hours | Step |
|---|---|
| 1 | Download the data, run the baseline end to end on the real data, read the two main references |
| 4 | Core tasks (all of them) |
| 3 | One or two improvement tasks (stretch tasks only if time allows) |
| 2 | Report, figures, clean notebook, slides |

## Deliverables

1. The notebook executed on the real data, with your code for the tasks.
2. A report of at most 4 pages (PDF): problem, method, results (tables and figures), answers to the questions, limits, and who did what.
3. A 10-minute presentation (5–6 slides).

**Grading:** experimental correctness and rigour 40 %, analysis and privacy reasoning 40 %, clarity of report and code 20 %.

## Pitfalls and data ethics

Never let the attacker's data overlap with the target's training data. Average over several random splits before drawing conclusions from TPR at 0.1 % FPR: with about 1,400 members, it rests on very few examples.

## References

- R. Shokri, M. Stronati, C. Song, V. Shmatikov (2017). Membership inference attacks against machine learning models. *IEEE S&P*.
- S. Yeom, I. Giacomelli, M. Fredrikson, S. Jha (2018). Privacy risk in machine learning: analyzing the connection to overfitting. *CSF*.
- N. Carlini, S. Chien, M. Nasr, S. Song, A. Terzis, F. Tramèr (2022). Membership inference attacks from first principles. *IEEE S&P*.
- T. A. Almeida, J. M. Gómez Hidalgo, A. Yamakami (2011). Contributions to the study of SMS spam filtering. *DocEng*.
