# Ejercicio 3: Ticket de compra

## Objetivo
Integrar varias variables y cuentas para armar un resultado prolijo.

## Consigna
Armar un programa que genere el ticket de una compra de tres productos.

a. Pedir nombre, precio unitario y cantidad de cada uno de los tres productos.
b. Calcular el subtotal de cada producto y el subtotal general.
c. Aplicar un descuento (porcentaje que ingresa el usuario) sobre el subtotal general.
d. Calcular el IVA (21%) sobre el monto con descuento y el total final.
e. Mostrar un ticket prolijo, con una línea por producto, subtotal, descuento, IVA y total.
f. Si el cliente paga con un billete que ingresa por consola, mostrar el vuelto (solo el monto, sin desglosar billetes).

## Pistas
- Conviene pensar primero en papel qué datos entran y qué cuentas hay que hacer.
- Un descuento de 10% es multiplicar por `10 / 100`.
- Nombrar las variables con claridad: `precio1`, `cantidad1`, `subtotal1`, etc.
- El IVA va como constante en mayúsculas al principio del programa: `IVA = 0.21`.

## Criterio de "listo"
- [ ] El ticket muestra cada producto, el descuento, el IVA y el total.
- [ ] Los montos se muestran con 2 decimales.
- [ ] Los resultados coinciden con una cuenta hecha a mano.
