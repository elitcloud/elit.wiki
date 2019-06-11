# Experiments

## POS

### First Epoch Performance on Our Data

| Config   | Accuracy |
| ----------------------- | ----- |
| OurFastText+Flair+CRF   | 97.02 |
| GluonFastText+Flair+CRF | 97.14 |
| GluonFastText+Flair | 93.23 |
| GluonFastText+CRF       | 95.01 |
| GluonFastText           | 91.22 |

### Final Performance on Our Data

| Config                  | Accuracy | Speed |
| ----------------------- | -------- | ----------------------- |
| GluonFastText+Flair+CRF |  97.83   | 28 sent/s |
| GluonFastText+Flair     | -    |  |
| GluonFastText+CRF       | -    |  |
| GluonFastText (argmax) | 96.97    | 86 sent/s |
| GluonFastText (viterbi) | 96.01    | 18 sent/s |

