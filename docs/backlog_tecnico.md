# Backlog Técnico — Estabilización airline_db

**Proyecto:** Sistema de Gestión Aerolínea — PostgreSQL + Liquibase  
**Aprendiz:** Laura Vanessa Perez Perdomo | Ficha: 3145555  
**Tablero Trello:** https://trello.com/invite/b/69de5fc9ecb3d6aa6f63bf32/ATTI27600e69725331a5d01eb9f16ebc91b1ACE25598/backlog-pgcrypto

---

## Historias de Usuario Esenciales

| ID | Historia de Usuario | Prioridad | Estado |
|----|---------------------|-----------|--------|
| HU-001 | Identificar y documentar los dominios funcionales del modelo existente | Alta | ✅ Done |
| HU-002 | Organizar la estructura base del repositorio y definir ramas develop, qa y main | Alta | ✅ Done |
| HU-003 | Contenerizar PostgreSQL para levantar la base de datos en entorno local | Crítica | ✅ Done |
| HU-004 | Contenerizar Liquibase e integrarlo al proyecto | Crítica | ✅ Done |
| HU-005 | Separar el DDL en changelogs organizados por dominio funcional | Alta | ✅ Done |
| HU-006 | Diseñar e implementar estrategia de roles y permisos diferenciados | Alta | ✅ Done |
| HU-007 | Construir plan de datos de prueba con orden de carga por dependencias | Alta | ✅ Done |
| HU-008 | Documentar seguimiento técnico y decisiones arquitectónicas (ADR) | Media | ✅ Done |

---

## EPICs y Tareas del Tablero Trello

El tablero contiene **33 tareas** distribuidas en **7 EPICs**:

| EPIC | Descripción | Prioridad |
|------|-------------|-----------|
| 🛡️ **Seguridad** | Cifrado con pgcrypto, autenticación y autorización por roles | Crítica |
| 💾 **Backups** | Estrategia de respaldo y plan de recuperación | Crítica |
| 🔐 **Auditoría** | Trazabilidad de operaciones, registro de cambios | Alta |
| ✅ **Integridad** | Validaciones, constraints y consistencia de datos | Alta |
| 🧪 **Testing** | Pruebas unitarias y validación funcional del modelo | Alta |
| ⚡ **Performance** | Índices y optimización de consultas | Media |
| 📚 **Documentación** | Guías técnicas, ADR y procedimientos | Media |

---

## Columnas del Tablero

| Columna | Descripción |
|---------|-------------|
| Backlog / HU | Tareas e historias pendientes de planificar |
| To do | Tareas listas para iniciar en el sprint |
| In progress | Trabajo activo en ejecución |
| QA / Testing | Validación de la tarea antes de cerrar |
| Done | Tareas completadas y verificadas |

---

## Criterios de Control

- **Prioridad:** Crítica / Alta / Media
- **Esfuerzo estimado** en horas por tarea
- **Dependencias** indicadas entre tarjetas relacionadas
- **Fecha límite** asignada por sprint
