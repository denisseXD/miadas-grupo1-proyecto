Proyecto integrador · Grupo 1
Integrantes:
-Denisse Marin Ayala,
-Dardo Gamarra,
-Nelson De La Quintana,
-Mauricio De La Quintana,
Conjunto de datos:
Nombre: The Movies Dataset
Fuente y URL: Kaggle (https://www.kaggle.com/datasets/rounakbanik/the-movies-dataset)
Pregunta de negocio
¿Qué relación existe entre el presupuesto invertido, el género y la duración de una película con su recaudación en taquilla y la calificación promedio otorgada por el público?

## Cuadernos del proyecto

- `Grupo1_Avance1.ipynb` contiene la exploración inicial de tipos, muestreo e integración.
- `Grupo1_Avance2.ipynb` incorpora las correcciones del primer avance, la limpieza documentada, el análisis exploratorio, la normalización y los indicadores de calidad.

- [Grupo1_Avance3.ipynb](Grupo1_Avance3.ipynb) es el libro vigente. Sus nueve pasos conectan los objetivos con el muestreo, la integración, la limpieza documentada, el análisis gráfico, la calidad y las recomendaciones. El paso 2 contiene el diccionario y el paso 8 el reporte de calidad.

## Reproducción

Instala las dependencias con `python -m pip install -r requirements.txt`, abre `jupyter lab Grupo1_Avance3.ipynb` y ejecuta todas las celdas desde un kernel nuevo. El libro lee la versión 7 de The Movies Dataset desde la caché de KaggleHub o la descarga en el primer uso. Para usar archivos locales, configura `MOVIES_DATA_DIR` con la carpeta que contiene movies_metadata.csv, credits.csv y keywords.csv.

La [ficha de Kaggle](https://www.kaggle.com/datasets/rounakbanik/the-movies-dataset) identifica a Rounak Banik como autor, documenta las fuentes TMDB y GroupLens y declara la licencia CC0. Las tablas y figuras del libro presentan resultados por película o agregados. El historial de Git permite consultar la autoría y las modificaciones.
