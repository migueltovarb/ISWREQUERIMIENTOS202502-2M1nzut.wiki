# 3. External Interface Requirements

## Sistema de Gestión de Reservas de Parqueaderos

## 3.1 User Interfaces
El sistema contará con una **interfaz web moderna, minimalista e intuitiva**, accesible desde navegadores en computadores, tabletas o dispositivos móviles.  
La interfaz estará diseñada bajo principios de **usabilidad, accesibilidad y consistencia visual**, asegurando que cualquier usuario pueda interactuar sin dificultad.

### Características principales:
- **Diseño responsivo**, adaptable a diferentes tamaños de pantalla.  
- **Modo claro y modo oscuro**, seleccionable desde la interfaz por el usuario.  
- **Menú de navegación lateral**, con acceso a:
  - Inicio  
  - Registro de vehículos  
  - Reservas  
  - Reportes  
  - Configuración  
  - FAQ / Ayuda  
- **Botones y formularios claros**, con mensajes de validación en tiempo real.  
- **Iconografía universal** (íconos de entrada, salida, dinero, reportes, etc.).  
- **Alertas visuales y de confirmación** (éxito, error o advertencia).

### Pantallas principales:
1. **Inicio de sesión (Login):** acceso autenticado para usuarios registrados.  
2. **Panel del administrador:** configuración de usuarios, tarifas y reportes.  
3. **Panel del empleado:** registro de entradas, salidas y cobros.  
4. **Panel del cliente:** gestión de reservas, pagos y comprobantes.  
5. **Sección de ayuda (FAQ):** guía estática con instrucciones y preguntas frecuentes.

---

## 3.2 Hardware Interfaces
El sistema no requiere hardware especializado, pero podrá integrarse opcionalmente con:
- **Lector de código QR o cámara**, para validar reservas o ingresos de vehículos.  
- **Impresora térmica o estándar**, si se desea generar comprobantes físicos.

### Entradas esperadas:
- Teclado y ratón (equipos de escritorio).  
- Pantalla táctil (dispositivos móviles o tablets).  
- Escáner de código QR (opcional).

---

## 3.3 Software Interfaces
El sistema interactuará con varios componentes y servicios externos:

- **Base de datos:** MySQL o PostgreSQL, para almacenar la información del sistema.  
- **Pasarela de pagos PSE:** encargada de procesar transacciones electrónicas.  
- **Servidor de correo electrónico:** para envío automático de comprobantes.  
- **Módulo Security:** control de autenticación, roles y cifrado de contraseñas.  
- **Formato de comunicación:** **JSON (JavaScript Object Notation)** para el intercambio de datos entre cliente y servidor.

### Ejemplo de estructura JSON:
```json
{
  "placa": "ABC123",
  "tipo_vehiculo": "carro",
  "hora_entrada": "2025-10-29T07:00:00",
  "hora_salida": "2025-10-29T09:30:00",
  "total": 6000
}
```

---

## 3.4 Communications Interfaces
- **Protocolo de comunicación:** HTTP/HTTPS.  
- **Puerto estándar:** 443 (para conexión segura).  
- **Cifrado:** SSL/TLS para proteger los datos transmitidos.  
- **Servicios externos:** integración con APIs REST (por ejemplo, PSE).  
- **Sincronización:** comunicación asíncrona mediante peticiones AJAX o `fetch` con datos en JSON.  
- **Seguridad de sesión:** manejo mediante tokens o autenticación basada en **JWT (JSON Web Tokens)**.  

---

> **Resumen:**  
> El sistema está diseñado para operar completamente en entorno web, utilizando interfaces claras, seguras y compatibles con tecnologías modernas, priorizando la experiencia del usuario y la protección de los datos.
