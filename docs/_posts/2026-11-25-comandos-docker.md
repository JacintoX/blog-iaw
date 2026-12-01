# Comandos Docker (blog con Jekyll)

## 1. Preparar el directorio de trabajo

```bash
mkdir blog-iaw
cd blog-iaw
```

Dentro de la carpeta se crea el archivo de configuración `docker-compose.yml`.

## 2. ¿Qué es Docker Compose?

Permite describir y gestionar un entorno formado por varios servicios mediante un archivo en formato YAML. En esta práctica el archivo guarda la **imagen**, los **montajes**, los **puertos** y el **comando de arranque**.

## 3. Imagen

La imagen es la plantilla con la que Docker crea el contenedor. En este caso ejecuta Ruby, Bundler y Jekyll:

```yaml
image: ruby:3.3-bookworm
```

- **Ruby**: lenguaje de programación.
- **Bundler**: lee las dependencias del fichero `Gemfile`.

### ¿Cómo elegir una imagen oficial?

1. Las imágenes oficiales están en Docker Hub.
2. No llevan nombre de usuario delante (sin prefijo).
3. Docker Hub muestra la marca **"Official Image"**.

## 4. Sintaxis básica de YAML

| Símbolo | Significado |
|---|---|
| `#` | Introduce un comentario |
| `-` | Marca un elemento de lista |
| `\|` | Conserva los saltos de línea del script |

## 5. Comandos de Docker Compose

> **Importante:** Docker Desktop tiene que estar abierto antes de ejecutar los comandos.

| Comando | Descripción |
|---|---|
| `docker compose config --quiet` | Comprueba que el archivo YAML está bien configurado. Si está bien, termina sin mostrar nada |
| `docker compose up -d` | Crea y arranca el servicio en segundo plano (`-d` = detached) |

Al ejecutar `docker compose up -d` se crea la carpeta `docs/` en el proyecto con:

| Archivo / carpeta | Función |
|---|---|
| `_config.yml` | Configuración del sitio (título, tema...) |
| `index.md` | Portada que usa el tema para mostrar el listado de entradas |
| `_posts/` | Entradas del blog en formato Markdown |
| `Gemfile` | Declaración de las dependencias |
| `Gemfile.lock` | Registro de las versiones instaladas por Bundler |
| `_site/` | Resultado de la compilación |

Cuando termine de arrancar, el blog se ve en el navegador en: <http://localhost:4000>

## 6. Crear un post

Dentro de `_posts/` se crea un archivo con el formato `AAAA-MM-DD-titulo.md`, por ejemplo:

```text
2026-11-17-mi-primer-post.md
```

## 7. Publicar en GitHub Pages

1. Crear el fichero `.gitignore`.
2. Crear el repositorio `blog-iaw` en GitHub (público, sin README, sin licencia y sin `.gitignore`) y hacer el primer push.
3. En el repositorio: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, rama `main` y carpeta `/docs`. Pulsar **Save**.

## 8. Ajustar la ruta base

En `docs/_config.yml` se configuran las claves con los datos del sitio publicado:

```yaml
url: "https://USUARIO.github.io"
baseurl: "/blog-iaw"
```
