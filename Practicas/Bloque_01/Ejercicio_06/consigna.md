# Ejercicio 06: Texto como dato

## Objetivo
Entender que un texto (`str`) es un dato con el que se puede operar: medirlo, recortarlo, transformarlo y combinarlo.

## Consigna
Dadas las variables `nombre = "Ana María"` y `apellido = "Gómez"`, armar un programa que las manipule.

- **a.** Unir nombre y apellido en una nueva variable `completo` usando `+` (con un espacio en el medio) y mostrarla.
- **b.** Mostrar la longitud de `completo` con `len()`, y el texto en mayúsculas, en minúsculas y con la primera letra de cada palabra en mayúscula (`upper()`, `lower()`, `title()`).
- **c.** Mostrar la primera letra, la última letra y los tres primeros caracteres de `completo` usando índices y cortes (`[0]`, `[-1]`, `[:3]`).
- **d.** Reemplazar todas las letras `a` por `@` con `replace()` y mostrar el resultado. Mostrar también que la variable original no cambió.
- **e.** Construir una línea separadora de 30 guiones sin escribirlos a mano, usando el operador `*`.
- **f.** Mostrar `"Ana" in completo`, `"ana" in completo` y `"Ana" == "ana"`. Explicar en un comentario qué diferencia hay entre `in` y `==`.
- **g.** Intentar cambiar la primera letra con `completo[0] = "X"`, leer el error y explicar qué significa que los textos son inmutables.

## Pistas
- Los índices empiezan en 0: la primera letra es `texto[0]`; los negativos cuentan desde el final.
- `texto[a:b]` toma desde la posición `a` hasta antes de la `b`.
- Los métodos de texto devuelven un texto nuevo, no modifican el original.

## Criterio de "listo"
- [ ] El programa se ejecuta sin errores.
- [ ] Puede explicar por qué el primer carácter de un texto es el índice 0.
- [ ] Sabe que los métodos de texto no modifican el original.
- [ ] Entiende la diferencia entre `in` (está contenido) e `==` (es igual).
