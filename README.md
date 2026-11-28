# Análisis de rentabilidad y recepción del público en la industria cinematográfica

· Módulo: Preparación, Recopilación y Análisis Exploratorio de Datos · MIADAS – UMSA

**Grupo: 1 - Integrantes:**
1. Denisse Marin Ayala
2. Dardo Gamarra Antequera
3. Nelson De La Quintana
4. Mauricio De La Quintana

Conjunto de datos:
Nombre: The Movies Dataset
Fuente y URL: Kaggle (https://www.kaggle.com/datasets/rounakbanik/the-movies-dataset)

Pregunta de negocio
¿Qué relación existe entre el presupuesto invertido, el género y la duración de una película con su recaudación en taquilla y la calificación promedio otorgada por el público?

## Estructura del repositorio
* `README.md`: Documentación general del proyecto y guía del repositorio.
* `Grupo1_Avance1.ipynb`: Notebook con el perfilado, limpieza reproducible, EDA, normalización/codificación, reporte de calidad (ISO/IEC 25012) y conclusiones.

* ## Resumen del trabajo realizado
1. **Exploración y perfilado:** Revisión de estructura, tipos de datos, escalas de medición, valores faltantes y duplicados.
2. **Limpieza y preparación:** Estandarización de claves, deduplicación, creación de indicadores no destructivos (`finanzas_validas`, `inconsistente_operativo`, `duracion_atipica`, entre otros) y validaciones con `assert`.
3. **Análisis exploratorio (EDA):** Análisis univariado y bivariado/multivariado (correlaciones Pearson y Spearman, comparaciones por género principal y duración, y visualizaciones).
4. **Transformación y codificación:** Aplicación de `np.log1p`, escalado (`RobustScaler` / `StandardScaler`) y codificación one-hot (`pd.get_dummies`).
5. **Calidad y conclusiones:** Evaluación bajo ISO/IEC 25012, respuesta a la pregunta de negocio, recomendaciones
