# Apuntes de Ingeniería para Technical PMs

> "¿Qué necesita saber un PM técnico para tomar buenas decisiones sobre su producto software,
> supervisar código generado por AI, y no depender ciegamente de ingenieros o de vibes?"

**Autor**: Iñaki Herrán  
**Contexto**: Post-máster Data Engineering & Big Data. Background PM. Vibecoder con criterio.  
**Proyecto práctico**: TenCommandments (Replit)  
**Fuente técnica**: `CATEGORIAS.md` (20 categorías, ~90 subcategorías)

---

## PARTE I — Cómo funciona un backend (para quien manda, no quien implementa)
~25 páginas

- [Cap 1. El viaje del request](01-viaje-del-request.md) — DNS, TCP, HTTP, servidor, routing, lógica, base de datos, respuesta: el ciclo completo.
- [Cap 2. Protocolos que necesitas conocer](02-protocolos.md) — TCP/UDP, HTTP 1-2-3, REST, WebSockets, gRPC, GraphQL y cuándo usar cada uno.
- [Cap 3. Dónde viven los datos](03-datos.md) — SQL vs NoSQL, ACID, índices, replicación, sharding y el teorema CAP.
- [Cap 4. Escalar sin reescribir](04-escalar.md) — Vertical vs horizontal, load balancing, caché, CDN, colas y procesamiento asíncrono.
- [Cap 5. Seguridad: lo que nunca debes olvidar](05-seguridad.md) — TLS, autenticación, autorización, OWASP Top 10, CORS, secrets y rate limiting.

## PARTE II — Engineering Quality: el dashboard invisible
~25 páginas

- [Cap 6. Anatomía de una app bien hecha](06-anatomia-app.md) — Capas, middlewares, validación, DTOs, inyección de dependencias y request context.
- [Cap 7. Clean Code & SOLID para lectores de código](07-clean-code-solid.md) — Nombres, funciones pequeñas, code smells, SOLID, tests como documentación y deuda técnica.
- [Cap 8. Arquitectura: qué patrón para qué problema](08-arquitectura-patrones.md) — Layered, hexagonal, DDD, CQRS, Event Sourcing, microservicios y árbol de decisión.
- [Cap 9. Operaciones: lo que mantiene vivo un producto](09-operaciones.md) — Error handling, circuit breakers, config, logging, observabilidad, graceful shutdown e idempotencia.
- [Cap 10. El Engineering Quality Score](10-engineering-quality-score.md) — Rúbrica de 8 dimensiones (0-3) para puntuar la salud técnica de cualquier proyecto.

## PARTE III — Product Quality: el systems thinking tras el producto
~25 páginas

- [Cap 11. Qué es Product Quality (y qué no es)](11-product-quality.md) — Coherencia, completitud y comunicación: las tres C que definen la calidad de producto.
- [Cap 12. Decisiones de producto como sistema](12-decisiones-sistema.md) — Defaults, nudges, enforcements, incentivos, feedback loops y efectos de segundo orden.
- [Cap 13. Conocer al usuario sin mentirte](13-conocer-usuario.md) — JTBD, modelos mentales, las cuatro mentiras y research pragmático.
- [Cap 14. El Product Quality Score](14-product-quality-score.md) — Rúbrica de 7 dimensiones (1-3) para puntuar la salud de las decisiones de producto.
- [Cap 15. Engineering Quality × Product Quality](15-eq-x-pq.md) — La matriz 2×2: Caos Total, Máquina Sin Alma, Diamante en Bruto y Producto Completo.

## PARTE IV — La guía del vibecoder: construir con AI sin caer en trampas
~15 páginas

- [Cap 16. Cómo pensar una app antes de pedírsela a una AI](16-pensar-app.md) — Datos, rutas, estados y flujos: las cuatro dimensiones antes de promptear.
- [Cap 17. Qué revisar en código generado](17-revisar-codigo.md) — Checklist de 7 áreas: estructura, validación, seguridad, errors, config, datos y observabilidad.
- [Cap 18. TenCommandments: anatomía de un proyecto real](18-tencommandments.md) — Caso práctico: decisiones, aciertos, deuda técnica y lecciones de un proyecto vibecodeado.
- [Cap 19. Prompts que funcionan (y por qué)](19-prompts.md) — Biblioteca de 7 prompts tipo: scaffolding, review, debug, refactor, security, docs y tests.

## ANEXOS
~10 páginas

- [Anexo A. Data Engineering para PMs: cheat sheet](A-data-engineering.md) — ETL/ELT, Bronze/Silver/Gold, herramientas (Airbyte, dbt, Spark) y vocabulario.
- [Anexo B. Plataformas: Replit, Databricks, Claude](B-plataformas.md) — Qué resuelve cada una, para quién y cuándo elegir cuál.
- [Anexo C. Algoritmos: el mínimo viable](C-algoritmos.md) — Big-O intuitivo, estructuras de datos clave y cuándo importa el rendimiento.
