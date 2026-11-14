# Motores de Automatización

El sistema automatiza cuatro flujos. Los cuatro se acoplan **por eventos de dominio**, nunca por llamada directa entre servicios de negocio.

## 1. Por qué eventos y no llamadas directas

Si `OrdenTrabajoService` llamara a `NotificacionService`, a `InventarioService` y a `FacturacionService`, cerrar una orden implicaría conocer a tres colaboradores. Añadir una quinta consecuencia obligaría a tocar el servicio de órdenes otra vez.

Con eventos, `OrdenTrabajoService` solo declara **qué pasó**. Quién reacciona es problema de otros.

```mermaid
flowchart LR
    OT["OrdenTrabajoService"] -->|publica| PE["PublicadorEventos"]
    PE --> M1["ManejadorEstadoOrden"]
    PE --> M2["ManejadorNotificaciones"]
    PE --> M3["ManejadorInventario"]
    PE --> M4["ManejadorFacturacion"]
    M2 --> WA["WhatsAppGateway"]
    M3 --> RR["RepuestoRepository"]
    M4 --> DI["DianFacturacionClient"]
```

## 2. Catálogo de eventos

Todo evento hereda de `EventoDominio` y lleva `id`, `tipo`, `fechaHora` y una carga útil inmutable.

| Evento | Lo emite | Carga útil |
|---|---|---|
| `OrdenCreada` | OrdenTrabajoService | `idOrden`, `placa`, `idCliente` |
| `DiagnosticoRegistrado` | DiagnosticoService | `idOrden`, `codigosFalla[]` |
| `CotizacionEmitida` | OrdenTrabajoService | `idOrden`, `idCotizacion`, `total` |
| `CotizacionAprobada` | OrdenTrabajoService | `idOrden`, `canal`, `fechaRespuesta` |
| `CotizacionRechazada` | OrdenTrabajoService | `idOrden`, `motivo` |
| `RepuestoConsumido` | OrdenTrabajoService | `idOrden`, `codigoRepuesto`, `cantidad` |
| `StockBajoDetectado` | InventarioService | `codigoRepuesto`, `stockActual`, `stockMinimo` |
| `OrdenCerrada` | OrdenTrabajoService | `idOrden`, `total`, `idCliente` |
| `FacturaValidada` | FacturacionService | `idFactura`, `cufe` |
| `VehiculoEntregado` | OrdenTrabajoService | `idOrden`, `placa`, `kilometraje` |

## 3. M1 · Manejador de estado de la orden

**Qué hace.** Es el guardián de la máquina de estados descrita en [Modelo de Dominio](03-Modelo-de-Dominio#ciclo-de-vida-de-la-orden-de-trabajo). Valida que la transición solicitada sea legal, la aplica y emite el evento correspondiente.

**Por qué existe.** Centraliza la regla. Sin él, cada controlador podría escribir `orden.setEstado(...)` y la máquina de estados sería una convención en vez de una garantía.

| Entrada | Salida |
|---|---|
| Solicitud de transición | Evento de dominio, o `TransicionInvalidaException` |

## 4. M2 · Manejador de notificaciones

**Qué hace.** Traduce eventos en mensajes al cliente y los entrega por el canal adecuado.

| Evento que escucha | Mensaje | Canal |
|---|---|---|
| `CotizacionEmitida` | Detalle de la cotización y petición de aprobación | WhatsApp |
| `CotizacionAprobada` | Confirmación de inicio de trabajo | WhatsApp |
| `OrdenCerrada` | Vehículo listo para recoger | WhatsApp + SMS |
| `FacturaValidada` | Factura con CUFE adjunta | Email |

**El camino de vuelta.** Es lo que distingue a este manejador. El cliente responde `APRUEBO` por WhatsApp, el proveedor de mensajería envía un webhook a `WhatsAppGateway.recibirWebhook()`, y eso se traduce en una transición `clienteAprueba()` sobre la orden.

```mermaid
sequenceDiagram
    participant C as Cliente
    participant W as Proveedor WhatsApp
    participant G as WhatsAppGateway
    participant O as OrdenTrabajoService
    participant P as PublicadorEventos

    O->>P: CotizacionEmitida
    P->>G: enviarMensaje(cotización)
    G->>W: POST /messages
    W->>C: "Su cotización es $480.000. Responda APRUEBO"
    C->>W: "APRUEBO"
    W->>G: POST /webhook (respuesta)
    G->>O: clienteAprueba(idOrden)
    O->>P: CotizacionAprobada
```

**Reintentos.** Si el proveedor de mensajería falla, el envío se reintenta tres veces con espera creciente. Agotados los reintentos, la orden queda marcada para seguimiento manual del recepcionista.

## 5. M3 · Manejador de inventario

**Qué hace.** Mantiene el stock coherente y dispara la reposición.

| Evento que escucha | Reacción |
|---|---|
| `RepuestoConsumido` | Descuenta `stock`, crea `MovimientoInventario` de tipo `SALIDA` |
| `StockBajoDetectado` | Genera `OrdenCompra` en borrador para el proveedor habitual |

**Regla de borde.** Si el consumo dejaría el stock negativo, el manejador rechaza la operación y provoca la transición de la orden a `EN_ESPERA_REPUESTO`. El mecánico ve el bloqueo en su tablet en el momento, no al final del día.

## 6. M4 · Manejador de facturación y mantenimiento

**Qué hace.** Dos responsabilidades relacionadas con el cierre del ciclo.

| Evento que escucha | Reacción |
|---|---|
| `OrdenCerrada` | Construye la `Factura`, la envía al proveedor DIAN y espera el CUFE |
| `VehiculoEntregado` | Programa el siguiente `MantenimientoPreventivo` según kilometraje y tipo de vehículo |

**Cálculo del mantenimiento preventivo.**

| Tipo de vehículo | Intervalo |
|---|---|
| Automóvil | Cada 5 000 km o 6 meses, lo que ocurra primero |
| Motocicleta | Cada 3 000 km o 4 meses, lo que ocurra primero |

Al cumplirse el umbral, el manejador emite una notificación al cliente. Ese aviso es el que alimenta el objetivo O5 de [Visión y Alcance](01-Vision-y-Alcance#2-objetivos).

## 7. Garantías de entrega

| Propiedad | Decisión |
|---|---|
| Orden de procesamiento | Los eventos de una misma orden se procesan en secuencia |
| Idempotencia | Cada manejador debe tolerar recibir el mismo evento dos veces |
| Fallo de un manejador | No bloquea a los demás; se registra y se reintenta |
| Persistencia | Los eventos se guardan antes de despacharse, para poder reprocesar |
