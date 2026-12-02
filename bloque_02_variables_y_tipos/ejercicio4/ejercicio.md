# Ejercicio 4: Calculadora de figuras

## Objetivo
Practicar el módulo `math`, constantes y la diferencia entre `/` y `//`.

## Consigna
Armar un programa que calcule datos de dos figuras a partir de datos del usuario.

a. Pedir base y altura de un rectángulo y mostrar su área, su perímetro y la longitud de su diagonal (`math.sqrt`).
b. Pedir el radio de un círculo y mostrar su área y su circunferencia (`math.pi`).
c. Calcular cuántos de esos círculos "caben" en el área del rectángulo (cociente de áreas), mostrado con decimales y también como número entero.
d. Mostrar el resultado del punto c con `/` y con `//`, y probar por qué difieren.
e. Guardar `math.pi` y el valor de 100 (para porcentajes) en constantes en lugar de escribirlos varias veces.

## Pistas
- Hay que escribir `import math` al principio del archivo.
- La diagonal sale de `math.sqrt(base ** 2 + altura ** 2)`.
- El cociente de áreas es una estimación: no tiene en cuenta cómo se acomodan los círculos.

## Criterio de "listo"
- [ ] Probar con base 10, altura 5 y radio 1: el área del rectángulo debe dar 50.
- [ ] Muestra todos los resultados con texto y unidades.
- [ ] Puede explicar la diferencia entre `/` y `//` en el punto d.
