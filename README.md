# 🧬 Proyect Skin Cancer: Detección de Cáncer de Piel con Inteligencia Artificial

Este repositorio contiene un sistema de visión por computadora diseñado para la detección y clasificación de lesiones en la piel (cáncer de piel) utilizando técnicas avanzadas de **Deep Learning**. 

El proyecto aborda desafíos médicos críticos como el desbalance de datos mediante técnicas de aumento de imágenes para entrenar un modelo robusto y preciso.

## 🚀 Características
* **Aumento de Datos Especializado**: Procesamiento y generación de imágenes sintéticas para balancear las clases de lesiones cutáneas (melanoma, carcinoma, etc.).
* **Clasificación Automatizada**: Análisis automatizado de imágenes dermatológicas para asistir en el pre-diagnóstico clínico.
* **Pipeline de End-to-End**: Desde la preparación de datos crudos hasta la evaluación de métricas de rendimiento del modelo.

## 🛠️ Tecnologías Utilizadas
* **Lenguaje**: Python 3
* **Entornos**: Google Colab / Jupyter Notebook
* **Frameworks de ML/DL**: TensorFlow / Keras o PyTorch
* **Procesamiento de Imágenes**: OpenCV, Albumentations / Pillow
* **Análisis de Datos**: Pandas, NumPy, Matplotlib, Scikit-learn

## 📦 Estructura del Repositorio
El proyecto se divide en dos cuadernos principales que deben ejecutarse secuencialmente:

1. **`DATA_AUGMENTATION_SKIN_CANCER.ipynb`**: Cuaderno dedicado al procesamiento de imágenes, normalización, balanceo de clases y aplicación de transformaciones (rotación, zoom, volteo) para robustecer el dataset.
2. **`Deteccion_skinCancer.ipynb`**: Cuaderno de entrenamiento e inferencia, donde se construye la arquitectura de la red neuronal convolucional (CNN), se evalúan las métricas y se generan las predicciones.

## 💻 Instalación y Configuración

Si deseas ejecutar el pipeline de entrenamiento de forma local, sigue estos pasos:

1. **Clona el repositorio:**
   ```bash
   git clone https://github.com
   cd Proyect_skin_cancer
   ```

2. **Instala las librerías necesarias:**
   ```bash
   pip install tensorflow opencv-python matplotlib pandas numpy sklearn
   ```

3. **Ejecución**: Abre los cuadernos en tu entorno local o súbelos directamente a Google Colab.

## 📄 Licencia
Este proyecto está bajo la Licencia MIT. Consulta el archivo `LICENSE` para más detalles.

## ✒️ Autor
* **Henrixfs** - *Desarrollo Inicial* - [GitHub Profile](https://github.com)

