# FODMAP Food Classification using Hugging Face Vision Models

## Project Overview

This project presents a comparative evaluation of pre-trained computer vision models from the Hugging Face ecosystem for the automatic classification of foods according to their FODMAP content.

The objective is to identify the model that provides the best balance between predictive performance and computational efficiency for image classification tasks related to nutritional decision support.

---

## Problem Statement

Individuals following a low-FODMAP diet often face difficulties identifying whether a food belongs to the High FODMAP or Low FODMAP category.

This project explores the use of deep learning and transfer learning techniques to automate this classification process using images of food items.

---

## Dataset

The dataset contains images categorized into two classes:

* High FODMAP
* Low FODMAP

Dataset structure:

```text
Fodmaps_split/
│
├── train/
├── validation/
└── test/
```

Dataset statistics:

| Split      | Images |
| ---------- | -----: |
| Train      |   6057 |
| Validation |   1297 |
| Test       |   1300 |

Additional details can be found in:

```text
data/dataset_description.md
```

---

## Hugging Face Models Evaluated

The following pre-trained models were selected and evaluated:

| Model         | Hugging Face Identifier        |
| ------------- | ------------------------------ |
| ViT Base      | google/vit-base-patch16-224    |
| DeiT Base     | facebook/deit-base-patch16-224 |
| ConvNeXT Tiny | facebook/convnext-tiny-224     |

---

## Evaluation Metrics

The following metrics were used:

* Accuracy
* Precision
* Recall
* F1-Score
* Inference Latency

---

## Experimental Results

| Model         | Accuracy | Precision | Recall | F1-Score | Latency (ms) |
| ------------- | -------: | --------: | -----: | -------: | -----------: |
| ViT Base      |    0.635 |     0.637 |  0.635 |    0.635 |        40.56 |
| ConvNeXT Tiny |    0.610 |     0.627 |  0.610 |    0.604 |      1140.96 |
| DeiT Base     |    0.575 |     0.583 |  0.575 |    0.573 |        40.37 |

---

## Recommended Model

### ViT Base

Model:

```text
google/vit-base-patch16-224
```

### Selection Rationale

ViT Base achieved:

* Highest Accuracy
* Highest Precision
* Highest Recall
* Highest F1-Score
* Competitive inference latency

These results indicate the best balance between predictive performance and operational efficiency.

---

## Repository Structure

```text
fodmap-huggingface-vision/
│
├── README.md
├── requirements.txt
│
├── data/
│   └── dataset_description.md
│
├── notebooks/
│   └── FODMAP_HuggingFace_Vision_Comparison.ipynb
│
├── results/
│   └── resultados_comparacion_huggingface_vision.csv
│
├── docs/
│   └── Comparative_Model_Analysis.md
│
└── src/
```

---

## Execution Environment

* Kaggle Notebook
* GPU Tesla T4
* Python 3.12
* Hugging Face Transformers
* PyTorch

---

## Installation

```bash
pip install -r requirements.txt
```

---

## Running the Project

1. Download the dataset.
2. Open the notebook:

   * notebooks/FODMAP_HuggingFace_Vision_Comparison.ipynb
3. Execute all notebook cells.
4. Review generated metrics and comparison tables.
5. Export results to CSV.

---

## Conclusions

This study demonstrates the applicability of Hugging Face computer vision models to food classification tasks.

Among the evaluated architectures, ViT Base achieved the best overall performance, providing the most favorable trade-off between classification accuracy and inference speed.

The results suggest that Vision Transformers are a promising alternative for future nutritional assistance and health-related image classification applications.
