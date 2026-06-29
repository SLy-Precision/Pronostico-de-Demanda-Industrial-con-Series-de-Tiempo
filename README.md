# Pronóstico de Demanda Industrial con Series de Tiempo

## Descripción

Este repositorio contiene el código, los datos y el artículo correspondientes al trabajo **"Pronóstico de Demanda en el Sector Industrial Mediante Modelos de Series de Tiempo"**, desarrollado como proyecto académico y de análisis de inversión de dicho sector.

El objetivo del proyecto es modelar y pronosticar la **Tasa de Utilización de la Capacidad Instalada del Sector Manufacturero de México** mediante técnicas clásicas de series de tiempo y comparar su desempeño con un modelo basado en redes neuronales LSTM.

El estudio estadístico incluye:

- Análisis exploratorio de datos (EDA).
- Descomposición aditiva.
- Detección y tratamiento de valores atípicos.
- Pruebas de estacionariedad (ADF y KPSS).
- Análisis ACF y PACF con Ljung-Box.
- Selección de modelos ARIMA mediante búsqueda óptima de AIC y BIC.
- Diagnóstico de heterocedasticidad.
- Comparación entre ARIMA y una red neuronal LSTM.
- Pronóstico a 12 meses y validación *ex-post*.

## Contenido del repositorio

```text
.
├── BSCURT02MXM160S.csv      # Datos originales descargados de FRED
├── Notebook Proyecto.ipynb  # Código completo del análisis y modelado
├── Paper.pdf                # Artículo del proyecto
└── README.md
```

## Datos

La serie utilizada corresponde al indicador:

**Business Tendency Surveys: Rate of Capacity Utilisation: Economic Activity: Manufacturing: Current for Mexico (BSCURT02MXM160S)**

**Fuente**

- Organisation for Economic Co-operation and Development (OECD)
- Distribución mediante FRED (Federal Reserve Bank of St. Louis)

Los datos incluidos en este repositorio abarcan desde **enero de 1998 hasta mayo de 2026**, de acuerdo con la información disponible al momento de la realización del estudio.

## Reproducibilidad

Todo el análisis presentado en el artículo puede reproducirse ejecutando el notebook

```text
Notebook Proyecto.ipynb
```

El notebook utiliza como entrada el archivo

```text
BSCURT02MXM160S.csv
```

y genera todas las figuras, tablas, modelos y resultados reportados en el artículo.

## Resultados principales

- Identificación y tratamiento de valores atípicos asociados a la pandemia de COVID-19.
- Selección de un modelo ARIMA(2,1,4) mediante criterios de información.
- Comparación del modelo ARIMA con una red neuronal LSTM.
- Mejor desempeño del modelo ARIMA en las métricas MAE, RMSE y MAPE.
- Pronóstico de la utilización de capacidad manufacturera para los siguientes doce meses y validación con el dato oficial correspondiente a mayo de 2026.
- Nearshoring y utilidad para la detección temprana de recesiones.

## Requisitos

El notebook fue desarrollado en Python utilizando las siguientes bibliotecas:

- pandas
- numpy
- matplotlib
- scipy
- statsmodels
- scikit-learn
- tensorflow
- keras

Las dependencias pueden instalarse mediante:

```bash
pip install pandas numpy matplotlib scipy statsmodels scikit-learn tensorflow
```

## Autor

**J. Antonio Guerrero L.**

Facultad de Ciencias  
Universidad Nacional Autónoma de México (UNAM)

## Referencia

Si este trabajo resulta útil para investigación o docencia, se agradece citar:

> Guerrero, J. A. (2026). *Pronóstico de Demanda en el Sector Industrial Mediante Modelos de Series de Tiempo*. Facultad de Ciencias, Universidad Nacional Autónoma de México.

## Licencia

Este repositorio se publica con fines académicos, de investigación y como soporte de inversión en la industria.
