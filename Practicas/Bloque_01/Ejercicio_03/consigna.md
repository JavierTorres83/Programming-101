# Ejercicio 03: Variables y asignación

## Objetivo
Entender qué es una variable, cómo cambia su valor a lo largo del programa y cómo nombrarla bien.

## Consigna
Armar un programa que cree variables, las modifique y siga paso a paso lo que va valiendo cada una.

- **a.** Crear variables para nombre, edad, altura y si es estudiante, y mostrarlas en un solo `print()`.
- **b.** Completar y **predecir** antes de ejecutar: `x = 5`, `y = x`, `x = 10`. ¿Cuánto vale `y` al final? Mostrarlo y explicar en un comentario por qué.
- **c.** Dado `a = 3` y `b = 8`, intercambiar sus valores usando una tercera variable auxiliar. Mostrar `a` y `b` antes y después.
- **d.** Repetir el intercambio sin variable auxiliar, usando la asignación múltiple de Python (`a, b = b, a`).
- **e.** Partir de `puntos = 100` y aplicar, en este orden, `puntos += 20`, `puntos -= 5`, `puntos *= 2`, `puntos //= 3`. Anotar en un comentario cuánto vale `puntos` después de cada línea y comprobarlo con `print()`.
- **f.** Probar estos nombres y anotar cuáles Python acepta y cuáles no: `edad`, `2da_nota`, `mi edad`, `nota_1`, `Edad`, `total$`. Los inválidos van comentados con una nota del error que dan.
- **g.** Crear una constante (por convención, en mayúsculas) como `IVA = 0.21` y usarla en una cuenta con un precio.

## Pistas
- Una variable es un nombre que apunta a un valor: modificar `x` después de `y = x` no cambia `y`.
- Para el intercambio con auxiliar: guardar primero uno de los valores en `aux`.
- Python distingue mayúsculas de minúsculas: `edad` y `Edad` son variables distintas.

## Criterio de "listo"
- [ ] El programa se ejecuta sin errores.
- [ ] Puede explicar con sus palabras qué es una variable y qué es asignar.
- [ ] Entiende por qué `y` no cambia en el punto b.
- [ ] Sabe qué reglas tiene que cumplir un nombre de variable y cuál es la convención para nombrarlas.
