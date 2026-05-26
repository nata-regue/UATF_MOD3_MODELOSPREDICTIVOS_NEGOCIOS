# MÓDULO III — GUÍA DEL ESTUDIANTE
## Modelo Predictivo Aplicado al Rendimiento de Clientes y Negocios
**Diplomado en Inteligencia de Datos y Analítica**
**Universidad Autónoma Tomás Frías (UATF)**

---

> 💡 **¿De qué trata este módulo?**
> Aprenderás a usar herramientas de Machine Learning para predecir el comportamiento de clientes, anticipar la demanda, detectar quién está a punto de irse de tu empresa y optimizar tus precios — todo desde Google Colab, sin instalar nada y sin necesidad de ser programador.

---

## ¿QUÉ APRENDERÁS EN ESTE MÓDULO?

Al terminar las 12 sesiones serás capaz de:

- Seleccionar el modelo predictivo correcto para cada problema de negocio.
- Ejecutar análisis de Machine Learning en Google Colab de forma autónoma.
- Interpretar los resultados de un modelo y traducirlos en recomendaciones ejecutivas.
- Calcular el impacto financiero de implementar un modelo predictivo (ROI, ahorro, incremento de ventas).
- Presentar tus hallazgos ante una gerencia o directorio con argumentos basados en datos.

---

## ¿QUÉ NECESITO PARA EMPEZAR?

| Requisito | Detalle |
|---|---|
| Cuenta de Google | Gratuita — para acceder a Google Colab y Drive |
| Computadora o tablet | Con acceso a internet (no se instala nada) |
| Conocimientos previos | Módulos I y II del diplomado |
| Actitud | Curiosidad y disposición para experimentar con datos |

**No necesitas saber programar.** Los notebooks tienen todo el código listo; tú los ejecutas, lees los resultados y los interpretas.

---

## MAPA DEL MÓDULO — 12 SESIONES EN 4 BLOQUES

```
BLOQUE A          BLOQUE B              BLOQUE C                BLOQUE D
Fundamentos y     Conociendo y          Maximizando el          Estrategia
Predicción de     Reteniendo al         Valor del Cliente       Predictiva
Demanda           Cliente
─────────────     ─────────────────     ─────────────────       ─────────────────
Sesión 1          Sesión 4              Sesión 7                Sesión 10
Introducción      Churn / Fuga          Propensión              Clasificación
                  de Clientes           Cross-selling           Avanzada

Sesión 2          Sesión 5              Sesión 8                Sesión 11
Regresión         Segmentación          Lead Scoring            What-if Analysis
Lineal            RFM + K-Means                                 y Escenarios

Sesión 3          Sesión 6              Sesión 9                Sesión 12
Series de         CLV — Valor del       Recomendación +         Proyecto Final
Tiempo / Prophet  Cliente               Precios Dinámicos
```

---

## PROGRAMA DETALLADO DE SESIONES

---

### BLOQUE A — FUNDAMENTOS Y PREDICCIÓN DE DEMANDA

---

#### SESIÓN 1 — El Cerebro Predictivo: Introducción a los Modelos Predictivos

**¿Para qué sirve esta sesión?**
Entender el panorama completo: qué es un modelo predictivo, cómo encaja en la estrategia de una empresa y qué modelos verás en el módulo.

**Lo que aprenderás:**
- Diferencia entre análisis descriptivo (*¿qué pasó?*), diagnóstico (*¿por qué pasó?*), predictivo (*¿qué pasará?*) y prescriptivo (*¿qué debo hacer?*).
- Anatomía de un proyecto de Machine Learning: datos → modelo → predicción → decisión → impacto.
- Visión general de los 10+ modelos que usarás en el módulo.

**Caso del día:** *"Si hubiera sabido que ese cliente se iba a ir…"* — cómo una empresa de telecomunicaciones redujo su churn en 25% usando predicción.

**Lo que harás en Colab:**
Explorar un dataset real de clientes: ventas por región, productos más comprados, comportamiento en el tiempo. Primer contacto con pandas.

**Pregunta de reflexión:**
> *¿Tu empresa (o la empresa donde trabajas) toma decisiones basadas en datos o en intuición? ¿Qué decisión tomarías diferente si tuvieras una predicción confiable?*

---

#### SESIÓN 2 — Regresión Lineal: ¿Cuánto Venderé el Próximo Mes?

**¿Para qué sirve este modelo?**
Para predecir un número: ventas, utilidades, cantidad de unidades, precio de un producto.

**Lo que aprenderás:**
- Qué es la regresión lineal en términos de negocio (*sin fórmulas complicadas*).
- Cómo interpretar los resultados: *"Por cada Bs. 100 invertidos en publicidad, las ventas suben Bs. 320."*
- Cómo medir si el modelo es bueno: R², MAE y RMSE explicados con ejemplos.
- Cuándo usar regresión lineal y cuándo NO usarla.

**Caso del día:** Una distribuidora quiere predecir sus ventas del próximo trimestre en función de su inversión publicitaria, número de vendedores activos y mes del año.

**Lo que harás en Colab:**
- Entrenar tu primer modelo de regresión lineal.
- Interpretar los coeficientes y decidir qué variable impacta más en las ventas.
- Estimar el incremento en ventas si se aumenta el presupuesto de marketing.

**Entregable de laboratorio:**
Notebook completado con la interpretación ejecutiva: *"El modelo predice que si aumentamos X, las ventas subirán Y. Recomiendo…"*

---

#### SESIÓN 3 — Series de Tiempo con Prophet: Pronóstico de Demanda

**¿Para qué sirve este modelo?**
Para predecir el futuro de cualquier variable que cambia con el tiempo: ventas diarias, demanda mensual, tráfico a tu tienda.

**Lo que aprenderás:**
- Qué es una serie de tiempo y cómo se descompone en tendencia + estacionalidad + ruido.
- Prophet (desarrollado por Meta/Facebook): el modelo de pronóstico más amigable del mercado.
- Cómo generar un forecast a 30, 60 o 90 días con intervalos de confianza.
- Cómo usar el pronóstico para planificar inventario, personal o presupuesto.
- Breve introducción a ARIMA (el clásico estadístico).

**Caso del día:** Una cadena de retail necesita saber cuántas unidades de cada producto pedir para la temporada navideña. Con Prophet, anticipa picos de demanda con 3 meses de anticipación.

**Lo que harás en Colab:**
- Entrenar un modelo Prophet con datos reales de ventas diarias.
- Generar un gráfico de forecast interactivo.
- Exportar el pronóstico a Excel para compartir con el equipo de compras.

---

### BLOQUE B — CONOCIENDO Y RETENIENDO AL CLIENTE

---

#### SESIÓN 4 — Modelos de Churn: Detecta Quién Está a Punto de Irse

**¿Para qué sirve este modelo?**
Para identificar, *antes de que se vayan*, cuáles de tus clientes están en riesgo de abandonar tu empresa.

**Lo que aprenderás:**
- Qué es el churn y cuánto cuesta: *retener un cliente cuesta 5–7 veces menos que captar uno nuevo*.
- Regresión logística: cómo un modelo convierte datos en una probabilidad de 0% a 100%.
- Cómo leer la matriz de confusión: cuántos clientes en riesgo detectaste y cuántos se te escaparon.
- Cómo definir el umbral de acción: *"Ofrezco retención preventiva a todos los clientes con más del 60% de probabilidad de churn."*

**Caso del día:** Una empresa de internet hogareño logra reducir su tasa de churn del 18% al 11% activando descuentos personalizados *solo* para los clientes que el modelo identifica como de alto riesgo. Ahorro: $450.000 al año.

**Lo que harás en Colab:**
- Entrenar un modelo de regresión logística para predecir churn.
- Generar un ranking de tus 100 clientes más propensos a irse.
- Calcular el ahorro en retención si actúas sobre el top 20%.

**Concepto clave que debes dominar:**
> El Recall importa más que la Accuracy en churn: es peor *no detectar* a un cliente que se va que gastar una oferta en uno que se quedaría de todas formas.

---

#### SESIÓN 5 — Segmentación RFM y Clustering K-Means: Divide para Conquistar

**¿Para qué sirve este modelo?**
Para agrupar a tus clientes según su comportamiento real y diseñar estrategias diferenciadas para cada grupo.

**Lo que aprenderás:**
- **Análisis RFM:** Recency (¿cuándo compró por última vez?), Frequency (¿con qué frecuencia compra?), Monetary (¿cuánto gasta?).
- **K-Means Clustering:** algoritmo que agrupa clientes automáticamente por similitud.
- Cómo elegir el número de grupos usando el *método del codo*.
- Cómo nombrar y describir cada segmento: *Champions, Leales, En Riesgo, Hibernando, Perdidos*.
- Cómo diseñar una acción comercial diferente para cada segmento.

**Caso del día:** Una plataforma de e-commerce con 50.000 clientes descubre que solo el 12% de sus clientes genera el 68% de sus ingresos. Con K-Means, diseñan 5 campañas de email distintas y aumentan la tasa de conversión en un 34%.

**Lo que harás en Colab:**
- Calcular el score RFM de cada cliente.
- Aplicar K-Means y visualizar los segmentos en un gráfico.
- Completar la tabla estratégica: *Segmento → Descripción → Acción recomendada → KPI a mejorar.*

---

#### SESIÓN 6 — Customer Lifetime Value (CLV): ¿Cuánto Vale Realmente un Cliente?

**¿Para qué sirve este modelo?**
Para saber cuánto dinero generará cada cliente en el futuro y tomar mejores decisiones de inversión en adquisición y retención.

**Lo que aprenderás:**
- **CLV:** el valor presente de todos los flujos futuros que un cliente generará para tu empresa.
- CLV histórico (lo que ya gastó) vs. CLV predictivo (lo que gastará).
- Cómo usar el CLV para decidir: *"¿Cuánto puedo gastar en publicidad para conseguir un cliente nuevo?"*
- Segmentación por valor futuro: no todos los clientes merecen el mismo esfuerzo de retención.

**Caso del día:** Un banco identifica que el 8% de sus clientes representa el 52% del CLV total proyectado a 2 años. Reorienta su equipo de relación comercial para enfocarse en proteger ese 8%.

**Lo que harás en Colab:**
- Calcular el CLV de cada cliente usando la librería `lifetimes`.
- Generar un ranking de clientes por valor futuro.
- Definir el presupuesto máximo de adquisición para distintos segmentos.

> **Conexión con finanzas:** el CLV es el VPN de un cliente. Si ya sabes calcular el valor presente neto, esto te resultará muy familiar.

---

### BLOQUE C — MAXIMIZANDO EL VALOR DEL CLIENTE

---

#### SESIÓN 7 — Modelos de Propensión: Cross-selling y Up-selling con Datos

**¿Para qué sirve este modelo?**
Para saber qué producto tiene más probabilidad de ser comprado por cada cliente, y así ofrecer lo correcto a quien realmente lo quiere.

**Lo que aprenderás:**
- **Cross-selling:** vender un producto complementario (*"Con tu cuenta de ahorro, ¿te interesa una tarjeta de crédito?"*)
- **Up-selling:** mover al cliente a un producto de mayor valor (*"¿Te upgradeas al plan premium?"*)
- Cómo un modelo de propensión genera una lista priorizada para el equipo comercial.
- Feature Importance: qué características del cliente predicen mejor la compra.

**Caso del día:** Un banco entrena un modelo de propensión para ofrecer seguros de vida a clientes con hipoteca. El equipo de ventas llama primero a los 300 clientes con mayor score, logrando una tasa de conversión del 28% vs. el 4% histórico con llamadas aleatorias.

**Lo que harás en Colab:**
- Entrenar un modelo de clasificación (Random Forest).
- Generar una lista de los 50 clientes con mayor probabilidad de comprar el producto X.
- Calcular el incremento en ingresos proyectado si se implementa el modelo.

---

#### SESIÓN 8 — Predictive Lead Scoring: Prioriza tu Pipeline Comercial

**¿Para qué sirve este modelo?**
Para que tu equipo de ventas sepa en quién enfocarse: los prospectos con mayor probabilidad de convertirse en clientes.

**Lo que aprenderás:**
- Diferencia entre lead scoring manual (*puntaje subjetivo*) y predictivo (*basado en datos reales*).
- Variables que predicen la conversión: comportamiento digital, cargo, industria, tamaño de empresa.
- Categorización de leads: **Hot** (actuar hoy), **Warm** (nutrir), **Cold** (automatizar o descartar).
- Impacto en el ciclo de venta: más cierres en menos tiempo.

**Caso del día:** Una empresa de software B2B implementa lead scoring predictivo y reduce su ciclo de venta promedio de 45 a 28 días, aumentando la tasa de cierre del 12% al 21%.

**Lo que harás en Colab:**
- Construir un modelo de scoring de prospectos.
- Categorizar leads en Hot / Warm / Cold.
- Simular el impacto en ingresos si el equipo comercial trabaja solo el top 30% de leads.

---

#### SESIÓN 9 — Sistemas de Recomendación y Elasticidad de Precio Dinámica

**¿Para qué sirve esta sesión?**
Para aumentar el ticket promedio mediante recomendaciones inteligentes y para fijar el precio que maximiza tus ingresos.

**Parte A — Sistemas de Recomendación:**

Lo que aprenderás:
- Cómo funciona el *"También te puede interesar..."* de Amazon, Netflix o Spotify.
- **Filtrado colaborativo:** *"Clientes como tú también compraron X."*
- **Filtrado por contenido:** *"Porque compraste Y, te recomendamos Z."*
- Cómo implementar un recomendador simple con datos de tu empresa.

**Parte B — Elasticidad de Precio y Dynamic Pricing:**

Lo que aprenderás:
- **Elasticidad precio-demanda:** si subo el precio 10%, ¿cuánto cae la demanda?
- Cómo usar regresión para estimar la elasticidad de tus productos.
- **Precio óptimo:** el punto que maximiza tus ingresos, no solo tu volumen.
- Cómo lo aplican Uber (precios en hora pico), aerolíneas y supermercados.

**Caso del día:** Una tienda online implementa recomendaciones personalizadas e incrementa su ticket promedio en un 19%. Además, ajusta precios dinámicos en 3 categorías y recupera un 11% de margen perdido.

**Lo que harás en Colab:**
- Construir un motor de recomendación por similitud de coseno.
- Calcular la elasticidad de 3 productos y determinar su precio óptimo.

---

### BLOQUE D — ESTRATEGIA PREDICTIVA Y OPTIMIZACIÓN

---

#### SESIÓN 10 — Clasificación Avanzada: Random Forest y XGBoost

**¿Para qué sirve esta sesión?**
Para conocer los modelos de clasificación más potentes de la industria y entender cuándo cada uno brilla.

**Lo que aprenderás:**
- **Árbol de Decisión:** el modelo más intuitivo — *como un diagrama de flujo inteligente*.
- **Random Forest:** *"la sabiduría de la multitud"* — cientos de árboles votando juntos.
- **XGBoost / Gradient Boosting:** el campeón de las competencias de Machine Learning.
- **Feature Importance:** ¿qué variable tiene más peso en la predicción?
- Cómo comparar modelos y elegir el mejor para tu problema.

**Caso del día:** Una aseguradora reduce su tasa de morosidad del 9% al 4.5% usando XGBoost para clasificar solicitudes de crédito, ahorrando $1.2M anuales en provisiones.

**Lo que harás en Colab:**
- Entrenar y comparar 3 modelos de clasificación para un mismo problema.
- Analizar cuáles variables son las más importantes para la predicción.
- Seleccionar el modelo ganador con argumentos de negocio.

---

#### SESIÓN 11 — What-if Analysis: Construye Escenarios Futuros para la Gerencia

**¿Para qué sirve esta sesión?**
Para usar tus modelos predictivos como simuladores estratégicos: *"¿Qué pasa si hago X? ¿Cuánto gano o pierdo?"*

**Lo que aprenderás:**
- **What-if Analysis:** cómo cambiar una variable de entrada y ver el impacto en el resultado.
- Construcción de 3 escenarios: **Optimista**, **Base** y **Pesimista**.
- **Análisis de sensibilidad:** *"Si la retención de clientes mejora un 5%, ¿cuánto suben las utilidades?"*
- Cómo presentar escenarios a un directorio de forma clara y ejecutiva.
- Modelos de optimización financiera: maximizar ingresos respetando restricciones de presupuesto.

**Caso del día:** Una empresa de consumo masivo simula tres escenarios para el próximo año fiscal (sube precios / lanza promoción agresiva / invierte en retención) y cuantifica el impacto en EBITDA de cada uno antes de tomar la decisión.

**Lo que harás en Colab:**
- Construir un simulador interactivo de escenarios.
- Generar un reporte ejecutivo con los resultados.
- Preparar 1 slide de "Business Case predictivo" como práctica para el proyecto final.

---

#### SESIÓN 12 — Proyecto Final: Presentación de tu Modelo Predictivo

**¿De qué se trata?**
Cada grupo presenta un proyecto original que aplica un modelo predictivo a un problema de negocio real, con impacto cuantificado.

**Estructura de la presentación (10–12 minutos):**

1. **Problema de negocio** — ¿Qué decisión querías mejorar?
2. **Datos** — ¿Qué información usaste? ¿Cómo la preparaste?
3. **Modelo** — ¿Qué modelo elegiste y por qué?
4. **Resultados** — ¿Qué predice el modelo? ¿Qué tan bueno es?
5. **Impacto en el negocio** — ¿Cuánto dinero se puede ahorrar o ganar?
6. **Recomendaciones ejecutivas** — ¿Qué debería hacer la empresa?

---

## EVALUACIÓN

### ¿Cómo serás evaluado?

| Componente | Peso | ¿Qué debes entregar? |
|---|---|---|
| Participación en clase | 10% | Aportes activos en los casos de negocio de cada sesión. |
| Laboratorios en Colab | 30% | 4 notebooks completados (uno por bloque, a elegir). |
| Análisis de caso intermedio | 20% | Análisis escrito de 1–2 páginas — Sesión 6. |
| Proyecto final grupal | 40% | Presentación de 10–12 min en Sesión 12. |

### Lo que se evalúa en el proyecto final

El criterio central no es la complejidad técnica del código, sino **la calidad de la decisión de negocio que sustenta el modelo.** Se valora:

- Claridad en la definición del problema.
- Coherencia en la elección del modelo.
- Capacidad de traducir resultados técnicos a lenguaje ejecutivo.
- Cuantificación del impacto: ROI, ahorro, incremento de ingresos.
- Calidad de las recomendaciones.

---

## HERRAMIENTAS QUE USARÁS

### Google Colab
- Acceso: [colab.research.google.com](https://colab.research.google.com)
- Es como Google Docs, pero para código Python.
- No instalarás nada en tu computadora.
- Todo el código estará listo — solo necesitas ejecutarlo, leer los resultados e interpretarlos.

### Python (librerías principales)
No necesitas aprenderlas de memoria, pero es bueno que sepas para qué sirve cada una:

| Librería | ¿Para qué la usamos? |
|---|---|
| `pandas` | Manejar tablas de datos (como Excel en Python) |
| `scikit-learn` | Modelos de Machine Learning (regresión, clasificación, clustering) |
| `prophet` | Pronóstico de series de tiempo |
| `lifetimes` | Cálculo de Customer Lifetime Value |
| `matplotlib` / `seaborn` | Gráficos y visualizaciones |
| `xgboost` | Clasificación avanzada con Gradient Boosting |

---

## CRONOGRAMA DE 12 SESIONES

| Sesión | Tema | Modelo | Lo que llevarás a tu empresa |
|---|---|---|---|
| 1 | Introducción al pensamiento predictivo | Exploración de datos | Marco mental para pensar en datos |
| 2 | Regresión Lineal | Regresión Lineal | Forecast de ventas / ingresos |
| 3 | Series de Tiempo | Prophet / ARIMA | Pronóstico de demanda a 90 días |
| 4 | Churn — Fuga de Clientes | Regresión Logística | Lista de clientes en riesgo |
| 5 | Segmentación RFM y Clustering | K-Means | Mapa de segmentos de clientes |
| 6 | Customer Lifetime Value | BG/NBD + Gamma-Gamma | Ranking de clientes por valor futuro |
| 7 | Propensión — Cross/Up-selling | Random Forest | Lista priorizada para ventas |
| 8 | Lead Scoring Predictivo | Clasificación binaria | Pipeline comercial optimizado |
| 9 | Recomendación + Precios Dinámicos | Filtrado colaborativo + Regresión | Motor de recomendación + precio óptimo |
| 10 | Clasificación Avanzada | Random Forest / XGBoost | Modelo de riesgo o aprobación |
| 11 | What-if Analysis y Escenarios | Simulación + Optimización | Business Case predictivo |
| 12 | Proyecto Final | Integrador | Tu primer modelo en producción |

---

## GLOSARIO DE TÉRMINOS CLAVE

| Término | Definición en lenguaje de negocio |
|---|---|
| **Modelo predictivo** | Una "máquina de predicciones" entrenada con datos históricos para estimar lo que pasará. |
| **Feature / Variable predictora** | Los datos de entrada del modelo: ej. edad, historial de compras, frecuencia de visita. |
| **Target / Variable objetivo** | Lo que queremos predecir: ventas futuras, probabilidad de churn, CLV. |
| **Accuracy** | % de predicciones correctas del modelo. |
| **Recall** | De todos los casos positivos reales, ¿cuántos detectó el modelo? (Importa en churn y fraude.) |
| **R²** | Cuánto de la variación en el target explica el modelo. 1.0 = perfecto; 0 = no explica nada. |
| **Overfitting** | El modelo "memoriza" los datos históricos pero falla con datos nuevos. |
| **Clustering** | Agrupación automática de elementos por similitud, sin etiquetas previas. |
| **Churn** | Tasa de abandono o fuga de clientes. |
| **CLV** | Customer Lifetime Value — valor financiero futuro proyectado de un cliente. |
| **RFM** | Recency, Frequency, Monetary — tres dimensiones para analizar el valor de un cliente. |
| **Lead Scoring** | Sistema de puntuación de prospectos según su probabilidad de convertirse en clientes. |
| **Elasticidad precio** | Cuánto cae la demanda cuando sube el precio en 1%. |
| **What-if Analysis** | Simulación de escenarios: ¿qué pasa si cambio X? |
| **Feature Importance** | Ranking de variables según cuánto influyen en la predicción del modelo. |
| **Random Forest** | Modelo de Machine Learning que combina cientos de árboles de decisión para mayor precisión. |
| **XGBoost** | Algoritmo de clasificación de alto rendimiento, campeón en competencias de datos. |
| **Prophet** | Librería de Meta para pronóstico de series de tiempo, optimizada para datos de negocio. |
| **Dynamic Pricing** | Estrategia de precios que se ajusta en tiempo real según la demanda. |

---

## CONSEJOS PARA SACARLE EL MÁXIMO AL MÓDULO

1. **No te preocupes por el código.** Está listo. Tu trabajo es entender *qué hace* y *qué significa el resultado*.
2. **Conecta cada modelo con tu empresa.** En cada sesión pregúntate: *¿Qué problema de mi empresa podría resolver esto?*
3. **El ROI es tu norte.** Si no puedes estimar cuánto dinero genera o ahorra el modelo, el análisis está incompleto.
4. **Empieza el proyecto final desde la Sesión 3.** No esperes a la última semana.
5. **Haz preguntas.** Un ingeniero comercial que hace preguntas de negocio sobre los modelos aprende 3 veces más rápido.
6. **Guarda tus notebooks.** Serán tu portafolio de herramientas analíticas para tu trabajo profesional.

---

## MATERIALES POR SESIÓN

Cada sesión incluye:
- **Notebook Google Colab** — código listo para ejecutar, con instrucciones paso a paso.
- **Dataset en CSV** — datos limpios y listos para usar.
- **Diapositivas** — marco conceptual de la sesión.
- **Caso de negocio** — historia real o realista que da contexto al modelo.

Los materiales se comparten antes de cada sesión a través del Drive del diplomado.

---

## RECURSOS DE APOYO

- **Google Colab:** [colab.research.google.com](https://colab.research.google.com)
- **Documentación pandas (español):** [pandas.pydata.org](https://pandas.pydata.org)
- **Prophet:** [facebook.github.io/prophet](https://facebook.github.io/prophet)
- **scikit-learn:** [scikit-learn.org](https://scikit-learn.org)
- **Libro recomendado (gratuito en PDF):** *An Introduction to Statistical Learning* — [islr.org](https://www.statlearning.com)

---

*Documento elaborado para los estudiantes del Diplomado en Inteligencia de Datos y Analítica — UATF.*
*Módulo III — Mayo 2026*
