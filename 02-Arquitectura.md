# Arquitectura

La arquitectura se documenta en cinco vistas. Cada una responde una pregunta distinta y ninguna sustituye a las demás.

| Vista | Pregunta que responde | Notación |
|---|---|---|
| Contexto | ¿Con quién habla el sistema y qué datos intercambia? | DFD de contexto (Yourdon-DeMarco) |
| Funcional | ¿De qué piezas se compone y qué servicios ofrece cada una? | Diagrama de componentes UML |
| Lógica | ¿Qué conceptos del negocio existen y cómo se relacionan? | Diagrama de clases de dominio |
| Desarrollo | ¿Cómo se organiza el código que implementa esos conceptos? | Diagrama de clases de implementación |
| Despliegue | ¿Dónde se ejecuta cada artefacto y cómo se conecta? | Diagrama de despliegue UML |

---

## 1. Vista de contexto

![Vista de contexto](images/01-Vista-de-contexto.png)

El sistema aparece como un único proceso rodeado de nueve entidades externas: los tres actores humanos, cinco sistemas externos y la base de datos. Cada flecha lleva **un solo dato**, así que una entidad que intercambia varios datos tiene varias flechas.

| Entidad externa | Entra al sistema | Sale del sistema |
|---|---|---|
| Cliente | Solicitud de cita · Datos del vehículo | Cotización · Estado de la orden · Factura |
| Administrador / Recepcionista | Tarifas · Inventario · Agenda | Reportes operativos · Reportes financieros |
| Mecánico / Técnico | Avance de reparación · Repuestos usados | Órdenes de trabajo asignadas |
| Proveedor de repuestos | Confirmación de compra · Factura de compra | Pedido de repuestos |
| Pasarela de pagos | Confirmación de pago | Solicitud de cobro |
| Proveedor DIAN | CUFE · Acuse de validación | Factura electrónica para validación |
| Proveedor de mensajería | **Aprobación del cliente (webhook)** | Cotización · Notificaciones al cliente |
| Equipos de diagnóstico (OBD-II) | Códigos de falla · Lecturas | Orden de escaneo |
| Base de datos MongoDB Atlas | Documentos consultados | Documentos a persistir |

> El flujo entrante desde el proveedor de mensajería es el que obliga a exponer un endpoint público. Sin él, el taller volvería a depender de llamadas telefónicas para cerrar la aprobación.

---

## 2. Vista funcional

![Vista funcional](images/02-Vista-funcional.png)

Componentes conectados por interfaces: cada componente **ofrece** interfaces (bola) y quien las necesita se conecta con una dependencia `«use»`. Cada `«use»` corresponde a una dependencia real del código, la que cada clase recibe por constructor.

**Entrada.** El `Cliente web (frontend React / Postman)` usa la interfaz `API REST /api/v1/**` que ofrece el componente `API REST (api.controlador)`.

**Negocio.** La API usa las interfaces de nueve componentes:

| Componente | Interfaces ofrecidas |
|---|---|
| Autenticación | `AutenticacionService`, `DirectorioUsuarios` |
| Clientes y Vehículos | `ClienteService`, `VehiculoService` |
| Gestión de Citas | `CitaService` |
| Gestión de Órdenes de Trabajo | `OrdenTrabajoService` |
| Diagnóstico | `DiagnosticoService` |
| Inventario y Compras | `InventarioService` |
| Facturación y Pagos | `FacturacionService` |
| Personal (mecánicos) | `PersonalService` |
| Motor de Eventos y Automatización (M1 a M4) | `PublicadorEventos` |

**Salida.** `Persistencia MongoDB` ofrece los doce repositorios y `GeneradorConsecutivos`, y usa el `MongoDB Driver` de MongoDB Atlas. Las integraciones ofrecen `NotificadorCliente` (WhatsApp), `FacturacionElectronica` (DIAN), `EscanerDiagnostico` (OBD-II) y `PasarelaPagos`; `Seguridad JWT` ofrece `EmisorTokens` y `CodificadorClaves`.

---

## 3. Vista lógica

![Vista lógica](images/03-Vista-logica.png)

Las 42 clases y enumeraciones del paquete `dominio.modelo`, con sus atributos y métodos tal como están en el código y sin una sola referencia a tecnología. El detalle de invariantes y reglas está en [Modelo de Dominio](03-Modelo-de-Dominio).

Dos jerarquías de herencia sostienen el modelo:

- `Persona` → `Cliente` y `Empleado`, y `Empleado` → `Mecanico` y `Recepcionista`
- `Vehiculo` → `Automovil` y `Motocicleta`

`OrdenTrabajo` es el agregado central: tiene la cotización, los diagnósticos, las líneas de servicio y de repuesto, el historial de estados y las anotaciones, y es la única entidad que cambia de estado (`EstadoOrden`). Las asociaciones llevan nombre de rol y multiplicidad; las dependencias punteadas apuntan a las enumeraciones que usa cada clase.

---

## 4. Vista de desarrollo

![Vista de desarrollo](images/04-Vista-de-desarrollo.png)

Las 174 clases e interfaces del backend, organizadas en **arquitectura hexagonal por capas**, una franja por paquete:

| Capa | Paquete |
|---|---|
| Adaptadores de entrada REST | `api.controlador`, `api.mapeador`, `api` |
| Servicios de aplicación | `aplicacion.servicio` |
| Manejadores de eventos | `aplicacion.manejador` |
| Puertos de salida | `dominio.puerto` |
| Adaptadores de salida MongoDB | `infraestructura.persistencia` (adaptadores, repositorios de Spring Data y documentos) |
| Adaptadores de salida de integración | `infraestructura.integracion` |
| Seguridad | `infraestructura.seguridad` |
| Configuración y arranque | `infraestructura.configuracion`, `TallerApplication` |
| Dominio | `dominio.modelo`, `dominio.evento`, `dominio.excepcion` (solo nombres) |

La regla que gobierna todo: **las flechas de dependencia nunca salen del dominio hacia afuera**. Los servicios dependen de los puertos (`«use»`), y los adaptadores los implementan (realización). Cambiar de base de datos no toca ningún servicio.

---

## 5. Vista de despliegue

![Vista de despliegue](images/05-Vista-de-despliegue.png)

| Nodo | Estereotipo | Qué aloja |
|---|---|---|
| PC / smartphone del usuario | «device» | Navegador web con el frontend React (SPA) |
| Vercel | «device» | `dist/` del frontend (CDN) |
| PC del equipo de desarrollo | «device» | Postman con la colección de la API |
| Render (plan free, Oregon) | «device» | Contenedor Docker → JVM Java 21 → `app.jar`, `application.yml` y `/actuator/health` |
| MongoDB Atlas (AWS us-east-1) | «device» | Clúster MongoDB con la base `taller` (14 colecciones) |
| Servicios externos | «device» | Mensajería WhatsApp, facturación DIAN, pasarela de pagos y gateway del escáner OBD-II |

| Conexión | Protocolo |
|---|---|
| Navegador → Vercel | HTTPS 443 (descarga de la SPA) |
| Navegador y Postman → backend | HTTPS/REST (JSON) 443, `/api/v1/**` |
| Backend → MongoDB Atlas | MongoDB Wire sobre TLS, 27017 (`MONGODB_URI`) |
| Backend ↔ servicios externos | HTTPS de salida y webhook entrante `/api/v1/webhooks/whatsapp` |

Las notas del diagrama resumen la configuración real: `render.yaml`, `application.yml` y `vercel.json`. Sigue siendo un solo artefacto ejecutable del backend. Ver [ADR-005](09-Decisiones-de-Arquitectura#adr-005--despliegue-de-un-solo-artefacto).

---

## Nota sobre las imágenes

Los diagramas se modelaron en Visual Paradigm 17.3 y los archivos `.vpp` fuente son la versión autoritativa. Las imágenes llevan la marca de agua de la edición de evaluación de la herramienta.

## Archivos fuente de los diagramas

Los cinco proyectos de Visual Paradigm están en la carpeta `diagramas/` de la wiki. Para editarlos, descargue el archivo y ábralo con **Visual Paradigm 17.3 o posterior** (*Project → Open*).

| # | Vista | Tipo de diagrama | Proyecto | Imagen |
|---|---|---|---|---|
| 1 | Vista de contexto | Diagrama de flujo de datos (Yourdon/DeMarco) | [`01-Vista-de-contexto.vpp`](https://raw.githubusercontent.com/wiki/camilin0811/TALLER-AUTOMOTRIZ/diagramas/01-Vista-de-contexto.vpp) | [imagen](images/01-Vista-de-contexto.png) |
| 2 | Vista funcional | Diagrama de componentes | [`02-Vista-funcional.vpp`](https://raw.githubusercontent.com/wiki/camilin0811/TALLER-AUTOMOTRIZ/diagramas/02-Vista-funcional.vpp) | [imagen](images/02-Vista-funcional.png) |
| 3 | Vista lógica | Diagrama de clases del dominio | [`03-Vista-logica.vpp`](https://raw.githubusercontent.com/wiki/camilin0811/TALLER-AUTOMOTRIZ/diagramas/03-Vista-logica.vpp) | [imagen](images/03-Vista-logica.png) |
| 4 | Vista de desarrollo | Diagrama de clases por capas | [`04-Vista-de-desarrollo.vpp`](https://raw.githubusercontent.com/wiki/camilin0811/TALLER-AUTOMOTRIZ/diagramas/04-Vista-de-desarrollo.vpp) | [imagen](images/04-Vista-de-desarrollo.png) |
| 5 | Vista de despliegue | Diagrama de despliegue | [`05-Vista-de-despliegue.vpp`](https://raw.githubusercontent.com/wiki/camilin0811/TALLER-AUTOMOTRIZ/diagramas/05-Vista-de-despliegue.vpp) | [imagen](images/05-Vista-de-despliegue.png) |

> Si un diagrama cambia, se actualizan juntos el `.vpp` y su imagen: la imagen es una exportación del proyecto, no al revés.
