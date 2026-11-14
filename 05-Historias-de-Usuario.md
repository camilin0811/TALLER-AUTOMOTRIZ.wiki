# Historias de Usuario

## Convenciones

- **Formato:** `Como <rol> quiero <capacidad> para <beneficio>`.
- **Criterios de aceptación:** Gherkin (`Dado / Cuando / Entonces`). Son la definición de «terminado» y la base de las pruebas de aceptación.
- **Estimación:** puntos de historia en escala Fibonacci.
- **Prioridad:** MoSCoW — `Must`, `Should`, `Could`, `Won't`.

| Épica | Historias | Puntos |
|---|---|---|
| E1 · Agenda y recepción | 4 | 16 |
| E2 · Diagnóstico y cotización | 4 | 24 |
| E3 · Ejecución del trabajo | 3 | 16 |
| E4 · Inventario | 3 | 13 |
| E5 · Facturación y pago | 3 | 21 |
| E6 · Seguimiento y fidelización | 3 | 13 |
| **Total** | **20** | **103** |

## Seguimiento en issues

Cada historia tiene su issue con el mockup, los criterios de aceptación y la definición de terminado.

| Historia | Issue | Historia | Issue |
|---|---|---|---|
| HU-01 | [#1](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/1) | HU-11 | [#11](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/11) |
| HU-02 | [#2](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/2) | HU-12 | [#12](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/12) |
| HU-03 | [#3](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/3) | HU-13 | [#13](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/13) |
| HU-04 | [#4](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/4) | HU-14 | [#14](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/14) |
| HU-05 | [#5](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/5) | HU-15 | [#15](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/15) |
| HU-06 | [#6](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/6) | HU-16 | [#16](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/16) |
| HU-07 | [#7](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/7) | HU-17 | [#17](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/17) |
| HU-08 | [#8](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/8) | HU-18 | [#18](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/18) |
| HU-09 | [#9](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/9) | HU-19 | [#19](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/19) |
| HU-10 | [#10](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/10) | HU-20 | [#20](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/20) |

---

## E1 · Agenda y recepción

### HU-01 · Solicitar una cita

[`#1` Seguimiento en issues](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/1)

> Como **cliente** quiero solicitar una cita indicando mi vehículo y el motivo, para no tener que llamar al taller ni presentarme sin cupo.

**Prioridad:** Must · **Puntos:** 5

```gherkin
Escenario: Cita solicitada en un horario disponible
  Dado que soy un cliente registrado con el vehículo de placa "ABC123"
  Y el taller tiene cupo el 20/11/2026 a las 08:00
  Cuando solicito una cita para esa fecha y hora con motivo "Revisión de frenos"
  Entonces la cita queda en estado "PENDIENTE"
  Y recibo una confirmación por WhatsApp con el número de cita

Escenario: Horario sin cupo
  Dado que el taller ya tiene ocupados todos los cupos del 20/11/2026 a las 08:00
  Cuando solicito una cita para esa fecha y hora
  Entonces el sistema rechaza la solicitud
  Y me ofrece los tres horarios disponibles más próximos

Escenario: Cliente nuevo
  Dado que no estoy registrado
  Cuando solicito una cita
  Entonces el sistema me pide nombre, documento, teléfono y datos del vehículo
  Y crea mi registro de cliente antes de crear la cita
```

### HU-02 · Registrar vehículo distinguiendo automóvil de motocicleta

[`#2` Seguimiento en issues](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/2)

> Como **cliente** quiero registrar mi vehículo indicando si es automóvil o motocicleta, para que el taller sepa qué servicios aplican.

**Prioridad:** Must · **Puntos:** 3

```gherkin
Escenario: Registro de un automóvil
  Cuando registro un vehículo de tipo "AUTOMOVIL" con placa "ABC123"
  Entonces el sistema me pide número de puertas, tipo de combustible,
          número de pasajeros y tipo de transmisión

Escenario: Registro de una motocicleta
  Cuando registro un vehículo de tipo "MOTOCICLETA" con placa "XYZ12D"
  Entonces el sistema me pide tipo de motor, número de tiempos,
          categoría y si lleva parrilla

Escenario: Placa duplicada
  Dado que ya existe un vehículo con placa "ABC123"
  Cuando intento registrar otro vehículo con la misma placa
  Entonces el sistema rechaza el registro con el mensaje
          "La placa ABC123 ya está registrada"
```

### HU-03 · Crear la orden de trabajo al recibir el vehículo

[`#3` Seguimiento en issues](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/3)

> Como **recepcionista** quiero convertir una cita en orden de trabajo al recibir el vehículo, para empezar a registrar el proceso.

**Prioridad:** Must · **Puntos:** 5

```gherkin
Escenario: Recepción con cita previa
  Dado que existe una cita "CIT-0042" en estado "CONFIRMADA"
  Cuando registro el ingreso del vehículo con kilometraje 48500
  Entonces se crea una orden de trabajo en estado "RECIBIDA"
  Y la cita pasa a estado "ATENDIDA"
  Y el kilometraje del vehículo se actualiza a 48500

Escenario: Kilometraje inferior al registrado
  Dado que el vehículo "ABC123" tiene kilometraje 48500
  Cuando intento registrar un ingreso con kilometraje 40000
  Entonces el sistema rechaza el registro
  Y muestra "El kilometraje no puede ser menor al último registrado (48500)"
```

### HU-04 · Atender a un cliente sin cita

[`#4` Seguimiento en issues](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/4)

> Como **recepcionista** quiero crear una orden sin cita previa, para atender a quien llega directamente.

**Prioridad:** Should · **Puntos:** 3

```gherkin
Escenario: Ingreso sin cita
  Cuando creo una orden de trabajo sin referenciar ninguna cita
  Entonces la orden queda en estado "RECIBIDA"
  Y el campo de cita asociada queda vacío
```

---

## E2 · Diagnóstico y cotización

### HU-05 · Ejecutar diagnóstico con el escáner OBD-II

[`#5` Seguimiento en issues](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/5)

> Como **mecánico** quiero conectar el escáner y volcar los códigos de falla a la orden, para no transcribirlos a mano.

**Prioridad:** Must · **Puntos:** 8

```gherkin
Escenario: Escaneo exitoso
  Dado que la orden "OT-0100" está en estado "RECIBIDA"
  Y el escáner OBD-II está conectado al vehículo
  Cuando solicito un escaneo desde la tablet
  Entonces el sistema registra un diagnóstico con los códigos leídos
  Y la orden pasa a estado "EN_DIAGNOSTICO"

Escenario: Escáner no responde
  Dado que el escáner no está conectado
  Cuando solicito un escaneo
  Entonces el sistema responde "No se pudo conectar con el escáner"
  Y me permite registrar el diagnóstico manualmente
  Y la orden pasa igualmente a "EN_DIAGNOSTICO"
```

### HU-06 · Emitir la cotización

[`#6` Seguimiento en issues](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/6)

> Como **recepcionista** quiero armar la cotización con servicios y repuestos, para enviarla al cliente antes de trabajar.

**Prioridad:** Must · **Puntos:** 5

```gherkin
Escenario: Cotización con servicios y repuestos
  Dado que la orden "OT-0100" está en estado "EN_DIAGNOSTICO"
  Cuando agrego el servicio "Cambio de pastillas" por 120000
  Y agrego 2 unidades del repuesto "PAST-001" a 90000 cada una
  Y emito la cotización
  Entonces la cotización totaliza 300000
  Y la orden pasa a estado "COTIZADA"
  Y se dispara el evento "CotizacionEmitida"

Escenario: Cotización sin ítems
  Cuando intento emitir una cotización sin servicios ni repuestos
  Entonces el sistema rechaza la emisión
  Y muestra "La cotización debe incluir al menos un servicio"
```

### HU-07 · Aprobar la cotización por WhatsApp

[`#7` Seguimiento en issues](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/7)

> Como **cliente** quiero aprobar o rechazar la cotización respondiendo un mensaje de WhatsApp, para no tener que entrar a ningún sistema.

**Prioridad:** Must · **Puntos:** 8

```gherkin
Escenario: Aprobación por WhatsApp
  Dado que la orden "OT-0100" está en estado "COTIZADA"
  Y recibí la cotización por WhatsApp
  Cuando respondo "APRUEBO"
  Entonces el sistema recibe el webhook del proveedor de mensajería
  Y la orden pasa a estado "APROBADA"
  Y se registra el canal de aprobación como "WHATSAPP"
  Y el recepcionista ve la orden lista para asignar

Escenario: Rechazo por WhatsApp
  Cuando respondo "NO ACEPTO"
  Entonces la orden pasa a estado "RECHAZADA"
  Y se notifica al recepcionista para coordinar la entrega del vehículo

Escenario: Respuesta no reconocida
  Cuando respondo un texto libre que no corresponde a aprobación ni rechazo
  Entonces el sistema no cambia el estado de la orden
  Y marca la conversación para atención manual del recepcionista

Escenario: Sin respuesta en 24 horas
  Dado que la cotización se envió hace 24 horas
  Y no he respondido
  Cuando el sistema evalúa las cotizaciones pendientes
  Entonces me envía un recordatorio por WhatsApp
```

### HU-08 · Aprobar la cotización desde el portal web

[`#8` Seguimiento en issues](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/8)

> Como **cliente** quiero aprobar la cotización desde el portal web, como alternativa a WhatsApp.

**Prioridad:** Should · **Puntos:** 3

```gherkin
Escenario: Aprobación desde el portal
  Dado que la orden "OT-0100" está en estado "COTIZADA"
  Cuando ingreso al portal y presiono "Aprobar cotización"
  Entonces la orden pasa a "APROBADA"
  Y el canal de aprobación se registra como "PORTAL_WEB"
```

---

## E3 · Ejecución del trabajo

### HU-09 · Asignar un mecánico

[`#9` Seguimiento en issues](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/9)

> Como **recepcionista** quiero asignar la orden aprobada a un mecánico disponible, para que el trabajo comience.

**Prioridad:** Must · **Puntos:** 3

```gherkin
Escenario: Asignación a mecánico disponible
  Dado que la orden "OT-0100" está en estado "APROBADA"
  Y el mecánico "Luis Rojas" está disponible
  Cuando le asigno la orden
  Entonces la orden pasa a estado "EN_REPARACION"
  Y el mecánico la ve en su tablet

Escenario: Orden no aprobada
  Dado que la orden "OT-0101" está en estado "COTIZADA"
  Cuando intento asignar un mecánico
  Entonces el sistema rechaza la operación
  Y muestra "La orden debe estar aprobada para asignar mecánico"
```

### HU-10 · Registrar avance y repuestos consumidos

[`#10` Seguimiento en issues](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/10)

> Como **mecánico** quiero registrar el avance y los repuestos que uso, para que el inventario y el cliente estén al día.

**Prioridad:** Must · **Puntos:** 8

```gherkin
Escenario: Consumo con stock suficiente
  Dado que el repuesto "PAST-001" tiene stock 10
  Cuando registro el consumo de 2 unidades en la orden "OT-0100"
  Entonces el stock baja a 8
  Y se crea un movimiento de inventario de tipo "SALIDA"
  Y se dispara el evento "RepuestoConsumido"

Escenario: Stock insuficiente
  Dado que el repuesto "FILT-009" tiene stock 1
  Cuando registro el consumo de 3 unidades
  Entonces el sistema rechaza el consumo
  Y la orden pasa a estado "EN_ESPERA_REPUESTO"
  Y se genera una orden de compra en borrador
```

### HU-11 · Cerrar la orden

[`#11` Seguimiento en issues](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/11)

> Como **mecánico** quiero marcar el trabajo como terminado, para que recepción facture y avise al cliente.

**Prioridad:** Must · **Puntos:** 5

```gherkin
Escenario: Cierre correcto
  Dado que la orden "OT-0100" está en "EN_REPARACION"
  Y todos los repuestos consumidos tienen su movimiento registrado
  Cuando marco el trabajo como finalizado
  Entonces la orden pasa a estado "CERRADA"
  Y se recalcula el total
  Y se dispara el evento "OrdenCerrada"

Escenario: Cierre con orden en espera de repuesto
  Dado que la orden está en "EN_ESPERA_REPUESTO"
  Cuando intento cerrarla
  Entonces el sistema rechaza el cierre
  Y muestra "No se puede cerrar una orden en espera de repuesto"
```

---

## E4 · Inventario

### HU-12 · Reposición automática por stock mínimo

[`#12` Seguimiento en issues](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/12)

> Como **administrador** quiero que el sistema genere la orden de compra al llegar al stock mínimo, para no quedarme sin repuestos.

**Prioridad:** Must · **Puntos:** 5

```gherkin
Escenario: Stock cae al mínimo
  Dado que el repuesto "PAST-001" tiene stock 6 y stock mínimo 5
  Cuando se consume 1 unidad
  Entonces el stock queda en 5
  Y se dispara el evento "StockBajoDetectado"
  Y se genera una orden de compra en borrador al proveedor habitual
  Y recibo una notificación
```

### HU-13 · Consultar inventario y movimientos

[`#13` Seguimiento en issues](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/13)

> Como **administrador** quiero ver el stock y la historia de movimientos de cada repuesto, para auditar diferencias.

**Prioridad:** Should · **Puntos:** 3

```gherkin
Escenario: Historia de un repuesto
  Cuando consulto el repuesto "PAST-001"
  Entonces veo su stock actual
  Y veo la lista de movimientos con fecha, tipo, cantidad y motivo
  Y la suma algebraica de los movimientos coincide con el stock actual
```

### HU-14 · Recibir una orden de compra

[`#14` Seguimiento en issues](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/14)

> Como **administrador** quiero registrar la llegada de repuestos, para que el stock se actualice.

**Prioridad:** Should · **Puntos:** 5

```gherkin
Escenario: Recepción completa
  Dado que existe una orden de compra "OC-0007" por 20 unidades de "PAST-001"
  Cuando registro la recepción de las 20 unidades
  Entonces el stock sube en 20
  Y se crea un movimiento de tipo "ENTRADA"
  Y la orden de compra pasa a "RECIBIDA"

Escenario: Recepción parcial
  Cuando registro la recepción de solo 12 unidades
  Entonces el stock sube en 12
  Y la orden de compra queda en "RECIBIDA_PARCIAL"
```

---

## E5 · Facturación y pago

### HU-15 · Emitir factura electrónica al cierre

[`#15` Seguimiento en issues](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/15)

> Como **recepcionista** quiero que la factura se emita y valide ante la DIAN al cerrar la orden, para entregar el vehículo con el documento legal listo.

**Prioridad:** Must · **Puntos:** 13

```gherkin
Escenario: Validación exitosa
  Dado que la orden "OT-0100" está en estado "CERRADA"
  Cuando se dispara el evento "OrdenCerrada"
  Entonces el sistema construye la factura con subtotal, IVA y total
  Y la envía al proveedor tecnológico de facturación
  Y al recibir respuesta exitosa guarda el CUFE
  Y el estado DIAN queda en "VALIDADA"
  Y la orden pasa a "FACTURADA"

Escenario: Rechazo de la DIAN
  Cuando el proveedor responde con error de validación
  Entonces el estado DIAN queda en "RECHAZADA"
  Y se registra el motivo del rechazo
  Y se notifica al recepcionista
  Y la orden permanece en "CERRADA"

Escenario: Proveedor no disponible
  Cuando el proveedor no responde
  Entonces el sistema reintenta tres veces con espera creciente
  Y si agota los reintentos deja la factura en estado "PENDIENTE_ENVIO"
```

### HU-16 · Registrar el pago

[`#16` Seguimiento en issues](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/16)

> Como **recepcionista** quiero registrar el pago del cliente, para cerrar el ciclo.

**Prioridad:** Must · **Puntos:** 5

```gherkin
Escenario: Pago total en efectivo
  Dado que la factura "FV-0100" tiene total 300000 y ningún pago
  Cuando registro un pago en efectivo de 300000
  Entonces la factura queda saldada

Escenario: Pago que excede el saldo
  Dado que la factura "FV-0100" tiene total 300000 y un pago de 200000
  Cuando intento registrar un pago de 150000
  Entonces el sistema rechaza el pago
  Y muestra que el pago excede el saldo pendiente de 100000
```

### HU-17 · Entregar el vehículo

[`#17` Seguimiento en issues](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/17)

> Como **recepcionista** quiero registrar la entrega del vehículo, para cerrar la orden definitivamente.

**Prioridad:** Must · **Puntos:** 3

```gherkin
Escenario: Entrega
  Dado que la orden "OT-0100" está en "FACTURADA"
  Cuando registro la entrega
  Entonces la orden pasa a "ENTREGADA"
  Y queda en solo lectura
  Y se dispara el evento "VehiculoEntregado"
```

---

## E6 · Seguimiento y fidelización

### HU-18 · Consultar el estado del vehículo

[`#18` Seguimiento en issues](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/18)

> Como **cliente** quiero ver en qué va mi vehículo sin llamar al taller.

**Prioridad:** Must · **Puntos:** 5

```gherkin
Escenario: Consulta del estado
  Dado que tengo la orden "OT-0100" en estado "EN_REPARACION"
  Cuando ingreso al portal con mi documento y el número de orden
  Entonces veo el estado actual, la fecha estimada de entrega
  Y la línea de tiempo de los estados por los que ha pasado
```

### HU-19 · Recordatorio de mantenimiento preventivo

[`#19` Seguimiento en issues](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/19)

> Como **cliente** quiero recibir un aviso cuando toque el próximo mantenimiento, para no descuidar el vehículo.

**Prioridad:** Should · **Puntos:** 5

```gherkin
Escenario: Programación tras la entrega
  Dado que entregué un automóvil con kilometraje 48500
  Cuando se dispara el evento "VehiculoEntregado"
  Entonces se programa un mantenimiento preventivo
  Con kilometraje objetivo 53500 y fecha sugerida a 6 meses

Escenario: Envío del recordatorio
  Dado que existe un mantenimiento programado cuya fecha sugerida es hoy
  Y aún no ha sido notificado
  Cuando el sistema evalúa los mantenimientos pendientes
  Entonces envía un recordatorio por WhatsApp
  Y marca el mantenimiento como notificado
```

### HU-20 · Reportes operativos

[`#20` Seguimiento en issues](https://github.com/camilin0811/TALLER-AUTOMOTRIZ/issues/20)

> Como **administrador** quiero ver indicadores de operación e ingresos, para tomar decisiones.

**Prioridad:** Could · **Puntos:** 3

```gherkin
Escenario: Reporte mensual
  Cuando consulto el reporte del mes actual
  Entonces veo órdenes atendidas, ingresos facturados,
          tiempo promedio de atención y los diez repuestos más consumidos
```

---

## Trazabilidad

Cada historia se conecta con los objetivos de [Visión y Alcance](01-Vision-y-Alcance#2-objetivos).

| Objetivo | Historias que lo cumplen |
|---|---|
| O1 · Reducir tiempo de aprobación | HU-06, HU-07, HU-08 |
| O2 · Eliminar paradas por falta de repuesto | HU-10, HU-12, HU-14 |
| O3 · Facturar al cierre | HU-11, HU-15 |
| O4 · Visibilidad sin llamadas | HU-18, y las notificaciones de HU-07 y HU-11 |
| O5 · Mantenimiento preventivo | HU-17, HU-19 |
