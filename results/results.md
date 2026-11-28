# Foundation model results

Frozen Virchow2 / UNI2-h embeddings + logistic regression (regularization tuned on val).

## Final results (slide-grouped split)

Split: `splits_slide_grouped.csv`. No slide or duplicate image appears in more than one of train/val/test. Test n = 1393.

| Model | Accuracy | Macro-F1 |
|---|---|---|
| Virchow2 | 0.600 | 0.563 |
| UNI2-h | 0.595 | 0.554 |

![Confusion matrices, slide-grouped test](cm_slide_grouped.png)

## Why not the random split?

The original random split (`splits.csv`) put photos of the same slide in both train and test, so the model could recognize slides instead of cells. Scores on it were inflated:

| Model | Random split (macro-F1) | Slide-grouped split (macro-F1) |
|---|---|---|
| Virchow2 | 0.816 | 0.563 |
| UNI2-h | 0.803 | 0.554 |

Old (inflated) confusion matrices: [Virchow2](1795822843588___results___14_1.png), [UNI2-h](1795822843588___results___14_3.png).

## UMAP of embeddings

Each dot is one image, colored by true class (no train/test split involved). Tight islands are likely single slides, which is why the random split was too optimistic.

![UMAP of Virchow2 and UNI2-h embeddings](umap_embeddings.png)
