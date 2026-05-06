# Proyecto de Regresión Lineal

## Contexto

La compañía de seguros 4Geeks Insurance S.L. quiere calcular, en función de los datos fisiológicos de sus clientes, cuál va a ser la prima (coste) que debe asumir cada uno de ellos.

## Variables del dataset

| Variable   | Descripción                                 | Tipo       |
|------------|---------------------------------------------|------------|
| `age`      | Edad del beneficiario principal             | Numérico   |
| `sex`      | Género del beneficiario principal           | Categórico |
| `bmi`      | Índice de masa corporal                     | Numérico   |
| `children` | Número de niños/dependientes cubiertos      | Numérico   |
| `smoker`   | ¿Es fumador?                                | Categórico |
| `region`   | Área residencial en USA                     | Categórico |
| `charges`  | Prima del seguro médico (variable objetivo) | Numérico   |

## Cómo usar este proyecto

1. Clonar el repositorio.
2. Instalar las dependencias: `pip install -r requirements.txt`
3. Descargar el dataset [`medical_insurance_cost.csv`](https://breathecode.herokuapp.com/asset/internal-link?id=929&path=medical_insurance_cost.csv) y guardarlo en `data/raw/`.
4. Abrir y ejecutar el notebook `src/explore.ipynb`.
5. Al ejecutar el notebook se generan los datasets procesados en `data/processed/`.

## Qué incluye el proyecto

- Carga y exploración del dataset `medical_insurance_cost.csv`.
- Análisis Exploratorio de Datos (EDA): distribuciones, correlaciones, outliers.
- Preprocesamiento: feature engineering, split train-test, encoding, escalado.
- Modelo base de regresión lineal con 8 variables.
- Selección de variables con `SelectKBest` (modelo con 5 variables).
- Regularización con `Lasso` (L1) y `Ridge` (L2).
- Optimización de hiperparámetros `alpha` con `GridSearchCV`.
- Comparación de modelos y visualización de resultados.
- Guardado de datasets procesados en `data/processed/`.

## Archivos principales

- `src/explore.ipynb`: notebook principal con EDA, modelado y conclusiones.
- `src/apple.mplstyle`: estilo personalizado para las visualizaciones.
- `data/raw/`: carpeta para el dataset original (`medical_insurance_cost.csv`).
- `data/processed/`: carpeta para los datasets procesados (`X_train_processed.csv`, `X_test_processed.csv`, `y_train.csv`, `y_test.csv`).
- Los datos no se suben a Git.

## Créditos

Este proyecto fue realizado como parte del [Bootcamp de Data Science y Machine Learning](https://4geeksacademy.com/us/coding-bootcamps/datascience-machine-learning) de 4Geeks Academy.
La estructura base del repositorio parte del [template de Machine Learning de 4Geeks Academy](https://github.com/4GeeksAcademy/machine-learning-python-template), creado por [Alejandro Sánchez](https://twitter.com/alesanchezr) y otros colaboradores.
Puedes encontrar más información sobre los programas de 4Geeks Academy en su [web oficial](https://4geeksacademy.com/us/programs).