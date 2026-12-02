# Programación 101

Repo para aprender los fundamentos de programación **practicando**, con Python.
Está pensado para dos personas: quien aprende y quien acompaña (tutor, amigo, compañero).

## Cómo funciona

El repo se divide en **bloques**. Cada bloque agrupa un tema (por ejemplo, variables) y
contiene ejercicios **integradores**: pocos, más largos, con varios puntos (a, b, c…) que
se van resolviendo en orden.

Cada ejercicio tiene su propia carpeta con dos archivos:

| Archivo | Para qué sirve |
|---|---|
| `ejercicio.md` | La consigna: objetivo, puntos a resolver, pistas y criterio de "listo" |
| `main.py` | El archivo donde se escribe el código del ejercicio |

Las soluciones **no** están en el repo a propósito: la idea es que quien aprende llegue a
ellas con ayuda, no copiando.

## Estructura

```
programacion-101/
├── README.md
├── _plantilla/                      # molde para crear ejercicios nuevos
│   ├── ejercicio.md
│   └── main.py
├── bloque_01_primeros_pasos/
│   ├── README.md                    # conceptos clave del bloque
│   ├── ejercicio1/
│   │   ├── ejercicio.md
│   │   └── main.py
│   ├── ejercicio2/
│   ├── ejercicio3/
│   └── ejercicio4/
└── bloque_02_variables_y_tipos/
    ├── README.md
    └── ejercicio1/ ... ejercicio4/
```

## Bloques disponibles

| Bloque | Tema | Qué se practica |
|---|---|---|
| [Bloque 1](bloque_01_primeros_pasos/) | Primeros pasos | `print()`, comentarios, cuentas, leer errores |
| [Bloque 2](bloque_02_variables_y_tipos/) | Variables y tipos de datos | variables, `input()`, conversiones, operadores, `math` |

Los bloques siguientes (condicionales, bucles, funciones, listas y diccionarios) se suman a
medida que se avanza.

## Cómo trabajar un ejercicio

1. Leer `ejercicio.md` completo antes de escribir código.
2. Abrir `main.py` y resolver los puntos **en orden**, ejecutando después de cada uno.
3. Si algo falla, leer el mensaje de error antes de pedir ayuda: dice la línea y el motivo.
4. Cuando el programa hace lo que pide la consigna, revisar el criterio de "listo".
5. Explicar con palabras propias qué hace cada parte. Si se puede explicar, se entendió.

## Cómo ejecutar el código

**Opción A: sin instalar nada (en el navegador)**
- Programiz: https://www.programiz.com/python-programming/online-compiler
- Python Tutor (muestra paso a paso qué hace cada línea): https://pythontutor.com/python-compiler.html

Se copia el contenido de `main.py`, se pega en el editor y se ejecuta.

**Opción B: en la computadora**
1. Instalar Python 3.10 o superior desde https://www.python.org/downloads/
2. Abrir una terminal en la carpeta del repo.
3. Ejecutar un ejercicio:

```bash
python bloque_01_primeros_pasos/ejercicio1/main.py
```

En algunos sistemas el comando es `python3` en vez de `python`.

## Para quien acompaña

- Un concepto por vez: no avanzar de bloque hasta que el ejercicio salga sin dictar el código.
- Guiar con preguntas ("¿qué creés que hace esta línea?") antes que con respuestas.
- Dejar que se equivoque: leer el error es parte del aprendizaje.
- Cada `ejercicio.md` termina con un criterio de "listo" para decidir cuándo pasar al siguiente.
- Cada bloque tiene en su `README.md` los conceptos clave, para repasar rápido.

## Cómo agregar un bloque o ejercicio nuevo

1. Copiar `_plantilla/` dentro de la carpeta del bloque con el nombre `ejercicioN`.
2. Completar `ejercicio.md` (objetivo, consigna con puntos a, b, c, pistas, criterio de "listo").
3. Dejar `main.py` con el encabezado y los puntos comentados, sin la solución.
4. Si es un bloque nuevo, crear `bloque_NN_tema/` con su `README.md` de conceptos clave y
   sumarlo a la tabla de "Bloques disponibles" de este archivo.

## Convenciones

- Nombres de carpetas y archivos en minúsculas, sin tildes ni espacios.
- Consignas y comentarios en español.
- Un ejercicio por carpeta, con el mismo nombre de archivos en todos.
