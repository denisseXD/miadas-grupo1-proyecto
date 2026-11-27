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

Para reproducir el segundo avance, instala las dependencias con `python -m pip install -r requirements.txt`, abre `jupyter lab Grupo1_Avance2.ipynb` y elige «Reiniciar el kernel y ejecutar todas las celdas». La primera carga requiere internet si la versión 7 de The Movies Dataset no está en caché. También se puede configurar `MOVIES_DATA_DIR` con la carpeta que contiene los CSV. La sección de limpieza exporta los datos limpios y el registro de decisiones al directorio de ejecución.
