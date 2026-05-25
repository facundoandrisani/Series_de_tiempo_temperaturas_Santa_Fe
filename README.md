# Modelado Estocástico y Predicción de Series Temporales Térmicas

## 📋 Descripción del Proyecto
Este repositorio contiene la trilogía completa de Trabajos Prácticos para la asignatura **Minería de Datos y Big Data** de la Licenciatura en Ciencia de Datos. El objetivo central del proyecto es la caracterización estratego-climatológica, el filtrado y el desarrollo de sistemas predictivos estocásticos para la gestión del riesgo meteorológico, tomando como caso de estudio la serie histórica de temperaturas de la **Provincia de Santa Fe**.

El proyecto evoluciona desde los enfoques de descomposición clásicos y algoritmos de suavizado heurísticos, pasando por la estabilización matemática de señales, hasta la validación de arquitecturas estocásticas avanzadas bajo la metodología de Box-Jenkins.

---

## 🛠️ Estructura de la Investigación

El desarrollo se encuentra dividido en tres fases metodológicas incrementales, detalladas a continuación:

### 1. Caracterización Estructural y Suavizado Exponencial (TP1)
* **Objetivo:** Análisis exploratorio clásico de la señal térmica y primera aproximación predictiva.
* **Componentes Clave:** * Evaluación de funciones de momento y estacionariedad.
  * Análisis de Función de Autocorrelación (ACF) y Función de Autocorrelación Parcial (PACF).
  * Modelos de descomposición de señales (Tendencia, Estacionalidad y Residuo).
  * Filtrado y suavizado predictivo mediante el algoritmo de Holt-Winters.

### 2. Estacionarización y Análisis de Raíces Unitarias (TP2)
* **Objetivo:** Transformación matemática de la serie para garantizar condiciones de validez estadística.
* **Componentes Clave:**
  * Remoción de inercia térmica mediante operadores de diferencia estacional ($\nabla_{365}^1$).
  * Pruebas formales de raíces unitarias mediante el contraste de hipótesis KPSS.
  * Análisis geométrico de los correlogramas resultantes para la propuesta inicial de estructuras ARMA.

### 3. Modelado Estocástico Avanzado, Diagnóstico y Forecasting (TP3)
* **Objetivo:** Identificación, estimación, validación y pronóstico ciego de la señal mediante procesos estocásticos de la familia ARIMA.
* **Componentes Clave:**
  * Optimización de hiperparámetros mediante búsqueda en cuadrícula (*Grid Search*).
  * Demostración empírica del teorema de sobrediferenciación.
  * Matriz de contraste entre motores de estimación paramétrica (Mínimos Cuadrados frente a Máxima Verosimilitud vía Filtro de Kalman).
  * Diagnóstico integral de residuos para validación de Ruido Blanco (Ljung-Box, QQ-Plot, Homocedasticidad).
  * Evaluación de la capacidad predictiva *Out-of-Sample* a 60 días medida en la escala real (Grados Celsius) bajo el criterio de MSE mínimo.

---

## 📊 Síntesis de Resultados Clave (TP3)

### Determinación Arquitectónica e Impacto de Varianza
El espacio de búsqueda determinó dos estructuras óptimas para cada familia paramétrica:

| Arquitectura | Configuración ($p,d,q$) | Criterio AIC | Varianza Residual ($\sigma^2$) | Condición Teórica |
| :--- | :---: | :---: | :---: | :--- |
| **ARMA (Óptimo)** | $(2, 0, 3)$ | 7095.7169 | **7.4506** | **Legítimo / Estacionario** |
| **ARIMA (Sobrediferenciado)** | $(3, 1, 3)$ | 7093.7841 | **7.4591** | Ruido Artificial Inyectado |

> ⚠️ **Nota Metodológica:** Aunque el modelo ARIMA exhibió un AIC marginalmente menor, fue descartado debido al incremento en su varianza residual ($\sigma^2$), lo cual constituye una evidencia empírica directa del fenómeno de **sobrediferenciación**.

### Evaluación de Motores de Estimación (Modelado sobre ARMA 2,3)
El contraste de algoritmos para la resolución del problema no lineal arrojó las siguientes métricas en consola:

* **Máxima Verosimilitud (MLE - *Statespace*):** Log-Verosimilitud: `-3540.8585` | Varianza: `7.4506` | Tiempo: `2.24s` *(Ganador por eficiencia asintótica / Cota de Cramér-Rao)*.
* **Mínimos Cuadrados (Hannan-Rissanen):** Log-Verosimilitud: `-3545.0868` | Varianza: `7.4956` | Tiempo: `0.19s` *(Subóptimo por aproximación heurística)*.
* **Método de los Momentos (Yule-Walker):** `Colapso Algebraico` *(Fallo matemático ante la presencia de componentes de Medias Móviles $q>0$)*.

### Capacidad Predictiva Final (Des-diferenciación a Escala Real)
Al someter al modelo validado a una ventana de predicción ciega (*Out-of-Sample*) de $h=60$ días, los resultados frente a la realidad observada fueron:
* **MSE In-Sample:** $7.4122$ $^\circ\text{C}^2$
* **MSE Out-Sample:** $27.8893$ $^\circ\text{C}^2$
* **Error Promedio Diario (RMSE):** $\pm 5.28$ $^\circ\text{C}$

El enfoque estocástico redujo el error de predicción frente al método clásico de Holt-Winters del TP1 (el cual registraba un RMSE de $\pm 6.33$ $^\circ\text{C}$), consolidando la superioridad predictiva de la metodología de Box-Jenkins.
│   └── serie_temperaturas.csv   # Base de datos histórica utilizada
└── README.md                    # El archivo que estás leyendo
