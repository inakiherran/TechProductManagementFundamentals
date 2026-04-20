# Cap 15. Engineering Quality × Product Quality

---

## Dos ejes, un producto

A lo largo de estos apuntes hemos construido dos lentes independientes para evaluar un producto de software:

- **Engineering Quality (EQ)** — la salud del código, la infraestructura, la observabilidad, el testing, la deuda técnica. Lo que vive debajo del capó. Parte II, capítulos 6-10.
- **Product Quality (PQ)** — la coherencia de las decisiones de producto, la completitud de los flujos, la comunicación con el usuario, la alineación con su necesidad real. Lo que vive en la superficie. Parte III, capítulos 11-14.

Ambas dimensiones son necesarias. Ninguna es suficiente. Y la intersección entre ambas es donde vive la verdad sobre tu producto.

Este capítulo cruza los dos ejes en una matriz 2×2. No porque las matrices 2×2 sean elegantes (que lo son), sino porque hacen visible algo que la intuición sola no puede: **un producto puede ser excelente en una dimensión y desastroso en la otra**, y los síntomas de esa asimetría son radicalmente diferentes según el cuadrante.

---

## La matriz

```
                    Product Quality
                 Baja            Alta
              ┌─────────────┬─────────────┐
         Alta │             │             │
              │  MÁQUINA    │  PRODUCTO   │
Engineering   │  SIN ALMA   │  COMPLETO   │
  Quality     │             │             │
              ├─────────────┼─────────────┤
              │             │             │
         Baja │  CAOS       │  DIAMANTE   │
              │  TOTAL      │  EN BRUTO   │
              │             │             │
              └─────────────┴─────────────┘
```

Cuatro cuadrantes. Cuatro perfiles. Cuatro realidades diferentes.

---

## Cuadrante 1: Caos Total (EQ baja, PQ baja)

**El producto que ni funciona bien ni tiene sentido.**

El código es frágil, la deuda técnica es alta, no hay tests, la observabilidad es nula. Y además, las decisiones de producto son incoherentes, los edge cases no están pensados, los errores no comunican, y nadie tiene claro para quién es esto.

### Cómo se llega aquí

- Proyectos que crecieron sin arquitectura ni visión de producto.
- MVPs que nunca dejaron de ser MVPs.
- Vibecoding sin criterio: generar código con AI sin revisar ni la calidad técnica ni las decisiones de producto.
- Equipos donde nadie tiene ownership claro de ninguna de las dos dimensiones.

### Los síntomas

- Los bugs son frecuentes y las correcciones rompen otras cosas.
- Los usuarios se quejan de forma difusa — "no funciona bien", "es confuso" — porque los problemas son tantos que no saben cuál señalar.
- El equipo vive en modo bombero: apagar incendios perpetuos.
- No hay métricas fiables porque la observabilidad no existe.

### Qué hacer

**No intentes arreglar todo a la vez.** Funciona esto:

1. **Estabiliza el EQ primero.** Tests en los flujos críticos. Logging básico. Corrección de los errores más frecuentes. Sin una base técnica mínima, cualquier mejora de PQ se construye sobre arena.
2. **Identifica el flujo número uno.** El flujo que más usuarios recorren. Hazlo funcionar bien técnicamente Y coherentemente como producto. Un solo flujo impecable es mejor que diez mediocres.
3. **Deja de añadir features.** Cada feature nueva en Caos Total empeora ambas dimensiones. Congela el scope hasta que el flujo principal esté sano.

---

## Cuadrante 2: Máquina Sin Alma (EQ alta, PQ baja)

**El producto que funciona perfectamente pero que nadie entiende.**

El código es limpio. Los tests pasan. La CI/CD despliega sin problemas. La observabilidad es impecable. Y sin embargo, los usuarios se pierden. Los flujos no son coherentes. Los error states son técnicamente correctos pero humanamente inútiles. El onboarding no existe.

### Cómo se llega aquí

- Equipos liderados por ingeniería sin contrapeso de producto.
- Productos que priorizan la arquitectura sobre la experiencia.
- Proyectos donde el PM es débil o inexistente, y los developers toman las decisiones de producto por defecto — con criterio técnico, no de usuario.

### Los síntomas

- El producto es técnicamente sólido, pero la adopción es baja.
- Los power users lo aman. Los usuarios nuevos lo abandonan.
- Los mensajes de error son precisos pero incomprensibles: "422 Unprocessable Entity: validation failed on field 'date_range'".
- Hay un gap de lenguaje: el equipo habla de "endpoints" y "schemas"; el usuario habla de "no encuentro dónde hacer X".

### Qué hacer

1. **Haz un PQS audit.** Usa la rúbrica del capítulo 14. La dimensión de copy/comunicación y la de onboarding probablemente están en rojo.
2. **Traduce la excelencia técnica a experiencia.** Tienes una API con errores bien tipados — convierte cada error en un mensaje humano. Tienes logs que registran todo — usa esos datos para detectar dónde se pierden los usuarios.
3. **Contrata (o empodera) a un PM.** La Máquina Sin Alma necesita un traductor entre la ingeniería y el usuario.

La buena noticia: este cuadrante tiene la base más fácil de mejorar. El código ya funciona. Solo falta mirarlo desde el otro lado del cristal.

---

## Cuadrante 3: Diamante en Bruto (EQ baja, PQ alta)

**El producto que tiene sentido claro y experiencia coherente, pero que se cae a pedazos por dentro.**

Las decisiones de producto son buenas. Los flujos son coherentes. El usuario entiende qué puede hacer. Pero el código es frágil, no hay tests, los deploys son manuales y peligrosos, y cada feature nueva introduce regresiones.

### Cómo se llega aquí

- PMs fuertes con equipos de ingeniería junior o sin recursos.
- Startups que priorizaron el product-market fit sobre la salud técnica — y lo encontraron.
- Vibecoding con buen criterio de producto pero sin revisión técnica.
- Productos diseñados primero (Figma → código) donde la capa visual es impecable pero la técnica es un parche sobre otro.

### Los síntomas

- El producto se siente bien al usarlo, pero los deploys dan miedo.
- Los usuarios están contentos... hasta que algo se rompe. Y tarda en arreglarse.
- La velocidad de desarrollo se ralentiza exponencialmente: cada feature tarda más porque el código es difícil de modificar sin romper algo.
- El equipo técnico está frustrado: saben que la deuda es insostenible, pero les dicen que hay que entregar features.

### Qué hacer

1. **Protege lo que funciona.** La PQ es tu activo. No la sacrifiques en nombre de un refactor.
2. **Invierte en EQ de forma incremental.** Cada feature nueva se escribe con tests. Cada bug fix incluye un test de regresión. Cada deploy añade un poco más de CI/CD. En seis meses, la base mejora sin que los usuarios noten el cambio.
3. **Prioriza la observabilidad.** Si no sabes qué se rompe y cuándo, no puedes proteger la PQ.

El Diamante en Bruto es el cuadrante más peligroso a medio plazo. Si no se invierte en EQ, la deuda técnica acumulada eventualmente degrada la PQ: los bugs aumentan, la velocidad cae, los edge cases dejan de cubrirse, y el producto que se sentía coherente empieza a sentirse frágil.

---

## Cuadrante 4: Producto Completo (EQ alta, PQ alta)

**El producto que funciona bien por dentro y tiene sentido por fuera.**

El código es limpio, testado, observable y desplegable con confianza. Las decisiones de producto son coherentes, los edge cases están pensados, la comunicación es clara, y el producto resuelve lo que el usuario necesita.

### Cómo se llega aquí

No por accidente. Nunca por accidente. Se llega con disciplina sostenida en ambas dimensiones simultáneamente. Con un PM que entiende de ingeniería y unos ingenieros que entienden de producto. Revisando ambos scores periódicamente y priorizando la dimensión más baja en cada momento.

### Los síntomas (buenos)

- Los deploys son rutinarios y sin drama.
- Los usuarios nuevos se orientan rápido. Los veteranos confían en el producto.
- Los tickets de soporte son pocos y específicos, no difusos.
- El equipo puede moverse rápido porque la base es sólida.

### Qué hacer

**Mantenerlo.** La gravedad tira hacia abajo en ambas dimensiones:

- La presión de features nuevas erosiona el EQ si no se protege el tiempo de testing y refactor.
- La acumulación de decisiones incrementales erosiona el PQ si nadie revisa la coherencia global.
- Los cambios de equipo diluyen el conocimiento compartido.
- El éxito genera complacencia.

**Rituales que protegen el cuadrante 4:**
- Evaluación trimestral de EQS y PQS.
- Code review que incluye criterios de producto (¿este PR mantiene la coherencia del flujo?).
- Product review que incluye criterios técnicos (¿esta decisión genera deuda técnica?).
- Dogfooding real: usar el producto como usuario, no como creador.

---

## Cómo moverse hacia arriba-derecha

### Regla 1: un eje a la vez

Intentar mejorar EQ y PQ simultáneamente dispersa el esfuerzo. Elige el eje más débil y enfócate ahí.

- **Si tu EQ es más baja que tu PQ** → invierte en testing, observabilidad, CI/CD. Protege la PQ mientras construyes la base.
- **Si tu PQ es más baja que tu EQ** → audit de coherencia, cubre edge cases, mejora error states. La base técnica ya te sostiene.

### Regla 2: empieza por donde duele

No por donde es más fácil. La dimensión con la puntuación más baja tiene el mayor impacto marginal. Mover un 1 a un 2 transforma la experiencia. Mover un 2 a un 3 la pule.

---

## Diagnóstico rápido

Antes de las rúbricas completas, cuatro preguntas:

| Pregunta | Evalúa |
|----------|--------|
| ¿Puedo desplegar con confianza un viernes a las 5 de la tarde? | EQ |
| ¿Un usuario nuevo puede completar el flujo principal sin ayuda? | PQ |
| ¿Los errores en producción se detectan antes de que los reporte un usuario? | EQ |
| ¿Las decisiones de producto de los últimos 3 meses son coherentes entre sí? | PQ |

Dos síes en EQ y dos en PQ → Producto Completo.
Dos síes en EQ, algún no en PQ → Máquina Sin Alma.
Algún no en EQ, dos síes en PQ → Diamante en Bruto.
Noes en ambos → Caos Total.

---

## El viaje, no el destino

Ningún producto vive permanentemente en un cuadrante. Los productos se mueven. Empiezan en Caos Total (casi todos), migran hacia un lado u otro según las prioridades del equipo, y aspiran al Producto Completo sabiendo que la gravedad siempre tira hacia abajo.

El valor de esta matriz no es clasificar tu producto y ponerle una etiqueta. Es **hacer visible la tensión entre las dos dimensiones** para gestionarla conscientemente en lugar de sufrirla inconscientemente.

Porque al final, el producto que tu usuario experimenta es la intersección de ambas. El código que no ve y las decisiones que sí siente. La ingeniería invisible y el producto visible. Lo que está debajo del capó y lo que aparece en la pantalla.

Las dos cosas importan. Las dos se miden. Las dos se mejoran. Y tú, como PM técnico, eres probablemente la única persona en tu equipo que puede ver ambas a la vez.

Esa es tu ventaja. Úsala.

---

## Scorecard de posición

> **Nota sobre escalas**: el EQS del capítulo 10 produce un total ponderado sobre 100. Para esta matriz usamos la **media de las 8 puntuaciones por dimensión (0-3)**, que es directamente comparable con el PQS (1-3). Si tu EQS ponderado es ~67/100, equivale aproximadamente a una media de 2.0/3.

```
╔═══════════════════════════════════════════════════════════════╗
║                    MATRIZ EQ × PQ                             ║
║  Producto: ___________________  Fecha: _______________        ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  EQS media dimensiones (cap 10): ______ / 3.00                ║
║  PQS (cap 14):                   ______ / 3.00                ║
║                                                               ║
║  Cuadrante actual:                                            ║
║  [ ] Caos Total       (EQ < 2.0, PQ < 2.0)                   ║
║  [ ] Máquina Sin Alma (EQ >= 2.0, PQ < 2.0)                  ║
║  [ ] Diamante en Bruto (EQ < 2.0, PQ >= 2.0)                 ║
║  [ ] Producto Completo (EQ >= 2.0, PQ >= 2.0)                ║
║                                                               ║
║  Eje más débil: [ ] EQ  [ ] PQ                                ║
║  Dimensión más baja (del eje débil): ____________________     ║
║  Acción prioritaria: ____________________________________     ║
║                                                               ║
║  Objetivo a 3 meses:                                          ║
║  EQS target: ______    PQS target: ______                     ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

---

> **Nota de navegación**: Con este capítulo se cierra la Parte III. Tienes un marco para entender la Product Quality (cap 11), una forma de ver las decisiones como sistema (cap 12), un método para conocer al usuario sin autoengañarte (cap 13), una rúbrica para medir la PQ (cap 14), y ahora una matriz que cruza las dos dimensiones fundamentales de cualquier producto de software. En la Parte IV, todo esto aterriza en la práctica: cómo construir con AI sin caer en las trampas que estos capítulos han descrito.
