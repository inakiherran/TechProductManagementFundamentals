# Cap 17. Qué revisar en código generado

## El código generado no es código revisado

La AI generó tu app. Funciona. Los endpoints responden, la UI renderiza, los datos se guardan. La tentación natural es pasar a la siguiente feature. No lo hagas.

El código generado por AI tiene un patrón predecible: **funciona en el happy path y se desmorona en todo lo demás.** La AI optimiza para que el resultado compile y haga lo que le pediste en el caso ideal. No optimiza para lo que pasa cuando el usuario mete un string donde esperabas un número, cuando la base de datos no responde, cuando alguien intenta acceder a datos que no son suyos, o cuando el servidor se reinicia a mitad de una operación.

Revisar código generado no requiere saber escribir código. Requiere saber *leer* código con las preguntas correctas. Este capítulo te da esas preguntas, organizadas en siete áreas que puedes evaluar sin ser developer.

---

## 1. Estructura: ¿el código tiene forma o es un bloque?

Lo primero que miras no es qué hace el código, sino *cómo está organizado*. Abre la estructura de archivos del proyecto y pregúntate:

- **¿Hay separación en archivos/carpetas?** Una app con todo en un solo archivo (`app.py` de 800 líneas, `index.js` de 1200 líneas) es una señal de alarma. El código debería estar separado por responsabilidad: rutas por un lado, lógica de negocio por otro, acceso a datos por otro.
- **¿Los nombres de archivos y funciones dicen lo que hacen?** `handle_request()` no dice nada. `create_habit()` dice todo. `utils.py` es un cajón desastre. `validators.py` tiene un propósito claro.
- **¿Hay capas reconocibles?** Busca la separación que vimos en el capítulo 6: handlers/controllers (reciben requests), services (lógica), repositories/models (datos). Si una función hace las tres cosas, la AI no aplicó separation of concerns.

No necesitas entender cada línea. Necesitas ver la *forma*. Un proyecto bien estructurado se parece a un edificio con planos: puedes orientarte. Un proyecto mal estructurado se parece a una habitación donde alguien vació tres maletas en el suelo.

**Red flag concreta**: si buscas dónde se valida el input de un endpoint y la validación está mezclada con la consulta a la base de datos dentro del mismo bloque de código — eso es acoplamiento. La AI lo hace constantemente.

---

## 2. Validación: ¿se confía ciegamente en el input?

Este es el punto más crítico y el más ignorado por la AI. Recuerda el principio del capítulo 5 (Seguridad) y del capítulo 6 (Anatomía): **nunca confíes en el cliente.** Todo dato que llega del exterior debe validarse en el servidor.

Busca respuestas a estas preguntas:

- **¿Se validan los tipos?** Si un endpoint espera un número (`user_id`), ¿qué pasa si le mandas un string? ¿O un número negativo?
- **¿Se validan los rangos y formatos?** Un email debería tener formato de email. Una fecha no debería ser del año 3000. Un nombre no debería tener 10.000 caracteres.
- **¿Se usa un framework de validación?** En Python, Pydantic. En Node, Zod o Joi. Si la AI validó con `if` sueltos dentro del handler, es frágil e inconsistente.
- **¿Se distingue validación de esquema vs validación de negocio?** Validar que `frecuencia` es un string es esquema. Validar que `frecuencia` solo puede ser "diaria", "semanal" o "mensual" es negocio. Ambas deben existir.

**Red flag concreta**: un endpoint POST que toma el body del request y lo pasa directamente a la base de datos sin ninguna validación intermedia. La AI hace esto más de lo que crees, especialmente en prototipos rápidos.

---

## 3. Seguridad: ¿la puerta está abierta?

La seguridad es lo que menos le importa a la AI cuando genera código, porque la seguridad no es visible en una demo. Pero es lo que te destruye en producción.

Puntos a revisar:

- **Secrets hardcodeados**: busca strings que parezcan API keys, contraseñas, o tokens directamente en el código. Busca literalmente `"sk-"`, `"password"`, `"secret"`, `"api_key"` en el código fuente. Deberían estar en variables de entorno (`.env`), nunca en el código.
- **SQL injection**: si ves consultas SQL construidas con concatenación de strings (`f"SELECT * FROM users WHERE id = {user_id}"`), es vulnerable. Las consultas deben usar parámetros (`WHERE id = ?` o `WHERE id = :id`).
- **Autenticación en los endpoints correctos**: ¿los endpoints que modifican datos requieren autenticación? ¿Se puede acceder a `DELETE /habits/{id}` sin estar logueado? ¿Puede un usuario eliminar el hábito de *otro* usuario?
- **CORS configurado**: si tu frontend y backend están en dominios distintos, ¿CORS está configurado o está en modo `allow_all`? En desarrollo vale; en producción, no.
- **Exposición de datos sensibles**: ¿las respuestas de la API devuelven campos que no deberían? ¿El endpoint de perfil devuelve el hash del password? ¿El listado de usuarios expone emails de todos?

**Red flag concreta**: `CORS(app, origins="*")` o `allow_origins=["*"]` en el código de producción. La AI lo pone por defecto porque elimina errores durante el desarrollo. Es una puerta abierta en producción.

---

## 4. Error handling: ¿qué pasa cuando algo falla?

El happy path funciona. Siempre funciona. La pregunta es qué pasa cuando las cosas van mal:

- **¿Hay try/catch (o try/except) donde debería haberlos?** Las operaciones que pueden fallar — llamadas a base de datos, llamadas a APIs externas, parseo de datos — deben estar protegidas.
- **¿Los errores devuelven respuestas útiles?** Un error 500 con el stacktrace completo es un regalo para un atacante y una pesadilla para un usuario. Los errores deberían devolver un formato consistente: `{ "error": "not_found", "message": "Habit not found", "detail": "No habit with id 42" }`.
- **¿Se distinguen errores del cliente (4xx) de errores del servidor (5xx)?** Si todo error devuelve 500, el frontend no puede distinguir "pediste algo mal" de "el servidor está roto".
- **¿Hay un error handler global?** La mayoría de frameworks permiten definir un handler que captura excepciones no gestionadas y devuelve una respuesta limpia en vez de un stacktrace. En FastAPI es `@app.exception_handler`. En Express es el middleware de error al final de la cadena.

**Red flag concreta**: un bloque `except Exception: pass` en Python o un `catch(e) {}` vacío en JavaScript. Silenciar errores es la forma más eficiente de crear bugs invisibles.

---

## 5. Valores hardcodeados y configuración

La AI tiene una tendencia natural a hardcodear valores porque es la forma más rápida de que algo funcione:

- **URLs hardcodeadas**: `fetch("http://localhost:3000/api/habits")` en el frontend. Funciona en desarrollo, se rompe en producción.
- **Límites mágicos**: `if len(habits) > 10` en medio del código. ¿De dónde sale ese 10? Debería ser una constante con nombre (`MAX_ACTIVE_HABITS = 10`) o una variable de configuración.
- **Credenciales inline**: `db = connect("postgres://admin:password123@localhost/mydb")`. Incluso si es para desarrollo, este patrón se copia y pega y acaba en producción.
- **Configuración mezclada con lógica**: el puerto del servidor, la URL de la base de datos, los timeouts — todo esto debería vivir en un archivo de configuración o en variables de entorno, no esparcido por el código.

**Red flag concreta**: busca `localhost` o `127.0.0.1` en el código fuente. Si aparece fuera de un archivo de configuración, algo va a romperse al desplegar.

---

## 6. Datos: ¿el modelo tiene sentido?

Vuelve al template del capítulo 16 (el que rellenaste antes de generar) y compara:

- **¿Las tablas/modelos coinciden con tus entidades?** Si definiste Usuario, Hábito, y Registro, deberían existir esas tres tablas/colecciones. Si la AI añadió tablas que no pediste o fusionó dos que deberían estar separadas, pregúntate por qué.
- **¿Las relaciones son correctas?** Si un hábito pertenece a un usuario, debería haber un `user_id` en la tabla de hábitos. Si la AI usó una tabla intermedia donde no hacía falta (o no la usó donde sí hacía falta), el modelo está desalineado.
- **¿Hay restricciones de integridad?** `NOT NULL` donde un campo es obligatorio. `UNIQUE` donde no puede haber duplicados. `FOREIGN KEY` donde hay relaciones. Si la AI creó las tablas sin restricciones, el modelo permitirá datos inválidos.
- **¿Se definieron los estados?** Si tu entidad tiene estados (activo, pausado, archivado), ¿existe un campo `status` con valores controlados? ¿O el estado se infiere de forma implícita (y frágil)?

**Red flag concreta**: modelos sin `created_at` ni `updated_at`. Toda entidad de negocio debería registrar cuándo se creó y cuándo se modificó por última vez. Es gratis de añadir y carísimo de recuperar después.

---

## 7. Lo que no puedes ver (pero puedes preguntar)

Hay cosas que no puedes verificar mirando el código pero puedes pedirle a la AI que confirme o corrija:

- **¿Hay logging?** ¿El servidor registra quién hizo qué y cuándo? Sin logs, cuando algo falle no tendrás forma de saber por qué.
- **¿Qué pasa si el servidor se reinicia?** ¿Se pierden datos? ¿Las conexiones a la base de datos se cierran limpiamente? (Esto es graceful shutdown, capítulo 9.)
- **¿El código es testeable?** ¿Podrías escribir un test para la lógica de negocio sin necesitar una base de datos real? Si la lógica está acoplada a la base de datos, la respuesta es no.
- **¿Hay rate limiting?** ¿Alguien puede llamar a tu endpoint 1.000 veces por segundo sin consecuencias?

No necesitas implementar estas cosas en la primera iteración. Pero necesitas *saber que no están* para no confundir "funciona en mi portátil" con "está listo para usuarios reales".

---

## Checklist: revisión post-generación

Copia esta checklist y pásala después de cada generación significativa de código. No todas las casillas aplican siempre, pero cada casilla que ignoras es un riesgo consciente.

```markdown
## Revisión de código generado por AI

### Estructura
- [ ] El código está separado en archivos por responsabilidad
- [ ] Los nombres de funciones y archivos son descriptivos
- [ ] Hay capas reconocibles (handlers / services / data access)

### Validación
- [ ] Todo input del usuario se valida antes de procesarse
- [ ] Se usa un framework de validación (Pydantic, Zod, etc.)
- [ ] Se distingue validación de esquema vs validación de negocio

### Seguridad
- [ ] No hay secrets hardcodeados en el código fuente
- [ ] Las consultas SQL usan parámetros (no concatenación de strings)
- [ ] Los endpoints sensibles requieren autenticación
- [ ] CORS no está en modo "allow all" en producción
- [ ] Las respuestas no exponen datos sensibles

### Error handling
- [ ] Las operaciones que pueden fallar están protegidas con try/catch
- [ ] Los errores devuelven respuestas con formato consistente
- [ ] Se distingue 4xx (error del cliente) de 5xx (error del servidor)
- [ ] No hay bloques catch vacíos que silencian errores

### Configuración
- [ ] No hay URLs hardcodeadas en el código
- [ ] Los valores mágicos están en constantes o configuración
- [ ] Las credenciales están en variables de entorno

### Modelo de datos
- [ ] Las entidades coinciden con el diseño previo
- [ ] Las relaciones son correctas (FK, 1:N, N:M)
- [ ] Hay restricciones de integridad (NOT NULL, UNIQUE, FK)
- [ ] Todas las entidades tienen created_at y updated_at
- [ ] Los estados están modelados explícitamente

### Observabilidad (nice to have en v1)
- [ ] El servidor registra operaciones importantes (logging)
- [ ] Hay un error handler global
- [ ] Existe algún health check endpoint
```

Este checklist no es para aprobar o suspender tu código. Es para hacer visibles los riesgos que la AI oculta bajo un happy path funcional. Cada casilla sin marcar es una decisión: "sé que esto falta, y decido no arreglarlo *ahora*". Eso es aceptable. Lo que no es aceptable es no saber que falta.

---

*En el próximo capítulo aplicaremos este framework a un proyecto real — TenCommandments — para ver cómo se ven estas decisiones en la práctica.*
