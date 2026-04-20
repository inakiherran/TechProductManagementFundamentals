# Cap 1. El viaje del request
<!-- SCOPE: DNS → TCP → HTTP → servidor → routing → lógica → DB → response. Qué toca qué. ~5 páginas -->
<!-- FUENTE: CATEGORIAS.md cat. 1, 2, 4, 5 -->
<!-- CIERRE: "Lo que un PM debe preguntar" -->

Imagina que tu usuario abre la app, pulsa un botón y ve sus datos en pantalla. Tarda 200 milisegundos. Lo que el usuario percibe como un instante es, en realidad, una cadena de eventos que atraviesa al menos seis capas de tecnología, varios cables submarinos (o satélites, o antenas), y decenas de decisiones de diseño que alguien tomó antes de que ese botón existiera.

Este capítulo traza ese viaje completo. No necesitas saber implementar cada paso, pero sí necesitas saber que **cada uno de estos eslabones puede romperse**, y que cuando tu usuario dice "la app va lenta", el problema puede estar en cualquiera de ellos.

---

## 1.1 Todo empieza con un nombre: DNS

Tu usuario no escribe `142.250.184.14` en el navegador. Escribe `tuapp.com`. Alguien tiene que traducir ese nombre humano a una dirección IP que las máquinas entienden. Ese "alguien" es el **DNS** (Domain Name System).

El proceso funciona así:

1. El navegador mira su propia caché: "¿ya sé la IP de `tuapp.com`?". Si sí, se salta el resto.
2. Si no, pregunta al sistema operativo, que tiene su propia caché.
3. Si tampoco, el OS pregunta al **resolver DNS** (normalmente el de tu ISP, o uno público como `8.8.8.8` de Google o `1.1.1.1` de Cloudflare).
4. El resolver, si no tiene la respuesta cacheada, inicia una cadena de consultas: primero a un root server, luego al servidor autoritativo del dominio `.com`, y finalmente al servidor que gestiona `tuapp.com`.
5. La respuesta — un registro de tipo **A** (IPv4) o **AAAA** (IPv6) — viaja de vuelta con un **TTL** (Time To Live), que indica cuánto tiempo se puede cachear.

**¿Por qué le importa esto a un PM?** Porque el DNS es invisible hasta que falla. Si tu equipo cambia de proveedor de hosting y no actualiza los registros DNS, o si el TTL es demasiado largo, tus usuarios pueden estar apuntando al servidor viejo durante horas. Y cuando alguien te dice "hemos hecho la migración pero algunos usuarios todavía ven la versión antigua", lo que está pasando es que la caché DNS no ha expirado.

También importa cuando decides usar un **CDN** (Content Delivery Network): el DNS es el mecanismo que redirige al usuario al servidor más cercano geográficamente. Un DNS mal configurado puede anular completamente las ventajas de tener un CDN.

---

## 1.2 Estableciendo la conexión: TCP y el handshake

Ya tenemos la IP. Ahora el navegador necesita establecer una conexión con el servidor. Aquí entra **TCP** (Transmission Control Protocol), el protocolo de transporte que garantiza que los datos llegan completos y en orden.

TCP funciona con un ritual llamado **three-way handshake**:

1. **SYN**: el cliente dice "quiero conectar".
2. **SYN-ACK**: el servidor dice "te escucho, acepto".
3. **ACK**: el cliente confirma "perfecto, empezamos".

Tres mensajes antes de que se envíe un solo byte de datos reales. En una red local esto tarda microsegundos. Entre Madrid y un servidor en Virginia, cada mensaje recorre ~6.000 km. Tres viajes de ida y vuelta suman latencia real.

**El concepto clave aquí es la latencia de red.** La velocidad de la luz en fibra óptica es finita. Un viaje transatlántico tarda ~40ms. Tres viajes de handshake son ~120ms solo para *empezar* a hablar. Esto explica por qué el rendimiento percibido depende enormemente de dónde están tus servidores respecto a tus usuarios.

Dentro del servidor, el kernel del sistema operativo gestiona las conexiones entrantes con dos colas:

- La **SYN queue**: conexiones a medio establecer (han recibido el SYN pero aún no el ACK final).
- La **Accept queue**: conexiones completadas esperando a que la aplicación las recoja.

Si alguna de estas colas se llena porque tu servidor está saturado, las conexiones nuevas se rechazan o se pierden silenciosamente. El usuario ve un timeout. Tú ves un pico en los gráficos de errores. Y si nadie monitoriza estas colas, nadie sabe por qué.

---

## 1.3 Hablando el mismo idioma: HTTP

Con la conexión TCP establecida, cliente y servidor pueden intercambiar datos. Pero necesitan un idioma común: un protocolo de **capa de aplicación**. En la web, ese protocolo es **HTTP** (HyperText Transfer Protocol).

Un request HTTP tiene una estructura clara:

```
GET /api/users/42 HTTP/1.1
Host: tuapp.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
Accept: application/json
```

Las piezas fundamentales:

- **Método (verbo)**: `GET` (leer), `POST` (crear), `PUT` (reemplazar), `PATCH` (modificar parcialmente), `DELETE` (borrar). El verbo comunica la *intención*.
- **Path**: `/api/users/42`. Identifica el recurso.
- **Headers**: metadatos. Autenticación, formato aceptado, idioma, cookies.
- **Body** (en POST/PUT/PATCH): los datos que envías. Normalmente JSON.

El servidor responde con:

```
HTTP/1.1 200 OK
Content-Type: application/json

{"id": 42, "name": "Laura", "role": "admin"}
```

Los **status codes** son el vocabulario mínimo de un PM técnico:

| Rango | Significado | Ejemplos |
|-------|-------------|----------|
| **2xx** | Éxito | `200 OK`, `201 Created`, `204 No Content` |
| **3xx** | Redirección | `301 Moved Permanently`, `304 Not Modified` |
| **4xx** | Error del cliente | `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `429 Too Many Requests` |
| **5xx** | Error del servidor | `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable` |

Cuando tu dashboard de monitorización muestra un pico de errores `5xx`, significa que tu servidor está fallando. Cuando ves muchos `4xx`, probablemente hay un bug en el frontend o un usuario intentando algo que no debe. La diferencia importa: un `500` es tu responsabilidad; un `400` puede ser del cliente.

---

## 1.4 El servidor recibe el request: ¿y ahora qué?

El request HTTP llega al servidor. Pero "el servidor" no es una caja mágica — es un **proceso** ejecutándose en una máquina (física o virtual) que está escuchando en un puerto (normalmente el 443 para HTTPS o el 80 para HTTP).

Ese proceso lo ejecuta un **web server**: software como Nginx, Apache, o en aplicaciones modernas, algo más integrado como Uvicorn (Python), Express (Node.js) o Spring Boot (Java). El web server es el "recepcionista": acepta la conexión, lee el request HTTP, y lo pasa a tu aplicación.

Aquí se introduce una decisión arquitectónica que como PM no necesitas implementar, pero sí entender: **¿cómo maneja el servidor múltiples requests simultáneos?**

- **Un proceso por request** (Apache prefork): simple pero consume mucha memoria. Cada conexión nueva crea un proceso nuevo.
- **Un hilo por request** (Apache worker, Java): más eficiente que procesos, pero los hilos comparten memoria y pueden generar bugs de concurrencia.
- **Event loop** (Node.js, Nginx, Python asyncio): un solo hilo gestiona miles de conexiones usando callbacks. Muy eficiente para operaciones de I/O (esperar respuestas de bases de datos, de APIs externas), pero si una operación bloquea el hilo (un cálculo pesado), todo se congela.

**¿Por qué importa esto?** Porque cuando tu equipo te dice "necesitamos migrar de Apache a Nginx" o "vamos a usar asyncio", están cambiando el modelo de ejecución. Eso afecta cuántos usuarios simultáneos puede manejar tu app y qué tipo de operaciones puede hacer sin problemas. No necesitas elegir tú el modelo, pero sí entender que la elección tiene consecuencias directas en rendimiento y coste.

---

## 1.5 Routing: conectar la URL con el código

El web server ha leído el request. Sabe que es un `GET /api/users/42`. Ahora necesita saber **qué función de tu aplicación debe ejecutarse** para responder a esa petición. Ese mecanismo se llama **routing**.

El routing es, en esencia, una tabla de correspondencia:

| Método + Path | → Función que se ejecuta |
|---------------|--------------------------|
| `GET /api/users` | `listar_usuarios()` |
| `GET /api/users/{id}` | `obtener_usuario(id)` |
| `POST /api/users` | `crear_usuario()` |
| `DELETE /api/users/{id}` | `eliminar_usuario(id)` |

El `{id}` es un **path parameter**: una parte variable de la URL que el router extrae y pasa a la función. También existen **query parameters** (`/api/users?role=admin&page=2`) que permiten filtrar o paginar sin cambiar la estructura de la URL.

Antes de que el request llegue a la función final, normalmente atraviesa una cadena de **middlewares**: funciones que se ejecutan en orden, cada una haciendo una tarea concreta:

1. **Logging**: registrar que el request llegó.
2. **Autenticación**: verificar quién es el usuario (¿el token JWT es válido?).
3. **Autorización**: verificar si tiene permiso para esta operación.
4. **Validación**: verificar que los datos del body tienen el formato correcto.
5. **Rate limiting**: verificar que no está haciendo demasiadas peticiones.

Si cualquier middleware falla, el request se rechaza *antes* de llegar a la lógica de negocio. Esto es eficiente y seguro: no tiene sentido consultar la base de datos si el usuario ni siquiera está autenticado.

---

## 1.6 La lógica de negocio: donde vive el valor

Pasados todos los filtros, el request llega a la **lógica de negocio**. Esta es la parte que implementa las reglas de tu producto: qué puede hacer un usuario admin que no puede hacer un usuario normal, cómo se calcula un precio, qué pasa si un pedido supera el límite de crédito.

En un backend bien organizado, esta lógica vive en una capa separada llamada **Service**. La idea es simple pero poderosa:

- El **Controller** (o Handler) recibe el request HTTP y traduce los datos al formato que necesita el service. No tiene lógica de negocio.
- El **Service** contiene las reglas de negocio puras. No sabe nada de HTTP, ni de bases de datos, ni de JSON. Solo sabe que "un usuario admin puede ver todos los registros" o "un pedido no puede superar 10.000€ sin aprobación".
- El **Repository** (o DAL — Data Access Layer) es quien habla con la base de datos. Sabe hacer queries SQL, pero no sabe por qué se hacen.

Esta separación existe para que puedas cambiar la base de datos sin tocar la lógica de negocio, o exponer la misma lógica por HTTP y por una cola de mensajes, o testear las reglas de negocio sin levantar un servidor ni una base de datos.

**¿Cómo afecta esto a un PM?** Si tu desarrollador (o tu AI) mezcla todo en un solo archivo — la ruta HTTP, la validación, la lógica de negocio y las queries SQL —, tendrás un sistema que funciona *ahora* pero que será cada vez más difícil de modificar. Cuando pidas "añade una regla que limite los pedidos a 5 por día", un código bien organizado requiere tocar un archivo; un código espagueti requiere tocar veinte.

---

## 1.7 La base de datos: donde el estado persiste

El service necesita datos. Los pide al repository, y el repository consulta la **base de datos**. Aquí es donde tu aplicación recuerda cosas entre requests: los usuarios registrados, los pedidos, el historial.

Para este capítulo basta con entender el flujo básico (el Capítulo 3 profundiza en bases de datos):

1. La aplicación mantiene un **connection pool**: un conjunto de conexiones abiertas con la base de datos, listas para usarse. Abrir una conexión nueva es caro (handshake TCP, autenticación), así que se reutilizan.
2. El repository toma una conexión del pool, ejecuta una query (`SELECT * FROM users WHERE id = 42`), recibe el resultado, y devuelve la conexión al pool.
3. El resultado — filas de una tabla relacional, o un documento JSON si es NoSQL — se transforma en un objeto que el service puede usar.

**El connection pool es un recurso finito.** Si tu pool tiene 20 conexiones y llegan 200 requests simultáneos que necesitan la base de datos, 180 esperarán en cola. Si las queries son lentas (un `SELECT` sin índice que escanea millones de filas), las conexiones se retienen más tiempo, la cola crece, y el sistema entero se ralentiza. Este es uno de los cuellos de botella más comunes y más invisibles desde fuera.

---

## 1.8 La respuesta: el camino de vuelta

El service ha procesado la petición. Tiene los datos. Ahora el camino se recorre en sentido inverso:

1. El **service** devuelve el resultado al **controller**.
2. El controller **serializa** el resultado a JSON (o el formato que corresponda).
3. El controller construye la **response HTTP**: status code (`200 OK`), headers (`Content-Type: application/json`), y body (el JSON).
4. La response atraviesa los **middlewares** de salida (algunos middlewares actúan también en la respuesta: añadir headers de seguridad, comprimir el body, registrar el tiempo total del request).
5. El web server envía la response por la **conexión TCP** abierta.
6. Los bytes viajan por la red de vuelta al cliente.
7. El navegador (o la app) **deserializa** el JSON, actualiza la interfaz, y el usuario ve sus datos.

**Serialización y deserialización** son procesos que ocurren en los dos extremos: convertir estructuras de datos (objetos, diccionarios) en texto transmisible (JSON), y viceversa. Parece trivial, pero en APIs con alto tráfico, la serialización puede ser un cuello de botella. Formatos binarios como **Protocol Buffers** (usado por gRPC) son más rápidos y compactos que JSON, a cambio de no ser legibles por humanos.

---

## 1.9 Poniendo todo junto: el mapa completo

El viaje completo de un request, de principio a fin:

```
Usuario pulsa botón
       │
       ▼
[1] DNS: tuapp.com → 93.184.216.34
       │
       ▼
[2] TCP: three-way handshake (SYN → SYN-ACK → ACK)
       │
       ▼
[3] TLS: handshake de cifrado (si es HTTPS — y siempre debería serlo)
       │
       ▼
[4] HTTP: GET /api/users/42 + headers + token
       │
       ▼
[5] Web Server: recibe la conexión, parsea el request
       │
       ▼
[6] Middlewares: logging → auth → validación → rate limiting
       │
       ▼
[7] Router: GET /api/users/{id} → obtener_usuario(42)
       │
       ▼
[8] Controller → Service → Repository
       │
       ▼
[9] Base de datos: SELECT * FROM users WHERE id = 42
       │
       ▼
[10] Response: JSON → HTTP 200 → TCP → red → cliente
       │
       ▼
Usuario ve sus datos en pantalla
```

Cada caja del diagrama es un lugar donde algo puede fallar, ir lento, o estar mal configurado. La habilidad del PM técnico no es saber arreglar cada caja — es saber **que existen**, poder **señalarlas** en una conversación con ingenieros, y hacer las **preguntas correctas** cuando algo no funciona.

---

## 1.10 Patrones de comunicación: más allá del request-response

El viaje que acabamos de trazar sigue el patrón **request-response**: el cliente pide, el servidor responde, fin. Es el patrón más común y la base de toda API REST. Pero no es el único.

Hay situaciones donde request-response no es suficiente:

- **Tu app necesita actualizaciones en tiempo real** (un chat, un dashboard con datos en vivo, cotizaciones de bolsa). Hacer polling — el cliente preguntando cada segundo "¿hay algo nuevo?" — funciona pero es ineficiente. Alternativas: **WebSockets** (conexión bidireccional persistente) o **Server-Sent Events / SSE** (el servidor empuja datos al cliente).

- **Una operación tarda demasiado para responder en el request** (generar un informe PDF, procesar un vídeo, enviar 10.000 emails). El patrón aquí es **asíncrono**: el request encola el trabajo, responde inmediatamente con un "tu petición está en proceso" (`202 Accepted`), y un **worker** en background lo procesa. El cliente puede consultar el estado después, o recibir una notificación cuando termine.

- **Varios servicios necesitan reaccionar al mismo evento** (un usuario se registra → el servicio de email le manda bienvenida, el servicio de analytics lo registra, el servicio de onboarding le crea un tutorial). El patrón aquí es **Pub/Sub** (Publish-Subscribe): el servicio de usuarios publica "nuevo usuario creado", y cada servicio suscrito reacciona de forma independiente. No se conocen entre sí.

Entender estos patrones te permite participar en conversaciones de diseño. Cuando tu equipo propone "meter un WebSocket aquí", puedes preguntar por qué y evaluar si tiene sentido. Cuando alguien dice "esto lo hacemos asíncrono", sabes qué implica para la experiencia de usuario (el resultado no es instantáneo — necesitas diseñar un estado de "procesando").

---

## Lo que un PM debe preguntar

Después de entender este viaje, estas son las preguntas que deberías poder hacer (y entender las respuestas):

**Sobre infraestructura y latencia:**
- ¿Dónde están nuestros servidores y dónde están nuestros usuarios? ¿Estamos añadiendo latencia innecesaria por geografía?
- ¿Usamos un CDN para los assets estáticos? ¿Y para las API responses que se pueden cachear?
- ¿Cuánto tarda el P95 de nuestros requests? (El percentil 95: el tiempo que tardan el 95% de los requests. Mucho más útil que el promedio).

**Sobre la base de datos:**
- ¿Cuál es el tamaño de nuestro connection pool? ¿Alguna vez se satura?
- ¿Las queries críticas tienen índices adecuados?
- ¿Cuánto tarda la query más lenta del sistema?

**Sobre la arquitectura del código:**
- ¿Tenemos separación clara entre controllers, services y repositories? ¿O está toda la lógica en los controllers?
- ¿Los middlewares de autenticación y validación se ejecutan antes de la lógica de negocio?
- Si la base de datos se cae, ¿la app explota o degrada elegantemente?

**Sobre patrones de comunicación:**
- ¿Esta feature necesita ser en tiempo real, o basta con request-response?
- Si la operación es lenta, ¿la estamos ejecutando dentro del request o en background?
- ¿Estamos haciendo polling donde deberíamos usar WebSockets (o viceversa)?

**Sobre errores y monitorización:**
- ¿Cuál es nuestra tasa de errores 5xx esta semana?
- Si el DNS falla o si cambiamos de hosting, ¿cuánto tarda en propagarse?
- ¿Tenemos alertas configuradas para cuando el connection pool se satura o los response times se disparan?

---

*Siguiente: [Cap 2. Protocolos que necesitas conocer →](02-protocolos.md)*
