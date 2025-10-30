# 2. Overall Description

## Sistema de Gestión de Reservas de Parqueaderos

## 2.1 Product Perspective
El **Sistema de Gestión de Reservas de Parqueaderos** es un producto nuevo, diseñado para reemplazar los procesos manuales de control de ingreso, salida y cobro de vehículos.  
Opera bajo una **arquitectura cliente-servidor** y se implementará como una aplicación web accesible desde cualquier navegador moderno.

**Integraciones externas:**
- Pasarela de pago **PSE** para la gestión de transacciones seguras.
- Servicio de correo electrónico para el envío de comprobantes digitales.

**Relación general de componentes:**
Usuario → Interfaz web → Servidor (Python + Security + JSON) → Base de datos / PSE / Correo.

---

## 2.2 Product Functions
El sistema ofrece las siguientes funcionalidades principales:
1. Gestión de usuarios y roles (administrador, empleado y cliente).
2. Registro de ingreso y salida de vehículos.
3. Validación mediante código QR al momento del ingreso.
4. Reservas en línea a través de la interfaz web.
5. Control de espacios disponibles en tiempo real.
6. Cálculo automático de tarifas según tipo de vehículo.
7. Emisión de comprobantes digitales.
8. Generación de reportes diarios, semanales y mensuales.
9. Sección de ayuda (FAQ) con orientación al usuario.
10. Modo **claro/oscuro** seleccionable desde la interfaz.

---

## 2.3 User Classes and Characteristics
| **Tipo de Usuario** | **Descripción** | **Características Principales** |
|----------------------|-----------------|--------------------------------|
| **Administrador** | Controla toda la operación del sistema. | Nivel técnico medio. Configura tarifas, usuarios y genera reportes. |
| **Empleado** | Registra entradas, salidas y pagos. | Nivel técnico básico. Acceso limitado a los módulos operativos. |
| **Cliente** | Persona que utiliza el parqueadero. Puede reservar y pagar en línea. | Nivel técnico básico. Accede desde cualquier navegador web. |

---

## 2.4 Operating Environment
- **Plataforma:** Aplicación web con arquitectura cliente-servidor.  
- **Lenguaje principal:** **Python**, por su estabilidad y flexibilidad.  
- **Seguridad:** Módulo **Security** para autenticación, encriptación y control de acceso.  
- **Intercambio de datos:** **JSON** como formato estándar entre cliente y servidor.  
- **Sistema operativo del servidor:** Linux o Windows Server.  
- **Navegadores compatibles:** Chrome, Edge, Firefox y Safari.  
- **Base de datos:** MySQL o PostgreSQL.  
- **Framework web recomendado:** Django o Flask.  
- **Conectividad:** Requiere conexión a Internet estable (mínimo 5 Mbps).  
- **Requisitos del servidor:**  
  - CPU: 4 núcleos  
  - RAM: 8 GB  
  - Almacenamiento: 100 GB  

---

## 2.5 Design and Implementation Constraints
- El sistema se desarrollará en **Python**, utilizando **Security** para autenticación y **JSON** para el intercambio de información.  
- Cumplirá con las prácticas de seguridad **OWASP**.  
- Se integrará exclusivamente con la pasarela de pagos **PSE**.  
- Los reportes se exportarán en **PDF** y **Excel**.  
- Tiempo máximo de respuesta: **2 segundos por operación**.  
- Todo el código deberá estar **documentado y versionado** en plataformas como GitHub.  
- Compatibilidad total con navegadores modernos.  
- Interfaz adaptable con **modo claro y modo oscuro**.  
- Sin integración con sistemas de soporte tipo chat.  
- Desarrollo basado únicamente en herramientas **open source**.

---

## 2.6 User Documentation
El sistema incluirá los siguientes documentos:
- **Manual del administrador:** explica la gestión de usuarios, tarifas y reportes.
- **Guía rápida del empleado:** describe el proceso de registro de vehículos y cobros.
- **FAQ en línea:** proporciona respuestas e instrucciones básicas sobre el uso del sistema.

---

## 2.7 Assumptions and Dependencies
- Se asume que el parqueadero cuenta con una conexión estable a Internet.  
- Los usuarios poseen conocimientos básicos del uso de navegadores web.  
- El sistema depende del correcto funcionamiento de los servicios **PSE** y de correo electrónico.  
- En caso de fallas técnicas, se permitirá realizar registros de ingreso y salida de forma manual.  
