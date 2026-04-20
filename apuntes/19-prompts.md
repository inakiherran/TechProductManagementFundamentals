# Cap 19. Prompts que funcionan (y por qué)

## Por qué la mayoría de prompts producen código mediocre

Un prompt vago produce código vago. "Hazme un endpoint para crear usuarios" genera algo que funciona en el happy path y se desmorona en todo lo demás. No porque la AI sea incapaz, sino porque no le diste suficiente contexto para hacer algo mejor.

Los prompts que funcionan comparten tres propiedades:

- **Contexto explícito**: le dices a la AI qué existe ya, qué stack usas, qué convenciones seguir.
- **Alcance acotado**: un prompt, una tarea. No "hazme la app entera", sino "añade validación a este endpoint".
- **Criterio de éxito**: le dices cómo debería verse el resultado. "Quiero que los errores devuelvan JSON con formato `{ error, message, detail }`" es mejor que "maneja los errores bien".

Este capítulo es una biblioteca de prompts organizados por tarea. No son plantillas rígidas — son patrones. Adáptalos a tu proyecto, tu stack, y tu nivel de detalle.

---

## 1. Scaffolding: arrancar un proyecto

**Cuándo**: al inicio, cuando quieres la estructura base.

```
Crea la estructura base para una API REST con [stack: ej. Express + TypeScript + PostgreSQL].

Necesito:
- Estructura de carpetas separada por responsabilidad (routes, services, db)
- Un modelo de datos con estas entidades: [lista de entidades con campos y relaciones]
- Endpoints CRUD básicos para cada entidad
- Validación de input con [Zod / Pydantic / etc.]
- Error handler global que devuelva { error, message, detail }
- Variables de entorno para DB connection y puerto

NO incluyas: autenticación, tests, ni frontend. Eso viene después.
```

**Por qué funciona**: define el stack, el modelo de datos, y lo que NO quieres. La AI no tendrá que adivinar nada.

---

## 2. Code review: revisar lo que ya existe

**Cuándo**: después de que la AI (o tú) generó código y quieres una segunda opinión.

```
Revisa este código como si fueras un senior engineer haciendo code review.

Busca específicamente:
1. Validación de input — ¿se valida todo lo que llega del cliente?
2. Error handling — ¿hay try/catch donde debería? ¿Los errores son informativos?
3. Seguridad — ¿hay secrets hardcodeados, SQL injection, o CORS abierto?
4. Estructura — ¿hay separation of concerns o está todo acoplado?
5. Valores hardcodeados — ¿hay magic numbers o URLs de localhost?

Para cada problema que encuentres, dime:
- Qué es y por qué importa
- Severidad (crítico / importante / menor)
- Cómo arreglarlo (código concreto)

[pegar código o indicar archivos]
```

**Por qué funciona**: le das los ejes exactos de evaluación (los mismos del capítulo 17). Sin esta guía, la AI tiende a decir "el código se ve bien" o a enfocarse en estilo cosmético.

---

## 3. Debugging: encontrar por qué algo no funciona

**Cuándo**: algo falla y no sabes por qué.

```
Tengo un bug: [descripción del comportamiento observado vs esperado].

Contexto:
- Stack: [framework, lenguaje, DB]
- El error ocurre cuando: [pasos para reproducir]
- Lo que he probado: [lo que ya intentaste]
- Logs relevantes: [si los tienes]

Necesito que:
1. Identifiques la causa raíz (no un parche superficial)
2. Me expliques POR QUÉ falla, no solo cómo arreglarlo
3. Me digas si el fix puede romper algo más
```

**Por qué funciona**: "por qué falla" fuerza a la AI a razonar sobre la causa raíz en vez de proponerte el primer `try/catch` que se le ocurra. Incluir lo que ya probaste evita que te sugiera lo mismo.

---

## 4. Refactoring: mejorar sin romper

**Cuándo**: el código funciona pero la estructura es mala.

```
Necesito refactorizar [archivo/módulo] sin cambiar el comportamiento externo.

Problemas actuales:
- [ej. Todo está en un solo archivo de 500 líneas]
- [ej. La lógica de negocio está mezclada con el acceso a datos]
- [ej. Hay código duplicado en 3 endpoints]

Quiero que el resultado tenga:
- Separación en [N] archivos por responsabilidad
- Funciones de lógica pura que se puedan testear sin DB
- Nombres descriptivos (no handle1, handle2)

IMPORTANTE: no añadas features nuevas. Solo reorganiza.
```

**Por qué funciona**: el "sin cambiar comportamiento" y el "no añadas features" son críticos. Sin esa restricción, la AI aprovechará el refactor para "mejorar" cosas que no le pediste, introduciendo bugs nuevos.

---

## 5. Security audit: buscar vulnerabilidades

**Cuándo**: antes de exponer tu app a usuarios reales.

```
Haz una auditoría de seguridad de este proyecto. Revisa:

1. Autenticación: ¿los endpoints protegidos verifican la sesión? ¿Puede un usuario acceder a datos de otro?
2. Input: ¿se sanitiza todo? ¿Hay riesgo de SQL injection o XSS?
3. Secrets: ¿hay API keys, passwords, o tokens en el código fuente?
4. CORS: ¿está configurado correctamente o permite cualquier origen?
5. Exposición de datos: ¿algún endpoint devuelve campos que no debería (password hash, emails de otros usuarios)?
6. Rate limiting: ¿los endpoints de escritura tienen límites?

Para cada hallazgo, clasifica como:
- 🔴 Crítico (exploitable ahora)
- 🟡 Importante (riesgo real si se expone)
- 🟢 Mejora (buena práctica pendiente)

[indicar archivos o pegar código]
```

**Por qué funciona**: sin los 6 ejes específicos, la AI tiende a hacer una revisión superficial. La clasificación por severidad te ayuda a priorizar.

---

## 6. Architecture doc: documentar lo que existe

**Cuándo**: cuando tu proyecto ya tiene sustancia y necesitas un documento de referencia para futuras sesiones.

```
Analiza el código de este proyecto y genera un architecture doc que incluya:

1. Qué hace la app (en una frase)
2. Estructura de carpetas y qué hace cada parte
3. Modelo de datos: tablas/entidades, campos, relaciones
4. Endpoints de API: ruta, método, qué hace, qué recibe, qué devuelve
5. Flujos principales del usuario
6. Qué existe vs qué está planificado pero no implementado
7. Deuda técnica conocida y naming inconsistencies

Sé exhaustivo y preciso. Si algo no está claro en el código, márcalo como [UNCLEAR] en vez de inventar.
```

**Por qué funciona**: el punto 6 (lo que existe vs lo planificado) y el 7 (deuda) son lo que convierte un doc genérico en un documento realmente útil. Y la instrucción de marcar `[UNCLEAR]` previene que la AI rellene huecos con ficción.

---

## 7. Test generation: crear tests para código existente

**Cuándo**: tienes lógica importante sin tests.

```
Genera tests unitarios para [función/módulo].

Contexto:
- Framework de testing: [Vitest / pytest / Jest]
- La función hace: [descripción breve]
- Inputs válidos: [ejemplos]
- Edge cases que me preocupan: [lista]

Quiero:
- Tests para el happy path
- Tests para cada edge case
- Tests para inputs inválidos (qué pasa con null, string vacío, número negativo)
- Nombres de test descriptivos (no "test1", "test2")
- Estructura AAA (Arrange, Act, Assert)

NO mockees la base de datos a menos que sea necesario. Si la función es pura, no necesita mocks.
```

**Por qué funciona**: listar los edge cases explícitamente es clave. Si no los listas, la AI generará tests triviales que solo cubren el happy path — exactamente los tests que menos valor aportan.

---

## Prompt library: referencia rápida

```markdown
## Prompts para vibecoders — Quick Reference

### Arrancar proyecto
"Crea estructura base para [stack] con estas entidades: [...]. 
Separación por responsabilidad. Validación con [lib]. Error handler global."

### Revisar código
"Revisa como senior engineer. Busca: validación, error handling, 
seguridad, estructura, hardcoded values. Severidad por hallazgo."

### Debuggear
"Bug: [observado vs esperado]. Ya probé: [...]. 
Dame causa raíz, no parche. Explica por qué falla."

### Refactorizar
"Refactoriza [esto] sin cambiar comportamiento externo. 
Separa por responsabilidad. No añadas features."

### Auditar seguridad
"Audita: auth, input, secrets, CORS, data exposure, rate limiting. 
Clasifica: 🔴 crítico / 🟡 importante / 🟢 mejora."

### Documentar
"Genera architecture doc: qué hace, estructura, modelo de datos, 
endpoints, flujos, qué falta, deuda técnica. Marca [UNCLEAR] si dudas."

### Generar tests
"Tests para [función] con [framework]. Happy path + edge cases + 
inputs inválidos. Nombres descriptivos. Estructura AAA."
```

Los prompts no son magia. Son la interfaz entre tu criterio y la capacidad de la AI. Cuanto más específico es el prompt, menos trabajo de revisión necesitas después. Y la revisión — como vimos en el capítulo 17 — es donde vive la calidad real.

---

*Esto cierra la Parte IV. Con el template del capítulo 16, la checklist del 17, el caso real del 18, y esta biblioteca de prompts, tienes un toolkit completo para vibecodear con criterio, no con fe ciega.*
