# Cap 13. Conocer al usuario sin mentirte

---

## La mentira más cómoda del product management

"Conocemos a nuestro usuario."

Es la frase más peligrosa que puede decir un equipo de producto. No porque sea siempre falsa — a veces hay equipos que genuinamente entienden a quién sirven. Es peligrosa porque es **cómoda**. Una vez que la dices, dejas de hacer el trabajo de verificarla. Y el usuario que creías conocer hace seis meses ha cambiado de contexto, de expectativas, de alternativas, o simplemente nunca fue quien creías que era.

Este capítulo no es un manual de user research. No voy a decirte cómo montar un panel de investigación, diseñar una encuesta estadísticamente significativa, o reclutar participantes para un estudio etnográfico. Eso es importante, pero hay libros enteros dedicados a ello.

Lo que quiero hacer aquí es algo más incómodo: poner encima de la mesa las formas en que nos mentimos sobre nuestros usuarios, y proponer un sistema mental para dejar de hacerlo. Porque la mayor amenaza a la Product Quality no es la falta de datos sobre el usuario — es la **certeza infundada** de que ya sabemos lo que necesita.

---

## El abismo entre lo que dicen y lo que hacen

Si hay una sola idea que deberías tatuar en algún lugar visible, es esta: **lo que los usuarios dicen que quieren y lo que hacen cuando lo tienen son dos cosas distintas**.

Esto no es cinismo. Es behavioral science. Las personas no mienten cuando responden a una encuesta diciendo que valoran la privacidad — genuinamente creen que la valoran. Y luego aceptan cookies sin leer, comparten su ubicación con 47 apps, y publican fotos de sus hijos en redes sociales. No hay contradicción moral. Hay una brecha cognitiva entre las preferencias declaradas y el comportamiento revelado.

Para un PM, esta brecha tiene implicaciones directas:

**Las entrevistas te dicen qué problema tiene el usuario.** Son buenas para entender contexto, frustraciones, y lenguaje. Son malas para predecir qué solución aceptará.

**Las encuestas te dicen qué cree el usuario sobre sí mismo.** "¿Usarías esta feature?" siempre recibe un sí más alto que el uso real posterior. Siempre. Sin excepción.

**Los datos de uso te dicen qué hace el usuario realmente.** Pero no te dicen por qué. Un usuario puede usar una feature obsesivamente porque le encanta, o porque es la única forma de hacer algo que debería ser más fácil.

**La combinación de los tres** — y solo la combinación — te da una imagen que se parece a la realidad. Cualquiera de los tres por separado es un espejismo con forma de dato.

---

## Jobs to Be Done: la pregunta que importa

De todos los frameworks para entender al usuario, hay uno que me parece genuinamente superior a los demás. No porque sea perfecto, sino porque hace la pregunta correcta. Se llama Jobs to Be Done (JTBD), y la pregunta es:

> ¿Para qué "contrata" el usuario a tu producto?

La metáfora es deliberada. Clayton Christensen — el padre del concepto — la explicaba con un milkshake. McDonald's quería vender más milkshakes. Hicieron todo lo habitual: preguntaron a los clientes qué querían (más espeso, más sabores, más barato), implementaron los cambios, y las ventas no se movieron. Entonces observaron. Y descubrieron que el 40% de los milkshakes se vendían antes de las 8 de la mañana, a personas solas, que se subían al coche y se iban. ¿Qué "trabajo" estaba haciendo el milkshake? Hacer que el trayecto al trabajo fuera menos aburrido. Duraba más que un donut (que se acaba en dos bocados), no hacía migas como un bagel, se podía consumir con una mano, y era lo suficientemente espeso como para durar 20 minutos.

El milkshake no competía con otros milkshakes. Competía con donuts, bagels, plátanos y el aburrimiento. Ninguna encuesta habría revelado esto.

### Aplicando JTBD a tu producto

La pregunta de JTBD se formula así:

> Cuando [situación], quiero [motivación] para poder [resultado esperado].

Ejemplos:
- "Cuando recibo una queja de un cliente, quiero ver todo su historial en un sitio para poder responder con contexto sin tener que buscar en tres herramientas."
- "Cuando estoy preparando la reunión semanal con stakeholders, quiero una vista de estado de todas las tareas en curso para poder dar un update creíble sin preguntar a cada persona."
- "Cuando un nuevo miembro se une al equipo, quiero que entienda nuestros procesos sin que yo tenga que dedicar dos días a explicárselos."

Fíjate en la estructura: la **situación** te da el contexto (cuándo surge la necesidad), la **motivación** te da el problema real (no la feature, sino el deseo), y el **resultado esperado** te da el criterio de éxito (cómo sabe el usuario que el "trabajo" está hecho).

### Lo que JTBD cambia en tu cabeza

Cuando piensas en features, piensas en lo que el producto hace. Cuando piensas en jobs, piensas en lo que el usuario necesita resolver. La diferencia parece sutil pero cambia todo:

- **Features compiten con features.** "¿Nuestra funcionalidad de reporting es mejor que la de Competitor X?"
- **Jobs compiten con alternativas.** "¿Nuestro reporting resuelve el problema mejor que un spreadsheet de Google que el usuario ya tiene?"

Muchos productos fracasan no porque pierdan contra un competidor directo, sino porque **el usuario ya tiene una solución suficientemente buena** que no requiere aprender nada nuevo. Tu producto no necesita ser mejor que la competencia. Necesita ser suficientemente mejor que lo que el usuario ya está haciendo — que a menudo es una combinación de Excel, email, y memoria humana.

---

## Modelos mentales: el mapa que el usuario ya tiene

Cada usuario llega a tu producto con un **modelo mental** — una representación interna de cómo cree que las cosas funcionan. Este modelo no es técnico. Es intuitivo, parcial, y a menudo incorrecto. Pero es lo que el usuario usa para predecir qué pasará cuando pulse un botón.

### De dónde vienen los modelos mentales

Los modelos mentales se construyen a partir de tres fuentes:

1. **Experiencia previa con productos similares.** Si tu usuario ha usado Notion, espera que un bloque de texto se comporte como en Notion. Si ha usado Excel, espera que una tabla tenga fórmulas. No porque sea racional — porque es lo que conoce.

2. **Metáforas del mundo físico.** Un "carrito de compra" en un e-commerce funciona porque los usuarios saben qué es un carrito. Una "papelera" funciona porque saben que las cosas no desaparecen inmediatamente. Pero las metáforas tienen límites: nadie espera que un carrito de compra tenga un máximo de 15 artículos, y sin embargo tu sistema puede imponerlo.

3. **El propio producto.** A medida que el usuario lo usa, construye un modelo de cómo funciona. Si la primera pantalla que ve tiene un sidebar con navegación, espera que esa navegación sea consistente. Si los botones azules siempre significan "acción primaria", espera que lo sigan significando.

### El conflicto entre modelos

El problema surge cuando el modelo mental del usuario y el modelo real del sistema divergen. Esto produce **sorpresa**, y en UX, la sorpresa casi nunca es buena.

Ejemplos:
- El usuario asume que "Guardar" persiste sus cambios permanentemente. Pero tu sistema tiene autoguardado y el botón "Guardar" en realidad no hace lo que él cree — solo confirma visualmente algo que ya pasó. Inofensivo... hasta que el usuario cierra sin pulsar "Guardar" y asume que perdió sus cambios, aunque no es así.
- El usuario asume que "Eliminar" es reversible porque en otros productos tiene papelera. Tu producto elimina de verdad. Sin warning. Sin papelera.
- El usuario asume que su dashboard muestra datos en tiempo real. Tus datos se actualizan cada hora. Su decisión basada en datos desactualizados es un error que tu producto generó por no comunicar el delay.

### Lo que un PM puede hacer con los modelos mentales

No puedes controlar los modelos mentales que tus usuarios traen de fuera. Pero puedes hacer dos cosas:

1. **Alinearte con los modelos existentes cuando sea posible.** Si todos los productos de tu categoría usan un patrón (el sidebar a la izquierda, el botón de acción principal arriba a la derecha, la búsqueda en la barra superior), romper ese patrón tiene un coste cognitivo que debes justificar.

2. **Comunicar explícitamente donde tu modelo difiere.** Si tu producto no tiene papelera, dilo en el momento de eliminar. Si tus datos no son en tiempo real, muestra la timestamp de la última actualización. Si tu autoguardado funciona diferente, enséñalo en el onboarding.

Recuerda las tres C del capítulo 11: cuando el modelo mental del usuario se alinea con el modelo real del sistema, tienes **coherencia**. Cuando no, tienes una fuente de fricción que no aparece en ningún bug report.

---

## Las cuatro mentiras que nos contamos

Después de años viendo equipos de producto trabajar (incluyéndome a mí), he identificado cuatro mentiras recurrentes sobre el usuario. No son malintencionadas. Son atajos cognitivos que todos tomamos cuando la presión del delivery aprieta.

### Mentira 1: "El usuario leerá las instrucciones"

No lo hará. Nunca lo hace. Diseña para el usuario que no lee el tooltip, no lee el email de bienvenida, no lee el modal de onboarding, y no lee el copy del botón más allá de la primera palabra. Si tu producto necesita que el usuario lea instrucciones para funcionar correctamente, tu producto tiene un problema de diseño, no de documentación.

### Mentira 2: "El caso raro no importa"

Sí importa. No a nivel de estadística — afecta al 2% de los usuarios. Pero ese 2% genera el 40% de los tickets de soporte, el 60% de las reviews negativas, y el 100% del feedback que tu CEO lee un martes a las 7 de la mañana y te reenvía con un "¿Qué está pasando aquí?". Los edge cases no importan hasta que importan, y cuando importan, importan mucho.

### Mentira 3: "Lo mejoraremos en la V2"

La V2 no llega. O llega tarde. O llega con un scope recortado que no incluye la mejora que prometiste. "Lo mejoraremos después" es la frase que transforma decisiones provisionales en permanentes. Si algo no es suficientemente bueno para lanzar, no lo lances. Si es suficientemente bueno para lanzar, deja de disculparte por ello.

### Mentira 4: "Nosotros somos usuarios típicos"

El sesgo más peligroso de todos. El equipo de producto usa su propio producto desde una posición de conocimiento total. Sabe qué features existen, dónde encontrarlas, cuáles funcionan bien y cuáles no. El usuario no sabe nada de eso. Usar tu propio producto como test no es dogfooding — es autoconfirmación. Dogfooding real requiere ponerte en el contexto del usuario: primera vez, datos reales, presión de tiempo, sin acceso al equipo de desarrollo para preguntar.

---

## Research pragmático: lo mínimo viable

No todos los equipos tienen un researcher dedicado. Muchos PMs (especialmente en startups y en situaciones de vibecoding) son su propio researcher. Aquí hay un kit mínimo que funciona:

### 1. Cinco entrevistas bien hechas

No necesitas treinta. Jakob Nielsen demostró hace décadas que cinco entrevistas bien diseñadas capturan el 85% de los problemas de usabilidad. La clave es "bien diseñadas":

- Pregunta sobre el **último caso concreto**, no sobre lo que harían en general. "¿Cuándo fue la última vez que necesitaste [hacer X]?" es infinitamente mejor que "¿Cómo sueles [hacer X]?".
- No propongas soluciones. Pregunta sobre problemas.
- Escucha los verbos, no los adjetivos. "Tardo mucho en encontrar la información" es más útil que "Me parece un poco confuso".

### 2. Sesiones de observación silenciosa

Dale tu producto a alguien y pídele que complete una tarea. Siéntate al lado. No le ayudes. No le expliques. No le digas "ah, eso es porque...". Solo mira. Apunta dónde duda, dónde se equivoca, dónde se frustra. Diez minutos de observación silenciosa te enseñan más que cien respuestas de encuesta.

### 3. El análisis de los extremos

Mira a tus usuarios que más usan el producto y a tus usuarios que lo probaron y se fueron. Los power users te dicen qué funciona y qué falta. Los que abandonaron te dicen qué rompió la promesa. Ignora el centro de la distribución — es demasiado ruidoso para ser útil.

### 4. Support tickets como research gratuito

Los tickets de soporte son datos cualitativos que ya tienes y que probablemente nadie analiza sistemáticamente. Categorízalos no por feature sino por **tipo de problema**: confusión (no entienden cómo funciona), expectativa rota (esperaban otra cosa), camino cortado (no pueden completar lo que querían). Cada categoría apunta a un pilar diferente de Product Quality: coherencia, comunicación, completitud.

---

## Lo que un PM debe preguntar(se)

**Sobre tu conocimiento del usuario:**
- ¿Cuándo fue la última vez que hablé con un usuario real (no un stakeholder, no un colega, no mi jefe)?
- ¿Puedo describir el "job to be done" principal de mi producto en una frase, desde la perspectiva del usuario?
- ¿Con qué alternativas compite mi producto? Y no me refiero a competidores directos — me refiero a lo que el usuario hacía antes de que mi producto existiera.
- ¿Qué modelo mental espera mi usuario al llegar? ¿Mi producto se alinea o lo contradice?

**Sobre tus sesgos:**
- ¿Estoy diseñando para el usuario real o para el usuario que me gustaría tener?
- ¿He observado a alguien usar mi producto sin ayudarle?
- ¿Cuál es el edge case que he estado posponiendo? ¿Qué pasa cuando ocurre?
- ¿Mi "V2" existe en algún roadmap concreto, o es una excusa?

**Sobre tus datos:**
- ¿Tengo datos de uso reales? ¿Los miro regularmente?
- ¿Sé dónde abandonan los usuarios nuevos?
- ¿Sé qué features usa el 80% de los usuarios y cuáles solo el 5%?
- ¿Mis tickets de soporte me dicen algo sobre Product Quality, o solo sobre bugs?

**La pregunta nuclear:**
> Si tuviera que apostar mi sueldo de este mes a que sé exactamente qué necesita mi usuario principal, ¿lo haría? Si la respuesta es no — y es honesto que sea no — entonces necesito hablar con usuarios antes de tomar la siguiente decisión de producto.

---

> **Nota de navegación**: Ahora tenemos el territorio (cap 11), la mecánica (cap 12) y el usuario (cap 13). En el capítulo 14, convertiremos todo esto en una rúbrica puntuable: el Product Quality Score, gemelo del Engineering Quality Score del capítulo 10.
