# Health Analytics: Clasificación de Lesiones Cutáneas mediante Visión Artificial 🩺

Este proyecto desarrolla un sistema de soporte al diagnóstico médico orientado a la detección y clasificación de patologías dermatológicas, utilizando el dataset **HAM10000** y técnicas avanzadas de procesamiento de imagen.

## 🎯 Objetivos del Proyecto
* **Segmentación de Imagen:** Procesamiento de imágenes médicas para el aislamiento de lesiones cutáneas.
* **Extracción de Características:** Implementación de la regla clínica **ABCD** (Asimetría, Borde, Color y Diámetro) mediante visión artificial.
* **Modelado Predictivo:** Comparativa de algoritmos de clasificación (Random Forest, SVM, K-NN) para la detección de patologías como el Melanoma y el Carcinoma.

## 🛠️ Metodología Técnica
1. **Preprocesamiento:** Limpieza de ruido en imágenes y normalización de datos morfológicos.
2. **Análisis Estadístico:** Evaluación de modelos basada en el rigor clínico, priorizando métricas de **Recall** y **AUC-ROC** para minimizar falsos negativos.
3. **Validación:** Uso de matrices de confusión para evaluar la precisión del diagnóstico en distintas clases de lesiones.

## 💻 Tecnologías Utilizadas
* **Lenguaje:** Python.
* **Librerías:** Scikit-learn, Pandas, OpenCV, Matplotlib.
* **Dataset:** MNIST: HAM10000.

---
*Proyecto realizado como parte del Grado en Business Data Analytics - Mondragon Unibertsitatea.*
