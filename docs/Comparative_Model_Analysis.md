# Comparative Model Analysis

## Clasificación de Alimentos FODMAP mediante Modelos Preentrenados de Hugging Face

### 1. Descripción del Caso de Uso

La dieta FODMAP es utilizada como estrategia nutricional para reducir síntomas asociados con trastornos digestivos, particularmente el Síndrome de Intestino Irritable (SII). Sin embargo, identificar correctamente qué alimentos pertenecen a las categorías Alto FODMAP o Bajo FODMAP puede representar un desafío para los usuarios.

El presente proyecto propone una solución basada en Visión por Computadora utilizando modelos preentrenados del ecosistema Hugging Face para clasificar imágenes de alimentos en dichas categorías.

El objetivo es comparar distintas arquitecturas modernas de aprendizaje profundo y determinar cuál ofrece el mejor equilibrio entre precisión y eficiencia computacional.

---

## 2. Criterios de Selección de Modelos

Los modelos fueron seleccionados considerando los siguientes criterios:

* Disponibilidad dentro del ecosistema Hugging Face.
* Popularidad y adopción en aplicaciones de Visión por Computadora.
* Compatibilidad con clasificación de imágenes.
* Disponibilidad de pesos preentrenados.
* Balance entre precisión y costo computacional.

Los modelos evaluados fueron:

* ViT Base
* DeiT Base
* ConvNeXT Tiny

---

## 3. Descripción de los Modelos Evaluados

### ViT Base

Vision Transformer (ViT) es una arquitectura basada completamente en Transformers que adapta mecanismos originalmente diseñados para Procesamiento de Lenguaje Natural al análisis de imágenes.

### DeiT Base

Data-efficient Image Transformer (DeiT) es una variante optimizada de ViT que utiliza técnicas de destilación para reducir requerimientos computacionales y mejorar la eficiencia durante el entrenamiento.

### ConvNeXT Tiny

ConvNeXT es una arquitectura moderna basada en redes convolucionales profundas que incorpora mejoras inspiradas en Transformers manteniendo una estructura CNN.

---

## 4. Resultados Experimentales

| Modelo        | Accuracy | Precision | Recall | F1-Score | Latencia (ms) |
| ------------- | -------: | --------: | -----: | -------: | ------------: |
| ViT Base      |    0.635 |     0.637 |  0.635 |    0.635 |         40.56 |
| ConvNeXT Tiny |    0.610 |     0.627 |  0.610 |    0.604 |       1140.96 |
| DeiT Base     |    0.575 |     0.583 |  0.575 |    0.573 |         40.37 |

---

## 5. Análisis Comparativo

Los resultados muestran que ViT Base obtuvo el mejor desempeño global en todas las métricas de clasificación evaluadas.

ConvNeXT Tiny logró resultados competitivos en precisión; sin embargo, presentó una latencia significativamente superior a las demás arquitecturas. Este comportamiento puede limitar su adopción en aplicaciones donde la velocidad de respuesta sea un factor crítico.

Por su parte, DeiT Base mostró tiempos de inferencia comparables a ViT Base, aunque con una reducción observable en accuracy, recall y F1-score.

La comparación evidencia que una mejora en eficiencia computacional no necesariamente implica una mejora en precisión predictiva, lo que resalta la importancia de evaluar múltiples dimensiones antes de seleccionar un modelo para producción.

---

## 6. Trade-offs entre Precisión y Eficiencia

El principal trade-off identificado se relaciona con el balance entre desempeño predictivo y tiempo de respuesta.

ViT Base obtuvo simultáneamente la mayor precisión y una latencia reducida, lo que lo posiciona como la alternativa más equilibrada.

ConvNeXT Tiny sacrificó velocidad para obtener un desempeño relativamente cercano a ViT Base, mientras que DeiT Base priorizó eficiencia computacional a costa de una disminución en la capacidad de clasificación.

Desde una perspectiva operativa, los resultados sugieren que ViT Base proporciona la mejor relación beneficio-costo para este caso de uso.

---

## 7. Riesgos y Limitaciones

Durante el desarrollo del proyecto se identificaron las siguientes limitaciones:

* Variabilidad en iluminación y calidad de las imágenes.
* Diferencias en presentación y preparación de alimentos.
* Posible similitud visual entre alimentos pertenecientes a distintas categorías.
* Limitaciones derivadas del tamaño y diversidad del dataset.

Asimismo, los experimentos fueron realizados utilizando una muestra controlada del conjunto de datos debido a restricciones computacionales asociadas al entorno de ejecución.

---

## 8. Modelo Recomendado

### Modelo Seleccionado

ViT Base

### Identificador Hugging Face

google/vit-base-patch16-224

### Justificación

ViT Base obtuvo el mejor desempeño general en Accuracy, Precision, Recall y F1-Score, manteniendo además una latencia competitiva.

Su capacidad para combinar precisión predictiva y eficiencia operativa lo convierte en la alternativa más adecuada para una solución de clasificación automática de alimentos FODMAP.

---

## 9. Conclusiones

La evaluación comparativa permitió identificar diferencias relevantes entre tres arquitecturas modernas de Visión por Computadora disponibles en Hugging Face.

Los resultados muestran que ViT Base representa la mejor opción para este proyecto, al ofrecer el mejor balance entre precisión y velocidad de inferencia.

Finalmente, se concluye que los modelos basados en Transformers constituyen una alternativa viable para apoyar procesos de clasificación nutricional automatizada y pueden servir como base para futuras aplicaciones orientadas a la salud digital.
