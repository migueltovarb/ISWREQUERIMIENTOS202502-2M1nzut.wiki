# ParkingFlow - Sistema de Gestión de Parqueaderos

## Descripción
Sistema web desarrollado en Python/Django para la gestión automatizada de parqueaderos. Permite reservas en línea y administración centralizada de múltiples ubicaciones.

## Tecnologías
- Backend: Python + Django
- Base de datos: SQLite
- Frontend: HTML5 + CSS3
- Seguridad: Autenticación Django integrada

## Funcionalidades Principales

### Para Clientes
- Registro y autenticación de usuarios
- Reserva de espacios en línea
- Gestión de vehículos personales
- Historial de reservas y pagos
- Sistema de pagos integrado con PSE

### Para Empleados
- Validación de códigos QR en entrada/salida
- Control manual de acceso vehicular
- Consulta de reservas activas
- Sistema de respaldo para fallos

### Para Administradores
- Dashboard con métricas en tiempo real
- Gestión de tarifas y precios
- Reportes de ocupación e ingresos
- Control de usuarios y roles
- Gestión multi-parqueadero

## Módulos Implementados

### Gestión de Reservas
Sistema completo de reservas con validación de disponibilidad en tiempo real, modificación y cancelación.

### Sistema de Pagos
Integración con pasarela PSE para procesamiento seguro de transacciones y generación de comprobantes.

### Control de Acceso
Generación de códigos QR únicos por reserva y validación por parte del personal operativo.

### Comunicaciones
Sistema de notificaciones automáticas por email para confirmaciones, recordatorios y comprobantes.

### Seguridad
Autenticación robusta con roles diferenciados, protección CSRF y validación de datos en todos los formularios.

## Estado Actual
El proyecto cuenta con la especificación completa de requisitos, diseño de base de datos, historias de usuario detalladas y prototipos de interfaz. Actualmente en fase de implementación de los modelos Django y vistas.

## Características Técnicas
- Arquitectura MVC con Django
- Base de datos relacional SQLite
- Interfaz responsive HTML/CSS
- Sin dependencias de JavaScript
- Configuración de seguridad Django estándar
- Soporte para múltiples parqueaderos

Desarrollado como proyecto final de grado universitario.