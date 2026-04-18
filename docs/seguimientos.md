# Seguimiento Técnico — airline_db | GFPI-F-135 V04

| **Proyecto** | Sistema de Gestión Aerolínea |
|---|---|
| **Aprendiz** | Laura Vanessa Perez Perdomo |
| **Ficha** | 3145555 |
| **Instructora** | Jesus Ariel |
| **Fecha** | Abril 2026 |

---

## Registro de Actividades

| ID | Fecha | Actividad | Descripción | Estado |
|----|-------|-----------|-------------|--------|
| S-01 | 14/04/2026 | Análisis del modelo SQL | Revisión de `modelo_postgresql.sql`: 76 tablas, 11 schemas, constraints FK, UNIQUE y CHECK. Identificación de dependencias entre dominios. | ✅ Done |
| S-02 | 14/04/2026 | Identificación de dominios | Documentación de los 11 dominios funcionales con entidades, relaciones y justificación de negocio. Entregable: `docs/analisis_dominios.md`. | ✅ Done |
| S-03 | 14/04/2026 | Redacción de 5 ADR | Diseño y documentación de ADR-001 (auditoría), ADR-002 (roles/RLS), ADR-003 (Liquibase), ADR-004 (ramas git) y ADR-005 (Event Sourcing). | ✅ Done |
| S-04 | 14/04/2026 | Backlog y tablero Trello | Creación del tablero con 33 tareas en 7 EPICs. HU-001 a HU-008 definidas con prioridad, dependencias y estado. | ✅ Done |
| S-05 | 16/04/2026 | Estructura del repositorio | Creación de carpetas `airline_db/` con `01_ddl`, `02_dml`, `03_dcl`, `04_tcl`, `05_rollbacks`. Configuración de ramas `main`, `qa` y `develop`. | ✅ Done |
| S-06 | 16/04/2026 | Docker Compose | Configuración de `docker-compose.yml` con servicios `postgres:17` y `liquibase:4.27`, healthcheck, volumen persistente y variables `.env`. | ✅ Done |
| S-07 | 17/04/2026 | Changelogs DDL por dominio | Separación del DDL en 12 changelogs (uno por dominio funcional). Creación de `changelog-master.yaml` que los orquesta en orden de dependencias. | ✅ Done |
| S-08 | 17/04/2026 | Extensión pgcrypto | Configuración del changelog `00_extensions/0000changelog.yaml` para habilitar pgcrypto antes de cualquier migración de tablas. | ✅ Done |
| S-09 | 17/04/2026 | Roles de base de datos (DCL) | Creación de 7 roles: `airline_admin`, `airline_ops`, `airline_commercial`, `airline_finance`, `airline_checkin`, `airline_analyst`, `airline_auditor` en `03_dcl/00_roles/`. | ✅ Done |
| S-10 | 17/04/2026 | Grants por rol (DCL) | Definición de permisos `GRANT`/`REVOKE` diferenciados por schema y tabla para cada uno de los 7 roles en `03_dcl/01_grants/`. Rollbacks documentados. | ✅ Done |
| S-11 | 18/04/2026 | Row-Level Security (HU-006) | Implementación de políticas RLS en `03_dcl/02_policies/001_rls_policies.sql` para 5 tablas sensibles: `commercial.reservation`, `commercial.sale`, `payment.payment`, `identity.person` y `security.user_account`. Changelog y rollback incluidos. | ✅ Done |
| S-12 | 18/04/2026 | Scripts DML de inserción | 11 scripts SQL en `02_dml/00_inserts/` organizados por dominio, respetando el orden de dependencias FK. Scripts de updates, deletes, upserts y patches también incluidos. | ✅ Done |
| S-13 | 18/04/2026 | Validaciones de integridad | 5 consultas de validación en `02_dml/05_validations/validation_queries.sql` y `validation_queries.yaml`. Cubren FK nulas, duplicados, datos obligatorios y coherencia de fechas. | ✅ Done |
| S-14 | 18/04/2026 | Documentación final | Generación y revisión de `plan_datos_prueba.md`, `plan_trabajo_inicial.md`, `backlog_tecnico.md` y `seguimientos.md`. Coherencia verificada entre todos los entregables. | ✅ Done |

---

## Hallazgos Técnicos

- El dominio `commercial` es el más dependiente: requiere que los 7 dominios anteriores estén completamente insertados antes de operar.
- `pgcrypto` debe habilitarse como primer paso; `gen_random_uuid()` y `crypt()` son usados por múltiples tablas.
- Los scripts DML usan subconsultas `SELECT` para obtener UUIDs dinámicamente, garantizando portabilidad entre entornos sin hardcoding.
- `commercial.seat_assignment` tiene FK compuesta (`ticket_segment_id` + `flight_segment_id`) que debe existir antes del insert.
- Los upserts con `ON CONFLICT DO NOTHING` permiten re-ejecutar el changelog en catálogos ya poblados sin errores.
- Las políticas RLS requieren que la capa de aplicación pase el contexto del usuario mediante `SET LOCAL app.current_customer_id = '...'` antes de ejecutar consultas.

---

## Decisiones Tomadas

| Decisión | Justificación |
|----------|---------------|
| YAML como formato de changelogs | Mayor legibilidad que XML; compatible con Liquibase ≥ 4.x |
| Un changelog por dominio funcional | Cumple el criterio del instrumento; facilita mantenimiento independiente |
| Variables de entorno en `.env` | Evita credenciales hardcodeadas; compatible con cualquier entorno |
| Rollbacks en `05_rollbacks/` separado | Trazabilidad y fácil ejecución ante fallos en producción |
| 7 roles de base de datos diferenciados | Principio de menor privilegio; cada rol accede solo a lo que necesita |
| RLS en 5 tablas sensibles | Protección a nivel de motor, no de aplicación; no puede ser evadido por consultas directas |
| `changelog-master.yaml` sin DCL | Los scripts DCL se ejecutan manualmente o en un pipeline separado para mayor control |
