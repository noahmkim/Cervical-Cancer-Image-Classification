# Foundation model results

Frozen embeddings + logistic regression. Test set, n = 1366.

| Model | Accuracy | Macro-F1 |
|---|---|---|
| Virchow2 | 0.822 | 0.816 |
| UNI2-h | 0.816 | 0.803 |

## Virchow2
![Virchow2 confusion matrix](1795822843588___results___14_1.png)

## UNI2-h
![UNI2-h confusion matrix](1795822843588___results___14_3.png)

## Leakage check: hold out whole slides

The random split put crops of the same slide in both train and test. Re-tested with each slide kept entirely in train or test (test n = 1416). Slide IDs inferred from file names.

| Model | Random split (macro-F1) | Slide-grouped split (macro-F1) |
|---|---|---|
| Virchow2 | 0.816 | 0.564 |
| UNI2-h | 0.803 | 0.576 |

The slide-grouped numbers are the realistic estimate. Full numbers: `results_slide_grouped.csv`.

## UMAP of embeddings
Each dot is one image, colored by true class. Tight islands are likely single slides, which is why the random split was too optimistic.

![UMAP of Virchow2 and UNI2-h embeddings](umap_embeddings.png)
