# Cap 16. Cómo pensar una app antes de pedírsela a una AI

## El síndrome del prompt prematuro

La escena se repite: abres Replit, abres el chat, y escribes algo como *"Hazme una app para gestionar hábitos con login y dashboard"*. La AI te devuelve 400 líneas de código. Funciona. Más o menos. Tres días después, cuando quieres añadir una funcionalidad nueva, todo se rompe porque la estructura interna no tiene sentido, los datos están mal modelados, y los estados de la aplicación son un misterio incluso para la AI que los generó.

El problema no es la AI. El problema es que le pediste que construyera una casa sin haberle dado los planos. Y una AI sin planos hace lo que haría cualquier constructor sin planos: improvisa. A veces bien, casi siempre de forma que no escala.

**Vibecoding no es sinónimo de no pensar.** Es sinónimo de no implementar tú. La implementación la delega la AI. El pensamiento, no. Y hay un paso intermedio entre "tengo una idea" y "escríbeme el código" que marca la diferencia entre un proyecto que crece y uno que se pudre en tres iteraciones.

Ese paso intermedio tiene cuatro dimensiones.

---

## Las cuatro dimensiones: datos, rutas, estados, flujos

Antes de escribir un solo prompt de generación de código, necesitas tener claridad sobre cuatro cosas. No necesitas tenerlas perfectas — necesitas tenerlas *pensadas*.

### 1. Datos: ¿qué entidades existen y cómo se relacionan?

Esta es la dimensión más importante y la que más vibecoders se saltan. El modelo de datos es el esqueleto de tu app. Todo lo demás — la UI, los endpoints, la lógica — depende de qué datos existen y cómo se conectan entre sí.

Preguntas que deberías poder responder antes de promptear:

- **¿Cuáles son las entidades principales?** Un usuario, un hábito, un registro diario, una racha. Dale nombre a cada cosa.
- **¿Qué relaciones hay entre ellas?** Un usuario tiene muchos hábitos (1:N). Un hábito tiene muchos registros (1:N). ¿Puede un hábito pertenecer a varios usuarios? Si sí, es N:M y eso cambia todo.
- **¿Qué campos tiene cada entidad?** No necesitas el schema SQL exacto, pero sí saber que un hábito tiene `nombre`, `frecuencia`, `categoría`, `fecha_creación`, y que un registro tiene `fecha`, `completado` (booleano), y quizá `notas`.
- **¿Qué es único?** ¿Puede haber dos hábitos con el mismo nombre para el mismo usuario? ¿Puede un usuario registrar el mismo hábito dos veces el mismo día?

Esto no es ingeniería avanzada. Es pensar con claridad qué *cosas* existen en tu dominio. Si no lo haces tú, la AI inventará un modelo de datos genérico que probablemente no encaja con lo que realmente necesitas.

**Herramienta mental**: dibuja cajas con nombres y flechas entre ellas. No necesitas UML ni diagramas formales. Un boceto en papel o una nota en markdown con la estructura `Entidad → campos → relaciones` es suficiente.

### 2. Rutas: ¿qué puede hacer el usuario?

En una aplicación web, las rutas son las puertas de entrada. Cada ruta representa algo que el usuario puede hacer o ver. Si piensas en una API (backend), son los endpoints. Si piensas en una web app (frontend + backend), son las páginas y las acciones.

No necesitas definir URLs exactas, pero sí responder:

- **¿Qué pantallas o vistas existen?** Home, login, dashboard, detalle de un hábito, configuración del perfil.
- **¿Qué acciones puede tomar el usuario?** Crear un hábito, marcar un día como completado, eliminar un hábito, ver estadísticas.
- **¿Quién puede hacer qué?** ¿Hay roles? ¿Un admin que puede ver todos los usuarios? ¿O es single-user?

Esto conecta directamente con el concepto de **routing** del capítulo 6: cada acción del usuario se traduce en una URL + método HTTP que apunta a un handler en el backend. No necesitas saber cómo se implementa el routing, pero sí tener claro el *mapa* de lo que tu app permite hacer.

**Herramienta mental**: una lista con dos columnas — `Qué hace el usuario` | `Qué datos necesita/modifica`. Por ejemplo:

| Acción del usuario | Datos involucrados |
|---|---|
| Ver dashboard | Hábitos del usuario + registros del mes |
| Crear hábito | Nuevo hábito (nombre, frecuencia, categoría) |
| Marcar día completado | Nuevo registro (hábito_id, fecha, completado=true) |
| Ver racha | Registros consecutivos del hábito |

### 3. Estados: ¿qué ciclo de vida tiene cada entidad?

Esta es la dimensión que más se olvida y la que más bugs causa. Casi toda entidad en tu app tiene estados, y las transiciones entre estados son donde vive la lógica de negocio.

Un hábito podría estar `activo`, `pausado`, o `archivado`. Un usuario podría estar `pendiente_de_verificar`, `activo`, o `suspendido`. Un registro podría estar `completado`, `parcial`, o `saltado`.

Preguntas clave:

- **¿Qué estados puede tener cada entidad?** Enuméralos.
- **¿Qué transiciones son válidas?** Un hábito activo puede pausarse, pero ¿puede un hábito archivado volver a estar activo? Si sí, eso es una decisión de producto que la AI no va a tomar por ti.
- **¿Qué pasa en cada transición?** Al archivar un hábito, ¿se eliminan los registros o se conservan? Al reactivar, ¿la racha se reinicia o se mantiene?

Si no defines los estados, la AI generará código que trata todo como si estuviera siempre en el mismo estado. Y cuando un usuario intente algo que no encaja (pausar un hábito que ya está archivado), el sistema o se rompe o hace algo absurdo.

**Herramienta mental**: dibuja un diagrama de estados por entidad. Cajas con los estados, flechas con las transiciones. Tres entidades × 3-4 estados cada una = un ejercicio de 15 minutos que te ahorra días de debugging.

### 4. Flujos: ¿qué secuencia sigue el usuario?

Un flujo es una secuencia de pasos que el usuario sigue para lograr algo. Es la dimensión que conecta las otras tres: el usuario navega por *rutas*, modifica *datos*, y provoca cambios de *estado*.

Los flujos más importantes de tu app son los que deberías poder narrar como una historia:

> "El usuario abre la app, ve su dashboard con los hábitos del día. Toca en 'Meditar'. Ve el detalle del hábito con la racha actual. Pulsa 'Completado'. El registro se crea, la racha se actualiza, vuelve al dashboard y ve el hábito marcado en verde."

Ese flujo implica: una ruta (dashboard), una entidad (hábito), una acción (crear registro), un cambio de estado (hábito de "pendiente hoy" a "completado hoy"), y una actualización visual.

Si no piensas los flujos, la AI generará pantallas sueltas que no forman una experiencia coherente. Tendrás un CRUD funcional pero no un *producto*.

**Herramienta mental**: escribe los 3-5 flujos principales de tu app en lenguaje natural. Como si se lo contaras a alguien. Cada flujo es una historia con inicio, acción, y resultado.

---

## Pensar en capas: la herencia del capítulo 6

Si has leído la Parte II (o la leerás pronto), sabrás que una app bien hecha tiene capas: handlers que reciben requests, services que ejecutan lógica, y repositorios que hablan con la base de datos. No necesitas diseñar esas capas tú — eso lo puede hacer la AI. Pero necesitas *saber que existen* para poder revisar si la AI las respetó.

Cuando le pidas a una AI que genere tu app, el resultado debería tener separación de responsabilidades clara. Si todo está en un solo archivo de 500 líneas donde la misma función parsea el request, valida datos, consulta la base de datos, y formatea la respuesta — la AI no pensó en capas. Y tú tampoco se lo pediste.

La regla es simple: **cuanto más estructurado sea tu prompt inicial, más estructurado será el código generado.** La AI replica el nivel de pensamiento que tú le das.

---

## Lo que la AI necesita de ti (y lo que no)

Lo que la AI necesita:

- **Claridad sobre el dominio**: qué entidades existen, cómo se relacionan, qué estados tienen.
- **Los flujos principales**: qué hace el usuario y en qué orden.
- **Las restricciones de negocio**: un usuario no puede tener más de 10 hábitos activos. Un registro no puede crearse en una fecha futura. Una racha se rompe si se salta un día.
- **El stack tecnológico**: Python + Flask + SQLite, o Node + Express + PostgreSQL. Si no lo especificas, la AI elegirá por ti y no siempre elegirá bien.

Lo que la AI **no** necesita:

- **Detalles de implementación**: no le digas qué ORM usar ni cómo estructurar los imports. Déjala decidir eso.
- **Diseño pixel-perfect**: eso viene después. Primero la estructura funcional.
- **Optimizaciones prematuras**: no le pidas caching ni indexación en la primera iteración.

El patrón que funciona es: **tú defines el qué, la AI resuelve el cómo.** Pero el "qué" tiene que ser específico, no un vague "hazme una app de hábitos".

---

## Template: antes de abrir Replit

Antes de escribir tu primer prompt de generación, rellena este template. No tiene que ser bonito — tiene que estar pensado.

```markdown
## Nombre del proyecto
[Nombre y descripción en una frase]

## Entidades principales
| Entidad | Campos clave | Relaciones |
|---------|-------------|------------|
| Usuario | id, email, nombre, fecha_registro | tiene muchos Hábitos |
| Hábito  | id, nombre, frecuencia, estado, usuario_id | tiene muchos Registros |
| Registro | id, hábito_id, fecha, completado | pertenece a Hábito |

## Estados por entidad
- **Hábito**: activo → pausado → archivado (archivado puede reactivarse)
- **Registro**: completado | saltado (inmutable una vez creado)

## Rutas / Acciones principales
1. Ver dashboard (GET) — lista de hábitos del día con estado
2. Crear hábito (POST) — nombre, frecuencia, categoría
3. Marcar completado (POST) — hábito_id + fecha
4. Ver detalle hábito (GET) — info + racha + historial
5. Archivar hábito (PATCH) — cambio de estado

## Flujos principales
1. **Onboarding**: registro → crear primer hábito → tutorial → dashboard
2. **Daily check-in**: abrir app → ver pendientes → marcar completados → ver racha
3. **Gestión**: crear hábito / pausar / archivar / reactivar

## Stack
Python + FastAPI + SQLite (Replit)

## Restricciones de negocio
- Máximo 10 hábitos activos por usuario
- No se puede registrar en fecha futura
- Racha se rompe si se salta un día (no retroactivo)
```

Este template no es un documento formal. Es un ejercicio de pensamiento. Te obliga a responder las preguntas difíciles *antes* de que la AI improvise las respuestas por ti.

La diferencia entre un vibecoder que produce proyectos sólidos y uno que produce spaghetti no es el nivel técnico. Es la claridad con la que piensan antes de promptear. La AI amplifica lo que le das: si le das claridad, te devuelve estructura. Si le das vaguedad, te devuelve código que funciona hoy y se rompe mañana.

---

*En el próximo capítulo veremos qué hacer **después** de que la AI genera el código: la checklist de revisión que separa el código aceptable del código peligroso.*
