# Ejercicio 09: Booleanos: comparaciones y operadores lógicos

## Objetivo
Entender que las comparaciones producen valores `bool` y cómo combinarlos con `and`, `or` y `not`. Es la base de los condicionales.

## Consigna
Armar un programa que evalúe expresiones y muestre si son verdaderas o falsas. Todavía no hay `if`: solo se muestran los resultados. **Predecir** cada resultado antes de ejecutar.

- **a.** Con `edad = 20` y `tiene_entrada = True`, mostrar: `edad >= 18`, `edad == 18`, `edad != 18`, `edad < 18`, `edad <= 20` y `tiene_entrada`.
- **b.** Mostrar si un número es par (`numero % 2 == 0`) y si es múltiplo de 5. Probar con 12, 15 y 20 cambiando el valor de la variable.
- **c.** Con las mismas variables del punto a, mostrar: `edad >= 18 and tiene_entrada`, `edad >= 18 or tiene_entrada`, `not tiene_entrada`. Cambiar `tiene_entrada` a `False` y volver a mostrar.
- **d.** Completar la tabla de verdad de `and` y `or` mostrando las cuatro combinaciones de `True` y `False` para cada uno.
- **e.** Mostrar `0 < 5 < 10` y `0 < 15 < 10`. Explicar en un comentario cómo se leen estas comparaciones encadenadas.
- **f.** Mostrar `"hola" == "Hola"`, `"hola" < "mundo"` y `"ho" in "hola"`.
- **g.** Explicar en un comentario la diferencia entre `=` y `==`. Provocar un error escribiendo `print(edad = 20)` y leer el mensaje.

## Pistas
- Una comparación siempre da `True` o `False`, y se puede guardar en una variable: `es_mayor = edad >= 18`.
- `and` es verdadero solo si **ambos** lados lo son; `or`, si **al menos uno** lo es.
- `=` guarda un valor en una variable; `==` pregunta si dos valores son iguales.

## Criterio de "listo"
- [ ] El programa se ejecuta sin errores.
- [ ] Acertó (o entendió por qué falló) cada predicción.
- [ ] Puede completar de memoria la tabla de verdad de `and` y `or`.
- [ ] Sabe cuál es la diferencia entre `=` y `==`.
