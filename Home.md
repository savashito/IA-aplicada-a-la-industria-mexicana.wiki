# DIPLOMADO
## Ingeniería y Ciencia de Datos para la Industria Mexicana

**Duración total:** 245 horas | **Nivel:** Profesional – Enfoque Industrial  
**Modalidad:** 60% práctica – 40% teoría

---

## Objetivo General

Formar profesionistas capaces de diseñar, construir y automatizar soluciones de inteligencia artificial para la industria mexicana.

El egresado dominará el flujo completo de datos industrial bajo el modelo ELT — desde la extracción hasta el despliegue de modelos — utilizando Data Lake, arquitectura Bronze/Silver/Gold, SQL, orquestación y exposición de modelos vía API, para construir soluciones analíticas y predictivas listas para producción.

---

## Perfil de Egreso

Al finalizar el diplomado, el egresado será capaz de:

- Extraer datos vía scraper (minería de datos) y APIs REST.
- Diseñar bases de datos industriales bajo enfoque ELT.
- Implementar procesos de limpieza y transformación de datos.
- Aplicar modelos estadísticos y predictivos.
- Construir dashboards ejecutivos para toma de decisiones.
- Automatizar pipelines de datos usando orquestadores industriales.
- Exponer modelos como endpoints REST con API.
- Implementar soluciones reproducibles orientadas a entornos empresariales.

---

## Perfil Laboral Objetivo

Perfil híbrido industrial (arquitectura + analítica). El perfil híbrido tiene mayor empleabilidad.

- Jr Data Analyst
- Jr Data Engineer
- Jr Data Scientist
- Jr DevOps

---

## Estructura del Diplomado (245 horas)

| Módulo | Nombre | Horas |
|--------|--------|-------|
| 1 | Fundamentos de Arquitectura de Datos Industrial (Todos) | 33 |
| 2 | Minería de Datos y APIs (R. Savage) | 23 |
| 3 | Limpieza, Calidad y Feature Engineering (Luis) | 30 |
| 4 | Bases de Datos y SQL Server | 30 |
- | 5 | Estadística y Detección de Anomalías (Gerardo Carrera) | 25 |
| 6 | Modelos Predictivos y Forecast (Gerardo Carrera) | 34 |
| 7 | Visualización Industrial (Leon Palafox) | 25 |
| 8 | Automatización y Orquestación (R. Savage) | 20 |
| 9 | Despliegue de Modelos con FastAPI (R. Savage) | 25 |
| **TOTAL** | | **245** |

---

## Costos

**Descripción de costos:**

- A cada profesor se les pagará 600 MXN por cada hora.
- Se requiere 600 MXN × 245 = 147,000
- La UNAM retiene el 35%, por lo que 147,000 × 0.6 = 245,000
- Más otros gastos de licencias, costo de servidores para un total de 300,000
- Requerimos 15 alumnos que paguen 20,000 MXN para cubrir los gastos.

**Cupo:**

- Requerimos mínimo 15 alumnos para impartir. Pero aceptamos hasta 33 alumnos, considerando 3 becas para alumnos exentas de pago.
- Costo externo: **50,000 MXN**
- Costo comunidad (alumnos, ex alumnos, investigadores y profesores UNAM o alumnos activos de otras universidades): 60% de descuento — **20,000 MXN**

**Modalidades de Pago:**

- De contado
- Pago dividido en 3 partes:
  - 50% del total para Módulos 1, 2 y 3
  - 30% del total para Módulos 4, 5 y 6
  - 20% del total para Módulos 7, 8 y 9

---

## Evaluación

Cada módulo será evaluado por el profesor correspondiente. Para que el alumno tenga derecho a titulación, tendrá que tener una calificación superior al 80% en cada módulo. El proyecto final se realizará una presentación ejecutiva de 5 min, y 2 min de preguntas, donde los profesores de los módulos emitirán una calificación aprobatoria o reprobatoria dependiendo del contenido.

---

## Difusión

El módulo se difundirá en el departamento de Ingeniería en Procesamiento de señales. Se contactará a los profesores de los módulos de último semestre y se les invitará a participar. Se dará una conferencia respecto a Ingeniería y Ciencia de datos en la industria en México, donde al término se invitará a los miembros a participar en el diplomado.

---

## Infraestructura

La mayor parte del diplomado puede desarrollarse utilizando una computadora personal o laptop con capacidades básicas de cómputo, que permita ejecutar Python, herramientas de línea de comandos y entornos de desarrollo como Visual Studio Code.

Para las prácticas relacionadas con bases de datos y arquitectura de datos, el diplomado contará con acceso a infraestructura en la nube previamente contemplada dentro de los costos del programa. Las actividades relacionadas con modelos de lenguaje (LLMs) y procesamiento acelerado por GPU serán ejecutadas sobre infraestructura dedicada para ejecución de modelos locales, el cual será compartido entre los alumnos durante las sesiones prácticas.

Adicionalmente, el Departamento de Procesamiento de Señales cuenta con infraestructura complementaria para ejecución de modelos de inteligencia artificial. En caso de una demanda mayor de recursos computacionales derivada del número de inscritos, se contempla la expansión gradual de la infraestructura institucional para garantizar la continuidad de las prácticas y actividades del diplomado.

---

## Requisitos de Ingreso

Se recomienda que el participante cuente con:

- Conocimientos básicos de programación
- Familiaridad con el uso de computadoras y herramientas digitales
- Manejo básico de línea de comandos
- Conocimientos matemáticos elementales (álgebra y análisis básico de datos)

No se requiere experiencia previa en:

- Machine Learning
- Bases de datos avanzadas
- Arquitectura de datos
- Herramientas de automatización

---

## Módulo 1 — Fundamentos de Arquitectura de Datos Industrial (33 h)

### 1.0 Casos de Negocio (5 h)

Casos reales en industria mexicana, incluyendo datos reales:

- Monitoreo de precios y características de producto
- Forecast de presupuesto / gasto
- Detección de piezas de manufactura
- Modelos de riesgo crediticio/control de fraudes

Fundamentos de arquitectura de datos:

- ETL vs ELT
- Arquitectura moderna de datos
- Data Lake vs Data Warehouse
- Medallion Architecture (Bronze / Silver / Gold)
- Arquitectura Iceberg Apache
- Data lineage
- Buenas prácticas de diseño de capas

### 1.1 Bash y Línea de Comandos (3 h)

Habilidades esenciales de terminal para el entorno de trabajo profesional:

- Navegación de directorios y manejo de archivos
- Redirección, tuberías (pipes) y comandos encadenados
- Variables de entorno y scripts básicos (.sh)
- Permisos de archivos y procesos en segundo plano

### 1.2 Fundamentos de Python (5 h)

- Tipos de datos
- Estructuras de control
- Funciones
- Manejo de archivos

### 1.3 Entorno de Trabajo Profesional (7 h)

- Entornos virtuales (venv, uv)
- Control de versiones básico (Git)
- Estructuración de proyectos (Github Projects)

### 1.4 Librerías para Ciencia de Datos (13 h)

- NumPy
- Pandas

---

## Módulo 2 — Minería de Datos y APIs (23 h)

**Objetivo:** Extraer datos del ecosistema digital industrial y fuentes abiertas.

### 2.1 Web Scraping con Python (12 h)

- Requests
- BeautifulSoup
- Selenium / Playwright (sitios con JavaScript)
- Vibe coding para generar scrapers con LLMs

### 2.2 APIs REST (5 h)

- Consumo de APIs
- Open Data, datos de gobierno

### 2.3 Automatización de Extracción (3 h)

- Buenas prácticas
- Manejo de errores

### 2.4 Ética y Aspectos Legales (3 h)

---

## Módulo 3 — Limpieza, Calidad y Feature Engineering (30 h)

**Objetivo:** Diseñar procesos ELT modernos para preparar datos industriales.

### 3.1 Calidad de Datos (8 h)

- Valores faltantes
- Duplicados
- Outliers

### 3.2 Transformación y Estandarización (8 h)

- Normalización
- Encoding
- Escalamiento

### 3.3 Feature Engineering (7 h)

- Variables derivadas
- Agregaciones
- Ventanas de tiempo

### 3.4 Uso de LLMs Locales para Limpieza (7 h)

- Introducción a modelos locales
- Extracción de información
- Clasificación automática
- Estandarización de texto industrial

---

## Módulo 4 — Bases de Datos y SQL Server (30 h)

**Objetivo:** Diseñar y consultar bases de datos empresariales bajo enfoque ELT.

### 4.1 Modelo Relacional (10 h)

- Normalización
- Llaves primarias y foráneas
- Diseño conceptual y lógico

### 4.2 SQL Avanzado (12 h)

- SELECT avanzado
- JOIN
- GROUP BY
- Subqueries
- Vistas
- Procedimientos almacenados

### 4.3 Arquitectura ELT Industrial (8 h)

- Raw Layer
- Clean Layer
- Analytics Layer
- Integración Python + SQL

---

## Módulo 5 — Estadística y Detección de Anomalías (25 h)

**Objetivo:** Aplicar fundamentos estadísticos en control y análisis de procesos industriales.

### 5.1 Estadística Aplicada (10 h)

- Media, varianza, desviación estándar
- Distribuciones
- Intervalos de confianza

### 5.2 Control Estadístico de Procesos (7 h)

- Gráficas de control
- Introducción a Six Sigma

### 5.3 Detección de Anomalías (8 h)

- Z-score
- IQR
- Isolation Forest
- Aplicaciones en sensores industriales y fraude

---

## Módulo 6 — Modelos Predictivos y Forecast (34 h)

**Objetivo:** Construir modelos predictivos aplicados a demanda, producción y riesgo industrial.

### 6.1 Fundamentos de Machine Learning (8 h)

- Train/Test split
- Overfitting
- Métricas de evaluación
- Validación cruzada (Cross-validation)

### 6.2 Modelos de Ensamble (10 h)

- Random Forest
- XGBoost
- LightGBM

### 6.3 Series de Tiempo (10 h)

- ARIMA
- AutoETS
- Estacionalidad

### 6.4 Evaluación Industrial (6 h)

- MAE
- RMSE
- Backtesting
- Comparación de modelos

---

## Módulo 7 — Visualización Industrial (25 h)

**Objetivo:** Construir dashboards ejecutivos para la toma de decisiones empresariales.

### 7.1 Fundamentos de Business Intelligence (5 h)

- KPI
- Storytelling con datos
- Diseño ejecutivo

### 7.2 Modelado de Datos (10 h)

- Modelos relacionales
- DAX básico
- Medidas

### 7.3 Transformación de Datos con Power Query (5 h)

- Conexión a SQL Server y fuentes externas
- Limpieza y transformación
- Parámetros y consultas reutilizables

### 7.4 Dashboard Industrial Final (5 h)

- Ventas
- Producción
- Forecast
- Conexión en vivo con datos

---

## Módulo 8 — Automatización y Orquestación (20 h)

**Objetivo:** Implementar pipelines automatizados industriales para producción de modelos y datos.

### 8.1 Fundamentos de Data Engineering (5 h)

- Arquitectura moderna
- Data Warehouse

### 8.2 Docker Básico (5 h)

- Contenerización
- Reproducibilidad

### 8.3 Automatización en Entorno Local (5 h)

- Instalación
- Estructura de DAG
- Operators
- Scheduler

### 8.4 Construcción de Pipeline Industrial Completo (5 h)

- Scraping automático
- Carga a SQL
- Limpieza
- Entrenamiento de modelo
- Exportación a capa analítica

### 8.5 MLFlow

### 8.6 Logging y Manejo de Errores

### 8.7 Proyecto Final Automatizado

---

## Módulo 9 — Despliegue de Modelos con FastAPI (25 h)

**Objetivo:** Exponer modelos de machine learning como servicios REST consumibles por aplicaciones y dashboards empresariales.

### ¿Por qué FastAPI y no Flask?

FastAPI fue diseñado específicamente para APIs modernas. Sus ventajas frente a Flask para despliegue de modelos ML:

- Validación automática de datos de entrada con Pydantic — evita errores silenciosos en producción.
- Documentación interactiva automática (Swagger UI) sin configuración adicional.
- Soporte nativo de operaciones asíncronas (async/await) — mayor rendimiento bajo carga.
- Es el estándar adoptado por equipos de datos modernos en la industria.

### 9.1 Fundamentos de FastAPI (4 h)

- Instalación y estructura de proyecto
- Endpoints GET y POST
- Validación de datos con Pydantic
- Documentación automática (Swagger / ReDoc)

### 9.2 Integración de Modelos ML (5 h)

- Serialización de modelos con joblib / pickle
- Carga de modelo al iniciar el servidor
- Endpoint de predicción: recibe datos, devuelve forecast
- Manejo de errores y códigos de respuesta HTTP

### 9.3 FastAPI + Docker (3 h)

- Dockerfile para empaquetar el servicio
- Variables de entorno para configuración
- Despliegue reproducible en entorno local

### 9.4 Proyecto: API de Forecast Industrial (3 h)

- Endpoint que consume el modelo predictivo del Módulo 6
- Pruebas con datos reales de Industria
- Validación del endpoint con Postman y desde Python (requests)

---

## Proyecto Integrador Final (Transversal)

Durante el diplomado se desarrollará un proyecto aplicado con datos industriales reales (modificados), que integra todos los módulos del programa. Sectores posibles:

- Forecast de demanda en retail
- Optimización de producción manufacturera
- Análisis de consumo energético
- Detección de anomalías en sensores

### Requisitos Obligatorios

- Pipeline ELT documentado
- Archivos raw (JSON, CSV) en MinIO (Bronze)
- Base de datos estructurada (Silver / Gold)
- Modelo predictivo validado con métricas industriales
- Dashboard ejecutivo funcional
- DAG ejecutándose correctamente
- Endpoint FastAPI exponiendo el modelo en producción

---

## Arquitectura del Sistema Final

El egresado será capaz de diseñar e implementar el siguiente flujo completo, orquestado:

```
Scraper / API
↓
MinIO (Bronze - archivos raw)
↓
Transformación / Limpieza Python
↓
SQL Server (Silver)
↓
Modelo Predictivo ML
↓
Agregaciones / Tablas / Vistas (Gold)
↓
FastAPI (Endpoint REST)
↓
Visualizaciones
```
