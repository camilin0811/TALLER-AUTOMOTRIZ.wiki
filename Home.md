# Sistema de Gestión del Taller Automotriz Automatizado

Sistema de gestión y automatización para un taller de **automóviles y motocicletas**. Cubre el ciclo completo de atención: desde que el cliente pide una cita hasta que recibe su factura electrónica validada por la DIAN, con los pasos intermedios automatizados mediante eventos de dominio.

> **Estado del proyecto:** diseño cerrado · implementación del backend en curso
> **Autor:** Andrés Camilo Muñoz Bolaños
> **Repositorio:** [camilin0811/TALLER-AUTOMOTRIZ](https://github.com/camilin0811/TALLER-AUTOMOTRIZ)

---

## El problema

Un taller que opera con planillas y llamadas pierde dinero en tres puntos concretos:

| Punto de fuga | Qué ocurre hoy | Qué hace el sistema |
|---|---|---|
| **Aprobación de cotizaciones** | El asesor llama al cliente varias veces; el vehículo espera en bahía sin avanzar | La cotización se envía por WhatsApp y la respuesta del cliente entra al sistema como webhook |
| **Control de repuestos** | El stock se descubre agotado cuando el mecánico lo necesita | El consumo descuenta inventario y dispara reposición al llegar al mínimo |
| **Facturación** | Se factura en lote al final del día, con errores de transcripción | El cierre de la orden emite la factura y la envía a validación DIAN |

## Cómo está organizada esta wiki

### Diseño

| Página | Contenido |
|---|---|
| [Visión y Alcance](01-Vision-y-Alcance) | Problema, objetivos medibles, alcance y lo que queda explícitamente fuera |
| [Arquitectura](02-Arquitectura) | Las cinco vistas: contexto, funcional, lógica, desarrollo y despliegue |
| [Modelo de Dominio](03-Modelo-de-Dominio) | Las 20 entidades, sus invariantes y el ciclo de vida de la orden de trabajo |
| [Motores de Automatización](04-Motores-de-Automatizacion) | Los cuatro manejadores de eventos y el contrato de cada evento |

### Producto

| Página | Contenido |
|---|---|
| [Historias de Usuario](05-Historias-de-Usuario) | Épicas e historias con criterios de aceptación verificables |
| [Mockups](06-Mockups) | Wireframes de las pantallas principales |

### Construcción

| Página | Contenido |
|---|---|
| [API REST](07-API-REST) | Recursos, verbos, códigos de estado y contratos JSON |
| [Modelo de Datos MongoDB](08-Modelo-de-Datos-MongoDB) | Colecciones, documentos, índices y decisiones de modelado documental |
| [Decisiones de Arquitectura](09-Decisiones-de-Arquitectura) | Registro de decisiones (ADR) con contexto y consecuencias |
| [Estándares de Desarrollo](10-Estandares-de-Desarrollo) | Convenciones de código, ramas y commits |
| [Estrategia de Pruebas](11-Estrategia-de-Pruebas) | Pirámide de pruebas y criterios de cobertura |
| [Glosario](12-Glosario) | Términos del dominio automotriz y del negocio |

---

## Decisiones de un vistazo

| Dimensión | Decisión |
|---|---|
| Backend | Java 21 · Spring Boot · arquitectura hexagonal |
| Persistencia | MongoDB Atlas (servicio administrado) |
| Alcance operativo | Un solo taller, sin sucursales |
| País | Colombia · facturación electrónica DIAN con proveedor tecnológico autorizado |
| Integración con el cliente | WhatsApp bidireccional (envío y recepción de webhooks) |
| Diagnóstico | Escáner OBD-II conectado por un gateway IoT local |

El razonamiento detrás de cada una está en [Decisiones de Arquitectura](09-Decisiones-de-Arquitectura).
