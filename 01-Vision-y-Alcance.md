# Visión y Alcance

## 1. Contexto de negocio

El taller atiende **automóviles y motocicletas** en un único local. Opera con tres roles internos —recepcionista, mecánico y administrador— y atiende a clientes que dejan su vehículo y esperan información sobre el avance.

El sistema es **productivo**: está pensado para operar de verdad en el taller, no como ejercicio académico. Esa decisión condiciona todo lo demás, en particular la facturación electrónica y el tratamiento de datos personales.

## 2. Objetivos

Los objetivos están redactados de forma medible para poder verificarlos después de la puesta en marcha.

| # | Objetivo | Métrica | Meta |
|---|---|---|---|
| O1 | Reducir el tiempo muerto entre cotización y aprobación | Horas entre `COTIZADA` y `APROBADA` | < 4 h hábiles |
| O2 | Eliminar paradas por falta de repuesto | Órdenes bloqueadas por stock al mes | 0 |
| O3 | Facturar al cierre, no en lote | Minutos entre `CERRADA` y factura emitida | < 5 min |
| O4 | Dar visibilidad al cliente sin llamadas | Llamadas entrantes de «¿cómo va mi carro?» | −70 % |
| O5 | Recuperar clientes por mantenimiento preventivo | Órdenes originadas en recordatorio | > 15 % |

## 3. Alcance

### Dentro del alcance

- **Agenda y citas.** Registro de cliente y vehículo, reserva de cupo, confirmación y cancelación.
- **Órdenes de trabajo.** Ciclo de vida completo gobernado por una máquina de estados.
- **Cotizaciones.** Generación, envío al cliente por WhatsApp y recepción de la aprobación o el rechazo.
- **Diagnóstico.** Lectura de códigos de falla y sensores desde un escáner OBD-II.
- **Inventario.** Consumo de repuestos, movimientos y reposición automática por stock mínimo.
- **Facturación.** Emisión al cierre y validación ante la DIAN a través de un proveedor tecnológico autorizado.
- **Mantenimiento preventivo.** Programación por kilometraje o fecha y aviso al cliente.
- **Compras.** Órdenes de compra a proveedores.

### Fuera del alcance

Lo que sigue queda explícitamente excluido para que no se asuma por omisión:

- **Múltiples sucursales.** El modelo no contempla sede como dimensión.
- **Nómina y liquidación de empleados.** Solo se registra el cargo y el salario como dato maestro.
- **Contabilidad general.** El sistema emite facturas; no lleva libros contables ni genera medios magnéticos.
- **Comercio electrónico.** No hay venta de repuestos al público por el portal.
- **Aplicación nativa para el cliente.** El cliente usa un portal web responsive y WhatsApp.
- **Alta disponibilidad y escalado horizontal.** Un solo nodo de aplicación es suficiente para un taller.

## 4. Actores

| Actor | Tipo | Responsabilidad |
|---|---|---|
| Cliente | Humano externo | Solicita cita, aprueba cotizaciones, consulta estado, paga |
| Recepcionista | Humano interno | Recibe vehículos, crea órdenes, asigna mecánicos, factura |
| Mecánico / Técnico | Humano interno | Ejecuta el trabajo, registra avances y repuestos consumidos |
| Administrador | Humano interno | Define tarifas y catálogo, gestiona inventario, consulta reportes |
| Proveedor de repuestos | Sistema externo | Recibe órdenes de compra y confirma despachos |
| Pasarela de pagos | Sistema externo | Procesa cobros en línea |
| Proveedor DIAN | Sistema externo | Valida la factura electrónica y devuelve el CUFE |
| Proveedor de mensajería | Sistema externo | Entrega notificaciones y reenvía respuestas del cliente |
| Escáner OBD-II | Dispositivo | Entrega códigos de falla y lecturas de sensores |

## 5. Restricciones

| # | Restricción | Origen | Impacto en el diseño |
|---|---|---|---|
| R1 | La factura electrónica debe validarse ante la DIAN y obtener CUFE | Legal (Colombia) | La factura tiene estados propios y un cliente de integración dedicado |
| R2 | El cliente aprueba cotizaciones **respondiendo por WhatsApp** | Operativo | El sistema debe **recibir** webhooks, no solo enviarlos; exige endpoint público |
| R3 | El escáner OBD-II es un dispositivo local sin acceso a internet | Técnico | Se interpone un gateway IoT que publica por MQTT |
| R4 | Datos personales de clientes bajo Ley 1581 de 2012 | Legal (Colombia) | Consentimiento explícito y borrado a solicitud |
| R5 | Presupuesto de infraestructura mínimo | Negocio | Base de datos administrada (Atlas) en lugar de servidor propio |

## 6. Supuestos

- El taller dispone de conexión a internet estable durante el horario de atención.
- El proveedor tecnológico de facturación expone una API REST con ambiente de pruebas.
- El número de WhatsApp del negocio está habilitado en la API oficial de mensajería.
- El volumen esperado no supera las 40 órdenes diarias, lo que descarta la necesidad de escalado horizontal.

## 7. Riesgos

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| El proveedor DIAN cambia el contrato de su API | Media | Alto | El cliente DIAN está detrás de un puerto; se sustituye el adaptador sin tocar el dominio |
| El cliente no responde la cotización por WhatsApp | Alta | Medio | Recordatorio automático a las 24 h y aprobación alternativa en el portal web |
| Caída de MongoDB Atlas | Baja | Alto | Respaldo automático diario y plan de restauración documentado |
| Lecturas OBD-II incorrectas por escáner genérico | Media | Bajo | El diagnóstico es insumo del mecánico, nunca decisión automática |
