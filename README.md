# 🗺️ Madrid Love Map: Inteligencia Turística y Clustering Espacial

Este repositorio contiene la implementación analítica y el despliegue de un proyecto de *Data Science* enfocado en la segmentación del perfil del turista internacional en Madrid. Se aplican técnicas de aprendizaje no supervisado para perfilar visitantes según su origen geográfico, capacidad adquisitiva y propensión a la sociabilidad urbana.

## 📊 Descripción del Proyecto
El análisis resuelve el desafío de la fragmentación de datos turísticos mediante la construcción de un *pipeline* ETL que integra topología aeronáutica global con datos sociodemográficos paramétricos. El objetivo principal es descubrir arquetipos de visitantes y mapear su distribución en los diferentes Puntos de Interés (POIs) de la capital española utilizando el **Índice de Potencial Romántico (IPR)**.

## 🛠️ Stack Tecnológico y Metodología
- **Lenguaje Principal:** Python
- **Acondicionamiento y ETL:** `pandas`, `numpy`
- **Machine Learning (Clustering y Validación):** `scikit-learn` (K-Means, DBSCAN, PCA)
- **Visualización Analítica:** `matplotlib`, `seaborn`
- **Despliegue Front-End:** HTML5, CSS3, JavaScript (`Leaflet.js` nativo sin frameworks)

## 📂 Fases del Análisis
1. **Data Integration & Feature Engineering:** Fusión heurística de rutas aeronáuticas (*OpenFlights*) y perfiles de gasto/edad (*INE: EGATUR/FRONTUR*), infiriendo el poder adquisitivo mediante la clase de vuelo operativa.
2. **Análisis Exploratorio (EDA):** Verificación de coherencia interna y validación de distribuciones asimétricas mediante análisis cruzado de origen vs. destino.
3. **Modelado No Supervisado:** - Optimización topológica mediante Método del Codo y Coeficiente de Silhouette (k=4).
   - Aislamiento de ruido espacial y validación orgánica con DBSCAN.
   - Proyección dimensional mediante PCA para visualizar las fronteras de decisión.
4. **Ingeniería de Métricas:** Formulación algorítmica del *Índice de Potencial Romántico (IPR)* ponderando densidad de soltería, juventud, infraestructura del local y diversidad de orígenes.
5. **Productización:** Despliegue estático de la matriz final sobre un mapa cartográfico interactivo (JSON + Leaflet).

## 🚀 Despliegue Interactivo
El modelo analítico se encuentra en producción y puede ser explorado de manera visual e interactiva en el siguiente cuadro de mando:
**[Insertar aquí el enlace de tu mapa publicado, ej: https://tu-usuario.github.io/madrid-turismo-clustering/]**

## 📝 Autoría y Contexto Académico
Proyecto desarrollado por **Jorge Andrés Pérez Gamboa** como parte de la Actividad de Análisis Libre de un Catálogo de Datos, implementando técnicas avanzadas de Inteligencia Artificial para la resolución de un problema de inteligencia de negocio (*Business Intelligence*).
