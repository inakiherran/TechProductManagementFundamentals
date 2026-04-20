# Cap 9. Operaciones: lo que mantiene vivo un producto

> *Un producto no muere cuando tiene bugs.  
> Muere cuando tiene bugs y nadie se entera.*

La estructura está (capítulo 6). El código es limpio (capítulo 7). La arquitectura es adecuada (capítulo 8). Y sin embargo, el producto puede caerse a las 3 de la mañana un domingo y no enterarte hasta que un usuario tuitea que "la app no va".

La excelencia operacional es **todo lo que pasa entre "el código funciona en mi máquina" y "el producto es fiable en producción"**. Es la parte menos glamurosa de la ingeniería y la más importante cuando hay usuarios reales. Un PM que entiende operaciones tiene superpoderes: puede anticipar incidentes, negociar mejor los sprints, y saber cuándo un equipo está construyendo sobre arena.

---

## 9.1 Error Handling: el arte de fallar con dignidad

Las cosas van a fallar. Siempre. La red se cae, la base de datos se llena, un servicio externo no responde, un usuario manda datos imposibles. La pregunta no es *si* falla, sino **qué pasa cuando falla**.

### Errores esperados vs inesperados

| Tipo | Ejemplo | Cómo se maneja |
|------|---------|-----------------|
| **Esperado** | El usuario manda un email inválido | Validación → respuesta 400 con mensaje claro |
| **Esperado** | El recurso no existe | Respuesta 404 |
| **Esperado** | No tiene permisos | Respuesta 403 |
| **Inesperado** | La base de datos no responde | Catch global → respuesta 500 → log → alerta |
| **Inesperado** | NullPointerException en producción | Catch global → respuesta 500 → log → investigar |

Los errores esperados son parte del flujo normal. Los inesperados son los que te despiertan a las 3 AM.

### Respuestas de error consistentes

Un backend bien hecho devuelve errores en un **formato consistente**. Siempre la misma estructura, da igual qué rompió:

```json
{
  "error": "VALIDATION_ERROR",
  "message": "El campo 'email' no tiene un formato válido",
  "details": {
    "field": "email",
    "value": "not-an-email",
    "constraint": "email_format"
  }
}
```

Si cada endpoint devuelve errores en un formato distinto — a veces un string, a veces un objeto, a veces un HTML de error — el frontend no puede manejarlos de forma uniforme. Y tú, como PM, no puedes diseñar una UX de error coherente.

### Qué buscar como PM

- **¿Hay un error handler global?** Un middleware que captura cualquier excepción no controlada y devuelve un 500 formateado (no un stack trace al usuario).
- **¿Las respuestas de error son consistentes?** Mismo formato en toda la API.
- **¿El stack trace se esconde del usuario?** En producción, el usuario recibe un mensaje limpio. El stack trace va al log, no al response.
- **¿Los errores 4xx tienen mensajes útiles?** "Error de validación" no ayuda al frontend. "El campo 'email' es obligatorio" sí.

---

## 9.2 Patrones de resiliencia: sobrevivir al fallo ajeno

Tu backend no vive solo. Llama a bases de datos, a APIs externas, a servicios de email, a pasarelas de pago. Cuando uno de ellos falla, tu sistema necesita **no morir en cadena**. (Si el capítulo 5 cubría rate limiting — cómo protegerte de que *otros* abusen de ti — esta sección cubre lo contrario: cómo protegerte cuando un servicio *del que dependes* falla.)

### Circuit Breaker

Imagina que tu app llama a un servicio de pagos que está caído. Sin protección, cada request del usuario espera 30 segundos (timeout) y al final falla. Si tienes 100 usuarios simultáneos, tienes 100 requests colgados consumiendo recursos.

El **circuit breaker** funciona como un interruptor eléctrico:

- **Cerrado** (normal): las llamadas pasan al servicio externo.
- **Abierto** (servicio caído): las llamadas ni se intentan. Se devuelve un error o un fallback inmediatamente.
- **Semi-abierto** (probando): se deja pasar una llamada de prueba. Si funciona, se cierra el circuito. Si falla, se mantiene abierto.

### Retry con backoff exponencial

Si una llamada falla, reintentar puede tener sentido (error de red temporal). Pero reintentar inmediatamente y sin límite es un **ataque DDoS involuntario** contra un servicio que ya está sufriendo.

El patrón correcto:
1. **Primer retry**: espera 1 segundo.
2. **Segundo retry**: espera 2 segundos.
3. **Tercer retry**: espera 4 segundos.
4. **Después de N retries**: abandona y reporta el error.
5. **Jitter**: añade un poco de aleatoriedad para que no todos los clientes reintenten a la vez.

### Fallbacks y degradación elegante

Cuando un servicio falla, la mejor respuesta no siempre es "error 500". A veces es **servir lo que puedas**:

- El servicio de recomendaciones está caído → muestra los productos más populares (cache).
- La API de clima no responde → muestra el último dato conocido con un aviso "datos de hace 5 minutos".
- El servicio de email falla → encola el email para reintentarlo después (no pierdas la acción del usuario).

### Qué buscar como PM

| Pregunta | Señal |
|----------|-------|
| "¿Qué pasa si el servicio X está caído?" | Si la respuesta es "todo se cae" → no hay resiliencia |
| "¿Tenemos circuit breakers?" | Si la respuesta es "¿qué es eso?" → riesgo de cascading failure |
| "¿Qué vemos los usuarios cuando algo falla?" | Si la respuesta es "un spinner infinito" → falta degradación elegante |
| "¿Los retries están controlados?" | Si la respuesta es "reintentamos sin límite" → riesgo de DDoS interno |

---

## 9.3 Configuration Management: separar código de config

Una de las reglas más violadas en proyectos vibecodeados: **la configuración no va en el código**.

### La jerarquía de configuración

```
Menos prioritario                              Más prioritario
─────────────────────────────────────────────────────────────►
Defaults      Config       Env vars      Secrets         Feature
en código     files        (.env)        manager         flags
                                        (Vault, AWS)
```

Cada nivel sobreescribe al anterior. Un valor por defecto razonable en código, que se puede cambiar con un config file, que se puede sobreescribir con una variable de entorno, que puede tener sus secrets en un vault.

### Los errores clásicos

| Error | Riesgo | Solución |
|-------|--------|----------|
| **API keys hardcodeadas** | Si el repo es público, compromiso de seguridad. Si es privado, cualquier developer tiene las keys de producción. | Variables de entorno + secrets manager |
| **URLs de producción en el código** | No puedes cambiar de entorno sin cambiar código. | `.env` por entorno (dev, staging, prod) |
| **Config sin validar al arrancar** | La app arranca, funciona 2 horas, y falla cuando llega a la línea que usa una variable que falta. | Validar toda la config en el startup. Fallar rápido. |
| **`.env` en el repositorio** | Secrets accesibles para cualquiera con acceso al repo. | `.env` en `.gitignore` + `.env.example` documentado |

### Feature flags

Las feature flags permiten **activar o desactivar funcionalidad sin hacer deploy**. Son una herramienta de producto, no solo de ingeniería:

- Lanzar una feature solo para el 10% de los usuarios (canary release).
- Desactivar una feature problemática instantáneamente (kill switch).
- Dar acceso temprano a beta testers.
- A/B testing.

Como PM, pregunta: **"¿Tenemos feature flags? ¿Puedo activar o desactivar una feature sin esperar un deploy?"** Si la respuesta es no, cada cambio de comportamiento requiere un ciclo completo de desarrollo y deploy.

### Qué buscar como PM

- **¿Hay un `.env.example`?** Si no, un developer nuevo no sabe qué variables necesita.
- **¿Los secrets están en el código?** Busca strings que parecen API keys, tokens, o passwords en el codebase. Si los encuentras, es un problema serio.
- **¿La config se valida al arrancar?** Si la app arranca sin quejarse aunque falten variables críticas, los errores aparecerán en producción cuando menos lo esperas.

---

## 9.4 Logging, Monitoring y Observabilidad

### Los tres pilares

Hay una diferencia entre **monitorizar** ("sé que algo está mal") y **observar** ("sé *por qué* está mal"). La observabilidad se construye sobre tres pilares:

#### Pilar 1: Logs

Registros de lo que pasó. El diario del sistema.

**Logging estructurado** vs texto libre:

```
# Malo (texto libre) — difícil de buscar y filtrar
ERROR: Failed to process request for user 42

# Bueno (estructurado) — parseable, filtrable, analizable
{
  "level": "ERROR",
  "timestamp": "2026-04-19T10:30:00Z",
  "request_id": "req-abc-123",
  "user_id": 42,
  "action": "process_order",
  "error": "InsufficientFundsError",
  "message": "User 42 has insufficient funds for order #789"
}
```

El log estructurado te permite buscar: "muéstrame todos los errores del user 42 en la última hora" o "¿cuántos `InsufficientFundsError` hubo hoy?".

**Niveles de log**:

| Nivel | Cuándo usarlo | ¿En producción? |
|-------|---------------|-----------------|
| **DEBUG** | Detalle fino para desarrollo | No (demasiado ruido) |
| **INFO** | Eventos normales relevantes (request recibido, job completado) | Sí |
| **WARN** | Algo raro pero no fatal (retry ejecutado, cache miss) | Sí |
| **ERROR** | Algo falló pero el sistema sigue (request fallido, servicio externo caído) | Sí + alerta |
| **FATAL** | El sistema no puede continuar | Sí + alerta inmediata |

#### Pilar 2: Métricas

Números que te dicen cómo está el sistema **ahora**.

- **Counters**: cosas que solo suben. Requests totales, errores totales.
- **Gauges**: valores que suben y bajan. Conexiones activas, memoria usada, cola de jobs.
- **Histograms**: distribuciones. Latencia de requests (p50, p95, p99).

Las métricas clave para un PM:

| Métrica | Qué te dice |
|---------|-------------|
| **Request latency p95** | El 95% de los requests se resuelven en menos de X ms. Si sube, los usuarios lo notan. |
| **Error rate** | % de requests que devuelven 5xx. Si sube del 1%, hay un problema. |
| **Throughput** | Requests por segundo. ¿Estamos cerca del límite? |
| **Saturation** | CPU, memoria, conexiones de DB. ¿Cuánto margen tenemos? |

#### Pilar 3: Tracing distribuido

Cuando un request atraviesa múltiples servicios, un trace te muestra **el viaje completo**:

```
[API Gateway] 200ms
  └─ [User Service] 50ms
  └─ [Order Service] 120ms
       └─ [Payment Service] 80ms
       └─ [Database] 30ms
```

Sin tracing, cuando un request es lento, no sabes si el problema está en tu servicio o en uno de los 5 que llama. Con tracing, lo ves al instante.

### Alert fatigue: el enemigo invisible

Alertar de todo es igual que no alertar de nada. Si el equipo recibe 50 alertas al día, deja de mirarlas. Esto tiene nombre: **alert fatigue**.

Reglas de alertas saludables:
- Alerta solo si **requiere acción humana inmediata**.
- Si nadie hace nada cuando suena, elimínala o baja su severidad.
- Agrupa alertas relacionadas.
- Distingue entre "el sistema está degradado" (warn) y "el sistema está caído" (critical).

### Qué buscar como PM

- **¿Hay un dashboard?** Si no hay un sitio donde ver el estado del sistema en tiempo real (Grafana, Datadog, etc.), estás volando a ciegas.
- **¿Los logs son estructurados?** Si son texto libre, buscar información en un incidente es un infierno.
- **¿Hay alertas configuradas?** "¿Nos enteramos cuando la app se cae, o nos enteramos por Twitter?"
- **¿Hay un request ID?** Si no puedes trazar un request individual desde que entra hasta que sale, debuggear problemas de usuario es adivinanza.

---

## 9.5 Graceful Shutdown: apagar sin romper nada

Hay momentos en que un servidor necesita apagarse: un deploy, un reinicio, un escalado. La pregunta es: **¿qué pasa con los requests que están en medio de procesarse?**

### El proceso correcto

```
1. El sistema recibe señal de apagado (SIGTERM)
2. Deja de aceptar requests nuevos
3. Espera a que los requests en curso terminen (drain period)
4. Cierra conexiones a DB, colas, etc.
5. Sale limpiamente
```

### El proceso incorrecto

```
1. Kill -9 (SIGKILL)
2. Todo muere inmediatamente
3. Requests cortados a la mitad
4. Transacciones de DB a medio completar
5. Conexiones huérfanas
6. Datos corruptos (potencialmente)
```

### Health checks: liveness vs readiness

Los orquestadores modernos (Kubernetes, Docker, servicios cloud) necesitan saber dos cosas sobre tu app:

| Health check | Pregunta | Consecuencia si falla |
|-------------|----------|----------------------|
| **Liveness** | "¿Estás vivo?" | El orquestador reinicia la app |
| **Readiness** | "¿Puedes recibir tráfico?" | El load balancer deja de enviarte requests |

Durante un graceful shutdown, la app dice "ya no estoy ready" (para que no lleguen más requests) pero sigue "alive" (para terminar lo que tiene en curso).

### Qué buscar como PM

- **¿Qué pasa durante un deploy?** Si los deploys causan errores 502 o requests cortados, no hay graceful shutdown.
- **¿Hay health checks?** Un endpoint `/health` o `/ready` es lo mínimo.
- **¿Los deploys son zero-downtime?** Si hay que "avisar a los usuarios" antes de un deploy, hay un problema operacional.

---

## 9.6 Idempotencia: la red de seguridad para los retries

Una operación es **idempotente** si ejecutarla 1 vez o N veces produce el mismo resultado. Es crítica cuando hay retries (que los hay siempre: redes, timeouts, usuarios haciendo doble clic).

### Ejemplos

| Operación | ¿Idempotente? | Riesgo sin idempotencia |
|-----------|---------------|------------------------|
| `GET /users/42` | ✅ Sí (leer no cambia nada) | Ninguno |
| `PUT /users/42 {name: "Ana"}` | ✅ Sí (el resultado es el mismo) | Ninguno |
| `DELETE /orders/99` | ✅ Sí (borrar algo ya borrado no cambia nada) | Ninguno |
| `POST /orders` (crear pedido) | ❌ No (cada POST crea uno nuevo) | Doble clic = dos pedidos |
| `POST /payments` (cobrar) | ❌ No | Doble clic = doble cobro 💸 |

### Cómo se resuelve

Para operaciones no idempotentes, el patrón estándar es un **idempotency key**: el cliente envía un ID único con cada request. Si el servidor recibe dos requests con el mismo ID, solo procesa el primero.

```
POST /payments
Idempotency-Key: pay-abc-123
{amount: 100, currency: "EUR"}
```

Si esta request se reintenta (por timeout, por doble clic), el servidor ve que ya procesó `pay-abc-123` y devuelve el resultado original sin ejecutar el cobro de nuevo.

### Qué buscar como PM

- **¿Las operaciones críticas son idempotentes?** Pagos, reservas, envío de emails, creación de recursos — cualquier cosa que "no se puede deshacer fácilmente".
- **¿El frontend protege contra doble clic?** Desactivar el botón de "Pagar" después del primer clic es UX, pero no es suficiente. La protección real está en el backend.
- **¿Hay idempotency keys en la API?** Si la API acepta POST sin mecanismo de deduplicación, un retry puede crear duplicados.

---

## Traffic Light: Operaciones 🟢🟡🔴

### 🟢 Verde — Operaciones maduras

- Error handler global con formato consistente. Stack traces solo en logs, nunca al usuario.
- Circuit breakers en llamadas a servicios externos. Retries con backoff.
- Configuración separada del código. Secrets en variables de entorno o secrets manager. `.env.example` documentado.
- Logging estructurado (JSON) con niveles apropiados. Request ID en todos los logs.
- Dashboard de métricas (latencia, error rate, throughput). Alertas configuradas con criterio.
- Graceful shutdown implementado. Health checks (liveness + readiness). Deploys zero-downtime.
- Operaciones críticas (pagos, reservas) son idempotentes.

### 🟡 Amarillo — Operaciones básicas

- Hay error handling pero los formatos son inconsistentes entre endpoints.
- No hay circuit breakers pero los timeouts están configurados.
- Config separada del código, pero no se valida al arrancar. Algunos values hardcodeados.
- Hay logs pero son texto libre, no estructurados. No hay request ID consistente.
- Hay métricas básicas (uptime) pero no latencia ni error rate. Las alertas existen pero generan fatigue.
- Hay health check pero no readiness. Los deploys a veces causan 1-2 segundos de error.
- La idempotencia no está implementada; el frontend maneja doble clic con lógica de UI.

### 🔴 Rojo — Sin operaciones

- Sin error handler global. Las excepciones devuelven stack traces al usuario.
- Sin circuit breakers ni retries controlados. Un servicio externo caído tumba todo el sistema.
- Secrets en el código o en el repositorio. Sin `.env.example`. La config se descubre "preguntando al que lo hizo".
- Sin logging estructurado. O sin logging en absoluto. "Cuando falla, hacemos SSH y miramos."
- Sin métricas. Sin alertas. "Nos enteramos cuando los usuarios se quejan."
- Sin graceful shutdown. Los deploys cortan requests activos. Hay que "hacer deploys en horas de poco tráfico".
- Sin idempotencia. Un retry puede cobrar dos veces. Un doble clic puede crear duplicados.

---

**Próximo capítulo**: has visto los cinco ángulos de la calidad de ingeniería — estructura (cap 6), código (cap 7), arquitectura (cap 8) y operaciones (cap 9). Ahora toca integrarlo todo en una herramienta que puedas usar. Capítulo 10: el Engineering Quality Score — la rúbrica para evaluar cualquier proyecto.
