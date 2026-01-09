# Algorithmic Efficiency Study: Ridge Regression vs. Random Forest 🧪

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Scikit-Learn](https://img.shields.io/badge/Library-Scikit--Learn-orange.svg)
![Academic](https://img.shields.io/badge/Project-M.Sc._Thesis_Research-red)

## 📌 Introducción
Este repositorio contiene la fase experimental de mi investigación en Maestría en Ciencias, donde comparo el rendimiento de un modelo lineal regularizado (**Ridge**) frente a un modelo de ensamble basado en árboles (**Random Forest**). 

El objetivo es determinar la robustez de ambos algoritmos ante datasets sintéticos con diferentes niveles de ruido y colinealidad.

## 🔬 Metodología Científica
El estudio se divide en dos fases críticas (M1 y M2):
1. **M1 (Baseline):** Entrenamiento con todas las características originales sin procesar.
2. **M2 (Feature Engineering):** Aplicación de ingeniería de características para evaluar la capacidad de los modelos de capturar relaciones no lineales y reducir el sobreajuste (overfitting).

## 📊 Comparación de Modelos
* **Ridge Regression:** Utilizado para manejar la multicolinealidad mediante la regularización L2.
* **Random Forest:** Utilizado para capturar interacciones complejas y evaluar la importancia de las variables (Feature Importance).

### Visualización de Resultados
 
![M2: Comparación de Rendimiento con Ingeniería de Características (R2)](m2_cv_r2_comparacion.png)

![Jerarquia de Importancia de Variables](jerarquia_importancia_M3.png)

![Mapa de Calor de Variables (Alta Multicolinealeidad).](mapa_calor_correlacion.png) 
---

## 🚀 Principales Hallazgos
* **Capacidad de Generalización:** Se analizó cómo la penalización en Ridge estabiliza los coeficientes frente al ruido.
* **Ingeniería de Características:** La mejora en métricas (MSE, R²) tras la fase M2 demostró la importancia del preprocesamiento en modelos científicos.

## 🛠️ Requisitos
Para replicar este experimento:
```bash
pip install -r requirements.txt
