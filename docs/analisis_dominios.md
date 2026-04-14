# 4.1 IDENTIFICACIÓN DE DOMINIOS DEL MODELO

## Introducción

Este documento analiza el modelo de base de datos para un sistema de gestión de aerolíneas. El modelo está organizado en diferentes secciones que representan los dominios funcionales del proyecto. Cada dominio agrupa entidades relacionadas que cumplen funciones específicas dentro del negocio.

---

## DOMINIO 1: GEOGRAFÍA Y DATOS DE REFERENCIA

Este dominio almacena toda la información geográfica del mundo necesaria para localizar lugares y personas.

### Entidades principales
- `time_zone`: Información de zonas horarias
- `continent`: Los continentes del mundo
- `country`: Países con códigos ISO
- `state_province`: Estados o provincias dentro de países
- `city`: Ciudades con referencias a zonas horarias
- `district`: Distritos dentro de ciudades
- `address`: Direcciones específicas con coordenadas GPS
- `currency`: Monedas y símbolos

### Relación
`continent` → `country` → `state_province` → `city` → `district` → `address`

### Por qué existe
Todos los datos del sistema necesitan una ubicación geográfica. Los aeropuertos están en ciudades, los clientes tienen domicilios, los proveedores de mantenimiento tienen oficinas.

---

## DOMINIO 2: IDENTIDAD DE PERSONAS

Gestiona la información de todas las personas que interactúan con el sistema.

### Entidades principales
- `person_type`: Categoría de persona (pasajero, empleado, etc.)
- `person`: Datos demográficos (nombre, apellido, fecha de nacimiento, género)
- `document_type`: Tipos de documentos (pasaporte, licencia, etc.)
- `person_document`: Documentos específicos que posee cada persona
- `contact_type`: Tipos de contacto (email, teléfono, etc.)
- `person_contact`: Formas de contacto específicas de una persona

### Relación
`person_type` ← `person` → `person_document` ← `document_type`  
`person` → `person_contact` ← `contact_type`

### Por qué existe
Es fundamental tener identificada a cada persona en el sistema. Sin esta información no se pueden hacer reservas, no se pueden emitir pasajes, y no se pueden verificar identidades para vuelos internacionales.

---

## DOMINIO 3: SEGURIDAD Y PERMISOS

Controla el acceso al sistema y define qué puede hacer cada usuario.

### Entidades principales
- `user_status`: Estados del usuario (activo, inactivo, bloqueado)
- `user_account`: Cuenta de usuario con username y contraseña
- `security_role`: Roles del sistema (admin, agente, ejecutivo)
- `security_permission`: Permisos específicos (crear reserva, emitir pasaje, etc.)
- `user_role`: Asignación de roles a usuarios
- `role_permission`: Asignación de permisos a roles

### Relación
`user_account` → `user_role` → `security_role` → `role_permission` → `security_permission`

### Por qué existe
Protege la integridad del sistema. Un agente de ventas no debe poder suspender usuarios. Un cliente no debe poder cambiar precios. Esto es crítico para la seguridad de la aerolínea.

---

## DOMINIO 4: CLIENTES Y PROGRAMA DE FIDELIZACIÓN

Gestiona a los clientes de la aerolínea y cómo recompensamos su lealtad.

### Entidades principales
- `customer_category`: Categorías de clientes (frecuente, ocasional)
- `customer`: Vinculación de una persona con la aerolínea
- `loyalty_program`: Programa de puntos/millas
- `loyalty_tier`: Niveles de membresía (bronce, plata, oro, platino)
- `loyalty_account`: Cuenta de fidelización de un cliente
- `loyalty_account_tier`: Historial de niveles alcanzados
- `miles_transaction`: Registro de ganancia/pérdida de millas
- `benefit_type`: Tipos de beneficios (sala VIP, cambio gratis)
- `customer_benefit`: Beneficios otorgados a clientes

### Relación
`person` → `customer` → `loyalty_account` → `loyalty_account_tier`  
`loyalty_program` → `loyalty_tier`  
`customer` → `customer_benefit`

### Por qué existe
Diferencia a los clientes frecuentes de los ocasionales. El tracking de millas es muy importante para generar ingresos y mantener clientes felices.

---

## DOMINIO 5: INFORMACIÓN DE AEROPUERTOS

Almacena datos sobre aeropuertos, sus instalaciones y regulaciones.

### Entidades principales
- `airport`: Datos del aeropuerto (nombre, códigos IATA e ICAO)
- `terminal`: Terminales dentro del aeropuerto
- `boarding_gate`: Puertas de embarque en las terminales
- `runway`: Pistas de despegue y aterrizaje
- `airport_regulation`: Regulaciones y restricciones

### Relación
`address` → `airport` → `terminal` → `boarding_gate`  
`airport` → `runway`

### Por qué existe
Necesitamos saber exactamente de qué puerta embarca el pasajero, qué pista se usa, y qué regulaciones aplican en cada lugar.

---

## DOMINIO 6: INFORMACIÓN DE AERONAVES

Gestiona los aviones de la aerolínea, sus características y mantenimiento.

### Entidades principales
- `aircraft_manufacturer`: Fabricantes (Boeing, Airbus)
- `aircraft_model`: Modelos específicos (B737, A380)
- `cabin_class`: Clases de cabina (económica, business, primera)
- `aircraft`: Aviones específicos con número de registro
- `aircraft_cabin`: Cabinas dentro de cada avión
- `aircraft_seat`: Asientos individuales
- `maintenance_provider`: Empresas que hacen el mantenimiento
- `maintenance_type`: Tipos de mantenimiento
- `maintenance_event`: Registros de cada mantenimiento

### Relación
`aircraft_manufacturer` → `aircraft_model` → `aircraft`  
`aircraft` → `aircraft_cabin` → `aircraft_seat`  
`aircraft` → `maintenance_event` ← `maintenance_type`

### Por qué existe
Necesitamos saber cuántos asientos tiene cada avión, qué clases ofrece, y cuándo fue el último mantenimiento. Un avión en mantenimiento no puede volar.

---

## DOMINIO 7: OPERACIONES DE VUELO

Registra información sobre cada vuelo: horarios, estados, y retrasos.

### Entidades principales
- `flight_status`: Estados del vuelo (programado, despegado, completado, cancelado)
- `flight`: Un vuelo específico en una fecha específica
- `flight_segment`: Cada etapa de un vuelo (puede tener escalas)
- `delay_reason_type`: Razones de retrasos
- `flight_delay`: Registro de cada retraso

### Relación
`airline` → `flight` → `flight_segment`  
`airport` ← `flight_segment` → `airport`  
`flight_segment` ← `flight_delay`

### Por qué existe
Los pasajeros necesitan saber cuándo sale y llega su vuelo. El sistema debe rastrear retrasos para comunicar con pasajeros y hacer análisis operacional.

---

## DOMINIO 8: VENTAS, RESERVAS Y PASAJES

Este es el corazón del negocio. Gestiona cómo los clientes compran pasajes.

### Entidades principales

#### Catálogos
- `reservation_status`: Estados de reserva (confirmada, cancelada)
- `sale_channel`: Canales de venta (web, aeropuerto, agencia)
- `fare_class`: Clases de tarifa (económica básica, económica plus)
- `fare`: Precios de rutas específicas
- `ticket_status`: Estados del pasaje

#### Transacciones
- `reservation`: Una reserva realizada por un cliente
- `reservation_passenger`: Pasajeros en una reserva
- `sale`: La venta del pasaje
- `ticket`: El pasaje emitido
- `ticket_segment`: Qué segmento del vuelo cubre cada pasaje
- `seat_assignment`: Asiento asignado a cada pasajero
- `baggage`: Equipaje facturado

### Relación
`reservation` → `reservation_passenger` → `person`  
`reservation` → `sale` → `ticket`  
`fare` ← `ticket` → `ticket_segment` → `flight_segment`  
`ticket_segment` → `seat_assignment` → `aircraft_seat`

### Por qué existe
Este es donde se genera el dinero. Aquí convergen personas, aeronaves, vuelos y dinero. Todo el negocio depende de este dominio.

---

## DOMINIO 9: EMBARQUE Y CHECK-IN

Gestiona el proceso de check-in y embarque de pasajeros.

### Entidades principales
- `boarding_group`: Grupos de embarque (A, B, C, etc.)
- `check_in_status`: Estados del check-in (completado, no presentado)
- `check_in`: Registro del check-in de un pasajero
- `boarding_pass`: Tarjeta de embarque emitida
- `boarding_validation`: Validación en la puerta de embarque

### Relación
`check_in` → `boarding_pass` → `boarding_validation` → `boarding_gate`  
`check_in` → `boarding_group`

### Por qué existe
Este es donde finalmente el pasajero sube al avión. Es el último paso antes de viajar y todo debe estar en orden.

---

## DOMINIO 10: PAGOS

Registra todos los pagos realizados por clientes.

### Entidades principales
- `payment_status`: Estados del pago (autorizado, capturado, rechazado)
- `payment_method`: Métodos de pago (tarjeta, PayPal, efectivo)
- `payment`: Un pago realizado
- `payment_transaction`: Transacciones en el pago (autorización, captura, reembolso)
- `refund`: Reembolsos

### Relación
`sale` → `payment` → `payment_transaction`  
`payment` ← `refund`

### Por qué existe
Sin dinero no hay negocio. Este dominio garantiza que los pagos se reciban correctamente y que los reembolsos se procesen adecuadamente.

---

## DOMINIO 11: FACTURACIÓN Y CONTABILIDAD

Genera facturas, aplica impuestos y maneja tipos de cambio.

### Entidades principales
- `tax`: Impuestos aplicables
- `exchange_rate`: Tipos de cambio entre monedas
- `invoice_status`: Estados de factura
- `invoice`: Una factura de una venta
- `invoice_line`: Líneas detalladas en una factura

### Relación
`sale` → `invoice` → `invoice_line` → `tax`  
`currency` ← `exchange_rate` → `currency`

### Por qué existe
Necesitamos responder preguntas como: ¿Cuánto ingreso tuvimos? ¿Cuántos impuestos debemos pagar? ¿Cuál fue la ganancia real? Este dominio responde esas preguntas.

---

## RESUMEN DE DOMINIOS

En total hay 11 dominios funcionales identificados:

1. Geografía y Datos de Referencia
2. Identidad de Personas
3. Seguridad y Permisos
4. Clientes y Fidelización
5. Aeropuertos
6. Aeronaves
7. Operaciones de Vuelo
8. Ventas, Reservas y Pasajes (núcleo del negocio)
9. Embarque y Check-in
10. Pagos
11. Facturación y Contabilidad

---

## CONCLUSIONES

El modelo de base de datos está bien organizado en dominios que representan diferentes aspectos del negocio de una aerolínea. Cada dominio tiene un propósito claro:

- Los dominios de geografía e identidad almacenan datos de referencia.
- El dominio de seguridad protege el acceso al sistema.
- Los dominios de clientes, aeropuertos y aeronaves almacenan activos del negocio.
- El dominio de operaciones de vuelo registra lo que ocurre operacionalmente.
- El dominio de ventas es el corazón financiero del negocio.
- Los dominios de embarque, pagos y facturación completan el flujo del cliente.

Todas estas partes trabajan juntas para permitir que una aerolínea funcione de manera integrada, desde que un cliente busca un vuelo hasta que recibe una factura por su compra.
