# Ejercicio 07: Entrada de datos

## Objetivo
Pedirle datos al usuario con `input()`, entender por qué siempre devuelve texto y convertirlo al tipo adecuado.

## Consigna
Armar un programa interactivo que pida datos al usuario y los use en cuentas.

- **a.** Pedir el nombre con `input()` y mostrar un saludo usando un f-string: `f"Hola, {nombre}"`.
- **b.** Pedir dos números y mostrar su "suma" **sin convertir**. Observar el resultado y explicar en un comentario por qué los números se pegan.
- **c.** Repetir el punto b convirtiendo con `int()` y comprobar que ahora suma bien.
- **d.** Pedir la edad (`int`) y mostrar cuántos años va a tener en 10 años y en qué año nació (guardar el año actual en una constante).
- **e.** Pedir la altura en metros (`float`) y mostrarla también en centímetros. Mostrar el tipo de la variable antes y después de convertirla.
- **f.** Pedir tres notas, calcular el promedio y mostrarlo con 2 decimales usando `f"{promedio:.2f}"`.
- **g.** Ejecutar el programa e ingresar a propósito un texto que no es un número donde se espera uno. Leer el error y explicar por qué ocurre.

## Pistas
- `input("mensaje")` muestra el mensaje y espera que el usuario escriba.
- Convertir apenas se recibe el dato: `edad = int(input("Edad: "))`.
- Para decimales se usa `float()`, y se escriben con punto: `1.75`.

## Criterio de "listo"
- [ ] El programa se ejecuta sin errores.
- [ ] Puede explicar por qué `input()` necesita conversión para hacer cuentas.
- [ ] Sabe qué función usar para convertir a entero y a decimal.
- [ ] Entiende qué error aparece al ingresar un dato inválido y por qué todavía no se puede evitar.
