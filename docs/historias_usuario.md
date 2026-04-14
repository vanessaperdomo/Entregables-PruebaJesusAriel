# Historias de Usuario Esenciales (4.5)

**Propósito:** Definir las tareas técnicas clave que orientan la estabilización del proyecto pgcrypto, desde la documentación inicial hasta la validación técnica.

Estas 8 HU son la **guía mínima obligatoria**. Pueden ajustarse según necesidades, pero no deben perder el propósito de estabilizar el sistema.

---

## HU-001: Identificar y Documentar Dominios Funcionales

**¿Qué es?** Entender la estructura actual de la base de datos organizándola en "dominios" (áreas de negocio).

**¿Por qué?** Para saber qué tablas pertenecen a cada área y cómo se relacionan entre sí.

**¿Qué se entrega?**
- Lista de 11 dominios: Geografía, Identidad, Seguridad, Cliente, Aeropuerto, Aeronave, Operaciones, Ventas, Boarding, Pagos, Facturación
- Documento que explique qué hace cada dominio
- Diagrama simple mostrando relaciones

**Esto es importante porque:** Sin entender la estructura, no se puede organizar el código ni aplicar seguridad correctamente.

**Esfuerzo:** 8 horas | **Dependencias:** Ninguna (es lo primero)

---

---

## HU-002: Organizar Estructura Base del Repositorio

**¿Qué es?** Preparar GitHub con las ramas correctas (develop, qa, main) y la estructura de carpetas.

**¿Por qué?** Para que cada persona trabaje en su rama sin afectar el código productivo. GitFlow es el estándar del equipo.

**¿Qué se entrega?**
- Rama `main` - Código en producción
- Rama `develop` - Integración de cambios validados
- Rama `qa` - Testing antes de producción
- Documentación de cómo trabajar con las ramas
- Estructura de carpetas: /DDL, /DML, /DCL, /TCL, /rollbacks

**Esto es importante porque:** Si no hay ramas ordenadas, todos trabajan en el mismo código y hay conflictos.

**Esfuerzo:** 4 horas | **Bloqueado por:** HU-001

---

## HU-003: Contenerizar PostgreSQL

**¿Qué es?** Crear un contenedor Docker que levante PostgreSQL localmente con la extensión pgcrypto lista.

**¿Por qué?** Para que todos los desarrolladores tengan la misma BD sin instalar SQL manualmente.

**¿Qué se entrega?**
- `Dockerfile` con PostgreSQL 14+
- pgcrypto habilitado y funcionando
- `docker-compose.yml` para levantar todo de una vez
- Scripts de inicialización automática

**Esto es importante porque:** Sin esto, cada uno configura BD diferente y hay inconsistencias.

**Esfuerzo:** 6 horas | **Bloqueado por:** HU-002

---

## HU-004: Contenerizar Liquibase e Integración

**¿Qué es?** Agregar Liquibase al proyecto para controlar todos los cambios de BD de forma ordenada (versionado).

**¿Por qué?** Para que no haya sorpresas: cada cambio queda registrado y puede revertirse si algo falla.

**¿Qué se entrega?**
- `Dockerfile` para Liquibase
- Integración en `docker-compose.yml`
- Script que ejecuta cambios automáticamente
- Configuración de propiedades (qué BD usar, etc.)

**Esto es importante porque:** Sin versionado, nadie sabe qué cambios se aplicaron ni cómo revertir.

**Esfuerzo:** 8 horas | **Bloqueado por:** HU-003

---

## HU-005: Separar DDL en Changelogs Organizados

**¿Qué es?** Reorganizar todo el código SQL en carpetas organizadas por tipo (tablas, vistas, índices, etc.) y dominio.

**¿Por qué?** Para que sea fácil encontrar código y saber en qué orden se crean las cosas.

**¿Qué se entrega?**
- Carpetas claras: extensions → schemas → types → tables → views → functions → indexes
- Changelogs maestro que ordena todo
- Todo ejecutándose correctamente en Liquibase
- Sintaxis validada sin errores

**Esto es importante porque:** SQL desorganizado es un caos. Nadie entiende el proyecto.

**Esfuerzo:** 12 horas | **Bloqueado por:** HU-004

---

## HU-006: Diseñar e Implementar Roles y Permisos

**¿Qué es?** Crear diferentes "usuarios" (roles) con permisos diferentes para mayor seguridad.

**¿Por qué?** Un admin no debería tener el mismo acceso que un tester. También protege contra errores y ataques.

**¿Qué se entrega?**
- 4 roles: `admin` (todo), `developer` (desarrollo), `tester` (pruebas), `app_user` (aplicación)
- Matriz documentada mostrando qué puede hacer cada rol
- Permisos granulares por tabla
- Políticas de seguridad (RLS - Row Level Security)

**Esto es importante porque:** La seguridad no es opcional. pgcrypto sin permisos es incompleto.

**Esfuerzo:** 10 horas | **Bloqueado por:** HU-005

---

## HU-007: Construir Plan de Datos de Prueba

**¿Qué es?** Crear datos de ejemplo para testing, respetando las relaciones entre tablas.

**¿Por qué?** Para probar que todo funciona. Sin datos de prueba no se puede validar nada.

**¿Qué se entrega?**
- Script de insert con orden correcto (ciudades antes de aeropuertos, etc.)
- Datos coherentes y realistas
- Plan documentado de cómo cargar datos
- Validación de que todo se inserta sin error

**Esto es importante porque:** Probar con datos reales descubre errores que el código solo no muestra.

**Esfuerzo:** 10 horas | **Bloqueado por:** HU-006

---

## HU-008: Documentar Seguimiento Técnico y Decisiones

**¿Qué es?** Registrar por escrito todas las decisiones técnicas, configuraciones y lecciones aprendidas.

**¿Por qué?** Para que otros entiendan por qué se hizo así y no de otra manera. Previene repetir errores.

**¿Qué se entrega?**
- ADR (Registros de Decisiones Arquitectónicas)
- Documentación de todas las configuraciones aplicadas
- Matriz de dependencias entre tablas
- Guía de operación para el siguiente equipo

**Esto es importante porque:** Sin documentación, nadie entiende el proyecto y se pierden meses de conocimiento.

**Esfuerzo:** 8 horas | **Bloqueado por:** HU-007 (pero puede hacerse en paralelo)

---

## Orden de Ejecución (Muy Importante)

Las HU tienen **dependencias**: algunas no pueden empezar hasta que otras terminen.

```
Semana 1:
  ├─ HU-001 (documentar dominios) ✓
  └─ HU-002 (estructura repositorio) ✓

Semana 2:
  ├─ HU-003 (PostgreSQL Docker) ✓
  └─ HU-004 (Liquibase) ← espera HU-003

Semana 3:
  ├─ HU-005 (organizar DDL) ← espera HU-004
  └─ HU-006 (roles y permisos) ← espera HU-005

Semana 4:
  ├─ HU-007 (datos de prueba) ← espera HU-006
  └─ HU-008 (documentación) ← puede hacer en paralelo

TOTAL: 12 semanas (3 meses)
```

---

## Resumen Ejecutivo

| HU | Tema | Quién | Esfuerzo | Dependencia |
|----|------|-------|----------|-----------|
| 001 | Entender estructura BD | Arquitecto | 8h | --- |
| 002 | Preparar repositorio | DevOps | 4h | HU-001 |
| 003 | PostgreSQL con Docker | DevOps | 6h | HU-002 |
| 004 | Liquibase Docker | DevOps | 8h | HU-003 |
| 005 | Organizar SQL | DBA | 12h | HU-004 |
| 006 | Seguridad y roles | Seguridad | 10h | HU-005 |
| 007 | Datos de prueba | QA | 10h | HU-006 |
| 008 | Documentación final | Tech Lead | 8h | HU-007 |

---

## ¿Por Qué Estas 8 HU Son Obligatorias?

✅ **HU-001 y HU-002** - Sin entender estructura ni tener repo organizado, el resto falla  
✅ **HU-003 y HU-004** - Sin containers, cada dev usa una BD diferente → inconsistencias  
✅ **HU-005** - Sin DDL organizado, nadie entiende cómo se crea la BD  
✅ **HU-006** - Sin roles, la seguridad con pgcrypto es incompleta  
✅ **HU-007** - Sin datos de prueba no se puede validar nada  
✅ **HU-008** - Sin documentación, el proyecto muere cuando se va el equipo actual

---

## Próximos Pasos

1. ✅ Trello tiene el backlog (https://trello.com/b/...)
2. ✅ Este documento guía muestra qué hacer
3. **AHORA:** Empezar con HU-001 (mapear dominios)
4. Mover cada HU por el Trello: **Backlog → To do → In progress → QA → Done**

Cualquier HU que se saltee o se haga incompleta **retrasa todo el proyecto 1+ semanas**.
