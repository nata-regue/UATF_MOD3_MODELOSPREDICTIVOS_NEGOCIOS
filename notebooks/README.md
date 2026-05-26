# 📊 Módulo III — Modelos Predictivos para Negocios
## Guía de Notebooks Jupyter

Bienvenido al repositorio de materiales del **Módulo III**. Aquí encontrarás todos los notebooks organizados por bloque y sesión.

---

## ¿Cómo abrir los notebooks?

> **Requisito:** Solo necesitas una cuenta de Google. No se requiere instalar nada.

1. Descarga el archivo `.ipynb` que necesitas
2. Ve a [Google Colab](https://colab.research.google.com)
3. Haz clic en **Archivo → Subir notebook**
4. Selecciona el archivo descargado

---

## Los 3 tipos de notebook por sesión

| Archivo | ¿Para quién? | ¿Cuándo usarlo? |
|---------|-------------|-----------------|
| `_docente.ipynb` | Docente | Para proyectar en clase — contiene código completo y notas pedagógicas |
| `_estudiante_actividad.ipynb` | Estudiante | Para completar **durante** la clase — tiene celdas vacías con consignas |
| `_estudiante_solucion.ipynb` | Estudiante | Para consultar **después** de clase — muestra la solución completa |

---

## Estructura del módulo

### 🔵 Bloque A — Fundamentos y Predicción de Demanda
| # | Sesión | Carpeta |
|---|--------|---------|
| 01 | Introducción a Modelos Predictivos | [sesion_01_introduccion_modelos_predictivos/](bloque_A_fundamentos/sesion_01_introduccion_modelos_predictivos/) |
| 02 | Regresión Lineal | [sesion_02_regresion_lineal/](bloque_A_fundamentos/sesion_02_regresion_lineal/) |
| 03 | Series de Tiempo con Prophet | [sesion_03_series_de_tiempo_prophet/](bloque_A_fundamentos/sesion_03_series_de_tiempo_prophet/) |

### 🟢 Bloque B — Conociendo y Reteniendo al Cliente
| # | Sesión | Carpeta |
|---|--------|---------|
| 04 | Modelos de Churn | [sesion_04_modelos_churn/](bloque_B_cliente/sesion_04_modelos_churn/) |
| 05 | Segmentación RFM + K-Means | [sesion_05_segmentacion_rfm_kmeans/](bloque_B_cliente/sesion_05_segmentacion_rfm_kmeans/) |
| 06 | Customer Lifetime Value | [sesion_06_customer_lifetime_value/](bloque_B_cliente/sesion_06_customer_lifetime_value/) |

### 🟡 Bloque C — Maximizando el Valor del Cliente
| # | Sesión | Carpeta |
|---|--------|---------|
| 07 | Propensión: Cross-selling y Up-selling | [sesion_07_propension_crossselling_upselling/](bloque_C_valor/sesion_07_propension_crossselling_upselling/) |
| 08 | Predictive Lead Scoring | [sesion_08_lead_scoring_predictivo/](bloque_C_valor/sesion_08_lead_scoring_predictivo/) |
| 09 | Recomendación + Dynamic Pricing | [sesion_09_recomendacion_dynamic_pricing/](bloque_C_valor/sesion_09_recomendacion_dynamic_pricing/) |

### 🔴 Bloque D — Estrategia Predictiva y Optimización
| # | Sesión | Carpeta |
|---|--------|---------|
| 10 | Clasificación Avanzada: Random Forest + XGBoost | [sesion_10_clasificacion_avanzada_rf_xgboost/](bloque_D_estrategia/sesion_10_clasificacion_avanzada_rf_xgboost/) |
| 11 | What-if Analysis y Escenarios | [sesion_11_what_if_analisis_escenarios/](bloque_D_estrategia/sesion_11_what_if_analisis_escenarios/) |
| 12 | Preparación Presentación Final | [sesion_12_presentacion_proyecto_final/](bloque_D_estrategia/sesion_12_presentacion_proyecto_final/) |

### 🏆 Bloque E — Proyecto Final
| Archivo | Descripción |
|---------|-------------|
| [proyecto_final_docente.ipynb](bloque_E_proyecto_final/proyecto_final_docente.ipynb) | Proyecto completo resuelto (para el docente) |
| [proyecto_final_estudiante_actividad.ipynb](bloque_E_proyecto_final/proyecto_final_estudiante_actividad.ipynb) | Plantilla con guías para completar (estudiante) |
| [proyecto_final_estudiante_solucion.ipynb](bloque_E_proyecto_final/proyecto_final_estudiante_solucion.ipynb) | Solución completa de referencia (estudiante) |

---

## Librerías utilizadas en el módulo

```python
# Instalar todo lo necesario en Google Colab
!pip install pandas numpy matplotlib seaborn scikit-learn prophet xgboost ipywidgets
```

| Librería | Sesiones | Uso principal |
|----------|----------|---------------|
| `pandas` | Todas | Manipulación de datos |
| `matplotlib` / `seaborn` | Todas | Visualización |
| `scikit-learn` | 02, 04-10 | Modelos de ML |
| `prophet` | 03 | Series de tiempo |
| `xgboost` | 10 | Clasificación avanzada |
| `ipywidgets` | 11 | Simuladores interactivos |

---

## Evaluación del módulo

| Componente | Peso | Descripción |
|-----------|------|-------------|
| Participación en clase | 10% | Actividad en los notebooks de cada sesión |
| Laboratorios Colab | 30% | 4 notebooks entregables (uno por bloque A-D) |
| Análisis de caso (Sesión 6) | 20% | Análisis de CLV con dataset real |
| Proyecto Final (Bloque E) | 40% | Presentación grupal de 10-12 minutos |

---

*Módulo III — Modelos Predictivos para Negocios | Universidad Autónoma Tomás Frías (UATF)*
