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

El sistema aparece como un único proceso rodeado de ocho entidades externas. Lo relevante de esta vista son los **flujos bidireccionales**: el sistema no solo envía información, también la recibe.

| Entidad externa | Entra al sistema | Sale del sistema |
|---|---|---|
| Cliente | Solicitud de cita y datos del vehículo | Cotización, estado de la orden y factura |
| Administrador / Recepcionista | Tarifas, inventario y agenda | Reportes operativos y financieros |
| Mecánico / Técnico | Avance de reparación y repuestos usados | Órdenes de trabajo asignadas |
| Proveedor de repuestos | Confirmación y factura de compra | Pedido de repuestos |
| Pasarela de pagos | Confirmación de pago | Solicitud de cobro |
| Proveedor DIAN | CUFE y acuse de validación | Factura electrónica para validación |
| Proveedor de mensajería | **Aprobación del cliente (webhook)** | Cotización y notificaciones al cliente |
| Escáner OBD-II | Códigos de falla y lecturas | Orden de escaneo |

> El flujo entrante desde el proveedor de mensajería es el que obliga a exponer un endpoint público. Sin él, el taller volvería a depender de llamadas telefónicas para cerrar la aprobación.

---

## 2. Vista funcional

![Vista funcional](images/02-Vista-funcional.png)

Trece componentes organizados en tres franjas.

**Clientes.** `Portal Web Cliente`, `App Móvil Técnico` y `Panel Administrativo` consumen el sistema a través de un único punto de entrada.

**Entrada.** `API Gateway / Autenticación` concentra el acceso. Expone un puerto de servicio para los tres clientes y un puerto de administración con la interfaz `monitorear operación`, que el administrador consume directamente.

**Negocio.** Cinco componentes, cada uno publicando una interfaz:

| Componente | Interfaz ofrecida |
|---|---|
| Gestión de Citas | `agendar cita` |
| Gestión de Órdenes de Trabajo | `gestionar orden` |
| Inventario de Repuestos | `consultar repuesto` |
| Diagnóstico Automatizado | `ejecutar diagnóstico` |
| Facturación y Pagos | `emitir factura` |

**Integración y automatización.** Cuatro componentes en la franja inferior:

| Componente | Interfaz ofrecida |
|---|---|
| Notificaciones (Email / SMS / WhatsApp) | `notificar cliente` |
| Motor de Eventos y Automatización | `publicar evento` |
| Integración Escáner OBD-II / IoT | `leer escáner` |
| Facturación Electrónica DIAN | `validar factura` |

El acoplamiento entre la franja de negocio y la de integración ocurre **solo a través del Motor de Eventos**. Ningún componente de negocio conoce al notificador ni al cliente DIAN.

---

## 3. Vista lógica

![Vista lógica](images/03-Vista-logica.png)

Veinte clases de dominio, sin una sola referencia a tecnología. El detalle de atributos, invariantes y reglas está en [Modelo de Dominio](03-Modelo-de-Dominio).

Dos jerarquías de herencia sostienen el modelo:

- `Persona` → `Cliente` y `Empleado`, y `Empleado` → `Mecanico` y `Recepcionista`
- `Vehiculo` → `Automovil` y `Motocicleta`

La segunda es la que permite atender las dos líneas de negocio con un solo modelo: lo común (placa, marca, kilometraje, cilindrada) vive en `Vehiculo`, y cada subtipo añade lo suyo.

`OrdenTrabajo` es el agregado central: concentra once relaciones y es la única entidad que cambia de estado.

---

## 4. Vista de desarrollo

![Vista de desarrollo](images/04-Vista-de-desarrollo.png)

Veintinueve clases de implementación. La organización sigue **arquitectura hexagonal**, aunque el diagrama se presenta plano para respetar la notación pedida.

```
Controllers  →  Services  →  Puertos «interface»  ←  Adaptadores
(HTTP)          (casos de     (contratos del          (MongoDB,
                 uso)          dominio)                integraciones)
```

La regla que gobierna todo: **las flechas de dependencia nunca salen del dominio hacia afuera**. `CitaService` depende de `CitaRepository`, que es una interfaz; `CitaRepositoryMongo` la implementa. Cambiar de base de datos no toca ningún servicio.

| Grupo | Clases |
|---|---|
| Arranque | `TallerApplication` |
| Controladores | `AuthController`, `CitaController`, `OrdenTrabajoController`, `FacturaController` |
| Servicios | `AuthService`, `CitaService`, `OrdenTrabajoService`, `FacturacionService`, `DiagnosticoService`, `InventarioService` |
| Puertos | `CitaRepository`, `OrdenTrabajoRepository`, `FacturaRepository`, `RepuestoRepository` |
| Adaptadores de persistencia | `CitaRepositoryMongo`, `OrdenTrabajoRepositoryMongo`, `FacturaRepositoryMongo`, `RepuestoRepositoryMongo` |
| Adaptadores de integración | `WhatsAppGateway`, `DianFacturacionClient`, `PasarelaPagoClient`, `ObdScannerAdapter` |
| Automatización | `PublicadorEventos`, `ManejadorEventos` (abstracta) y sus cuatro subclases |

---

## 5. Vista de despliegue

![Vista de despliegue](images/05-Vista-de-despliegue.png)

| Nodo | Estereotipo | Qué aloja |
|---|---|---|
| PC / Smartphone Cliente | «device» | Navegador web con el portal |
| Tablet del Técnico | «device» | Android con `AppTecnico.apk` |
| Servidor de Aplicaciones (Linux) | «device» | JVM con `taller-backend.jar` |
| MongoDB Atlas | servicio administrado | Motor MongoDB con las colecciones |
| Servicios Externos (Nube) | «device» | APIs de pagos, mensajería y DIAN |
| Gateway IoT del Taller | «device» | `obd-agent` en Python |
| Escáner OBD-II | «device» | Firmware ELM327 |

| Conexión | Protocolo |
|---|---|
| Clientes → Servidor de aplicaciones | HTTPS 443 |
| Servidor → MongoDB Atlas | MongoDB sobre TLS, 27017 |
| Servidor ↔ Servicios externos | HTTPS 443 (salida y webhook entrante) |
| Gateway IoT → Servidor | MQTT 8883 |
| Gateway IoT ↔ Escáner | Bluetooth |

El despliegue es deliberadamente simple: un solo artefacto ejecutable. Para 40 órdenes diarias, introducir contenedores, proxys inversos o balanceadores sería infraestructura sin justificación. Ver [ADR-005](09-Decisiones-de-Arquitectura#adr-005--despliegue-de-un-solo-artefacto).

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
