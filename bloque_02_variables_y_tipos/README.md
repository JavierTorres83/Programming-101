# Bloque 2: Variables y tipos de datos

Se practica: variables, tipos de datos, pedir datos con `input()`, conversiones, operadores
y el módulo `math`. Todavía no hay condicionales ni bucles.

## Conceptos clave

### Qué es una variable
Una caja con nombre que guarda un valor. En Python no hace falta declarar el tipo: se
deduce del valor.

```python
edad = 25
nombre = "Lucas"
```

### Tipos de datos básicos

| Tipo | Guarda | Ejemplo |
|---|---|---|
| `int` | Números enteros | `edad = 25` |
| `float` | Números con decimales | `altura = 1.80` |
| `str` | Texto | `nombre = "Ana"` |
| `bool` | Verdadero o falso | `activo = True` |

Para ver el tipo de un valor: `type(edad)`.

### Asignar y modificar

```python
vidas = 3
vidas = vidas - 1    # ahora vale 2
vidas -= 1           # forma corta: ahora vale 1
total += 5           # igual a total = total + 5
```

### Reglas para nombrar variables
- Sin espacios ni tildes: `precio_unitario`, no `precio unitario`.
- No empezar con número: `nota1` sí, `1nota` no.
- Convención de Python: minúsculas y guiones bajos (`horas_trabajadas`).
- El nombre tiene que decir qué guarda: `edad`, no `x`.
- Las mayúsculas importan: `edad` y `Edad` son variables distintas.
- Las constantes (valores que no cambian) se escriben en MAYÚSCULAS: `IVA = 0.21`.

### Mostrar variables

```python
nombre = "Lucas"
edad = 25
print("Hola", nombre, "tenés", edad, "años")      # con comas
print(f"Hola {nombre}, tenés {edad} años")        # f-string (más cómodo)

precio = 1234.5
print(f"Total con IVA: {precio * 1.21:.2f}")      # 2 decimales
```

### Pedir datos al usuario
`input()` siempre devuelve **texto** (`str`), aunque el usuario escriba un número.

```python
nombre = input("¿Cómo te llamás? ")
edad = int(input("¿Cuántos años tenés? "))
altura = float(input("¿Cuánto medís? "))
```

### Conversiones

| Para obtener | Se usa |
|---|---|
| `int` desde texto | `int("25")` |
| `float` desde texto | `float("1.80")` |
| texto desde un número | `str(25)` |

Si el texto no se puede convertir (por ejemplo `int("hola")`), el programa se rompe con un
`ValueError`. Es normal por ahora: se resuelve más adelante con condicionales.

### Los tipos importan en las cuentas

```python
a = 7
b = 2
print(a / b)     # 3.5  (/ siempre da float)
print(a // b)    # 3    (división entera)
print(a % b)     # 1    (resto)
print(a ** b)    # 49   (potencia)

print("5" + "3")        # "53"  (suma de textos: los pega)
print(int("5") + int("3"))   # 8
```

### Orden de las operaciones
Igual que en matemática: primero paréntesis, después `**`, luego `*`, `/`, `//`, `%`, y al
final `+` y `-`. Ante la duda, usar paréntesis.

### Módulo `math`

```python
import math

math.pi            # 3.14159...
math.sqrt(16)      # 4.0
math.pow(2, 3)     # 8.0
round(3.14159, 2)  # 3.14
abs(-5)            # 5
```

### Errores comunes

| Mensaje de Python | Qué suele significar |
|---|---|
| `NameError: name 'x' is not defined` | Se usó una variable que no existe (tipeo o mayúsculas) |
| `TypeError: can only concatenate str...` | Se intentó sumar texto con número |
| `TypeError: unsupported operand type(s)` | Se hizo una cuenta con `input()` sin convertir a número |
| `ValueError: invalid literal for int()` | El texto ingresado no es un número válido |
| `ZeroDivisionError` | División por cero |
| El resultado "no suma" y los números se pegan | Se sumaron textos en vez de números: falta `int()` o `float()` |

## Ejercicios

1. [Ficha de un empleado](ejercicio1/ejercicio.md)
2. [Conversor de tiempo y distancia](ejercicio2/ejercicio.md)
3. [Ticket de compra](ejercicio3/ejercicio.md)
4. [Calculadora de figuras](ejercicio4/ejercicio.md)

## Para pasar al Bloque 3
- [ ] Resuelve al menos tres de los cuatro ejercicios sin que le dicten el código.
- [ ] Explica la diferencia entre `int`, `float` y `str`.
- [ ] Sabe por qué `input()` necesita conversión para hacer cuentas.
