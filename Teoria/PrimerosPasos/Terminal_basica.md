# Terminal básica

La terminal es una ventana donde se le dan órdenes a la computadora escribiendo texto, en vez
de hacer clic. En este repo se usa para ejecutar los programas y para trabajar con Git.

## Cómo abrirla

| Dónde | Cómo |
|---|---|
| **Dentro de VS Code (recomendado)** | Menú **Terminal**, **New Terminal**. |
| **Directo en una carpeta, desde VS Code** | Clic derecho sobre la carpeta en el Explorador, **Open in Integrated Terminal**. La terminal queda ubicada en esa carpeta. |
| **Windows, fuera de VS Code** | Menú **Inicio**, escribir **Terminal** o **PowerShell**. |
| **macOS, fuera de VS Code** | `Cmd + Espacio`, escribir **Terminal**. |
| **Linux** | Buscar **Terminal** en el menú de aplicaciones, o `Ctrl+Alt+T`. |

## Cómo leerla

```
PS C:\Users\Lucas\Documentos\programacion-101> _
```

- Lo que está antes del `>` (o del `$` en macOS y Linux) es **la carpeta en la que estás parado**.
- Después hay un cursor parpadeando: ahí se escribe una orden y se apreta **Enter** para ejecutarla.
- La terminal siempre trabaja **dentro de una carpeta**. Los comandos se aplican a esa carpeta.

## Comandos que se usan todo el tiempo

Funcionan igual en PowerShell (Windows), macOS y Linux.

| Comando | Qué hace | Ejemplo |
|---|---|---|
| `pwd` | Muestra en qué carpeta estás | `pwd` |
| `ls` | Lista los archivos y carpetas de la carpeta actual | `ls` |
| `cd carpeta` | Entra a una carpeta | `cd Practicas` |
| `cd ..` | Sube a la carpeta anterior | `cd ..` |
| `clear` | Limpia la pantalla | `clear` |

Se pueden encadenar carpetas en un solo `cd`:

```
cd Practicas/Bloque_01/Ejercicio_01
```

## Ejecutar un ejercicio

1. Abrir la terminal parada en la carpeta del ejercicio (clic derecho sobre la carpeta en VS Code, **Open in Integrated Terminal**).
2. Comprobar con `ls` que aparece `main.py`.
3. Ejecutar:

```
py main.py
```

En macOS y Linux:

```
python3 main.py
```

El programa se ejecuta, muestra su resultado en la terminal y termina. Si el ejercicio usa
`input()`, se queda esperando que escribas un dato y apretes Enter.

**Antes de ejecutar, guardar el archivo (`Ctrl+S`).** Si no, se ejecuta la versión anterior.

## Atajos que ahorran tiempo

| Atajo | Qué hace |
|---|---|
| `Tab` | Autocompleta el nombre de una carpeta o archivo mientras escribís |
| Flecha arriba | Trae el comando anterior, para repetirlo sin volver a escribirlo |
| `Ctrl+C` | Corta un programa que se quedó trabado o esperando |
| `Ctrl+L` o `clear` | Limpia la pantalla |

## Nombres con espacios

Si el nombre de una carpeta tiene espacios, se escribe entre comillas:

```
cd "Mis Documentos"
```

## Qué hacer ante un error

- **`py` no se reconoce / `command not found`:** el comando no está instalado o la terminal se
  abrió antes de instalarlo. Cerrar la terminal, abrir una nueva y probar de nuevo (ver
  `Instalacion_del_entorno.md`).
- **`can't open file ... No such file or directory`:** estás parado en la carpeta equivocada.
  Verificar con `pwd` dónde estás y con `ls` qué hay ahí.
- **Un error en rojo con `Traceback`:** es un error del programa, no de la terminal. Leer la
  **última línea**, que dice qué pasó, y mirar el número de línea que marca.

## Checklist

- [ ] Sabe abrir la terminal desde VS Code, parada en una carpeta.
- [ ] Puede usar `pwd`, `ls`, `cd` y `cd ..` sin ayuda.
- [ ] Puede ejecutar un `main.py` con `py main.py`.
- [ ] Sabe qué hacer si aparece un error de "archivo no encontrado".
