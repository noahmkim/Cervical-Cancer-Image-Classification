# Cervical Cancer Cytology Classification

CAIS++ (USC Center for AI in Society) Fall 2026 final project, presented at ShowCAIS++ (poster and talk).

Classifying Pap-smear cell images into five Bethesda classes (NILM, ASCUS, LSIL, HSIL, SCC), comparing an ImageNet-pretrained ResNet50 against two pathology foundation models, Virchow2 and UNI2-h.

## Key findings

- **The public dataset leaks across slides.** A random split puts images from the same slide in both train and test, which inflated Virchow2's macro-F1 from 0.56 to 0.82. All final results use a slide-grouped, class-stratified split.
- **Pathology pretraining helps.** Frozen Virchow2 and UNI2-h features beat frozen ImageNet ResNet50 features by about 13 macro-F1 points, with no training on our images.
- **Fewer dangerous errors.** The pathology models predicted cancer (SCC) as normal 0–1 times on the test set, compared with 12–13 times for ResNet50.
- Virchow2, UNI2-h, and fine-tuned ResNet50 ended up comparable (1–2 points apart, within noise for a single test set).

## Results (slide-grouped test set, n = 1,393)

| Model | Training | Accuracy | Macro-F1 | SCC predicted as NILM |
|---|---|---|---|---|
| Virchow2 | frozen + logistic regression | 0.600 | 0.563 | 0 |
| UNI2-h | frozen + logistic regression | 0.595 | 0.554 | 1 |
| ResNet50 (ImageNet) | fine-tuned, all layers | 0.570 | 0.543 | 12 |
| ResNet50 (ImageNet) | frozen + linear head | 0.472 | 0.431 | 13 |

Full write-up, confusion matrices, and UMAP plots: [`results/results.md`](results/results.md)

## Data and split

- 7,341 images from a public Kaggle dataset; 380 with conflicting labels removed, leaving 6,961.
- About 2,766 slide groups, built from file-name slide IDs plus perceptual-hash duplicate detection.
- Split 70/10/20 by slide group, stratified by class: 4,872 / 696 / 1,393 images ([`splits_slide_grouped.csv`](splits_slide_grouped.csv)).
- The images are not included in this repo. `starter.ipynb` downloads them from Kaggle with `kagglehub`.

## Files

| File | What it does |
|---|---|
| `starter.ipynb` | Shared team template: data download, PyTorch loaders, and common evaluation (accuracy, macro-F1, confusion matrix) |
| `resnet50_finetuned.ipynb` | Full fine-tuning of ResNet50 (AdamW, cosine LR, mixed precision, best epoch chosen on validation) |
| `resnet50.ipynb` | Frozen ResNet50 baseline (Jingyi Yu) |
| `splits_slide_grouped.csv` | Leakage-free split used for all final results |
| `splits.csv` | Original random split (kept to show the leakage effect) |
| `results/` | Result tables, confusion matrices, UMAP plots |

Virchow2 and UNI2-h are gated models on Hugging Face. You need to request access and log in with your own token; no weights or embeddings are stored here.

## Team

- **Noah Kim:** wrote the shared starter notebook, built the slide-grouped split (and found the leakage), ran the Virchow2/UNI2-h pipeline, fine-tuned ResNet50, made the confusion matrices and UMAP plots, and wrote the results.
- **Jingyi Yu:** built and evaluated the frozen ImageNet ResNet50 baseline (`resnet50.ipynb`, `results_resnet50.csv`).

Built with Python, PyTorch, torchvision, Hugging Face (timm), scikit-learn, pandas, NumPy, UMAP, and matplotlib on Kaggle and Colab GPU notebooks.
