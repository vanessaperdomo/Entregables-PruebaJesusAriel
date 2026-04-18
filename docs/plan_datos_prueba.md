# Plan para Poblar Datos de Prueba — airline_db | GFPI-F-135 V04

| **Proyecto** | Sistema de Gestión Aerolínea |
|---|---|
| **Aprendiz** | Laura Vanessa Perez Perdomo |
| **Ficha** | 3145555 |
| **Instructora** | Jesus Ariel |
| **Fecha** | Abril 2026 |
| **Instrumento** | GFPI-F-135 V04 |

---

## 1. Introducción y Objetivo

Este documento describe el plan técnico para poblar datos de prueba en `airline_db`, sistema de gestión de aerolínea implementado en PostgreSQL con 76 tablas distribuidas en 11 schemas funcionales.

La estrategia utiliza Liquibase para versionar y ejecutar los scripts de inserción, garantizando reproducibilidad y control de cambios. El plan cumple los cuatro requisitos del instrumento:

- Orden de inserción respetando dependencias entre tablas (claves foráneas).
- Scripts de inserción documentados por dominio funcional.
- Validaciones y pruebas unitarias de integridad de datos.
- Registro claro del seguimiento técnico realizado.

### 1.1 Estructura de carpetas DML

```
airline_db/02_dml/
  ├── 00_inserts/       ← 11 scripts de inserción (uno por dominio)
  ├── 01_updates/       ← Actualizaciones de datos existentes
  ├── 02_deletes/       ← Eliminaciones controladas
  ├── 03_upserts/       ← INSERT … ON CONFLICT (sin duplicados)
  ├── 04_patches/       ← Correcciones puntuales
  └── 05_validations/   ← Consultas de verificación e integridad
```

---

## 2. Orden de Inserción por Dependencias

| Fase | Schema | Tablas (orden interno) | Nota de dependencia |
|------|--------|----------------------|---------------------|
| **1** | **geography** | time_zone → continent → currency → country → state_province → city → district → address | Sin dependencias externas. Tablas maestras de referencia. |
| **2** | **identity** | person_type · document_type · contact_type → person → person_document · person_contact | Referencia `geography.country`. |
| **3** | **security** | user_status · security_role · security_permission → user_account → user_role · role_permission | Referencia `identity.person`. |
| **4** | **airline / loyalty** | airline → customer_category · benefit_type · loyalty_program → loyalty_tier → customer → loyalty_account → loyalty_account_tier · miles_transaction | `airline` depende de `geography.country`; `loyalty` de `airline` e `identity`. |
| **5** | **airport** | airport → terminal → boarding_gate · runway · airport_regulation | Referencia `geography.address`. |
| **6** | **aircraft** | aircraft_manufacturer → aircraft_model · cabin_class → aircraft → aircraft_cabin → aircraft_seat · maintenance_provider · maintenance_type → maintenance_event | Referencia `airline.airline` y `aircraft_model`. |
| **7** | **flight_ops** | flight_status · delay_reason_type → flight → flight_segment → flight_delay | Depende de `airline`, `aircraft` y `flight_status`. |
| **8** | **commercial** | reservation_status · sale_channel · fare_class · ticket_status → fare → reservation → reservation_passenger → sale → ticket → ticket_segment → seat_assignment · baggage → check_in_status → check_in → boarding_pass → boarding_validation | Dominio más dependiente: requiere las 7 fases anteriores completas. |
| **9** | **payment** | payment_status · payment_method → payment → payment_transaction · refund | Referencia `commercial.sale` y `geography.currency`. |
| **10** | **billing** | invoice_status · tax · exchange_rate → invoice → invoice_line | Referencia `commercial.sale` y `geography.currency`. |

> **Regla:** nunca insertar en una tabla hija antes de que existan los registros padre. Si aparece error de FK, verificar que la fase anterior fue ejecutada completamente.

---

## 3. Scripts de Inserción Documentados

Los 11 scripts están en `02_dml/00_inserts/` y se ejecutan en orden estricto:

| Archivo | Dominio | Fase |
|---------|---------|------|
| `001_insert_geography_tables.sql` | geography | 1 |
| `002_insert_identity_tables.sql` | identity | 2 |
| `003_insert_security_tables.sql` | security | 3 |
| `004_insert_loyalty_tables.sql` | airline / loyalty | 4 |
| `005_insert_airports_tables.sql` | airport | 5 |
| `006_insert_aircraft_tables.sql` | aircraft | 6 |
| `007_insert_flight_tables.sql` | flight_ops | 7 |
| `008_insert_commercial_tables.sql` | commercial | 8 |
| `009_insert_boarding_tables.sql` | boarding | 8b |
| `010_insert_payment_tables.sql` | payment | 9 |
| `011_insert_billing_tables.sql` | billing | 10 |

El `changelog.yaml` en `02_dml/00_inserts/` orquesta su ejecución en ese orden vía Liquibase.

### 3.1 Patrón — Fase 1 (geography)

```sql
INSERT INTO geography.time_zone (time_zone_name, utc_offset_minutes)
VALUES ('America/Bogota', -300);

INSERT INTO geography.currency (iso_currency_code, currency_name, currency_symbol, minor_units)
VALUES ('COP', 'Peso Colombiano', '$', 0);
```

### 3.2 Patrón — Fase 3 (security con pgcrypto)

```sql
-- Requiere que pgcrypto esté habilitado
INSERT INTO security.user_account (person_id, user_status_id, username, password_hash)
SELECT p.person_id, us.user_status_id,
       'lgomez', crypt('Passw0rd!', gen_salt('bf'))
FROM identity.person p
JOIN security.user_status us ON us.status_code = 'ACTIVE'
WHERE p.first_name = 'Laura' AND p.last_name = 'Gomez';
```

### 3.3 Upserts — catálogos idempotentes

```sql
-- 03_upserts/03_upsert_currency.sql
INSERT INTO geography.currency (iso_currency_code, currency_name, currency_symbol, minor_units)
VALUES ('USD', 'Dolar Americano', '$', 2)
ON CONFLICT (iso_currency_code) DO NOTHING;
```

---

## 4. Validaciones y Pruebas Unitarias

Archivos en `02_dml/05_validations/`. Se integran en Liquibase como `sqlCheck` con `onFail: HALT`.

| ID | Objetivo | SQL | Esperado |
|----|----------|-----|----------|
| **V-01** | Ninguna persona con tipo nulo | `SELECT COUNT(*) FROM identity.person WHERE person_type_id IS NULL` | **0** |
| **V-02** | Sin monedas duplicadas | `SELECT iso_currency_code, COUNT(*) FROM geography.currency GROUP BY iso_currency_code HAVING COUNT(*) > 1` | **0 filas** |
| **V-03** | Ningún ticket sin número | `SELECT COUNT(*) FROM commercial.ticket WHERE ticket_number IS NULL` | **0** |
| **V-04** | Fechas coherentes en facturas | `SELECT COUNT(*) FROM billing.invoice WHERE due_at < issued_at` | **0** |
| **V-05** | Todo aeropuerto con dirección válida | `SELECT COUNT(*) FROM airport.airport a LEFT JOIN geography.address ad USING (address_id) WHERE ad.address_id IS NULL` | **0** |
| **V-06** | Mínimo 5 personas insertadas | `SELECT COUNT(*) FROM identity.person` | **≥ 5** |
| **V-07** | Saldo de millas positivo (LM-000001) | `SELECT SUM(miles_delta) FROM loyalty.miles_transaction mt JOIN loyalty.loyalty_account la USING (loyalty_account_id) WHERE la.account_number='LM-000001'` | **500** |
| **V-08** | HK-4800 tiene 180 asientos | `SELECT COUNT(*) FROM aircraft.aircraft_seat s JOIN aircraft.aircraft_cabin c USING (aircraft_cabin_id) JOIN aircraft.aircraft ac USING (aircraft_id) WHERE ac.registration_number='HK-4800'` | **180** |
| **V-09** | Pago de SALE-001 aprobado | `SELECT ps.status_code FROM payment.payment p JOIN payment.payment_status ps USING (payment_status_id) JOIN commercial.sale s USING (sale_id) WHERE s.sale_code='SALE-001'` | **APPROVED** |
| **V-10** | Total factura FE-001 correcto | `SELECT SUM(quantity * unit_price) FROM billing.invoice_line il JOIN billing.invoice i USING (invoice_id) WHERE i.invoice_number='FE-001-0000001'` | **180 000** |

---

## 5. Integración con Liquibase

El `02_dml/changelog.yaml` orquesta todo el proceso DML en orden:

```yaml
databaseChangeLog:
  - include:
      file: 00_inserts/changelog.yaml        # Fases 1-10
  - include:
      file: 01_updates/01_update_geography.yaml
  - include:
      file: 02_deletes/02_delete_reference.yaml
  - include:
      file: 03_upserts/03_upsert_currency.yaml
  - include:
      file: 04_patches/04_patch_data.yaml
  - include:
      file: 05_validations/validation_queries.yaml
```

| Ventaja | Implementación | Beneficio |
|---------|---------------|-----------|
| Control de versiones | ID único por changeset | No se ejecuta dos veces |
| Ejecución ordenada | `changelog.yaml` define la secuencia | Respeta las FK del modelo |
| Trazabilidad | Tabla `DATABASECHANGELOG` | Auditoría de qué se insertó y cuándo |
| Portabilidad | Mismo YAML en dev, QA y producción | Sin scripts manuales por entorno |

---

## 6. Hallazgos Técnicos

- `commercial` es el dominio más dependiente: requiere las 7 fases anteriores completas.
- `pgcrypto` debe habilitarse antes de cualquier migración (`gen_random_uuid()` y `crypt()` son necesarios en múltiples tablas).
- Los scripts usan subconsultas `SELECT` para obtener UUIDs dinámicamente, garantizando portabilidad entre entornos.
- `commercial.seat_assignment` tiene FK compuesta (`ticket_segment_id` + `flight_segment_id`) que debe existir antes del insert.
- Los upserts con `ON CONFLICT DO NOTHING` permiten re-ejecutar el changelog sin errores en catálogos ya poblados.
- Las políticas RLS implementadas en `03_dcl/02_policies/001_rls_policies.sql` garantizan que cada rol solo accede a los datos que le corresponden, incluyendo los datos de prueba.

---

## 7. Conclusiones

El plan cumple los cuatro requisitos del instrumento GFPI-F-135 V04:

- **Orden de inserción:** 10 fases respetando el grafo completo de dependencias FK para las 76 tablas.
- **Scripts documentados:** 11 archivos SQL en `02_dml/00_inserts/` organizados por dominio con `changelog.yaml` propio.
- **Validaciones:** 10 pruebas (V-01 a V-10) integradas como `sqlCheck` que detienen el despliegue ante cualquier inconsistencia.
- **Seguimiento técnico:** 14 actividades registradas con fecha, descripción y estado en `docs/seguimientos.md`.
