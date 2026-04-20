# Cap 14. El Product Quality Score

---

## De la intuición a la rúbrica

En los tres capítulos anteriores hemos construido un marco conceptual: qué es Product Quality (cap 11), cómo funcionan las decisiones de producto como sistema (cap 12), y cómo conocer al usuario sin autoengañarte (cap 13). Todo eso está bien. Pero un marco conceptual que no se traduce en algo medible es filosofía, no herramienta.

Este capítulo es la herramienta.

El Product Quality Score (PQS) es una rúbrica autoevaluable. Su ambición es la misma que la del Engineering Quality Score del capítulo 10, pero en el plano de las decisiones de producto. No mide si el código es limpio — mide si las decisiones que el producto toma frente al usuario son coherentes, completas y comunicativas.

Algunas advertencias antes de empezar:

- **No es una métrica objetiva.** Es una evaluación heurística. Dos PMs evaluando el mismo producto llegarán a puntuaciones ligeramente diferentes. Eso está bien. El valor no está en el número absoluto, sino en la conversación que genera y en la evolución a lo largo del tiempo.
- **No es un examen que se aprueba o se suspende.** Es un diagnóstico. Un score bajo no significa que tu producto sea malo — significa que sabes dónde trabajar.
- **Se evalúa periódicamente, no una vez.** El PQS de hoy no es el de dentro de tres meses. Los productos cambian, los usuarios cambian, las expectativas cambian.

---

## Las siete dimensiones del PQS

La rúbrica se organiza en siete dimensiones. Cada una cubre un aspecto distinto de la Product Quality. Juntas, forman un mapa completo de la salud del producto desde la perspectiva del usuario.

### 1. Coherencia de flujos

¿Los flujos del producto siguen patrones consistentes? ¿Las mismas acciones se comportan igual en todas partes?

| Nivel | Descripción |
|-------|-------------|
| 🔴 **1 — Caótico** | Cada módulo funciona con sus propias reglas. El usuario no puede predecir cómo se comportará una sección nueva basándose en lo que ya conoce. Patrones de confirmación, navegación y acciones varían sin razón. |
| 🟡 **2 — Irregular** | Hay patrones dominantes, pero con excepciones notables. Algunos flujos siguen convenciones; otros son idiosincráticos. El usuario "casi siempre" puede predecir, pero se lleva sorpresas. |
| 🟢 **3 — Consistente** | Los flujos siguen patrones claros y repetibles. Las excepciones son deliberadas, documentadas y justificadas. El usuario desarrolla un modelo mental fiable. |

**Cómo evaluarlo**: recorre los 5 flujos más importantes de tu producto. ¿Usan el mismo patrón de confirmación? ¿La navegación es predecible? ¿Los botones de acción primaria están siempre en el mismo sitio? Cada inconsistencia injustificada resta un punto.

### 2. Edge cases y estados límite

¿Qué pasa en los márgenes? ¿Los estados vacíos, los errores, los límites y las excepciones están diseñados?

| Nivel | Descripción |
|-------|-------------|
| 🔴 **1 — Sin cubrir** | Los empty states son pantallas en blanco. Los errores muestran mensajes genéricos o códigos técnicos. No se ha pensado qué pasa con 0 elementos, con 10.000, o con datos inesperados. |
| 🟡 **2 — Parcialmente cubierto** | Los flujos principales tienen estados diseñados (empty states, errores). Pero los secundarios caen en defaults genéricos. Hay caminos que "no deberían pasar" pero que nadie ha verificado. |
| 🟢 **3 — Diseñado** | Cada estado del producto tiene un diseño intencionado. Los empty states guían al usuario. Los errores explican qué pasó y qué hacer. Los límites son visibles antes de alcanzarlos. Los edge cases conocidos tienen respuesta. |

**Cómo evaluarlo**: abre tu producto como si fuera la primera vez. ¿Qué ves con 0 datos? Ahora provoca un error. ¿El mensaje te ayuda? Introduce datos extremos (nombres muy largos, caracteres especiales, cantidades fuera de rango). ¿El producto maneja o se rompe?

### 3. Onboarding y primera experiencia

¿Un usuario nuevo puede entender el producto y obtener valor sin ayuda externa?

| Nivel | Descripción |
|-------|-------------|
| 🔴 **1 — Abandonado** | No hay onboarding. El usuario nuevo ve la misma pantalla que un veterano. No hay guía, no hay contextualización, no hay "primer paso sugerido". El time-to-value es largo o indefinido. |
| 🟡 **2 — Básico** | Hay algún tipo de guía (tutorial, tooltips, email de bienvenida), pero es genérica, no contextual, o se puede saltear sin alternativa. El usuario puede llegar a obtener valor, pero necesita esfuerzo. |
| 🟢 **3 — Guiado** | La primera experiencia está diseñada como un flujo propio. El producto detecta que es un usuario nuevo y adapta la interfaz. Hay un camino claro hacia el primer momento de valor. El usuario sabe qué hacer sin leer documentación. |

**Cómo evaluarlo**: crea una cuenta nueva (o pide a alguien que no conoce el producto que lo haga). Mide: ¿cuánto tarda en hacer algo útil? ¿Cuántas veces se queda "perdido"? ¿El producto le dice qué hacer a continuación?

### 4. Error states y recuperación

Cuando algo sale mal, ¿el producto ayuda o abandona?

| Nivel | Descripción |
|-------|-------------|
| 🔴 **1 — Hostil** | Los errores son técnicos ("Error 500", "Something went wrong"), sin explicación ni salida. Los datos del formulario se pierden al fallar. No hay forma de saber qué pasó ni cómo corregirlo. |
| 🟡 **2 — Informativo** | Los errores dicen qué pasó en lenguaje humano, pero no siempre sugieren qué hacer. La recuperación es posible pero requiere que el usuario adivine el siguiente paso. Los datos no siempre se preservan. |
| 🟢 **3 — Orientador** | Los errores explican qué pasó, por qué, y qué puede hacer el usuario. Los datos del formulario se preservan. Las acciones destructivas tienen confirmación y, donde es posible, deshacer. El producto anticipa errores comunes y los previene. |

**Cómo evaluarlo**: provoca tres tipos de error — validación (datos incorrectos), servidor (desconecta la red), y lógica de negocio (intenta algo no permitido). ¿Qué mensaje ves? ¿Puedes recuperarte sin empezar de cero?

### 5. Copy y comunicación

¿El texto del producto informa, orienta y dice la verdad?

| Nivel | Descripción |
|-------|-------------|
| 🔴 **1 — Negligente** | Los textos son inconsistentes (misma acción, diferentes nombres). Hay placeholders de desarrollo visibles. Los mensajes importantes son genéricos o inexistentes. El vocabulario del producto no tiene estándar. |
| 🟡 **2 — Funcional** | Los textos cumplen su función básica (se entiende qué hace cada botón). Pero el tono es inconsistente, hay sinónimos accidentales, y los mensajes de feedback son más decorativos que informativos. |
| 🟢 **3 — Intencionado** | El producto tiene un vocabulario consistente. El copy informa (no solo decora). Los mensajes de feedback incluyen contexto y próximos pasos. Las restricciones se comunican antes de que el usuario las choque. Hay una voz reconocible. |

**Cómo evaluarlo**: lee todos los textos de un flujo completo como si fuera prosa. ¿Suena como una sola voz? ¿Hay términos que cambian sin razón? ¿Los mensajes de confirmación y error le dicen al usuario lo que necesita saber?

### 6. Accesibilidad y robustez

¿El producto funciona para usuarios con diferentes capacidades, dispositivos y contextos?

| Nivel | Descripción |
|-------|-------------|
| 🔴 **1 — Frágil** | Solo funciona en el escenario ideal: un navegador específico, pantalla grande, conexión rápida, usuario sin discapacidad. Fuera de eso, la experiencia se degrada severamente o se rompe. |
| 🟡 **2 — Razonable** | Funciona en los escenarios principales (navegadores modernos, pantallas de escritorio y móvil). Hay problemas conocidos en algunos contextos pero no bloquean. La accesibilidad básica (contraste, navegación por teclado) es parcial. |
| 🟢 **3 — Inclusivo** | El producto funciona correctamente en una amplia variedad de contextos. La accesibilidad cumple al menos WCAG 2.1 nivel A. El rendimiento es aceptable en conexiones lentas. El diseño es responsive y funcional, no solo visible, en diferentes dispositivos. |

**Cómo evaluarlo**: usa tu producto solo con teclado. Activa un lector de pantalla en una página clave. Abre la app en el móvil. Simula una conexión 3G. ¿Cuántos flujos sobreviven?

### 7. Alineación con el Job to Be Done

¿El producto resuelve lo que el usuario realmente necesita, o resuelve lo que el equipo cree que necesita?

| Nivel | Descripción |
|-------|-------------|
| 🔴 **1 — Desconectado** | No hay evidencia de que el equipo haya hablado con usuarios reales. Las features se priorizan por intuición interna, demandas de stakeholders, o imitación de competidores. El "para quién es esto" no tiene una respuesta clara. |
| 🟡 **2 — Parcialmente alineado** | Hay una noción del usuario objetivo y su necesidad principal. Algunas decisiones se validan con datos o feedback. Pero hay features que nadie pidió y gaps que todos conocen pero nadie prioriza. |
| 🟢 **3 — Centrado** | El JTBD principal está articulado y el equipo lo usa como criterio de priorización. Las features se validan con usuarios o datos antes de escalar. Hay un mecanismo activo de feedback (entrevistas, analytics, support) que alimenta decisiones. |

**Cómo evaluarlo**: pregúntale a tres personas del equipo: "¿Para quién es este producto y qué problema resuelve?" Si las tres respuestas son sustancialmente diferentes, el nivel es 1. Si coinciden en lo general pero difieren en matices, es 2. Si coinciden y pueden respaldar con evidencia, es 3.

---

## Cálculo del PQS

Cada dimensión se puntúa de 1 a 3. El PQS es la media ponderada.

| Dimensión | Peso | Justificación |
|-----------|------|---------------|
| 1. Coherencia de flujos | 20% | Es la columna vertebral — afecta a todo lo demás |
| 2. Edge cases | 15% | Los márgenes revelan la calidad real |
| 3. Onboarding | 15% | Determina si un usuario nuevo se queda o se va |
| 4. Error states | 15% | El test de fuego de la comunicación del producto |
| 5. Copy y comunicación | 10% | Transversal — afecta la percepción de todas las demás |
| 6. Accesibilidad | 10% | No negociable a largo plazo, pero permite progresión |
| 7. Alineación JTBD | 15% | La conexión con la realidad del usuario |

**Fórmula**:
```
PQS = (D1 × 0.20) + (D2 × 0.15) + (D3 × 0.15) + (D4 × 0.15) + (D5 × 0.10) + (D6 × 0.10) + (D7 × 0.15)
```

**Escala interpretativa**:
- **PQS < 1.5**: Producto en estado crítico. La experiencia del usuario es impredecible, incompleta, y no comunicativa. Prioridad: estabilizar lo básico antes de añadir nada nuevo.
- **PQS 1.5–2.0**: Producto funcional pero inconsistente. Tiene bases pero las grietas son visibles. Prioridad: cerrar los gaps más dolorosos (normalmente edge cases y error states).
- **PQS 2.0–2.5**: Producto sólido con margen de mejora. Los flujos principales funcionan bien, los secundarios necesitan atención. Prioridad: pulir coherencia y comunicación.
- **PQS 2.5–3.0**: Producto con alta Product Quality. Las decisiones son coherentes, los edge cases están pensados, y el usuario puede confiar en el sistema. Prioridad: mantener el estándar y mejorar accesibilidad.

---

## Cómo usar el PQS en la práctica

### Evaluación trimestral

Dedica 2-3 horas una vez al trimestre a evaluar tu producto con esta rúbrica. Hazlo tú como PM, pero invita a un designer y a un developer. Las discrepancias en la puntuación son tan valiosas como la puntuación misma — revelan puntos ciegos.

### Antes de un lanzamiento

Antes de lanzar una feature significativa, evalúa las dimensiones que toca. Si añades un flujo nuevo, ¿es coherente con los existentes (D1)? ¿Los edge cases están cubiertos (D2)? ¿El copy es consistente (D5)? No necesitas reevaluar las siete dimensiones cada vez — solo las afectadas.

### Como herramienta de priorización

Cuando tengas una lista de mejoras pendientes y no sepas por dónde empezar, usa el PQS. ¿Qué dimensión tiene la puntuación más baja? Empieza por ahí. El PQS convierte el "deberíamos mejorar la calidad del producto" (vago, inaccionable) en "la dimensión de error states está en 1, necesitamos llevarla a 2" (específico, priorizable).

### Para vibecoding con criterio

Si estás construyendo con AI (Replit, Cursor, Windsurf), el PQS es tu checklist de revisión. La AI es buena generando flujos felices. Es mala cubriendo edge cases, escribiendo copy intencionado, y garantizando coherencia entre módulos. Después de cada sprint de generación, pasa el PQS por lo que se ha construido. Las dimensiones que caigan son tu lista de mejoras antes de seguir.

---

## Scorecard template

```
╔═══════════════════════════════════════════════════════════╗
║              PRODUCT QUALITY SCORECARD                    ║
║  Producto: ___________________  Fecha: _______________    ║
║  Evaluador: __________________                            ║
╠═══════════════════════════════════════════════════════════╣
║                                                           ║
║  1. Coherencia de flujos      [ ] 1  [ ] 2  [ ] 3  ×0.20 ║
║  2. Edge cases y estados      [ ] 1  [ ] 2  [ ] 3  ×0.15 ║
║  3. Onboarding                [ ] 1  [ ] 2  [ ] 3  ×0.15 ║
║  4. Error states              [ ] 1  [ ] 2  [ ] 3  ×0.15 ║
║  5. Copy y comunicación       [ ] 1  [ ] 2  [ ] 3  ×0.10 ║
║  6. Accesibilidad             [ ] 1  [ ] 2  [ ] 3  ×0.10 ║
║  7. Alineación JTBD           [ ] 1  [ ] 2  [ ] 3  ×0.15 ║
║                                                           ║
║  PQS Total: ______ / 3.00                                 ║
║                                                           ║
║  Dimensión más baja: _________________________________    ║
║  Acción prioritaria: _________________________________    ║
║                                                           ║
║  Notas:                                                   ║
║  ________________________________________________________║
║  ________________________________________________________║
║  ________________________________________________________║
║                                                           ║
╚═══════════════════════════════════════════════════════════╝
```

---

## Las trampas de la autoevaluación

Tres sesgos que distorsionan el PQS si no los vigilas:

**Sesgo de conocimiento**: tú conoces tu producto mejor que nadie. Lo que a ti te parece "obvio" puede ser opaco para un usuario nuevo. Evalúa la dimensión 3 (onboarding) y la dimensión 5 (copy) poniéndote las gafas del usuario primerizo, no las del experto.

**Sesgo de intención**: "esto lo diseñamos así a propósito" no es una justificación automática de una buena puntuación. Lo que importa no es tu intención, sino el resultado. Si diseñaste un flujo de una forma deliberada pero el usuario lo malinterpreta, la puntuación no debería subir por la buena intención.

**Sesgo de lo reciente**: la feature que lanzaste la semana pasada está fresca en tu cabeza y la evalúas con detalle. La que lleva seis meses sin tocar la evalúas de memoria. Haz el recorrido real por el producto, no el recorrido mental.

**Antídoto**: haz la evaluación con el producto abierto delante, no de memoria. Recorre cada flujo como un usuario. Y cuando puedas, haz que otra persona (que no conozca el producto) lo haga contigo.

---

> **Nota de navegación**: Ahora tienes dos rúbricas: el Engineering Quality Score (cap 10) que mide la salud del código y la infraestructura, y el Product Quality Score (este capítulo) que mide la salud de las decisiones de producto. En el capítulo 15, las cruzamos. La matriz EQ × PQ es donde todo cobra sentido — y donde descubres en qué cuadrante vive tu producto.
