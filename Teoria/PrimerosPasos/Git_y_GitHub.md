# Git y GitHub

Guía rápida de los conceptos básicos para guardar el historial de un proyecto y compartirlo.

## 1. Qué es cada cosa

| Herramienta | Qué es | Dónde vive |
|---|---|---|
| **Git** | Programa que guarda el historial de cambios de un proyecto | En tu computadora |
| **GitHub** | Sitio web que aloja repositorios de Git para guardarlos en la nube y compartirlos | En internet |

Git funciona sin GitHub. GitHub es un servicio que se apoya en Git (existen alternativas como GitLab o Bitbucket).

**Para qué sirve:**
- Volver a una versión anterior si algo se rompe.
- Ver qué cambió, cuándo y por qué.
- Tener una copia de seguridad en la nube.
- Trabajar entre varias personas sin pisarse los archivos.

## 2. Conceptos clave

| Concepto | Qué significa |
|---|---|
| **Repositorio (repo)** | Carpeta del proyecto con todo su historial de cambios |
| **Commit** | "Foto" del proyecto en un momento dado, con un mensaje que explica qué cambió |
| **Working directory** | Los archivos tal como los ves y editás en tu carpeta |
| **Staging area** | Zona intermedia donde se eligen qué cambios van a entrar en el próximo commit |
| **Branch (rama)** | Línea de trabajo independiente. La principal se llama `main` |
| **Merge** | Unir los cambios de una rama en otra |
| **Remoto (`origin`)** | Copia del repo en otro lugar, normalmente GitHub |
| **Clone** | Descargar una copia completa de un repo remoto |
| **Push** | Subir tus commits al remoto |
| **Pull** | Traer los cambios del remoto a tu copia local |
| **Fork** | Copia de un repo ajeno en tu cuenta de GitHub |
| **Pull request (PR)** | Pedido para que tus cambios de una rama se integren en otra, con revisión |
| **`.gitignore`** | Archivo que lista lo que Git debe ignorar (`__pycache__/`, claves, etc.) |

## 3. Cómo fluye un cambio

```
Working directory  --git add-->  Staging area  --git commit-->  Repo local  --git push-->  GitHub
   (editás acá)                (elegís qué sube)              (historial)                (nube)
```

1. Editás archivos.
2. Elegís cuáles entran en el commit (`git add`).
3. Guardás la foto con un mensaje (`git commit`).
4. Subís al remoto (`git push`).

## 4. Configuración inicial (una sola vez)

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu@email.com"
```

El email tiene que ser el de tu cuenta de GitHub para que los commits se te atribuyan.

## 5. Comandos básicos

### Empezar

```bash
git init                          # convierte la carpeta actual en un repo
git clone <url-del-repo>          # descarga un repo existente
```

### Ver el estado

```bash
git status                        # qué cambió y qué está listo para commitear
git diff                          # qué líneas cambiaron (sin agregar al staging)
git log --oneline                 # historial resumido de commits
```

### Guardar cambios

```bash
git add archivo.py                # agrega un archivo al staging
git add .                         # agrega todo lo que cambió
git commit -m "Agrega ejercicio 3 del bloque 01"
```

### Sincronizar con GitHub

```bash
git remote add origin <url>       # conecta el repo local con uno remoto (una vez)
git push -u origin main           # sube y deja configurada la rama (primera vez)
git push                          # sube los commits nuevos
git pull                          # trae los cambios del remoto
```

### Ramas

```bash
git branch                        # lista las ramas
git switch -c nombre-rama         # crea una rama nueva y se pasa a ella
git switch main                   # vuelve a main
git merge nombre-rama             # trae a la rama actual los cambios de nombre-rama
```

### Deshacer cosas

```bash
git restore archivo.py            # descarta los cambios no guardados de un archivo
git restore --staged archivo.py   # saca un archivo del staging, sin perder los cambios
```

## 6. Primer repo: de la carpeta a GitHub

1. Crear en GitHub un repo nuevo (botón **New**), sin README ni `.gitignore` si ya tenés archivos.
2. En la terminal, dentro de la carpeta del proyecto:

```bash
git init
git add .
git commit -m "Primer commit"
git branch -M main
git remote add origin https://github.com/usuario/nombre-del-repo.git
git push -u origin main
```

**Autenticación:** GitHub no acepta la contraseña de la cuenta por HTTPS. Se usa un token de acceso personal o una clave SSH. Con **GitHub Desktop** o el login de VS Code, el proceso se hace con un clic.

## 7. Buenos hábitos

- **Commits chicos y frecuentes**, uno por cada cosa que tiene sentido por sí sola.
- **Mensajes claros**, que digan qué se hizo: `Agrega consigna del ejercicio 05`, no `cambios` ni `asdf`.
- **`git status` antes de cada commit** para ver qué está por entrar.
- **`git pull` antes de empezar a trabajar** si el repo se comparte con otras personas.
- **No subir** contraseñas, claves ni datos personales. Si algo así llegó a un commit, cambiar la clave: borrarlo después no alcanza, queda en el historial.
- **Usar `.gitignore`** para archivos generados (`__pycache__/`, `.venv/`).

## 8. Conflictos

Un **conflicto** aparece cuando dos personas cambiaron la misma parte de un archivo y Git no sabe cuál conservar. Git marca la zona así:

```
<<<<<<< HEAD
tu versión
=======
la versión de la otra rama
>>>>>>> nombre-rama
```

Para resolverlo:
1. Abrir el archivo y quedarse con el contenido correcto (borrando también las marcas `<<<<<<<`, `=======` y `>>>>>>>`).
2. `git add archivo`
3. `git commit`

## 9. Errores comunes

| Mensaje o situación | Qué suele significar |
|---|---|
| `fatal: not a git repository` | Estás en una carpeta que no es un repo: falta `git init` o hay que entrar a la carpeta correcta |
| `nothing to commit` | No hay cambios nuevos, o falta hacer `git add` |
| `rejected ... fetch first` o `non-fast-forward` | El remoto tiene commits que vos no tenés: hacer `git pull` y volver a `git push` |
| `Authentication failed` | Falta el token o la clave SSH; la contraseña de la cuenta no sirve |
| El commit no aparece en GitHub | Faltó `git push` |
| Subí un archivo que no quería | Agregarlo a `.gitignore` y sacarlo del repo con `git rm --cached archivo` |

## 10. Cómo se usa en este repo

- Cada vez que se termina un ejercicio: `git add .` y `git commit -m "Resuelve ejercicio NN del bloque 01"`.
- Al terminar la sesión: `git push`.
- Si quien acompaña quiere revisar el trabajo, puede hacer `git pull` o mirar los commits directamente en GitHub.

## Checklist

- [ ] Explica la diferencia entre Git y GitHub.
- [ ] Explica qué es un commit y para qué sirve el staging.
- [ ] Puede hacer `clone`, `add`, `commit` y `push` sin ayuda.
- [ ] Sabe qué hacer ante un `non-fast-forward` (`git pull`).
- [ ] Entiende qué es una rama y para qué se usa.
