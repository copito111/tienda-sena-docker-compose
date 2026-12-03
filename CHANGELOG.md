# Changelog

Todos los cambios relevantes realizados en **Tienda de Camilo Tamayo — Proyecto Final Docker Compose (Ruta B)** se registran en este archivo.

El formato sigue las pautas de [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/), el versionado [Semantic Versioning](https://semver.org/lang/es/) y el estándar definido en [`docs/COMMITS.md`](docs/COMMITS.md).

> **Autoría y verificación:** Todo cambio, release y Pull Request registrado en este proyecto pertenece exclusivamente a la cuenta de GitHub **`copito111`**, **sin coautores** (`Co-Authored-By` prohibido).

---

## [3.0.0] - 2026-12-03

Versión final del curso desplegada con Docker Compose (Ruta B) en `main`, respaldada por las imágenes `copito111/api-tienda:3.0` y `copito111/web-tienda:3.0` en Docker Hub.

### Agregado (`feat` / `chore`)
- `chore(config):` configuración base del proyecto con `.gitignore` (excluyendo `.env`, `node_modules`, `dist`, `*.log`) y `.env.example` como plantilla segura.
- `feat(backend):` API REST en Node.js 20 Alpine + Express (`server.js`) con `mysql2`, reintentos de conexión a `db:3306`, creación automática de la tabla `productos`, `version: '3.0'` en `/api/health` y `Dockerfile` con usuario sin privilegios `node` y `.dockerignore`.
- `feat(frontend):` personalización de la interfaz React + Vite (`Tienda de Camilo Tamayo`, subtítulo con ficha `3663942` y textos en español) compilada en `Dockerfile` multi-etapa con `nginx:1.27-alpine`.
- `feat(compose):` definición de 4 servicios en [`compose.yaml`](compose.yaml): `frontend` (`8080:80`), `backend` (`3000:3000`), `db` (`mysql:8.4` sin puerto publicado, `healthcheck` con `mysqladmin ping` y volumen con nombre `datos`) y `adminer` (`8081:8080`).

### Documentación (`docs`)
- `docs(repo):` incorporación de [`README.md`](README.md), [`CONTRIBUTING.md`](CONTRIBUTING.md), [`docs/COMMITS.md`](docs/COMMITS.md) y `CHANGELOG.md` con el flujo oficial de ramas (`main`, `qa`, `dev`) y validaciones en entorno aislado.

---

## Registro de Cambios Intercambiados por Rama (`dev` ↔ `qa` ↔ `main`)

| Fecha | Rama Origen | Rama Destino | PR / Tag | Resumen de cambios promovidos | Cuenta GitHub | Coautores | Validación |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 2026-12-03 | `dev` | `qa` | `PR #1` | Promoción de backend `3.0`, frontend personalizado, `compose.yaml` (4 servicios), `README.md`, `CONTRIBUTING.md`, `docs/COMMITS.md` y `CHANGELOG.md`. | `copito111` | Ninguno | Pendiente de ejecución sobre `qa` |
| 2026-12-03 | `qa` | `main` | `PR #2` / `v3.0.0` | Promoción a producción y creación del release `v3.0.0` tras validación completa en entorno aislado sobre `qa`. | `copito111` | Ninguno | Validado en entorno aislado (`tienda-qa`) |
