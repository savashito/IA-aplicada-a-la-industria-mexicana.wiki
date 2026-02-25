# Diplomado: IA Aplicada a la Industria Mexicana

**Duración total:** 255 horas  
**Nivel:** Profesional – Enfoque Industrial  
**Modalidad sugerida:** 60% práctica – 40% teoría 

---

# Objetivo General

Formar profesionistas capaces de diseñar, construir y automatizar soluciones de inteligencia artificial para la industria mexicana.

El egresado dominará el flujo completo de datos industrial bajo el modelo ELT — desde la extracción hasta el despliegue de modelos — utilizando Data Lake, arquitectura Bronze/Silver/Gold, SQL, orquestación con Airflow y exposición de modelos vía FastAPI, para construir soluciones analíticas y predictivas listas para producción.

---

# Perfil de Egreso

Al finalizar el diplomado, el egresado será capaz de:

- Extraer datos vía scraper (minería de datos) y APIs REST
- Diseñar bases de datos industriales bajo enfoque ELT
- Implementar procesos de limpieza y transformación de datos
- Aplicar modelos estadísticos y predictivos
- Construir dashboards ejecutivos para toma de decisiones
- Automatizar pipelines de datos usando orquestadores industriales
- Exponer modelos como endpoints REST con FastAPI
- Implementar soluciones reproducibles orientadas a entornos empresariales

**Perfil laboral objetivo:**  
Perfil híbrido industrial (arquitectura + analítica). El perfil híbrido tiene mayor empleabilidad.
- Jr Data Analyst
- Jr Data Engineer
- Jr Data Scientist
- Jr DevOps

---

# Estructura del Diplomado (255 horas)

| Módulo | Nombre | Horas |
|--------|--------|-------|
| 1 | Fundamentos de Arquitectura de Datos Industrial | 33 |
| 2 | Estadística y Detección de Anomalías | 25 |
| 3 | Minería de Datos y APIs | 23 |
| 4 | Limpieza, Calidad y Feature Engineering | 30 |
| 5 | Bases de Datos y SQL Server | 30 |
| 6 | Modelos Predictivos y Forecast | 34 |
| 7 | Visualización Industrial (Power BI) | 25 |
| 8 | Automatización y Orquestación con Airflow | 40 |
| 9 | Despliegue de Modelos con FastAPI *(nuevo)* | 15 |
| | **TOTAL** | **255** |

---

# 🧱 Módulo 1 — Fundamentos de Arquitectura de Datos Industrial (33h)

## Contenido

### 1.0 Casos de negocio (5 h)
- Casos reales en industria mexicana
    - Monitoreo de precios y características de producto
    - Forecast de presupuesto / gasto
    - Detección de piezas de manufactura
- Fundamentos de arquitectura de datos
    - ETL vs ELT
    - Arquitectura moderna de datos
    - Data Lake vs Data Warehouse
    - Medallion Architecture (Bronze / Silver / Gold)
    - Data lineage
    - Buenas prácticas de diseño de capas

### 1.1 Bash y Línea de Comandos *(nuevo)* (3 h)
> Prerequisito esencial para Docker y Airflow (Módulo 8)
- Navegación de directorios y manejo de archivos
- Redirección, tuberías (pipes) y comandos encadenados
- Variables de entorno y scripts básicos (.sh)
- Permisos de archivos y procesos en segundo plano

### 1.2 Fundamentos de Python (5 h)
- Tipos de datos
- Estructuras de control
- Funciones
- Manejo de archivos

### 1.3 Entorno de trabajo profesional (7 h)
- Entornos virtuales (Conda, venv)
- Control de versiones básico (Git)
- Estructuración de proyectos (Github Projects)

### 1.4 Librerías para ciencia de datos (13 h)
- NumPy
- Pandas

---

# MÓDULO 2 — Estadística y Detección de Anomalías (25 h)

## Objetivo
Aplicar fundamentos estadísticos en control y análisis de procesos industriales.

## Contenido

### 2.1 Estadística aplicada (10 h)
- Media, varianza, desviación estándar
- Distribuciones
- Intervalos de confianza

### 2.2 Control estadístico de procesos (7 h)
- Gráficas de control
- Introducción a Six Sigma

### 2.3 Detección de anomalías (8 h)
- Z-score
- IQR
- Isolation Forest
- Aplicaciones en sensores industriales y fraude

---

# MÓDULO 3 — Minería de Datos y APIs (23 h)

## Objetivo
Extraer datos del ecosistema digital industrial y fuentes abiertas.

## Contenido

### 3.1 Web Scraping con Python (12 h)
- Requests
- BeautifulSoup
- Selenium / Playwright (sitios con JavaScript)
- Vibe coding para generar scrapers (LLMs)

### 3.2 APIs REST (5 h)
- Consumo de APIs

### 3.3 Automatización de extracción (3 h)
- Buenas prácticas
- Manejo de errores

### 3.4 Ética y aspectos legales (3 h)

---

# MÓDULO 4 — Limpieza, Calidad y Feature Engineering (30 h)

## Objetivo
Diseñar procesos ELT modernos para preparar datos industriales.

## Contenido

### 4.1 Calidad de datos (8 h)
- Valores faltantes
- Duplicados
- Outliers

### 4.2 Transformación y estandarización (8 h)
- Normalización
- Encoding
- Escalamiento

### 4.3 Feature Engineering (7 h)
- Variables derivadas
- Agregaciones
- Ventanas de tiempo

### 4.4 Uso de LLMs locales para limpieza (7 h)
- Introducción a modelos locales
- Extracción de información
- Clasificación automática
- Estandarización de texto industrial

---

# MÓDULO 5 — Bases de Datos y SQL Server (30 h)

## Objetivo
Diseñar y consultar bases de datos empresariales bajo enfoque ELT.

## Contenido

### 5.1 Modelo relacional (10 h)
- Normalización
- Llaves primarias y foráneas
- Diseño conceptual y lógico

### 5.2 SQL avanzado (12 h)
- SELECT avanzado
- JOIN
- GROUP BY
- Subqueries
- Vistas
- Procedimientos almacenados

### 5.3 Arquitectura ELT industrial (8 h)
- Raw Layer
- Clean Layer
- Analytics Layer
- Integración Python + SQL

---

# MÓDULO 6 — Modelos Predictivos y Forecast (34 h)

## Objetivo
Construir modelos predictivos aplicados a demanda, producción y riesgo industrial.

## Contenido

### 6.1 Fundamentos de Machine Learning (8 h)
- Train/Test split
- Overfitting
- Métricas de evaluación
- Validación cruzada (Cross-validation)

### 6.2 Modelos de ensamble (10 h)
- Random Forest
- XGBoost
- LightGBM

### 6.3 Series de tiempo (10 h)
- ARIMA
- AutoETS
- Estacionalidad

### 6.4 Evaluación industrial (6 h)
- MAE
- RMSE
- Backtesting
- Comparación de modelos

---

# MÓDULO 7 — Visualización Industrial (Power BI) (25 h)

## Objetivo
Construir dashboards ejecutivos para la toma de decisiones empresariales.

## Contenido

### 7.1 Fundamentos de Business Intelligence (5 h)
- KPI
- Storytelling con datos
- Diseño ejecutivo

### 7.2 Modelado en Power BI (10 h)
- Modelos relacionales
- DAX básico
- Medidas

### 7.3 Transformación de datos con Power Query *(nuevo)* (5 h)
- Conexión a SQL Server y fuentes externas
- Limpieza y transformación dentro de Power BI
- Parámetros y consultas reutilizables

### 7.4 Dashboard industrial final (5 h)
- Ventas
- Producción
- Forecast
- Conexión en vivo con datos

---

# MÓDULO 8 — Automatización y Orquestación con Airflow (40 h)

## Objetivo
Implementar pipelines automatizados industriales para producción de modelos y datos.

## Contenido

### 8.1 Patrones avanzados de Data Engineering (5 h)
- Idempotencia en pipelines (re-ejecuciones seguras)
- Particionamiento de datos por fecha
- Estrategias de carga incremental vs. full refresh
- Gestión de dependencias entre tareas

### 8.2 Docker básico (5 h)
- Contenerización
- Reproducibilidad

### 8.3 Airflow en entorno local (10 h)
- Instalación
- Estructura de DAG
- Operators
- Scheduler

### 8.4 Construcción de pipeline industrial completo (10 h)
- Scraping automático
- Carga a SQL
- Limpieza
- Entrenamiento de modelo
- Exportación a capa analítica

### 8.5 Logging y manejo de errores (5 h)

### 8.6 Proyecto final automatizado (5 h)

---

# 🆕 MÓDULO 9 — Despliegue de Modelos con FastAPI (15 h)

## Objetivo
Exponer modelos de machine learning como servicios REST consumibles por aplicaciones y dashboards empresariales.

## ¿Por qué FastAPI y no Flask?
FastAPI fue diseñado específicamente para APIs modernas. Sus ventajas frente a Flask para despliegue de modelos ML:
- **Validación automática** de datos de entrada con Pydantic — evita errores silenciosos en producción
- **Documentación interactiva automática** (Swagger UI) sin configuración adicional
- **Soporte nativo async/await** — mayor rendimiento bajo carga
- Es el estándar adoptado por equipos de datos modernos en la industria

## Contenido

### 9.1 Fundamentos de FastAPI (4 h)
- Instalación y estructura de proyecto
- Endpoints GET y POST
- Validación de datos con Pydantic
- Documentación automática (Swagger / ReDoc)

### 9.2 Integración de modelos ML (5 h)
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
- Pruebas con datos reales modificados
- Validación del endpoint con Postman y desde Python (requests)
- Consumo desde Power BI como caso opcional avanzado (vía conector Web)

---

# Proyecto Integrador Final (Transversal)

Durante el diplomado se desarrollará un proyecto aplicado con datos industriales reales modificados, que integra todos los módulos del programa. Sectores posibles:

- Forecast de demanda en retail
- Optimización de producción manufacturera
- Análisis de consumo energético
- Detección de anomalías en sensores

## Requisitos obligatorios

- Pipeline ELT documentado
- Bronze Layer en MinIO (archivos crudos: JSON, CSV, Parquet)
- Silver y Gold en SQL Server (datos limpios y agregaciones analíticas)
- Modelo predictivo validado con métricas industriales
- Dashboard ejecutivo funcional en Power BI
- DAG de Airflow ejecutándose correctamente
- Endpoint FastAPI exponiendo el modelo en producción

---

# Resultado Final del Diplomado

El egresado será capaz de diseñar e implementar un sistema completo de IA industrial que integre:

**Extracción → Base de datos → Limpieza → Modelo → Forecast → API → Dashboard → Automatización**

En un entorno reproducible y orientado a producción empresarial.

---

## Arquitectura del Sistema (Airflow DAG)

```
Scraper / API
     ↓
MinIO (Bronze — archivos crudos)
     ↓
Transformación / Limpieza Python
     ↓
SQL Server (Silver — datos limpios)
     ↓
Modelo predictivo ML
     ↓
Agregaciones
     ↓
SQL Server (Gold — vistas y tablas analíticas)
     ↓                        ↓
FastAPI (predicciones      Power BI (reportes
en tiempo real)            históricos directos)
```
