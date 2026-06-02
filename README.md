# Lumos Analytics — Inteligencia de Negocios

Repositorio del curso de Inteligencia de Negocios. Contiene talleres y el proyecto final organizados en cuatro módulos progresivos, todos desarrollados en Python sobre Google Colab.

**Autoras:** Carmen Juliana Ibáñez Grajales · John Esteban Alvarez Piedraita

---

## Estructura del proyecto

```
lumos-analytics/
├── 01- Data cleansing/
│   └── Data cleansing.ipynb
├── 02- Linear regression/
│   ├── Linear regression.ipynb
│   └── 3.xlsx
├── 03- Machine learning/
│   ├── MachineLearning.ipynb
│   ├── Cross-validation and decision trees.ipynb
│   └── Integrated machine learning for BI.ipynb
└── 04- Final project/
    ├── Final_Inteligencia_de_Negocios.ipynb
    ├── hcvdat0.csv
    └── hcvdat0.xlsx
```

---

## Módulos

### 01 · Limpieza de Datos (`Data cleansing.ipynb`)

Taller de preprocesamiento sobre tres bases de datos distintas (DB1.csv, DB2.csv y una base de datos de diabetes).

**Tareas realizadas:**
- Eliminación de columnas con más del 50% de valores nulos
- Relleno de datos faltantes con un valor por defecto
- Cálculo de media, mediana y moda para columnas numéricas
- Identificación del valor más frecuente en variables categóricas
- Generación de un DataFrame resumen con las estadísticas por columna

**Dataset de diabetes:** variables clínicas como edad, tensión sistólica/diastólica, colesterol, triglicéridos, IMC, riesgo de Framingham, entre otras.

**Librerías:** `numpy`, `pandas`, `scipy.stats`, `statistics`, `google.colab`

---

### 02 · Regresión Lineal (`Linear regression.ipynb`)

Análisis de regresión sobre el dataset de publicidad (`Ad.csv`, 200 filas) con variables TV, Radio, Periódico y Ventas.

**Temas cubiertos:**
- Análisis de correlación entre variables (`data.corr()`, mapa de calor)
- Regresión lineal simple: TV → Ventas, Radio → Ventas, Periódico → Ventas
- Regresión lineal múltiple con dos y tres variables predictoras
- Resumen estadístico del modelo (R², F-statistic, p-values) con `statsmodels`
- Selección de características con `RFE` + `SVR` de scikit-learn
- Ajuste del modelo final con `LinearRegression` de scikit-learn

**Librerías:** `statsmodels`, `scikit-learn` (`SVR`, `RFE`, `LinearRegression`), `matplotlib`

---

### 03 · Machine Learning

#### `MachineLearning.ipynb`
Introducción a machine learning aplicado a datos de publicidad, con énfasis en la preparación de datos y primeros modelos predictivos.

#### `Cross-validation and decision trees.ipynb`

Clasificación sobre el dataset de calidad de vinos (6 497 muestras: 1 599 vinos rojos + 4 898 vinos blancos).

**Temas cubiertos:**
- Combinación y etiquetado de dos datasets (vino rojo = 1, vino blanco = 0)
- Validación cruzada estratificada (`StratifiedKFold`, 10 folds)
- Regresión Logística con barrido de hiperparámetro C — mejor accuracy ~96%
- Árbol de Decisión (`criterion="entropy"`) con `KFold` (5 folds) — accuracy ~98.3%
- Clasificador KNN aplicado al dataset de diabetes (97 pacientes, 16 variables clínicas)

**Librerías:** `scikit-learn` (`LogisticRegression`, `DecisionTreeClassifier`, `KNeighborsClassifier`, `StratifiedKFold`, `KFold`, `cross_val_score`)

#### `Integrated machine learning for BI.ipynb`
Integración de técnicas de machine learning orientadas a casos de uso en inteligencia de negocios.

---

### 04 · Proyecto Final (`Final_Inteligencia_de_Negocios.ipynb`)

Proyecto integrador de Inteligencia de Negocios usando el dataset de **Hepatitis C Virus (HCV)**.

**Dataset:** `hcvdat0.csv` / `hcvdat0.xlsx` — variables de laboratorio clínico para clasificación de pacientes con HCV.

**Estructura del proyecto:**
1. Introducción y planteamiento del problema
2. Justificación de la aplicación en BI
3. Visualización exploratoria de datos
4. Modelado predictivo
5. Conclusiones

---

## Tecnologías utilizadas

| Categoría | Herramientas |
|---|---|
| Entorno | Google Colab |
| Lenguaje | Python 3 |
| Manipulación de datos | `pandas`, `numpy` |
| Visualización | `matplotlib` |
| Estadística | `statsmodels`, `scipy` |
| Machine Learning | `scikit-learn` |

---

## Datasets

| Archivo | Descripción | Registros |
|---|---|---|
| `Ad.csv` | Inversión en publicidad (TV, Radio, Periódico) vs Ventas | 200 |
| `DB1.csv`, `DB2.csv` | Bases de datos genéricas para ejercicios de limpieza | — |
| `diabetes.csv` | Variables clínicas de pacientes con diabetes | — |
| `diabetes_2.0.xlsx` | Variables clínicas extendidas con etiqueta de clasificación | 97 |
| `winequality_red.csv` | Propiedades fisicoquímicas de vino tinto | 1 599 |
| `winequality_white.csv` | Propiedades fisicoquímicas de vino blanco | 4 898 |
| `hcvdat0.csv` / `.xlsx` | Dataset de Hepatitis C Virus para proyecto final | — |
