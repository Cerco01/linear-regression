# EDA Airbnb NYC 2019

Este proyecto forma parte del [Bootcamp de Data Science y Machine Learning](https://4geeksacademy.com/us/coding-bootcamps/datascience-machine-learning) de [4Geeks Academy](https://4geeksacademy.com/en/home).

El objetivo es realizar un análisis exploratorio de datos sobre el dataset de alojamientos de Airbnb en Nueva York durante 2019. El enunciado no plantea una hipótesis concreta de negocio, por lo que el trabajo se centra en entender el dataset, limpiar variables, analizar relaciones y preparar un conjunto de datos procesado para una posible fase posterior de modelado.

## Cómo usar este proyecto

1. Clonar el repositorio.
2. Instalar las dependencias: `pip install -r requirements.txt`
3. Descargar el dataset [AB_NYC_2019.csv](...) y guardarlo en `data/raw/AB_NYC_2019.csv`.
4. Abrir y ejecutar el notebook `src/explore.ipynb`.
Al ejecutar el notebook se generan los datasets procesados en `data/processed`.

## Qué incluye el proyecto

- Carga del dataset original en `data/raw`.
- Análisis de valores nulos, duplicados y variables relevantes.
- Análisis univariante y multivariante.
- Revisión de valores atípicos.
- Tratamiento de valores faltantes.
- Feature engineering.
- División en train y test.
- Escalado y codificación de variables.
- Selección de características.
- Guardado del dataset procesado en `data/processed`.

## Archivos principales

- `src/explore.ipynb`: notebook principal del EDA.
- `src/axelinvest.mplstyle`: estilo usado para las visualizaciones.
- `data/raw/`: carpeta para el dataset original.
- `data/processed/`: carpeta para los datasets procesados.
- Los datos no se suben a Git.

## Créditos

Este proyecto fue realizado como parte del [Bootcamp de Data Science y Machine Learning](https://4geeksacademy.com/us/coding-bootcamps/datascience-machine-learning) de 4Geeks Academy.
La estructura base del repositorio parte del [template de Machine Learning de 4Geeks Academy](https://github.com/4GeeksAcademy/machine-learning-python-template), creado por [Alejandro Sánchez](https://twitter.com/alesanchezr) y otros colaboradores.
Puedes encontrar más información sobre los programas de 4Geeks Academy en su [web oficial](https://4geeksacademy.com/us/programs).