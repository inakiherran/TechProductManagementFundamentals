# Cap 12. Decisiones de producto como sistema

---

## El producto como máquina de decisiones encadenadas

Cada producto de software es, en el fondo, una colección de decisiones que alguien tomó. No hablo de decisiones técnicas — qué framework usar, dónde hostear la base de datos. Hablo de decisiones de producto: qué puede hacer el usuario, qué no puede hacer, qué pasa cuando lo intenta, y qué ocurre después.

Estas decisiones no son independientes. Cada una genera consecuencias que alimentan a las demás. El valor por defecto de un campo determina qué datos acumulas. Los datos que acumulas determinan qué métricas puedes medir. Las métricas que mides determinan qué decides optimizar. Lo que decides optimizar determina qué nuevos defaults introduces. Es un bucle. Siempre es un bucle.

El systems thinking — la disciplina de ver sistemas en lugar de piezas — es la herramienta más infrautilizada en product management. No porque sea difícil, sino porque requiere algo que la velocidad de los sprints no favorece: **pararte a ver las conexiones antes de mover la pieza**.

Este capítulo es un intento de hacer visible la maquinaria. De nombrar las piezas. De entender que cada vez que tocas algo en tu producto, estás tirando de un hilo que llega más lejos de lo que crees.

---

## La taxonomía de las decisiones de producto

No todas las decisiones de producto son iguales. Operan a diferentes niveles de coerción, y cada nivel tiene implicaciones sistémicas distintas. Las organizo en cuatro categorías, de más suave a más dura.

### Defaults: lo que pasa si no haces nada

El default es la decisión más poderosa y más invisible del producto. Es lo que ocurre cuando el usuario no elige. Y la inmensa mayoría de los usuarios no eligen.

Ejemplos:
- ¿Las notificaciones vienen activadas o desactivadas por defecto?
- ¿El perfil es público o privado por defecto?
- ¿La vista es lista o grid por defecto?
- ¿El periodo de prueba dura 7 días o 30?

La investigación en behavioral economics es aplastante sobre esto: **la opción por defecto gana casi siempre**. No porque sea la mejor, sino porque elegir tiene un coste cognitivo y la mayoría lo evita. Esto significa que tus defaults no son neutrales. Son una declaración de intenciones. Son lo que tú, como PM, consideras que debería pasar.

La implicación sistémica es profunda: si el default de notificaciones es "todo activado", el 80%+ de tus usuarios recibirá todas las notificaciones. Si un porcentaje significativo las encuentra molestas pero no sabe (o no se molesta en) desactivarlas, acumulas irritación latente. Esa irritación no aparece en tus métricas hasta que el usuario se va. Y cuando se va, no te dice "eran las notificaciones". Te dice "simplemente dejé de usarlo".

**Regla para PMs**: antes de definir un default, pregúntate: ¿qué pasa si el 90% de los usuarios nunca cambia esto? ¿Es ese el comportamiento que quiero?

### Nudges: empujones suaves

El nudge es una sugerencia que orienta sin obligar. Le dice al usuario "creemos que deberías hacer esto" sin impedirle hacer lo contrario.

Ejemplos:
- Un tooltip que sugiere completar el perfil.
- Un banner que recomienda activar la autenticación de dos factores.
- Un onboarding que guía paso a paso pero permite saltarse cada paso.
- Un "¿Sabías que puedes...?" contextual.

Los nudges son la herramienta favorita de los equipos de growth, y con razón: son poco invasivos y pueden ser muy efectivos. Pero tienen un riesgo sistémico que pocos consideran: **la fatiga de nudges**.

Cuando un producto tiene demasiados nudges, el usuario aprende a ignorarlos todos. Es el efecto "boy who cried wolf" aplicado a UX. El tooltip que sugiere completar el perfil se convierte en ruido visual. El banner de 2FA se cierra automáticamente sin leerlo. Y cuando un nudge realmente importante aparece — "tu contraseña ha sido comprometida, cámbiala ahora" — el usuario ya está entrenado para cerrar sin mirar.

**Regla para PMs**: cada nudge que añades reduce la efectividad de todos los demás. Presupuesta tus nudges como si fueran escasos, porque lo son.

### Enforcements: reglas que no se pueden romper

El enforcement es una restricción dura del sistema. El usuario no puede hacer algo, punto. No hay forma de saltárselo.

Ejemplos:
- Contraseña mínima de 8 caracteres.
- No puedes crear un proyecto sin nombre.
- No puedes eliminar tu cuenta si tienes facturas pendientes.
- Límite de 3 workspaces en el plan gratuito.

Los enforcements son necesarios — hay decisiones que no puedes dejar a la discreción del usuario sin comprometer la integridad del sistema. Pero cada enforcement tiene un coste: **reduce la agencia del usuario**. Y la agencia reducida genera fricción.

La pregunta sistémica es: ¿el enforcement protege al sistema o protege al PM de tomar una decisión más difícil? Ejemplo: "No puedes eliminar tu cuenta si tienes facturas pendientes" es un enforcement que protege al negocio. Pero, ¿qué ve el usuario? Ve que quiere irse y no le dejan. Un enforcement mejor sería: "Para eliminar tu cuenta, primero necesitas resolver estas facturas pendientes. Aquí puedes hacerlo." El resultado es el mismo; la experiencia es radicalmente diferente.

**Regla para PMs**: cada enforcement debe venir acompañado de una explicación (por qué existe) y una salida (qué puede hacer el usuario para cumplir la restricción). Un enforcement sin salida es una trampa.

### Incentives: recompensas que moldean comportamiento

El incentivo es el motor de largo plazo. No fuerza ni sugiere — **recompensa**. Moldea el comportamiento del usuario alineando sus intereses con los del producto.

Ejemplos:
- Gamificación: puntos, badges, streaks, leaderboards.
- Descuentos por uso frecuente.
- Features desbloqueables por completar el perfil.
- Social proof: "12 personas están viendo esto ahora".

Los incentivos son el mecanismo más potente de todos porque operan en el loop más largo: crean hábitos. Un usuario que ha construido un streak de 30 días tiene un incentivo psicológico para no romperlo que va más allá de cualquier nudge o default.

Pero los incentivos mal diseñados son también los más peligrosos. Producen lo que Charles Goodhart formalizó: **"cuando una medida se convierte en objetivo, deja de ser una buena medida"**. Si incentivas que los usuarios publiquen contenido (para aumentar engagement), obtienes más contenido... pero no necesariamente mejor contenido. Si incentivas completar el perfil al 100% (para tener más datos), obtienes perfiles completos... con datos inventados.

**Regla para PMs**: diseña incentivos que recompensen el comportamiento que genuinamente beneficia al usuario, no solo las métricas que benefician al negocio. La divergencia entre ambos es la semilla del dark pattern.

---

## Feedback loops: el amplificador invisible

Las cuatro categorías anteriores no operan en el vacío. Se conectan a través de **feedback loops** — ciclos causales donde el resultado de una acción alimenta la siguiente iteración.

### Loops de refuerzo (positivos)

Un loop de refuerzo amplifica: más de A produce más de B, que produce más de A.

**Ejemplo virtuoso**: un producto con buen onboarding (nudge) → el usuario completa la configuración → el producto funciona mejor para ese usuario → el usuario lo usa más → invita a otros → más usuarios → más datos para mejorar el onboarding. Cada vuelta refuerza la anterior.

**Ejemplo vicioso**: un producto con mala documentación → los usuarios no entienden una feature → no la usan → el equipo mide bajo engagement y concluye que la feature no importa → la depriorizan → la documentación empeora aún más. Cada vuelta refuerza la degradación.

El mismo mecanismo, en dos direcciones. La diferencia entre el loop virtuoso y el vicioso muchas veces es la calidad de una sola decisión de producto.

### Loops de balance (negativos)

Un loop de balance amortigua: corrige desviaciones y busca equilibrio.

**Ejemplo**: un producto cobra por uso → el usuario usa mucho → la factura sube → el usuario optimiza su uso o busca alternativas → el uso baja → la factura baja. El sistema se autorregula.

Los loops de balance son importantes porque ponen **límites naturales** al crecimiento. Si tu modelo de negocio depende de un loop de refuerzo (más uso → más ingresos → más inversión → más features → más uso), necesitas entender qué loops de balance lo frenan. Normalmente son: coste para el usuario, complejidad creciente del producto, competencia, o simplemente los límites del mercado.

### Delays: el enemigo de la intuición

Los feedback loops rara vez son instantáneos. Hay delays — retardos entre causa y efecto. Y los delays son donde la intuición humana falla estrepitosamente.

Ejemplo: cambias tu onboarding hoy. El efecto en retención lo ves en 30 días. En esos 30 días, haces otros cinco cambios. Cuando la retención sube (o baja), ¿cuál de los seis cambios fue? No lo sabes. Y si no diseñas tu sistema de medición para aislar variables, nunca lo sabrás.

Los delays explican por qué tantos equipos de producto toman decisiones basadas en correlaciones espurias. "Lanzamos la feature X y la retención subió" — ¿seguro que fue X? ¿O fue que el competidor principal tuvo una caída de servicio esa semana?

**Regla para PMs**: desconfía de la causalidad inmediata. Si un cambio produce un efecto visible en 24 horas, probablemente estás viendo ruido, no señal. Los efectos reales de las decisiones de producto tardan semanas o meses en manifestarse.

---

## El mapa de decisiones: ver el sistema completo

Si las decisiones de producto son nodos y los feedback loops son conexiones, lo que tienes es un **grafo**. Y como todo grafo, tiene propiedades que solo se ven a nivel de sistema.

### Puntos de apalancamiento

Donella Meadows — la madre del systems thinking aplicado — identificó doce "leverage points" en cualquier sistema, ordenados de menos a más impacto. Para un producto de software, los más relevantes son:

1. **Parámetros (bajo apalancamiento)**: cambiar el valor de un límite, ajustar un precio, modificar un timeout. Fácil de hacer, poco impacto sistémico.

2. **Flujos de información (medio)**: decidir qué datos ve el usuario y cuándo. Mostrar el coste de una acción *antes* de realizarla. Hacer visible un dato que antes estaba oculto.

3. **Reglas del sistema (alto)**: quién puede hacer qué, bajo qué condiciones. Los enforcements y los permisos operan aquí.

4. **Estructura del sistema (muy alto)**: cómo se organizan los flujos. Añadir un paso de confirmación cambia la estructura. Mover una feature de un sitio a otro cambia la estructura.

5. **El objetivo del sistema (máximo)**: para qué existe el producto. Si cambias esto, todo lo demás se reevalúa.

La mayoría de los sprints operan en el nivel 1 (ajustar parámetros) y el nivel 2 (cambiar qué se muestra). Los niveles 3-5 requieren conversaciones estratégicas que muchos equipos no tienen. Y sin embargo, son los que más impacto producen.

### Efectos de segundo orden

Cada decisión de producto tiene efectos de primer orden (los que pretendías) y efectos de segundo orden (los que no pretendías pero que emergen del sistema).

**Ejemplo**: decides añadir un "modo oscuro" a tu app (decisión de producto). Primer orden: los usuarios que lo querían están contentos. Segundo orden: ahora tienes dos temas que mantener, lo que duplica el coste de QA visual. Tercer orden: cada nueva feature necesita ser diseñada y testeada en ambos temas, lo que ralentiza el delivery. Cuarto orden: la ralentización del delivery te presiona a cortar esquinas, lo que degrada la Product Quality del modo oscuro, lo que genera tickets de soporte, lo que...

No es que el modo oscuro sea mala idea. Es que la decisión tiene ramificaciones que van más allá de "dark theme = happy users". Y un PM que piensa en sistemas las ve antes de tomarla. No para paralizarse, sino para prepararse.

---

## Framework de decisión: antes de tocar la palanca

Aquí hay un proceso que he ido destilando. No es un framework con nombre propio ni pretende serlo. Es una secuencia de preguntas para hacerte antes de implementar cualquier decisión de producto no trivial.

### 1. Clasifica la decisión
¿Es un default, un nudge, un enforcement o un incentivo? Esto determina su nivel de coerción y, por tanto, su impacto en la agencia del usuario.

### 2. Identifica el loop
¿Esta decisión forma parte de algún feedback loop existente? ¿Lo refuerza o lo contrarresta? ¿Crea un loop nuevo?

Dibújalo. Literalmente. Coge papel o una pizarra y dibuja: "si pasa A → entonces B → entonces C → ¿vuelve a A?". Si vuelve, tienes un loop. Si el loop es de refuerzo, pregúntate si es virtuoso o vicioso. Si es de balance, pregúntate si el equilibrio al que tiende es el que quieres.

### 3. Busca los efectos de segundo orden
¿Qué pasa después de que pase lo que quieres que pase? No solo el primer efecto. El segundo. El tercero. ¿Hay algún efecto no deseado que sea probable?

### 4. Evalúa la reversibilidad
¿Puedes deshacer esta decisión si no funciona? Los defaults y nudges suelen ser reversibles. Los enforcements y los incentivos que crean hábitos no lo son — o al menos, deshacerlos tiene un coste alto (usuarios enfadados, métricas que caen temporalmente, hábitos rotos).

**Regla**: las decisiones irreversibles merecen más análisis. Las reversibles merecen más velocidad.

### 5. Verifica coherencia
¿Esta decisión es consistente con las decisiones que ya existen en el producto? ¿Sigue los mismos patrones? ¿Usa el mismo vocabulario? ¿Genera las mismas expectativas?

Vuelve a las tres C del capítulo 11: ¿la coherencia se mantiene? ¿La completitud mejora? ¿La comunicación es clara?

### 6. Define la señal
¿Cómo sabrás si esta decisión funcionó? ¿Qué métrica moverá? ¿En qué plazo? ¿Puedes aislar su efecto del ruido?

Si no puedes responder esto antes de implementar, no sabrás evaluarla después. Y una decisión que no puedes evaluar es una decisión que no puedes aprender.

---

## Las decisiones que no tomas

Hay una última idea que merece su propio espacio: **las decisiones que no tomas también son decisiones**. Y tienen efectos sistémicos.

Cada vez que pospones una decisión — "ya veremos cómo manejar los edge cases", "de momento dejamos el error genérico", "el onboarding lo mejoramos después" — estás eligiendo un default implícito. Y ese default implícito suele ser el peor posible: el que emerge de la ausencia de diseño.

Los productos con baja Product Quality no suelen ser productos donde se tomaron malas decisiones. Son productos donde **muchas decisiones simplemente no se tomaron**. Nadie decidió qué pasa cuando el usuario tiene 0 proyectos — simplemente se quedó una pantalla vacía. Nadie decidió qué mensaje mostrar cuando la API falla — simplemente se quedó un "Error 500". Nadie decidió qué notificaciones activar por defecto — simplemente se activaron todas.

La ausencia de decisión es una decisión con la peor nota posible en las tres C: no es coherente (porque es accidental), no es completa (porque no cubre el caso), y no comunica nada (porque nadie pensó en el mensaje).

**La disciplina del PM no es solo tomar buenas decisiones. Es asegurarse de que las decisiones se toman.**

---

## Lo que un PM debe preguntar(se)

**Sobre tus decisiones:**
- ¿Puedo listar los 5 defaults más importantes de mi producto? ¿Son los que quiero que el 90% de los usuarios experimenten?
- ¿Cuántos nudges activos tenemos? ¿Alguno ha dejado de funcionar por fatiga?
- ¿Cada enforcement tiene una explicación visible y una salida clara para el usuario?
- ¿Nuestros incentivos recompensan el comportamiento que beneficia al usuario, o solo las métricas del negocio?

**Sobre los loops:**
- ¿Puedo dibujar el feedback loop principal de mi producto? ¿Es de refuerzo o de balance?
- ¿Hay algún loop vicioso que estemos alimentando sin darnos cuenta?
- ¿Cuánto delay hay entre nuestras decisiones y sus efectos medibles? ¿Estamos atribuyendo causalidad donde solo hay correlación?

**Sobre el sistema:**
- ¿Cuál fue la última decisión de producto que tomamos en el nivel 4-5 (estructura / objetivo del sistema) en vez de en el nivel 1 (ajustar un parámetro)?
- ¿Hay decisiones importantes que simplemente no hemos tomado — y cuyo default accidental está degradando la experiencia?

---

> **Nota de navegación**: Hemos visto la mecánica del sistema. En el capítulo 13, miraremos al otro lado de la ecuación: el usuario. Porque de nada sirve diseñar un sistema de decisiones coherente si no entiendes para quién lo estás diseñando — y, sobre todo, si te estás mintiendo sobre lo que ese usuario necesita.
