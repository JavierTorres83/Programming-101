# Ejercicio 02: Operadores y precedencia

## Objetivo
Dominar los operadores aritméticos de Python y el orden en que se resuelven.

## Consigna
Armar un programa que ponga a prueba los operadores aritméticos. Antes de ejecutar cada grupo de cuentas, **predecir** el resultado y anotarlo en un comentario; después comparar con lo que muestra Python.

- **a.** Mostrar el resultado de `7 + 3`, `7 - 3`, `7 * 3`, `7 / 3`, `7 // 3`, `7 % 3` y `7 ** 3`. Anotar en un comentario qué hace cada operador.
- **b.** Predecir y luego comprobar: `2 + 3 * 4`, `(2 + 3) * 4`, `10 - 4 - 3`, `2 ** 3 ** 2`, `-2 ** 2` y `(-2) ** 2`.
- **c.** Predecir y luego comprobar: `17 / 5`, `17 // 5`, `17 % 5`, `-7 // 2` y `-7 % 2`. Explicar en un comentario qué relación hay entre `//` y `%`.
- **d.** Mostrar el resultado de `8 / 2` y de `8 // 2` y observar si el tipo de resultado es el mismo (mirarlo con `type()`).
- **e.** Calcular la raíz cuadrada de 81 usando solo el operador `**` (sin `math`).
- **f.** Provocar una división por cero (`10 / 0`) y leer el mensaje de error. Después comentar esa línea para que el programa siga corriendo.

## Pistas
- Orden de resolución: paréntesis, `**`, `*` `/` `//` `%`, y al final `+` `-`.
- Raíz cuadrada = elevar a la `0.5`.
- Para el punto c, pensar: `a == (a // b) * b + (a % b)`.

## Criterio de "listo"
- [ ] El programa se ejecuta sin errores.
- [ ] Acertó (o entendió por qué falló) cada predicción del punto b y c.
- [ ] Puede explicar la diferencia entre `/` y `//` y para qué sirve `%`.
- [ ] Sabe cuál de los operadores aritméticos tiene más prioridad y cómo cambiarla.
