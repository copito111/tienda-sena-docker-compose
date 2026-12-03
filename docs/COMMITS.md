# Guía y Estándar de Commits (`COMMITS.md`)

Este documento define las reglas obligatorias para redactar, estructurar y verificar los commits del proyecto **Tienda de Camilo Tamayo — Proyecto Final Docker Compose (Ruta B)** (`https://github.com/copito111/tienda-sena-docker-compose`).

> **Política de autoría única:** En este repositorio **NO se permiten coautores** (`Co-Authored-By`). Todo cambio registrado debe pertenecer y verificarse exclusivamente bajo la cuenta de GitHub **`copito111`**, tanto en el entorno local como en el repositorio remoto.

---

## 1. Formato Base de los Commits

Todos los commits del aplicativo deben seguir la convención **Conventional Commits** con el siguiente formato base:

```text
tipo(alcance): descripción corta
```

---

## 2. Tipos Permitidos (`tipo`)

| Tipo | Uso | Impacto en `CHANGELOG.md` |
| :--- | :--- | :--- |
| `feat` | Nueva funcionalidad en frontend, backend, Compose o servicios. | Agregado (`Added`) |
| `fix` | Corrección de errores de configuración, red, salud o interfaz. | Corregido (`Fixed`) |
| `docs` | Cambios exclusivos en documentación (`README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `docs/`). | Documentación (`Docs`) |
| `style` | Cambios visuales/CSS o de formato que no alteran la lógica funcional. | Cambiado (`Changed`) |
| `refactor` | Reestructuración interna de código o Dockerfiles sin cambiar comportamiento. | Cambiado (`Changed`) |
| `test` | Pruebas de arranque, salud, Adminer o persistencia documentadas. | Pruebas (`Tests`) |
| `build` | Cambios en dependencias (`package.json`), Dockerfiles o `.dockerignore`. | Mantenimiento |
| `chore` | Tareas de configuración inicial, `.gitignore`, `.env.example` o versiones. | Mantenimiento |

---

## 3. Alcances del Proyecto (`alcance`)

- **Contenedores y orquestación:** `compose`, `docker`, `db`, `adminer`, `config`
- **Aplicación:** `backend`, `frontend`, `api`, `ui`
- **Documentación y flujo:** `docs`, `changelog`, `contributing`, `release`, `repo`

---

## 4. Reglas de Redacción y Cero Coautores

1. Máximo 72 caracteres en el encabezado.
2. Modo verbal en infinitivo o imperativo (`agregar`, `configurar`, `personalizar`, `promover`).
3. Iniciar la descripción en minúsculas después de `tipo(alcance): ` y sin punto final.
4. Prohibido incluir líneas `Co-Authored-By:` en commits, merges o Pull Requests.

---

## 5. Verificación Local y Remota (`copito111`)

```powershell
git config --local user.name "copito111"
git config --local user.email "ctamayo959@gmail.com"
git log --format="%h | %an <%ae> | %s"
git log --grep="Co-Authored-By" --all --oneline
git status --ignored -s
```
