# Ejercicio 08: Matemática en código

## Objetivo
Usar la división entera, el resto y el módulo `math` para resolver problemas numéricos.

## Consigna
Armar un programa que resuelva distintos problemas usando `//`, `%` y el módulo `math`. No hay que pedir datos: se usan valores escritos en el código.

- **a.** Descomponer 7384 segundos en horas, minutos y segundos restantes.
- **b.** Dado un monto entero de 3740 pesos, calcular cuántos billetes de 1000, 500, 100 y 10 hacen falta, usando siempre el resto de la cuenta anterior para la siguiente. Mostrar también cuánto sobra.
- **c.** Dado el número 472, obtener por separado sus centenas, decenas y unidades usando solo `//` y `%`.
- **d.** Calcular la hipotenusa de un triángulo rectángulo de catetos 3 y 4 con `math.sqrt` y con `** 0.5`. Comprobar que dan lo mismo.
- **e.** Con radio 2, calcular el área y la circunferencia de un círculo usando `math.pi`. Mostrar los resultados redondeados a 2 decimales con `round()`.
- **f.** Mostrar `math.floor(7.8)`, `math.ceil(7.2)`, `round(7.5)`, `round(8.5)`, `abs(-12)`, `min(4, 9, 2)` y `max(4, 9, 2)`. Anotar qué hace cada función.

## Pistas
- Para los billetes: `billetes_1000 = monto // 1000` y después `resto = monto % 1000`.
- Para obtener un dígito: `472 // 100` da la centena; `472 % 100` descarta la centena.
- Hay que escribir `import math` al principio del archivo.
- Comparar `round(7.5)` con `round(8.5)`: Python redondea al par más cercano cuando está justo en el medio.

## Criterio de "listo"
- [ ] El programa se ejecuta sin errores.
- [ ] Probar con 7384 segundos: debe dar 2 h, 3 min y 4 s.
- [ ] Probar con 3740 pesos: debe dar 3 billetes de 1000, 1 de 500, 2 de 100 y 4 de 10, sin resto.
- [ ] Puede explicar para qué sirven `//` y `%` en cada uno de los problemas.
