# Welcome to the C-GitGitHubENAFY wiki!
# 👋 Bienvenido a la Wiki del Proyecto

Este espacio contiene la documentación completa del proyecto desarrollado por **Jhon Freddy Tavera Blandón**, estudiante de Ingeniería en Informática con enfoque en Ciencia de Datos, Machine Learning y Análisis de Datos.

## 📚 Contenido de la Wiki

- [Estructura del Proyecto](Estructura-del-Proyecto)
- [Descripción del Dataset](Dataset)
- [Análisis Exploratorio](Analisis-Exploratorio)
- [Modelado y Machine Learning](Modelado)
- [Despliegue y Producción](Produccion)
- [Guía de Contribución](Contribuciones)

# 📁 Estructura del Proyecto

Explicación de carpetas y archivos importantes:
/proyecto_nuevo ├── data/ # Datasets crudos y procesados ​​├── notebooks/ # Jupyter Notebooks de análisis y entrenamiento ├── models/ # Modelos entrenados (formato .pkl o .h5) ├── src/ # Scripts de Python ├── README.md # Descripción principal del proyecto ├── requisitos.txt # Librerías necesarias


## 🔄 Flujo de trabajo

1. Ingesta y limpieza de datos
2. Análisis exploratorio
3. Ingeniería de características
4. Entrenamiento y validación de modelos
5. Visualización y despliegue

# 📊 Descripción del Dataset

**Nombre del dataset**: `estudiantes.csv`  
**Fuente**: Recolectado como parte del curso de Análisis de Datos

## 🧾 Diccionario de datos

| Variable            | Descripción                          | Tipo      |
|---------------------|--------------------------------------|-----------|
| edad                | Edad del estudiante                  | Numérico  |
| promedio            | Promedio académico                   | Numérico  |
| asistencia          | Porcentaje de asistencia             | Numérico  |
| abandono            | Indicador de abandono escolar (0/1) | Categórico |

## 🧹 Limpieza aplicada

- Tratamiento de valores nulos
- Normalización de variables numéricas
- Codificación de variables categóricas

# 🔍 Análisis Exploratorio

Se realizaron análisis visuales y estadísticos para descubrir patrones relevantes.

## 📈 Visualizaciones destacadas

- Distribución de promedios
- Relación entre asistencia y éxito académico
- Correlación entre variables numéricas

## 📌 Hallazgos clave

- Los estudiantes con asistencia menor al 70% tienen alta probabilidad de abandono.
- La variable más correlacionada con el rendimiento académico es el tiempo de estudio.

# 🧠 Modelado y Machine Learning

Se utilizaron modelos supervisados para predecir el abandono escolar:

## 🛠 Modelos utilizados

- Regresión Logística
- Árboles de Decisión
- Random Forest
- Red Neuronal (Keras)

## 📊 Métricas evaluadas

| Modelo           | Accuracy | Precision | Recall |
|------------------|---------:|----------:|-------:|
| Random Forest     | 0.87     | 0.85      | 0.88   |
| Red Neuronal      | 0.89     | 0.86      | 0.90   |

# 🚀 Despliegue y Producción

## 💡 Opciones consideradas

- Modelo exportado como `.pkl` usando `joblib`
- API Flask para servir predicciones
- Dashboard en Streamlit para visualización

## 🌐 Instrucciones

1. Instala dependencias:
```bash
pip install -r requirements.txt


