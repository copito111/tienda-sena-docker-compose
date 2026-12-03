# Guía de Contribución, Flujo de Ramas y Pull Requests (`CONTRIBUTING.md`)

Este documento establece las normas obligatorias para gestionar ramas, Pull Requests (PR), validaciones en entorno aislado, releases y control de cambios en **Tienda de Camilo Tamayo — Proyecto Final Docker Compose (Ruta B)** (`https://github.com/copito111/tienda-sena-docker-compose`).

> **Regla absoluta de autoría y verificación:**
> 1. **Cero coautores:** No se deben añadir coautores (`Co-Authored-By`) en commits, merges de Pull Requests, notas de release ni en la documentación.
> 2. **Cuenta única verificada (`copito111`):** Todos los commits, Pull Requests y releases deben ejecutarse exclusivamente bajo la cuenta **`copito111`**.
> 3. **Secretos fuera del repositorio:** El archivo `.env` nunca debe versionarse en Git ni copiarse dentro de las imágenes Docker.

---

## 1. Estándar de Commits

Todo commit realizado en cualquiera de las ramas debe cumplir estrictamente con [`docs/COMMITS.md`](docs/COMMITS.md):

```text
tipo(alcance): descripción corta
```

---

## 2. Flujo de Ramas (`main`, `qa`, `dev`)

El repositorio maneja tres ramas permanentes y ramas temporales de trabajo:

### 2.1. Rol de cada rama

| Rama | Propósito | Estado / Estabilidad | Quién puede recibir cambios |
| :--- | :--- | :--- | :--- |
| `main` | Producción y releases oficiales etiquetados (`vX.Y.Z`). | Siempre estable y desplegable. | Únicamente vía Pull Request desde `qa` o `hotfix/*`. |
| `qa` | Validación funcional, pruebas en **entorno aislado** (`docker compose -p tienda-qa`) y control de calidad previo a promover a `main`. | Candidata a release (`RC`). | Únicamente vía Pull Request desde `dev`. |
| `dev` | Integración continua de desarrollo, personalización y documentación. | En desarrollo activo. | Commits directos en etapa base o Pull Requests desde `feat/*`, `fix/*`, `docs/*`. |

### 2.2. Diagrama de flujo entre ramas

```text
  feat/* / fix/* / docs/*
            │
            ▼  (integración en dev)
           dev   ──► [Registrar cambios en CHANGELOG.md]
            │ ▲
            │ │  (Sincronización tras validación aprobada en qa)
            ▼ │
           qa    ──► [Validación OBLIGATORIA en entorno aislado Docker Compose]
            │
            ▼  (PR de lanzamiento + tag vX.Y.Z)
          main   ──► [Release oficial en GitHub + imágenes en Docker Hub]
```

### 2.3. Validación obligatoria en entorno aislado sobre `qa`

Antes de promover cambios de `qa` hacia `main` se deben ejecutar y aprobar estas comprobaciones en un proyecto Compose aislado (sin reutilizar ni afectar otros entornos):

1. `git status --ignored -s` confirma que `.env` está ignorado y fuera del repositorio.
2. `docker compose config --quiet` retorna código `0` sin errores de sintaxis.
3. `docker compose -p tienda-qa up -d --build` levanta los 4 servicios (`frontend`, `backend`, `db`, `adminer`) y `db` alcanza estado `(healthy)` sin publicar el puerto `3306`.
4. `GET http://localhost:3000/api/health` responde JSON con `estado: "ok"`, `version: "3.0"` y `almacenamiento: "mysql (db)"`.
5. `http://localhost:8080` carga la tienda personalizada y permite registrar productos en MySQL; `http://localhost:8081` (Adminer) muestra la tabla `productos`.
6. `docker compose -p tienda-qa down` seguido de `up -d` conserva todos los registros en el volumen con nombre.
7. Las imágenes construidas (`copito111/api-tienda:3.0` y `copito111/web-tienda:3.0`) no contienen `.env`.

---

## 3. Cómo Trabajar los Pull Requests (PR)

### 3.1. Ciclo de vida de un PR

1. Confirmar que los commits cumplen `tipo(alcance): descripción corta`, pertenecen a `copito111` y no tienen `Co-Authored-By`.
2. Actualizar `CHANGELOG.md` documentando los cambios promovidos entre ramas.
3. Crear el PR siguiendo el orden `dev` → `qa` y `qa` → `main`.
4. Usar **únicamente** la plantilla estándar de descripción:

```markdown
## Descripción del cambio
- Primer cambio implementado, corregido o promovido.
- Segundo cambio o ajuste relevante.

## Commits incluidos
- `<hash>` `tipo(alcance): descripción corta`
```

5. Fusionar con **Create a merge commit** para conservar la trazabilidad completa entre `dev`, `qa` y `main`, sin añadir `Co-Authored-By`.

---

## 4. Verificación del Historial (`copito111`)

```powershell
git config --local user.name
git config --local user.email
git remote -v
git log -n 20 --format="%h | %an <%ae> | %s"
git log --grep="Co-Authored-By" --all --oneline
```
