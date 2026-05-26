# DIPLOMADO
## Ingeniería y Ciencia de Datos para la Industria Mexicana

**Duración total:** 245 horas  
**Nivel:** Profesional – Enfoque Industrial  
**Modalidad:** 60% práctica – 40% teoría  

---

# Objetivo General

Formar profesionistas capaces de diseñar, construir y automatizar soluciones de inteligencia artificial para la industria mexicana.

El egresado dominará el flujo completo de datos industriales bajo el modelo ELT — desde la extracción hasta el despliegue de modelos — utilizando Data Lake, arquitectura Bronze/Silver/Gold, SQL, orquestación y exposición de modelos vía API, para construir soluciones analíticas y predictivas listas para producción.

---

# Perfil de Egreso

Al finalizar el diplomado, el egresado será capaz de:

- Extraer datos vía scraping (minería de datos) y APIs REST.
- Diseñar bases de datos industriales bajo enfoque ELT.
- Implementar procesos de limpieza y transformación de datos.
- Aplicar modelos estadísticos y predictivos.
- Construir dashboards ejecutivos para la toma de decisiones.
- Automatizar pipelines de datos usando orquestadores industriales.
- Exponer modelos como endpoints REST mediante APIs.
- Implementar soluciones reproducibles orientadas a entornos empresariales.

---

# Tabla General de Módulos

| Módulo | Nombre | Horas |
|---|---|---|
| 1 | Fundamentos de Arquitectura de Datos Industrial | 33 |
| 2 | Minería de Datos y APIs | 23 |
| 3 | Limpieza, Calidad y Feature Engineering | 30 |
| 4 | Bases de Datos y SQL Server | 30 |
| 5 | Estadística y Detección de Anomalías | 25 |
| 6 | Modelos Predictivos y Forecast | 34 |
| 7 | Visualización Industrial | 25 |
| 8 | Automatización y Orquestación | 20 |
| 9 | Despliegue de Modelos con FastAPI | 25 |
| **TOTAL** |  | **245** |

---

# Módulo 9 — Despliegue de Modelos con FastAPI (25 h)

## Objetivo

Exponer modelos de machine learning como servicios REST consumibles por aplicaciones y dashboards empresariales.

## 9.1 Fundamentos de FastAPI (6 h)

- Instalación y estructura de proyecto.
- Endpoints GET y POST.
- Validación de datos con Pydantic.
- Documentación automática (Swagger / ReDoc).

## 9.2 Integración de Modelos ML (6 h)

- Serialización de modelos con joblib/pickle.
- Carga de modelo al iniciar el servidor.
- Endpoint de predicción.
- Manejo de errores y códigos HTTP.

## 9.3 FastAPI + Docker (5 h)

- Dockerfile para empaquetar el servicio.
- Variables de entorno para configuración.
- Despliegue reproducible en entorno local.

## 9.4 Webhooks y Automatización (4 h)

- Introducción a webhooks.
- Integración con pipelines.
- Casos de uso industriales.
- Automatización de eventos.

## 9.5 Proyecto: API de Forecast Industrial (4 h)

- Endpoint que consume el modelo predictivo del Módulo 6.
- Pruebas con datos reales de industria.
- Validación del endpoint con Postman y Python Requests.
