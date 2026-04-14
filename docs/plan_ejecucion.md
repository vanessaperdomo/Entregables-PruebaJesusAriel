# Plan de Ejecución - Inicio Inmediato (Semana 1)

**Fecha:** 14 de abril de 2026  
**Estado:** 🟢 INICIANDO  
**Objetivo:** Comenzar con HU-001 y HU-002 esta semana (pueden hacerse en paralelo)

---

## 🚀 Esta Semana (Semana 1): HU-001 + HU-002

Ambas pueden empezar **AHORA**. No tienen dependencias entre sí.

---

## HU-001 - Identificar y Documentar Dominios Funcionales

**Responsable:** Arquitecto / Tech Lead  
**Duración:** 8 horas  
**Prioridad:** 🔴 CRÍTICA  
**Estado:** ⏳ POR INICIAR

### Tareas Específicas:

1. **Mapear 11 Dominios** (2h)
   - Geografía (continentes, países, ciudades, direcciones)
   - Identidad (personas, documentos, contactos)
   - Seguridad (usuarios, roles, permisos)
   - Clientes y Lealtad (clientes, programas, tiers, miles)
   - Aeropuertos (aeropuertos, terminales, gates, runways)
   - Aeronaves (fabricantes, modelos, cabinas, asientos, mantenimiento)
   - Operaciones (vuelos, segmentos, retrasos)
   - Ventas (reservas, pasajeros, tarifas, canales)
   - Boarding (grupos, check-in, boarding passes, validaciones)
   - Pagos (métodos, transacciones, reembolsos)
   - Facturación (facturas, líneas, impuestos, tipos de cambio)

2. **Crear Documento de Dominios** (4h)
   - Describir cada dominio en 3-5 líneas
   - Listar tablas de cada dominio
   - Identificar relaciones principales
   - Crear diagrama simple (puede ser texto o imagen)

3. **Validar con el Equipo** (2h)
   - Presentar a QA/Testers
   - Recoger feedback
   - Ajustar si hay errores

### Entregable:
📄 Archivo `DOMINIOS_FUNCIONALES.md` en `/docs`

### Criterio de Aceptación ✓
- [ ] Todos los 11 dominios identificados
- [ ] Documento legible y completo
- [ ] Diagrama básico visible
- [ ] Equipo aprobó

---

## HU-002 - Organizar Estructura Base del Repositorio

**Responsable:** DevOps / Tech Lead  
**Duración:** 4 horas  
**Prioridad:** 🔴 CRÍTICA  
**Estado:** ⏳ POR INICIAR

### Tareas Específicas:

1. **Crear Ramas en GitHub** (1h)
   ```bash
   git branch develop
   git branch qa
   # main ya existe
   ```

2. **Documentar Estrategia GitFlow** (2h)
   - Crear `CONTRIBUTING.md` con reglas
   - Explicar: feature/ branches → PR → develop → qa → main
   - Agregar ejemplo de workflow

3. **Preparar Estructura de Carpetas** (1h)
   ```
   pgcrypto_estructure/
   ├── 01_ddl/
   ├── 02_dml/
   ├── 03_dcl/
   ├── 04_tcl/
   ├── 05_rollbacks/
   └── docker/
   ```

### Entregable:
📄 Archivo `CONTRIBUTING.md` + Ramas creadas en GitHub

### Criterio de Aceptación ✓
- [ ] `develop` branch creada
- [ ] `qa` branch creada
- [ ] CONTRIBUTING.md documentado
- [ ] Equipo puede clonar y ver ramas

---

## 📋 Checklist de Esta Semana

**Lunes 14 de abril:**
- [ ] HU-001: Empezar mapeo de dominios
- [ ] HU-002: Crear ramas en GitHub

**Miércoles 16 de abril:**
- [ ] HU-001: Documento completado (50%)
- [ ] HU-002: CONTRIBUTING.md completado

**Viernes 18 de abril:**
- [ ] HU-001: Entregable final validado
- [ ] HU-002: Entregable final validado
- [ ] Ambas HU → Trello "Done"

---

## 📊 Próximas 2 Semanas (Semana 2-3)

Cuando terminen HU-001 y HU-002:

**Semana 2:**
- HU-003: Contenerizar PostgreSQL (6h) - DevOps

**Semana 2-3:**
- HU-004: Contenerizar Liquibase (8h) - DevOps (bloqueada por HU-003)

---

## 🎯 Cómo Usar Este Plan

1. **En Trello:**
   - Mover HU-001 a "In progress / En ejecución"
   - Mover HU-002 a "In progress / En ejecución"
   - Asignar responsables

2. **En GitHub:**
   - Crear rama: `feature/HU-001-dominios`
   - Crear rama: `feature/HU-002-repositorio`

3. **Diariamente:**
   - Checkout a tu rama feature
   - Completar tareas
   - Commit con messages: "HU-001: Mapeo de dominios"
   - Cuando termines: PR → develop → Trello "Done"

---

## ⚠️ Bloqueadores Conocidos

- Si HU-001 falla → HU-005 retrasa 1+ semana
- Si HU-002 falla → Conflictos en GitHub
- Si ambas fallan → Proyecto retrasa 2-3 semanas

**Acción:** Validar cada entregable antes de marcar "Done".

---

## 📞 Contacto

- Preguntas sobre HU-001? → Arquitecto
- Preguntas sobre HU-002? → DevOps
- Preguntas generales? → Tech Lead

**Reunión de Standup:** Cada viernes 10 AM (15 min)
