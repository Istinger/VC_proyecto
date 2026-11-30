# 🔬 Proyecto Visión por Computador — Preprocesamiento y Análisis de Imágenes de Glóbulos Blancos

![Python](https://img.shields.io/badge/Python-3.9+-14354C?style=for-the-badge&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-777BB4?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

---

## 📌 Descripción General

Este repositorio contiene el desarrollo del proyecto de **Visión por Computador (Parcial 1)** de la **Universidad Politécnica Salesiana**. El objetivo principal es aplicar técnicas fundamentales de preprocesamiento y manipulación de imágenes digitales utilizando **Python** y **OpenCV**, implementando algoritmos propios desde cero (NumPy puro) y comparándolos con funciones optimizadas de librerías estándar.

El proyecto se centra en la **binarización y modificación de contraste** de imágenes médicas de glóbulos blancos (leucocitos), abarcando desde la conversión a escala de grises hasta la ecualización de histogramas y segmentación por umbralización.

---

## 🎯 Objetivos

### Objetivo General

Aplicar técnicas fundamentales de preprocesamiento y manipulación de imágenes digitales utilizando Python y OpenCV, implementando tanto algoritmos propios desde cero como funciones optimizadas de bibliotecas estándar, evaluando su impacto en un conjunto de datos real.

### Objetivos Específicos

- Implementar funciones propias para conversión a escala de grises y comparar su precisión y tiempo de ejecución con `cv2.cvtColor`.
- Analizar el contraste de las imágenes mediante histogramas y aplicar al menos dos algoritmos de mejora de contraste (propios y de OpenCV).
- Evaluar el efecto de la ecualización de histograma global (`cv2.equalizeHist`) y adaptativa (`CLAHE`) en las imágenes del dataset.
- Comparar la binarización manual (umbral simple) con el método automático de Otsu (`cv2.THRESH_OTSU`).
- Documentar los resultados visuales y numéricos para cada reto, destacando ventajas y limitaciones.

---

## 📊 Dataset

- **Nombre:** [Blood Cell Images – Paul Mooney (Kaggle)](https://www.kaggle.com/datasets/paultimothymooney/blood-cells)
- **Carpeta utilizada:** `dataset2-master/dataset2-master/images/TEST_SIMPLE/`
- **Descripción:** Imágenes de microscopía óptica en las que aparece un glóbulo blanco (leucocito) rodeado de glóbulos rojos. Clasificadas en 4 subtipos:

| Clase | Descripción breve |
|---|---|
| EOSINOPHIL | Núcleo bilobulado, gránulos rojizos/anaranjados |
| LYMPHOCYTE | Pequeño, núcleo redondo que ocupa casi toda la célula |
| MONOCYTE | Grande, núcleo en forma de riñón |
| NEUTROPHIL | Núcleo multilobulado (3–5 lóbulos) |

- **Cardinalidad del subconjunto analizado (`TEST_SIMPLE`):**
  - Total de imágenes analizadas en el notebook de contraste: **71**
  - `NEUTROPHIL`: 48
  - `EOSINOPHIL`: 13
  - `LYMPHOCYTE`: 6
  - `MONOCYTE`: 4

---

## 📂 Estructura del Repositorio

El proyecto está organizado de la siguiente manera, con los notebooks correspondientes a cada reto y las ramas de desarrollo para la colaboración del equipo:

```text
VC_proyecto/
├── dataset2-master/
│   └── dataset2-master/
│       └── images/
│           └── TEST_SIMPLE/
│               ├── EOSINOPHIL/
│               ├── LYMPHOCYTE/
│               ├── MONOCYTE/
│               └── NEUTROPHIL/
├── .gitignore
├── ProyectoVC.ipynb              # Notebook de investigación/análisis inicial del dataset
├── Reto02_ajusteContraste.ipynb  # Implementación de algoritmos propios de contraste (miStreching, miSlicing)
├── Reto03_Ecualizacion.ipynb     # Ecualización global y adaptativa (CLAHE)
├── Reto04_Binarizacion.ipynb     # Binarización manual y automática (Otsu)
├── README.md
└── requirements.txt
```

> **Nota de desarrollo:** El **Reto 1 (Conversión a escala de grises)** fue desarrollado en una rama independiente llamada `D_Conversion_gris` por uno de los integrantes del equipo, manteniendo la rama `main` enfocada en los retos 2, 3 y 4.

---

## 🚀 Retos Implementados

A continuación se describe la implementación de cada reto dentro de los notebooks:

### Challenge 1: Conversión a Escala de Grises (Rama `D_Conversion_gris`)
- **Implementación propia:** Función en Python usando operaciones matriciales de NumPy con la fórmula estándar ponderada: \(Y = 0.299R + 0.587G + 0.114B\).
- **Comparación:** Conversión con `cv2.cvtColor(img, cv2.COLOR_RGB2GRAY)`.
- **Análisis:** Diferencia numérica absoluta promedio (error) entre ambas matrices y medición del tiempo de cálculo para verificar precisión y rendimiento.

### Challenge 2: Ajuste del Contraste (`Reto02_ajusteContraste.ipynb`)
- **Algoritmos implementados:**
  1. **`miStreching(P, a, b, alfa, beta, gamma)`**: Transformación lineal continua a tramos mediante LUT (`[0, a]`, `(a, b]`, `(b, 255]`) con ganancias \(\alpha\), \(\beta\) y \(\gamma\) para expandir o comprimir rangos tonales.
  2. **`miSlicing(P, a, b, L, opcion)`**: Rebanado de intensidades mediante LUT para resaltar el intervalo `[a, b]` al nivel `L`, permitiendo eliminar (`opcion = 0`) o conservar (`opcion = 1`) el resto de intensidades.
- **Experimentación:** Selección de 10 imágenes subexpuestas, 10 sobreexpuestas y 10 con poco contraste a partir de métricas calculadas (`brillo_medio`, `contraste_std`, `rango_p95_p5`).
- **Análisis:** Comparación de histogramas originales vs. procesados y evaluación visual del contraste mejorado.

### Challenge 3: Ecualización (`Reto03_Ecualizacion.ipynb`)
- **Implementación:** Uso de `cv2.equalizeHist` sobre las imágenes en escala de grises.
- **Avanzado (opcional):** Aplicación de CLAHE para ecualización adaptativa local.
- **Análisis:** Discusión sobre el efecto de la ecualización en zonas oscuras/sobreexpuestas y en las distintas clases del dataset.

### Challenge 4: Binarización (`Reto04_Binarizacion.ipynb`)
- **Implementación:**
  - Umbral binario simple (`cv2.threshold`) con valor de corte seleccionado manualmente a partir del análisis del histograma.
  - Método de Otsu (`cv2.THRESH_OTSU`) para encontrar el umbral óptimo de manera automática.
- **Análisis:** Comparación visual entre umbral manual y Otsu, destacando cuál conserva mejor los contornos de las clases elegidas.

---

## ⚙️ Requisitos y Ejecución

### Entorno de Desarrollo
- Python 3.9+
- Jupyter Notebook o Google Colab

### Instalación de Dependencias
Para ejecutar los notebooks, instala las librerías necesarias usando el archivo `requirements.txt`:

```bash
pip install -r requirements.txt
```

*(Si prefieres instalar manualmente, las librerías principales son: `opencv-python`, `numpy`, `matplotlib`, `pandas`)*.

### Ejecución
1. Clona el repositorio.
2. Asegúrate de tener la carpeta del dataset en la ruta correcta (`dataset2-master/dataset2-master/images/TEST_SIMPLE/`).
3. Abre los notebooks en Jupyter o súbelos a Google Colab y ejecuta las celdas en orden.

---

## 🔬 Conclusiones Principales

- La implementación propia de la conversión a escala de grises demuestra que es posible replicar con alta precisión el comportamiento de `cv2.cvtColor`, con diferencias numéricas mínimas y tiempos de ejecución comparables.
- Los algoritmos de **streching** y **slicing** permiten un control fino sobre el contraste, siendo útiles para resaltar regiones específicas del histograma en imágenes médicas.
- La **ecualización de histograma** mejora el contraste global, pero puede amplificar el ruido en imágenes con distribuciones de intensidad muy concentradas; el uso de **CLAHE** mitiga este efecto.
- La **binarización de Otsu** ofrece un umbral óptimo automático que, en la mayoría de los casos, preserva mejor los contornos celulares que un umbral manual seleccionado de forma empírica.
- El análisis cuantitativo (error promedio, tiempos de ejecución, métricas de histograma) complementa la evaluación visual y permite conclusiones más robustas.

---

## 👨‍💻 Autores

- **Alan España**
- **Marco Espinosa**
- **Dilan Delgado**
- **Carlos Pilatuña**
- **Patricio Proaño**


Proyecto desarrollado para la asignatura de **Visión por Computador**  
**Universidad Politécnica Salesiana**  
Quito, Ecuador

---

## 📜 Licencia

Este proyecto fue desarrollado con fines académicos y de investigación. Todos los derechos pertenecen a sus respectivos autores.
