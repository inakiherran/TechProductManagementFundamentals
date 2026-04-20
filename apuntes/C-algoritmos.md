# Anexo C. Algoritmos: el mínimo viable

> **Para qué existe este anexo**: no vas a implementar un Merge Sort. Pero necesitas intuición suficiente para saber cuándo el rendimiento es un problema real vs un problema imaginario, y qué preguntar cuando lo sea.

---

## C.1 Big-O: lo que realmente significa

Big-O describe **cómo crece el tiempo (o memoria) de una operación cuando crece el input**. No es un número exacto — es una categoría de comportamiento.

| Notación | Nombre | Intuición | Ejemplo real |
|----------|--------|-----------|-------------|
| **O(1)** | Constante | Da igual cuántos datos haya. Instantáneo. | Buscar en un hash map por clave. Acceder a un elemento por índice. |
| **O(log n)** | Logarítmico | Duplicar los datos añade un paso. Muy eficiente. | Búsqueda binaria. Consulta por índice en PostgreSQL (B-Tree). |
| **O(n)** | Lineal | El doble de datos = el doble de tiempo. Razonable. | Recorrer una lista. `SELECT * FROM users` sin índice con filtro. |
| **O(n log n)** | Linearítmico | Un poco peor que lineal. El estándar de ordenación. | Ordenar una lista (Merge Sort, Quick Sort). |
| **O(n²)** | Cuadrático | Se dispara rápido. 10K elementos = 100M operaciones. | Comparar cada elemento con todos los demás. Nested loops sin optimizar. |
| **O(2ⁿ)** | Exponencial | Intratable con inputs medianamente grandes. | Ciertos problemas de combinatoria sin memoización. |

### La regla práctica

- **O(1) a O(n log n)**: generalmente no te preocupes. Escala bien.
- **O(n²)**: funciona con 100 elementos. Con 100K, tu servidor llora. Pregunta si se puede evitar.
- **O(2ⁿ)**: si aparece en producción, algo está muy mal.

### Lo que Big-O NO te dice

- **Constantes ocultas**: un O(n) puede ser más lento que un O(n²) para inputs pequeños si la constante es enorme.
- **Memoria**: Big-O aplica también a espacio. Un algoritmo rápido que necesita 10GB de RAM puede ser peor que uno más lento que usa 100MB.
- **Caso real vs caso teórico**: Big-O es el *peor caso* (normalmente). El caso promedio puede ser mucho mejor.

---

## C.2 Las estructuras de datos que importan

No necesitas saber implementarlas. Necesitas saber **qué resuelve cada una**.

| Estructura | Para qué sirve | Operación fuerte | Dónde la ves |
|------------|----------------|-------------------|-------------|
| **Array / Lista** | Colección ordenada | Acceso por índice O(1) | En todas partes. JSON arrays. |
| **Hash Map / Dict** | Buscar por clave | Búsqueda O(1) | Caché, config, lookups. Redis. |
| **Cola (Queue)** | Procesar en orden (FIFO) | Insertar/sacar O(1) | Task queues, Celery, SQS. |
| **Pila (Stack)** | Último en entrar, primero en salir (LIFO) | Push/pop O(1) | Call stack, undo/redo. |
| **Árbol (B-Tree)** | Búsqueda ordenada eficiente | Búsqueda O(log n) | Índices de bases de datos. |
| **Grafo** | Relaciones entre entidades | Depende del algoritmo | Redes sociales, dependencias, routing. |

**Regla para PMs**: si alguien propone "recorrer todos los usuarios para encontrar uno", pregunta si hay un índice o un hash map. Eso es la diferencia entre O(n) y O(1).

---

## C.3 Cuándo importa el rendimiento (y cuándo no)

### Sí importa

- **Endpoints que se llaman miles de veces por minuto**: un O(n²) dentro de un endpoint de alta frecuencia mata tu servidor.
- **Queries a la base de datos sin índice**: un `SELECT WHERE email = ?` sin índice sobre una tabla de millones de filas es un full table scan — O(n) cuando podría ser O(log n).
- **Loops dentro de loops en código de negocio**: "para cada pedido, recorre todos los productos" es O(n×m). Con datasets grandes, explota.
- **Procesamiento batch**: si procesas millones de registros diarios, la complejidad algorítmica manda.

### No importa (tanto)

- **Código que se ejecuta una vez al día**: si tu cron job tarda 3 segundos en vez de 0.3, probablemente nadie lo nota.
- **Scripts internos de admin**: optimizar un script que ejecutas tú manualmente es premature optimization.
- **Endpoints de baja frecuencia con datos pequeños**: si tu tabla tiene 200 filas, un full table scan es instantáneo.
- **Prototipos y MVPs**: la velocidad de desarrollo importa más que la velocidad de ejecución. Optimiza cuando tengas datos reales de uso.

### La frase que necesitas recordar

> "Premature optimization is the root of all evil." — Donald Knuth
>
> Pero **no optimizar nunca** también es un problema. La clave es: **mide antes de optimizar**.

---

## C.4 Lo que un PM debe preguntar al equipo

1. **"¿Ese endpoint hace un full table scan?"** — Si sí, pregunta si hay un índice que lo evite.
2. **"¿Cuál es la complejidad de esa operación?"** — No necesitas entender la demostración. Solo necesitas saber si es O(n), O(n²), etc., y contra cuántos datos corre.
3. **"¿Tenemos benchmarks?"** — ¿Se ha medido el rendimiento con datos de producción real, o solo con 10 registros de prueba?
4. **"¿Qué pasa con 10x más datos?"** — Si hoy funciona con 10K usuarios, ¿funcionará con 100K? Esto es exactamente lo que Big-O predice.
5. **"¿Dónde está el bottleneck?"** — ¿Es la DB? ¿La red? ¿Un cálculo en la app? No optimices lo que no es el cuello de botella.
6. **"¿Estamos cacheando lo que se puede cachear?"** — Muchas veces el problema no es el algoritmo sino que se recalcula algo que no cambia (ver Cap. 4 sobre caching).

---

## C.5 Cheat sheet visual

```
Input size:     10      100     1,000    10,000    100,000
─────────────────────────────────────────────────────────
O(1)            ●       ●       ●        ●         ●         (siempre rápido)
O(log n)        ●       ●       ●        ●         ●         (casi siempre rápido)
O(n)            ●       ●       ●        ●~        ●●        (crece, pero manejable)
O(n log n)      ●       ●       ●●       ●●●       ●●●●      (el estándar de sort)
O(n²)           ●       ●●      ●●●●●    💀        💀💀       (peligro con datos grandes)
O(2ⁿ)           ●●      💀      💀💀💀    💀💀💀💀   💀💀💀💀💀   (no.)
```

El punto clave: la diferencia entre O(n) y O(n²) es irrelevante con 10 elementos. Con 100K, es la diferencia entre "funciona" y "se cae".
