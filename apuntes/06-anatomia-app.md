# Cap 6. Anatomía de una app bien hecha

> *No necesitas saber construir un motor para saber si un coche está bien ensamblado.  
> Pero sí necesitas saber dónde mirar.*

Cuando abres el código de una app por primera vez — sea un proyecto de tu equipo, algo que vibecodeaste con AI, o un repo open-source que estás evaluando — ¿qué buscas? No hablo de leer cada línea. Hablo de la **inspección visual**: ¿tiene estructura? ¿Hay capas? ¿Los datos entran limpios y salen controlados?

Este capítulo te da el mapa. Cada sección es algo que puedes verificar **sin ejecutar el código**: abriendo carpetas, leyendo nombres de archivo, y escaneando las primeras líneas de cada módulo.

---

## 6.1 Routing: el mapa de la aplicación

El routing es lo primero que deberías entender de cualquier backend. Es el mecanismo que conecta una **URL + método HTTP** con una función que hace algo. Es el índice del libro.

### Qué es y cómo funciona

Cuando un usuario hace `GET /api/users/42`, el router del backend dice: "esa URL con ese verbo la maneja *esta* función". Eso es todo. URL + método → handler.

En frameworks modernos, esto se expresa de forma declarativa:

```python
# FastAPI (Python)
@app.get("/users/{user_id}")
def get_user(user_id: int):
    ...

# Express (Node.js)
router.get("/users/:userId", getUserHandler);
```

### Qué buscar como PM

- **¿Las rutas están organizadas por recurso?** Un fichero `users.py` con las rutas de usuarios, otro `orders.py` con las de pedidos. Si todo está en un solo archivo de 500 líneas, mal.
- **¿Hay routers separados?** Frameworks como FastAPI (`include_router()`) y Express (`express.Router()`) permiten modularizar. Un monolito en un solo archivo es señal de deuda técnica o de prototipo que creció sin control.
- **¿Los verbos HTTP son correctos?** `GET` para leer, `POST` para crear, `PUT`/`PATCH` para actualizar, `DELETE` para borrar. Si ves `POST /deleteUser`, hay un problema de diseño.
- **¿Los path parameters tienen sentido?** `/users/{id}/orders` es claro. `/data/{type}/{subtype}/{id}/{action}` huele a sobreingeniería o a falta de modelo de datos.

### Ejemplo concreto: DropZone

En el proyecto DropZone (un API de intercambio de archivos), el routing se ve así:

```python
# main.py
app.include_router(requests_router.router)

# routers/requests.py
@router.post("/requests/")
def create_request(request: RequestCreate):
    ...
```

La app principal delega en un router específico. Cada router vive en su propio archivo. Eso es estructura.

### Checklist de Routing

| Señal | Significado |
|-------|-------------|
| Rutas agrupadas por recurso | ✅ Organización clara |
| Verbos HTTP usados correctamente | ✅ RESTful |
| Todo en un solo archivo | ⚠️ Prototipo o deuda |
| URLs con acciones en el path (`/doSomething`) | ⚠️ No es REST |
| Rutas sin versionado (`/v1/`) | ⚠️ Difícil evolucionar |

---

## 6.2 Las capas: Controllers, Services, Repositories

Si el routing es el índice, las capas son los **capítulos**. Una app bien hecha separa responsabilidades en al menos tres capas:

### Controller (o Handler)

Es la capa que **recibe el request y devuelve el response**. No debería contener lógica de negocio. Su trabajo:

1. Recibir los datos del request (body, params, headers).
2. Delegar a la capa de servicio.
3. Formatear y devolver la respuesta.

Si ves un controller que valida reglas de negocio, consulta la base de datos directamente, y envía emails… ese controller hace demasiado.

### Service

Es donde vive la **lógica de negocio**. No sabe de HTTP, ni de requests, ni de bases de datos. Sabe de *reglas del dominio*:

- "Un usuario no puede crear más de 5 pedidos pendientes."
- "Si el archivo supera 10MB, requiere aprobación."
- "El descuento solo aplica si el usuario es premium."

La capa de servicio es la que debería ser más fácil de testear: le pasas datos, te devuelve un resultado. Sin framework, sin base de datos, sin HTTP.

### Repository (o Data Access Layer)

Es la capa que **habla con la base de datos**. Y solo con la base de datos. Expone operaciones como `get_user_by_id()`, `save_order()`, `list_pending_requests()`.

¿Por qué separar esto? Porque si mañana cambias de PostgreSQL a MongoDB, solo tocas esta capa. El servicio ni se entera.

### La regla de oro: cada capa solo conoce a la de abajo

```
Controller → Service → Repository → Base de datos
```

El controller llama al service. El service llama al repository. El repository toca la DB. **Nunca al revés.** Nunca el repository llama al controller. Nunca el service sabe que existe HTTP.

### Qué buscar como PM

| Lo que ves | Lo que significa |
|------------|-----------------|
| Carpetas `/controllers`, `/services`, `/repositories` | ✅ Separación de capas |
| Un solo archivo con toda la lógica | 🔴 Sin separación |
| El controller consulta la DB directamente | ⚠️ Capas mezcladas |
| Los services reciben objetos `Request` de HTTP | ⚠️ Acoplamiento |
| Los tests solo testean la API completa (E2E) | ⚠️ Falta testear services aislados |

---

## 6.3 Middlewares: el pipeline invisible

Antes de que un request llegue al controller, y después de que el controller devuelva una respuesta, hay código que se ejecuta **en medio**. Ese código son los middlewares.

### Qué hacen

Un middleware es una función que intercepta el request (o el response) y puede:

- **Transformar**: añadir headers, parsear el body, comprimir la respuesta.
- **Validar**: verificar un token de autenticación, comprobar permisos.
- **Registrar**: loggear cada request con su duración y status code.
- **Proteger**: aplicar rate limiting, CORS, security headers.
- **Abortar**: si el token no es válido, devolver 401 sin llegar al controller.

### El modelo mental: la cadena

Piensa en los middlewares como una cadena de puestos de control en un aeropuerto:

```
Request → [Logging] → [Auth] → [CORS] → [Rate Limit] → Controller → Response
                                                              ↓
Response ← [Logging] ← [Compression] ← [Error Handler] ← Controller
```

Cada middleware puede decidir: "paso al siguiente" o "aquí me planto y devuelvo respuesta". Si el middleware de auth no encuentra un token válido, el request nunca llega al controller.

### Qué buscar como PM

- **¿Hay un middleware de logging?** Si no hay, cuando algo falle en producción no sabrás qué pasó.
- **¿La autenticación es middleware o está en cada controller?** Si cada controller verifica el token por su cuenta, hay duplicación y riesgo de olvidarse en una ruta.
- **¿Hay middleware de error handling?** Un handler global que captura excepciones no controladas y devuelve un error formateado (no un stack trace al usuario).
- **¿CORS está configurado?** Si es una API que llaman desde un frontend en otro dominio, sin CORS no funciona. Si CORS es `*` (todo permitido), es un riesgo de seguridad.

---

## 6.4 Data Handling: cómo entran y salen los datos

Los datos llegan crudos desde el cliente (un JSON, un form, un archivo). Tu app necesita **deserializarlos, validarlos, transformarlos, y devolver solo lo necesario**. Esta es la categoría que más bugs evita cuando se hace bien — y más bugs causa cuando se ignora.

### Serialización y Deserialización

- **Deserialización**: convertir el body del request (texto JSON) en un objeto que tu código pueda usar.
- **Serialización**: convertir el resultado de tu código en JSON (u otro formato) para la respuesta.

La mayoría de frameworks lo hacen automáticamente, pero el punto para un PM es: **¿hay un contrato definido?** ¿O la app acepta cualquier JSON y espera lo mejor?

### Validación: la primera línea de defensa

> **Regla número uno del backend: nunca confíes en el cliente.**

Todo lo que llega del exterior se valida en el servidor. Da igual que el frontend ya lo haya validado — el frontend es territorio del usuario, y el usuario puede manipularlo.

Qué se valida:
- **Tipos**: ¿el campo `age` es un número o alguien mandó un string?
- **Rangos**: ¿el campo `quantity` es mayor que 0?
- **Formatos**: ¿el email tiene formato de email?
- **Obligatoriedad**: ¿faltan campos requeridos?

Esto es **validación de esquema** (¿el dato tiene el formato correcto?). Hay otro nivel: **validación de negocio** (¿el dato tiene sentido? "No puedes pedir 1000 unidades si solo hay 3 en stock"). La de esquema va en el controller/router; la de negocio va en el service.

### DTOs: separar lo que recibes de lo que devuelves

Un **DTO (Data Transfer Object)** es una estructura que define exactamente qué datos entran y qué datos salen. No es un detalle de implementación — es un **contrato de tu API**.

```python
# Lo que recibes del cliente (input)
class RequestCreate(BaseModel):
    title: str
    description: str
    priority: Literal["low", "medium", "high"]

# Lo que devuelves al cliente (output)
class RequestResponse(BaseModel):
    id: int
    title: str
    status: str
    created_at: datetime
```

El DTO de entrada no incluye `id` ni `created_at` (eso lo genera el servidor). El DTO de salida no incluye campos sensibles como `password_hash` o `internal_notes`.

### Qué buscar como PM

| Señal | Evaluación |
|-------|------------|
| Esquemas de validación definidos (Pydantic, Zod, Joi) | ✅ Datos controlados |
| DTOs de entrada ≠ DTOs de salida | ✅ Contratos claros |
| Sin validación — el JSON pasa directo a la DB | 🔴 Vulnerabilidad |
| La respuesta expone campos internos (`_id`, `password_hash`) | 🔴 Data leak |
| Validación solo en el frontend | 🔴 Falsa seguridad |

---

## 6.5 Request Context y Dependency Injection

Dos conceptos que no necesitas implementar, pero sí entender — porque afectan directamente a la testabilidad y mantenibilidad del proyecto.

### Request Context

Cuando un request atraviesa la cadena de middlewares y llega al controller, hay datos que necesitan **viajar con él**: el usuario autenticado, un request ID (para tracing), el tenant en una app multi-tenant.

En vez de pasar estos datos como parámetros a cada función (tedioso y frágil), se usa un **contexto del request** — un espacio compartido durante la vida del request.

Lo que te importa como PM: si ves que cada función recibe 8 parámetros extra porque necesita saber quién es el usuario actual, falta un mecanismo de contexto. Si ves que los logs no incluyen un `request_id` consistente, probablemente no hay contexto implementado.

### Dependency Injection (DI)

La idea es simple: en vez de que una función **cree** sus dependencias (instanciar una conexión a DB, crear un cliente de email), las **recibe desde fuera**.

¿Por qué importa? Porque si el service crea directamente su conexión a PostgreSQL, no puedes testearlo sin una base de datos real. Con DI, le pasas un mock en los tests y la base de datos real en producción.

```python
# Sin DI (acoplado)
def get_user(user_id):
    db = PostgresConnection()  # Creación directa
    return db.query("SELECT * FROM users WHERE id = %s", user_id)

# Con DI (desacoplado)
def get_user(user_id, db: Database):  # La DB se inyecta
    return db.query("SELECT * FROM users WHERE id = %s", user_id)
```

En FastAPI esto se hace con `Depends()`. En Spring con `@Autowired`. En NestJS con providers. La mecánica varía; el principio es el mismo.

### Qué buscar como PM

- **¿Las dependencias se inyectan o se crean inline?** Si ves `new DatabaseConnection()` dentro de un handler, hay acoplamiento.
- **¿Los tests usan mocks?** Si los tests necesitan una base de datos real para pasar, la DI es débil o inexistente.
- **¿Hay un request ID en los logs?** Si no, cuando dos requests fallan simultáneamente, no podrás saber cuál causó qué.

---

## 6.6 Cómo hacer la inspección: la auditoría de los 5 minutos

No necesitas leer todo el código para evaluar la salud estructural de una app. En 5 minutos puedes tener una primera impresión:

### Paso 1: Abre la estructura de carpetas

```
proyecto/
├── src/
│   ├── controllers/    ← ¿Existen?
│   ├── services/       ← ¿Existen?
│   ├── repositories/   ← ¿Existen?
│   ├── middlewares/     ← ¿Existen?
│   ├── schemas/         ← ¿O models/ o dtos/?
│   └── routes/          ← ¿Rutas separadas?
├── tests/              ← ¿Hay tests?
├── .env.example        ← ¿Config documentada?
└── README.md           ← ¿Sabe alguien qué hace esto?
```

Si ves esta estructura, la app **intenta** estar organizada. Si todo vive en un solo `app.py` de 2000 líneas, estás ante un prototipo que se fue de las manos.

### Paso 2: Lee el entry point

El archivo principal (`main.py`, `index.js`, `app.ts`) te dice mucho:
- ¿Registra middlewares? (logging, auth, CORS, error handling)
- ¿Incluye routers o tiene todas las rutas inline?
- ¿Tiene un health check endpoint?

### Paso 3: Abre un handler cualquiera

Elige la ruta más importante de la app y lee el handler:
- ¿Valida el input con un schema?
- ¿Delega a un service o tiene toda la lógica?
- ¿Devuelve un DTO o vuelca el objeto de DB directamente?
- ¿Tiene error handling?

### Paso 4: Busca los tests

- ¿Existen? ¿Hay una carpeta `/tests`?
- ¿Son solo tests E2E o hay unitarios de la lógica de negocio?
- ¿Se pueden correr con un comando documentado?

### Paso 5: Mira la configuración

- ¿Hay un `.env.example` que documente las variables necesarias?
- ¿Los secrets están hardcodeados o vienen de variables de entorno?
- ¿Hay un `README` con instrucciones de setup?

---

## Traffic Light: Anatomía de la app 🟢🟡🔴

### 🟢 Verde — App bien estructurada

- Carpetas separadas por responsabilidad (routes, controllers, services, repositories).
- Middlewares registrados para logging, auth, error handling y CORS.
- Validación de input con schemas tipados (Pydantic, Zod, Joi).
- DTOs diferenciados para input y output.
- Dependency injection activa — los tests usan mocks.
- README con instrucciones de setup y `.env.example`.

### 🟡 Amarillo — Funciona, pero hay riesgos

- Las capas existen pero están mezcladas (el controller consulta la DB a veces).
- Hay validación, pero inconsistente (algunas rutas validan, otras no).
- Los middlewares básicos están (CORS, logging) pero falta error handling global.
- Los tests existen pero son solo E2E — no hay unitarios de services.
- El README existe pero está desactualizado.

### 🔴 Rojo — Deuda estructural seria

- Todo el código vive en uno o dos archivos gigantes.
- Sin validación de input — el JSON del cliente llega directo a la base de datos.
- Sin middlewares — cada ruta implementa su propia autenticación (o no la implementa).
- Sin tests.
- Sin documentación. Sin `.env.example`. Secrets hardcodeados.
- La respuesta de la API expone campos internos (IDs de DB, hashes, timestamps del sistema).

---

**Próximo capítulo**: ahora que sabes *dónde mirar*, vamos a hablar de *qué olores detectar*. Capítulo 7: Clean Code & SOLID — los principios que separan el código que sobrevive del código que se pudre.
