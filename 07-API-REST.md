# API REST

## Convenciones

| Aspecto | Regla |
|---|---|
| Base | `/api/v1` |
| Recursos | Sustantivos en plural y minúscula: `/ordenes`, `/vehiculos` |
| Verbos | La acción la expresa el método HTTP, nunca la URL |
| Formato | `application/json` con UTF-8 |
| Fechas | ISO-8601 con zona: `2026-11-14T08:12:00-05:00` |
| Identificadores | `ObjectId` de MongoDB en texto; los números de negocio (`OT-0100`) son atributos, no claves |
| Paginación | `?page=0&size=20`; la respuesta incluye `totalElements` y `totalPages` |
| Autenticación | `Authorization: Bearer <JWT>` en todo endpoint salvo `/auth/login` y el webhook |

### Transiciones de estado

Las transiciones de la orden **no** son endpoints con verbo en la URL. Se modelan como un subrecurso de estado:

```
PATCH /api/v1/ordenes/{id}/estado
{ "estado": "EN_REPARACION", "idMecanico": "6730a1..." }
```

Esto mantiene la URL como sustantivo y deja que la máquina de estados valide la transición. Un salto ilegal devuelve `409 Conflict`, no `400`.

---

## Códigos de estado

| Código | Cuándo se usa |
|---|---|
| `200 OK` | Consulta o actualización exitosa |
| `201 Created` | Recurso creado; incluye cabecera `Location` |
| `204 No Content` | Eliminación o acción sin cuerpo de respuesta |
| `400 Bad Request` | Cuerpo mal formado o validación de campo fallida |
| `401 Unauthorized` | Token ausente, inválido o expirado |
| `403 Forbidden` | Autenticado pero sin permiso para el rol |
| `404 Not Found` | El recurso no existe |
| `409 Conflict` | Choca con el estado actual: placa duplicada, transición ilegal, stock insuficiente |
| `422 Unprocessable Entity` | Regla de negocio incumplida con cuerpo sintácticamente válido |
| `500 Internal Server Error` | Fallo no previsto; se registra con identificador de correlación |
| `503 Service Unavailable` | Dependencia externa caída (DIAN, pasarela) tras agotar reintentos |

### Formato de error

Todos los errores comparten una sola forma, basada en RFC 7807:

```json
{
  "timestamp": "2026-11-14T09:41:22-05:00",
  "status": 409,
  "error": "Conflict",
  "codigo": "STOCK_INSUFICIENTE",
  "mensaje": "El repuesto FILT-009 tiene 1 unidad disponible y se solicitaron 3",
  "ruta": "/api/v1/ordenes/6730a1.../repuestos",
  "correlacionId": "b4f2c1a8"
}
```

El campo `codigo` es estable y apto para que el cliente reaccione programáticamente. El `mensaje` es para humanos y puede cambiar.

---

## Recursos

### Autenticación

| Método | Ruta | Descripción | Respuestas |
|---|---|---|---|
| `POST` | `/auth/login` | Obtener token | `200`, `401` |
| `POST` | `/auth/logout` | Invalidar token | `204` |

### Clientes y vehículos

| Método | Ruta | Descripción | Respuestas |
|---|---|---|---|
| `GET` | `/clientes` | Listar con paginación y filtro `?documento=` | `200` |
| `POST` | `/clientes` | Registrar cliente | `201`, `400`, `409` |
| `GET` | `/clientes/{id}` | Consultar | `200`, `404` |
| `GET` | `/clientes/{id}/vehiculos` | Vehículos del cliente | `200`, `404` |
| `GET` | `/vehiculos` | Listar; filtro `?placa=` y `?tipo=AUTOMOVIL\|MOTOCICLETA` | `200` |
| `POST` | `/vehiculos` | Registrar vehículo | `201`, `400`, `409` |
| `GET` | `/vehiculos/{placa}` | Consultar por placa | `200`, `404` |

### Citas

| Método | Ruta | Descripción | Respuestas |
|---|---|---|---|
| `GET` | `/citas` | Listar; filtros `?fecha=` y `?estado=` | `200` |
| `POST` | `/citas` | Solicitar cita | `201`, `400`, `409` |
| `GET` | `/citas/disponibilidad?fecha=` | Cupos libres del día | `200` |
| `PATCH` | `/citas/{id}/estado` | Confirmar o cancelar | `200`, `404`, `409` |

### Órdenes de trabajo

| Método | Ruta | Descripción | Respuestas |
|---|---|---|---|
| `GET` | `/ordenes` | Listar; filtros `?estado=`, `?placa=`, `?idMecanico=` | `200` |
| `POST` | `/ordenes` | Crear orden | `201`, `400`, `409` |
| `GET` | `/ordenes/{id}` | Consultar | `200`, `404` |
| `PATCH` | `/ordenes/{id}/estado` | Transicionar | `200`, `404`, `409`, `422` |
| `POST` | `/ordenes/{id}/diagnosticos` | Registrar diagnóstico | `201`, `404`, `503` |
| `POST` | `/ordenes/{id}/servicios` | Agregar servicio | `201`, `404` |
| `POST` | `/ordenes/{id}/repuestos` | Registrar consumo | `201`, `404`, `409` |
| `GET` | `/ordenes/{id}/historial` | Línea de tiempo de estados | `200`, `404` |

### Cotizaciones

| Método | Ruta | Descripción | Respuestas |
|---|---|---|---|
| `POST` | `/ordenes/{id}/cotizacion` | Emitir y enviar al cliente | `201`, `404`, `422` |
| `GET` | `/cotizaciones/{id}` | Consultar | `200`, `404` |
| `PATCH` | `/cotizaciones/{id}/estado` | Aprobar o rechazar desde el portal | `200`, `404`, `409` |

### Inventario

| Método | Ruta | Descripción | Respuestas |
|---|---|---|---|
| `GET` | `/repuestos` | Listar; filtro `?bajoMinimo=true` | `200` |
| `POST` | `/repuestos` | Crear repuesto | `201`, `400`, `409` |
| `GET` | `/repuestos/{codigo}` | Consultar con stock actual | `200`, `404` |
| `GET` | `/repuestos/{codigo}/movimientos` | Historial de movimientos | `200`, `404` |
| `GET` | `/ordenes-compra` | Listar órdenes de compra | `200` |
| `POST` | `/ordenes-compra/{id}/recepcion` | Registrar recepción total o parcial | `201`, `404`, `409` |

### Facturación

| Método | Ruta | Descripción | Respuestas |
|---|---|---|---|
| `GET` | `/facturas` | Listar; filtros `?estadoDian=`, `?idCliente=` | `200` |
| `GET` | `/facturas/{id}` | Consultar con CUFE | `200`, `404` |
| `POST` | `/facturas/{id}/pagos` | Registrar pago | `201`, `404`, `422` |
| `POST` | `/facturas/{id}/reenvio-dian` | Reintentar validación | `202`, `404`, `503` |

### Webhooks entrantes

| Método | Ruta | Descripción | Respuestas |
|---|---|---|---|
| `POST` | `/webhooks/whatsapp` | Respuesta del cliente desde mensajería | `200`, `401` |
| `POST` | `/webhooks/pagos` | Confirmación de la pasarela | `200`, `401` |

El webhook no usa JWT: se autentica verificando la firma HMAC que envía el proveedor en la cabecera. Siempre responde `200` aunque el contenido sea irrelevante, para que el proveedor no reintente indefinidamente; el procesamiento ocurre de forma asíncrona.

---

## Ejemplos

### Crear una orden de trabajo

```http
POST /api/v1/ordenes HTTP/1.1
Content-Type: application/json
Authorization: Bearer eyJhbGciOi...

{
  "idCita": "6730a1f4c2b8e91d3a5f0012",
  "placa": "ABC123",
  "kilometraje": 48500,
  "motivo": "Revisión de frenos"
}
```

```http
HTTP/1.1 201 Created
Location: /api/v1/ordenes/6730a2b9c2b8e91d3a5f0031
Content-Type: application/json

{
  "id": "6730a2b9c2b8e91d3a5f0031",
  "numero": "OT-0100",
  "estado": "RECIBIDA",
  "fechaIngreso": "2026-11-14T08:12:00-05:00",
  "vehiculo": { "placa": "ABC123", "tipo": "AUTOMOVIL", "marca": "Mazda", "linea": "3" },
  "cliente": { "id": "6730a0e1c2b8e91d3a5f0003", "nombre": "Andrés Muñoz" },
  "total": 0
}
```

### Transición rechazada

```http
PATCH /api/v1/ordenes/6730a2b9c2b8e91d3a5f0031/estado
{ "estado": "FACTURADA" }
```

```http
HTTP/1.1 409 Conflict

{
  "status": 409,
  "codigo": "TRANSICION_INVALIDA",
  "mensaje": "No se puede pasar de RECIBIDA a FACTURADA. Transiciones válidas desde RECIBIDA: EN_DIAGNOSTICO",
  "correlacionId": "b4f2c1a8"
}
```

El mensaje enumera las transiciones válidas. Un error que solo dice «operación no permitida» obliga a abrir el código para entenderlo.

### Consumo con stock insuficiente

```http
POST /api/v1/ordenes/6730a2b9.../repuestos
{ "codigo": "FILT-009", "cantidad": 3 }
```

```http
HTTP/1.1 409 Conflict

{
  "status": 409,
  "codigo": "STOCK_INSUFICIENTE",
  "mensaje": "El repuesto FILT-009 tiene 1 unidad disponible y se solicitaron 3",
  "detalle": {
    "codigoRepuesto": "FILT-009",
    "disponible": 1,
    "solicitado": 3,
    "ordenCompraGenerada": "OC-0012"
  }
}
```

La respuesta informa que ya se generó la orden de compra: el usuario no tiene que pedirla aparte.

---

## Permisos por rol

| Recurso | Cliente | Recepcionista | Mecánico | Administrador |
|---|---|---|---|---|
| Sus propias órdenes | leer | — | — | — |
| Todas las órdenes | — | leer, escribir | leer asignadas | leer |
| Transición de estado | aprobar cotización | todas | diagnóstico, reparación, cierre | todas |
| Inventario | — | leer | consumir | leer, escribir |
| Facturación | leer las suyas | leer, escribir | — | leer |
| Catálogo y tarifas | — | leer | leer | leer, escribir |
| Reportes | — | — | — | leer |
