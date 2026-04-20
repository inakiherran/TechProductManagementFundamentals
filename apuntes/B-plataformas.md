# Anexo B. Plataformas: Replit, Databricks, Claude

> Tres plataformas que un PM técnico debería conocer en 2025. No compiten entre sí — resuelven problemas distintos. Pero las tres comparten algo: **democratizan capacidades que antes requerían equipos dedicados**.

---

## B.1 Replit — Construcción rápida de software

### Qué es

Un entorno de desarrollo completo en el navegador. Escribes código, lo ejecutas, lo despliegas — todo sin instalar nada. Desde 2024, Replit Agent permite describir una app en lenguaje natural y obtener un prototipo funcional.

### Qué resuelve

- **Prototipado rápido**: de idea a app desplegada en horas, no semanas.
- **Vibecoding**: PMs, diseñadores o fundadores no-técnicos pueden construir apps funcionales con AI como copiloto.
- **Entorno zero-config**: no hay "funciona en mi máquina". Todo corre en la nube.
- **Despliegue integrado**: un clic para tener una URL pública.

### Para quién

- PMs técnicos que quieren prototipar sus propias ideas.
- Fundadores en fase de validación que no quieren (o no pueden) contratar dev.
- Educación: estudiantes que necesitan un entorno listo para programar.

### Limitaciones

- **No escala a producción seria**: el hosting es básico. No hay control fino de infraestructura.
- **Debugging complejo es difícil**: herramientas limitadas comparadas con un IDE local.
- **Dependencia del agente AI**: el código generado puede acumular deuda técnica invisible si nadie lo revisa (ver Cap. 17).
- **Vendor lock-in operacional**: migrar fuera de Replit requiere extraer el código y montar tu propia infra.

### Modelo mental

Replit es un **taller de maquetas**. Ideal para construir el primer prototipo. No es donde fabricas el producto final a escala.

---

## B.2 Databricks — Datos a escala

### Qué es

Una plataforma unificada de datos e inteligencia artificial. Fundada por los creadores de Apache Spark. Combina data engineering, data science, ML y analytics en un solo entorno.

### Qué resuelve

- **Data Lakehouse**: implementa el patrón Bronze/Silver/Gold (ver Anexo A) sobre un storage barato (S3, ADLS) con capacidades de warehouse (SQL, transacciones ACID vía Delta Lake).
- **Procesamiento distribuido**: Spark como motor para datasets que no caben en una máquina.
- **MLOps integrado**: desde exploración de datos hasta modelo en producción (MLflow, Feature Store).
- **SQL Analytics**: interfaz SQL para analistas que no escriben Python ni Spark.
- **Unity Catalog**: gobernanza de datos centralizada (permisos, lineage, auditoría).

### Para quién

- Empresas con **volúmenes significativos de datos** (terabytes+) que necesitan analytics y/o ML.
- Equipos de Data Engineering que quieren una plataforma unificada en vez de pegar 5 herramientas.
- Organizaciones que ya usan Spark y quieren un entorno managed.

### Limitaciones

- **Coste**: escala rápido. Los clusters de Spark no son baratos.
- **Complejidad**: la plataforma es enorme. Curva de aprendizaje significativa.
- **Overkill para equipos pequeños**: si tienes una DB PostgreSQL y 100K filas, no necesitas Databricks.

### Modelo mental

Databricks es una **fábrica industrial de datos**. Si tu volumen justifica la inversión, unifica todo. Si no, estás pagando por una fábrica para hacer artesanía.

### Cuándo elegir Databricks vs alternativas

| Escenario | Databricks | Alternativa |
|-----------|------------|-------------|
| Datos < 1TB, equipo pequeño | No | BigQuery/Snowflake + dbt |
| Datos > 10TB, ML integrado | Sí | — |
| Solo analytics SQL | Depende del volumen | Snowflake, BigQuery |
| Ya tienes Spark en producción | Sí (managed) | EMR, Dataproc (managed Spark puro) |

---

## B.3 Claude / Anthropic — AI como copiloto intelectual

### Qué es

Claude es un modelo de lenguaje (LLM) desarrollado por Anthropic. Se posiciona como el AI más capaz para razonamiento largo, escritura, y análisis de código. Disponible vía API, app web (claude.ai), y como integración en IDEs (Windsurf, Cursor, VS Code).

### Qué resuelve

- **Pair programming con AI**: explica código, sugiere refactors, escribe tests, genera boilerplate.
- **Análisis de documentos**: puede procesar documentos largos (200K tokens de contexto) y extraer insights.
- **Escritura técnica**: documentación, specs, postmortems.
- **Razonamiento sobre arquitectura**: "tengo este sistema, ¿qué pasa si..."

### Para quién

- **PMs técnicos**: para entender código ajeno, revisar PRs, escribir specs.
- **Vibecoders**: como el "ingeniero senior" que no tienes en el equipo.
- **Cualquiera que trabaje con texto largo**: análisis, síntesis, redacción.

### Cómo se diferencia de otros LLMs

| Dimensión | Claude (Anthropic) | GPT-4 (OpenAI) | Gemini (Google) |
|-----------|-------------------|-----------------|-----------------|
| **Contexto** | 200K tokens | 128K tokens | 1M+ tokens |
| **Fuerza** | Razonamiento, código, escritura larga | Generalista, ecosistema (plugins, GPTs) | Multimodal, integración Google |
| **Integración IDE** | Windsurf, Cursor | GitHub Copilot, Cursor | Limitada |
| **Estilo** | Directo, matizado, admite incertidumbre | Servicial, a veces complaciente | Variable |

### Limitaciones

- **No tiene acceso a tu codebase automáticamente**: necesitas un IDE con integración (Windsurf, Cursor) o pasar contexto manualmente.
- **Alucinaciones**: como todo LLM, puede inventar APIs, funciones o librerías que no existen. Siempre verifica.
- **No ejecuta código**: razona sobre código pero no lo corre. Necesitas un entorno (Replit, terminal local) para validar.
- **Coste de API**: para uso intensivo programático, los tokens cuestan.

### Modelo mental

Claude es un **consultor senior disponible 24/7** que sabe de (casi) todo pero que a veces confunde detalles. Úsalo para pensar, no para decidir ciegamente.

---

## B.4 El mapa: qué va con qué

```
                    ┌─────────────────────┐
                    │     TU PROBLEMA     │
                    └──────────┬──────────┘
                               │
              ┌────────────────┼────────────────┐
              ▼                ▼                 ▼
     "Necesito una app"  "Necesito datos"  "Necesito pensar"
              │                │                 │
              ▼                ▼                 ▼
         ┌─────────┐   ┌────────────┐    ┌───────────┐
         │ REPLIT   │   │ DATABRICKS │    │  CLAUDE   │
         │          │   │            │    │           │
         │ Prototipo│   │ Pipeline   │    │ Análisis  │
         │ MVP      │   │ Analytics  │    │ Código    │
         │ Demo     │   │ ML         │    │ Escritura │
         └─────────┘   └────────────┘    └───────────┘
```

### Overlap real

- **Replit + Claude**: Claude genera código → Replit lo ejecuta. Es la combinación natural del vibecoder.
- **Databricks + Claude**: Claude puede ayudar a escribir queries SQL, lógica de dbt, o diseñar schemas. Databricks los ejecuta.
- **Replit + Databricks**: casi cero. Uno construye apps, otro procesa datos. Se conectarían vía API si la app necesita datos del warehouse.

### Regla de decisión

| Pregunta | Respuesta |
|----------|-----------|
| ¿Quiero construir un producto software? | Replit (prototipo) → IDE local + cloud (producción) |
| ¿Quiero analizar/mover/transformar datos a escala? | Databricks (o Snowflake + dbt si el volumen es menor) |
| ¿Quiero un copiloto intelectual para cualquiera de las dos cosas? | Claude (vía Windsurf, Cursor, o directamente) |

---

## Lo que un PM debe preguntar sobre plataformas

1. **¿Qué problema resuelve esta plataforma para nosotros?** — Si la respuesta es vaga ("modernizarnos", "usar AI"), falta claridad.
2. **¿Es proporcional a nuestro problema?** — Databricks para 100K filas es un cañón para matar moscas. Replit para producción seria es un juguete para construir un puente.
3. **¿Cuál es el coste real?** — No solo la licencia. El coste de aprender, migrar, mantener, y eventualmente salir.
4. **¿Qué pasa si la plataforma desaparece o cambia de pricing?** — Vendor lock-in es un riesgo real. ¿Tu código y tus datos son portables?
5. **¿Quién en el equipo la va a mantener?** — Una plataforma sin ownership interno se convierte en una caja negra.
