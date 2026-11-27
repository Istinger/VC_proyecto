# Proyecto Visión por Computador — Subtipos de glóbulos blancos

## Introduccion del proyecto

El objetivo de este proyecto es **aplicar técnicas de preprocesamiento y manipulación de imágenes digitales usando Python y OpenCV**. Los algoritmos se implementan **desde cero** (NumPy puro) y se comparan con las **funciones optimizadas de bibliotecas estándar** (OpenCV). Así se evalúa su impacto, en resultado visual y en tiempo de ejecución, sobre un **conjunto de datos real** de imágenes médicas.

### Dataset

[Blood Cell Images – Paul Mooney (Kaggle)](https://www.kaggle.com/datasets/paultimothymooney/blood-cells), carpeta `dataset2-master`.
Son imágenes de microscopía óptica en las que aparece un glóbulo blanco (leucocito) rodeado de glóbulos rojos. Están clasificadas en 4 subtipos:

| Clase | Descripción breve |
|---|---|
| EOSINOPHIL | Núcleo bilobulado, gránulos rojizos/anaranjados |
| LYMPHOCYTE | Pequeño, núcleo redondo que ocupa casi toda la célula |
| MONOCYTE | Grande, núcleo en forma de riñón |
| NEUTROPHIL | Núcleo multilobulado (3–5 lóbulos) |
