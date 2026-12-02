# Bloque 01: Fundamentos de programación

Conceptos básicos para empezar a programar con Python: mostrar información, operar con
números, guardar datos en variables, entender los tipos de datos, trabajar con texto, pedir
datos al usuario, evaluar condiciones (como valores verdadero/falso) y leer errores.
Todavía no hay condicionales (`if`), bucles ni funciones.

## 1. Mostrar en pantalla y comentarios

```python
print("Hola, mundo")         # muestra el texto y salta de línea
print()                      # línea en blanco
print("Hola", "mundo")       # varios valores: se separan con un espacio
print("a", "b", sep="-")     # sep cambia el separador: a-b
print("Hola", end="")        # end cambia lo que se agrega al final (por defecto, un salto de línea)
```

Caracteres especiales dentro de un texto:

| Código | Qué hace |
|---|---|
| `\n` | Salto de línea |
| `\t` | Tabulación |
| `\"` | Una comilla doble dentro de un texto entre comillas dobles |
| `\\` | Una barra invertida |

Comentarios: notas para las personas, Python los ignora.

```python
# Comentario de una línea
print("Hola")  # También se puede al final de una línea
```

Comentar una línea de código con `#` hace que deje de ejecutarse, sin borrarla.

**Reglas de oro:**
- El texto va entre comillas (`"hola"` o `'hola'`) y hay que cerrarlas.
- Los paréntesis se abren y se cierran de a pares.
- Las mayúsculas importan: `print` funciona, `Print` no.
- Python ejecuta de arriba hacia abajo, una línea por vez.
- La sangría (espacios al inicio de la línea) importa: por ahora, todas las líneas empiezan pegadas al margen.

## 2. Operadores aritméticos

| Operador | Operación | Ejemplo | Resultado |
|---|---|---|---|
| `+` | Suma | `7 + 3` | `10` |
| `-` | Resta | `7 - 3` | `4` |
| `*` | Multiplicación | `7 * 3` | `21` |
| `/` | División (siempre da `float`) | `7 / 2` | `3.5` |
| `//` | División entera (cociente) | `7 // 2` | `3` |
| `%` | Resto | `7 % 2` | `1` |
| `**` | Potencia | `2 ** 3` | `8` |

**Relación entre `//` y `%`:** `a == (a // b) * b + (a % b)`.

**Orden de resolución (de mayor a menor prioridad):**
1. Paréntesis `( )`
2. Potencia `**` (se resuelve de derecha a izquierda: `2 ** 3 ** 2` es `2 ** 9`)
3. `*`, `/`, `//`, `%` (de izquierda a derecha)
4. `+`, `-` (de izquierda a derecha)

Ante la duda, usar paréntesis. Ojo con los negativos: `-2 ** 2` es `-(2 ** 2)`, o sea `-4`.

Una división por cero (`10 / 0`) rompe el programa con `ZeroDivisionError`.

## 3. Variables y asignación

Una variable es un nombre que apunta a un valor. Se crea al asignarle uno con `=`. En Python
no hace falta declarar el tipo: se deduce del valor.

```python
edad = 25
nombre = "Lucas"
vidas = 3
vidas = vidas - 1    # modificar usando su propio valor (ahora vale 2)
vidas -= 1           # forma corta (ahora vale 1)
```

Operadores de asignación: `+=`, `-=`, `*=`, `/=`, `//=`, `%=`, `**=`.

**Una variable copia el valor, no el vínculo:**

```python
x = 5
y = x       # y vale 5
x = 10      # x cambia, y sigue valiendo 5
```

**Intercambiar dos variables:**

```python
a, b = 3, 8
aux = a             # con variable auxiliar
a = b
b = aux

a, b = b, a         # con asignación múltiple (forma de Python)
```

**Reglas para nombrar variables:**
- Sin espacios ni tildes ni símbolos: `precio_unitario`, no `precio unitario` ni `precio$`.
- No empezar con número: `nota1` sí, `1nota` no.
- Convención de Python: minúsculas y guiones bajos (`horas_trabajadas`).
- El nombre tiene que decir qué guarda: `edad`, no `x`.
- Las mayúsculas importan: `edad` y `Edad` son variables distintas.
- Las **constantes** (valores que no cambian) se escriben en MAYÚSCULAS: `IVA = 0.21`.

## 4. Tipos de datos

| Tipo | Guarda | Ejemplo |
|---|---|---|
| `int` | Números enteros | `edad = 25` |
| `float` | Números con decimales (se escriben con punto) | `altura = 1.80` |
| `str` | Texto | `nombre = "Ana"` |
| `bool` | Verdadero o falso | `activo = True` |

`type(valor)` devuelve el tipo de un valor: `type(25)` da `<class 'int'>`.

**Conversiones:**

| Para obtener | Se usa | Ejemplos |
|---|---|---|
| `int` | `int(x)` | `int("12")` da `12`; `int(3.9)` da `3` (corta, no redondea) |
| `float` | `float(x)` | `float("3.5")` da `3.5`; `float(7)` da `7.0` |
| `str` | `str(x)` | `str(25)` da `"25"` |
| `bool` | `bool(x)` | `bool(0)`, `bool("")` dan `False`; casi todo lo demás da `True` |

Si el texto no se puede convertir (`int("hola")` o `int("3.5")`) el programa se rompe con un
`ValueError`.

**Los tipos importan:**

```python
print("5" + "3")           # "53"  (con textos, + los pega)
print(5 + 3)               # 8
print(int("5") + int("3")) # 8
print("ab" * 3)            # "ababab"  (con textos, * los repite)
print("Tengo " + 25)       # TypeError: no se puede sumar texto con número
```

**Precisión de los decimales:** los `float` se guardan en binario y algunos valores no se
pueden representar de forma exacta: `0.1 + 0.2` da `0.30000000000000004`. Para comparar o
mostrar, conviene redondear: `round(0.1 + 0.2, 2)` da `0.3`.

## 5. Texto (`str`)

Un texto es una secuencia de caracteres con la que se puede operar.

```python
completo = "Ana Gómez"

len(completo)               # 9  (cantidad de caracteres)
completo.upper()            # "ANA GÓMEZ"
completo.lower()            # "ana gómez"
completo.title()            # "Ana Gómez"  (primera letra de cada palabra en mayúscula)
completo.replace("a", "@")  # "An@ Gómez"
"-" * 20                    # "--------------------"
```

**Índices y cortes:** las posiciones empiezan en 0 y los negativos cuentan desde el final.

```python
completo[0]      # "A"        (primera letra)
completo[-1]     # "z"        (última letra)
completo[:3]     # "Ana"      (desde el inicio hasta antes de la posición 3)
completo[4:]     # "Gómez"    (desde la posición 4 hasta el final)
completo[0:3]    # "Ana"      (desde la 0 hasta antes de la 3)
```

**Pertenencia:** `"Ana" in completo` da `True`; `"ana" in completo` da `False` (importan las mayúsculas).

**Inmutabilidad:** un texto no se puede modificar en el lugar. `completo[0] = "X"` da un
`TypeError`. Los métodos como `upper()` o `replace()` devuelven un texto **nuevo** y el
original queda igual.

## 6. Entrada de datos y f-strings

`input()` pide un dato al usuario y **siempre devuelve texto** (`str`), aunque escriba un número.

```python
nombre = input("¿Cómo te llamás? ")
edad = int(input("¿Cuántos años tenés? "))      # convertir apenas se recibe
altura = float(input("¿Cuánto medís? "))
```

Si el usuario escribe algo que no se puede convertir (por ejemplo, letras en un `int`), el
programa se rompe con `ValueError`. Por ahora es normal: se resuelve más adelante con condicionales.

**f-strings:** texto con `f` adelante, que permite insertar variables y cuentas entre llaves.

```python
print(f"Hola {nombre}, tenés {edad} años")
print(f"En 10 años tendrás {edad + 10}")
print(f"Total con IVA: {precio * 1.21:.2f}")    # :.2f muestra 2 decimales
```

## 7. Matemática: `//`, `%` y el módulo `math`

`//` y `%` sirven para **descomponer** una cantidad en partes:

```python
segundos = 7384
horas = segundos // 3600           # 2
resto = segundos % 3600            # 184
minutos = resto // 60              # 3
seg_restantes = resto % 60         # 4

numero = 472
centenas = numero // 100           # 4
decenas = (numero % 100) // 10     # 7
unidades = numero % 10             # 2
```

El módulo `math` trae herramientas matemáticas y se importa al principio del archivo:

```python
import math

math.pi            # 3.141592653589793
math.sqrt(16)      # 4.0
math.floor(7.8)    # 7  (redondea hacia abajo)
math.ceil(7.2)     # 8  (redondea hacia arriba)
```

Funciones que ya vienen incluidas, sin importar nada:

| Función | Qué hace | Ejemplo |
|---|---|---|
| `round(x, n)` | Redondea a `n` decimales | `round(3.14159, 2)` da `3.14` |
| `abs(x)` | Valor absoluto | `abs(-5)` da `5` |
| `min(a, b, ...)` | El menor | `min(4, 9, 2)` da `2` |
| `max(a, b, ...)` | El mayor | `max(4, 9, 2)` da `9` |

`round()` redondea al par más cercano cuando el valor está justo en el medio: `round(7.5)` da
`8` pero `round(8.5)` también da `8`.

## 8. Booleanos: comparaciones y operadores lógicos

Una **comparación** siempre da `True` o `False`, y ese resultado se puede guardar en una variable.

| Operador | Significa | Ejemplo |
|---|---|---|
| `==` | Es igual a | `edad == 18` |
| `!=` | Es distinto de | `edad != 18` |
| `<`, `>` | Menor, mayor | `edad < 18` |
| `<=`, `>=` | Menor o igual, mayor o igual | `edad >= 18` |
| `in` | Está contenido en | `"ho" in "hola"` |

**`=` vs `==`:** `=` guarda un valor en una variable; `==` pregunta si dos valores son iguales.

**Operadores lógicos:**

| Operador | Es verdadero cuando |
|---|---|
| `a and b` | **Ambos** son verdaderos |
| `a or b` | **Al menos uno** es verdadero |
| `not a` | `a` es falso (invierte el valor) |

Tabla de verdad:

| `a` | `b` | `a and b` | `a or b` |
|---|---|---|---|
| `True` | `True` | `True` | `True` |
| `True` | `False` | `False` | `True` |
| `False` | `True` | `False` | `True` |
| `False` | `False` | `False` | `False` |

**Comparaciones encadenadas:** `0 < x < 10` equivale a `0 < x and x < 10`.

**Texto:** `"hola" == "Hola"` da `False` (importan las mayúsculas). Comparar con `<` usa el orden alfabético.

**Par y múltiplo:** `n % 2 == 0` es verdadero si `n` es par; `n % 5 == 0`, si es múltiplo de 5.

## 9. Errores

Hay tres tipos de error:

| Tipo | Cuándo aparece | Cómo se nota |
|---|---|---|
| **Sintaxis** | Antes de ejecutar: el código está mal escrito | Python no ejecuta nada y marca una línea |
| **Ejecución** | Durante la ejecución: algo no se puede hacer | El programa arranca y se rompe en cierto punto |
| **Lógica** | Siempre: el código hace lo que se escribió, pero no lo que se quería | No hay mensaje, el resultado es incorrecto |

**Mensajes comunes:**

| Mensaje de Python | Qué suele significar |
|---|---|
| `SyntaxError: unterminated string literal` | Falta cerrar una comilla |
| `SyntaxError: '(' was never closed` | Falta cerrar un paréntesis |
| `SyntaxError: unmatched ')'` | Sobra un paréntesis |
| `SyntaxError: invalid syntax` | Hay algo mal escrito en esa línea (o en la anterior) |
| `NameError: name 'x' is not defined` | Variable que no existe (tipeo o mayúsculas) |
| `TypeError: can only concatenate str...` | Se intentó sumar texto con número |
| `TypeError: unsupported operand type(s)` | Se hizo una cuenta con un dato que sigue siendo texto |
| `ValueError: invalid literal for int()` | El texto no se puede convertir a número |
| `ZeroDivisionError` | División por cero |

**Cómo leer un error:** Python indica el archivo, la línea y el tipo de error. Conviene
empezar por la **última línea** del mensaje, que dice qué pasó, y después mirar la línea que marca.

**Para encontrar un error de lógica:** calcular a mano el resultado esperado, compararlo con
el del programa, y mostrar con `print()` los valores intermedios para ver dónde se desvían.

## Para pasar al Bloque 02

- [ ] Resuelve los ejercicios sin que le dicten el código.
- [ ] Explica qué es una variable y qué significa asignar.
- [ ] Distingue `int`, `float`, `str` y `bool`, y sabe convertir entre ellos.
- [ ] Explica por qué `input()` necesita conversión para hacer cuentas.
- [ ] Explica la diferencia entre `/`, `//` y `%`, y entre `=` y `==`.
- [ ] Puede predecir si una expresión con `and`, `or` y `not` da `True` o `False`.
- [ ] Distingue un error de sintaxis, uno de ejecución y uno de lógica.
