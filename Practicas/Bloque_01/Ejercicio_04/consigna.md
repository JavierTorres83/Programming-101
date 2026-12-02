# Ejercicio 04: Tipos de datos y conversiones

## Objetivo
Reconocer los tipos básicos (`int`, `float`, `str`, `bool`), convertir entre ellos y entender qué errores aparecen cuando no coinciden.

## Consigna
Armar un programa que explore los tipos de datos y qué pasa al mezclarlos o convertirlos.

- **a.** Crear una variable de cada tipo (`int`, `float`, `str`, `bool`) y mostrar para cada una su valor y su tipo con `type()`.
- **b.** Probar y anotar el resultado: `int(3.9)`, `int("12")`, `float("3.5")`, `float(7)`, `str(25)`. Explicar en un comentario qué pasa con los decimales en `int(3.9)`.
- **c.** Comparar `"5" + "3"` con `5 + 3` y con `int("5") + int("3")`. Probar también `"ab" * 3`. Explicar qué hace `+` y `*` con textos.
- **d.** Intentar `"Tengo " + 25 + " años"`, leer el error y corregirlo de dos maneras distintas (con `str()` y con una coma en `print`).
- **e.** Mostrar `0.1 + 0.2`. Explicar en un comentario por qué no da exactamente `0.3` y mostrar cómo compararlo usando `round(..., 2)`.
- **f.** Probar `bool(0)`, `bool(1)`, `bool("")`, `bool("hola")` y `bool("0")`. Anotar cuándo un valor se considera falso.
- **g.** Probar `int("hola")` y `int("3.5")`, leer los errores y explicar por qué fallan.

## Pistas
- `type(valor)` devuelve el tipo del valor.
- `int()` descarta la parte decimal: no redondea, corta.
- Los números decimales se guardan en binario, por eso algunos no se pueden representar de forma exacta.

## Criterio de "listo"
- [ ] El programa se ejecuta sin errores.
- [ ] Puede nombrar los cuatro tipos básicos y dar un ejemplo de cada uno.
- [ ] Entiende por qué `"5" + "3"` y `5 + 3` dan resultados distintos.
- [ ] Sabe qué error aparece al sumar texto y número, y cómo arreglarlo.
