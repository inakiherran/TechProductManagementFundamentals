# Cap 18. TenCommandments: anatomía de un proyecto real

## El proyecto

**TenCommandments** es un tablón comunitario y anónimo de afirmaciones cortas y debatibles — "mandamientos" — organizadas en 11 disciplinas profesionales (product, software, data, philosophy, writing, leadership...). Los usuarios votan agree/disagree, guardan mandamientos en una biblioteca personal, crean Concepts (explicaciones destiladas a partir de mandamientos), y opcionalmente se registran para construir un perfil público con un canon personal de 10 piezas.

No es un proyecto de tutorial. Es una app real, vibecodeada en Replit con asistencia de AI, que creció desde un CRUD simple hasta un monorepo con ~15 rutas de API, 98 tests, generación de imágenes OG para social sharing, un sistema de ranking por Wilson score, y un pipeline de moderación en tres capas.

Este capítulo no es una guía de cómo replicarlo. Es una autopsia: qué decisiones se tomaron, cuáles salieron bien, cuáles generaron deuda, y qué se aprendió del proceso de construir algo real con AI como copiloto.

---

## La arquitectura que emergió

### Monorepo con capas compartidas

```
/ (pnpm workspace root)
├── artifacts/
│   ├── api-server/          Express + TypeScript
│   └── 10commandments/      React + Vite SPA
├── lib/
│   ├── db/                  Drizzle ORM + PostgreSQL
│   ├── api-zod/             Schemas Zod compartidos
│   ├── api-spec/            OpenAPI spec (generado)
│   └── api-client-react/    TanStack Query hooks (generados)
```

La decisión de monorepo no fue consciente desde el día uno. Empezó como un solo directorio y se separó cuando el acoplamiento entre frontend y backend hizo imposible razonar sobre cambios. La separación en `artifacts/` (cosas que se despliegan) y `lib/` (cosas compartidas) es el resultado de dolor real, no de planificación.

Lo que sí fue una decisión deliberada: **los schemas de validación (Zod) viven en una librería compartida** entre cliente y servidor. Esto significa que cuando defines que un mandamiento necesita entre 20 y 180 caracteres, esa restricción se aplica en el frontend (feedback instantáneo) y en el backend (seguridad real) desde la misma fuente de verdad. Es el tipo de decisión que la AI no toma sola — tienes que pedirla.

### Stack

- **Backend**: Express 5 + TypeScript, PostgreSQL + Drizzle ORM, Pino (logging estructurado)
- **Frontend**: React 18 + Vite + TypeScript, Tailwind CSS v4, Radix UI, TanStack Query, Wouter (routing)
- **Shared**: Zod para validación, OpenAPI spec generado, hooks de TanStack Query generados desde el spec

La elección de Express sobre FastAPI (Python) fue pragmática: Replit tiene mejor soporte para el ecosistema Node, y el frontend ya era TypeScript. Compartir tipos entre cliente y servidor en el mismo lenguaje reduce una categoría entera de bugs.

---

## Decisiones de producto que importaron

### 1. Anonymous-first: votar sin cuenta

La decisión más importante del producto: **cualquiera puede votar sin crear cuenta.** Las cuentas son opcionales y desbloquean features adicionales (canon, perfil público, autoría con nombre), pero el core loop — leer, votar, guardar — funciona sin registro.

Esto tiene consecuencias técnicas directas:

- La identidad de voto se basa en un **signed cookie** (`tc_voter_id`), no en un user ID. Cada dispositivo tiene una identidad estable pero anónima.
- Hay un **triple fingerprint** para anti-fraude: cookie firmada (primaria), hash de IP+UserAgent+AcceptLanguage, y un legacy hash por retrocompatibilidad.
- La constraint de unicidad es `(postId, anonymousVoterId)` — un voto por dispositivo por mandamiento.
- Los votos se actualizan in-place (se sobreescribe el `voteValue`), no se borran y reinscriben.

Como PM, esta fue una decisión de producto que dictó la arquitectura de datos. Si hubiéramos exigido login para votar, toda la complejidad del fingerprinting desaparece — pero también desaparece el 90% de la participación.

### 2. Wilson score: ranking que no miente

El ranking no usa votos netos (`upvotes - downvotes`). Usa **Wilson score lower bound** al 95% de confianza. ¿Por qué importa?

Un mandamiento con 1 upvote y 0 downvotes tiene ratio del 100%, pero no debería rankear por encima de uno con 95 upvotes y 5 downvotes. Wilson score penaliza la incertidumbre: cuantos menos votos, más conservador es el ranking. Un mandamiento necesita *ganarse* su posición con volumen, no solo con un ratio favorable.

Esta decisión vino de investigar cómo Reddit y Hacker News rankean contenido. La implementación es una función pura de 10 líneas que vive en `lib/wilson.ts` — testeada con 8 tests unitarios. La AI la implementó correctamente al segundo intento después de darle la fórmula exacta y los edge cases.

### 3. Moderación en tres capas

El contenido generado por usuarios necesita moderación. La solución tiene tres capas:

1. **Cliente**: feedback visual (contador de caracteres, límites). Bypasseable — no es seguridad.
2. **Servidor** (`checkPostQuality`): un gatekeeper que evalúa cada submission *antes* de llegar a la base de datos. Rechaza contenido que viola reglas duras (menos de 5 palabras, exceso de mayúsculas, frases motivacionales baneadas). Cuarentena automática para contenido sospechoso (muy corto, patrones de fluff).
3. **Admin queue**: un humano revisa el contenido en cuarentena y los reports de abuso.

El pattern es robusto: la capa del cliente mejora la UX, la del servidor protege la integridad, y la humana cubre lo que las reglas automáticas no pueden detectar. Tres capas, tres niveles de confianza.

### 4. El Concept Incubation Loop

La feature más ambiciosa: un pipeline donde los mandamientos más valorados se convierten en semillas para Concepts — explicaciones más ricas y estructuradas. El flujo:

1. **Detección de señal**: mandamientos con `saveCount ≥ 3` o `upvotes ≥ 10 con ratio ≥ 0.55` se marcan como seeds.
2. **Banner en la UI**: el mandamiento muestra un indicador de "candidato a incubación".
3. **Submission de Concept**: un usuario crea un Concept con título, resumen, y secciones opcionales (whyItMatters, howToUseIt, example, limitation), linkando los mandamientos que lo inspiraron.
4. **El Concept vive**: con su propia página, sus propios votos (useful/weak en vez de agree/disagree), y los mandamientos fuente como tarjetas vivas debajo.

Esto es systems thinking aplicado a producto: los mandamientos generan señal → la señal identifica semillas → las semillas se cristalizan en Concepts → los Concepts dan contexto a los mandamientos. Un loop de retroalimentación positiva diseñado, no accidental.

---

## Lo que se descuidó (y lo que enseñó)

### El Drift Register: cuando código y producto hablan idiomas distintos

El capítulo 7 habla de nombres significativos. TenCommandments tiene un problema real de naming drift:

- El producto dice **Concept**, la tabla de la base de datos se llama `ideas`, y las rutas usan *ambos* (`/ideas` y `/concepts`).
- El producto dice **Library**, pero el almacenamiento era localStorage hasta que se migró a server-backed.
- La tabla `user_follows` suena a grafo social (seguidores), pero en realidad son bookmarks de contenido. Nadie sigue a nadie.

Cada una de estas inconsistencias es un trap para el próximo prompt. Si le pides a la AI "añade la funcionalidad de seguir usuarios", va a encontrar `user_follows` y asumir que ya existe. Y va a construir encima de una abstracción que no significa lo que parece.

La lección: **el naming drift es deuda técnica invisible**. No rompe el código, pero rompe la comunicación. Y en vibecoding, donde la AI toma decisiones basándose en nombres, es especialmente tóxico.

### Analytics rota

El hook de analytics del frontend (`use-analytics.ts`) disparaba peticiones `GET` al servidor. El servidor solo acepta `POST /events`. Resultado: cada pageview generaba un 404 silencioso. La feature de analytics estuvo rota durante iteraciones sin que nadie lo detectara, porque el error era silencioso y el happy path (la página carga) funcionaba perfectamente.

Esto es exactamente lo que el capítulo 17 advierte sobre error handling: **los errores silenciosos son los más peligrosos.** Si el hook hubiera logueado el error o si hubiera un test de integración que verificara que los eventos se registran, se habría detectado en minutos, no en semanas.

### Threshold drift: cliente y servidor discrepan

El sistema de incubación tiene thresholds para detectar mandamientos-semilla. El servidor usa `saves ≥ 3` y `ratio ≥ 0.55`. El cliente usa `saves ≥ 2` y `ratio ≥ 0.62`. Los números no coinciden.

¿El impacto? Un mandamiento puede aparecer como "candidato a incubación" en la UI pero no aparecer en el endpoint de seeds (o viceversa). El usuario ve una cosa, el servidor hace otra. Es confuso pero no catastrófico — *esta vez*. En otro contexto (pricing, permisos, seguridad), un threshold drift sería un bug de negocio.

La solución es obvia: los thresholds deberían vivir en la librería compartida (como los Zod schemas). La causa de que no lo hicieran: cada parte se construyó en prompts separados y nadie pidió explícitamente que los valores fueran compartidos.

### Features fantasma

El architecture doc menciona un "Drift Register" con cosas que se planificaron pero nunca existieron:

- **SSE para votos en tiempo real**: referenciada en docs y comentarios, nunca implementada.
- **Ruta `/incubation/distil`**: planificada, eliminada. El linking se hace vía `postIds` en el submission de Concepts.

Son fantasmas: artefactos de iteraciones anteriores que quedan en el código y la documentación, confundiendo a la AI en futuras sesiones. Cuando vibecodeamos, el contexto es frágil — la AI no sabe qué es código vivo y qué es código muerto a menos que se lo digas.

---

## Lo que salió bien

No todo es deuda. Algunas decisiones del proyecto son modelos a seguir:

- **Funciones puras extraídas para testabilidad**: `computeVoteDelta`, `wilsonScore`, `checkPostQuality` son funciones puras que no necesitan base de datos para testearse. 98 tests corren en segundos.
- **Rate limiting en todos los endpoints de escritura**: submissions (3/hora, 10/día), votos (5/30s burst, 30/10min sustained), concepts (2/hora), eventos (120/min). No es sofisticado, pero existe.
- **Logging estructurado con Pino**: no `console.log` sueltos, sino JSON logs con campos consistentes.
- **Graceful shutdown**: el interval del rate limiter hace `unref()` para no mantener el proceso vivo. Detalle pequeño, impacto real en tests y deploys.
- **OG images generadas server-side**: cada mandamiento y perfil tiene una imagen OG dinámica para social sharing. Satori + resvg-js con cache FIFO de 5 minutos.

---

## Lecciones aprendidas

### 1. El architecture doc es el artefacto más valioso del proyecto

No el código. El código cambia con cada prompt. El architecture doc — ese documento que dice qué existe, qué no existe, qué se llama cómo, y dónde están los cuerpos enterrados — es lo que permite que la siguiente sesión de vibecoding no destruya lo que construyó la anterior. Si solo pudieras tener un documento, este sería.

### 2. Las decisiones de producto dictan la complejidad técnica

Anonymous-first creó toda la complejidad del fingerprinting. El incubation loop creó la necesidad de thresholds compartidos. El canon de 10 piezas creó la necesidad de un perfil público con OG sharing. Cada decisión de producto es un iceberg: lo que el usuario ve es la punta, lo que el backend implementa es el 90% que está bajo el agua.

### 3. El naming es deuda que se paga con interés compuesto

Cada inconsistencia de naming (`ideas` vs `concepts`, `user_follows` como bookmarks) se multiplica en cada sesión de vibecoding. La AI lee los nombres y asume significado. Si el nombre miente, la AI construye sobre mentiras.

### 4. Los tests de funciones puras son la inversión con mejor ROI

98 tests. Los más valiosos no son los de integración (que necesitan base de datos y son frágiles), sino los de funciones puras: Wilson score, quality check, vote delta. Se escriben en minutos, corren en milisegundos, y detectan regresiones al instante.

### 5. El Drift Register debería existir desde el día uno

No al final, cuando ya has acumulado inconsistencias. Desde el primer momento en que el producto dice una cosa y el código dice otra, debería haber un registro explícito. No para resolverlo inmediatamente — sino para saber que existe.

---

*En el próximo capítulo cerramos la Parte IV con una biblioteca de prompts que funcionan — los prompts concretos que se usaron para construir, revisar, y mantener proyectos como este.*
