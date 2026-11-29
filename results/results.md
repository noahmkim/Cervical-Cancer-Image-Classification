# Results

Classifying Pap smear images into 5 classes: NILM (normal), ASCUS, LSIL, HSIL (precancer), SCC (cancer).

## Final results (slide-grouped split)

Split: `splits_slide_grouped.csv`. No slide or duplicate image appears in more than one of train/val/test. Test n = 1393.

| Model | Training | Accuracy | Macro-F1 | SCC predicted as NILM |
|---|---|---|---|---|
| Virchow2 (pathology) | frozen + logistic regression | 0.600 | 0.563 | 0 |
| UNI2-h (pathology) | frozen + logistic regression | 0.595 | 0.554 | 1 |
| ResNet50 (ImageNet) | fine-tuned, all layers | 0.570 | 0.543 | 12 |
| ResNet50 (ImageNet) | frozen + linear head, 5 epochs | 0.472 | 0.431 | 13 |

The pathology models, with no training on our images, match or beat a fully fine-tuned ImageNet CNN and almost never call cancer normal. Differences of 2-3 points are within noise for a single test set.

Fine-tuned ResNet50: AdamW, lr 1e-4 with cosine decay, 12 epochs, best epoch (7) chosen on val. Frozen ResNet50: see `resnet50.ipynb` (confusion matrix inside).

### Pathology models
![Confusion matrices, Virchow2 and UNI2-h](cm_slide_grouped.png)

### Fine-tuned ResNet50
![Confusion matrix, fine-tuned ResNet50](cm_resnet50_finetuned.png)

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
