# Instalación del entorno (desde cero)

Guía paso a paso para dejar la computadora lista para trabajar con este repo. No hace falta
saber nada de programación: solo seguir los pasos en orden.

**Tiempo estimado:** 20 a 30 minutos. **Necesitás:** una computadora con Windows 10 o superior,
macOS o Linux, y conexión a internet.

## Qué se va a instalar

| Herramienta | Para qué sirve |
|---|---|
| **Visual Studio Code (VS Code)** | El editor donde se escribe el código |
| **Python** | El lenguaje de programación: es lo que "entiende" y ejecuta el código |
| **Git** | Guarda el historial de cambios y permite descargar el repo |
| **Cuenta de GitHub** | Sitio web donde vive el repo en la nube |

Después de instalar, leer las otras dos guías de esta carpeta:
1. `Terminal_basica.md`: cómo moverse y ejecutar programas desde la terminal.
2. `Git_y_GitHub.md`: cómo guardar y subir tu trabajo.

---

## Paso 1: Instalar Visual Studio Code

1. Entrar a https://code.visualstudio.com/ y tocar el botón de descarga.
2. Ejecutar lo que se descargó:
   - **Windows:** abrir el instalador y avanzar con **Next**, dejando las opciones por defecto.
   - **macOS:** abrir el archivo `.zip` descargado y arrastrar **Visual Studio Code** a la carpeta **Aplicaciones**.
   - **Linux:** instalar el paquete `.deb` o `.rpm` según tu distribución, o desde el gestor de software.
3. Abrir VS Code desde el menú de aplicaciones.

**Cómo saber que funcionó:** se abre una ventana con una pantalla de bienvenida.

**Opcional, poner VS Code en español:** abrir el panel de extensiones (ícono de cuadraditos
en la barra de la izquierda, o `Ctrl+Shift+X`), buscar **Spanish Language Pack for Visual
Studio Code** (de Microsoft), tocar **Install** y reiniciar VS Code cuando lo pida.

---

## Paso 2: Instalar Python

### En Windows

Desde la versión 3.14, Python se instala en Windows con el **Python install manager**.

1. Abrir la **Microsoft Store**, buscar **Python Install Manager** y tocar **Instalar**.
   - Si no lo encontrás en la tienda, descargarlo de https://www.python.org/downloads/ (botón
     para el *Python install manager*) y abrir el archivo descargado.
2. Abrir una terminal: menú **Inicio**, escribir **Terminal** (o **PowerShell**) y abrirla.
3. Escribir este comando y apretar Enter:

```
py --version
```

   La primera vez puede mostrar algunas preguntas de configuración o avisar que va a
   descargar Python. Aceptar las opciones por defecto (si pide confirmación, escribir `y` y
   Enter).

**Cómo saber que funcionó:** el comando muestra algo como `Python 3.x.x`.

### En macOS

1. Entrar a https://www.python.org/downloads/ y descargar el instalador para macOS (archivo `.pkg`).
2. Abrirlo y avanzar con **Continuar** hasta terminar.
3. Abrir la aplicación **Terminal** (buscarla con `Cmd + Espacio`) y escribir:

```
python3 --version
```

**Cómo saber que funcionó:** muestra algo como `Python 3.x.x`.

### En Linux

Casi todas las distribuciones ya traen Python. Comprobarlo en una terminal:

```
python3 --version
```

Si no está, instalarlo. En Ubuntu o Debian:

```
sudo apt update
sudo apt install python3
```

> **Importante:** en Windows el comando para ejecutar programas es `py`. En macOS y Linux es
> `python3`. Esta guía y el resto del repo usan `py`; quien use macOS o Linux debe reemplazarlo
> por `python3`.

---

## Paso 3: Instalar la extensión de Python en VS Code

1. Abrir VS Code.
2. Abrir el panel de extensiones (ícono de cuadraditos a la izquierda, o `Ctrl+Shift+X`).
3. Buscar **Python** y elegir la que publica **Microsoft**.
4. Tocar **Install**.

**Cómo saber que funcionó:** al abrir un archivo `.py`, el código aparece con colores.

---

## Paso 4: Instalar Git

### En Windows

1. Entrar a https://git-scm.com/download/win (la descarga arranca sola).
2. Ejecutar el instalador y avanzar con **Next** dejando todo por defecto.
3. Cerrar y volver a abrir la terminal.

### En macOS

1. Abrir la **Terminal** y escribir `git --version`.
2. Si no está instalado, el sistema ofrece instalar las herramientas de línea de comandos:
   aceptar y esperar a que termine.

### En Linux

En Ubuntu o Debian:

```
sudo apt install git
```

**Cómo saber que funcionó:** en la terminal, `git --version` muestra algo como `git version 2.xx.x`.

**Configuración inicial (una sola vez):** poner el nombre y el email con los que se van a
firmar los cambios.

```
git config --global user.name "Tu Nombre"
git config --global user.email "tu@email.com"
```

Usar el mismo email con el que se crea la cuenta de GitHub en el paso siguiente.

---

## Paso 5: Crear una cuenta de GitHub

1. Entrar a https://github.com y tocar **Sign up**.
2. Completar email, contraseña y nombre de usuario.
3. Confirmar el email con el código que llega a tu casilla.

**Cómo saber que funcionó:** podés iniciar sesión en github.com.

---

## Paso 6: Descargar el repo

Elegir una carpeta cómoda para guardar los proyectos (por ejemplo, **Documentos**).

**Opción A, con Git (recomendada):**

1. Abrir una terminal en esa carpeta (ver `Terminal_basica.md`).
2. Escribir:

```
git clone <URL-DEL-REPO>
```

   La URL se copia del botón verde **Code** en la página del repo en GitHub.

**Opción B, sin Git:**

1. En la página del repo en GitHub, tocar **Code** y después **Download ZIP**.
2. Descomprimir el archivo en la carpeta elegida.

Con esta opción se puede trabajar igual, pero no se puede guardar el historial ni subir los
cambios hasta que se configure Git.

---

## Paso 7: Abrir el repo en VS Code

1. En VS Code, ir a **File** (Archivo), **Open Folder** (Abrir carpeta).
2. Elegir la carpeta `programacion-101`.
3. Si aparece un aviso preguntando si confiás en los autores, tocar **Yes, I trust the authors**.

**Cómo saber que funcionó:** en el panel de la izquierda (el Explorador) se ve el árbol de
carpetas del repo: `Practicas`, `Teoria`, etc.

---

## Paso 8: Probar que todo funciona

1. En el Explorador de VS Code abrir `Practicas`, `Bloque_01`, `Ejercicio_01` y el archivo `main.py`.
2. Agregar al final del archivo esta línea y guardar con `Ctrl+S`:

```python
print("Hola, mundo")
```

3. Hacer clic derecho sobre la carpeta `Ejercicio_01` en el Explorador y elegir
   **Open in Integrated Terminal**. Se abre una terminal abajo, ubicada en esa carpeta.
4. Escribir y apretar Enter:

```
py main.py
```

**Cómo saber que funcionó:** la terminal muestra `Hola, mundo`.

Si salió, el entorno está listo. Borrar esa línea de prueba antes de empezar el ejercicio.

---

## Problemas comunes

| Problema | Qué hacer |
|---|---|
| `py` no se reconoce como comando (Windows) | Cerrar y volver a abrir la terminal. Si sigue, reinstalar el Python install manager |
| Al escribir `python` se abre la Microsoft Store (Windows) | Usar `py` en vez de `python`, o desactivar el alias en **Configuración, Aplicaciones, Configuración avanzada de aplicaciones, Alias de ejecución de aplicaciones** |
| `python: command not found` (macOS o Linux) | Usar `python3` en vez de `python` |
| `git` no se reconoce | Cerrar y volver a abrir la terminal después de instalar Git |
| VS Code no colorea el código | Instalar la extensión de Python (paso 3) |
| La terminal no está en la carpeta del ejercicio | Clic derecho sobre la carpeta en el Explorador, **Open in Integrated Terminal** |
| El programa no muestra nada | Guardar el archivo con `Ctrl+S` antes de ejecutarlo |

## Checklist

- [ ] VS Code instalado y abre sin problemas.
- [ ] `py --version` (o `python3 --version`) muestra la versión de Python.
- [ ] La extensión de Python está instalada en VS Code.
- [ ] `git --version` muestra la versión de Git.
- [ ] Tiene cuenta en GitHub.
- [ ] El repo está descargado y abierto en VS Code.
- [ ] Ejecutó `py main.py` en un ejercicio y vio el resultado en la terminal.
