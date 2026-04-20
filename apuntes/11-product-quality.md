# Cap 11. Qué es Product Quality (y qué no es)

---

## La trampa del bug count

Hay una conversación que se repite en todas las empresas de software del mundo. Alguien en una reunión de producto dice: "La calidad ha mejorado: este sprint cerramos un 30% menos de bugs." Y todos asienten. Y nadie pregunta lo que habría que preguntar: *¿calidad de qué, exactamente?*

Porque cerrar bugs es mantenimiento. Es higiene. Es lo mínimo. Pero no es calidad de producto. Del mismo modo que un edificio sin goteras no es un edificio bien diseñado — simplemente es un edificio que no se cae. La ausencia de defectos es una condición necesaria, no suficiente. Y confundir ambas cosas es el error fundacional de muchos equipos de producto.

Product Quality no es un número en Jira. No es la media de tu CSAT. No es el porcentaje de crash-free sessions. Esas son **métricas de síntomas**, y los síntomas pueden engañarte: un producto puede tener cero crashes y ser profundamente incoherente. Puede tener un NPS de 70 y estar construido sobre decisiones que se contradicen entre sí. Puede tener un onboarding precioso y un error state que deja al usuario abandonado en mitad de la nada.

Product Quality es otra cosa. Y este capítulo intenta definirla.

---

## Una definición operativa

Product Quality es el grado en que las decisiones de un producto forman un **sistema coherente** que el usuario puede entender, predecir y confiar.

Desglosemos:

- **Decisiones de un producto**: no hablamos del código. Hablamos de qué puede hacer el usuario, qué no puede hacer, qué pasa cuando algo sale mal, qué información se le da y cuándo, qué se le pide y por qué. Cada pantalla, cada flujo, cada copy, cada restricción es una decisión de producto.

- **Sistema coherente**: las decisiones no viven aisladas. Cada una genera expectativas que afectan a las demás. Si tu app permite editar un recurso en un sitio pero no en otro, eso es una incoherencia. Si tu onboarding promete simplicidad pero tu configuración avanzada requiere un doctorado, eso es una incoherencia. Las incoherencias acumuladas erosionan la confianza del usuario, aunque ninguna por sí sola sea un "bug".

- **Entender, predecir y confiar**: el usuario de un producto con alta Product Quality desarrolla un *modelo mental* funcional. Sabe qué esperar. No se sorprende. Y cuando se equivoca, el producto le ayuda a corregir en lugar de castigarle. Esto es respeto al usuario hecho sistema.

---

## Los tres pilares de Product Quality

Si tuviera que reducir Product Quality a sus componentes fundamentales, serían tres. Los llamo las tres C: **Coherencia**, **Completitud** y **Comunicación**.

### Coherencia: que el producto no se contradiga a sí mismo

La coherencia es la columna vertebral. Un producto coherente toma decisiones que se refuerzan entre sí. Las reglas son las mismas en todas partes. Los patrones se repiten. El usuario aprende una vez y puede extrapolar.

Ejemplos de coherencia rota:

- En una pantalla, el botón "Cancelar" descarta los cambios sin preguntar. En otra, pide confirmación. El usuario no sabe qué esperar.
- La app usa "Eliminar" en un sitio y "Borrar" en otro. ¿Es lo mismo? ¿Hay una diferencia semántica que no se explica?
- El formulario de creación tiene validación en tiempo real, pero el de edición solo valida al enviar. ¿Por qué?
- Los permisos se aplican de forma diferente según el módulo. Un editor puede exportar datos aquí pero no allá.

Ninguno de estos es un bug. Todos pasan QA. Todos degradan la experiencia. La coherencia no es perfeccionismo estético — es **predecibilidad**. Y la predecibilidad es lo que permite al usuario pensar en su tarea en lugar de pensar en la herramienta.

### Completitud: que los caminos no se corten

Un producto completo no es un producto con más features. Es un producto donde **los caminos que existen llegan a algún sitio**. Los edge cases están pensados. Los estados vacíos tienen diseño. Los errores tienen salida.

La completitud se mide por lo que pasa en los márgenes:

- **¿Qué ve el usuario la primera vez que abre la app?** Si la respuesta es "una pantalla vacía sin explicación", la completitud es baja.
- **¿Qué pasa cuando la operación falla?** Si el mensaje es "Ha ocurrido un error", sin contexto, sin sugerencia, sin salida, la completitud es baja.
- **¿Qué pasa con 0 resultados? ¿Con 10.000? ¿Con caracteres especiales en el nombre?** Si la respuesta es "no lo hemos probado", ahí hay un hueco.
- **¿Qué pasa si el usuario hace algo "raro" pero legítimo?** Copiar y pegar un emoji en un campo de texto. Usar la app en una tablet. Tener un nombre con apóstrofo.

La completitud no es construir para todos los casos posibles — eso es parálisis. Es **decidir conscientemente qué caminos existen y asegurarse de que ninguno termina en un precipicio**. Los caminos que decides no construir merecen un cartel que diga "aquí no se puede pasar", no un silencio que deja al usuario adivinando.

### Comunicación: que el producto diga la verdad

El tercer pilar es el más sutil y, para mí, el más importante. Un producto con buena comunicación dice la verdad sobre sí mismo. Le dice al usuario qué puede hacer, qué no puede hacer, qué está pasando, y qué debería hacer a continuación.

Esto se manifiesta en:

- **Copy que informa en lugar de decorar**. "Tu archivo se está procesando, tardará aproximadamente 2 minutos" es comunicación. "¡Estamos trabajando en ello! 🚀" no lo es.
- **Estados intermedios visibles**. Si una operación tarda, el usuario necesita saber que algo está pasando. Un spinner sin contexto es mejor que nada, pero peor que una barra de progreso con estimación.
- **Restricciones explícitas**. Si hay un límite de 5 proyectos en el plan gratuito, eso debe ser visible *antes* de que el usuario intente crear el sexto y reciba un error.
- **Errores que orientan**. "Error 422" no es comunicación. "El email que has introducido ya está registrado. ¿Quieres iniciar sesión?" sí lo es.

La comunicación es donde Product Quality y UX writing se solapan, pero va más allá del texto. Es la arquitectura de información, la jerarquía visual, los affordances, la retroalimentación del sistema. Es todo lo que el producto le dice al usuario sin que nadie del equipo esté ahí para explicárselo.

---

## Product Quality como propiedad emergente

Aquí es donde el systems thinking entra en juego. Product Quality no es una feature que puedas añadir ni una tarea que puedas asignar. Es una **propiedad emergente** del sistema de decisiones que has tomado.

Piensa en un producto como un sistema complejo. Cada decisión de diseño, cada flujo, cada copy, cada restricción, cada default es un nodo en ese sistema. Las conexiones entre nodos son las expectativas que generan: si el botón azul siempre significa "acción principal", esa es una conexión. Si el patrón de confirmación siempre sigue el mismo esquema, esa es una conexión.

Product Quality emerge cuando esas conexiones son **consistentes y reforzantes**. Se degrada cuando las conexiones se contradicen. Y lo que hace esto especialmente difícil es que la degradación es gradual e invisible. Nadie se queja de una sola incoherencia. Pero cien pequeñas incoherencias producen un producto que se siente "raro", "poco profesional", "difícil de usar" — sin que nadie pueda señalar exactamente por qué.

Esta es la razón por la que la Product Quality se resiste a la medición directa. No puedes poner un sensor en ella. Puedes medir sus proxies (task completion rate, time on task, error frequency, support tickets por feature), pero la cosa en sí es sistémica. Es el bosque, no los árboles.

---

## Lo que Product Quality NO es

Para evitar confusiones que he visto demasiadas veces:

**PQ no es UX.** UX es una disciplina; Product Quality es un resultado. Puedes tener un equipo de UX excelente y una Product Quality baja si las decisiones de producto contradicen el diseño. Puedes tener una interfaz fea con una Product Quality alta si las decisiones son coherentes y los flujos están completos.

**PQ no es Engineering Quality.** EQ (que vimos en el capítulo 10) mide la salud del código, la infraestructura, la observabilidad, la deuda técnica. PQ mide la salud de las decisiones de producto. Son dimensiones ortogonales: puedes tener un código impecable que implementa decisiones de producto incoherentes, y puedes tener decisiones de producto brillantes implementadas con código frágil. En el capítulo 15 cruzaremos ambas dimensiones en una matriz que lo hace visible.

**PQ no es customer satisfaction.** La satisfacción del cliente depende de muchos factores fuera de tu control: expectativas previas, alternativas en el mercado, precio, timing, marketing. Un producto con alta PQ puede tener baja satisfacción si el mercado no lo necesita. Y un producto con baja PQ puede tener alta satisfacción temporal si resuelve un dolor urgente y no tiene competencia.

**PQ no es "polish".** Las animaciones bonitas, las transiciones suaves, los micro-interactions elegantes son agradables pero no son Product Quality. Son acabado. Un producto pulido pero incoherente es un espejismo. Un producto austero pero coherente es sólido.

---

## Por qué Product Quality es responsabilidad del PM

Los developers son responsables de que el código funcione. Los diseñadores son responsables de que la interfaz sea usable. QA es responsable de que no haya defectos. Pero nadie excepto el PM es responsable de que **las decisiones de producto formen un todo coherente**.

Esto es así porque la coherencia vive en el nivel de la decisión, no de la implementación. La decisión de qué pasa cuando un usuario supera su cuota, o qué campos son obligatorios en el registro, o qué notificaciones se envían y cuándo — esas son decisiones de producto. Y su coherencia mutua solo puede evaluarla alguien que tenga la visión completa del sistema.

El PM es el guardián de la coherencia. No porque sea el jefe, sino porque es el único rol que tiene (o debería tener) el mapa completo. El designer ve pantallas. El developer ve código. El PM ve el sistema de decisiones que conecta ambos.

Esta responsabilidad tiene implicaciones prácticas:

1. **Debes documentar tus decisiones de producto y sus razones.** No en un PRD de 40 páginas que nadie lee, sino en algún lugar donde puedas revisar si una decisión nueva contradice una anterior.

2. **Debes probar tu propio producto como usuario, regularmente.** No el happy path que conoces de memoria, sino los caminos raros. Los edge cases. La primera experiencia. El estado de error.

3. **Debes preguntar "¿esto es consistente con lo que ya tenemos?"** cada vez que se propone algo nuevo. No para frenar la innovación, sino para garantizar que el sistema sigue siendo comprensible.

4. **Debes aceptar que Product Quality es una inversión sin retorno inmediato.** No hay sprint de "mejorar la coherencia". Es una disciplina diaria, no un proyecto.

---

## El coste invisible de la baja Product Quality

La Product Quality baja no genera alertas. No aparece en el dashboard de métricas. No despierta a nadie a las 3 de la mañana. Pero tiene costes reales:

- **Soporte inflado**: los usuarios no entienden el producto y preguntan. Cada ticket de soporte es evidencia de una brecha comunicativa.
- **Adopción estancada**: los usuarios nuevos no desarrollan un modelo mental funcional y abandonan. No porque la app sea fea, sino porque no la entienden.
- **Feature requests disfrazadas**: muchas peticiones de features son en realidad quejas de coherencia. "¿Por qué no puedo hacer X aquí si puedo hacerlo allá?" no es una feature request — es un reporte de incoherencia.
- **Deuda de producto acumulada**: cada decisión incoherente que se deja pasar hace más difícil la siguiente decisión correcta. El producto se vuelve un patchwork donde las reglas de cada módulo son diferentes, y cualquier cambio tiene efectos secundarios impredecibles.

Suena familiar, ¿verdad? Es el mismo patrón que la deuda técnica, pero en el plano de las decisiones de producto. La deuda técnica es "lo que el código le debe al futuro". La deuda de producto es "lo que las decisiones le deben al usuario".

---

## Lo que un PM debe preguntar(se)

Al evaluar la Product Quality de tu producto, empieza por estas preguntas. No necesitas herramientas. Necesitas honestidad.

**Sobre Coherencia:**
- ¿Las mismas acciones se comportan igual en todas las partes del producto?
- ¿Los patrones de interacción (confirmaciones, eliminaciones, navegación) son consistentes?
- ¿Podría un usuario nuevo predecir cómo funciona una sección que no ha visto, basándose en lo que ya conoce?
- ¿El vocabulario del producto es uniforme? ¿O hay sinónimos accidentales?

**Sobre Completitud:**
- ¿Qué ve un usuario nuevo la primera vez? ¿Hay empty states diseñados?
- ¿Qué pasa cuando una operación falla? ¿Hay un mensaje útil? ¿Hay una salida?
- ¿Los flujos principales están probados de principio a fin, incluyendo los caminos no-happy?
- ¿Existen estados del producto que "no deberían pasar" pero que nadie ha verificado?

**Sobre Comunicación:**
- ¿Los mensajes de error le dicen al usuario qué hacer, no solo qué pasó?
- ¿Las restricciones del producto (límites, permisos, requisitos) son visibles *antes* de que el usuario las choque?
- ¿El producto comunica progreso en operaciones que tardan?
- ¿El copy informa o solo decora?

**La pregunta nuclear:**
> Si le doy mi producto a alguien inteligente que nunca lo ha visto, ¿podría explicarme sus reglas después de usarlo 30 minutos? Si la respuesta es no — o peor, si me explicaría reglas contradictorias — la Product Quality necesita trabajo.

---

> **Nota de navegación**: Este capítulo define el territorio. En el capítulo 12 veremos cómo cada decisión de producto es una palanca dentro de un sistema, y cómo los feedback loops amplifican tanto la coherencia como la incoherencia. En el 14, convertiremos estas ideas en una rúbrica puntuable.
