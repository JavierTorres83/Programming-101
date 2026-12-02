# Bloque 1: Primeros pasos

Se practica: mostrar texto con `print()`, comentarios, cuentas con números y lectura de
errores. Todavía no hay variables ni datos ingresados por el usuario.

## Conceptos clave

### Mostrar en pantalla

```python
print("Hola, mundo")        # muestra el texto y salta de línea
print()                     # línea en blanco
print("Hola", "mundo")      # varios valores separados por coma: se muestran con un espacio
print("Hola", end="")       # sin saltar de línea al final
```

### Reglas de oro
- El texto va entre comillas (`"hola"` o `'hola'`), y hay que cerrarlas.
- Los paréntesis se abren y se cierran de a pares.
- Las mayúsculas importan: `print` funciona, `Print` no.
- Python ejecuta de arriba hacia abajo, una línea por vez.
- La sangría (espacios al inicio de la línea) importa: por ahora, todas las líneas empiezan pegadas al margen.

### Comentarios

```python
# Esto es un comentario: Python lo ignora
print("Hola")  # también se puede al final de una línea
```

Comentar una línea de código con `#` hace que deje de ejecutarse, sin borrarla.

### Cuentas con números

| Operador | Operación | Ejemplo | Resultado |
|---|---|---|---|
| `+` | Suma | `5 + 3` | `8` |
| `-` | Resta | `10 - 4` | `6` |
| `*` | Multiplicación | `6 * 7` | `42` |
| `/` | División (siempre con decimales) | `7 / 2` | `3.5` |
| `//` | División entera | `7 // 2` | `3` |
| `%` | Resto | `17 % 5` | `2` |
| `**` | Potencia | `2 ** 3` | `8` |

### Texto y cuentas juntos

```python
print("2 + 2 =", 2 + 2)       # forma simple: coma entre el texto y la cuenta
print("2 + 2 = " + 2 + 2)     # ERROR: no se puede sumar texto con número
```

### Errores comunes

| Mensaje de Python | Qué suele significar |
|---|---|
| `SyntaxError: unterminated string literal` | Falta cerrar una comilla |
| `SyntaxError: '(' was never closed` | Falta cerrar un paréntesis |
| `SyntaxError: unmatched ')'` | Sobra un paréntesis |
| `SyntaxError: invalid syntax` | Hay algo mal escrito en esa línea (o en la anterior) |
| `NameError: name 'Print' is not defined` | Mayúscula o nombre mal escrito |
| `TypeError: can only concatenate str...` | Se intentó sumar texto con número |

**Cómo leer un error:** Python indica el archivo, la línea y el tipo de error. Conviene
empezar por la última línea del mensaje, que dice qué pasó.

## Ejercicios

1. [Tarjeta de presentación](ejercicio1/ejercicio.md)
2. [Dibujo con texto](ejercicio2/ejercicio.md)
3. [Cuentas de situaciones reales](ejercicio3/ejercicio.md)
4. [Cazar errores](ejercicio4/ejercicio.md)

## Para pasar al Bloque 2
- [ ] Resuelve los ejercicios 1, 2 y 4 sin que le dicten el código.
- [ ] Explica la diferencia entre `/` y `//`.
- [ ] Sabe leer un mensaje de error y encontrar la línea que falla.
