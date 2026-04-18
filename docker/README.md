# Docker – Airline DB

Levanta **PostgreSQL 17** y ejecuta las migraciones con **Liquibase 4.27** de forma automática.

---

## Requisitos

- Docker Desktop (o Docker Engine + Compose plugin)
- Puerto `5432` disponible en tu máquina

---

## Servicios

| Servicio     | Imagen                    | Descripción                              |
|--------------|---------------------------|------------------------------------------|
| `postgres`   | `postgres:17`             | Base de datos principal                  |
| `liquibase`  | `liquibase/liquibase:4.27`| Ejecuta las migraciones y se detiene solo |

---

## Cómo levantar

### 1. Configurar variables de entorno

```bash
cp .env.example .env
```

El `.env` ya trae valores por defecto listos para desarrollo:

```env
POSTGRES_DB=airline_db
POSTGRES_USER=airline_user
POSTGRES_PASSWORD=airline_password
POSTGRES_PORT=5432
```

### 2. Levantar todo (PostgreSQL + migraciones)

```bash
docker compose up
```

Liquibase espera a que Postgres esté saludable (healthcheck), aplica todos los changesets y termina. No necesitas hacer nada más.

### 3. Solo levantar Postgres (sin migraciones)

```bash
docker compose up -d postgres
```

---

## Comandos útiles

```bash
# Ver logs de las migraciones
docker compose logs liquibase

# Ver estado de los changesets aplicados
docker compose run --rm liquibase \
  --url=jdbc:postgresql://postgres:5432/airline_db \
  --username=airline_user --password=airline_password status

# Rollback del último changeset
docker compose run --rm liquibase \
  --url=jdbc:postgresql://postgres:5432/airline_db \
  --username=airline_user --password=airline_password rollbackCount 1

# Conectarse a la base de datos
docker exec -it airline-db psql -U airline_user -d airline_db

# Detener y eliminar contenedores (los datos persisten en el volumen)
docker compose down

# Detener y eliminar todo, incluyendo el volumen de datos
docker compose down -v
```

---

## Volumen de datos

Los datos de PostgreSQL se persisten en el volumen `airline_data`. Al hacer `docker compose down` sin `-v`, los datos sobreviven al reinicio.

---

## Flujo interno

```
docker compose up
       │
       ├─► postgres  ──► healthcheck OK
       │
       └─► liquibase ──► lee changelog-master.yaml
                     ──► aplica changesets pendientes
                     ──► termina (exit 0)
```
