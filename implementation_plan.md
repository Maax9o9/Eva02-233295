# 🔬 Diagnóstico y Análisis Predictivo: Planta Solar Fotovoltaica (24 Inversores)

## Resumen del Proyecto

Análisis integral de datos eléctricos de **24 inversores solares fotovoltaicos** para diagnosticar su rendimiento, detectar anomalías y predecir la generación de potencia AC.

---

## 📊 Análisis Profundo del Dataset

### Estructura General

| Característica | Valor |
|---|---|
| **Archivo** | `2107_electrical_data (1).csv` (~438 MB) |
| **Dimensiones** | 632,952 filas × 120 columnas |
| **Rango temporal** | 2017-11-01 → 2023-11-07 (~6 años) |
| **Frecuencia de muestreo** | Cada 5 minutos |
| **Dispositivos** | 24 inversores (`inv_01` a `inv_24`) |
| **Variables por inversor** | 5: `dc_current`, `dc_voltage`, `ac_current`, `ac_voltage`, `ac_power` |
| **Filas duplicadas** | 0 |
| **Timestamps duplicados** | 0 |

### Variables (120 columnas)

- **`measured_on`** — Timestamp (datetime), mediciones cada 5 minutos
- **Por cada inversor (inv_01 a inv_24):** 5 variables eléctricas:
  - `dc_current` — Corriente DC de entrada (Amperios)
  - `dc_voltage` — Voltaje DC de entrada (Voltios)
  - `ac_current` — Corriente AC de salida (Amperios)
  - `ac_voltage` — Voltaje AC de salida (Voltios)
  - `ac_power` — Potencia AC generada (kW)

> [!WARNING]
> **Anomalía estructural**: El inversor `inv_05` **carece de la columna `dc_voltage`** (solo tiene 4 variables en vez de 5). Además, la columna de `inv_15` tiene un typo: `ac_power_iinv_149653` (doble `i`).

### Hallazgos Clave del Análisis Exploratorio Preliminar

#### 1. Valores Nulos (183,372 total)
| Grupo | Nulos por variable | Observación |
|---|---|---|
| `inv_03` | 0 | Único inversor sin nulos |
| `inv_01`, `inv_02` | 366 c/u | Nulos menores |
| `inv_04` a `inv_24` | 1,728 c/u | Patrón consistente (~0.27% de filas) |

Las **1,728 filas con nulos** afectan simultáneamente a 22 inversores (no a inv_01, inv_02, inv_03), sugiriendo un **corte de comunicación del sistema SCADA**, no fallas individuales.

#### 2. Outliers Extremos (3 columnas contaminadas)
| Columna | Máximo | Media | Q99 | Ratio max/media |
|---|---|---|---|---|
| `inv_04_ac_current` | 9.35×10¹⁰ | 1.48×10⁵ | 34.32 | 631,194× |
| `inv_06_dc_current` | 4.56×10¹⁰ | 7.22×10⁴ | 47.36 | 631,146× |
| `inv_07_dc_voltage` | 1.38×10¹² | 2.19×10⁶ | 752.72 | 631,140× |

Estos son **errores instrumentales/de transmisión** evidentes (valores en billones para corriente/voltaje). Se deben clipear al percentil 99.5 o reemplazar con NaN.

#### 3. Patrón Solar Diario Confirmado
```
06h:  0.160 kW  (amanecer)
10h: 17.730 kW  ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓
12h: 20.995 kW  ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ (pico)
18h:  2.118 kW  ▓▓▓ (atardecer)
22h:  0.000 kW  (noche)
```
Curva gaussiana clásica de generación solar con pico a las 12-13h.

#### 4. Estacionalidad Mensual
```
Ene:  4.1 kW  ▓▓▓▓▓▓▓▓ (invierno, baja)
Abr:  8.1 kW  ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ (primavera, pico)
Jul:  7.3 kW  ▓▓▓▓▓▓▓▓▓▓▓▓▓▓ (verano)
Dic:  3.0 kW  ▓▓▓▓▓ (invierno, mínimo)
```

#### 5. Eficiencia por Inversor (AC Power / DC Input Power)
| Eficiencia | Inversores |
|---|---|
| **< 0.85 (baja)** | `inv_01` (0.84) — **candidato a mantenimiento** |
| **0.85–0.90** | `inv_02` (0.89), `inv_06` (0.87), `inv_13` (0.87) |
| **0.90–0.93** | inv_03, 07, 08, 09, 10, 12, 15-21, 23 |
| **> 0.93 (alta)** | `inv_04` (0.94), `inv_11` (0.93), `inv_22` (0.95), `inv_24` (0.93) |
| **No calculable** | `inv_05` (sin `dc_voltage`) |

#### 6. Tendencia Interanual (potencia media inv_01)
| Año | Potencia media | Filas | Observación |
|---|---|---|---|
| 2017 | 3.064 kW | 17,568 | Solo 2 meses (Nov-Dic) |
| 2018 | 5.102 kW | 105,108 | Año completo |
| 2019 | 6.740 kW | 105,108 | Mejora |
| 2020 | 7.349 kW | 105,396 | Pico |
| 2021 | 6.431 kW | 105,108 | Declive |
| 2022 | 5.694 kW | 105,108 | Continúa declive |
| 2023 | 7.600 kW | 89,556 | Recuperación (parcial, hasta Nov) |

#### 7. Gaps Temporales
Solo **6 gaps** detectados, todos de exactamente 1h05m, correspondientes a **cambios de horario por Daylight Saving Time (DST)**. El dataset está esencialmente completo.

#### 8. Correlaciones Internas (ejemplo inv_01)
- `dc_current ↔ ac_current`: **0.997** (altísima — relación directa)
- `dc_voltage ↔ ac_voltage`: **0.982** (esperada en conversión DC→AC)
- `ac_current ↔ ac_power`: **0.999** (power ≈ current × voltage)
- `dc_current ↔ dc_voltage`: **0.666** (moderada — característica del panel solar)

#### 9. ~53% de valores son ceros
Esperado en datos solares: las horas nocturnas (~12h de 24h) producen lecturas de cero.

---

## 🎯 Problema Identificado

> **"Diagnóstico del rendimiento y detección de degradación/anomalías en una planta solar fotovoltaica de 24 inversores, con predicción de la generación futura de potencia AC."**

**Objetivo de negocio**: Identificar inversores con bajo rendimiento o comportamiento anómalo para priorizar mantenimiento preventivo, y predecir la potencia generada para planificación energética.

---

## 🛠️ Plan de Implementación

### FASE 1: DIAGNÓSTICO

#### Celda 0 — Configuración e Importaciones
- Importar librerías: `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`, `sklearn`, `scipy`
- Establecer `random_state=123` como constante global
- Configurar estilos de visualización profesionales
- Cargar datos con `parse_dates=['measured_on']`

#### Celda 1 — Comprensión del Problema (Rúbrica: 10%)
- Markdown explicando el dataset, contexto de inversores fotovoltaicos
- Definición clara del problema y objetivos
- Diccionario de datos

#### Celda 2 — EDA: Estadísticas Descriptivas (Rúbrica: 20%)
- `.describe()` por inversor
- Distribuciones de cada variable con histogramas y boxplots
- **Reestructuración del dataset a formato largo** (`melt`) para facilitar comparación entre inversores
- Análisis por hora del día y por mes
- Visualización del patrón solar (curva diaria promedio)

#### Celda 3 — EDA: Correlaciones y Comportamiento por Dispositivo
- Matriz de correlación inter-inversor (¿se comportan igual todos?)
- Heatmap de potencia AC por hora×mes para cada inversor
- Comparación de curvas diarias entre inversores (superpuestas)
- **Cálculo de eficiencia** (AC_power / DC_power_input) por inversor y su evolución temporal

#### Celda 4 — Limpieza y Preparación de Datos (Rúbrica: 20%)

| Problema | Solución | Justificación |
|---|---|---|
| **Outliers extremos** (3 columnas con valores >10⁹) | Clipear con IQR method + reemplazar por NaN valores > percentil 99.9 | Errores instrumentales evidentes, no físicamente posibles |
| **Nulos** (183,372) | Imputar con interpolación temporal (`method='time'`) | Datos temporales continuos, interpolación preserva la tendencia natural solar |
| **`inv_05` sin `dc_voltage`** | Crear feature calculada usando el ratio promedio de otros inversores o excluir del análisis de eficiencia DC | Variable no disponible en hardware |
| **Typo en `inv_15`** | Renombrar `ac_power_iinv` → `ac_power_inv` | Consistencia de naming |
| **53% ceros (noche)** | Filtrar horas diurnas (6h–20h) para análisis de rendimiento; mantener todo para forecasting | Ceros nocturnos son datos válidos, no anomalías |
| **Escalamiento** | StandardScaler para clustering/PCA; sin escalar para modelos basados en árboles | Algoritmos de distancia requieren normalización |

#### Celda 5 — Ingeniería de Variables (Rúbrica: 10%)

| Feature Nueva | Fórmula | Utilidad |
|---|---|---|
| `efficiency` | `ac_power / (dc_current × dc_voltage)` | Métrica clave de rendimiento |
| `hour`, `month`, `day_of_year` | Extraídas de `measured_on` | Estacionalidad |
| `is_daytime` | `1 si 6h ≤ hour ≤ 20h` | Filtrado inteligente |
| `power_deviation` | `ac_power_inv_X - media(ac_power_todos_inv)` | Detectar inversores subóptimos |
| `rolling_mean_1h`, `rolling_std_1h` | Media/std móvil 12 periodos | Suavizado y volatilidad |
| `dc_power_input` | `dc_current × dc_voltage` | Potencia de entrada |
| `power_factor` | `ac_power / (ac_current × ac_voltage)` | Factor de potencia eléctrico |
| `delta_power` | `ac_power(t) - ac_power(t-1)` | Variación temporal |
- PCA o SelectKBest para selección de las más relevantes

#### Celda 6 — Análisis No Supervisado / Diagnóstico (Rúbrica: 20%)

**6a. Clustering con K-Means**
- Agrupar inversores por su perfil de rendimiento (eficiencia promedio, potencia media, desviación estándar)
- Método del codo y silhouette score para elegir K óptimo
- Visualización con scatter 2D coloreado por cluster

**6b. Detección de Anomalías con Isolation Forest**
- Entrenar por inversor sobre las features de rendimiento (solo horas diurnas)
- Identificar timestamps anómalos (caídas súbitas, lecturas erráticas)
- Visualizar anomalías sobre serie temporal

**6c. DBSCAN (complementario)**
- Comparar resultados con K-Means
- Detectar clusters de forma irregular y puntos de ruido

**6d. Reducción de Dimensionalidad con PCA**
- Reducir las 119 variables numéricas a 2-3 componentes principales
- Visualizar la separación entre inversores en espacio reducido
- Explicar la varianza capturada

#### Celda 7 — Visualizaciones de Calidad (Rúbrica: 10%)
- Todas con títulos, etiquetas, leyendas, paleta profesional
- Mínimo 8-10 gráficas de alta calidad:
  1. Heatmap de correlación
  2. Boxplot comparativo de potencia por inversor
  3. Serie temporal de potencia (año completo, coloreada por inversor)
  4. Curva solar promedio diaria (con banda de confianza)
  5. Scatter de eficiencia por inversor
  6. Clusters en 2D (PCA)
  7. Anomalías sobre serie temporal
  8. Heatmap hora×mes de potencia

#### Celda 8 — Conclusiones del Diagnóstico (Rúbrica: 10%)
- Hallazgos clave (inversores de baja eficiencia, patrones estacionales, anomalías)
- Recomendaciones de mantenimiento
- Transición al análisis predictivo

---

### FASE 2: ANÁLISIS PREDICTIVO

#### Celda 9 — Definición del Problema Predictivo (Rúbrica: 10%)
- **Variable objetivo (Target)**: `ac_power` (potencia AC generada) — **problema de Regresión/Forecasting**
- **Justificación**: Predecir la generación futura de potencia permite planificación de la red eléctrica y detección proactiva de degradación
- **Enfoque**: Series de tiempo con features temporales + comparación supervisada

#### Celda 10 — Preparación de Datos para Modelado
- Train/Test split temporal (80/20): Train = 2017-2022, Test = 2023
- Features: hora, mes, día del año, rolling means, lags (t-1, t-12, t-288)
- Selección de un inversor representativo (inv_01) + modelo agregado

#### Celda 11 — Modelo 1: Random Forest Regressor (Rúbrica: 15% + 20%)
- `RandomForestRegressor(random_state=123)`
- Cross-validation temporal con `TimeSeriesSplit(n_splits=5)`
- `RandomizedSearchCV` para hiperparámetros (n_estimators, max_depth, min_samples_split)
- Métricas: MAE, RMSE, R², MAPE

#### Celda 12 — Modelo 2: Gradient Boosting (sklearn) (Rúbrica: 10% comparación)
- `GradientBoostingRegressor(random_state=123)`
- Misma validación cruzada temporal
- `RandomizedSearchCV` para hiperparámetros
- Comparación directa con Random Forest

> [!NOTE]
> Se usa `GradientBoostingRegressor` de sklearn en lugar de XGBoost porque **xgboost no está instalado** en el entorno actual. Si deseas instalarlo, podemos cambiarlo.

#### Celda 13 — Evaluación y Comparación de Modelos (Rúbrica: 20%)
- Tabla comparativa de métricas (MAE, RMSE, R², MAPE)
- Gráfica de predicciones vs. valores reales (serie temporal)
- Feature importance del mejor modelo
- Residuals plot

#### Celda 14 — Interpretación de Resultados (Rúbrica: 10%)
- Significado práctico de las predicciones
- Limitaciones del modelo
- Posibles mejoras y work futuro

#### Celda 15 — Conclusiones Generales (Rúbrica: 5%)
- Resumen ejecutivo del proyecto completo
- Metodología aplicada
- Hallazgos principales y valor para el negocio

---

## ⚙️ Entorno y Dependencias

| Paquete | Estado |
|---|---|
| pandas | ✅ Instalado |
| numpy | ✅ Instalado |
| matplotlib | ✅ Instalado |
| seaborn | ✅ Instalado |
| scikit-learn | ✅ Instalado |
| scipy | ✅ Instalado |
| plotly | ✅ Instalado |
| xgboost | ❌ No instalado (usaremos GradientBoosting de sklearn) |

---

## Plan de Verificación

### Ejecución Automatizada
- Cada celda se ejecutará secuencialmente para confirmar que no hay errores
- Se verificará que `random_state=123` está en todo código con aleatoriedad
- Se revisará que todas las gráficas tengan títulos, ejes y leyendas

### Validación de Calidad
- Rúbrica Diagnóstico: verificar que cada criterio tenga cobertura explícita
- Rúbrica Predictivo: verificar que se comparen ≥2 modelos con métricas completas
- Revisar que las justificaciones sean párrafos completos, no frases sueltas
