# GUÍA DOCENTE — MÓDULO III
## Modelo Predictivo Aplicado al Rendimiento de Clientes y Negocios
**Diplomado en Inteligencia de Datos y Analítica**
**Universidad Autónoma Tomás Frías (UATF)**

---

> **Perfil del estudiante:** Ingeniería Comercial (pregrado y profesionales en ejercicio).
> **Enfoque metodológico:** Top-Down + Método del Caso. Los modelos se enseñan como *caja negra útil*: qué datos entran, qué predicciones salen y cómo se traduce en decisiones de negocio.
> **Plataforma:** Google Colab (Python). No se requiere instalación local.

---

## 1. INFORMACIÓN GENERAL

| Campo | Detalle |
|---|---|
| Módulo | III — Modelo Predictivo Aplicado al Rendimiento de Clientes y Negocios |
| Duración | 12 sesiones |
| Carga horaria estimada | 36 horas (3 h/sesión) |
| Modalidad | Presencial / Virtual sincrónico |
| Herramienta principal | Google Colab + Python (pandas, scikit-learn, prophet) |
| Docente | Ing. Comercial / Analítica de Datos |

---

## 2. COMPETENCIAS A DESARROLLAR

Al finalizar el módulo, el estudiante será capaz de:

1. **Seleccionar** el modelo predictivo adecuado según el problema de negocio.
2. **Ejecutar** flujos de Machine Learning en Google Colab usando bloques guiados.
3. **Interpretar** los resultados del modelo y traducirlos a recomendaciones ejecutivas.
4. **Cuantificar** el impacto potencial de las predicciones en KPIs de negocio (ROI, churn rate, LTV, ticket promedio).
5. **Construir** escenarios futuros (What-if Analysis) para la toma de decisiones gerenciales.

---

## 3. ESTRUCTURA DE 12 SESIONES

### BLOQUE A — FUNDAMENTOS Y PREDICCIÓN DE DEMANDA (Sesiones 1–3)

---

#### SESIÓN 1 — El Cerebro Predictivo: Introducción a los Modelos Predictivos en Negocios

**Objetivo:** Que el estudiante comprenda qué es un modelo predictivo, para qué sirve y cómo encaja en la estrategia de una empresa.

**Contenidos:**
- ¿Qué es Machine Learning y qué NO es?
- Diferencia entre análisis descriptivo, diagnóstico, predictivo y prescriptivo.
- Mapa de modelos del módulo: una mirada panorámica.
- Anatomía de un proyecto predictivo: datos → modelo → predicción → decisión → dinero.

**Caso de negocio:** *"Si hubiera sabido que ese cliente se iba a ir…"* — Caso introductorio de churn en telecomunicaciones.

**Actividad en Colab:** Exploración libre de un dataset de clientes (ventas, región, productos). Análisis descriptivo con pandas.

**Notas pedagógicas para el docente:**
> Evitar formalismo matemático en esta sesión. El objetivo es generar curiosidad y conectar con la realidad de los estudiantes (muchos ya trabajan en empresas). Preguntar: *¿Tu empresa toma decisiones basadas en datos o en intuición?*

**Recursos:** Notebook Colab S01_introduccion.ipynb · Diapositivas conceptuales.

---

#### SESIÓN 2 — Regresión Lineal: Predecir Ventas y Resultados Continuos

**Objetivo:** Aplicar regresión lineal para pronosticar una variable numérica de negocio.

**Contenidos:**
- Concepto de regresión: *"¿Cuánto venderé el próximo mes?"*
- Variables predictoras (features) vs. variable objetivo (target).
- Interpretación del coeficiente: *"Por cada Bs. 100 de inversión en publicidad, las ventas suben Bs. 320."*
- Métricas de evaluación: MAE, RMSE, R² — explicados en lenguaje de negocio.
- Limitaciones del modelo lineal.

**Caso de negocio:** Predicción de ventas mensuales de una distribuidora en función de inversión publicitaria, número de vendedores y estacionalidad.

**Actividad en Colab:** Entrenamiento del primer modelo de regresión lineal. Interpretación de coeficientes. Cálculo de impacto en ventas.

**Notas pedagógicas:**
> Insistir en la interpretabilidad: el R² no es "la nota del modelo", es "cuánto de la variación en ventas explica el modelo". Usar el ejemplo de predecir el precio de un auto.

**Recursos:** Notebook S02_regresion_lineal.ipynb · Dataset ventas_distribuidora.csv

---

#### SESIÓN 3 — Series de Tiempo con Prophet: Pronóstico de Demanda y Estacionalidad

**Objetivo:** Pronosticar series temporales de negocio (ventas, demanda, tráfico) incorporando estacionalidad.

**Contenidos:**
- ¿Qué es una serie de tiempo? Tendencia + estacionalidad + ruido.
- Prophet de Meta: filosofía "plug & play" para ingenieros comerciales.
- Parámetros clave: `changepoints`, `seasonality_mode`.
- Visualización del pronóstico e intervalos de confianza.
- Introducción a ARIMA (conceptual, sin profundización matemática).

**Caso de negocio:** Pronóstico de demanda de una cadena de tiendas de retail para planificar inventario en temporadas altas.

**Actividad en Colab:** Entrenamiento de modelo Prophet con datos reales de ventas diarias. Generación de forecast a 90 días. Exportación de resultados a Excel.

**Notas pedagógicas:**
> Prophet es ideal para este perfil porque abstrae la complejidad matemática. Enfocarse en la lectura del gráfico de forecast y en cómo el gerente de compras usaría esa predicción.

**Recursos:** Notebook S03_prophet_series_tiempo.ipynb · Dataset ventas_diarias_retail.csv

---

### BLOQUE B — CONOCIENDO Y RETENIENDO AL CLIENTE (Sesiones 4–6)

---

#### SESIÓN 4 — Modelos de Churn: Predecir la Fuga de Clientes

**Objetivo:** Construir un modelo que identifique clientes en riesgo de abandonar antes de que se vayan.

**Contenidos:**
- ¿Qué es el churn y cuánto cuesta perder un cliente?
- Regresión logística: del número continuo a la probabilidad (0 a 1).
- Variables que predicen el churn: frecuencia de compra, quejas, tiempo sin comprar.
- Métricas de clasificación: Accuracy, Precisión, Recall, AUC-ROC — en lenguaje de negocio.
- Umbral de decisión: *"¿A partir de qué probabilidad activo una campaña de retención?"*

**Caso de negocio:** Empresa de servicios de internet — modelo de churn para activar descuentos preventivos solo a los clientes en riesgo real, optimizando el presupuesto de retención.

**Actividad en Colab:** Entrenamiento de modelo de regresión logística. Ranking de clientes por probabilidad de churn. Cálculo del ahorro potencial en retención.

**Notas pedagógicas:**
> El estudiante debe entender que el Recall importa más que la Accuracy en churn (es peor no detectar un cliente que se va que "desperdiciar" una oferta en uno que se queda). Usar la analogía del test médico.

**Recursos:** Notebook S04_churn_regresion_logistica.ipynb · Dataset clientes_telecom.csv

---

#### SESIÓN 5 — Segmentación RFM Predictiva y Clustering con K-Means

**Objetivo:** Segmentar la base de clientes de forma inteligente para personalizar estrategias comerciales.

**Contenidos:**
- Análisis RFM: Recency, Frequency, Monetary — el estándar de oro del marketing analítico.
- RFM Predictivo: incorporar probabilidad futura al análisis clásico.
- K-Means Clustering: agrupación sin etiquetas.
- Elección del número de clusters: método del codo.
- Interpretación y bautizo de segmentos: *"Champions", "En riesgo", "Hibernando"*.

**Caso de negocio:** Empresa de e-commerce — segmentación de 50.000 clientes para diseñar campañas de email diferenciadas por segmento.

**Actividad en Colab:** Cálculo de RFM. Clustering K-Means. Visualización de segmentos. Diseño de estrategia por segmento (tabla resumen ejecutivo).

**Notas pedagógicas:**
> El poder de esta sesión está en el paso final: que los estudiantes "bauticen" los clusters y propongan una acción comercial para cada uno. Esto ancla el modelo en decisiones reales.

**Recursos:** Notebook S05_rfm_kmeans.ipynb · Dataset transacciones_ecommerce.csv

---

#### SESIÓN 6 — Customer Lifetime Value (CLV): ¿Cuánto Vale Realmente un Cliente?

**Objetivo:** Calcular y predecir el valor futuro de cada cliente para priorizar inversiones de adquisición y retención.

**Contenidos:**
- Concepto de CLV: valor presente de los flujos futuros de un cliente.
- CLV histórico vs. CLV predictivo.
- Modelo BG/NBD + Gamma-Gamma para CLV probabilístico.
- Segmentación por CLV: los clientes no son iguales, no deberían recibir el mismo trato.
- ROI de adquisición: *"¿Cuánto puedo gastar en captar un cliente nuevo?"*

**Caso de negocio:** Banco retail — priorización de esfuerzo comercial según CLV proyectado a 24 meses.

**Actividad en Colab:** Cálculo de CLV con librería `lifetimes`. Ranking de clientes por valor futuro. Definición de presupuesto máximo de adquisición.

**Notas pedagógicas:**
> Conectar con finanzas: el CLV es el VPN de un cliente. Si el estudiante ya sabe matemáticas financieras, esto resuena inmediatamente.

**Recursos:** Notebook S06_clv_lifetimes.ipynb · Dataset historial_compras.csv

---

### BLOQUE C — MAXIMIZANDO EL VALOR DEL CLIENTE (Sesiones 7–9)

---

#### SESIÓN 7 — Modelos de Propensión: Cross-selling y Up-selling Inteligente

**Objetivo:** Identificar qué producto adicional tiene mayor probabilidad de ser comprado por cada cliente.

**Contenidos:**
- ¿Qué es un modelo de propensión?
- Construcción del target variable: compró/no compró el producto X.
- Features relevantes: historial de compras, demografía, canal de adquisición.
- Priorización de la fuerza de ventas con scoring de propensión.
- Diferencia entre cross-selling (venta cruzada) y up-selling (venta de mayor valor).

**Caso de negocio:** Banco — modelo de propensión para ofrecer tarjeta de crédito a clientes con cuenta de ahorro (incremento del ARPU).

**Actividad en Colab:** Entrenamiento de modelo de clasificación (Random Forest). Generación de lista priorizada de prospectos para el equipo comercial.

**Notas pedagógicas:**
> Enfatizar el impacto práctico: la fuerza de ventas llama primero a los 200 clientes con mayor score, no a los 2.000. Eso es eficiencia comercial medible.

**Recursos:** Notebook S07_propension_crosssell.ipynb · Dataset cartera_clientes_banco.csv

---

#### SESIÓN 8 — Predictive Lead Scoring: Calificar Prospectos con Machine Learning

**Objetivo:** Construir un sistema automático de puntuación de prospectos para priorizar el pipeline comercial.

**Contenidos:**
- Lead Scoring tradicional vs. predictivo.
- Variables de comportamiento digital: visitas web, descargas, emails abiertos.
- Variables firmográficas: industria, tamaño de empresa, cargo del contacto.
- Integración conceptual con CRM.
- Métricas de negocio: tasa de conversión, tiempo de ciclo de venta.

**Caso de negocio:** Empresa SaaS B2B — modelo de lead scoring para que el equipo comercial enfoque su tiempo en los prospectos con mayor probabilidad de cierre.

**Actividad en Colab:** Construcción de modelo de scoring. Categorización de leads en Hot / Warm / Cold. Simulación de impacto en conversión.

**Notas pedagógicas:**
> Esta sesión conecta directamente con la realidad del estudiante de Ingeniería Comercial que trabaja en ventas B2B. El modelo les da superpoderes al equipo de ventas.

**Recursos:** Notebook S08_lead_scoring.ipynb · Dataset leads_crm.csv

---

#### SESIÓN 9 — Sistemas de Recomendación y Elasticidad de Precio Dinámica

**Objetivo:** Implementar recomendaciones personalizadas y modelos de precio óptimo.

**Contenidos:**

**Parte A — Sistemas de Recomendación:**
- Filtrado colaborativo: *"Clientes como tú también compraron..."*
- Filtrado basado en contenido: *"Porque compraste X, te recomendamos Y."*
- Implementación simplificada con scikit-surprise o similitud de coseno.
- Casos de uso: e-commerce, streaming, banca.

**Parte B — Elasticidad de Precio Dinámica:**
- Concepto de elasticidad precio-demanda.
- Modelo de regresión para estimar elasticidad.
- Precio óptimo para maximizar ingresos vs. para maximizar volumen.
- Dynamic Pricing: cómo lo usan Uber, Amazon y aerolíneas.

**Caso de negocio:** Tienda de retail online — motor de recomendación para incrementar ticket promedio + optimización de precios en categorías clave.

**Actividad en Colab:** Implementación de recomendador por similitud. Cálculo de elasticidad y precio óptimo para 3 categorías de productos.

**Recursos:** Notebook S09_recomendacion_precios.ipynb · Dataset ventas_catalogo.csv

---

### BLOQUE D — ESTRATEGIA PREDICTIVA Y OPTIMIZACIÓN (Sesiones 10–12)

---

#### SESIÓN 10 — Modelos de Clasificación Avanzada: Random Forest y Gradient Boosting

**Objetivo:** Dominar los algoritmos de clasificación más usados en la industria y entender cuándo usarlos.

**Contenidos:**
- Árboles de decisión: el modelo más intuitivo.
- Random Forest: la sabiduría de la multitud.
- Gradient Boosting (XGBoost / LightGBM): el campeón de las competencias de datos.
- Comparativa de performance entre modelos.
- Feature Importance: *"¿Qué variable impacta más en la predicción?"*
- Evitar overfitting: validación cruzada y técnicas de regularización (conceptual).

**Caso de negocio:** Aseguradora — modelo de clasificación de riesgo crediticio para aprobación de créditos con menor tasa de morosidad.

**Actividad en Colab:** Comparación de tres modelos (Regresión Logística, Random Forest, XGBoost). Selección del mejor modelo. Análisis de feature importance.

**Recursos:** Notebook S10_clasificacion_avanzada.ipynb · Dataset solicitudes_credito.csv

---

#### SESIÓN 11 — What-if Analysis y Construcción de Escenarios Futuros

**Objetivo:** Usar modelos predictivos para simular escenarios estratégicos y fundamentar decisiones ejecutivas.

**Contenidos:**
- ¿Qué es el What-if Analysis en el contexto predictivo?
- Simulación de escenarios: optimista, base y pesimista.
- Análisis de sensibilidad: *"¿Qué pasa si la retención de clientes mejora un 5%?"*
- Modelos de optimización financiera: maximización de ingresos sujeta a restricciones.
- Dashboard ejecutivo de predicciones: cómo presentar resultados a la gerencia.
- Conexión entre predicción y planeación estratégica.

**Caso de negocio:** Empresa de consumo masivo — simulación del impacto en utilidades de tres escenarios de precio, promoción y retención de clientes para el próximo año fiscal.

**Actividad en Colab:** Construcción de simulador de escenarios interactivo con `ipywidgets`. Generación de reporte ejecutivo en PDF/Excel.

**Notas pedagógicas:**
> Esta es una de las sesiones más importantes del módulo. Conecta todo lo aprendido con la toma de decisiones gerenciales. El estudiante debe salir capaz de presentar un "Business Case predictivo" ante un directorio.

**Recursos:** Notebook S11_whatif_escenarios.ipynb · Plantilla reporte ejecutivo.

---

#### SESIÓN 12 — Proyecto Final: Presentación de Modelo Predictivo Aplicado

**Objetivo:** Integrar los conocimientos del módulo en un proyecto predictivo completo con impacto de negocio cuantificado.

**Contenidos:**
- Revisión y defensa de proyectos finales.
- Rúbrica de evaluación (ver Sección 5).
- Retroalimentación colectiva.
- Buenas prácticas para presentar modelos predictivos a audiencias no técnicas.
- Próximos pasos: ¿Cómo implementar esto en mi empresa?

**Formato de presentación:** 10–12 minutos por grupo + 5 minutos de preguntas.

**Estructura sugerida del proyecto:**
1. Problema de negocio y objetivo predictivo.
2. Dataset utilizado y proceso de preparación.
3. Modelo seleccionado y justificación.
4. Resultados: métricas técnicas + impacto en KPIs de negocio.
5. Recomendaciones ejecutivas y próximos pasos.

---

## 4. METODOLOGÍA DOCENTE

### Principios guía

- **Top-Down:** Empezar siempre por el problema de negocio, nunca por la fórmula matemática.
- **Método del Caso:** Cada sesión tiene un caso empresarial real o realista como hilo conductor.
- **Caja Negra Útil:** Los algoritmos se enseñan por su utilidad, no por su derivación matemática.
- **Aprendizaje activo:** El 40% de cada sesión es trabajo en Colab, no exposición magistral.

### Estructura de cada sesión (3 horas)

| Bloque | Duración | Actividad |
|---|---|---|
| Apertura | 15 min | Caso de negocio disparador. Pregunta reflexiva. |
| Marco conceptual | 45 min | Explicación Top-Down del modelo. Analogías y ejemplos. |
| Demo en Colab | 30 min | El docente ejecuta el notebook en vivo. |
| Práctica guiada | 60 min | Los estudiantes ejecutan el notebook con sus datos. |
| Cierre ejecutivo | 30 min | ¿Qué decisión de negocio tomarías con este resultado? |

### Sobre Google Colab
- Compartir los notebooks con acceso de **visualización y copia**.
- Usar datasets limpios y realistas (evitar errores frustrantes en la primera ejecución).
- Estructurar el notebook con celdas de texto explicativo antes de cada bloque de código.
- Incluir una celda de "interpretación ejecutiva" al final de cada análisis.

---

## 5. EVALUACIÓN

### Distribución de la nota

| Componente | Peso | Descripción |
|---|---|---|
| Participación activa | 10% | Calidad de aportes en los casos de negocio. |
| Laboratorios en Colab | 30% | Entrega de 4 notebooks completados (uno por bloque). |
| Análisis de caso intermedio | 20% | Sesión 6: análisis escrito de un caso de negocio con modelo aplicado. |
| Proyecto final grupal | 40% | Presentación sesión 12 según rúbrica. |

### Rúbrica del Proyecto Final (40 puntos)

| Criterio | Excelente (4) | Bueno (3) | Suficiente (2) | Insuficiente (1) |
|---|---|---|---|---|
| Definición del problema de negocio | Problema claro, relevante y bien acotado | Problema claro pero genérico | Problema vago | No hay definición |
| Calidad del dataset y preparación | Datos limpios, variables bien seleccionadas | Datos adecuados con observaciones | Datos básicos | Datos inadecuados |
| Selección y justificación del modelo | Modelo idóneo con justificación estratégica | Modelo adecuado | Modelo aplicado sin justificación | Modelo inadecuado |
| Interpretación de resultados | KPIs de negocio cuantificados con impacto financiero | Resultados interpretados en lenguaje de negocio | Resultados técnicos sin traducción | Solo métricas sin interpretación |
| Recomendaciones ejecutivas | Accionables, priorizadas y con ROI estimado | Accionables y claras | Generales | Ausentes o no aplicables |
| Presentación y comunicación | Narrativa clara, visual y orientada a decisiones | Clara y organizada | Básica | Confusa o incompleta |
| Trabajo en equipo y profundidad | Evidencia de análisis propio y crítico | Trabajo sólido | Trabajo básico | Trabajo superficial |

*Escala: 40 pts = 100%. Nota mínima aprobatoria: 60% (24/40 pts).*

---

## 6. RECURSOS Y MATERIALES

### Por sesión
Cada sesión cuenta con:
- Notebook de Google Colab (.ipynb) — ejecutable y comentado.
- Dataset en formato .csv — limpio y listo para usar.
- Diapositivas de marco conceptual (formato ejecutivo).
- Caso de negocio en PDF (1–2 páginas).

### Bibliografía de referencia

- **Provost, F. & Fawcett, T.** (2013). *Data Science for Business*. O'Reilly Media.
- **James, G. et al.** (2021). *An Introduction to Statistical Learning*. Springer. *(Versión PDF gratuita disponible en ISLR.org)*
- **Gallo, A.** (2016). *A Refresher on Regression Analysis*. Harvard Business Review.
- **Hardie, B.G.S. & Fader, P.S.** Modelado BG/NBD para CLV. Wharton School.
- Documentación oficial: [scikit-learn.org](https://scikit-learn.org) · [facebook.github.io/prophet](https://facebook.github.io/prophet)

### Herramientas
- Google Colab: [colab.research.google.com](https://colab.research.google.com)
- Google Drive: para almacenamiento de datasets y notebooks.
- Cuenta de Google (gratuita) — único requisito técnico.

---

## 7. CRONOGRAMA RESUMEN

| Sesión | Bloque | Tema | Modelo Principal |
|---|---|---|---|
| 1 | A | Introducción al pensamiento predictivo | Exploración de datos |
| 2 | A | Regresión Lineal — Predicción de ventas | Regresión Lineal |
| 3 | A | Series de tiempo — Pronóstico de demanda | Prophet / ARIMA |
| 4 | B | Churn — Fuga de clientes | Regresión Logística |
| 5 | B | Segmentación RFM y Clustering | K-Means |
| 6 | B | Customer Lifetime Value | BG/NBD + Gamma-Gamma |
| 7 | C | Propensión — Cross-selling y Up-selling | Random Forest |
| 8 | C | Lead Scoring Predictivo | Clasificación binaria |
| 9 | C | Recomendación y Elasticidad de Precio | Filtrado colaborativo + Regresión |
| 10 | D | Clasificación Avanzada: RF y XGBoost | Random Forest / XGBoost |
| 11 | D | What-if Analysis y Escenarios Futuros | Simulación + Optimización |
| 12 | D | Proyecto Final — Presentación y defensa | Integrador |

---

## 8. RECOMENDACIONES FINALES AL DOCENTE

- **Nunca empieces con la fórmula.** Siempre empieza con la pregunta de negocio.
- **Celebra los errores de Colab.** Un error en el código es una oportunidad para enseñar pensamiento analítico.
- **Pide ROI en cada sesión.** Al final de cada práctica, pregunta: *"¿Cuánto dinero podría ahorrar o ganar la empresa usando este modelo?"*
- **Usa ejemplos del contexto boliviano.** Empresas de telecomunicaciones, banca, retail, agropecuarias. Los datos locales conectan más.
- **Los datos importan tanto como el modelo.** Dedica tiempo a la calidad del dataset; un modelo brillante con datos sucios fracasa.
- **El objetivo final es el "cerebro predictivo":** que el estudiante, al ver un problema de negocio, piense espontáneamente en qué modelo podría resolverlo.

---

*Documento elaborado para uso exclusivo del cuerpo docente del Diplomado en Inteligencia de Datos y Analítica — UATF.*
*Versión: 1.0 — Mayo 2026*
