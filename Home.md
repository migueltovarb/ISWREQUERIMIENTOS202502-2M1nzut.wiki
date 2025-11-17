# Sistema de Gestión de Parqueaderos

## Descripción del Proyecto

Sistema web desarrollado en Python/Django para la gestión automatizada de parqueaderos. Permite a los clientes reservar espacios en línea y facilita la administración eficiente de las operaciones.

## Stack Tecnológico

- **Backend**: Python + Django
- **Base de Datos**: SQLite
- **Frontend**: HTML5 + CSS3
- **Seguridad**: Django Security
- **Autenticación**: Sistema de autenticación Django

El proyecto utiliza exclusivamente Python, Django y tecnologías web estándar (HTML/CSS).

## Objetivos del Sistema

- Automatizar el proceso de reserva y gestión de espacios
- Optimizar la atención al cliente y tiempos de respuesta
- Facilitar la gestión administrativa mediante reportes
- Garantizar una interfaz intuitiva, segura y responsive

## Roles de Usuario

### Clientes
- Registro y autenticación
- Reserva de espacios en línea
- Gestión de vehículos
- Historial de reservas
- Pagos mediante PSE

### Empleados
- Validación de códigos QR
- Control de acceso vehicular
- Registro manual de ingresos/salidas
- Consulta de reservas activas

### Administradores
- Dashboard con métricas
- Gestión de tarifas
- Reportes y estadísticas
- Gestión de usuarios y roles
- Configuración del sistema

## Módulos Principales

### Gestión de Reservas
- Sistema de reservas en tiempo real
- Calendario de disponibilidad
- Modificación y cancelación
- Validación de conflictos horarios

### Autenticación y Seguridad
- Sistema de registro y login
- Roles y permisos
- Protección CSRF
- Validación de datos
- Cifrado de contraseñas

### Sistema de Pagos
- Integración con pasarela PSE
- Generación de comprobantes
- Historial de transacciones
- Procesamiento seguro

### Control de Acceso
- Generación de códigos QR únicos
- Validación por personal
- Registro de movimientos
- Sistema de respaldo manual

### Comunicaciones
- Notificaciones automáticas por email
- Confirmaciones de reserva
- Recordatorios programados
- Comprobantes digitales

### Dashboard Administrativo
- Métricas en tiempo real
- Reportes de ocupación
- Gestión de ingresos
- Control multi-parqueadero

## Arquitectura del Proyecto

### Estructura de la Aplicación

parkingflow/
├── manage.py
├── requirements.txt
├── parkingflow/
│ ├── settings.py
│ ├── urls.py
│ └── wsgi.py
├── usuarios/
│ ├── models.py
│ ├── views.py
│ └── templates/
├── reservas/
│ ├── models.py
│ ├── views.py
│ └── templates/
├── vehiculos/
│ ├── models.py
│ ├── views.py
│ └── templates/
└── reportes/
├── models.py
├── views.py
└── templates/


### Modelos Principales

- Usuario - Gestión de usuarios y roles
- Vehiculo - Registro de vehículos de clientes
- Reserva - Control de reservas y horarios
- Parqueadero - Gestión multi-sedes
- Pago - Registro de transacciones
- Tarifa - Configuración de precios

## Características de Seguridad

### Medidas Implementadas

- Autenticación por sesiones Django
- Protección CSRF en formularios
- Validación y sanitización de datos
- Cifrado de contraseñas con PBKDF2
- Control de acceso por roles
- Protección contra inyecciones SQL

### Configuración Security Django

```python
# settings.py
SECURE_BROWSER_XSS_FILTER = True
SECURE_CONTENT_TYPE_NOSNIFF = True
X_FRAME_OPTIONS = 'DENY'
CSRF_COOKIE_SECURE = True
SESSION_COOKIE_SECURE = True

Interfaz de Usuario
Características del Frontend
Diseño 100% HTML5 y CSS3

Layout responsive para móviles

Modo claro/oscuro

Formularios accesibles

Navegación intuitiva

Feedback visual claro

Templates Structure

templates/
├── base.html
├── registration/
│   ├── login.html
│   └── register.html
├── dashboard/
│   ├── admin.html
│   ├── empleado.html
│   └── cliente.html
└── reservas/
    ├── listar.html
    ├── crear.html
    └── detalle.html

# Instalación y Configuración
## Requisitos del Sistema
Python 3.8+

Django 4.2+

Navegador web moderno

Conexión a internet (para PSE)
