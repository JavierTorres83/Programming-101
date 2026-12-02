# Programación 101

Repo para aprender los fundamentos de programación **practicando**, con Python.
Está pensado para dos personas: quien aprende y quien acompaña (tutor, amigo, compañero).
Todo se ejecuta de forma local, en la computadora de cada uno.

## Antes de empezar

Si es la primera vez que programás, arrancá por la carpeta `Teoria/PrimerosPasos/` y seguí las
guías en este orden:

| Orden | Guía | Qué resuelve |
|---|---|---|
| 1 | [Instalacion_del_entorno.md](Teoria/PrimerosPasos/Instalacion_del_entorno.md) | Instalar VS Code, Python y Git, crear la cuenta de GitHub y descargar este repo |
| 2 | [Terminal_basica.md](Teoria/PrimerosPasos/Terminal_basica.md) | Abrir la terminal, moverse entre carpetas y ejecutar programas |
| 3 | [Git_y_GitHub.md](Teoria/PrimerosPasos/Git_y_GitHub.md) | Guardar y subir tu trabajo |

## Cómo funciona

El repo tiene dos carpetas principales:

| Carpeta | Qué contiene |
|---|---|
| `Practicas/` | Los ejercicios, agrupados por bloque. Es donde se escribe código. |
| `Teoria/` | Las guías de `PrimerosPasos/` (instalación, terminal, Git), los conceptos de cada bloque (`Bloque_01.md`, y los que se vayan sumando) y la plantilla para crear ejercicios nuevos. |

Cada **bloque** agrupa varios temas relacionados y tiene ejercicios **integradores**, con
varios puntos (a, b, c…) que se resuelven en orden. El foco está en entender los conceptos
de programación, no en el diseño de lo que se muestra en pantalla.

Cada ejercicio tiene su propia carpeta con dos archivos:

| Archivo | Para qué sirve |
|---|---|
| `consigna.md` | La consigna: objetivo, puntos a resolver, pistas y criterio de "listo" |
| `main.py` | El archivo donde se escribe el código del ejercicio |

Las soluciones **no** están en el repo a propósito: la idea es llegar a ellas con ayuda,
no copiando.

## Estructura

```
programacion-101/
├── README.md
├── Practicas/
│   └── Bloque_01/
│       ├── Ejercicio_01/
│       │   ├── consigna.md
│       │   └── main.py
│       ├── Ejercicio_02/
│       └── ... hasta Ejercicio_10/
└── Teoria/
    ├── PrimerosPasos/
    │   ├── Instalacion_del_entorno.md
    │   ├── Terminal_basica.md
    │   └── Git_y_GitHub.md
    ├── Bloque_01.md
    └── Plantilla/
        ├── consigna.md
        └── main.py
```

## Bloques disponibles

| Bloque | Tema | Teoría | Práctica |
|---|---|---|---|
| 01 | Fundamentos: salida de datos, operadores, variables, tipos, texto, entrada de datos, matemática, booleanos y errores | [Bloque_01.md](Teoria/Bloque_01.md) | [Bloque_01](Practicas/Bloque_01/) |

### Ejercicios del Bloque 01

| N.º | Ejercicio | Concepto central |
|---|---|---|
| 01 | Salida de datos y comentarios | `print`, `sep`, `end`, comentarios |
| 02 | Operadores y precedencia | `+ - * / // % **`, orden de resolución |
| 03 | Variables y asignación | asignar, reasignar, intercambiar, constantes |
| 04 | Tipos de datos y conversiones | `int`, `float`, `str`, `bool`, `type()` |
| 05 | Cazar errores | errores de sintaxis, ejecución y lógica |
| 06 | Texto como dato | `len`, métodos, índices, cortes, inmutabilidad |
| 07 | Entrada de datos | `input()`, conversiones, f-strings |
| 08 | Matemática en código | `//`, `%`, `math`, `round` |
| 09 | Booleanos | comparaciones, `and`, `or`, `not` |
| 10 | Integrador: liquidación de sueldo | todo lo anterior junto |

Los bloques siguientes (condicionales, bucles, funciones, listas y diccionarios) se suman a
medida que se avanza.

## Cómo trabajar un ejercicio

1. Repasar la teoría del bloque en `Teoria/Bloque_XX.md`.
2. Leer `consigna.md` completo antes de escribir código.
3. Abrir `main.py` en VS Code y resolver los puntos **en orden**, ejecutando después de cada uno.
4. Si algo falla, leer el mensaje de error antes de pedir ayuda: dice la línea y el motivo.
5. Cuando el programa hace lo que pide la consigna, revisar el criterio de "listo".
6. Explicar con palabras propias qué hace cada parte. Si se puede explicar, se entendió.

## Cómo ejecutar un ejercicio

1. Abrir una terminal dentro de la carpeta del ejercicio. En VS Code: clic derecho sobre la
   carpeta (por ejemplo `Ejercicio_01`) y **Open in Integrated Terminal**.
2. Ejecutar:

```
py main.py
```

Guardar el archivo (`Ctrl+S`) antes de ejecutar. En macOS y Linux el comando es `python3 main.py`.

## Para quien acompaña

- Un concepto por vez: no avanzar de bloque hasta que el ejercicio salga sin dictar el código.
- Guiar con preguntas ("¿qué creés que hace esta línea?") antes que con respuestas.
- Dejar que se equivoque: leer el error es parte del aprendizaje.
- Cada `consigna.md` termina con un criterio de "listo" para decidir cuándo pasar al siguiente.
- Cada `Teoria/Bloque_XX.md` termina con los puntos a chequear antes de pasar al bloque siguiente.

## Cómo agregar un bloque o ejercicio nuevo

1. **Ejercicio nuevo:** copiar `Teoria/Plantilla/` dentro de `Practicas/Bloque_XX/` con el
   nombre `Ejercicio_NN`, y completar `consigna.md` (objetivo, consigna con puntos a, b, c,
   pistas, criterio de "listo"). Dejar `main.py` con el encabezado y los puntos comentados,
   sin la solución.
2. **Bloque nuevo:** crear `Practicas/Bloque_NN/` con sus ejercicios, escribir
   `Teoria/Bloque_NN.md` con los conceptos del bloque, y sumarlo a la tabla de
   "Bloques disponibles" de este archivo.

## Convenciones

- Carpetas de bloques y ejercicios con número de dos dígitos: `Bloque_01`, `Ejercicio_01`.
- Cada ejercicio tiene siempre los mismos dos archivos: `consigna.md` y `main.py`.
- Consignas, teoría y comentarios en español.
