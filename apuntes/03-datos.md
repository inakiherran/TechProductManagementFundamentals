# Cap 3. Dónde viven los datos
<!-- SCOPE: SQL vs NoSQL, ACID, índices, connection pooling, replicación, sharding. Decisiones de PM. ~5 páginas -->
<!-- FUENTE: CATEGORIAS.md cat. 7 -->
<!-- CIERRE: "Lo que un PM debe preguntar" -->

Si el backend es el sistema nervioso de tu producto, la base de datos es la memoria. Todo lo que tu app "recuerda" entre requests — usuarios, pedidos, configuraciones, historial — vive en una base de datos. Y la decisión de *qué tipo* de base de datos usar, *cómo* organizarla, y *cómo* acceder a ella afecta directamente al rendimiento, al coste, y a las features que puedes (o no puedes) construir.

Este capítulo no te va a enseñar SQL. Te va a enseñar a entender por qué tu equipo dice "necesitamos un índice aquí", por qué una query "se vuelve lenta cuando crecemos", y cuándo tiene sentido considerar algo distinto a la base de datos relacional de toda la vida.

---

## 3.1 Bases de datos relacionales: el estándar que domina

La inmensa mayoría de aplicaciones web usan una base de datos relacional: **PostgreSQL**, **MySQL**, **SQL Server**. La idea es simple y elegante:

- Los datos se organizan en **tablas** (como hojas de Excel con columnas fijas).
- Cada fila es un **registro** (un usuario, un pedido, un producto).
- Las tablas se relacionan entre sí mediante **claves foráneas** (el pedido tiene un `user_id` que apunta a la tabla de usuarios).
- Para consultar datos, usas **SQL** (Structured Query Language): un lenguaje declarativo donde describes *qué quieres*, no *cómo obtenerlo*.

```sql
SELECT u.name, COUNT(o.id) as total_orders
FROM users u
JOIN orders o ON o.user_id = u.id
WHERE u.created_at > '2025-01-01'
GROUP BY u.name
ORDER BY total_orders DESC;
```

No necesitas escribir SQL como PM, pero sí leerlo a nivel conceptual: esta query pide "el nombre de cada usuario creado después del 1 de enero de 2025 y cuántos pedidos tiene, ordenados de más a menos". Si puedes leer esto, puedes validar que tu equipo está construyendo lo que pediste.

**¿Por qué el modelo relacional domina?** Porque ofrece garantías muy fuertes de integridad. Si dices "cada pedido debe tener un usuario válido", la base de datos *impide* crear un pedido con un `user_id` que no existe. Si dices "el email debe ser único", la base de datos rechaza duplicados. Estas reglas viven en la base de datos, no en tu código — lo cual significa que ni un bug en la app ni un script mal hecho pueden corromper esas invariantes.

---

## 3.2 ACID: las cuatro garantías que protegen tus datos

Cuando un usuario hace una transferencia bancaria — mover 100€ de la cuenta A a la cuenta B — necesitas que pasen dos cosas: restar de A *y* sumar a B. Si falla a mitad (se resta de A pero no se suma a B), el dinero desaparece. Las bases de datos relacionales previenen esto con **transacciones ACID**:

- **Atomicity (Atomicidad)**: la transacción es todo o nada. Si una parte falla, todo se revierte. No hay estado intermedio.
- **Consistency (Consistencia)**: la transacción lleva la base de datos de un estado válido a otro estado válido. Las reglas de integridad (claves foráneas, constraints) se respetan siempre.
- **Isolation (Aislamiento)**: transacciones concurrentes no se ven entre sí a mitad de camino. Si dos usuarios compran el último producto a la vez, uno lo consigue y otro recibe un error — no se vende dos veces.
- **Durability (Durabilidad)**: una vez que la transacción se confirma (`COMMIT`), los datos están guardados aunque el servidor se apague un segundo después.

**¿Cuándo le importa ACID a un PM?**

Siempre que tu producto maneje datos donde la inconsistencia tenga consecuencias reales: dinero, inventario, reservas, votos, expedientes médicos. Si tu app vende entradas de concierto y dos personas compran la última entrada al mismo tiempo, ACID es lo que garantiza que solo una la consigue.

Hay aplicaciones donde ACID es menos crítico: un contador de "likes" que se desfasa por un segundo no es un desastre. Un feed de redes sociales que muestra un post de hace 2 segundos en vez del último tampoco. Esta distinción importa porque las alternativas a las bases de datos relacionales a menudo relajan estas garantías a cambio de rendimiento o escalabilidad.

### Niveles de aislamiento: el knob que nadie te explica

El aislamiento entre transacciones no es binario. Las bases de datos ofrecen varios niveles, cada uno con un tradeoff entre seguridad y rendimiento:

| Nivel | Qué permite | Riesgo | Rendimiento |
|-------|-------------|--------|-------------|
| **Read Uncommitted** | Leer datos no confirmados de otras transacciones | Dirty reads (leer datos que se revertirán) | Máximo |
| **Read Committed** | Solo leer datos confirmados | Non-repeatable reads (leer un valor que cambia entre dos lecturas) | Alto |
| **Repeatable Read** | Las filas leídas no cambian durante la transacción | Phantom reads (aparecen filas nuevas) | Medio |
| **Serializable** | Transacciones completamente aisladas | Ninguno | Mínimo |

PostgreSQL usa **Read Committed** por defecto. Es un buen equilibrio para la mayoría de aplicaciones. Si tu equipo te dice "necesitamos Serializable para esta operación", significa que hay un caso donde la concurrencia puede causar datos inconsistentes, y están pagando el coste de rendimiento para prevenirlo.

---

## 3.3 Índices: por qué unas queries vuelan y otras arrastran

Imagina una biblioteca con 10 millones de libros sin catálogo. Para encontrar "El Quijote" hay que recorrer estantería por estantería. Eso es lo que hace una base de datos sin índice: un **full table scan**, recorriendo cada fila hasta encontrar lo que busca.

Un **índice** es el catálogo: una estructura de datos ordenada que permite encontrar filas rápidamente sin escanear toda la tabla.

**¿Cómo funciona?** La mayoría de bases de datos usan una estructura llamada **B+Tree**: un árbol equilibrado donde los datos están en las hojas, enlazadas entre sí. Buscar un valor en un B+Tree con 10 millones de filas requiere ~23 saltos (log base 2), no 10 millones de comparaciones.

Los tipos de índice que importan:

- **Primary Key index**: automáticamente creado. El `id` de cada tabla. En PostgreSQL es un B+Tree donde las hojas contienen las filas completas (**clustered index**).
- **Secondary index**: índices que creas sobre columnas que se buscan frecuentemente. `CREATE INDEX idx_email ON users(email)`. El índice apunta a las filas, pero no las contiene — después del índice hay que "ir a buscar" la fila completa.
- **Índice compuesto**: sobre múltiples columnas. `CREATE INDEX idx_status_date ON orders(status, created_at)`. El orden importa: este índice es eficiente para filtrar por status y luego por fecha, pero no al revés.
- **Partial index**: solo indexa filas que cumplen una condición. `CREATE INDEX idx_active ON users(email) WHERE active = true`. Más pequeño, más rápido, perfecto si el 90% de tus queries filtran por usuarios activos.

**Lo que un PM debe entender sobre índices:**

1. **Los índices aceleran las lecturas pero ralentizan las escrituras.** Cada `INSERT` y `UPDATE` debe actualizar no solo la tabla sino todos los índices. Una tabla con 15 índices será lenta para escribir.
2. **Los índices ocupan espacio.** Un índice sobre una columna de 10 millones de filas puede ocupar cientos de MB en disco y en memoria.
3. **El problema más común de rendimiento** en una app que "va lenta" es una query sin índice adecuado. Si tu equipo dice "la pantalla de listado tarda 8 segundos", lo primero que hay que mirar es si las queries tienen índices.
4. **`EXPLAIN ANALYZE`** es el comando que muestra cómo la base de datos ejecuta una query. Si ves "Seq Scan" (escaneo secuencial) en una tabla grande, falta un índice.

---

## 3.4 Connection pooling: el recurso invisible que se agota

En el Capítulo 1 mencionamos que la aplicación mantiene un **connection pool** con la base de datos. Vamos a profundizar, porque este es uno de los puntos de fallo más traicioneros.

Abrir una conexión a una base de datos es caro: handshake TCP, autenticación, negociación de protocolo. Cada conexión consume memoria tanto en la app como en la base de datos. PostgreSQL, por ejemplo, crea un **proceso nuevo** por cada conexión — 100 conexiones = 100 procesos, cada uno consumiendo ~5-10 MB de RAM.

Por eso se usa un **connection pool**: un conjunto de conexiones pre-abiertas que se comparten entre los requests de la aplicación.

```
App (100 requests simultáneos)
    → Connection Pool (20 conexiones)
        → PostgreSQL (20 procesos)
```

Los requests que no pueden obtener una conexión esperan en cola. Si la cola es demasiado larga, se produce un timeout.

**Herramientas de pooling externas** como **PgBouncer** (para PostgreSQL) se colocan entre la app y la base de datos, multiplicando la eficiencia: pueden servir 1.000 requests de la app con solo 50 conexiones reales a PostgreSQL, multiplexando las consultas.

**Los problemas que un PM debe conocer:**

- **Connection leak**: el código toma una conexión del pool pero no la devuelve (un error no capturado, un timeout no manejado). El pool se va vaciando hasta que no quedan conexiones disponibles. La app se congela. Todo funciona excepto las operaciones que tocan la base de datos — que son casi todas.
- **Pool demasiado pequeño**: muchos requests esperan → latencia alta → timeouts → usuarios frustrados.
- **Pool demasiado grande**: demasiadas conexiones → PostgreSQL consume toda la RAM → el servidor se cae.
- **El número mágico**: el tamaño óptimo del pool no es "cuantas más mejor". La fórmula clásica es `pool_size = (cores * 2) + discos_efectivos`. Para la mayoría de apps, un pool de 10-30 conexiones es más que suficiente.

---

## 3.5 NoSQL: cuando las tablas no son suficientes

"NoSQL" no significa "anti-SQL". Significa **Not Only SQL**: hay problemas donde el modelo relacional no es la mejor herramienta. Cada tipo de base de datos NoSQL está optimizada para un patrón de acceso distinto.

### Documental: MongoDB, CouchDB

Los datos se almacenan como **documentos JSON** (o BSON en MongoDB). No hay esquema fijo: un documento puede tener campos que otro no tiene.

```json
{
  "user_id": "abc123",
  "name": "Laura",
  "addresses": [
    {"type": "home", "city": "Madrid"},
    {"type": "work", "city": "Barcelona"}
  ],
  "preferences": {"theme": "dark", "notifications": true}
}
```

**Cuándo brilla**: cuando tus datos son heterogéneos (cada registro tiene campos distintos), cuando necesitas desarrollo rápido sin migraciones de esquema, o cuando tus datos se leen/escriben como "objetos completos" sin joins complejos.

**El tradeoff**: sin esquema fijo, la validación de datos depende enteramente de tu código. Si un bug guarda `"age": "treinta"` en vez de `"age": 30`, la base de datos no te avisa. Y los joins entre colecciones son posibles pero mucho menos eficientes que en SQL.

### Key-Value: Redis, Memcached

La estructura más simple: una clave apunta a un valor. Como un diccionario gigante.

```
"session:abc123" → {"user_id": 42, "role": "admin", "expires": "2025-07-01"}
"cache:user:42"  → {"name": "Laura", "email": "laura@..."}
```

**Cuándo brilla**: caché (guardar resultados de queries costosas), sesiones, contadores, rate limiting. Redis vive en **memoria RAM**, así que las lecturas toman microsegundos, no milisegundos.

**El tradeoff**: sin queries complejas. No puedes pedir "todos los usuarios que se registraron ayer". Solo puedes pedir "el valor de esta clave". Y la memoria RAM es mucho más cara que el disco.

### Columnar: Cassandra, ScyllaDB

En vez de guardar datos por filas (como las relacionales), los guardan por **columnas**. Cada columna se almacena de forma contigua en disco.

**Cuándo brilla**: escrituras masivas (logs, eventos, métricas), datos de series temporales. Cassandra puede ingerir millones de escrituras por segundo distribuidas entre muchos nodos.

**El tradeoff**: consistencia eventual (un nodo puede tener datos ligeramente distintos a otro durante unos segundos). Las lecturas complejas son caras. El modelo de datos se diseña en función de las queries que vas a hacer, no de las relaciones entre entidades.

### Grafos: Neo4j, Amazon Neptune

Los datos se modelan como **nodos** y **aristas** (relaciones). Las relaciones son ciudadanos de primera clase, no joins calculados.

**Cuándo brilla**: redes sociales ("amigos de amigos"), grafos de conocimiento, detección de fraude, sistemas de recomendación. "¿Qué productos compraron personas que también compraron X?" es una query natural en un grafo y un dolor en SQL.

**El tradeoff**: para operaciones CRUD simples (crear usuario, leer perfil) es overkill. El ecosistema es más pequeño y la curva de aprendizaje es real.

### La tabla de decisión

| Necesidad | Tipo recomendado | Ejemplo |
|-----------|------------------|---------|
| Datos estructurados con relaciones, integridad crítica | Relacional | PostgreSQL, MySQL |
| Objetos heterogéneos, esquema flexible, desarrollo rápido | Documental | MongoDB |
| Caché, sesiones, contadores, datos efímeros | Key-Value | Redis |
| Escrituras masivas, series temporales, logs | Columnar | Cassandra |
| Relaciones complejas entre entidades | Grafos | Neo4j |

**La regla para un PM:** empieza con PostgreSQL. En serio. Cubre el 90% de los casos. Solo considera NoSQL cuando tengas un problema concreto que PostgreSQL no resuelva bien, y puedas articular cuál es ese problema. "MongoDB es más moderno" no es un argumento; "necesitamos esquema flexible porque cada tipo de evento tiene campos distintos y migrar la tabla cada semana no es viable" sí lo es.

---

## 3.6 Replicación: copias para disponibilidad y rendimiento

Cuando tu base de datos es un solo servidor y ese servidor se cae, tu app entera se cae. La solución es **replicación**: mantener copias de los datos en múltiples servidores.

### Leader-Follower (Master-Slave)

El modelo más común:

- Un servidor **leader** (o master) recibe todas las escrituras.
- Uno o más servidores **follower** (o replica) reciben copias de los datos y sirven lecturas.
- Si el leader se cae, un follower se promueve a leader (**failover**).

```
Escrituras → [Leader] → replica → [Follower 1] ← Lecturas
                      → replica → [Follower 2] ← Lecturas
```

**Beneficios**: las lecturas se distribuyen entre múltiples servidores (más capacidad), y si el leader cae, hay un respaldo.

**El tradeoff**: hay un **replication lag** — un breve período (milisegundos a segundos) donde un follower no tiene los datos más recientes del leader. Si un usuario crea un pedido (escritura al leader) e inmediatamente recarga la página (lectura de un follower), puede no ver su pedido. Esto se llama **read-after-write consistency**, y tiene soluciones (leer del leader para datos propios, o esperar a la confirmación de replicación).

---

## 3.7 Sharding: dividir para conquistar

La replicación resuelve las lecturas, pero no las escrituras: todo pasa por un solo leader. Cuando tu tabla de eventos tiene 2.000 millones de filas y sigue creciendo, un solo servidor no puede manejar el volumen de escrituras ni el tamaño en disco. La solución es **sharding** (particionado horizontal): dividir la tabla entre múltiples servidores.

```
Shard 1: usuarios A-M  →  [Servidor 1]
Shard 2: usuarios N-Z  →  [Servidor 2]
```

Estrategias de sharding:

- **Hash-based**: se aplica una función hash al shard key (`user_id % num_shards`). Distribución uniforme, pero no puedes hacer range queries eficientes.
- **Range-based**: se divide por rangos del shard key (usuarios 1-1M en shard 1, 1M-2M en shard 2). Permite range queries, pero puede generar **hotspots** si un rango es más activo.
- **Geographic**: datos de usuarios europeos en un servidor europeo, americanos en un americano. Reduce latencia y cumple regulaciones de datos (GDPR).

**El tradeoff del sharding es brutal:**

- Los joins entre shards son carísimos o imposibles.
- Las transacciones entre shards son extremadamente complejas.
- Rebalancear shards (cuando uno crece más que otro) es una operación delicada.
- La complejidad operacional se multiplica.

**La regla de PM**: el sharding es una solución para problemas de escala real (millones de usuarios activos, miles de millones de filas). Si tu app tiene 100.000 usuarios, PostgreSQL en un buen servidor con buenos índices y un par de réplicas de lectura es más que suficiente. El sharding es el último recurso, no el primero.

---

## 3.8 El teorema CAP: el tradeoff imposible

En sistemas distribuidos (datos repartidos entre múltiples servidores), existe un teorema fundamental:

> **De Consistency, Availability y Partition Tolerance, solo puedes garantizar dos de tres.**

- **Consistency**: todos los nodos ven los mismos datos al mismo tiempo.
- **Availability**: cada request recibe una respuesta (aunque no sea la más reciente).
- **Partition Tolerance**: el sistema sigue funcionando aunque la red entre nodos falle.

En la práctica, las particiones de red **siempre ocurren** (un cable se corta, un switch falla, un datacenter se aísla). Así que la elección real es entre:

- **CP** (Consistency + Partition Tolerance): cuando hay una partición, el sistema rechaza requests antes que devolver datos inconsistentes. PostgreSQL, MongoDB (por defecto).
- **AP** (Availability + Partition Tolerance): cuando hay una partición, el sistema sigue respondiendo con los datos que tiene, aunque puedan estar desactualizados. Cassandra, DynamoDB.

**¿Qué elige un PM?** Depende de qué es peor para tu producto:

- Si un usuario ve un saldo bancario de hace 5 minutos y transfiere dinero que ya no tiene → necesitas **CP**.
- Si un usuario no ve un post de Instagram que se publicó hace 3 segundos → toleras **AP** (mejor disponibilidad, consistencia eventual).

La mayoría de las aplicaciones no necesitan pensar en CAP porque usan un solo servidor PostgreSQL. CAP aparece cuando distribuyes datos entre múltiples nodos, y ese momento suele coincidir con una escala donde ya tienes ingenieros que entienden estos tradeoffs.

---

## Lo que un PM debe preguntar

**Sobre la elección de base de datos:**
- ¿Por qué estamos usando esta base de datos y no otra? ¿Cuál fue el criterio?
- ¿Necesitamos realmente NoSQL o es una preferencia personal del equipo? ¿Cuál es el patrón de acceso que lo justifica?
- Si usamos múltiples bases de datos (PostgreSQL + Redis, por ejemplo), ¿cuál es la fuente de verdad y cuál es caché?

**Sobre rendimiento:**
- ¿Las queries más frecuentes tienen índices adecuados? ¿Cuándo fue la última vez que alguien revisó el `EXPLAIN ANALYZE`?
- ¿Cuál es la query más lenta del sistema? ¿Cuánto tarda y con qué frecuencia se ejecuta?
- ¿Cuál es el tamaño de nuestro connection pool? ¿Alguna vez se satura? ¿Hemos tenido connection leaks?

**Sobre integridad:**
- ¿Las reglas de negocio críticas están enforced a nivel de base de datos (constraints, foreign keys) o solo en el código de la app?
- ¿Qué nivel de aislamiento usan nuestras transacciones? ¿Hay operaciones donde la concurrencia puede causar datos incorrectos?
- Si dos usuarios modifican el mismo recurso al mismo tiempo, ¿qué pasa?

**Sobre escala y disponibilidad:**
- ¿Tenemos réplicas de lectura? ¿El replication lag afecta a la experiencia de usuario?
- ¿Cuánto tardaría un failover si el servidor principal se cae? ¿Es automático o manual?
- ¿Cuánto crecen nuestros datos al mes? ¿Cuándo necesitaremos pensar en sharding (o al menos en archivar datos viejos)?

**Sobre backups:**
- ¿Tenemos backups automáticos? ¿Cada cuánto?
- ¿Alguien ha probado a restaurar un backup? (Un backup que no se ha probado no es un backup.)
- ¿Cuánto tiempo tardaríamos en recuperarnos de una pérdida total de datos?

---

*Anterior: [← Cap 2. Protocolos que necesitas conocer](02-protocolos.md)*  
*Siguiente: [Cap 4. Escalar sin reescribir →](04-escalar.md)*
