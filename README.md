# SMS membership inference

Can we tell whether an SMS was used to train a spam filter? We attack a small spam filter with several membership inference attacks, then test how well regularisation and differential privacy (DP) protect it.

Project for the course *Privacy-Preserving NLP*, Université Paris Cité, December 2026.

**Authors:** Sara Graça and Tori Baral

## What we did

- **Attacks:** loss threshold, shadow models, LiRA and a label-only attack
- **Exposed messages:** which SMS are the easiest to identify, and why
- **Defences:** L2 regularisation and DP training at several values of ε
- **Neural target:** the same attacks on a small neural network

## Main results

| Filter | Test accuracy | Spam detected | LiRA max advantage |
|---|---|---|---|
| No defence | 0.971 | 79% | 0.267 |
| Regularisation (C = 10) | 0.955 | 65% | 0.375 |
| DP (ε = 4) | 0.894 | 18% | 0.044 |
| DP (ε = 10, tuned) | 0.932 | 51% | 0.066 |

*LiRA with 32 shadow models, mean over 10 random splits. An advantage of 0 is guessing, 1 is a perfect attack.*

"Tuned" means that we chose a better learning rate for the DP training (30 instead of 10), using only the attacker's data. The other DP model uses 10.

- LiRA finds 7.6% of the training messages at a 0.1% false-positive rate (64 shadow models), against 0.3% for the loss threshold.
- The most exposed messages are unusual spam that the filter has to memorise.
- The neural network has the same accuracy as the logistic regression but leaks much more.

## Files

- `sms-membership-inference.ipynb`: all the code and results
- `data/sms/SMSSpamCollection`: the dataset
- `results/`: saved results (CSV) and figures (PDF)

## How to run

With [pixi](https://pixi.sh) (set up for Windows):

```
pixi install
pixi run jupyter lab
```

Then open the notebook and run all the cells. It loads the saved results from `results/`, so it only takes a few minutes. To recompute an experiment, delete its CSV file first. The neural network (`mlp_seeds.csv`) takes about 2 hours.

If the dataset is not found, the notebook runs on synthetic messages and prints a `SMOKE_TEST` warning. Those numbers are meaningless.

## Data

SMS Spam Collection (Almeida, Gómez Hidalgo and Yamakami, 2011), from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/228/sms+spam+collection), licence CC BY 4.0. The messages are real, so please treat them with care.

## References

- Yeom et al. (2018). Privacy risk in machine learning: analyzing the connection to overfitting. *IEEE CSF*.
- Shokri et al. (2017). Membership inference attacks against machine learning models. *IEEE S&P*.
- Carlini et al. (2022). Membership inference attacks from first principles. *IEEE S&P*.
- Almeida et al. (2011). Contributions to the study of SMS spam filtering: new collection and results. *ACM DocEng*.