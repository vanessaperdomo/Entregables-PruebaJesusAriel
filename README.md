# Airline DB

Base de datos relacional para un sistema de gestión de aerolínea, construida en **PostgreSQL 17** con migraciones versionadas en **Liquibase**. Cubre el ciclo completo: desde geografía y personas hasta vuelos, reservas, pagos y facturación.

---

## Stack tecnológico

| Herramienta     | Versión | Rol                              |
|-----------------|---------|----------------------------------|
| PostgreSQL      | 17      | Motor de base de datos           |
| Liquibase       | 4.27    | Control de versiones del esquema |
| Docker Compose  | —       | Orquestación local               |
| pgcrypto        | —       | Extensión para cifrado de datos  |

---

## Estructura del proyecto

```
airline_db/
├── docker-compose.yml          # Orquestación de servicios
├── .env                        # Variables de entorno (no commitear)
├── changelog-master.yaml       # Entrada principal de Liquibase
│
├── 01_ddl/                     # Definición de estructura
│   ├── 00_extensions/          → pgcrypto
│   ├── 01_schemas/             → 10 schemas del negocio
│   └── 03_tables/              → Tablas por dominio
│
├── 02_dml/                     # Datos
│   ├── 00_inserts/             → Datos de referencia y catálogos
│   ├── 01_updates/             → Actualizaciones controladas
│   ├── 02_deletes/             → Eliminaciones controladas
│   ├── 03_upserts/             → Sincronización de catálogos
│   ├── 04_patches/             → Correcciones puntuales
│   └── 05_validations/         → Consultas de validación
│
├── 03_dcl/                     # Seguridad
│   ├── 00_roles/               → 7 roles de base de datos
│   ├── 01_grants/              → Permisos por rol y schema
│   └── 02_policies/            → Políticas Row-Level Security (RLS)
│
├── 04_tcl/                     # Transacciones
│   ├── 00_transaction_blocks/  → Flujo completo de booking con SAVEPOINTs
│   └── 01_manual_recoveries/   → Recuperación de factura errónea
│
└── 05_rollbacks/               # Rollback SQL por cada changeset
```

---

## Dominios del modelo

| Schema        | Dominio                                        |
|---------------|------------------------------------------------|
| `geography`   | Continentes, países, ciudades, monedas         |
| `identity`    | Personas, documentos, contactos                |
| `security`    | Usuarios, roles, permisos, RLS                 |
| `airline`     | Aerolíneas y operadora                         |
| `airport`     | Aeropuertos, terminales, puertas, pistas       |
| `aircraft`    | Aviones, cabinas, asientos, mantenimiento      |
| `flight_ops`  | Vuelos, segmentos, tripulación, demoras        |
| `commercial`  | Reservas, tickets, equipaje, abordaje          |
| `loyalty`     | Programa de millas, niveles, transacciones     |
| `payment`     | Pagos, transacciones, reembolsos               |
| `billing`     | Facturas, líneas, impuestos, tipo de cambio    |

---

## Roles de base de datos

| Rol                  | Acceso                                          |
|----------------------|-------------------------------------------------|
| `airline_admin`      | Full access a todos los schemas                 |
| `airline_ops`        | Operaciones de vuelo (airport, aircraft, flight)|
| `airline_commercial` | Reservas, tickets, fidelización                 |
| `airline_finance`    | Pagos y facturación                             |
| `airline_checkin`    | Check-in y abordaje solamente                   |
| `airline_analyst`    | Solo lectura en todos los schemas               |
| `airline_auditor`    | Solo lectura, incluyendo security               |

---

## Levantar el proyecto

```bash
# 1. Configurar variables de entorno
cp .env.example .env

# 2. Levantar PostgreSQL y aplicar migraciones
docker compose up

# 3. Verificar estado de migraciones
docker compose run --rm liquibase \
  --url=jdbc:postgresql://postgres:5432/airline_db \
  --username=airline_user --password=airline_password status
```

> Ver [`docker/README.md`](docker/README.md) para comandos detallados de Docker, rollbacks y conexión a la base de datos.

---

## Documentación adicional

| Archivo                            | Contenido                                   |
|------------------------------------|---------------------------------------------|
| `docs/analisis_dominios.md`        | Análisis detallado de cada dominio          |
| `docs/plan_trabajo_inicial.md`     | Plan de trabajo y fases del proyecto        |
| `docs/plan_datos_prueba.md`        | Estrategia de datos de prueba               |
| `docs/backlog_tecnico.md`          | Backlog técnico priorizado                  |
| `docs/seguimientos.md`             | Seguimiento de avance por entregable        |
| `adr/ADR-001.md` a `ADR-005.md`   | Decisiones de arquitectura documentadas     |
