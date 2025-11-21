# Sistema de Gestión de Reservas de Parqueadero - Wiki

**Solución web integral para la gestión automatizada de reservas de parqueaderos**

---

## Índice de Contenidos

[1. Introducción](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/1.-Introducci%C3%B3n)

[Sistema de Gestión de Reservas de Parqueadero](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/1.-Introducci%C3%B3n#sistema-de-gesti%C3%B3n-de-reservas-de-parqueadero)

[1. Introducción](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/1.-Introducci%C3%B3n#1-introducci%C3%B3n)

[1.1 Propósito](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/1.-Introducci%C3%B3n#11-prop%C3%B3sito)

[1.2 Convenciones del Documento](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/1.-Introducci%C3%B3n#12-convenciones-del-documento)

[1.3 Audiencia Intencionada y Sugerencias de Lectura](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/1.-Introducci%C3%B3n#13-audiencia-intencionada-y-sugerencias-de-lectura)

[1.4 Alcance del Producto](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/1.-Introducci%C3%B3n#14-alcance-del-producto)

[1.5 Referencias](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-2M1nzut/wiki/1.-Introducci%C3%B3n#15-referencias)

### Desarrollo
5. [Arquitectura del Sistema](Arquitectura.md)
6. [API y Endpoints](API.md)
7. [Base de Datos](Base-Datos.md)
8. [Configuración](Configuracion.md)

### Roles de Usuario
9. [Para Clientes](Clientes.md)
10. [Para Empleados](Empleados.md)
11. [Para Administradores](Administradores.md)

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