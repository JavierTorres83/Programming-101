# Ejercicio 10: Integrador: liquidación de sueldo

## Objetivo
Integrar todo lo del bloque: constantes, entrada de datos, conversiones, operadores, `//` y `%`, f-strings y booleanos.

## Consigna
Armar un programa que pida los datos de un empleado y genere su recibo de sueldo.

- **a.** Definir como constantes los porcentajes de descuento (jubilación 11%, obra social 3%) y el porcentaje de adicional por antigüedad (1% por año).
- **b.** Pedir por consola: nombre, horas trabajadas en el mes, valor por hora y años de antigüedad. Convertir cada dato al tipo adecuado.
- **c.** Calcular el sueldo básico (horas × valor por hora), el adicional por antigüedad y el sueldo bruto (básico + adicional).
- **d.** Calcular los dos descuentos sobre el bruto y el sueldo neto.
- **e.** Mostrar el recibo con f-strings: nombre, cada concepto y cada monto con 2 decimales.
- **f.** Calcular cuántos billetes de 1000, 500 y 100 hacen falta para pagar la parte entera del sueldo neto, y cuánto queda como resto.
- **g.** Mostrar con un booleano si el sueldo neto supera los 500000: `f"¿Supera 500000? {neto > 500000}"`.
- **h.** Mostrar el tipo (`type()`) de cada una de las variables ingresadas.

## Pistas
- Pensar primero en papel qué datos entran, qué cuentas hay que hacer y en qué orden.
- Un adicional de 1% por año es `basico * ADICIONAL_ANTIGUEDAD * anios`.
- Para la parte entera de un número con decimales: `int(neto)`.
- Poner las constantes arriba de todo y en mayúsculas.

## Criterio de "listo"
- [ ] El programa se ejecuta sin errores.
- [ ] Probar con 160 horas, 5000 por hora y 4 años: el neto debe dar 715520.
- [ ] No hay números "sueltos" en las cuentas: los porcentajes están en constantes.
- [ ] Puede explicar qué tipo tiene cada variable y por qué.
