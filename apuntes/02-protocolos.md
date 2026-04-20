# Cap 2. Protocolos que necesitas conocer
<!-- SCOPE: HTTP/1.1 vs 2 vs 3, WebSockets, gRPC, TCP vs UDP. Cuándo importa cuál. ~5 páginas -->
<!-- FUENTE: CATEGORIAS.md cat. 2 -->
<!-- CIERRE: "Lo que un PM debe preguntar" -->

En el capítulo anterior vimos que el request viaja por varias capas. Ahora vamos a abrir una de las más importantes: los **protocolos**. Un protocolo es simplemente un acuerdo sobre cómo dos máquinas se hablan. Qué se envía primero, qué formato tienen los datos, qué hacer si algo se pierde.

No necesitas memorizar RFCs. Necesitas entender que **la elección de protocolo tiene consecuencias directas en la experiencia de usuario** — latencia, capacidad en tiempo real, compatibilidad con dispositivos, coste de infraestructura. Cuando tu equipo te dice "vamos a migrar a HTTP/2" o "esto lo hacemos con gRPC", este capítulo te da el mapa para entender qué están proponiendo y por qué.

---

## 2.1 La capa de transporte: TCP vs UDP

Antes de que tu app hable HTTP, necesita un mecanismo de transporte. Hay dos opciones fundamentales.

### TCP: el cartero certificado

**TCP** (Transmission Control Protocol) es el protocolo que ya vimos en el Capítulo 1. Garantiza tres cosas:

1. **Los datos llegan.** Si un paquete se pierde, TCP lo reenvía.
2. **Llegan en orden.** Si el paquete 3 llega antes que el 2, TCP reordena.
3. **No se duplican.** TCP descarta copias.

A cambio de estas garantías, TCP tiene un coste: el three-way handshake inicial (latencia), y la necesidad de mantener estado de la conexión en ambos extremos. La inmensa mayoría del backend funciona sobre TCP: HTTP, bases de datos, APIs.

### UDP: el megáfono

**UDP** (User Datagram Protocol) es lo opuesto: envía paquetes sin garantías. No hay handshake, no hay reenvío, no hay orden garantizado. Es como gritar por un megáfono: rápido, pero si alguien no oye algo, mala suerte.

¿Cuándo tiene sentido? Cuando la velocidad importa más que la perfección:

- **Videollamadas y streaming**: si un frame de vídeo se pierde, es mejor saltar al siguiente que esperar el reenvío. El usuario prefiere un glitch de un frame a un segundo de congelación.
- **DNS**: las consultas DNS son tan pequeñas que si se pierde una, es más rápido reenviar toda la consulta que implementar el mecanismo de recuperación de TCP.
- **Juegos online**: la posición de un personaje hace 200ms ya no es relevante. Mejor enviar la posición actual sin esperar confirmación de la anterior.

### QUIC: lo mejor de ambos mundos

**QUIC** es un protocolo de Google (ahora estándar IETF) construido *sobre* UDP pero que reimplementa las garantías de TCP de forma más inteligente:

- **Multiplexing nativo**: múltiples flujos de datos independientes sobre la misma conexión. Si un flujo pierde un paquete, los demás no se bloquean (esto resuelve un problema grave de TCP que veremos enseguida).
- **TLS integrado**: el cifrado viene de serie, no es una capa extra.
- **0-RTT**: en conexiones repetidas, puede empezar a enviar datos *antes* del handshake completo.

QUIC es la base de HTTP/3. No necesitas decidir si usarlo — simplemente entiende que es la dirección hacia donde va la web.

**La decisión de PM aquí es simple:** tu backend usará TCP en el 99% de los casos. UDP aparece en tiempo real (vídeo, juegos, IoT). Si tu equipo menciona QUIC o HTTP/3, están optimizando latencia para usuarios globales, y generalmente es buena señal.

---

## 2.2 HTTP: la evolución del protocolo que mueve la web

HTTP es el idioma de la web. Pero no ha dejado de evolucionar. Cada versión resuelve limitaciones reales de la anterior.

### HTTP/1.0: una conexión por request

La versión original. Cada request abría una conexión TCP nueva, la usaba para un intercambio, y la cerraba. Una página con 20 imágenes significaba 20 conexiones TCP, cada una con su handshake. Ineficiente hasta el absurdo.

### HTTP/1.1: keep-alive y el caballo de batalla

HTTP/1.1 (1997) introdujo **conexiones persistentes** (`keep-alive`): la misma conexión TCP se reutiliza para múltiples requests. También trajo:

- **Chunked transfer encoding**: enviar la respuesta en trozos sin conocer el tamaño total de antemano. Útil para respuestas que se generan sobre la marcha.
- **Pipelining**: enviar varios requests sin esperar la respuesta del anterior. En teoría.

El problema del pipelining es el **head-of-line blocking**: si el primer request tarda 2 segundos, todos los que vienen detrás esperan, aunque el servidor ya tenga sus respuestas listas. Es como una cola de supermercado donde el primero busca la tarjeta de fidelización mientras los demás, con la compra lista, esperan.

La solución práctica fue que los navegadores abrieran **6 conexiones TCP en paralelo** por dominio. Funciona, pero es un parche: cada conexión tiene su handshake, su coste de memoria, su estado en el servidor.

HTTP/1.1 sigue siendo funcional y enormemente desplegado. Para una API con tráfico moderado, es perfectamente válido.

### HTTP/2: multiplexing binario

HTTP/2 (2015) resolvió el head-of-line blocking *a nivel de HTTP*:

- **Multiplexing**: múltiples requests y responses viajan **simultáneamente** por la misma conexión TCP, organizados en "streams" independientes. Ya no hay cola de supermercado.
- **Formato binario**: en vez de texto legible, los frames son binarios. Más eficiente de parsear para las máquinas (el texto legible lo ves igualmente en las herramientas de desarrollo del navegador).
- **Compresión de headers** (HPACK): los headers HTTP se repiten constantemente (el `Authorization`, el `Content-Type`). HTTP/2 los comprime, ahorrando ancho de banda significativo en APIs con muchos requests pequeños.
- **Server Push**: el servidor puede enviar recursos que el cliente aún no ha pedido (si sabes que va a necesitar el CSS y las fuentes, los mandas junto con el HTML). En la práctica se usa poco y ha sido desactivado en varios navegadores.

**El problema que queda:** aunque HTTP/2 multiplexa a nivel de aplicación, por debajo sigue usando una sola conexión TCP. Y TCP tiene su propio head-of-line blocking: si se pierde un solo paquete TCP, *todos* los streams se bloquean hasta que se recupera. Es como resolver el atasco del supermercado pero tener un solo carril de entrada al parking.

### HTTP/3: HTTP sobre QUIC

HTTP/3 (2022) cambia TCP por QUIC (que corre sobre UDP). El resultado:

- **Elimina el head-of-line blocking a nivel de transporte.** Cada stream es independiente a nivel de QUIC. Si un paquete de un stream se pierde, los demás streams siguen fluyendo.
- **0-RTT en reconexiones.** El usuario que cambia de WiFi a 4G reconecta casi instantáneamente.
- **TLS 1.3 integrado.** No hay handshake de TLS separado; viene dentro del handshake de QUIC.

**¿Cuándo importa HTTP/3 para un PM?**

- Si tus usuarios están en redes móviles con pérdida de paquetes (mercados emergentes, transporte público, zonas rurales), HTTP/3 mejora dramáticamente la experiencia.
- Si tus usuarios cambian frecuentemente de red (WiFi → 4G), las reconexiones son mucho más fluidas.
- Para una API interna entre servidores en el mismo datacenter, HTTP/2 suele ser suficiente.

### La tabla resumen

| Versión | Transporte | Conexiones | Head-of-line blocking | Lo que resuelve |
|---------|------------|------------|----------------------|-----------------|
| **HTTP/1.0** | TCP | 1 por request | Total | Nada (es la base) |
| **HTTP/1.1** | TCP | Persistentes (6 paralelas) | Entre requests | Reutilización de conexiones |
| **HTTP/2** | TCP | 1 multiplexada | A nivel TCP | Multiplexing, compresión |
| **HTTP/3** | QUIC (UDP) | 1 multiplexada | Eliminado | Latencia, cambio de red |

---

## 2.3 REST: el estilo arquitectónico sobre HTTP

HTTP es el transporte. **REST** (Representational State Transfer) es un estilo de diseño de APIs que aprovecha las características de HTTP:

- **Recursos como URLs**: `/api/users/42` identifica un recurso (el usuario 42). `/api/orders` identifica la colección de pedidos.
- **Verbos HTTP como acciones**: `GET` lee, `POST` crea, `PUT` reemplaza, `PATCH` modifica, `DELETE` borra.
- **Stateless**: cada request contiene toda la información necesaria. El servidor no "recuerda" requests anteriores (la sesión viaja en el token, no en el servidor).
- **Responses estándar**: JSON + status codes que cualquier cliente sabe interpretar.

REST no es un protocolo ni una especificación — es un conjunto de convenciones. Y como todas las convenciones, su valor está en que todo el mundo las sigue (más o menos).

**Las decisiones de diseño REST que afectan al producto:**

- **Paginación**: cuando una lista tiene 50.000 elementos, no puedes enviarlos todos. Las opciones son offset-based (`?page=3&per_page=20`) o cursor-based (más eficiente pero más complejo). La elección afecta a cómo diseñas la UI de "cargar más" o "página siguiente".

- **Versionado**: cuando cambias la API y el frontend antiguo sigue desplegado. Lo habitual es `/v1/users` y `/v2/users`. Mantener dos versiones tiene coste real de ingeniería.

- **Rate limiting**: limitar cuántas peticiones puede hacer un cliente por minuto. Protege contra abusos y sobrecarga. El header `429 Too Many Requests` le dice al cliente "para un poco". Esto afecta a tus planes de integraciones con terceros y a la experiencia de features que hacen muchos requests (autocompletados, búsquedas en vivo).

- **Filtering y sorting**: `?status=active&sort=-created_at`. Una API bien diseñada permite al frontend pedir exactamente lo que necesita sin over-fetching.

---

## 2.4 WebSockets: la conversación bidireccional

HTTP es request-response: el cliente pregunta, el servidor responde, y el canal se cierra lógicamente. Para muchas features esto es insuficiente.

**WebSockets** abre una conexión persistente y bidireccional:

1. El cliente inicia con un request HTTP normal pero con un header especial (`Upgrade: websocket`).
2. El servidor acepta y la conexión "se transforma": ya no es HTTP, es un canal abierto.
3. Ambos lados pueden enviar mensajes en cualquier momento, sin esperar al otro.

**Casos de uso claros:**

- **Chat en tiempo real**: cada mensaje se envía instantáneamente sin polling.
- **Dashboards en vivo**: métricas, cotizaciones, estado de sensores — datos que cambian cada segundo.
- **Editores colaborativos**: Google Docs, Figma. Cada keystroke se sincroniza entre participantes.
- **Gaming**: estado del juego compartido entre jugadores.

**Lo que un PM debe saber sobre WebSockets:**

- **Son stateful.** El servidor mantiene una conexión abierta por cada cliente conectado. Si tienes 10.000 usuarios simultáneos, son 10.000 conexiones abiertas consumiendo memoria. Esto afecta directamente al coste de infraestructura.
- **Complican el scaling.** Si tienes 3 servidores detrás de un load balancer, un usuario conectado al servidor A no recibe los mensajes que genera el servidor B. Necesitas una capa de sincronización (Redis Pub/Sub, un message broker). Esto no es trivial.
- **No siempre son necesarios.** Para un dashboard que se actualiza cada 30 segundos, **Server-Sent Events (SSE)** es más simple: el servidor empuja datos al cliente por un canal unidireccional, sin la complejidad bidireccional de WebSockets. Y si la actualización puede esperar 1 minuto, un simple polling (`GET /api/status` cada 60 segundos) es infinitamente más simple de implementar, mantener y escalar.

**La regla de decisión:**

| Necesidad | Protocolo recomendado |
|-----------|-----------------------|
| Datos que cambian cada < 5 segundos, bidireccional | WebSockets |
| Servidor empuja datos, cliente solo escucha | SSE (Server-Sent Events) |
| Datos que se refrescan cada > 30 segundos | Polling simple (`GET` periódico) |
| Operación única request-response | HTTP REST estándar |

---

## 2.5 gRPC: el contrato estricto entre servicios

**gRPC** es un framework de comunicación creado por Google, diseñado para la comunicación **entre servicios** (backend-a-backend), no para el navegador.

Sus características:

- **Corre sobre HTTP/2**: aprovecha multiplexing y compresión nativos.
- **Protocol Buffers** (Protobuf): un formato binario para serializar datos. Mucho más compacto y rápido que JSON. Un mensaje que en JSON ocupa 1 KB puede ocupar 200 bytes en Protobuf.
- **Contrato fuerte**: defines un archivo `.proto` con la estructura exacta de cada mensaje y cada servicio. Ambas partes (cliente y servidor) generan código automáticamente desde ese archivo. Si uno cambia el contrato sin actualizar al otro, el compilador avisa.
- **Streaming nativo**: no solo request-response, también client streaming (el cliente envía un flujo de datos), server streaming (el servidor envía un flujo), y bidirectional streaming.

**¿Cuándo aparece gRPC en la conversación de un PM?**

Cuando tu producto tiene **múltiples servicios que se hablan entre sí**. Si tu arquitectura tiene un servicio de usuarios, un servicio de pagos, y un servicio de notificaciones, la comunicación entre ellos es interna, de alto volumen, y necesita ser rápida. JSON sobre HTTP REST es legible y universal, pero cada serialización/deserialización tiene un coste. gRPC es más eficiente, y el contrato `.proto` evita errores de integración.

Para la comunicación entre tu **frontend y tu backend**, REST/JSON sigue siendo el estándar. Los navegadores no hablan gRPC nativamente (necesitas un proxy como gRPC-Web). Para servicio-a-servicio, gRPC es cada vez más el estándar en empresas con microservicios.

---

## 2.6 GraphQL: el cliente decide qué quiere

**GraphQL** (creado por Facebook) es una alternativa a REST para la comunicación frontend-backend. Su idea central: en vez de que el servidor decida qué datos devuelve cada endpoint, **el cliente especifica exactamente qué campos quiere**.

En REST:
```
GET /api/users/42
→ {"id": 42, "name": "Laura", "email": "laura@...", "address": {...}, "preferences": {...}, "avatar_url": "..."}
```

El frontend solo necesitaba el nombre y el email, pero recibió todo. Esto es **over-fetching**.

En GraphQL:
```graphql
query {
  user(id: 42) {
    name
    email
  }
}
→ {"name": "Laura", "email": "laura@..."}
```

**Ventajas:**
- El frontend pide exactamente lo que necesita. Menos datos transferidos, menos parsing.
- Una sola URL (`/graphql`) para todo. No hay que diseñar 50 endpoints REST.
- Ideal para aplicaciones con muchas pantallas diferentes que necesitan combinaciones distintas de los mismos datos.

**El coste:**
- **Complejidad en el backend**: el servidor debe resolver queries arbitrarias, lo que puede generar queries SQL ineficientes si no se gestiona bien (el famoso problema N+1).
- **Caching más difícil**: REST cachea por URL (`GET /users/42` → cacheable). GraphQL siempre usa `POST /graphql` con un body distinto, así que las cachés HTTP estándar no funcionan.
- **Curva de aprendizaje**: el equipo necesita aprender un lenguaje de queries nuevo.

**La decisión de PM:**

- Si tu frontend es una SPA compleja con muchas vistas que necesitan datos distintos → GraphQL puede simplificar el desarrollo del frontend.
- Si tienes una API que sirve a múltiples clientes (web, móvil, TV) cada uno con necesidades distintas → GraphQL brilla.
- Si tu API es relativamente simple y CRUD-heavy → REST es más que suficiente y mucho más simple de operar.

---

## 2.7 Protocolos de mensajería: la comunicación asíncrona

Más allá de la comunicación síncrona (pido → respondo), existen protocolos diseñados para la **comunicación asíncrona entre servicios**:

- **AMQP** (Advanced Message Queuing Protocol): el protocolo de RabbitMQ. Soporta colas, exchanges, routing de mensajes. Ideal para distribuir trabajo entre workers: "aquí tienes 1.000 emails que enviar, repártelos".

- **MQTT**: protocolo ligero para IoT. Un sensor de temperatura publica su lectura en un "topic", y cualquier servicio suscrito la recibe. Diseñado para dispositivos con poca potencia y redes inestables.

- **Kafka Protocol**: Kafka no usa AMQP ni MQTT — tiene su propio protocolo binario. Diseñado para streaming de eventos a gran escala: millones de eventos por segundo, con persistencia y replay.

**¿Cuándo le importa esto a un PM?** Cuando el producto necesita procesamiento asíncrono a escala. Si tu feature es "cuando un usuario sube una foto, generar 5 thumbnails, analizar el contenido con AI, y notificar a sus seguidores", eso no ocurre dentro del request HTTP. Se publica un evento y varios servicios reaccionan. El protocolo de mensajería es el pegamento invisible.

---

## Lo que un PM debe preguntar

**Sobre la versión de HTTP:**
- ¿Nuestra API sirve HTTP/1.1 o HTTP/2? Si tenemos muchos requests pequeños concurrentes, ¿nos beneficiaríamos de migrar a HTTP/2?
- ¿Nuestros usuarios están en redes móviles inestables? Si es así, ¿tiene sentido explorar HTTP/3?

**Sobre la elección del protocolo de API:**
- ¿Estamos usando REST para comunicación entre servicios? ¿Sería más eficiente gRPC?
- ¿El frontend está haciendo múltiples requests para componer una sola pantalla? ¿Es un síntoma de que necesitamos GraphQL, o basta con mejorar los endpoints REST?
- ¿Cuánto over-fetching hay? ¿Estamos enviando datos que nadie usa?

**Sobre tiempo real:**
- ¿La feature que estamos diseñando necesita datos en tiempo real, o solo lo parece?
- Si necesitamos tiempo real, ¿estamos usando WebSockets donde bastaría SSE? ¿O polling donde necesitamos WebSockets?
- ¿Cuántas conexiones WebSocket simultáneas soporta nuestra infraestructura? ¿Cuál es el coste?

**Sobre procesamiento asíncrono:**
- ¿Qué operaciones estamos haciendo síncronamente que deberían ser asíncronas?
- ¿Tenemos un message broker? ¿Qué pasa si se cae — los mensajes se pierden o se persisten?
- Si un job falla, ¿se reintenta? ¿Cuántas veces? ¿Alguien se entera?

**Sobre compatibilidad:**
- ¿Nuestros clientes (navegadores, apps móviles, dispositivos IoT) soportan el protocolo que estamos eligiendo?
- Si cambiamos de protocolo, ¿podemos mantener retrocompatibilidad durante la transición?

---

*Anterior: [← Cap 1. El viaje del request](01-viaje-del-request.md)*  
*Siguiente: [Cap 3. Dónde viven los datos →](03-datos.md)*
