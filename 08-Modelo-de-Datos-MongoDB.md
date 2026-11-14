# Modelo de Datos · MongoDB

El modelo de dominio es el mismo de siempre ([Modelo de Dominio](03-Modelo-de-Dominio)); lo que cambia aquí es **cómo se guarda**. Pasar de un modelo de clases a documentos no es traducción automática: exige decidir qué se incrusta y qué se referencia.

## 1. Regla de partición

| Criterio | Decisión |
|---|---|
| Se lee siempre junto al padre y no tiene vida propia | **Incrustar** |
| Se consulta por sí mismo o crece sin límite | **Referenciar** |
| Cambia mucho más rápido que el padre | **Referenciar** |

## 2. Colecciones

| Colección | Documentos | Estrategia |
|---|---|---|
| `clientes` | Cliente | Raíz |
| `vehiculos` | Automóvil y motocicleta | Raíz, con discriminador `tipo` |
| `empleados` | Mecánico y recepcionista | Raíz, con discriminador `cargo` |
| `citas` | Cita | Raíz |
| `ordenes` | Orden de trabajo con servicios, repuestos consumidos, diagnósticos y cotización incrustados | Raíz, agregado |
| `repuestos` | Repuesto | Raíz |
| `movimientos_inventario` | Movimiento | Raíz |
| `proveedores` | Proveedor | Raíz |
| `ordenes_compra` | Orden de compra con sus ítems incrustados | Raíz |
| `facturas` | Factura con pagos incrustados | Raíz |
| `mantenimientos` | Mantenimiento preventivo | Raíz |
| `eventos` | Evento de dominio | Raíz, append-only |

## 3. Herencia con discriminador

La jerarquía `Vehiculo → Automovil | Motocicleta` se persiste en **una sola colección** con un campo discriminador, tal como plantea el material de clase.

```javascript
// vehiculos
{
  "_id": ObjectId("6730a0f2c2b8e91d3a5f0007"),
  "tipo": "AUTOMOVIL",
  "placa": "ABC123",
  "marca": "Mazda",
  "linea": "3",
  "anio": 2019,
  "kilometraje": 48500,
  "vin": "3MZBM1V72FM123456",
  "cilindrada": 2000,
  "idCliente": ObjectId("6730a0e1c2b8e91d3a5f0003"),
  "numeroPuertas": 4,
  "tipoCombustible": "GASOLINA",
  "numeroPasajeros": 5,
  "tipoTransmision": "AUTOMATICA"
}
```

```javascript
{
  "_id": ObjectId("6730a0f2c2b8e91d3a5f0008"),
  "tipo": "MOTOCICLETA",
  "placa": "XYZ12D",
  "marca": "Yamaha",
  "linea": "FZ 2.0",
  "anio": 2022,
  "kilometraje": 18200,
  "cilindrada": 150,
  "idCliente": ObjectId("6730a0e1c2b8e91d3a5f0004"),
  "tipoMotor": "MONOCILINDRICO",
  "numeroTiempos": 4,
  "categoria": "NAKED",
  "llevaParrilla": true
}
```

**Por qué una sola colección y no dos.** La consulta dominante es «dame el vehículo de la placa X» sin saber de antemano el tipo. Con colecciones separadas habría que consultar dos veces o mantener un índice externo. Con discriminador, una consulta resuelve. En Spring Data esto se declara con `@TypeAlias` y el campo `_class`, aquí renombrado a `tipo` para que el documento sea legible fuera de Java.

## 4. El agregado `ordenes`

Es el documento más rico del sistema y el que concentra las decisiones.

```javascript
{
  "_id": ObjectId("6730a2b9c2b8e91d3a5f0031"),
  "numero": "OT-0100",
  "estado": "EN_REPARACION",
  "fechaIngreso": ISODate("2026-11-14T13:12:00Z"),
  "fechaEntrega": null,
  "kilometrajeIngreso": 48500,

  "cliente":  { "id": ObjectId("...0003"), "nombre": "Andrés Muñoz", "telefono": "+573001112233" },
  "vehiculo": { "id": ObjectId("...0007"), "placa": "ABC123", "tipo": "AUTOMOVIL", "descripcion": "Mazda 3 2019" },
  "mecanico": { "id": ObjectId("...0021"), "nombre": "Luis Rojas" },
  "idCita": ObjectId("...0012"),

  "diagnosticos": [
    {
      "fecha": ISODate("2026-11-14T14:40:00Z"),
      "origen": "OBD_II",
      "codigosFalla": ["P0128", "C1234"],
      "lecturasSensores": { "temperaturaMotor": 78, "voltajeBateria": 12.4 },
      "observaciones": "Pastillas delanteras al límite"
    }
  ],

  "cotizacion": {
    "numero": "COT-0100",
    "fecha": ISODate("2026-11-14T14:55:00Z"),
    "estado": "APROBADA",
    "canalAprobacion": "WHATSAPP",
    "fechaRespuesta": ISODate("2026-11-14T14:48:00Z"),
    "total": 300000
  },

  "servicios": [
    { "codigo": "SRV-012", "descripcion": "Cambio de pastillas delanteras", "precio": 120000, "horasEstimadas": 1.5 }
  ],

  "repuestos": [
    { "codigo": "PAST-001", "nombre": "Pastillas delanteras", "cantidad": 2, "precioUnitario": 90000, "subtotal": 180000 }
  ],

  "historialEstados": [
    { "estado": "RECIBIDA",       "fecha": ISODate("2026-11-14T13:12:00Z"), "usuario": "recepcion01" },
    { "estado": "EN_DIAGNOSTICO", "fecha": ISODate("2026-11-14T14:40:00Z"), "usuario": "mecanico03" },
    { "estado": "COTIZADA",       "fecha": ISODate("2026-11-14T14:55:00Z"), "usuario": "recepcion01" },
    { "estado": "APROBADA",       "fecha": ISODate("2026-11-14T14:48:00Z"), "usuario": "sistema" },
    { "estado": "EN_REPARACION",  "fecha": ISODate("2026-11-14T15:05:00Z"), "usuario": "recepcion01" }
  ],

  "total": 300000,
  "idFactura": null,
  "version": 5
}
```

### Qué se incrustó y por qué

| Elemento | Decisión | Razón |
|---|---|---|
| `servicios`, `repuestos` | Incrustado | Se leen siempre con la orden y su número es acotado (decenas, no miles) |
| `cotizacion` | Incrustado | Relación 1 a 0..1 y no se consulta sin su orden |
| `diagnosticos` | Incrustado | Crecen poco: uno o dos por orden |
| `historialEstados` | Incrustado | Alimenta la línea de tiempo del portal; se lee con la orden |
| `cliente`, `vehiculo`, `mecanico` | **Referencia + copia parcial** | Ver abajo |
| `factura` | Referencia | Tiene ciclo de vida fiscal propio y se consulta por sí sola |

### Sobre la copia parcial

`cliente`, `vehiculo` y `mecanico` guardan el `id` **y** los dos o tres campos que el tablero necesita mostrar. Es desnormalización deliberada: evita tres lecturas extra para pintar una fila de la lista de órdenes.

El costo es que un cambio de nombre o teléfono deja copias desactualizadas en órdenes viejas. Se acepta por dos razones:

1. Una orden es un **documento histórico**. Que diga el teléfono que el cliente tenía ese día es correcto, no un error.
2. Los datos vigentes siempre se leen de `clientes` y `vehiculos`, que son la fuente de verdad.

Para órdenes activas se actualiza la copia mediante el evento correspondiente.

## 5. Factura

```javascript
{
  "_id": ObjectId("6730a9f1c2b8e91d3a5f0055"),
  "numero": "FV-0100",
  "idOrden": ObjectId("6730a2b9c2b8e91d3a5f0031"),
  "fecha": ISODate("2026-11-15T16:20:00Z"),
  "cliente": { "id": ObjectId("...0003"), "nombre": "Andrés Muñoz", "documento": "1085123456" },
  "subtotal": 300000,
  "iva": 57000,
  "total": 357000,
  "cufe": "a1b2c3d4e5f6...",
  "estadoDian": "VALIDADA",
  "fechaValidacion": ISODate("2026-11-15T16:21:04Z"),
  "intentosEnvio": 1,
  "pagos": [
    { "monto": 357000, "metodo": "TARJETA", "referencia": "APR-998877", "fecha": ISODate("2026-11-15T16:30:00Z") }
  ]
}
```

Los pagos van incrustados: pertenecen a la factura, son pocos y nunca se consultan sueltos.

## 6. Inventario

El `stock` se guarda en `repuestos` como valor calculado, y cada cambio deja un documento en `movimientos_inventario`.

```javascript
// repuestos
{ "_id": ObjectId("...0101"), "codigo": "PAST-001", "nombre": "Pastillas delanteras",
  "precio": 90000, "stock": 8, "stockMinimo": 5,
  "proveedores": [ObjectId("...0201"), ObjectId("...0202")] }

// movimientos_inventario
{ "_id": ObjectId("...0301"), "codigoRepuesto": "PAST-001", "tipo": "SALIDA",
  "cantidad": 2, "motivo": "Consumo en OT-0100", "idOrden": ObjectId("...0031"),
  "stockResultante": 8, "fecha": ISODate("2026-11-14T15:40:00Z") }
```

Guardar `stock` duplica información que se puede derivar de los movimientos. Se hace porque la consulta «¿hay stock?» ocurre en cada consumo y recorrer todos los movimientos cada vez no escala. El campo `stockResultante` de cada movimiento permite auditar la coherencia.

## 7. Índices

| Colección | Índice | Tipo | Para qué |
|---|---|---|---|
| `vehiculos` | `placa` | único | Clave natural; búsqueda principal |
| `vehiculos` | `idCliente` | simple | Vehículos de un cliente |
| `clientes` | `documento` | único | Identificación |
| `ordenes` | `numero` | único | Referencia de negocio |
| `ordenes` | `estado, fechaIngreso` | compuesto | Tablero filtrado por estado |
| `ordenes` | `vehiculo.placa` | simple | Búsqueda por placa desde recepción |
| `ordenes` | `mecanico.id, estado` | compuesto | Tablet del mecánico |
| `repuestos` | `codigo` | único | Consumo y consulta |
| `movimientos_inventario` | `codigoRepuesto, fecha` | compuesto | Historial ordenado |
| `facturas` | `numero` | único | Referencia fiscal |
| `facturas` | `estadoDian` | simple | Reintento de pendientes |
| `eventos` | `tipo, fechaHora` | compuesto | Reproceso y auditoría |
| `mantenimientos` | `fechaSugerida, notificado` | compuesto | Barrido de recordatorios |

## 8. Transacciones

MongoDB garantiza atomicidad a nivel de documento. Eso basta para la mayoría de operaciones porque la orden es un solo documento.

Hay dos casos que tocan varias colecciones y requieren transacción multi-documento:

| Operación | Colecciones | Por qué
|---|---|---|
| Consumir un repuesto | `ordenes`, `repuestos`, `movimientos_inventario` | El stock y el movimiento deben cuadrar siempre |
| Emitir factura al cierre | `ordenes`, `facturas` | No puede existir factura sin que la orden quede en `FACTURADA` |

MongoDB Atlas soporta transacciones multi-documento en despliegues de conjunto de réplicas, que es lo que provee el nivel administrado.

## 9. Concurrencia

El campo `version` en `ordenes` implementa **bloqueo optimista**. Si dos usuarios editan la misma orden, el segundo recibe `409 Conflict` en lugar de sobrescribir.

Es un caso real: el mecánico registra un repuesto desde la tablet mientras recepción agrega un servicio desde el escritorio.

## 10. Retención

| Colección | Política |
|---|---|
| `ordenes`, `facturas` | Permanentes. La factura tiene obligación legal de conservación |
| `movimientos_inventario` | Permanentes, soporte de auditoría |
| `eventos` | 12 meses, luego a almacenamiento frío |
| Datos personales | Borrado a solicitud del titular (Ley 1581 de 2012), conservando el documento fiscal anonimizado |
