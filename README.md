
# 📡 TelecomX — Análisis de Churn (Alura LATAM Challenge)

> Proyecto de análisis de datos enfocado en identificar los factores que llevan al abandono de clientes (**Churn**) en una empresa de telecomunicaciones, utilizando un pipeline completo de **ETL + EDA** en Python.

---

## 🗂️ Estructura del Proyecto

```
Telecom X/
├── TelecomX_LATAM.ipynb   # Notebook principal con todo el análisis
├── TelecomX_Data.json     # Datos originales (7 267 registros, estructura anidada)
├── TelecomX_Clean.csv     # DataFrame limpio generado tras la ejecución
└── README.md              # Documentación del proyecto
```

---

## 🔄 Pipeline ETL

### 📌 1. Extracción
Los datos se cargan desde `TelecomX_Data.json`, un archivo con estructura anidada en cuatro niveles:

| Nivel | Campos incluidos |
|-------|-----------------|
| `customer` | gender, SeniorCitizen, Partner, Dependents, tenure |
| `phone` | PhoneService, MultipleLines |
| `internet` | InternetService, OnlineSecurity, TechSupport, Streaming… |
| `account` | Contract, PaymentMethod, Charges (Monthly / Total) |

### 🔧 2. Transformación
- **Normalización** — `pd.json_normalize()` aplana la estructura en un DataFrame único.
- **Tipos de datos** — `Total` y `Monthly` se convierten a `float`; `Churn` a binario (`0/1`).
- **Limpieza de nulos** — valores faltantes en `Total` imputados con la mediana por tipo de contrato; filas sin etiqueta `Churn` eliminadas.
- **Nuevas variables**:
  - `DailyCharges` — costo diario aproximado (Monthly / 30).
  - `TenureSegment` — tramos de antigüedad: 0-12, 13-36, 37-72 meses.
  - `EntertainmentBundle` — flag si el cliente tiene StreamingTV y StreamingMovies.

### 📊 3. Carga y Análisis (EDA)
Se generan visualizaciones para las variables con mayor impacto en el Churn:

1. **Churn por tipo de contrato** — barras comparativas y apiladas.
2. **Distribución de cargos mensuales** — histograma + boxplot.
3. **Churn por tipo de internet** — barras horizontales.
4. **Impacto de servicios adicionales** — comparación frente a la media.
5. **Churn por antigüedad del cliente** — segmentado en 3 tramos.
6. **Heatmap de correlaciones** — variables numéricas vs Churn.

---

## 📈 Principales Insights

| Hallazgo | Detalle |
|----------|---------|
| 📋 **Contratos Mes a Mes** | Tasa de Churn ~42 %, muy por encima de anuales (~11 %) |
| 🌐 **Fibra Óptica** | Mayor Churn y mayor cargo mensual promedio |
| 🆕 **Clientes nuevos (0-12 m)** | Segmento más vulnerable; mayor riesgo de abandono |
| 🛡️ **TechSupport / OnlineSecurity** | Reducen significativamente la probabilidad de Churn |
| 💸 **Cargos mensuales** | Los clientes que se van pagan ~$15 más al mes que los que se quedan |

---

## 🧪 Recomendaciones

- **Migración a contratos anuales** — ofrecer descuentos o beneficios.
- **Revisión de precios en Fibra Óptica** — es el servicio con mayor rotación.
- **Programa de onboarding** — retención intensiva en los primeros 12 meses.
- **Promoción de TechSupport y OnlineSecurity** — su adopción reduce el Churn.

---

## 💻 Requisitos

```bash
pip install pandas numpy matplotlib seaborn
```

| Librería | Uso |
|----------|-----|
| `pandas` | Manipulación y normalización de datos |
| `numpy` | Operaciones numéricas |
| `matplotlib` | Visualizaciones base |
| `seaborn` | Gráficos estadísticos avanzados |

---

## ▶️ Cómo ejecutar

1. Asegúrate de que `TelecomX_Data.json` esté en la misma carpeta que el notebook.
2. Abre `TelecomX_LATAM.ipynb` en **Jupyter Notebook**, **JupyterLab** o **Google Colab**.
3. Ejecuta todas las celdas en orden (`Kernel → Restart & Run All`).
4. Al finalizar se generará `TelecomX_Clean.csv` con el DataFrame limpio listo para modelado.


