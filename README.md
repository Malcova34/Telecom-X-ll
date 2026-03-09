
# 📡 TelecomX — Predicción de Churn · Alura LATAM Challenge

> Proyecto completo de **Ciencia de Datos** que cubre desde la extracción y limpieza de datos hasta la construcción de modelos de Machine Learning para predecir qué clientes de una empresa de telecomunicaciones tienen mayor probabilidad de abandonar el servicio (**Churn**).

---

## 🗂️ Estructura del Proyecto

```
Telecom X/
├── TelecomX_LATAM.ipynb           # Parte 1: ETL + EDA completo
├── TelecomX_Parte2_Modelos.ipynb  # Parte 2: Modelos predictivos de Churn ← NUEVO
├── TelecomX_Data.json             # Datos originales (7 267 registros, estructura anidada)
├── TelecomX_Clean.csv             # DataFrame limpio generado por la Parte 1
├── metricas_modelos.csv           # Resultados comparativos de todos los modelos
├── feature_importance.csv         # Ranking de importancia de variables
└── README.md                      # Este archivo
```

---

## 🎯 Objetivo del Proyecto

Predecir el **Churn** (cancelación de servicio) de clientes utilizando variables demográficas, contractuales y de consumo. Esto permite a la empresa anticipar el riesgo de pérdida y tomar decisiones estratégicas para retener clientes.

---

## 🔄 Parte 1 — Pipeline ETL + Análisis Exploratorio

### 📌 Extracción
Los datos se cargan desde `TelecomX_Data.json`, archivo con estructura anidada en cuatro niveles:

| Nivel | Campos incluidos |
|-------|-----------------|
| `customer` | gender, SeniorCitizen, Partner, Dependents, tenure |
| `phone` | PhoneService, MultipleLines |
| `internet` | InternetService, OnlineSecurity, TechSupport, Streaming… |
| `account` | Contract, PaymentMethod, Charges (Monthly / Total) |

### 🔧 Transformación
- **Normalización** — `pd.json_normalize()` aplana la estructura en un DataFrame único.
- **Tipos de datos** — `Total` y `Monthly` se convierten a `float`; `Churn` a binario (`0/1`).
- **Limpieza de nulos** — valores faltantes en `Total` imputados con la mediana por tipo de contrato; filas sin etiqueta `Churn` eliminadas.
- **Nuevas variables**:
  - `DailyCharges` — costo diario aproximado (Monthly / 30).
  - `TenureSegment` — tramos de antigüedad: 0–12, 13–36, 37–72 meses.
  - `EntertainmentBundle` — flag si el cliente tiene StreamingTV y StreamingMovies.

### 📊 Análisis Exploratorio (EDA)
1. **Churn por tipo de contrato** — tasas comparativas por segmento.
2. **Distribución de cargos mensuales** — histograma + boxplot.
3. **Churn por tipo de internet** — barras horizontales.
4. **Impacto de servicios adicionales** — comparación frente a la media.
5. **Churn por antigüedad del cliente** — segmentado en 3 tramos.
6. **Heatmap de correlaciones** — variables numéricas vs Churn.

---

## 🤖 Parte 2 — Modelos Predictivos de Machine Learning

### ⚙️ Preparación de Datos

#### Clasificación de variables

| Tipo | Variables |
|------|-----------|
| **Numéricas** | tenure, Monthly, Total, DailyCharges, EntertainmentBundle |
| **Binarias** | gender, SeniorCitizen, Partner, Dependents, PhoneService, … |
| **Nominales** | InternetService, Contract, PaymentMethod, MultipleLines, … |

#### Codificación
- **Label Encoding** para variables binarias (Yes/No, Male/Female).
- **One-Hot Encoding** para variables nominales con más de 2 categorías.

> **Justificación:** El One-Hot Encoding evita introducir una ordinalidad artificial en variables sin jerarquía, garantizando que el modelo no asuma relaciones falsas entre categorías.

#### Normalización
- **StandardScaler** aplica media 0 y desviación estándar 1 a todas las variables numéricas.
- Necesario para modelos sensibles a la escala como Regresión Logística.

### 📊 División Train / Test

| Conjunto | Proporción | Registros |
|----------|-----------|-----------|
| Entrenamiento | 80 % | ~5 634 |
| Prueba | 20 % | ~1 409 |

> **Justificación:** La división estratificada preserva la proporción de Churn (~26 %) en ambos conjuntos, evitando sesgos en la evaluación.

### ⚖️ Manejo del Desbalance de Clases
- Se aplica **SMOTE** (*Synthetic Minority Over-sampling Technique*) solo al conjunto de entrenamiento.
- Genera ejemplos sintéticos de la clase minoritaria (Churn = 1) para equilibrar el entrenamiento sin filtrar datos reales del test.

### 🧠 Modelos Entrenados

| Modelo | Tipo | Descripción |
|--------|------|-------------|
| **Regresión Logística** | Baseline lineal | Modelo interpretable de referencia |
| **Árbol de Decisión** | Árbol base | Alta interpretabilidad, fácil de visualizar |
| **Random Forest** | Ensemble bagging | Robusto al overfitting, votes combinados |
| **Gradient Boosting** | Ensemble boosting | Corrección iterativa de errores |
| **XGBoost** | Boosting optimizado | Alta performance, regularización avanzada |

### 📈 Métricas de Evaluación

- **Accuracy** — Porcentaje de predicciones correctas totales.
- **Precision** — De los predichos como Churn, ¿cuántos realmente lo son?
- **Recall** — De los clientes que hacen Churn, ¿cuántos detectamos?
- **F1-Score** — Media armónica de Precision y Recall.
- **ROC-AUC** — Capacidad discriminante del modelo en todos los umbrales.

> **Nota:** En problemas de Churn se prioriza el **Recall** (detectar el mayor número posible de clientes en riesgo) sobre la Accuracy, ya que el costo de no detectar un Churn suele ser mayor que un falso positivo.

### 📊 Gráficos Generados — Parte 2

| Archivo | Descripción |
|---------|-------------|
| `fig_churn_distribucion.png` | Distribución y proporción de la variable objetivo |
| `fig_correlaciones.png` | Heatmap de correlaciones numéricas |
| `fig_distribuciones_num.png` | KDE plots de variables numéricas por Churn |
| `fig_smote.png` | Efecto del SMOTE antes/después |
| `fig_comparacion_modelos.png` | Barras comparativas de métricas por modelo |
| `fig_roc_curves.png` | Curvas ROC de todos los modelos |
| `fig_confusion_matrices.png` | Matrices de confusión por modelo |
| `fig_cross_validation.png` | Validación cruzada 5-Fold del mejor modelo |
| `fig_feature_importance.png` | Importancia de las top 20 variables |

---

## 📈 Principales Insights

| Hallazgo | Detalle |
|----------|---------| 
| 📋 **Contratos Mes a Mes** | Tasa de Churn ~42 %, muy por encima de anuales (~11 %) |
| 🌐 **Fibra Óptica** | Mayor Churn y mayor cargo mensual promedio |
| 🆕 **Clientes nuevos (0-12 m)** | Segmento más vulnerable; mayor riesgo de abandono |
| 🛡️ **TechSupport / OnlineSecurity** | Reducen significativamente la probabilidad de Churn |
| 💸 **Cargos mensuales** | Los clientes que se van pagan ~$15 más al mes |

---

## 🧪 Recomendaciones Estratégicas

1. **Programa de fidelización temprana** — Actuar en los primeros 12 meses con ofertas personalizadas.
2. **Migración a contratos anuales** — Incentivos económicos para reducir contratos mes a mes.
3. **Revisión de precios en Fibra Óptica** — Evaluar si la relación precio/valor justifica la alta tasa de churn.
4. **Paquetes de soporte técnico** — Incluir TechSupport y OnlineSecurity en planes básicos.
5. **Sistema de alertas temprano** — Usar el modelo en producción para identificar clientes en riesgo antes de que cancelen.

---

## 💻 Requisitos

```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn xgboost
```

| Librería | Uso |
|----------|-----|
| `pandas` | Manipulación y normalización de datos |
| `numpy` | Operaciones numéricas |
| `matplotlib` | Visualizaciones base |
| `seaborn` | Gráficos estadísticos avanzados |
| `scikit-learn` | Modelos, métricas, preprocesamiento |
| `imbalanced-learn` | SMOTE para balanceo de clases |
| `xgboost` | Modelo XGBoost |

---

## ▶️ Cómo ejecutar

### Parte 1 — ETL + EDA
1. Asegúrate de que `TelecomX_Data.json` esté en la misma carpeta que el notebook.
2. Abre `TelecomX_LATAM.ipynb` en **Jupyter Notebook**, **JupyterLab** o **Google Colab**.
3. Ejecuta todas las celdas en orden (`Kernel → Restart & Run All`).
4. Al finalizar se generará `TelecomX_Clean.csv` con el DataFrame limpio.

### Parte 2 — Modelos Predictivos
1. Asegúrate de tener `TelecomX_Clean.csv` en la misma carpeta (generado por la Parte 1).
2. Instala las dependencias adicionales:
   ```bash
   pip install scikit-learn imbalanced-learn xgboost
   ```
3. Abre `TelecomX_Parte2_Modelos.ipynb` y ejecuta todas las celdas en orden.
4. Los gráficos y métricas se guardan automáticamente en la misma carpeta.

---

## 🚀 Próximos pasos

- Optimización avanzada con `Optuna` o `GridSearchCV` exhaustivo.
- Explicabilidad con `SHAP` para análisis cliente a cliente.
- Despliegue del modelo como API REST con **FastAPI**.
- Dashboard interactivo con **Streamlit** para uso empresarial.
