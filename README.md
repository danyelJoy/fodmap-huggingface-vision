# FODMAP Food Classification using Hugging Face Vision Models

## Descripción general del proyecto

Este proyecto presenta una evaluación comparativa de modelos de visión artificial preentrenados del ecosistema Hugging Face para la clasificación automática de alimentos según su contenido de FODMAP.

El objetivo es identificar el modelo que ofrece el mejor equilibrio entre rendimiento predictivo y eficiencia computacional para tareas de clasificación de imágenes relacionadas con el apoyo a la toma de decisiones nutricionales.

--

## Planteamiento del problema

Las personas que siguen una dieta baja en FODMAP a menudo tienen dificultades para identificar si un alimento pertenece a la categoría de alto o bajo contenido en FODMAP.

Este proyecto explora el uso de técnicas de aprendizaje profundo y aprendizaje por transferencia para automatizar este proceso de clasificación utilizando imágenes de alimentos.
---

## Planteamiento del problema

Las personas que siguen una dieta baja en FODMAP a menudo tienen dificultades para identificar si un alimento pertenece a la categoría de alto o bajo contenido en FODMAP.

Este proyecto explora el uso de técnicas de aprendizaje profundo y aprendizaje por transferencia para automatizar este proceso de clasificación mediante imágenes de alimentos.

---

## Dataset

El conjunto de datos contiene imágenes categorizadas en dos clases:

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

Se seleccionaron y evaluaron los siguientes modelos preentrenados:

| Model         | Hugging Face Identifier        |
| ------------- | ------------------------------ |
| ViT Base      | google/vit-base-patch16-224    |
| DeiT Base     | facebook/deit-base-patch16-224 |
| ConvNeXT Tiny | facebook/convnext-tiny-224     |

---

## Métricas de evaluación

Se utilizaron las siguientes métricas:

* Accuracy
* Precision
* Recall
* F1-Score
* Inference Latency

---

## Resultados experimentales

| Model         | Accuracy | Precision | Recall | F1-Score | Latency (ms) |
| ------------- | -------: | --------: | -----: | -------: | -----------: |
| ViT Base      |    0.635 |     0.637 |  0.635 |    0.635 |        40.56 |
| ConvNeXT Tiny |    0.610 |     0.627 |  0.610 |    0.604 |      1140.96 |
| DeiT Base     |    0.575 |     0.583 |  0.575 |    0.573 |        40.37 |

---

## Modelo recomendado

### ViT Base

Model:

```text
google/vit-base-patch16-224
```

### Justificación de la selección

ViT Base alcanzado:

* Highest Accuracy
* Highest Precision
* Highest Recall
* Highest F1-Score
* Competitive inference latency

Estos resultados indican el mejor equilibrio entre rendimiento predictivo y eficiencia operativa.
---

## Estructura del repositorio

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

## Entorno de ejecución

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

## Ejecución del proyecto

1. Descargue el conjunto de datos.

2. Abra el cuaderno:

* notebooks/FODMAP_HuggingFace_Vision_Comparison.ipynb
3. Ejecute todas las celdas del cuaderno.

4. Revise las métricas generadas y las tablas de comparación.

5. Exporte los resultados a CSV.

--

## Conclusiones

Este estudio demuestra la aplicabilidad de los modelos de visión artificial Hugging Face a tareas de clasificación de alimentos.

Entre las arquitecturas evaluadas, ViT Base logró el mejor rendimiento general, ofreciendo el equilibrio más favorable entre precisión de clasificación y velocidad de inferencia.

Los resultados sugieren que Vision Transformers es una alternativa prometedora para futuras aplicaciones de clasificación de imágenes relacionadas con la asistencia nutricional y la salud.