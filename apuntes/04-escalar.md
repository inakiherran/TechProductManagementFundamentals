# Cap 4. Escalar sin reescribir
<!-- SCOPE: Vertical vs horizontal, caching, load balancing, CDN, message brokers. Qué rompe primero. ~5 páginas -->
<!-- FUENTE: CATEGORIAS.md cat. 6, 9.4, 9.5, 18 -->
<!-- CIERRE: "Lo que un PM debe preguntar" -->

Tu app tiene 500 usuarios y funciona perfectamente. Un día un influencer la menciona, y de repente tienes 50.000 usuarios intentando entrar al mismo tiempo. La página tarda 12 segundos en cargar. Algunas peticiones devuelven errores. Otras simplemente no responden. El servidor está al 100% de CPU. La base de datos no da abasto. Tu equipo está en modo pánico.

Este escenario no es hipotético — es el momento donde la mayoría de productos descubren que "funcionar" y "funcionar a escala" son problemas completamente distintos. Este capítulo te enseña las herramientas y patrones que existen para crecer sin tener que reescribir tu app desde cero. Y, lo que es más importante, te enseña a identificar **qué rompe primero**.

---

## 4.1 Vertical vs horizontal: las dos direcciones para crecer

Cuando tu servidor no da más de sí, tienes dos opciones fundamentales.

### Scaling vertical: una máquina más grande

Más CPU, más RAM, más disco. Tu servidor tiene 2 cores y 4 GB de RAM → lo subes a 8 cores y 32 GB. Tu base de datos funciona en un disco HDD → lo cambias por un SSD NVMe.

**Ventajas:**
- Cero cambios en el código. La app no sabe (ni le importa) si corre en una máquina pequeña o grande.
- Cero complejidad operacional. Sigue siendo un solo servidor.

**Límites:**
- Hay un techo físico. La máquina más grande que puedes comprar en AWS tiene 448 cores y 24 TB de RAM. Cuesta más de 100 dólares la hora.
- Es un **single point of failure**. Si ese servidor se cae, todo se cae.
- El coste crece de forma no lineal: duplicar la potencia suele costar más del doble.

**Para un PM**: scaling vertical es tu primera línea de defensa y la más fácil de ejecutar. "Sube el tamaño de la instancia" es una decisión de 5 minutos que puede darte semanas o meses de respiro mientras planificas una solución más sostenible.

### Scaling horizontal: más máquinas

En vez de una máquina más grande, pones **varias máquinas** haciendo el mismo trabajo, con un **load balancer** delante que reparte el tráfico.

```
                    ┌─── [Servidor 1]
[Usuarios] → [LB] ─┼─── [Servidor 2]
                    └─── [Servidor 3]
```

**Ventajas:**
- Sin techo teórico: necesitas más capacidad → añades más servidores.
- Resiliencia: si un servidor se cae, los demás absorben el tráfico.
- Coste proporcional: pagas por lo que usas, y puedes escalar dinámicamente (auto-scaling).

**Requisito fundamental: tu app debe ser stateless.** Si el Servidor 1 guarda datos de sesión en memoria y el siguiente request del mismo usuario llega al Servidor 2, esos datos se pierden. Para escalar horizontalmente, todo el estado debe vivir fuera del servidor: en la base de datos, en Redis, en cookies firmadas, o en tokens JWT. Esto no es solo una buena práctica — es un prerequisito.

**Para un PM**: escalar horizontalmente requiere que la arquitectura esté preparada. Si tu equipo no ha diseñado la app como stateless desde el principio, la migración puede ser costosa. La pregunta "¿nuestra app es stateless?" debería hacerse al principio del proyecto, no cuando el servidor está ardiendo.

---

## 4.2 Load balancing: repartir el trabajo

El **load balancer** es el componente que distribuye el tráfico entre tus servidores. Puede ser hardware dedicado, software (Nginx, HAProxy, Envoy), o un servicio cloud (AWS ALB, Cloudflare).

### Algoritmos de distribución

| Algoritmo | Cómo funciona | Cuándo usarlo |
|-----------|---------------|---------------|
| **Round Robin** | Turno rotatorio: 1, 2, 3, 1, 2, 3... | Servidores idénticos, requests homogéneos |
| **Least Connections** | Envía al servidor con menos conexiones activas | Requests con duración variable |
| **IP Hash** | La IP del cliente determina el servidor | Cuando necesitas que el mismo usuario vaya siempre al mismo servidor (sticky sessions) |
| **Weighted** | Servidores con más capacidad reciben más tráfico | Servidores heterogéneos |

### L4 vs L7: dos niveles de inteligencia

- **L4 (capa de transporte)**: el load balancer mira solo las IPs y puertos TCP. Es rápido y barato, pero ciego al contenido. No sabe si el request es un `GET /api/users` o un `POST /api/payments`.
- **L7 (capa de aplicación)**: el load balancer inspecciona el request HTTP. Puede enrutar por URL (`/api/*` al backend, `/static/*` al CDN), por header, por cookie. Más potente, más costoso en CPU.

**Para un PM**: L7 permite decisiones de routing inteligentes que afectan al producto. Por ejemplo: enviar el tráfico de la API a un cluster de servidores y el tráfico de WebSockets a otro. O hacer **canary deployments**: enviar el 5% del tráfico a la nueva versión y el 95% a la versión estable.

### Health checks

El load balancer necesita saber qué servidores están vivos. Los health checks son peticiones periódicas:

- **Liveness** (`/health/live`): "¿el proceso está corriendo?" Si no responde, el servidor está muerto.
- **Readiness** (`/health/ready`): "¿puede recibir tráfico?" Un servidor puede estar vivo pero no listo (arrancando, esperando conexión a la DB, recargando caché).

Si un servidor falla el health check, el load balancer deja de enviarle tráfico. Cuando se recupera, vuelve a la rotación. Esto es lo que hace que tu app sea resiliente: un servidor puede caerse y los usuarios no se enteran.

---

## 4.3 Caching: la técnica más rentable que existe

Si tu app recibe 10.000 requests por minuto pidiendo la lista de productos, y esa lista cambia una vez al día, no tiene sentido consultar la base de datos 10.000 veces. El **caching** almacena el resultado de una operación costosa y lo reutiliza.

### Los niveles de caché

La caché no es un solo lugar — es una cadena de capas, de más cerca del usuario a más cerca del dato:

```
[Navegador] → [CDN] → [Reverse Proxy] → [App (Redis)] → [Base de datos]
```

| Nivel | Dónde vive | Qué cachea | Quién lo controla |
|-------|------------|------------|-------------------|
| **Navegador** | En el dispositivo del usuario | Imágenes, CSS, JS, responses API | Headers HTTP (`Cache-Control`, `ETag`) |
| **CDN** | En servidores edge globales | Assets estáticos, páginas completas | Configuración del CDN |
| **Reverse Proxy** | Nginx/Varnish delante de la app | Responses HTTP completas | Config del proxy |
| **Aplicación** | Redis/Memcached | Resultados de queries, objetos computados | Tu código |
| **Base de datos** | Query cache interna | Resultados de queries SQL | Config de la DB (generalmente automático) |

### Estrategias de caché

- **Cache-aside** (la más común): la app primero mira en la caché. Si está (cache hit), devuelve el resultado. Si no (cache miss), consulta la DB, guarda el resultado en caché, y lo devuelve.
- **Write-through**: cada escritura actualiza la caché *y* la DB simultáneamente. La caché siempre está actualizada, pero las escrituras son más lentas.
- **Write-behind**: la escritura va a la caché primero y a la DB después (asíncronamente). Escrituras ultra-rápidas, pero si la caché se cae antes de persistir en la DB, pierdes datos.

### El problema eterno: invalidación

> "Solo hay dos cosas difíciles en informática: invalidación de caché y nombrar cosas." — Phil Karlton

¿Cuándo borras o actualizas la caché?

- **TTL (Time To Live)**: la caché expira automáticamente después de N segundos. Simple y predecible. Si el TTL es 60 segundos, los usuarios pueden ver datos hasta 1 minuto desactualizados.
- **Invalidación por evento**: cuando los datos cambian, borras la caché explícitamente. Más preciso, pero requiere que cada escritura sepa qué cachés afecta.
- **Versionado**: la clave de caché incluye una versión (`products:v3`). Cuando los datos cambian, incrementas la versión. Las claves viejas expiran por TTL.

**Cache stampede**: cuando una clave de caché expira y 1.000 requests llegan simultáneamente, todos ven un cache miss y todos consultan la DB al mismo tiempo. La DB se sobrecarga. Soluciones: **lock** (solo un request reconstruye la caché, los demás esperan) o **pre-warming** (renovar la caché antes de que expire).

**Para un PM**: la caché es la palanca de rendimiento más rentable. Pero introduce una pregunta constante: **¿cuánto retraso en los datos es aceptable?** Si tu dashboard de ventas se actualiza cada 5 minutos y eso es aceptable, puedes cachear agresivamente. Si tu inventario necesita ser en tiempo real, la caché no puede tener más de unos segundos de TTL. Esta es una decisión de producto, no de ingeniería.

---

## 4.4 CDN: acercar el contenido al usuario

Un **CDN** (Content Delivery Network) es una red de servidores distribuidos por el mundo que almacenan copias de tu contenido. Cuando un usuario en Tokio pide una imagen que está en tu servidor de Virginia, en vez de cruzar el Pacífico, la imagen se sirve desde un edge node en Japón.

**Qué cachea un CDN:**
- Assets estáticos: imágenes, CSS, JavaScript, fuentes, vídeos.
- Páginas HTML completas (si son iguales para todos los usuarios).
- Responses de API que no varían por usuario (catálogo público, configuración).

**Qué NO debe cachear:**
- Datos personalizados por usuario (mi perfil, mi carrito, mis notificaciones).
- Respuestas a operaciones de escritura (POST, PUT, DELETE).

**Proveedores comunes**: Cloudflare, AWS CloudFront, Fastly, Vercel Edge Network.

**El impacto es dramático.** Un asset servido desde un CDN local tarda ~10-30ms. El mismo asset servido desde tu servidor en otra región puede tardar 200-500ms. Para una página con 50 assets, la diferencia es de segundos.

**Para un PM**: si tu app tiene usuarios internacionales y no usa CDN, estás regalando rendimiento. La configuración es relativamente simple y el coste es bajo (Cloudflare tiene un tier gratuito). La pregunta no es "¿deberíamos usar un CDN?" sino "¿por qué no lo estamos usando ya?".

---

## 4.5 Procesamiento asíncrono: sacar trabajo del request

No todo lo que hace tu app necesita ocurrir *mientras el usuario espera*. Si alguien sube una foto de perfil, el request necesita guardar la referencia, pero no necesita generar 5 tamaños de thumbnail, aplicar filtros de contenido, y actualizar el índice de búsqueda — todo eso puede pasar después.

El patrón es simple:

1. El request llega y encola un **job** en un message broker (Redis, RabbitMQ, SQS).
2. El request responde inmediatamente: `202 Accepted` ("lo tenemos, estamos en ello").
3. Uno o más **workers** en background toman el job de la cola y lo procesan.

```
[Request] → API: "sube foto" → 202 Accepted
                ↓
          [Cola de mensajes]
                ↓
    [Worker 1: thumbnails]
    [Worker 2: análisis de contenido]
    [Worker 3: actualizar búsqueda]
```

**Tecnologías comunes:**
- **Celery** (Python) + Redis/RabbitMQ como broker.
- **BullMQ** (Node.js) + Redis.
- **Sidekiq** (Ruby) + Redis.
- **Amazon SQS** / **Google Cloud Tasks** (managed).

**Lo que un PM debe considerar:**

- **La experiencia de usuario cambia.** El usuario no ve el resultado inmediatamente. Necesitas diseñar un estado intermedio: "tu foto se está procesando", un spinner, o una actualización cuando el job termina (via WebSocket o polling).
- **Los jobs pueden fallar.** ¿Qué pasa si el servicio de thumbnails se cae? El job debe reintentarse con **backoff exponencial** (esperar 1s, luego 2s, luego 4s, luego 8s). Después de N reintentos, va a una **dead letter queue** (DLQ) para revisión manual.
- **Los jobs deben ser idempotentes.** Un job puede ejecutarse más de una vez (at-least-once delivery). Si el job "enviar email de bienvenida" se ejecuta dos veces, el usuario recibe dos emails. El job debe verificar si ya se ejecutó antes de actuar.

---

## 4.6 Qué rompe primero: anatomía de un cuello de botella

Cuando tu app "va lenta", el primer instinto es añadir más servidores. Pero escalar horizontalmente no sirve de nada si el cuello de botella está en otro sitio. Antes de escalar, hay que **diagnosticar**.

### La secuencia habitual de lo que se rompe

1. **La base de datos** (lo más frecuente). Queries sin índice, connection pool saturado, una tabla que creció demasiado. Síntoma: los response times suben gradualmente.

2. **El CPU del servidor de aplicación.** Operaciones computacionalmente caras dentro del request (serialización pesada, procesamiento de imágenes, cálculos complejos). Síntoma: el CPU está al 100%, pero la DB está tranquila.

3. **La memoria.** Leaks de memoria, cachés en memoria que crecen sin límite, demasiadas conexiones abiertas. Síntoma: la app se cae periódicamente y se recupera al reiniciar (el clásico "reiniciar resuelve el problema por un rato").

4. **La red.** Payloads demasiado grandes, falta de compresión, demasiados requests entre servicios. Síntoma: latencia alta pero CPU y DB están bien.

5. **Dependencias externas.** Una API de terceros que tarda 3 segundos en responder. Síntoma: solo algunos requests son lentos, los que tocan esa dependencia.

### Las métricas que importan

- **P95 / P99 latency**: el tiempo que tardan el 95% o 99% de los requests. Mucho más útil que el promedio (un promedio de 200ms puede esconder un P99 de 5 segundos — el 1% de tus usuarios está sufriendo).
- **Throughput**: requests por segundo que puede manejar tu sistema.
- **Error rate**: porcentaje de requests que devuelven 5xx.
- **Saturación**: CPU %, memoria %, conexiones DB activas vs disponibles, tamaño de colas.

**Para un PM**: no preguntes "¿la app va rápida?". Pregunta "¿cuál es nuestro P95?" y "¿qué componente está más cerca de su límite?". La respuesta te dice no solo cómo están las cosas hoy, sino cuánto margen tienes antes del próximo problema.

---

## 4.7 Stateful vs Stateless: la decisión que condiciona todo

Este concepto ya ha aparecido varias veces, pero merece su propia sección porque **es la decisión arquitectónica que más afecta a la capacidad de escalar**.

- **Stateless**: cada request es independiente. El servidor no recuerda requests anteriores. Toda la información necesaria viaja en el request (token JWT, parámetros). Cualquier servidor puede manejar cualquier request.
- **Stateful**: el servidor mantiene estado entre requests. Sesiones en memoria, conexiones WebSocket, datos de usuario cacheados localmente. El request debe llegar al servidor específico que tiene su estado.

| Aspecto | Stateless | Stateful |
|---------|-----------|----------|
| Escalar horizontalmente | Trivial | Complejo (sticky sessions, sincronización) |
| Resiliencia | Un servidor cae → cero impacto | Un servidor cae → usuarios afectados pierden estado |
| Simplicidad de código | Mayor (sin gestión de estado) | Menor (hay que gestionar estado y sincronización) |
| Latencia | Potencialmente mayor (hay que reconstruir contexto) | Potencialmente menor (el estado ya está en memoria) |

**La regla práctica:** haz todo stateless excepto cuando la feature lo requiera explícitamente (WebSockets para chat, sesiones de streaming). Y cuando algo sea stateful, aísla esa parte para que el resto del sistema pueda escalar libremente.

---

## Lo que un PM debe preguntar

**Sobre la estrategia de escala:**
- ¿Nuestra app es stateless? Si no, ¿qué estado mantiene cada servidor y qué pasaría si ese servidor se cae?
- ¿Hemos definido cuántos usuarios concurrentes soporta la configuración actual? ¿Cuál es nuestro margen antes de que algo se rompa?
- ¿Tenemos auto-scaling configurado, o dependemos de que alguien escale manualmente?

**Sobre caching:**
- ¿Qué estamos cacheando y con qué TTL? ¿El TTL es coherente con las expectativas del usuario sobre la frescura de los datos?
- ¿Hemos medido nuestro cache hit ratio? (Un ratio bajo significa que la caché no está sirviendo para nada.)
- ¿Qué pasa si Redis se cae? ¿La app sigue funcionando (más lenta) o se cae también?

**Sobre CDN:**
- ¿Nuestros assets estáticos se sirven desde un CDN?
- ¿Hemos configurado los headers de caché correctamente? (Un asset con `Cache-Control: no-cache` invalida el CDN.)
- ¿Dónde están nuestros usuarios y dónde están los edge nodes más cercanos?

**Sobre procesamiento asíncrono:**
- ¿Qué operaciones estamos haciendo dentro del request que podrían ser jobs en background?
- ¿Los jobs se reintentan cuando fallan? ¿Cuántas veces? ¿Son idempotentes?
- ¿Tenemos visibilidad de la cola de jobs? ¿Cuántos jobs hay pendientes, cuántos han fallado?

**Sobre diagnóstico:**
- ¿Cuál es nuestro P95 de response time? ¿Y el P99?
- ¿Qué componente está más cerca de su límite hoy: CPU, memoria, DB, red?
- Cuando hubo el último incidente de rendimiento, ¿cuánto tardamos en diagnosticar la causa raíz?

---

*Anterior: [← Cap 3. Dónde viven los datos](03-datos.md)*  
*Siguiente: [Cap 5. Seguridad: lo que nunca debes olvidar →](05-seguridad.md)*
