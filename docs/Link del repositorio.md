# Link del Repositorio

**Repositorio del Proyecto Pgcrypto:**
https://github.com/vanessaperdomo/Proyecto-PruevaJesusAriel/tree/main

---

## Estructura de Ramas

Estrategia de versionamiento para manejo de ramas:

- **`main`** - Producción. Versión estable y lista para desplegar
- **`develop`** - Integración. Rama de desarrollo continuo con cambios validados
- **`qa`** - Testing. Rama para validación de funcionalidades antes de producción

---

## Estructura Inicial del Proyecto

```
pgcrypto_estructure/
├── 01_ddl/                    # Data Definition Language (tablas, esquemas, vistas)
├── 02_dml/                    # Data Manipulation Language (inserts, updates)
├── 03_dcl/                    # Data Control Language (roles, grants, políticas)
├── 04_tcl/                    # Transaction Control Language
├── 05_rollbacks/              # Scripts de reversión
└── docker/                    # Configuración Docker y Liquibase
```

---

## Primera HU Priorizada

**HU-001: Habilitar extensión pgcrypto y validar funcionalidades de encriptación**

### Ruta de Ejecución Técnica:

1. **Rama `develop`** - Crear rama feature: `feature/HU-001-pgcrypto-setup`
2. **Implementación** - Ejecutar script de inicialización en `01_ddl/00_extensions/`
3. **Testing** - Validar cifrado de datos en rama `qa`
4. **Integración** - Merge a `develop` → `main` con tag de versión

### Entregable:
- Script SQL con extensión pgcrypto habilitada
- Pruebas de encriptación/desencriptación
- Documentación de funciones criptográficas disponibles
