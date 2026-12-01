# Comandos Git

## 1. Iniciar un repositorio local

| Comando | Descripción |
|---|---|
| `mkdir pruebagit` | Crea el directorio de trabajo |
| `git init` | Inicializa un repositorio Git (crea la carpeta oculta `.git`) |
| `ls -la` | Lista los archivos, incluidos los ocultos, para comprobar que existe `.git` |

## 2. Configurar la identidad del usuario

Si al hacer el primer commit da error, hay que configurar el usuario:

```bash
git config --global user.email "tu-email@ejemplo.com"
git config --global user.name "TuUsuario"
```

Comprobar la identidad guardada:

```bash
git config user.name
git config user.email
```

## 3. Área de preparación (staging) y commits

| Comando | Descripción |
|---|---|
| `git add index.md` | Añade un archivo al área de preparación |
| `git add .` | Añade todos los archivos modificados a la vez |
| `git status` | Muestra el estado de los archivos |
| `git rm --cached index.md` | Quita un archivo del área de preparación sin borrarlo del ordenador |
| `git rm --cached . -r` | Quita de forma recursiva todos los archivos del área de preparación |
| `git commit -m "added index.md"` | Crea un commit con un mensaje |
| `git diff` | Muestra los cambios realizados que aún no están en el área de preparación |
| `git log` | Muestra el historial de commits |

### ¿Qué muestra `git log`?

```text
commit bdfd468f3e97bedad6f9765ac69072e87ab76075 (HEAD -> master)
Author: Jacinto <email>
Date:   Wed Sep 30 16:50:07 2026 +0200

    added index.md
```

- **commit**: identificador SHA (hash), código único de 40 cifras hexadecimales.
- **Author**: nombre y email de quien hizo el commit.
- **Date**: fecha y hora del commit.
- Debajo aparece el mensaje del commit.

## 4. Conectar con un repositorio remoto en GitHub

### Opción 1: repositorio nuevo (todavía sin `git init` ni commits)

```bash
echo "# gitprueba-iaw2" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/USUARIO/REPOSITORIO.git
git push -u origin main
```

### Opción 2: repositorio local que ya tiene commits

```bash
git remote add origin https://github.com/USUARIO/REPOSITORIO.git
git branch -M main
git push -u origin main
```

### Clonar un repositorio existente

```bash
git clone https://github.com/JacintoX/gitpr-iaw.git
```

`git clone` descarga el repositorio, crea su carpeta de trabajo y configura el remoto `origin`. Después de clonar **no** hace falta `git init` ni `git remote add origin`.

### Ver los remotos configurados

```bash
git remote -v
```

Salida típica:

```text
origin  https://github.com/JacintoX/gitpr-iaw.git (fetch)
origin  https://github.com/JacintoX/gitpr-iaw.git (push)
```

- **fetch**: URL desde la que Git descarga las actualizaciones (`git pull`).
- **push**: URL a la que Git envía nuestros cambios (`git push`).

## 5. Ramas

| Comando | Descripción |
|---|---|
| `git branch` | Lista las ramas; la rama actual aparece marcada con `*` |
| `git checkout -b rama-uno` | Crea una rama nueva y se cambia a ella |
| `git switch -c rama-uno` | Igual que el anterior (forma moderna) |
| `git checkout main` | Se cambia a la rama `main` |
| `git switch main` | Igual que el anterior (forma moderna) |
| `git branch -M main` | Renombra la rama actual a `main` |

### Ejemplo de trabajo con dos ramas

```bash
# Rama uno
git switch -c rama-uno
# ...modificar README.md...
git add README.md
git commit -m "cambios rama-uno"

# Volver a main y crear rama dos
git switch main
git switch -c rama-dos
# ...modificar README.md...
git add README.md
git commit -m "cambios de rama dos"
```

## 6. Merge (fusionar ramas)

```bash
git switch main
git merge rama-uno
git merge rama-dos
```

Si las dos ramas cambian la misma línea se produce un **conflicto**. En VS Code aparecen estas opciones:

- **Accept Current Change**: conserva solo el cambio de la rama en la que estamos (`main`) y descarta el de la rama que intentamos traer.
- **Accept Incoming Change**: conserva solo el cambio de la rama que estamos trayendo y descarta el de la rama actual.
- **Accept Both Changes**: conserva ambos cambios.

Tras resolver el conflicto: `git add` del archivo y `git commit`.

## 7. Publicar una rama y Pull Request

```bash
git switch -c mejora-readme
# ...modificar README.md...
git diff
git add README.md
git commit -m "Cambios realizados en el archivo"
git log
git push -u origin mejora-readme
```

Después, en GitHub se abre la **Pull Request** eligiendo la rama de origen (`mejora-readme`) y la de destino (`main`).

> **Importante:** `git push` no crea automáticamente una Pull Request, y abrir una PR no incorpora los cambios a `main`. La integración se produce al pulsar el botón **Merge**.

## 8. Diferencias entre push, pull, Pull Request y merge

| Operación | ¿Qué hace? |
|---|---|
| `git push` | Envía los commits de una rama local al repositorio remoto |
| `git pull` | Trae los cambios del repositorio remoto y los integra en la rama local |
| Pull Request | Propuesta en GitHub para revisar e incorporar los cambios de una rama a otra |
| `git merge` | Integra el historial de otra rama en la actual desde Git |
| Merge Pull Request | Integra en GitHub los cambios propuestos en la PR |

## Referencia

- Guía rápida de Markdown: <https://markdownguide.offshoot.io/cheat-sheet/>
