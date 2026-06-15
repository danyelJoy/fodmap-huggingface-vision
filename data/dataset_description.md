# Dataset Description

## Dataset Name

FoodMaps Dataset – Clasificación de Alimentos según Contenido FODMAP

## Descripción General

Este conjunto de datos fue desarrollado para apoyar la identificación automática de alimentos clasificados según su contenido FODMAP mediante técnicas de Visión por Computadora.

El objetivo consiste en entrenar modelos de aprendizaje profundo capaces de distinguir entre alimentos con contenido Alto FODMAP y Bajo FODMAP utilizando imágenes como entrada.

La problemática está orientada al ámbito de la nutrición y salud digestiva, particularmente para personas que siguen dietas bajas en FODMAP como parte del tratamiento del Síndrome de Intestino Irritable (SII).

---

## Origen del Dataset

Las imágenes fueron recopiladas desde diversas fuentes públicas disponibles en Internet.

Posteriormente se realizó un proceso de:

* Validación manual.
* Limpieza de imágenes duplicadas.
* Conversión de formatos incompatibles.
* Homogeneización de categorías.
* Etiquetado supervisado.

Las clases fueron definidas utilizando información nutricional respaldada por referencias especializadas relacionadas con la dieta FODMAP.

---

## Estructura del Dataset

El dataset está organizado siguiendo el formato ImageFolder utilizado por Hugging Face y PyTorch.

```text
Fodmaps_split/
│
├── train/
│   ├── Alto/
│   └── Bajo/
│
├── validation/
│   ├── Alto/
│   └── Bajo/
│
└── test/
    ├── Alto/
    └── Bajo/
```

---

## Descripción de las Clases

### Alto

Imágenes de alimentos clasificados como altos en FODMAP.

Ejemplos:

* Ajo
* Cebolla
* Trigo
* Manzana
* Mango

### Bajo

Imágenes de alimentos clasificados como bajos en FODMAP.

Ejemplos:

* Fresa
* Naranja
* Zanahoria
* Espinaca
* Pepino

---

## Distribución del Dataset

| Conjunto   | Número de Imágenes |
| ---------- | -----------------: |
| Train      |               6057 |
| Validation |               1297 |
| Test       |               1300 |

---

## Preprocesamiento Aplicado

Antes del entrenamiento se realizaron las siguientes actividades:

1. Redimensionamiento de imágenes a 224 × 224 píxeles.
2. Conversión a formato RGB.
3. Normalización automática mediante los procesadores de imagen de Hugging Face.
4. División estructurada en conjuntos de entrenamiento, validación y prueba.
5. Validación de formatos compatibles.

---

## Uso en el Proyecto

El dataset fue utilizado para comparar modelos preentrenados de Visión por Computadora disponibles en el ecosistema Hugging Face:

* ViT Base
* DeiT Base
* ConvNeXT Tiny

Las métricas evaluadas fueron:

* Accuracy
* Precision
* Recall
* F1-Score
* Latencia promedio

---

## Limitaciones

Aunque el dataset presenta una cantidad adecuada de imágenes para experimentación académica, existen factores que pueden afectar el desempeño de los modelos:

* Diferencias de iluminación.
* Distintos ángulos de captura.
* Variaciones en preparación culinaria.
* Similitud visual entre ciertos alimentos.

Estas limitaciones representan oportunidades para futuras mejoras mediante la ampliación y diversificación del conjunto de datos.
