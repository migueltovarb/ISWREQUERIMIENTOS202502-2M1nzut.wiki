# Sistema de Gestión de Reservas de Parqueadero - Wiki

**Solución web integral para la gestión automatizada de reservas de parqueaderos**

---

## Índice de Contenidos

[1. Introducción](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/1.-Introducci%C3%B3n)

[1.1 Propósito](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/1.-Introducci%C3%B3n#11-prop%C3%B3sito)

[1.2 Convenciones del Documento](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/1.-Introducci%C3%B3n#12-convenciones-del-documento)

[1.3 Audiencia Intencionada y Sugerencias de Lectura](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/1.-Introducci%C3%B3n#13-audiencia-intencionada-y-sugerencias-de-lectura)

[1.4 Alcance del Producto](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/1.-Introducci%C3%B3n#14-alcance-del-producto)

[1.5 Referencias](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/1.-Introducci%C3%B3n#15-referencias)

[2. Descripción General](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/2.-Descripci%C3%B3n-general#2-descripci%C3%B3n-general)

[2.1 Perspectiva del Producto](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/2.-Descripci%C3%B3n-general#21-perspectiva-del-producto)

[2.2 Funciones del Producto](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/2.-Descripci%C3%B3n-general#22-funciones-del-producto)

[2.3 Clases de Usuario y Características](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/2.-Descripci%C3%B3n-general#23-clases-de-usuario-y-caracter%C3%ADsticas)

[2.4 Ambiente de Operación](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/2.-Descripci%C3%B3n-general#24-ambiente-de-operaci%C3%B3n)

[2.5 Restricciones de Diseño e Implementación](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/2.-Descripci%C3%B3n-general#25-restricciones-de-dise%C3%B1o-e-implementaci%C3%B3n)

[2.6 Documentación del Usuario](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/2.-Descripci%C3%B3n-general#26-documentaci%C3%B3n-del-usuario)

[2.7 Suposiciones y Dependencias](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/2.-Descripci%C3%B3n-general#27-suposiciones-y-dependencias)

[3.1 Interfaces de Usuario](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/3.-Requisitos-de-la-interfaz-externa#31-interfaces-de-usuario)

[3.2 Interfaces de Hardware](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/3.-Requisitos-de-la-interfaz-externa#32-interfaces-de-hardware)

[3.3 Interfaces de Software](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/3.-Requisitos-de-la-interfaz-externa#33-interfaces-de-software)

[3.4 Interfaces de Comunicación](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/3.-Requisitos-de-la-interfaz-externa#34-interfaces-de-comunicaci%C3%B3n)

[4. Características del sistema](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/4.-Caracter%C3%ADsticas-del-sistema)

[Índice de Historias de Usuario - Sistema de Gestión de Parqueaderos](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/4.-Caracter%C3%ADsticas-del-sistema#%C3%ADndice-de-historias-de-usuario---sistema-de-gesti%C3%B3n-de-parqueaderos)

[Módulo de Autenticación y Gestión de Usuarios](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/4.-Caracter%C3%ADsticas-del-sistema#m%C3%B3dulo-de-autenticaci%C3%B3n-y-gesti%C3%B3n-de-usuarios)

[Sistema de Reservas](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/4.-Caracter%C3%ADsticas-del-sistema#sistema-de-reservas)

[Gestión de Acceso](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/4.-Caracter%C3%ADsticas-del-sistema#gesti%C3%B3n-de-acceso)

[Sistema de Pagos](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/4.-Caracter%C3%ADsticas-del-sistema#sistema-de-pagos)

[Comunicaciones](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/4.-Caracter%C3%ADsticas-del-sistema#comunicaciones)

[Administración](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/4.-Caracter%C3%ADsticas-del-sistema#administraci%C3%B3n)

[Interfaz de Usuario](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/4.-Caracter%C3%ADsticas-del-sistema#interfaz-de-usuario)

---

## Descripción General

El **Sistema de Gestión de Reservas de Parqueadero** es una solución web desarrollada en Python/Django que permite:

- Reservas online en tiempo real
- Control de acceso mediante códigos QR
- Procesamiento de pagos integrado con PSE
- Gestión administrativa completa
- Interfaz responsive para todos los dispositivos

---

## Stack Tecnológico

| Capa | Tecnología |
|------|------------|
| Backend | Python 3.8+, Django 4.0+ |
| Base de Datos | SQLite (Desarrollo), PostgreSQL (Producción) |
| Frontend | HTML5, CSS3, Django Templates |
| Seguridad | Django Security Framework |
| Pagos | Integración PSE |
| Hosting | Servidor compatible con WSGI |

---

## Roles del Sistema

### Clientes
- Registro y autenticación
- Reserva de espacios
- Gestión de vehículos
- Historial de reservas

### Empleados
- Validación de códigos QR
- Control de ingreso/salida
- Atención presencial

### Administradores
- Configuración del sistema
- Gestión de tarifas
- Reportes y estadísticas
- Control de usuarios

---

## Estado del Proyecto

| Componente | Estado | Versión |
|------------|--------|---------|
| Especificación | Completado | v1.0 |
| Desarrollo | En progreso | v0.8 |
| Pruebas | Pendiente | - |
| Documentación | En desarrollo | v0.9 |

---

## Soporte y Contacto

- Email del equipo: sara.delgado@campusucc.edu.co
- Tutor del proyecto: Sara Valentina Delgado Muñoz
- Fecha de entrega: 21 de noviembre 2025

---

## Métricas del Proyecto

- 85% - Especificación completada
- 60% - Desarrollo implementado  
- 0% - Pruebas realizadas
- 75% - Documentación escrita

---

**Proyecto de Trabajo Final**