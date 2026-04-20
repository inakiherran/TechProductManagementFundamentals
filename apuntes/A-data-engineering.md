# Anexo A. Data Engineering para PMs: cheat sheet

> **Para qué existe este anexo**: un PM técnico no diseña pipelines, pero necesita entender el vocabulario, las capas y los tradeoffs para tomar decisiones informadas sobre datos. Esto es lo mínimo que necesitas para sentarte con un Data Engineer y no perderte.

---

## A.1 El problema que resuelve Data Engineering

Las aplicaciones generan datos. Muchos. En bases de datos transaccionales, logs, APIs de terceros, archivos CSV que alguien sube a un Google Drive. Data Engineering es la disciplina que **mueve, transforma y organiza** esos datos para que alguien (analistas, científicos de datos, dashboards, modelos de ML) pueda usarlos.

Sin Data Engineering, los datos están dispersos, sucios y son inaccesibles. Con Data Engineering, tienes una fuente de verdad organizada.

**Analogía rápida**: si tu app es una fábrica, Data Engineering es la cadena logística — recoge materia prima de distintos proveedores, la limpia, la clasifica y la deja en estantes accesibles.

---

## A.2 ETL vs ELT

Los dos patrones fundamentales para mover datos de un sitio a otro.

### ETL (Extract → Transform → Load)

1. **Extract**: sacas datos del origen (API, base de datos, archivo).
2. **Transform**: los limpias y transformas *antes* de cargarlos (filtras, renombras columnas, calculas métricas).
3. **Load**: los cargas en el destino (data warehouse, base de datos analítica).

- **Cuándo**: cuando el destino es caro (almacenamiento on-prem) y solo quieres cargar lo estrictamente necesario.
- **Herramientas clásicas**: Informatica, Talend, SSIS.

### ELT (Extract → Load → Transform)

1. **Extract**: sacas datos del origen.
2. **Load**: los cargas *crudos* en el destino (un data lake o warehouse barato).
3. **Transform**: los transformas ya dentro del destino, con herramientas especializadas.

- **Cuándo**: cuando el almacenamiento es barato (cloud) y quieres conservar el dato bruto por si lo necesitas después.
- **Herramientas modernas**: Airbyte/Fivetran (E+L) + dbt (T).

### ¿Cuál gana?

En 2025, **ELT domina** en entornos cloud. El almacenamiento es barato, los motores de transformación son potentes, y conservar el dato bruto te protege contra decisiones de transformación que luego resultan equivocadas.

| Dimensión | ETL | ELT |
|-----------|-----|-----|
| Orden | Transform antes de Load | Transform después de Load |
| Almacenamiento | Solo datos limpios | Datos brutos + limpios |
| Flexibilidad | Baja (decides antes) | Alta (decides después) |
| Coste storage | Menor | Mayor (pero barato en cloud) |
| Herramientas | Informatica, Talend | Airbyte + dbt, Fivetran + dbt |

---

## A.3 La arquitectura Medallion: Bronze → Silver → Gold

El patrón de organización de datos más extendido en data lakes modernos. Tres capas con niveles crecientes de calidad.

### Bronze (Raw / Landing)

- **Qué hay**: datos tal como llegaron del origen. Sin transformar. JSON crudo, CSVs, dumps de API.
- **Principio**: nunca se modifica. Es tu "copia de seguridad" del dato original.
- **Formato típico**: Parquet, JSON, CSV. Almacenamiento en S3, Azure Data Lake, GCS.

### Silver (Cleaned / Conformed)

- **Qué hay**: datos limpiados, tipados, deduplicados, con esquema consistente.
- **Transformaciones**: casteo de tipos, eliminación de nulos espurios, joins básicos, renombrado de columnas.
- **Quién lo usa**: analistas para exploración, como input para modelos de ML.

### Gold (Business-Level / Aggregated)

- **Qué hay**: tablas listas para consumo. Métricas calculadas, agregaciones, KPIs.
- **Ejemplo**: `monthly_active_users`, `revenue_by_country`, `course_completion_rate`.
- **Quién lo usa**: dashboards (Metabase, Looker, Power BI), reports ejecutivos, APIs de datos.

### Flujo visual

```
[Fuentes]                [Bronze]          [Silver]          [Gold]
 PostgreSQL  ──┐
 API REST    ──┼──→ Airbyte ──→  S3/raw  ──→  dbt  ──→  dbt  ──→ Dashboard
 CSV/Sheets  ──┘                (crudo)      (limpio)    (KPIs)
```

### Ejemplo real: TFM Kultivi

En mi TFM, el pipeline de la plataforma educativa Kultivi seguía exactamente este patrón:

| Capa | Implementación |
|------|---------------|
| **Ingestión** | Airbyte corriendo en EC2 privada dentro de VPC |
| **Bronze** | Amazon S3 — datos brutos de la API de Kultivi |
| **Silver** | Transformaciones con dbt/Spark — limpieza, tipado |
| **Gold** | Tablas de métricas educativas (completion rates, engagement) |
| **Metadatos** | RDS para metadatos de Airbyte |

---

## A.4 Herramientas: qué hace qué

### Ingestión (la E y la L)

Mueven datos del origen al destino.

| Herramienta | Qué hace | Open source | Para quién |
|-------------|----------|-------------|-----------|
| **Airbyte** | Conectores pre-built (300+) para extraer y cargar datos | Sí | Equipos que quieren control y no pagar por conector |
| **Fivetran** | Lo mismo, pero fully managed (SaaS) | No | Equipos que prefieren pagar a mantener infra |
| **AWS Glue** | ETL serverless en AWS | No | Equipos ya metidos en el ecosistema AWS |
| **Stitch** | ELT sencillo (adquirido por Talend) | No | Startups con pipelines simples |

### Transformación (la T)

Limpian, modelan y agregan datos ya cargados.

| Herramienta | Qué hace | Cuándo usarla |
|-------------|----------|---------------|
| **dbt** (data build tool) | Transforma datos *dentro* del warehouse usando SQL + plantillas Jinja. Versionable, testeable, documentable. | Siempre que tu warehouse lo soporte (Snowflake, BigQuery, Redshift, Databricks) |
| **Apache Spark** | Motor de procesamiento distribuido para datasets enormes. Python (PySpark) o Scala. | Cuando los datos no caben en un warehouse estándar o necesitas ML integrado |
| **Pandas** | Librería Python para manipulación de datos en memoria. | Análisis exploratorio, datasets pequeños (<1GB) |

**Regla de oro para PMs**: si tu equipo dice "dbt", están haciendo ELT moderno y probablemente bien. Si dicen "Spark", manejan volúmenes que justifican complejidad extra. Si dicen "scripts de Python ad-hoc", pregunta por qué.

### Orquestación (quién ejecuta qué y cuándo)

Un pipeline tiene pasos que dependen entre sí. La orquestación asegura que se ejecuten en orden, se reintentan si fallan, y alguien se entera si algo va mal.

| Herramienta | Modelo | Para quién |
|-------------|--------|-----------|
| **Apache Airflow** | DAGs (grafos dirigidos acíclicos) en Python. El estándar de facto. | Equipos con ingenieros que pueden mantenerlo |
| **Prefect** | Similar a Airflow pero más moderno, menos boilerplate. | Equipos que quieren orquestación sin el dolor de Airflow |
| **Dagster** | Orquestación centrada en assets (datos), no en tareas. | Equipos que priorizan linaje de datos |
| **dbt Cloud** | Orquesta jobs de dbt (scheduling, CI/CD). | Si tu T es solo dbt, esto puede bastar |
| **CRON + scripts** | El abuelo de la orquestación. | Nunca en producción seria. Pero existe. |

**Lo que un PM debe saber**: pregunta "¿qué pasa si un paso del pipeline falla a las 3am?". Si la respuesta es "nos enteramos por la mañana cuando el dashboard está vacío", necesitas mejor orquestación.

### Almacenamiento

| Concepto | Qué es | Ejemplos |
|----------|--------|----------|
| **Data Lake** | Almacén de datos brutos en cualquier formato (structured, semi-structured, unstructured). Barato, flexible, caótico si no lo organizas. | S3, Azure Data Lake, GCS |
| **Data Warehouse** | Almacén de datos estructurados, optimizado para consultas analíticas (SQL). Esquema definido. | Snowflake, BigQuery, Redshift, Databricks SQL |
| **Data Lakehouse** | Híbrido: la flexibilidad del lake + las capacidades analíticas del warehouse. | Databricks (Delta Lake), Apache Iceberg sobre S3 |
| **Base de datos transaccional** | Donde vive el estado de tu aplicación (OLTP). No es para analytics. | PostgreSQL, MySQL, MongoDB |

**Regla para PMs**: tu app usa una DB transaccional. Tus datos van a un data lake/warehouse para analytics. Son dos mundos. No hagas analytics contra tu DB de producción.

---

## A.5 Cuándo necesitas qué

### "Tenemos datos en una DB y queremos un dashboard"

→ Necesitas: **ingestión** (Airbyte/Fivetran) + **warehouse** (Snowflake/BigQuery) + **dbt** + **herramienta de BI** (Metabase, Looker).

### "Procesamos millones de eventos por día"

→ Necesitas: **streaming** (Kafka) + **Spark** o **Flink** para procesamiento en tiempo real + warehouse para persistir.

### "Tenemos 3 fuentes de datos y queremos cruzarlas"

→ Necesitas: **ingestión** de las 3 fuentes al mismo warehouse + **dbt** para hacer los joins y crear las tablas Gold.

### "Alguien pide un CSV cada lunes"

→ Necesitas: automatizar eso antes de que se convierta en una cadena de emails. Airflow + dbt + export programado.

---

## A.6 Vocabulario rápido

| Término | Definición en una línea |
|---------|------------------------|
| **Pipeline** | Secuencia de pasos que mueve/transforma datos de A a B |
| **DAG** | Directed Acyclic Graph — cómo se representan las dependencias entre pasos |
| **Schema-on-read** | No defines esquema al guardar; lo interpretas al leer (data lake) |
| **Schema-on-write** | Defines esquema al guardar; el dato debe cumplirlo (warehouse, DB relacional) |
| **Partitioning** | Dividir datos en carpetas/segmentos (por fecha, país) para leer solo lo necesario |
| **Idempotencia** | Ejecutar el pipeline dos veces produce el mismo resultado. Crítico para reprocessing |
| **Backfill** | Re-ejecutar un pipeline para fechas pasadas (e.g., cambió la lógica de transformación) |
| **Data lineage** | Rastrear de dónde viene cada dato y por qué transformaciones pasó |
| **Data contract** | Acuerdo formal sobre el esquema y calidad esperada entre productor y consumidor |
| **SLA de datos** | "Los datos de ayer estarán disponibles antes de las 8am". Si falla, alguien responde |

---

## A.7 Lo que un PM debe preguntar sobre datos

1. **¿Dónde está la fuente de verdad?** — ¿DB de producción? ¿Warehouse? ¿Un spreadsheet de alguien?
2. **¿Cuánto tardan los datos en llegar al dashboard?** — ¿Tiempo real? ¿Batch diario? ¿Batch semanal?
3. **¿Qué pasa si el pipeline falla?** — ¿Hay alertas? ¿Retry automático? ¿Backfill?
4. **¿Los datos están testeados?** — dbt permite tests (`not_null`, `unique`, `accepted_values`). Si no hay tests, hay fe ciega.
5. **¿Tenemos data lineage?** — ¿Puedo rastrear un KPI del dashboard hasta su origen?
6. **¿Estamos haciendo analytics contra producción?** — Si sí, hay que parar. Eso mata rendimiento y es un riesgo de seguridad.
