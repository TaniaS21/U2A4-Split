# Splits de un Dataset para Modelos de Inteligencia Artificial

##  Descripción
Este proyecto demuestra el proceso de partición de un dataset en subconjuntos de entrenamiento y prueba (train/test), una etapa fundamental en el desarrollo de modelos de inteligencia artificial. La división permite evaluar el desempeño del modelo y asegurar su capacidad de generalización.

##  Dataset Utilizado
- **Nombre:** Iris Dataset
- **Descripción:** Contiene mediciones de flores de iris para clasificar tres especies: Setosa, Versicolor y Virginica.
- **Número de muestras:** 150
- **Número de características:** 4 variables predictoras y 1 variable objetivo.
- **Fuente original:** UCI Machine Learning Repository
- **Enlace:** https://archive.ics.uci.edu/ml/datasets/iris

##  Configuración de los Splits
- **Proporción:** 80% entrenamiento / 20% prueba
- **Semilla utilizada:** 42
- **Criterio de división:** División estratificada para mantener la proporción de las clases en ambos subconjuntos.
- **Herramientas:** Python, Pandas y Scikit-learn.

##  Estructura del Repositorio