# Tienda de Camilo Tamayo — Proyecto Final Docker Compose (Ruta B)

Aplicación web multicontenedor personalizada de la **Tienda SENA v2** con base de datos MySQL 8.4 y cliente web Adminer, desarrollada para el curso **Despliegue de Aplicaciones y Servicios en Contenedores Docker** (SENA Regional Huila · CIES · Ficha 3663942).

## Requisitos

- Docker y Docker Compose (Docker Desktop en Windows o Docker Engine + Compose v2 en Linux).

## Cómo desplegar

1. Clonar este repositorio y ubicarse en la raíz del proyecto:
   ```bash
   git clone https://github.com/copito111/tienda-sena-docker-compose.git
   cd tienda-sena-docker-compose
   ```
2. Copiar `.env.example` a `.env` y completar los valores reales (especialmente `DB_PASSWORD`). El archivo `.env` está excluido en `.gitignore` y `.dockerignore`.
3. Validar la configuración de Compose:
   ```bash
   docker compose config --quiet
   ```
4. Construir e iniciar todos los servicios en segundo plano:
   ```bash
   docker compose up -d --build
   ```
5. Verificar el estado de los contenedores (el servicio `db` debe quedar en estado `healthy`):
   ```bash
   docker compose ps
   ```
6. Abrir en el navegador:
   - **Tienda (Frontend):** http://localhost:8080
   - **Salud de la API (Backend):** http://localhost:3000/api/health
   - **Administrador de BD (Adminer):** http://localhost:8081 (Sistema: `MySQL`, Servidor: `db`, Usuario: `root`, Base de datos: `tienda`)

## Servicios y puertos

| Servicio | Imagen / Build | Puerto publicado | Puerto interno | Descripción |
|---|---|---|---|---|
| `frontend` | `./frontend` (`copito111/web-tienda:3.0`) | `8080` | `80` | Aplicación React + Vite servida con Nginx |
| `backend` | `./backend` (`copito111/api-tienda:3.0`) | `3000` | `3000` | API REST en Node.js 20 + Express conectada a MySQL |
| `db` | `mysql:8.4` | *(no publicado)* | `3306` | Base de datos relacional con volumen `datos` y `healthcheck` |
| `adminer` | `adminer:latest` | `8081` | `8080` | Cliente web para inspeccionar tablas y registros en `db` |

## Persistencia y ciclo de vida

- Los datos de MySQL se almacenan en el volumen con nombre `datos` montado en `/var/lib/mysql`.
- Al ejecutar `docker compose down` y luego `docker compose up -d`, los contenedores y la red se recrean pero los productos registrados permanecen intactos.
- El puerto `3306` de MySQL permanece privado dentro de la red de Compose; tanto `backend` como `adminer` se conectan usando el nombre del servicio `db`.

## Flujo de Ramas, Trazabilidad y Validaciones

Este repositorio sigue el flujo de tres ramas descrito en [`CONTRIBUTING.md`](CONTRIBUTING.md), [`CHANGELOG.md`](CHANGELOG.md) y [`docs/COMMITS.md`](docs/COMMITS.md):

- **`main`:** rama estable de producción con releases etiquetados (`v3.0.0`).
- **`qa`:** rama de control de calidad validada en entorno aislado (`docker compose -p tienda-qa`) antes de promover a `main`.
- **`dev`:** rama de integración y desarrollo.

## Imágenes en Docker Hub

- https://hub.docker.com/r/copito111/api-tienda (`copito111/api-tienda:3.0`)
- https://hub.docker.com/r/copito111/web-tienda (`copito111/web-tienda:3.0`)

## Autor

Camilo Andres Tamayo Duran · Ficha 3663942 · GitHub / Docker Hub: `copito111`
