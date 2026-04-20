# Cap 10. El Engineering Quality Score

> *Si no lo puedes medir, no lo puedes gestionar.  
> Y si no lo puedes gestionar, estás rezando.*

Los capítulos 6 a 9 te han dado los ojos para mirar un proyecto y detectar señales de salud o enfermedad: estructura, código, arquitectura, operaciones. Pero mirar sin medir es subjetivo. Este capítulo convierte todo eso en una **rúbrica numérica** — un scorecard que puedes aplicar a cualquier proyecto (tuyo, de tu equipo, vibecodeado con AI) y obtener un número que signifique algo.

No es un ejercicio académico. Es una herramienta de trabajo. Úsala para:

- **Evaluar el estado actual** de un proyecto antes de invertir más tiempo o dinero.
- **Negociar con el equipo**: "estamos en un 4/10 en observabilidad, necesitamos al menos un 6 antes de escalar."
- **Medir progreso**: "hace 3 meses estábamos en 38/100. Hoy estamos en 57/100."
- **Priorizar**: "¿qué dimensión nos da más retorno si la mejoramos?"

---

## 10.1 Las 8 dimensiones del Engineering Quality

La calidad de ingeniería no es una sola cosa. Son **8 dimensiones** que, juntas, te dicen si un proyecto está construido para sobrevivir o para romperse.

| # | Dimensión | Capítulo de referencia | Peso |
|---|-----------|----------------------|------|
| 1 | Estructura y organización del código | Cap 6 | 10% |
| 2 | Calidad de código (Clean Code & SOLID) | Cap 7 | 10% |
| 3 | Arquitectura | Cap 8 | 10% |
| 4 | Testing | Cap 7 (sec. 7.4) | 15% |
| 5 | Seguridad | Cap 5 + Cap 6 (sec. 6.4) | 15% |
| 6 | Observabilidad (logging, monitoring, tracing) | Cap 9 (sec. 9.4) | 15% |
| 7 | Operaciones y resiliencia | Cap 9 | 15% |
| 8 | CI/CD y documentación | — | 10% |
| | **Total** | | **100%** |

### Por qué estos pesos

- **Testing, Seguridad, Observabilidad y Operaciones tienen más peso (15% cada una)** porque son las que te protegen en producción. Un proyecto con código bonito pero sin tests, sin logging y sin error handling es un castillo de arena.
- **Estructura, Código y Arquitectura tienen 10% cada una** porque son importantes para la mantenibilidad a largo plazo, pero un proyecto puede funcionar correctamente en producción con una estructura imperfecta.
- **CI/CD y documentación tiene 10%** porque es el multiplicador: sin CI/CD, todas las demás mejoras son manuales y frágiles.

Los pesos son ajustables. Si tu contexto tiene requisitos regulatorios fuertes, sube Seguridad. Si es un MVP de validación, baja Arquitectura. Lo importante es que **los pesos reflejen tus prioridades reales**, no las teóricas.

---

## 10.2 La escala: 0 a 3 por dimensión

Cada dimensión se puntúa de **0 a 3**:

| Puntuación | Significado | Color |
|------------|-------------|-------|
| **0** | Inexistente o peligroso | 🔴 |
| **1** | Mínimo vital — funciona pero frágil | 🟡 |
| **2** | Sólido — cubre los casos importantes | 🟢 |
| **3** | Excelente — best practices, proactivo | 🟢🟢 |

La puntuación máxima ponderada es **100 puntos**. Pero en la práctica, lo que importa no es el número absoluto sino:

- **¿Hay algún 0?** Un solo 0 es una alerta roja, independientemente del total.
- **¿Las dimensiones críticas están por encima de 1?** Testing, Seguridad, Observabilidad y Operaciones en 0 o 1 significan que el proyecto no está listo para producción real.
- **¿La tendencia es ascendente?** Un 45/100 que era 30/100 hace un mes es mejor que un 60/100 que era 70/100.

---

## 10.3 Rúbrica detallada: qué evaluar en cada dimensión

### Dimensión 1: Estructura y organización (10%)

*Referencia: capítulo 6*

| 0 — Inexistente | 1 — Mínimo | 2 — Sólido | 3 — Excelente |
|-----------------|------------|------------|---------------|
| Todo en 1-2 archivos gigantes. Sin carpetas. Sin separación. | Hay carpetas pero las responsabilidades están mezcladas. Algunos handlers hacen todo. | Capas separadas (routes, controllers/handlers, services, repositories). DTOs de entrada y salida. | Capas limpias con DI. Request context implementado. Entry point delgado con middlewares registrados. `.env.example` presente. |

**Pregunta rápida**: "¿Puedo entender la estructura del proyecto mirando solo las carpetas y nombres de archivo?"

---

### Dimensión 2: Calidad de código (10%)

*Referencia: capítulo 7*

| 0 — Inexistente | 1 — Mínimo | 2 — Sólido | 3 — Excelente |
|-----------------|------------|------------|---------------|
| Nombres crípticos. Funciones de 200+ líneas. Copy-paste. Sin linter. | Nombres razonables pero inconsistentes. Funciones largas. Sin linter configurado. | Nombres claros. Funciones < 30 líneas. Linter activo. SOLID mayormente respetado. | Nombres excelentes. Funciones cortas y enfocadas. Linter en CI. SOLID. Deuda técnica en backlog con plan. |

**Pregunta rápida**: "¿Puedo leer una función cualquiera y entender qué hace sin contexto adicional?"

---

### Dimensión 3: Arquitectura (10%)

*Referencia: capítulo 8*

| 0 — Inexistente | 1 — Mínimo | 2 — Sólido | 3 — Excelente |
|-----------------|------------|------------|---------------|
| Big ball of mud. Todo llama a todo. Sin patrón reconocible. | Hay un patrón implícito pero no documentado ni respetado consistentemente. | Patrón claro (layered, hexagonal, etc.) proporcional al problema. Fronteras respetadas. | Patrón documentado (ADRs). Fronteras claras. Lógica de negocio testeable aislada. Decision tree aplicado conscientemente. |

**Pregunta rápida**: "¿Puede el equipo explicar la arquitectura en 2 minutos y decir *por qué* se eligió?"

---

### Dimensión 4: Testing (15%)

*Referencia: capítulo 7, sección 7.4*

| 0 — Inexistente | 1 — Mínimo | 2 — Sólido | 3 — Excelente |
|-----------------|------------|------------|---------------|
| Sin tests. Cero. | Algunos tests pero solo E2E o happy path. No se ejecutan regularmente. | Tests unitarios de la lógica de negocio + tests de integración. Se ejecutan en CI. Nombres descriptivos. | Pirámide completa. Edge cases cubiertos. Tests como documentación. Cobertura de lógica de negocio > 80%. Tests de contrato si hay servicios. |

**Pregunta rápida**: "Si cambio una regla de negocio, ¿hay un test que se rompa y me avise?"

---

### Dimensión 5: Seguridad (15%)

*Referencia: capítulos 5 y 6*

| 0 — Inexistente | 1 — Mínimo | 2 — Sólido | 3 — Excelente |
|-----------------|------------|------------|---------------|
| Sin validación de input. Secrets hardcodeados. Sin auth. Sin HTTPS. | Auth básica. Validación parcial. Secrets en `.env` (no en código). HTTPS en producción. | Auth con tokens (JWT/OAuth). Validación completa con schemas. Secrets en env vars. CORS configurado. Rate limiting. | Auth robusto. OWASP Top 10 revisado. Security headers. Secrets en vault. Dependency scanning. Input sanitization completa. |

**Pregunta rápida**: "¿Qué pasa si alguien manda un JSON malformado, un SQL injection, o un token expirado?"

---

### Dimensión 6: Observabilidad (15%)

*Referencia: capítulo 9, sección 9.4*

| 0 — Inexistente | 1 — Mínimo | 2 — Sólido | 3 — Excelente |
|-----------------|------------|------------|---------------|
| Sin logs. Sin métricas. "Nos enteramos por Twitter." | `console.log` / `print` sueltos. Sin estructura. Sin métricas. | Logging estructurado (JSON). Request ID. Métricas básicas (latencia, error rate). Dashboard visible. | Los 3 pilares: logs estructurados + métricas con alertas + tracing distribuido. Alertas con criterio (sin fatigue). Runbooks. |

**Pregunta rápida**: "Si un usuario reporta que la app le fue lenta ayer a las 3 PM, ¿cuánto tardamos en saber por qué?"

---

### Dimensión 7: Operaciones y resiliencia (15%)

*Referencia: capítulo 9*

| 0 — Inexistente | 1 — Mínimo | 2 — Sólido | 3 — Excelente |
|-----------------|------------|------------|---------------|
| Sin error handler global. Sin health checks. Deploys que rompen cosas. | Error handler global. Health check básico. Config separada del código. | Error handling consistente. Graceful shutdown. Liveness + readiness. Circuit breakers. Feature flags. Idempotencia en ops críticas. | Todo lo anterior + zero-downtime deploys. Retry con backoff + jitter. Degradación elegante. Runbooks. |

**Pregunta rápida**: "¿Qué pasa si el servicio de pagos se cae a las 3 AM un domingo?"

---

### Dimensión 8: CI/CD y documentación (10%)

| 0 — Inexistente | 1 — Mínimo | 2 — Sólido | 3 — Excelente |
|-----------------|------------|------------|---------------|
| Deploy manual por FTP/SSH. Sin README. Sin CI. | README existe pero desactualizado. Deploy con script manual. Sin CI. | CI que ejecuta linter + tests en cada PR. README actualizado con setup. `.env.example`. Deploy automatizado. | CI/CD completo: lint → test → build → deploy automático. README completo. ADRs. API documentada (OpenAPI). Onboarding < 30 min. |

**Pregunta rápida**: "¿Cuánto tarda un developer nuevo en tener el proyecto corriendo en su máquina?"

---

## 10.4 La Scorecard: template para usar

```
┌──────────────────────────────────────────────────────────────────┐
│              ENGINEERING QUALITY SCORECARD                        │
│              Proyecto: _______________                            │
│              Fecha: _______________                               │
│              Evaluador: _______________                           │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  #  Dimensión                    Peso    Score(0-3)   Ponderado  │
│  ── ─────────────────────────    ────    ─────────    ─────────  │
│  1  Estructura y organización    10%     [ _ ]        ___        │
│  2  Calidad de código            10%     [ _ ]        ___        │
│  3  Arquitectura                 10%     [ _ ]        ___        │
│  4  Testing                      15%     [ _ ]        ___        │
│  5  Seguridad                    15%     [ _ ]        ___        │
│  6  Observabilidad               15%     [ _ ]        ___        │
│  7  Operaciones y resiliencia    15%     [ _ ]        ___        │
│  8  CI/CD y documentación        10%     [ _ ]        ___        │
│                                                                  │
│  TOTAL (sobre 100):                                  ___         │
│                                                                  │
│  Cálculo: (score / 3) x peso x 100, sumado                      │
│                                                                  │
├──────────────────────────────────────────────────────────────────┤
│  ALERTAS ROJAS (cualquier dimensión en 0):                       │
│  ____________________________________________________________    │
│                                                                  │
│  TOP 3 MEJORAS PRIORITARIAS:                                     │
│  1. ________________________________________________________    │
│  2. ________________________________________________________    │
│  3. ________________________________________________________    │
│                                                                  │
│  PRÓXIMA REVISIÓN: _______________                               │
└──────────────────────────────────────────────────────────────────┘
```

### Cómo calcular el ponderado

Para cada dimensión:

```
Ponderado = (Score / 3) x Peso x 100
```

Ejemplo: Testing con score 2 y peso 15%:

```
(2 / 3) x 0.15 x 100 = 10.0 puntos
```

La suma de todos los ponderados da el **EQ Score total** (máximo teórico: 100).

---

## 10.5 Ejemplo: evaluando un proyecto vibecodeado

Imagina que evalúas un proyecto que vibecodeaste con AI en Replit. Es un MVP funcional con 10 rutas, auth básica, y una base de datos SQLite.

| # | Dimensión | Score | Justificación | Ponderado |
|---|-----------|-------|---------------|-----------|
| 1 | Estructura | 2 | Carpetas separadas. Routes, handlers, schemas. Pero no hay services — los handlers hacen lógica y DB. | 6.7 |
| 2 | Calidad de código | 1 | Nombres razonables pero funciones largas. Sin linter. Algo de duplicación. | 3.3 |
| 3 | Arquitectura | 1 | Layered implícito pero no limpio. No hay decisión consciente documentada. | 3.3 |
| 4 | Testing | 0 | Sin tests. | 0.0 |
| 5 | Seguridad | 1 | Auth con JWT. Validación parcial (Pydantic en algunos endpoints). Secrets en `.env`. Sin rate limiting. | 5.0 |
| 6 | Observabilidad | 0 | `print()` sueltos. Sin logging estructurado. Sin métricas. | 0.0 |
| 7 | Operaciones | 1 | Hay error handling básico. Sin graceful shutdown. Sin circuit breakers. Config en `.env`. | 5.0 |
| 8 | CI/CD y docs | 1 | README básico. Sin CI. Deploy manual en Replit. | 3.3 |
| | **TOTAL** | | | **26.7 / 100** |

### Diagnóstico

- **Dos ceros** (Testing y Observabilidad): alertas rojas. Sin tests, cualquier cambio es una ruleta. Sin observabilidad, si algo falla en producción, no te enteras.
- **Score 26.7/100**: un MVP funcional pero no listo para producción real ni para escalar.
- **Top 3 mejoras por ROI**:
  1. **Testing (0 → 1)**: añadir tests unitarios a la lógica de negocio más crítica. Impacto: +5 puntos.
  2. **Observabilidad (0 → 1)**: añadir logging estructurado y un request ID. Impacto: +5 puntos.
  3. **Seguridad (1 → 2)**: completar validación en todos los endpoints, añadir rate limiting. Impacto: +5 puntos.

Con esas 3 mejoras: **26.7 → ~42/100**. Aún no es producción seria, pero ya no es arena.

---

## 10.6 Rangos de interpretación

| Rango | Nivel | Significado |
|-------|-------|-------------|
| **0-25** | 🔴 Prototipo | Funciona en demo. No es software — es un boceto con electricidad. |
| **26-45** | 🟡 MVP frágil | Puede servir para validar una hipótesis con usuarios limitados. No escales aquí. |
| **46-65** | 🟡 Producción temprana | Usable con usuarios reales pero con riesgos conocidos. Monitoriza de cerca. |
| **66-80** | 🟢 Producción sólida | El proyecto tiene fundamentos serios. Puede escalar con confianza. |
| **81-100** | 🟢🟢 Excelencia | Best practices en todas las dimensiones. Raro fuera de equipos maduros con años de inversión. |

### Notas sobre los rangos

- **Un 100 no existe en la práctica.** Siempre hay algo que mejorar. Si alguien te dice que está en 100, no ha evaluado con rigor.
- **Un 50 es respetable para un proyecto con 6 meses de vida.** No compares un MVP de 3 meses con un producto de 5 años.
- **Lo que importa es la tendencia y los ceros.** Un 40 con cero dimensiones en 0 es más sano que un 55 con un 0 en Seguridad.

---

## 10.7 Cómo usar el EQ Score en tu día a día

### Como PM en un equipo

1. **Haz la evaluación inicial** con el tech lead. No en solitario — necesitas su input para las dimensiones más técnicas.
2. **Comparte el resultado** con el equipo. Sin drama. Es una foto, no un juicio.
3. **Acuerda las 3 mejoras prioritarias** para el próximo trimestre.
4. **Re-evalúa cada 2-3 meses**. Celebra las mejoras. Investiga las regresiones.
5. **Usa el score en roadmap planning**: "no podemos lanzar la feature X hasta que Testing esté al menos en 2."

### Como vibecoder evaluando tu propio proyecto

1. **Sé honesto.** Nadie te está juzgando. El score es para ti.
2. **No intentes llegar a 100.** Intenta eliminar los ceros y subir las dimensiones más débiles a 1 o 2.
3. **Prioriza por impacto en producción**: Testing y Observabilidad son las que más retorno dan en un proyecto vibecodeado.
4. **Pide a la AI que te ayude**: "Evalúa mi proyecto contra esta rúbrica" es un prompt poderoso.

### Como evaluador de proyectos ajenos

1. **Haz la auditoría de 5 minutos** (capítulo 6, sección 6.6) para una primera impresión.
2. **Puntúa cada dimensión** con la rúbrica.
3. **Presenta el resultado** como diagnóstico, no como veredicto. "El proyecto está en 35/100, con dos alertas rojas en Testing y Observabilidad. Mis recomendaciones son..."

---

## 10.8 Las trampas del scoring

### Trampa 1: Gaming the metric

Si el score se convierte en un KPI del equipo, la gente optimizará para subir el número, no para mejorar realmente. Añadir tests vacíos que no testean nada. Configurar un linter que nadie sigue. Documentación que nadie lee.

**Antídoto**: el score es una herramienta de conversación, no un KPI de performance review.

### Trampa 2: Falsa precisión

Un score de 47.3 no es más preciso que "estamos entre 45 y 50". La rúbrica tiene subjetividad inherente. No discutas si una dimensión es un 1 o un 2 — discute **qué hay que mejorar**.

**Antídoto**: redondea. Usa rangos. Enfócate en las acciones, no en el decimal.

### Trampa 3: Comparar proyectos incomparables

Un MVP de 2 meses no debería compararse con un producto de 5 años. Un proyecto de 1 persona no debería compararse con uno de 20.

**Antídoto**: compara un proyecto **consigo mismo en el tiempo**. Esa es la métrica que importa.

### Trampa 4: Ignorar el contexto

Un 0 en Testing puede ser aceptable en un prototipo de 1 semana que estás usando para validar una idea. No es aceptable en un producto con 1000 usuarios que cobra dinero. Los pesos y las expectativas cambian con la fase del producto.

**Antídoto**: ajusta los pesos a tu contexto. Y revísalos cuando el contexto cambie.

---

## Cierre: el Engineering Quality Score como brújula

El EQ Score no te dice si tu producto es bueno. Te dice si tu producto está **construido para durar**. Un producto con un EQ Score de 30 puede ser un éxito comercial (muchos MVPs lo son). Pero si quieres escalar, iterar, mantener, y dormir tranquilo, necesitas subir ese número.

La belleza de esta rúbrica es que es **accionable**. No te dice "mejora la calidad" (vago). Te dice "tu Testing está en 0, tus Operaciones en 1, y tu Observabilidad en 0. Si subes esas tres dimensiones a 2, pasas de 27 a 55 y tu producto puede sobrevivir en producción."

Eso no es ingeniería abstracta. Eso es **gestión de producto con fundamento técnico**.

---

**Fin de la Parte II.** Ahora tienes el mapa completo del Engineering Quality: cómo se ve una app bien hecha (cap 6), qué olores buscar en el código (cap 7), qué patrón de arquitectura usar (cap 8), qué necesita un producto en producción (cap 9), y cómo medir todo eso con un número (cap 10). La Parte III te llevará al otro lado de la moneda: Product Quality — donde la ingeniería se encuentra con el usuario.
