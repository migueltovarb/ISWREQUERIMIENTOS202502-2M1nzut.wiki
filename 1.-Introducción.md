# 1. Introduction

## Sistema de Gestión de Reservas de Parqueaderos

## 1.1 Purpose
El presente documento especifica los requerimientos funcionales y no funcionales del **Sistema de Gestión de Reservas de Parqueaderos**, una aplicación web desarrollada en **Python** que permitirá automatizar el registro de ingreso y salida de vehículos, la reserva de espacios, la generación de cobros automáticos y la emisión de comprobantes digitales.

El objetivo principal es optimizar el control operativo del parqueadero, garantizando precisión, eficiencia y seguridad en los procesos de atención al cliente.  
Este documento servirá como guía para el equipo de desarrollo, pruebas y administración del proyecto.

---

## 1.2 Document Conventions
- Cada requerimiento se identifica con un código único (por ejemplo, `REQ-1`, `REQ-2`).
- Los requerimientos se clasifican según prioridad:
  - **Alta (A):** indispensables para el funcionamiento.
  - **Media (M):** importantes, pero no críticas.
  - **Baja (B):** opcionales o de mejora.
- Los requerimientos funcionales se encuentran en la **Sección 4**, y los no funcionales en la **Sección 5**.
- El documento sigue la estructura propuesta por **IEEE 830-1998 (Karl Wiegers Template)**.

---

## 1.3 Intended Audience and Reading Suggestions
Este documento está destinado a:
- **Clientes o propietarios del parqueadero**, que validarán las funcionalidades.
- **Equipo de desarrollo**, responsable de implementar el sistema.
- **Equipo de pruebas**, que verificará el cumplimiento de los requerimientos.
- **Gestores de proyecto**, que harán seguimiento al avance del desarrollo.

Se recomienda leer la **Sección 2 (Overall Description)** para obtener una visión global del sistema, y luego las secciones **4 y 5** para conocer el detalle técnico de los requerimientos.

---

## 1.4 Product Scope
El **Sistema de Gestión de Reservas de Parqueaderos** permitirá:
- Registrar el ingreso y salida de vehículos.
- Controlar la disponibilidad de espacios en tiempo real.
- Calcular y cobrar automáticamente las tarifas según el tiempo de permanencia.
- Emitir comprobantes digitales.
- Permitir reservas en línea mediante una interfaz web.

**Objetivos principales:**
- Reducir errores humanos en el control manual.
- Mejorar la rapidez en atención al cliente.
- Facilitar la gestión administrativa mediante reportes automáticos.
- Garantizar una interfaz intuitiva, segura y moderna.

---

## 1.5 References
- IEEE 830-1998 – *Recommended Practice for Software Requirements Specifications* – Karl Wiegers.
- Entrevista de levantamiento de requerimientos (Sara, 2025).
- Documento de requerimientos funcionales base (2025).
- Plantilla `Template.SRS.pdf` proporcionada como modelo.
