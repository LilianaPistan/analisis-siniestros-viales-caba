# Análisis de Siniestros Viales en CABA (2019-2025)

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-F7931E?logo=scikitlearn&logoColor=white)
![Estado](https://img.shields.io/badge/Estado-Aprobado-2EA043)

Estudio exploratorio y modelado predictivo sobre **65.818 siniestros viales** y **75.193 víctimas** registrados en la Ciudad Autónoma de Buenos Aires entre 2019 y 2025, utilizando datos abiertos oficiales del Gobierno de la Ciudad (**Buenos Aires Data**).

Proyecto final de la materia *Elementos de Aprendizaje de Máquina y Big Data* — Tecnicatura Universitaria en Tecnologías de Programación (**UPSO**).

---

## Principales hallazgos

- **Evolución anual:** en 2020 los siniestros cayeron un **40%** por el aislamiento (6.061 hechos frente a 10.155 en 2019) y crecieron de forma sostenida hasta alcanzar **11.752 en 2025**, el pico de la serie.
- **Volumen vs. gravedad horaria:** el **39%** de los hechos ocurre de lunes a viernes entre las 12 y las 18 hs, pero la madrugada (0 a 6 hs) duplica la severidad (**10,7%** graves o mortales frente a **4,9%** en el resto del día).
- **Tipo de vía:** las avenidas reúnen el 57% de los siniestros con dato, pero las **autopistas** triplican la gravedad de las calles (**13,1%** vs. **4,3%**).
- **Perfil de las víctimas:** los motociclistas representan el **44%** del volumen (22.742 víctimas), mientras que los **peatones** presentan la mayor gravedad (**12,8%**). El riesgo salta bruscamente a partir de los 75 años (**14,5%** en mujeres y **16,8%** en varones).

### Evolución anual y contraste horario

![Evolución anual](img/Siniestros%20por%20A%C3%B1o%20y%20porcentaje%20de%20graves%20y%20mortales.png)

![Gravedad según la hora](img/cantidad%20de%20siniestros.png)

---

## Machine Learning

### 1. Clustering espacial (K-means)
Se proyectaron **62.787 siniestros geolocalizados** a kilómetros reales y se evaluaron particiones de `k = 2` a `12` mediante método del codo y silueta, eligiendo **6 zonas**. El área de cada sector se estimó con envolvente convexa (`ConvexHull`) sobre el 95% central de los puntos.

- La **Zona 1** (centro/este, Comuna 1) alcanza **520,6 siniestros/km²** (2,4 veces más que la Zona 6 en el sudoeste), pero registra la menor proporción de gravedad (**4,6%**).
- La **Zona 4** (norte de CABA) concentra la mayor severidad (**5,9%**).

![Zonas K-means](img/Mapa%20zona%20de%20siniestros.png)

### 2. Clasificación de riesgo de gravedad
Se detectó un **sesgo no aleatorio en los datos faltantes** (los casos graves se documentan con mayor detalle que los leves), por lo que se evitó imputar valores artificiales y se entrenó sobre **30.869 casos completos** (29 variables).

Para evitar fuga de datos se aplicó partición 80/20 y validación cruzada de 5 folds con `StratifiedGroupKFold` agrupado por `id_siniestro` (0 siniestros compartidos entre train y test), escalado dentro de `Pipeline` y umbral óptimo por índice de Youden.

| Modelo | Mejores hiperparámetros | AUC CV (media ± desvío) | Balanced Accuracy (CV) |
| :--- | :--- | :---: | :---: |
| **Regresión Logística** | `C = 0.01` | **0,712 ± 0,012** | **0,657** |
| KNN | `n_neighbors = 301`, `weights = uniform` | 0,703 ± 0,013 | 0,653 |
| Árbol de Decisión | `max_depth = 9`, `min_samples_leaf = 200` | 0,697 ± 0,009 | 0,650 |

- **Evaluación final en test (Regresión Logística, n = 6.158):** **AUC = 0,700**, Balanced Accuracy = **0,640**, Sensibilidad = **60,3%**, Especificidad = **67,6%**.
- **Variables que más aumentan el riesgo:** ser peatón (`+0,340`), horario nocturno (`+0,241`), choque contra objeto fijo (`+0,221`), edad (`+0,199`), sexo masculino (`+0,187`), contraparte transporte público (`+0,174`) y circular en moto (`+0,172`).

![Coeficientes Regresión Logística](img/Coeficiente%20%28variables%20escaladas%29.png)

---

## Tecnologías y librerías

- **Lenguaje y entorno:** Python, Google Colab / Jupyter Notebook
- **Análisis y procesamiento:** `pandas`, `numpy`, `scipy` (`ConvexHull`)
- **Visualización:** `matplotlib`, `seaborn`
- **Machine Learning:** `scikit-learn` (`KMeans`, `LogisticRegression`, `DecisionTreeClassifier`, `KNeighborsClassifier`, `GridSearchCV`, `StratifiedGroupKFold`, `Pipeline`)

## Contenido del repositorio

- `Proyecto_Final_Pistan_Monleon_Almazan.ipynb`: notebook completo y reproducible (descarga automáticamente los CSV oficiales si no están en local).
- `img/`: visualizaciones principales del análisis.

## Equipo

- **Liliana Pistán** — [GitHub](https://github.com/LilianaPistan)
- **Alejandro Almazán**
- **Lucrecia Monleón**
