# Changelog

Todos los cambios relevantes realizados en **Tienda de Camilo Tamayo — Proyecto Final Docker Compose (Ruta B)** se registran en este archivo.

El formato sigue las pautas de [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/), el versionado [Semantic Versioning](https://semver.org/lang/es/) y el estándar definido en [`docs/COMMITS.md`](docs/COMMITS.md).

> **Autoría y verificación:** Todo cambio, release y Pull Request registrado en este proyecto pertenece exclusivamente a la cuenta de GitHub **`copito111`**, **sin coautores** (`Co-Authored-By` prohibido).

---

## [3.0.0] - 2026-12-03

Versión final del curso desplegada con Docker Compose (Ruta B) en `main`, respaldada por las imágenes `copito111/api-tienda:3.0` y `copito111/web-tienda:3.0` en Docker Hub.

### Agregado (`feat` / `chore`)
- **`848992d`** — Línea base inicial del proyecto (`backend/`, `frontend/`, `compose.yaml`, `.env.example`, `.gitignore`, `README.md`), excluyendo `.env`.
- Backend (`api-tienda:3.0`): API REST en Node.js 20 Alpine + Express con `mysql2`, reintentos a `db:3306`, creación automática de la tabla `productos`, `version: '3.0'` en `/api/health`, usuario sin privilegios `node` y `.dockerignore`.
- Frontend (`web-tienda:3.0`): personalización de la interfaz React + Vite (`Tienda de Camilo Tamayo`, ficha `3663942`) compilada en `Dockerfile` multi-etapa con `nginx:1.27-alpine`.
- Orquestación (`compose.yaml`): cuatro servicios (`frontend` en `8080`, `backend` en `3000`, `db` `mysql:8.4` sin puerto publicado con `healthcheck` y volumen `datos`, y `adminer` en `8081`).

### Documentación (`docs`)
- **`29791e5`** — `docs(commits):` incorporación de [`docs/COMMITS.md`](docs/COMMITS.md) con convención Conventional Commits y política cero coautores.
- **`fe87818`** — `docs(contributing):` incorporación de [`CONTRIBUTING.md`](CONTRIBUTING.md) definiendo el flujo de tres ramas (`main`, `qa`, `dev`) y validaciones obligatorias en entorno aislado sobre `qa`.
- **`d31bcd1`** — `docs(changelog):` creación inicial de `CHANGELOG.md`.
- **`4ab2caf`** — `docs(readme):` actualización de [`README.md`](README.md) con flujo de ramas, trazabilidad y despliegue.

---

## Validación Aislada Ejecutada en `qa` (`tienda-qa`)

Ejecutada sobre la rama `qa` (`3953d20`) con proyecto aislado `docker compose -p tienda-qa`:

| Comprobación | Resultado observado |
| :--- | :--- |
| `git status --ignored -s` | `!! .env` (excluido del repositorio) |
| `docker compose -p tienda-qa config --quiet` | Código de salida `0` |
| `docker compose -p tienda-qa up -d --build` | `db` en estado `(healthy)` sin publicar `3306`; `frontend`, `backend` y `adminer` en `Up` |
| `GET http://localhost:3000/api/health` | `{"estado":"ok","servicio":"api-tienda","version":"3.0","tienda":"Tienda de Camilo Tamayo","almacenamiento":"mysql (db)"}` |
| `GET http://localhost:8080` y `http://localhost:8081` | HTTP `200` en ambos servicios |
| Persistencia `POST /api/productos` + `down` + `up -d` | Producto `Producto QA Aislado` ($19.900) conservado (`4` registros tras recrear contenedores) |
| Imágenes `copito111/api-tienda:3.0` y `copito111/web-tienda:3.0` | Verificadas sin `.env` en su sistema de archivos |

---

## Registro de Cambios Intercambiados por Rama (`dev` ↔ `qa` ↔ `main`)

| Fecha | Rama Origen | Rama Destino | PR / Tag | Resumen de cambios promovidos | Cuenta GitHub | Coautores | Validación |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 2026-12-03 | `dev` | `qa` | [`PR #1`](https://github.com/copito111/tienda-sena-docker-compose/pull/1) (`3953d20`) | Promoción de `docs/COMMITS.md` (`29791e5`), `CONTRIBUTING.md` (`fe87818`), `CHANGELOG.md` (`d31bcd1`) y `README.md` (`4ab2caf`). | `copito111` | Ninguno | Aprobada en entorno aislado `tienda-qa` |
| 2026-12-03 | `dev` | `qa` | `PR #2` | Registro en `CHANGELOG.md` de los resultados de validación aislada en `tienda-qa` y trazabilidad de `PR #1`. | `copito111` | Ninguno | Sincronización de evidencias hacia `qa` |
| 2026-12-03 | `qa` | `main` | `PR #3` / `v3.0.0` | Promoción a producción (`main`) y publicación del release oficial `v3.0.0` tras validación aprobada en `qa`. | `copito111` | Ninguno | Validación completa aprobada bajo `copito111` |
