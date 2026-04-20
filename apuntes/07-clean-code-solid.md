# Cap 7. Clean Code & SOLID para lectores de código

> *No necesitas escribir código limpio. Necesitas saber reconocerlo  
> — y saber cuándo lo que tienes delante no lo es.*

Este capítulo no es un curso de programación. Es una **guía de detección de olores**. Cuando abres código — generado por AI, escrito por tu equipo, o heredado de otro proyecto — hay señales que te dicen si ese código va a aguantar el paso del tiempo o si es una bomba de relojería con indentación bonita.

Los principios SOLID y las prácticas de clean code se inventaron para desarrolladores. Pero sus violaciones son **visibles para cualquiera que lea código con criterio**. Ese es tu objetivo: leer con criterio.

---

## 7.1 Clean Code: lo que se ve sin entender la lógica

Antes de entrar en principios abstractos, hay cosas que puedes evaluar con los ojos. No necesitas entender qué hace el algoritmo para saber si el código está cuidado.

### Nombres que revelan intención

La señal más inmediata de calidad es la nomenclatura. Compara:

```python
# Malo
def proc(d, t):
    if d > t:
        return True
    return False

# Bueno
def is_deadline_exceeded(due_date, today):
    return due_date > today
```

En el primer caso, necesitas leer todo el cuerpo para entender qué hace. En el segundo, el nombre de la función ya te lo dice. Si al escanear un archivo ves funciones como `handle()`, `process()`, `doStuff()`, `temp`, `data`, `result`… el código no se explica a sí mismo.

**Regla para el PM**: si necesitas que el desarrollador te explique qué hace una función porque el nombre no basta, ese nombre es malo. No es un problema de tu comprensión — es un problema de su código.

### Funciones pequeñas

Una función debería hacer **una cosa**. Si hace dos, son dos funciones. ¿Cómo lo detectas sin ser developer?

- **Longitud**: una función de 10-20 líneas es normal. Una de 100 es sospechosa. Una de 300 es un problema.
- **Niveles de indentación**: si ves `if` dentro de `for` dentro de `if` dentro de `try`… hay demasiada complejidad anidada.
- **La prueba del "Y"**: describe lo que hace la función. Si usas "Y" ("valida el input Y consulta la DB Y envía el email Y loggea el resultado"), hace demasiado.

### Comentarios: cuándo sobran, cuándo faltan

El código bien escrito necesita pocos comentarios. El nombre de la función, los nombres de las variables, y la estructura ya cuentan la historia.

- **Comentarios malos**: explican *qué* hace el código. `// Incrementa el contador en 1` sobre `counter += 1`. Obvio y redundante.
- **Comentarios buenos**: explican *por qué* se tomó una decisión. `// Usamos retry con backoff porque el servicio externo tiene rate limiting agresivo`.
- **Comentarios peligrosos**: los que dicen una cosa y el código hace otra. Esto pasa cuando alguien cambió el código pero no el comentario. Un comentario desactualizado es peor que ningún comentario.

### Formato y consistencia

No es estética — es comunicación. Un proyecto donde cada archivo tiene un estilo diferente (tabs vs spaces, camelCase vs snake_case, imports al principio en unos y en medio en otros) revela que:

- No hay linter configurado.
- No hay estándares de equipo.
- Probablemente no hay code reviews.

**Lo que buscas como PM**: ¿hay un `.eslintrc`, `ruff.toml`, `.prettierrc`, o equivalente en el proyecto? Si no hay ninguna herramienta de formato automático, la consistencia depende de la disciplina individual. Y la disciplina individual no escala.

---

## 7.2 Code smells: los olores que delatan problemas

Un **code smell** no es un bug. Es una señal de que algo *probablemente* está mal diseñado. Como PM, no necesitas diagnosticar el problema — necesitas detectar el olor y preguntar.

### Los olores más visibles

| Code Smell | Qué ves | Qué significa |
|------------|---------|---------------|
| **Funciones gigantes** | Una función de 200+ líneas | Hace demasiado. Difícil de testear y mantener. |
| **Clases Dios** | Un archivo de 1000+ líneas que lo hace todo | Violación flagrante de Single Responsibility. |
| **Duplicación** | El mismo bloque de código copy-pasteado en 3 sitios | Cuando haya que cambiar algo, se olvidarán de uno. Bug garantizado. |
| **Obsesión por primitivos** | Funciones que reciben 8 strings y 3 ints en vez de un objeto | Sin estructura. Frágil. Fácil confundir el orden de los parámetros. |
| **Feature envy** | Una función que usa más datos de *otra* clase que de la suya | La lógica está en el sitio equivocado. |
| **Cadenas de ifs** | `if tipo == "A" ... elif tipo == "B" ... elif tipo == "C" ...` (20 ramas) | Falta polimorfismo o un patrón strategy. Cada tipo nuevo requiere tocar esta función. |
| **Hardcoded values** | `if user.role == "admin"` o `timeout = 30000` sueltos en el código | Sin constantes ni config. Cambiar un valor requiere buscar en todo el codebase. |

### La pregunta del PM ante un code smell

No digas "hay un code smell en la línea 47". Di:

- "Veo que esta función tiene 200 líneas. ¿Es fácil de testear?"
- "Este bloque aparece en 3 archivos. ¿Qué pasa si hay que cambiar la lógica?"
- "Hay muchos strings hardcodeados. ¿Están centralizados en algún sitio?"

El objetivo no es demostrar que sabes de código. Es **hacer la pregunta que fuerza la reflexión**.

---

## 7.3 SOLID: cinco principios como cinco alarmas

SOLID son cinco principios de diseño orientado a objetos formulados por Robert C. Martin (Uncle Bob). No necesitas saber implementarlos. Necesitas saber **qué pasa cuando se violan** — porque las violaciones son visibles.

### S — Single Responsibility Principle (SRP)

**Una clase o módulo tiene una sola razón para cambiar.**

Si describes lo que hace un archivo con "Y" — "gestiona usuarios Y envía emails Y genera reportes Y habla con la API de pagos" — viola SRP. Cada una de esas responsabilidades debería vivir en su propio módulo.

| Señal de violación | Ejemplo |
|--------------------|---------|
| Archivo con 15+ imports de dominios distintos | Un service que importa el ORM, el cliente de email, el SDK de Stripe, y el logger |
| Una clase que cambia cada vez que hay un cambio en *cualquier* feature | Todo pasa por `UserManager` |
| Tests que requieren mockear 10 dependencias | Para testear una cosa, necesitas simular todo |

**Tu pregunta**: "Si mañana cambiamos el proveedor de email, ¿cuántos archivos hay que tocar?"

Si la respuesta es "solo uno" → SRP bien aplicado. Si la respuesta es "uf, varios" → hay acoplamiento.

### O — Open/Closed Principle (OCP)

**Abierto para extensión, cerrado para modificación.**

Añadir comportamiento nuevo no debería requerir modificar código existente. En la práctica, esto se traduce en: ¿puedes añadir un tipo nuevo de pago, un rol nuevo de usuario, o un formato nuevo de exportación sin tocar la lógica central?

| Señal de violación | Lo que ves |
|--------------------|------------|
| Cadenas de `if/elif/else` que crecen con cada feature | Cada tipo nuevo requiere añadir un `elif` |
| Un switch/case gigante en el centro de la lógica | Lo mismo, en otro lenguaje |
| Cada nuevo requisito toca los mismos 3 archivos | El código no está preparado para crecer |

**Tu pregunta**: "Si el cliente pide un cuarto tipo de notificación, ¿es añadir un archivo o modificar uno existente?"

### L — Liskov Substitution Principle (LSP)

**Las subclases deben poder sustituir a la clase padre sin romper nada.**

Este es el más técnico y el menos visible para un PM. Pero hay una señal clara de violación:

- **`instanceof` checks**: si ves código que dice "si es de tipo A haz esto, si es de tipo B haz otra cosa", la herencia está rota. Se supone que no deberías necesitar preguntar "¿qué tipo eres?" si la herencia está bien diseñada.

El ejemplo clásico: `Cuadrado extends Rectángulo`. Si cambiar el ancho de un cuadrado también cambia el alto (porque es un cuadrado), pero el código que usa `Rectángulo` no espera eso, tienes un bug sutil.

**Tu pregunta**: "¿Hay sitios donde el código comprueba el tipo concreto de un objeto para decidir qué hacer?"

### I — Interface Segregation Principle (ISP)

**Los clientes no deben depender de métodos que no usan.**

Mejor 3 interfaces pequeñas de 2 métodos que 1 interfaz gorda de 6. ¿Por qué? Porque si tu módulo solo necesita leer datos pero la interfaz le obliga a implementar también escritura, borrado y exportación… estás forzando complejidad innecesaria.

| Señal de violación | Lo que ves |
|--------------------|------------|
| Métodos vacíos o que lanzan `NotImplementedError` | La clase implementa una interfaz que no necesita |
| Una interfaz con 10+ métodos | Demasiado gorda. Varios roles mezclados. |

**Tu pregunta**: "¿Hay clases que implementan métodos que nunca usan?"

### D — Dependency Inversion Principle (DIP)

**Los módulos de alto nivel no dependen de los de bajo nivel. Ambos dependen de abstracciones.**

Esto conecta directamente con la Dependency Injection del capítulo 6. Si el service importa directamente `PostgresRepository` (implementación concreta), está acoplado. Si importa `Repository` (interfaz abstracta) y recibe la implementación concreta inyectada, está desacoplado.

| Señal de violación | Lo que ves |
|--------------------|------------|
| Imports de implementaciones concretas en los services | `from repositories.postgres import PostgresUserRepo` |
| Tests que necesitan una DB real | No se puede sustituir la dependencia |
| Cambiar de proveedor implica tocar la lógica de negocio | El service sabe demasiado sobre la infraestructura |

**Tu pregunta**: "¿Los tests de la lógica de negocio necesitan una base de datos corriendo?"

Si sí → DIP violado. La lógica de negocio debería ser testeable con mocks.

---

## 7.4 Tests como documentación

Un test bien escrito te dice **qué se supone que hace el código** sin necesidad de leer la implementación.

### La estructura AAA

Un buen test sigue el patrón **Arrange → Act → Assert**:

```python
def test_premium_user_gets_discount():
    # Arrange: preparar el escenario
    user = User(plan="premium")
    order = Order(amount=100)
    
    # Act: ejecutar la acción
    final_price = apply_discount(user, order)
    
    # Assert: verificar el resultado
    assert final_price == 80  # 20% descuento
```

Sin leer `apply_discount()`, ya sabes que un usuario premium recibe un 20% de descuento en pedidos. **El test es la especificación ejecutable.**

### Qué buscar como PM

- **¿Existen tests?** Parece obvio, pero muchos proyectos — especialmente vibecodeados — no tienen ninguno.
- **¿Los nombres de los tests son descriptivos?** `test_1`, `test_user`, `test_thing` no dicen nada. `test_expired_user_cannot_place_order` es una especificación.
- **¿Hay tests de la lógica de negocio (unitarios)?** No solo tests que llaman a la API completa (E2E).
- **¿Los tests se pueden correr fácilmente?** Un `npm test`, `pytest`, o `make test` documentado en el README.
- **¿Cuántos hay?** No hace falta perseguir 100% de cobertura. Pero si hay 0 tests en un proyecto con 50 rutas… no hay red de seguridad.

### La pirámide de tests

```
        /  E2E  \          ← Pocos. Lentos. Frágiles. Validan flujos completos.
       /----------\
      / Integración \      ← Medio. Verifican que los componentes encajan.
     /----------------\
    /    Unitarios      \  ← Muchos. Rápidos. Aislados. Testean lógica pura.
   /____________________\
```

Si un proyecto solo tiene tests E2E (o solo tiene tests que llaman al API completo), cualquier cambio interno puede romper los tests sin que el comportamiento real haya cambiado. Los tests unitarios de la capa de servicio son los más valiosos y los más baratos de mantener.

---

## 7.5 Deuda técnica: el concepto que necesitas dominar

La deuda técnica es la distancia entre **cómo está el código** y **cómo debería estar**. Como la deuda financiera: a veces tiene sentido asumirla (lanzar rápido para validar una hipótesis), pero si no la pagas, los intereses te comen.

### Tipos de deuda técnica

| Tipo | Ejemplo | Intención |
|------|---------|-----------|
| **Deliberada y prudente** | "Sabemos que esto no escala, pero necesitamos validar con 100 usuarios primero" | Consciente. Con plan de pago. |
| **Deliberada e imprudente** | "No tenemos tiempo para tests" | Consciente. Sin plan de pago. Peligrosa. |
| **Involuntaria y prudente** | "Aprendimos que había una forma mejor después de implementar" | Normal. Se paga en refactoring. |
| **Involuntaria e imprudente** | "No sabíamos que esto era un problema" | Ignorancia. La más cara. |

### Señales de deuda técnica acumulada

- Los cambios pequeños tardan mucho. "Solo es añadir un campo" se convierte en 3 días.
- Los bugs se arreglan y reaparecen en otro sitio.
- Nadie quiere tocar ciertos archivos ("no toques `legacy_handler.py`, nadie sabe cómo funciona").
- Los deploys dan miedo.
- Hay comentarios tipo `// TODO: fix this`, `// HACK`, `// temporary workaround` que llevan ahí meses.

### Tu rol como PM

No es tu trabajo pagar la deuda técnica. Es tu trabajo **saber que existe y negociar cuándo se paga**. Cada sprint debería tener un % dedicado a pagar deuda. Si no lo tiene, la velocidad del equipo disminuirá progresivamente. No es una opinión — es una ley de la ingeniería de software tan fiable como la gravedad.

**La pregunta clave**: "¿Qué porcentaje del sprint dedicamos a deuda técnica vs features nuevas?"

Si la respuesta es "0%" → la deuda se acumula invisiblemente.
Si la respuesta es "no tenemos deuda" → o es mentira, o el proyecto tiene 2 semanas de vida.

---

## Traffic Light: Clean Code & SOLID 🟢🟡🔴

### 🟢 Verde — Código saludable

- Nombres descriptivos en funciones, variables y clases.
- Funciones cortas (< 30 líneas típicamente). Una función, una responsabilidad.
- Linter/formatter configurado y activo (ESLint, Prettier, Ruff, Black).
- Tests unitarios de la lógica de negocio con nombres descriptivos.
- SOLID respetado: los services no saben de HTTP, las dependencias se inyectan, las interfaces son pequeñas.
- Deuda técnica identificada y con plan de pago (tickets en el backlog).

### 🟡 Amarillo — Funciona pero se degrada

- Nombres inconsistentes (mezcla de estilos, abreviaciones opacas).
- Funciones de 50-100 líneas. Hacen "casi una cosa".
- Hay linter pero no se aplica en CI — depende de la buena voluntad.
- Tests existen pero son frágiles, lentos, o solo E2E.
- Algunas violaciones SOLID evidentes: alguna God class, algún service acoplado a la DB.
- Deuda técnica reconocida informalmente pero sin tickets ni plan.

### 🔴 Rojo — Deuda crítica

- Nombres crípticos. Variables de una letra. Funciones llamadas `handler2` o `processData`.
- Funciones de 200+ líneas. Archivos de 1000+ líneas. Copy-paste por doquier.
- Sin linter. Sin formatter. Cada developer con su estilo.
- Sin tests. O con tests que nadie ejecuta porque "siempre fallan".
- SOLID inexistente: un archivo que maneja auth, DB, emails y logging.
- Deuda técnica negada o invisible. "No tenemos deuda, solo features pendientes."
- Comentarios `// TODO` de hace 6 meses. Hacks "temporales" que llevan un año.

---

**Próximo capítulo**: ya sabes cómo es una app bien hecha (cap. 6) y qué olores buscar en el código (cap. 7). Ahora vamos a subir de nivel: ¿cómo se organiza un sistema entero? Capítulo 8: Arquitectura — qué patrón para qué problema.
