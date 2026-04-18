# Plan de Trabajo Inicial — airline_db | GFPI-F-135 V04

| **Proyecto** | Sistema de Gestión Aerolínea |
|---|---|
| **Aprendiz** | Laura Vanessa Perez Perdomo |
| **Ficha** | 3145555 |
| **Instructora** | Jesus Ariel |
| **Fecha** | Abril 2026 |

---

## Objetivo

Dejar la base técnica y documental del proyecto lista para continuar en el componente desescolarizado, partiendo del análisis del modelo existente hasta tener una estructura versionada, contenerizada, con roles implementados y ruta de ejecución clara.

---

## HU Priorizada — HU-001

**"Como aprendiz, necesito identificar y documentar los dominios funcionales del modelo para entender la estructura del sistema antes de hacer cualquier cambio."**

### Criterios de aceptación
- Los 11 dominios están identificados y nombrados.
- Cada dominio tiene entidades principales y relaciones documentadas.
- Se explica el propósito de cada dominio dentro del negocio.
- El documento `analisis_dominios.md` está completo y entregado.

**Resultado:** ✅ Completada — `docs/analisis_dominios.md` con los 11 dominios funcionales.

---

## Fases de Ejecución

### Fase 1 — Análisis y documentación

| Tarea | Entregable | Estado |
|-------|-----------|--------|
| Analizar `modelo_postgresql.sql` | `docs/analisis_dominios.md` | ✅ Done |
| Documentar 5 ADR | `adr/ADR-001` a `ADR-005` | ✅ Done |
| Definir backlog y HU-001 a HU-008 | `docs/backlog_tecnico.md` + Trello | ✅ Done |
| Proponer estrategia de ramas | ADR-004 + ramas `develop`, `qa`, `main` | ✅ Done |

### Fase 2 — Infraestructura base

| Tarea | Entregable | Estado |
|-------|-----------|--------|
| Crear estructura de carpetas del proyecto | `airline_db/` | ✅ Done |
| Configurar PostgreSQL en contenedor | `docker-compose.yml` — servicio `postgres:17` | ✅ Done |
| Configurar Liquibase en contenedor | `docker-compose.yml` — servicio `liquibase:4.27` | ✅ Done |
| Habilitar extensión pgcrypto | `01_ddl/00_extensions/001_enable_pgcrypto.sql` | ✅ Done |
| Separar DDL en changelogs por dominio | `01_ddl/03_tables/<dominio>/changelog.yaml` (12 dominios) | ✅ Done |
| Crear changelog maestro | `changelog-master.yaml` | ✅ Done |

### Fase 3 — Roles, permisos y RLS (HU-006)

| Tarea | Entregable | Estado |
|-------|-----------|--------|
| Crear 7 roles de base de datos | `03_dcl/00_roles/001_create_db_roles.sql` | ✅ Done |
| Definir grants diferenciados por rol | `03_dcl/01_grants/001_grant_permissions.sql` | ✅ Done |
| Implementar Row-Level Security | `03_dcl/02_policies/001_rls_policies.sql` | ✅ Done |
| Documentar rollbacks para DCL | `05_rollbacks/03_dcl/` | ✅ Done |

### Fase 4 — Datos de prueba y validaciones (HU-007)

| Tarea | Entregable | Estado |
|-------|-----------|--------|
| Scripts de inserción por dominio (11 archivos) | `02_dml/00_inserts/` | ✅ Done |
| Scripts de updates, deletes, upserts y patches | `02_dml/01_updates/` a `04_patches/` | ✅ Done |
| Scripts de validación de integridad | `02_dml/05_validations/` | ✅ Done |
| Plan de datos de prueba documentado | `docs/plan_datos_prueba.md` | ✅ Done |

### Fase 5 — Documentación final (HU-008)

| Tarea | Entregable | Estado |
|-------|-----------|--------|
| Documentar seguimiento técnico | `docs/seguimientos.md` | ✅ Done |
| Plan de trabajo inicial | `docs/plan_trabajo_inicial.md` | ✅ Done |
| Backlog con HU-001 a HU-008 | `docs/backlog_tecnico.md` | ✅ Done |
| Revisar coherencia de todos los entregables | Revisión cruzada | ✅ Done |

---

## Estructura del Repositorio Entregado

```
Entregables/
├── modelo_postgresql.sql
├── docs/
│   ├── analisis_dominios.md        ← HU-001
│   ├── backlog_tecnico.md          ← HU-001 / HU-008
│   ├── plan_datos_prueba.md        ← HU-007
│   ├── plan_trabajo_inicial.md     ← HU-008
│   └── seguimientos.md             ← HU-008
├── adr/
│   ├── ADR-001.md  ← Nuevo dominio: Auditoría
│   ├── ADR-002.md  ← Roles y permisos (RLS)
│   ├── ADR-003.md  ← Liquibase DDL
│   ├── ADR-004.md  ← Estrategia de ramas
│   └── ADR-005.md  ← Event Sourcing
└── airline_db/
    ├── docker-compose.yml          ← HU-003 / HU-004
    ├── changelog-master.yaml       ← HU-005
    ├── 01_ddl/                     ← HU-005
    ├── 02_dml/                     ← HU-007
    ├── 03_dcl/                     ← HU-006
    ├── 04_tcl/
    └── 05_rollbacks/
```

---

## Estrategia de Ramas

| Rama | Propósito |
|------|-----------|
| `main` | Versión estable entregada — cada commit es un release |
| `qa` | Versión en validación — se prueba antes de pasar a `main` |
| `develop` | Desarrollo activo — trabajo de HU y tareas del backlog |

---

## Resumen de HU Completadas

| HU | Descripción | Estado |
|----|-------------|--------|
| HU-001 | Identificar y documentar dominios funcionales | ✅ Done |
| HU-002 | Estructura base del repositorio y ramas | ✅ Done |
| HU-003 | Contenerizar PostgreSQL | ✅ Done |
| HU-004 | Contenerizar Liquibase | ✅ Done |
| HU-005 | Separar DDL en changelogs por dominio | ✅ Done |
| HU-006 | Roles, grants y Row-Level Security | ✅ Done |
| HU-007 | Plan de datos de prueba y scripts DML | ✅ Done |
| HU-008 | Documentación técnica y ADR | ✅ Done |
