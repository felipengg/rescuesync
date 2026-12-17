# RescueSync

Proyecto académico grupal. Esta copia de portfolio conserva el historial del [repositorio original](https://github.com/ManuelTierno2/rescuesync).

**Aporte de Felipe Niño Gómez:** ajustes al flujo de ofertas de ONG en Bonita BPM ([commit 00e77dc](https://github.com/ManuelTierno2/rescuesync/commit/00e77dc)).

> **Solo para desarrollo local.** Los usuarios, contraseñas y secretos de ejemplo son para una demo descartable. No los reutilices ni expongas los servicios de la demo a Internet.

Plataforma para coordinar respuesta ante desastres: municipios, centro coordinador, ONGs y (opcional) Bonita BPM.

| Parte | Carpeta | Puerto |
|---|---|---|
| Frontend (React + Vite) | `frontend/` | http://localhost:5173 |
| Backend (Node + Express + Prisma) | `backend/` | http://localhost:3000 |
| Sistema Nacional (API base: health/login) | `sistema_nacional/` | http://localhost:3001 |
| Proceso Bonita | `app/` | Studio / http://localhost:8080/bonita |

Documentación: [backend/README.md](backend/README.md), [frontend/README.md](frontend/README.md), [BONITA_WORKFLOW.md](BONITA_WORKFLOW.md), [BONITA_USUARIOS_LOCAL.md](BONITA_USUARIOS_LOCAL.md) (3 usuarios Bonita por actor), [IMPLEMENTACION.md](IMPLEMENTACION.md), [ENTREGA3.md](ENTREGA3.md) (Sistema Nacional, fuera de E2).

Guía actual de arranque conjunto, pruebas y límites de la integración nacional:
[PRUEBAS_INTEGRACION.md](PRUEBAS_INTEGRACION.md). El Sistema Nacional expone
validación, compromiso y liberación; se integra vía Bonita 1.7 y el back
cuando están configuradas las variables `SN_*` (ver [ENTREGA3.md](ENTREGA3.md)).

## Requisitos

- **Node.js 24.x** (el `package.json` pide `>=24 <25`; con Node 25 puede arrancar con warning)
- **npm**
- **PostgreSQL** (local **o** Docker)
- Opcional: Bonita Community 2025.2

## Arranque rápido

### 1. PostgreSQL

**Opción A — Docker** (incluida en el repo):

```bash
docker compose up -d postgres
```

Levanta Postgres 16 en `127.0.0.1:5440` con usuario/password/db `rescuesync`, y crea también `rescuesync_test`.

**Opción B — PostgreSQL local:**

```sql
CREATE ROLE rescuesync LOGIN PASSWORD 'tu_password';
CREATE DATABASE rescuesync OWNER rescuesync;
CREATE DATABASE rescuesync_test OWNER rescuesync;
```

### 2. Variables de entorno

```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
```

Generá una clave local nueva ejecutando `node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"` y guardá el resultado en `JWT_SECRET` dentro de `backend/.env`. No subas ese archivo a Git.

Si también vas a arrancar Sistema Nacional, ejecutá el comando otra vez para generar una clave **distinta**. Antes de levantar ese servicio, definila como `SN_JWT_SECRET` en el entorno de Docker Compose o como `JWT_SECRET` en `sistema_nacional/.env` si lo ejecutás con Node. Para arrancar solo PostgreSQL no hace falta esa segunda clave.

Editá `backend/.env` (ver tablas más abajo). Con Docker, podés usar:

```dotenv
DATABASE_URL="postgresql://rescuesync:rescuesync@127.0.0.1:5440/rescuesync"
TEST_DATABASE_URL="postgresql://rescuesync:rescuesync@127.0.0.1:5440/rescuesync_test"
```

Para recorrer el flujo web **sin** Sistema Nacional:

```dotenv
OFERTAS_VALIDACION_MODE=DESARROLLO
BONITA_ENABLED=false
```

Abrí **http://localhost:5173/login**. Usuarios seed (password `demo1234`): `municipio@rescuesync.test`, `coordinador@rescuesync.test`, `ong.a@rescuesync.test`, `ong.b@rescuesync.test`, `auditor@rescuesync.test`. Onboarding ONG: `/register`.

### 3. Backend

```bash
cd backend
npm ci
npm run generate
npm run db:migrate
npm run db:seed
npm run dev
```

Qué hace cada comando:

| Comando | Para qué |
|---|---|
| `npm ci` | Instala dependencias según el lockfile |
| `npm run generate` | Genera el cliente Prisma |
| `npm run db:migrate` | Aplica `prisma/migrations/` (crea/actualiza tablas) |
| `npm run db:seed` | Carga usuarios de prueba |
| `npm run dev` | API en http://localhost:3000 |

### 4. Frontend

En otra terminal:

```bash
cd frontend
npm ci
npm run dev
```

Abrí **http://localhost:5173**.

## Variables de entorno

### Backend (`backend/.env`)

| Variable | Descripción | Ejemplo / default |
|---|---|---|
| `NODE_ENV` | Entorno | `development` |
| `PORT` | Puerto HTTP | `3000` |
| `DATABASE_URL` | Postgres de la app (**obligatoria**) | `postgresql://rescuesync:…@127.0.0.1:5440/rescuesync` |
| `TEST_DATABASE_URL` | Postgres solo para tests (nombre debe terminar en `_test`) | `…/rescuesync_test` |
| `BONITA_ENABLED` | Integra con Bonita | `false` / `true` |
| `BONITA_URL` | Base URL del motor | `http://localhost:8080/bonita` |
| `BONITA_USER_MUNICIPIO` / `BONITA_PASS_MUNICIPIO` | Usuario Bonita actor Municipio | `rs.municipio` |
| `BONITA_USER_COORDINADOR` / `BONITA_PASS_COORDINADOR` | Usuario Bonita actor CentroCoordinador | `rs.coordinador` |
| `BONITA_USER_ONG` / `BONITA_PASS_ONG` | Usuario Bonita actor ONG | `rs.ong` |
| `BONITA_PROCESS_ID` | ID de la definición **RescueSync** desplegada | decimal positivo |
| `BONITA_TIMEOUT_MS` | Timeout llamadas Bonita (1–60000) | `10000` |
| `BONITA_WORKFLOW_PROCESS_IDS` | IDs de definiciones habilitadas para el workflow completo; vacío bloquea tramos nuevos | (vacío) |
| `BONITA_CALLBACK_SECRET` | Secreto de conectores Studio (≥32 chars); nunca en `VITE_*` | (vacío) |
| `OFERTAS_VALIDACION_MODE` | `PENDIENTE` (seguro) o `DESARROLLO` (permite adjudicar sin SN) | `PENDIENTE` |
| `JWT_SECRET` | Clave de firma obligatoria (32 caracteres como mínimo) | Generar una clave aleatoria propia |
| `JWT_EXPIRES_IN` | Expiración del token | `8h` |
| `AUTH_ALLOW_DEV_HEADER` | Acepta `X-Dev-User-Id` (solo tests/dev) | `false` (en test, default true) |

Con `BONITA_ENABLED=false` no hace falta completar el resto de variables Bonita. Con `true`, configurar los **tres** pares de credenciales (ya no existe un único `BONITA_USERNAME`).

### Frontend (`frontend/.env`)

| Variable | Descripción |
|---|---|
| `VITE_API_URL` | Base de la API: `http://localhost:3000/api` |

No poner credenciales Bonita en el frontend (`VITE_*` se empaquetan en el cliente).

## Usuarios de desarrollo (seed)

Login JWT (password `demo1234`):

| Rol | Email | Organización |
|---|---|---|
| MUNICIPIO | `municipio@rescuesync.test` | Municipio de prueba |
| COORDINADOR | `coordinador@rescuesync.test` | Centro Coordinador |
| ONG | `ong.a@rescuesync.test` / `ong.b@…` | ONG A / ONG B |
| AUDITOR | `auditor@rescuesync.test` | Auditoría |

## Flujo mínimo para probar la UI

1. Login como **MUNICIPIO** → registrar emergencia.
2. Login **COORDINADOR** → crear lotes → **Publicar convocatoria**.
3. Login **ONG** → cargar en **/inventario** ítems con un código del Sistema Nacional (obligatorio; el desplegable lista el catálogo que publica el SN) → ofertar eligiendo un ítem del mismo tipo que el lote (si el ítem no tiene código, el formulario lo pide y lo guarda) → editar ofertas (versionado). Consorcios son opcionales.
4. Con `OFERTAS_VALIDACION_MODE=DESARROLLO`, municipio adjudica; ONG lee y finaliza; coordinador monitorea y cierra.

## Bonita (opcional)

Si habilitás los callbacks, generá un secreto aleatorio independiente y configurá el mismo valor en `BONITA_CALLBACK_SECRET` y en los conectores HTTP de Bonita Studio. No uses los valores históricos de demo que aparecen en el proceso; si los reutilizaste fuera de una demo descartable, reemplazalos.

1. Desplegar el proceso **RescueSync** desde Bonita Studio.  
2. Completar `BONITA_*` en `backend/.env` y `BONITA_ENABLED=true`.  
3. Reiniciar el backend.  
4. Ver detalle de integración y cambios de Studio en [BONITA_WORKFLOW.md](BONITA_WORKFLOW.md).

## Estructura

```text
rescuesync/
├── frontend/          # React + Vite (JWT)
├── backend/           # Express + Prisma + Bonita + auth
├── app/               # Proyecto Bonita (RescueSync 1.5)
├── docker-compose.yml
├── BONITA_WORKFLOW.md
├── ENTREGA3.md        # Sistema Nacional (fuera de E2)
└── IMPLEMENTACION.md
```
