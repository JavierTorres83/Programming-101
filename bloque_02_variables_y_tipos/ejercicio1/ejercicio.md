# Ejercicio 1: Ficha de un empleado

## Objetivo
Practicar variables, `input()`, conversiones de tipo y f-strings con cuentas porcentuales.

## Consigna
Armar un programa que genere la ficha de un empleado.

a. Pedir por consola: nombre (`str`), edad (`int`), horas trabajadas en el mes (`int`) y valor por hora (`float`).
b. Calcular el sueldo bruto (horas × valor por hora).
c. Calcular el descuento jubilatorio (11%) y el de obra social (3%) sobre el bruto, y el sueldo neto.
d. Mostrar una ficha de varias líneas con todos los datos y los montos, usando f-strings.
e. Calcular en qué año nació (aproximado, a partir de la edad y el año actual guardado en una variable).

## Pistas
- `input()` devuelve texto: convertir con `int()` o `float()` antes de hacer cuentas.
- Un 11% se calcula como `bruto * 0.11`.
- Para mostrar un monto con 2 decimales: `f"{monto:.2f}"`.

## Criterio de "listo"
- [ ] El programa no se rompe con datos válidos.
- [ ] Los montos coinciden con la cuenta hecha a mano.
- [ ] Puede explicar por qué hace falta convertir lo que devuelve `input()`.
