# Modelo de Dominio

Veinte entidades agrupadas en cinco áreas. El diagrama completo está en [Arquitectura](02-Arquitectura#3-vista-lógica).

## 1. Personas

```
Persona {abstract}
├── Cliente
└── Empleado {abstract}
    ├── Mecanico
    └── Recepcionista
```

| Entidad | Atributos propios | Notas |
|---|---|---|
| `Persona` | `id`, `nombre`, `documento`, `telefono`, `email` | Abstracta. `documento` es único en el sistema |
| `Cliente` | `direccion`, `fechaRegistro` | |
| `Empleado` | `codigo`, `cargo`, `salario`, `fechaIngreso` | Abstracta |
| `Mecanico` | `especialidad`, `disponible` | |
| `Recepcionista` | `turno` | |

> **Decisión consciente.** `Mecanico` y `Recepcionista` se modelan como subclases y no como roles asignables. Es una simplificación válida para un taller con plantilla estable, pero rígida: si un empleado cumpliera ambas funciones habría que migrar a un modelo de roles. Queda registrado como deuda de diseño.

## 2. Vehículos

```
Vehiculo {abstract}
├── Automovil
└── Motocicleta
```

| Entidad | Atributos propios |
|---|---|
| `Vehiculo` | `placa`, `marca`, `linea`, `anio`, `kilometraje`, `vin`, `cilindrada` |
| `Automovil` | `numeroPuertas`, `tipoCombustible`, `numeroPasajeros`, `tipoTransmision` |
| `Motocicleta` | `tipoMotor`, `numeroTiempos`, `categoria`, `llevaParrilla` |

**Invariantes**

- `placa` es única y obligatoria; es la clave natural del vehículo.
- `kilometraje` nunca decrece. Un registro con kilometraje menor al último conocido se rechaza.
- `cilindrada` vive en la superclase porque aplica a ambos subtipos.

## 3. Proceso de atención

| Entidad | Atributos | Responsabilidad |
|---|---|---|
| `Cita` | `fecha`, `hora`, `estado`, `canal` | Reserva de cupo en la agenda |
| `Cotizacion` | `numero`, `fecha`, `total`, `estado`, `canalAprobacion` | Presupuesto enviado al cliente |
| `OrdenTrabajo` | `numero`, `fechaIngreso`, `fechaEntrega`, `estado`, `total` | Agregado central del sistema |
| `Diagnostico` | `fecha`, `codigosFalla`, `lecturasSensores`, `observaciones` | Resultado del escaneo OBD-II |
| `Servicio` | `codigo`, `descripcion`, `precio`, `horasEstimadas` | Ítem del catálogo de mano de obra |

### Ciclo de vida de la orden de trabajo

Es la única máquina de estados del sistema y la fuente de todos los eventos de dominio.

```mermaid
stateDiagram-v2
    [*] --> RECIBIDA
    RECIBIDA --> EN_DIAGNOSTICO : iniciarDiagnostico()
    EN_DIAGNOSTICO --> COTIZADA : emitirCotizacion()
    COTIZADA --> APROBADA : clienteAprueba()
    COTIZADA --> RECHAZADA : clienteRechaza()
    APROBADA --> EN_REPARACION : asignarMecanico()
    EN_REPARACION --> EN_ESPERA_REPUESTO : faltaRepuesto()
    EN_ESPERA_REPUESTO --> EN_REPARACION : repuestoDisponible()
    EN_REPARACION --> CERRADA : finalizarTrabajo()
    CERRADA --> FACTURADA : emitirFactura()
    FACTURADA --> ENTREGADA : entregarVehiculo()
    RECHAZADA --> ENTREGADA : entregarVehiculo()
    ENTREGADA --> [*]
```

**Invariantes de la orden**

- Solo se avanza por las transiciones declaradas. Cualquier otro salto lanza `TransicionInvalidaException`.
- `total` se recalcula al entrar a `COTIZADA` y al salir de `EN_REPARACION`; nunca se escribe a mano.
- No se puede pasar a `CERRADA` con repuestos consumidos sin registrar su movimiento de inventario.
- No se puede pasar a `FACTURADA` sin que exista una `Cotizacion` en estado `APROBADA`.
- `ENTREGADA` es terminal: la orden queda en solo lectura.

## 4. Inventario y compras

| Entidad | Atributos | Responsabilidad |
|---|---|---|
| `Repuesto` | `codigo`, `nombre`, `precio`, `stock`, `stockMinimo` | Ítem de almacén |
| `MovimientoInventario` | `fecha`, `tipo`, `cantidad`, `motivo` | Trazabilidad de cada entrada y salida |
| `Proveedor` | `nit`, `razonSocial`, `telefono` | Quién suministra |
| `OrdenCompra` | `numero`, `fecha`, `estado`, `total` | Pedido de reposición |

**Invariantes**

- `stock` nunca es negativo. Si el consumo lo dejaría en negativo, la operación se rechaza y la orden pasa a `EN_ESPERA_REPUESTO`.
- Todo cambio de `stock` deja un `MovimientoInventario`. El stock es un valor derivable de sus movimientos.
- Cuando `stock <= stockMinimo` se emite el evento `StockBajoDetectado`.

## 5. Facturación

| Entidad | Atributos | Responsabilidad |
|---|---|---|
| `Factura` | `numero`, `fecha`, `subtotal`, `iva`, `total`, `cufe`, `estadoDian` | Documento fiscal |
| `Pago` | `monto`, `metodo`, `referencia`, `fecha` | Abono contra la factura |
| `MantenimientoPreventivo` | `tipo`, `kilometrajeObjetivo`, `fechaSugerida`, `notificado` | Programación de próxima visita |

**Invariantes**

- `total = subtotal + iva`, calculado por el sistema.
- `cufe` solo se puebla cuando `estadoDian = VALIDADA`. Una factura sin CUFE no es válida fiscalmente.
- La suma de los pagos no puede exceder el total de la factura.
- Una factura `VALIDADA` no se modifica: se anula emitiendo una nota de crédito.

## 6. Relaciones y multiplicidades

| Origen | Relación | Destino | Multiplicidad |
|---|---|---|---|
| Cliente | posee | Vehiculo | 1 → 0..* |
| Cliente | solicita | Cita | 1 → 0..* |
| Cita | genera | OrdenTrabajo | 1 → 0..1 |
| Vehiculo | ingresa en | OrdenTrabajo | 1 → 0..* |
| OrdenTrabajo | requiere | Cotizacion | 1 → 0..1 |
| OrdenTrabajo | **incluye** ◇ | Servicio | 0..* → 1..* |
| OrdenTrabajo | **consume** ◇ | Repuesto | 0..* → 0..* |
| OrdenTrabajo | arroja | Diagnostico | 1 → 0..* |
| Mecanico | atiende | OrdenTrabajo | 0..* → 0..* |
| Recepcionista | registra | OrdenTrabajo | 1 → 0..* |
| OrdenTrabajo | se factura en | Factura | 1 → 0..1 |
| Factura | **se salda con** ◇ | Pago | 1 → 0..* |
| Repuesto | registra | MovimientoInventario | 1 → 0..* |
| Proveedor | suministra | Repuesto | 0..* → 0..* |
| Proveedor | recibe | OrdenCompra | 1 → 0..* |
| OrdenCompra | **solicita** ◇ | Repuesto | 0..* → 1..* |
| Vehiculo | programa | MantenimientoPreventivo | 1 → 0..* |

Las marcadas con ◇ son agregaciones: el todo puede existir sin la parte y la parte sobrevive al todo. Un `Servicio` del catálogo existe aunque ninguna orden lo incluya.
