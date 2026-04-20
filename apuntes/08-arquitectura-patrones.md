# Cap 8. Arquitectura: qué patrón para qué problema

> *La arquitectura no es lo que construyes primero.  
> Es lo que te resulta caro cambiar después.*

En el capítulo 6 vimos la anatomía interna de una app: capas, middlewares, data handling. En el capítulo 7, la calidad del código a nivel de función y clase. Ahora subimos un nivel más: ¿cómo se organiza **el sistema entero**?

Los patrones de arquitectura son respuestas a problemas recurrentes. No hay uno "mejor" — hay uno más adecuado a tu contexto. El error más común (especialmente en equipos ambiciosos o en código vibecodeado con AI) es elegir una arquitectura demasiado compleja para el problema real. Microservicios para una app con 50 usuarios. CQRS para un CRUD. Event Sourcing para un formulario de contacto.

Tu trabajo como PM no es elegir la arquitectura. Es **entender los tradeoffs** de la que tienes (o la que te proponen) para hacer mejores preguntas y mejores decisiones de producto.

---

## 8.1 Layered (Three-Tier): el punto de partida

### Qué es

La arquitectura más básica y más extendida. Tres capas apiladas:

```
┌─────────────────────┐
│   Presentación       │  ← API endpoints, controllers, UI
├─────────────────────┤
│   Lógica de negocio  │  ← Services, reglas del dominio
├─────────────────────┤
│   Acceso a datos     │  ← Repositories, ORM, queries
└─────────────────────┘
```

Cada capa solo habla con la de abajo. La presentación no toca la base de datos. El acceso a datos no sabe de HTTP.

### Cuándo funciona bien

- Apps CRUD (la mayoría de apps de negocio).
- Equipos pequeños o medianos.
- Proyectos donde la lógica de negocio es moderada.
- **El 80% de las aplicaciones del mundo** vive feliz con esta arquitectura.

### Cuándo se queda corta

- Cuando la lógica de negocio se vuelve compleja y las capas empiezan a "gotear" (el controller hace lógica de negocio porque "era más fácil").
- Cuando necesitas testear la lógica de negocio aislada del framework y la DB, y descubres que están acoplados.
- Cuando el dominio es lo importante y la infraestructura debería ser un detalle intercambiable.

### Lo que un PM debe saber

Layered architecture es **la opción por defecto**. Si tu equipo o tu AI genera un proyecto con esta estructura y el problema es un CRUD con algo de lógica… está bien. No necesitas más. La sobreingeniería mata más proyectos que la arquitectura simple.

---

## 8.2 Hexagonal (Ports & Adapters): el dominio al centro

### Qué es

La arquitectura hexagonal invierte la dependencia. En vez de que la lógica de negocio dependa de la base de datos y del framework HTTP, **el dominio está en el centro** y todo lo demás se conecta a través de interfaces.

```
                    ┌─────────────┐
         ┌─────────│   HTTP API   │
         │         └──────┬──────┘
         │                │ (adapter)
         │         ┌──────▼──────┐
         │         │    PORT     │
         │         │  (interfaz) │
    ┌────▼─────────┴─────────────┴──────────┐
    │                                        │
    │          DOMINIO / NEGOCIO             │
    │    (no sabe de HTTP, DB, ni email)     │
    │                                        │
    └────┬─────────┬─────────────┬──────────┘
         │         │    PORT     │
         │         │  (interfaz) │
         │         └──────┬──────┘
         │                │ (adapter)
         │         ┌──────▼──────┐
         └─────────│  PostgreSQL  │
                   └─────────────┘
```

- **Ports**: interfaces que define el dominio. "Necesito poder guardar un usuario" (sin decir cómo).
- **Adapters**: implementaciones concretas. "Lo guardo en PostgreSQL" o "lo guardo en memoria para los tests".

### Cuándo funciona bien

- Cuando la lógica de negocio es lo más valioso del proyecto y quieres protegerla de cambios en infraestructura.
- Cuando necesitas testabilidad extrema (testear el dominio sin framework, sin DB, sin nada externo).
- Cuando prevés cambiar de tecnología (migrar de PostgreSQL a DynamoDB, de REST a GraphQL).

### Cuándo es demasiado

- Para un CRUD simple. Añade capas de abstracción que no aportan valor si la lógica de negocio es "guardar y recuperar datos".
- Si el equipo no entiende el patrón. Una hexagonal mal implementada es peor que una layered bien hecha.

### Lo que un PM debe saber

Si alguien propone hexagonal, pregunta: **"¿Qué parte del dominio es tan valiosa que necesitamos aislarla de la infraestructura?"** Si la respuesta es convincente (reglas de negocio complejas, múltiples integraciones, tests críticos), tiene sentido. Si la respuesta es vaga, probablemente es sobreingeniería.

---

## 8.3 Domain-Driven Design (DDD): hablar el idioma del negocio

### Qué es

DDD no es una arquitectura — es una **filosofía de diseño**. La idea central: el código debería reflejar el dominio del problema, no la tecnología que lo implementa. Y el equipo técnico y el equipo de negocio deberían hablar **el mismo idioma**.

### Los conceptos clave

| Concepto | Qué es | Ejemplo |
|----------|--------|---------|
| **Ubiquitous Language** | Un vocabulario compartido entre negocio y desarrollo | Si negocio dice "pedido", el código tiene una clase `Order`, no `DataRecord47` |
| **Bounded Context** | Una frontera donde un modelo tiene un significado coherente | "Usuario" en el contexto de Auth ≠ "Usuario" en el contexto de Facturación |
| **Entity** | Objeto con identidad propia que persiste en el tiempo | Un `User` con ID único |
| **Value Object** | Objeto definido por sus atributos, sin identidad | Una `Address` (si dos direcciones tienen los mismos datos, son iguales) |
| **Aggregate** | Un grupo de objetos que se tratan como una unidad de consistencia | Un `Order` con sus `OrderLines` — no puedes modificar una línea sin pasar por el pedido |
| **Domain Event** | Algo que ocurrió en el dominio y que otros contextos podrían necesitar saber | `OrderPlaced`, `PaymentFailed`, `UserRegistered` |

### Cuándo funciona bien

- Dominios complejos con muchas reglas de negocio que interactúan.
- Equipos donde la comunicación entre negocio y desarrollo es crítica.
- Sistemas que van a crecer y necesitan fronteras claras entre subdominios.

### Cuándo es demasiado

- Apps pequeñas o MVPs. DDD añade ceremonia (bounded contexts, aggregates, domain events) que no compensa para un proyecto de 3 meses.
- Cuando no hay acceso al "experto de dominio". DDD sin input de negocio es ingeniería sobre el vacío.

### Lo que un PM debe saber

DDD es **tu territorio**. Tú eres el experto de dominio (o el puente hacia él). Si el equipo usa DDD, tu rol incluye:

- Asegurar que el código refleja el lenguaje de negocio (no jerga técnica inventada).
- Validar los bounded contexts: ¿las fronteras del sistema coinciden con las fronteras del negocio?
- Entender los domain events: cada evento es un **hecho del negocio** que podría disparar flujos, notificaciones o métricas.

---

## 8.4 CQRS: separar leer de escribir

### Qué es

**Command Query Responsibility Segregation**: usar un modelo para las escrituras (commands) y otro para las lecturas (queries). Opcionalmente, con bases de datos distintas.

```
┌──────────────────┐     ┌──────────────────┐
│   WRITE SIDE     │     │   READ SIDE      │
│                  │     │                  │
│  Command → Model │────►│  Query → Model   │
│  (normalizado)   │sync │  (desnormalizado)│
│  PostgreSQL      │     │  Elasticsearch   │
└──────────────────┘     └──────────────────┘
```

- **Commands** (escrituras): cambian estado. Validación estricta, modelo normalizado.
- **Queries** (lecturas): devuelven datos. Modelo optimizado para leer rápido, posiblemente desnormalizado.

### Cuándo funciona bien

- Cuando los patrones de lectura son **muy diferentes** de los de escritura. Por ejemplo: escribes pedidos con mucha validación, pero lees dashboards con datos agregados de 10 tablas.
- Cuando las lecturas necesitan estar en un sistema diferente (Elasticsearch para búsqueda, Redis para dashboards en tiempo real).
- Cuando el volumen de lecturas y escrituras es muy asimétrico (100:1 lecturas vs escrituras).

### Cuándo es demasiado

- Si lecturas y escrituras usan los mismos datos de la misma forma. Un CRUD no necesita CQRS.
- Si no tienes un equipo que entienda eventual consistency (los datos del lado de lectura pueden ir ligeramente desincronizados del de escritura).

### Lo que un PM debe saber

CQRS introduce **eventual consistency**: cuando un usuario crea algo, puede que no aparezca instantáneamente en la vista de lectura. Como PM, necesitas saber esto para diseñar la UX adecuada (un "tu pedido se está procesando" en vez de asumir que aparece al instante).

---

## 8.5 Event Sourcing: guardar el historial, no el estado

### Qué es

En vez de guardar el **estado actual** (la cuenta tiene €500), guardas la **secuencia de eventos** que produjo ese estado:

```
1. CuentaCreada (€0)
2. DepósitoRealizado (€1000)
3. RetiroRealizado (€300)
4. RetiroRealizado (€200)
→ Estado actual: €500
```

El estado se reconstruye reproduciendo los eventos. Nunca se borra nada — el log de eventos es la fuente de verdad.

### Cuándo funciona bien

- Cuando el **historial completo** es valioso: auditoría, compliance, sistemas financieros.
- Cuando necesitas responder "¿qué pasó exactamente?" con certeza absoluta.
- Cuando quieres poder reconstruir el estado en cualquier punto del tiempo ("¿cuánto tenía esta cuenta el 15 de marzo?").
- Se combina naturalmente con CQRS (los eventos alimentan las vistas de lectura).

### Cuándo es demasiado

- Para la mayoría de aplicaciones. Event Sourcing añade complejidad seria: la "base de datos" crece infinitamente, necesitas snapshots para rendimiento, y el versionado de eventos es complejo.
- Si solo necesitas una columna `updated_at` y un log de cambios, no necesitas Event Sourcing. Necesitas una tabla de auditoría.

### Lo que un PM debe saber

Si alguien propone Event Sourcing, la pregunta es: **"¿El historial completo de cambios es un requisito del negocio, o solo queremos saber quién cambió qué?"** Si es lo segundo, una tabla de auditoría es suficiente y 10x más simple.

---

## 8.6 Microservicios: independencia a un precio

### Qué es

En vez de una aplicación monolítica, el sistema se divide en **servicios independientes**, cada uno:

- Con su propia base de datos.
- Desplegable de forma independiente.
- Comunicándose via HTTP/gRPC (síncrono) o eventos/colas (asíncrono).

```
┌──────────┐    ┌──────────┐    ┌──────────┐
│  Users   │◄──►│  Orders  │◄──►│ Payments │
│ Service  │    │ Service  │    │ Service  │
│ [Postgres]│   │ [Postgres]│   │ [Stripe] │
└──────────┘    └──────────┘    └──────────┘
      ▲               ▲               ▲
      └───────────────┼───────────────┘
                      │
              ┌───────▼──────┐
              │  API Gateway  │
              └──────────────┘
```

### Cuándo funciona bien

- Equipos grandes (15+ personas) donde cada equipo necesita autonomía para desplegar sin coordinarse.
- Cuando diferentes partes del sistema tienen requisitos de escala muy distintos (el servicio de búsqueda necesita 20x más recursos que el de autenticación).
- Cuando la complejidad del dominio justifica fronteras claras (bounded contexts de DDD implementados como servicios).

### Cuándo es una trampa

- **Equipos pequeños** (< 10 personas). La complejidad operacional de microservicios (networking, deployment, monitoring distribuido, debugging entre servicios) supera los beneficios si el equipo es pequeño.
- **MVPs y startups tempranas**. "Empezar con microservicios" es la forma más eficiente de no terminar nunca.
- **Cuando no tienes la infraestructura**. Microservicios necesitan CI/CD por servicio, monitoring distribuido, tracing, service discovery. Sin eso, es caos.

### Patrones clave de microservicios

| Patrón | Qué resuelve |
|--------|--------------|
| **API Gateway** | Punto de entrada único. Routing, auth, rate limiting. |
| **Saga** | Transacciones distribuidas sin lock global. Cada servicio ejecuta su parte y compensa si algo falla. |
| **Circuit Breaker** | Si un servicio está caído, deja de llamarlo temporalmente en vez de acumular timeouts. |
| **Strangler Fig** | Migrar de monolito a microservicios incrementalmente: extraer un servicio a la vez. |

### Lo que un PM debe saber

> **Empieza monolito. Extrae servicios cuando el dolor lo justifique.**

Martin Fowler lo dice claramente: "don't start with microservices." La mayoría de proyectos exitosos empezaron como monolitos bien estructurados y extrajeron servicios cuando la escala o la organización del equipo lo requirieron. No al revés.

Si te proponen microservicios desde el día 1, pregunta: **"¿Cuántas personas van a trabajar en esto? ¿Tenemos CI/CD y monitoring distribuido? ¿Qué servicio necesita escalar de forma independiente?"** Si no hay buenas respuestas, un monolito modular es mejor opción.

---

## 8.7 Decision Tree: qué patrón para qué situación

```
¿Tu app es un CRUD con algo de lógica?
├── Sí → LAYERED (three-tier). No compliques.
└── No, hay lógica de negocio compleja →
    │
    ¿Necesitas testear el dominio aislado de la infraestructura?
    ├── Sí → HEXAGONAL (ports & adapters)
    └── No estoy seguro → LAYERED bien hecha (y refactoriza después)
    │
    ¿El lenguaje del negocio es complejo y hay múltiples subdominios?
    ├── Sí → DDD (bounded contexts, aggregates, ubiquitous language)
    └── No → Hexagonal sin la ceremonia de DDD
    │
    ¿Las lecturas son muy diferentes de las escrituras?
    ├── Sí → CQRS
    └── No → No necesitas CQRS
    │
    ¿El historial completo de cambios es un requisito de negocio?
    ├── Sí → EVENT SOURCING (+ probablemente CQRS)
    └── No → Tabla de auditoría y a dormir tranquilo
    │
    ¿Tienes 15+ developers y necesitas deploy independiente?
    ├── Sí → MICROSERVICIOS (con toda la infraestructura)
    └── No → MONOLITO MODULAR (con bounded contexts limpios)
```

### La regla de oro

**Elige la arquitectura más simple que resuelva tu problema actual**, no el problema que *quizás* tengas en 2 años. Es más fácil refactorizar un monolito bien estructurado hacia microservicios que arreglar microservicios mal diseñados desde el inicio.

---

## Traffic Light: Arquitectura 🟢🟡🔴

### 🟢 Verde — Arquitectura adecuada al problema

- El patrón elegido es proporcional a la complejidad del dominio y del equipo.
- Las fronteras entre módulos/servicios son claras y están documentadas.
- La lógica de negocio es testeable de forma aislada.
- Si hay microservicios: hay CI/CD por servicio, monitoring distribuido, y tracing.
- Las decisiones arquitectónicas están documentadas (ADRs o equivalente).
- El equipo puede explicar *por qué* se eligió esta arquitectura.

### 🟡 Amarillo — Arquitectura ambigua

- El patrón existe pero las fronteras son porosas (servicios que comparten DB, capas que se saltan).
- Se eligió una arquitectura compleja "por si acaso" pero el equipo es pequeño y el dominio es simple.
- No hay documentación de decisiones arquitectónicas — "siempre se hizo así".
- Hay mezcla de estilos: parte del sistema es layered, otra parte intenta ser hexagonal, sin consistencia.

### 🔴 Rojo — Arquitectura como problema

- Microservicios para un equipo de 3 personas sin CI/CD automatizado.
- "Big ball of mud": sin patrón reconocible. Todo llama a todo, sin capas ni fronteras.
- Event Sourcing para un CRUD. CQRS para una app con 10 usuarios.
- La arquitectura genera más problemas de los que resuelve (deploy complejo, debugging imposible, cambios que tocan 8 servicios).
- Nadie en el equipo puede explicar la arquitectura actual sin dibujar durante 30 minutos.

---

**Próximo capítulo**: la arquitectura define la estructura. Pero un sistema en producción necesita más que buena estructura — necesita **operaciones**. Capítulo 9: lo que mantiene vivo un producto cuando los usuarios duermen (y cuando no).
