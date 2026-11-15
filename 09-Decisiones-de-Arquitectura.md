# Decisiones de Arquitectura

Registro de decisiones (ADR). Cada entrada documenta **por qué** se eligió algo y **qué se renunció** al elegirlo. Una decisión sin alternativas descartadas no es una decisión: es una ocurrencia.

| ADR | Decisión | Estado |
|---|---|---|
| [001](#adr-001--arquitectura-hexagonal) | Arquitectura hexagonal | Aceptada |
| [002](#adr-002--acoplamiento-por-eventos-de-dominio) | Acoplamiento por eventos de dominio | Aceptada |
| [003](#adr-003--mongodb-como-almacén-principal) | MongoDB como almacén principal | Aceptada |
| [004](#adr-004--herencia-de-vehículo-con-discriminador) | Herencia de vehículo con discriminador | Aceptada |
| [005](#adr-005--despliegue-de-un-solo-artefacto) | Despliegue de un solo artefacto | Aceptada |
| [006](#adr-006--whatsapp-bidireccional-para-aprobar-cotizaciones) | WhatsApp bidireccional para aprobar cotizaciones | Aceptada |
| [007](#adr-007--facturación-electrónica-vía-proveedor-autorizado) | Facturación electrónica vía proveedor autorizado | Aceptada |
| [008](#adr-008--gateway-iot-entre-el-escáner-y-el-backend) | Gateway IoT entre el escáner y el backend | Aceptada |
| [009](#adr-009--máquina-de-estados-explícita-en-la-orden) | Máquina de estados explícita en la orden | Aceptada |
| [010](#adr-010--roles-de-empleado-como-subclases) | Roles de empleado como subclases | Aceptada con reservas |
| [011](#adr-011--autenticación-con-jwt-y-permisos-en-el-dominio) | Autenticación con JWT y permisos en el dominio | Aceptada |

---

## ADR-001 · Arquitectura hexagonal

**Contexto.** El sistema integra cuatro servicios externos (mensajería, pagos, DIAN, escáner) que no controlamos. Sus contratos cambian por decisión de terceros.

**Decisión.** Puertos y adaptadores. El dominio define interfaces; la infraestructura las implementa. Las dependencias apuntan siempre hacia adentro.

**Alternativas descartadas.**

| Alternativa | Por qué no |
|---|---|
| Capas clásicas con el repositorio concreto en el servicio | El servicio quedaría atado a MongoDB; cambiar de base obligaría a tocar lógica de negocio |
| Diseño anémico con lógica en los servicios | Las reglas de la orden quedarían dispersas y sin dueño |

**Consecuencias.**

- ✅ Cambiar de proveedor DIAN toca un adaptador, no el dominio.
- ✅ Se puede probar el dominio sin base de datos ni red.
- ❌ Más interfaces y clases que una solución directa. Para 29 clases es un costo aceptable.

---

## ADR-002 · Acoplamiento por eventos de dominio

**Contexto.** Cerrar una orden tiene cuatro consecuencias: notificar al cliente, descontar inventario, facturar y programar mantenimiento. Con llamadas directas, el servicio de órdenes conocería a cuatro colaboradores y crecería con cada consecuencia nueva.

**Decisión.** Los servicios de negocio publican eventos. Cuatro manejadores reaccionan. Ningún servicio de negocio conoce a los manejadores.

**Alternativas descartadas.**

| Alternativa | Por qué no |
|---|---|
| Llamadas directas entre servicios | Acoplamiento multiplicativo; cada consecuencia nueva modifica el emisor |
| Cola de mensajes externa (RabbitMQ, Kafka) | Infraestructura desproporcionada para 40 órdenes diarias |

**Consecuencias.**

- ✅ Agregar una quinta reacción no modifica ningún servicio existente.
- ✅ Los eventos persistidos sirven de auditoría del negocio.
- ❌ El flujo completo no se lee en un solo archivo. Por eso existe [Motores de Automatización](04-Motores-de-Automatizacion).
- ❌ Los manejadores deben ser idempotentes.

---

## ADR-003 · MongoDB como almacén principal

**Contexto.** El agregado central es la orden de trabajo: un documento con servicios, repuestos, diagnósticos, cotización e historial. En un modelo relacional serían seis tablas y seis `JOIN` para mostrar una pantalla.

**Decisión.** MongoDB Atlas como base de datos única.

**Alternativas descartadas.**

| Alternativa | Por qué no |
|---|---|
| PostgreSQL | Era la opción inicial. El agregado encaja mejor como documento, y el material de referencia del curso usa MongoDB |
| MongoDB autoalojado | Obliga a administrar respaldos y actualizaciones sin personal de sistemas |

**Consecuencias.**

- ✅ Una orden completa se lee con una consulta.
- ✅ Respaldos y parches los opera Atlas.
- ❌ No hay integridad referencial declarativa; las referencias se validan en la aplicación.
- ❌ Las transacciones multi-documento tienen costo y se limitan a los dos casos de [Modelo de Datos](08-Modelo-de-Datos-MongoDB#8-transacciones).
- ❌ Dependencia de un servicio en la nube: sin internet no hay operación.

---

## ADR-004 · Herencia de vehículo con discriminador

**Contexto.** El taller atiende automóviles y motocicletas. Comparten placa, marca, kilometraje y cilindrada; difieren en el resto.

**Decisión.** `Vehiculo` abstracta con `Automovil` y `Motocicleta`, persistidas en una sola colección con el campo `tipo` como discriminador.

**Alternativas descartadas.**

| Alternativa | Por qué no |
|---|---|
| Una sola clase con campos opcionales | `numeroPuertas` nulo en toda moto; nada impide escribirlo por error |
| Dos clases sin superclase común | `OrdenTrabajo` necesitaría dos relaciones y toda consulta se duplicaría |
| Colecciones separadas | La búsqueda por placa, que es la dominante, no sabe el tipo de antemano |

**Consecuencias.**

- ✅ Una consulta por placa resuelve cualquier tipo de vehículo.
- ✅ Agregar camionetas o cuatrimotos es una subclase más.
- ❌ Documentos con forma heterogénea en la misma colección; se mitiga con validación de esquema por discriminador.

---

## ADR-005 · Despliegue de un solo artefacto

**Contexto.** El taller procesa unas 40 órdenes diarias con seis usuarios concurrentes como máximo.

**Decisión.** Un único `taller-backend.jar` sobre una JVM en un servidor Linux. Sin contenedores, sin proxy inverso, sin balanceador.

**Alternativas descartadas.**

| Alternativa | Por qué no |
|---|---|
| Microservicios por dominio | Complejidad operativa sin ningún problema de escala que la justifique |
| Docker con proxy inverso | Infraestructura que el escenario no pide; el material de referencia lo señala como error frecuente en diagramas de despliegue |

**Consecuencias.**

- ✅ Despliegue y diagnóstico simples: un proceso, un log.
- ✅ La vista de despliegue coincide con la de desarrollo.
- ❌ Un reinicio interrumpe todo el servicio. Aceptable: el taller no opera 24/7.
- ❌ Si en el futuro hubiera sucursales habría que revisar esta decisión.

---

## ADR-006 · WhatsApp bidireccional para aprobar cotizaciones

**Contexto.** El cuello de botella del negocio es la aprobación: el vehículo ocupa bahía mientras el asesor persigue al cliente por teléfono.

**Decisión.** La cotización se envía por WhatsApp y **la respuesta del cliente entra al sistema como webhook**, disparando la transición de estado.

**Alternativas descartadas.**

| Alternativa | Por qué no |
|---|---|
| Solo portal web | Exige que el cliente recuerde una clave y entre a un sitio; la fricción es justo lo que queremos eliminar |
| Solo notificación saliente, aprobación por teléfono | No resuelve nada: el asesor sigue llamando |

**Consecuencias.**

- ✅ El cliente aprueba en segundos desde donde esté.
- ❌ **Obliga a exponer un endpoint público** en la vista de despliegue.
- ❌ Hay que validar la firma del webhook para que nadie apruebe cotizaciones ajenas.
- ❌ Las respuestas en texto libre necesitan intervención humana.

---

## ADR-007 · Facturación electrónica vía proveedor autorizado

**Contexto.** En Colombia la factura electrónica debe validarse ante la DIAN y obtener un CUFE. Integrarse directamente exige habilitación como facturador electrónico propio.

**Decisión.** Integrarse con un proveedor tecnológico autorizado que expone una API REST.

**Alternativas descartadas.**

| Alternativa | Por qué no |
|---|---|
| Integración directa con la DIAN | Proceso de habilitación largo y mantenimiento normativo continuo |
| Facturar fuera del sistema | Reintroduce transcripción manual, que es uno de los problemas a eliminar |

**Consecuencias.**

- ✅ El cambio normativo lo absorbe el proveedor.
- ✅ Hay ambiente de pruebas para desarrollar.
- ❌ Dependencia de un tercero en el camino crítico del cobro.
- ❌ Costo por documento emitido.
- Mitigación: `DianFacturacionClient` está detrás de un puerto; cambiar de proveedor es un adaptador nuevo.

---

## ADR-008 · Gateway IoT entre el escáner y el backend

**Contexto.** El escáner OBD-II se comunica por Bluetooth y no tiene pila de red ni capacidad de hablar HTTPS.

**Decisión.** Un gateway local (`obd-agent` en Python) se conecta al escáner por Bluetooth y publica al backend por MQTT sobre TLS.

**Alternativas descartadas.**

| Alternativa | Por qué no |
|---|---|
| Conectar el escáner directo al backend | Técnicamente imposible con hardware ELM327 |
| Que la tablet del mecánico haga de puente | Ataría el diagnóstico a que esa tablet concreta esté encendida y emparejada |

**Consecuencias.**

- ✅ El escáner se puede cambiar por otro modelo sin tocar el backend.
- ✅ MQTT tolera cortes breves de red con reintento.
- ❌ Un componente más que instalar y mantener en el taller.

---

## ADR-009 · Máquina de estados explícita en la orden

**Contexto.** La orden pasa por once estados y casi toda regla de negocio es «esto solo se puede hacer si la orden está en tal estado».

**Decisión.** Una máquina de estados explícita, con transiciones declaradas, como única vía para cambiar el estado. Cada transición emite su evento.

**Alternativas descartadas.**

| Alternativa | Por qué no |
|---|---|
| Un campo `estado` que cada servicio escribe | La máquina de estados sería una convención, no una garantía; cualquier bug produce estados imposibles |
| Validar el estado en los controladores | La regla se duplicaría en cada punto de entrada |

**Consecuencias.**

- ✅ Es imposible llegar a un estado inválido por la API.
- ✅ Los eventos salen gratis: cada transición es uno.
- ✅ Los mensajes de error pueden enumerar las transiciones válidas.
- ❌ Agregar un estado obliga a revisar la tabla completa de transiciones.

---

## ADR-010 · Roles de empleado como subclases

**Contexto.** El taller tiene mecánicos y recepcionistas con atributos y operaciones distintas.

**Decisión.** Modelarlos como subclases de `Empleado`.

**Alternativas descartadas.**

| Alternativa | Por qué no se eligió |
|---|---|
| Rol como atributo o lista de roles | Más flexible, pero añade indirección para un taller con plantilla estable de seis personas |

**Consecuencias.**

- ✅ Modelo directo y legible; cada subclase tiene sus propias operaciones.
- ❌ **Un empleado no puede ser mecánico y recepcionista a la vez.** En talleres pequeños eso ocurre.
- ❌ Cambiar de rol implica recrear la entidad.

**Estado: aceptada con reservas.** Queda registrada como deuda de diseño. Si aparece el primer empleado con doble función, se migra a un modelo de roles asignables.

---

## ADR-011 · Autenticación con JWT y permisos en el dominio

**Contexto.** La API estaba abierta: cualquiera con la URL podía crear órdenes o leer facturas. Además, el portal del cliente mostraba una orden con solo conocer la placa, y las placas se leen en la calle.

**Decisión.** Autenticación con JWT sin estado y autorización por rol. La matriz de permisos vive en el **dominio**, en el enum `Rol`, no en la configuración de Spring. La consulta pública del cliente exige **placa y documento** del titular.

**Alternativas descartadas.**

| Alternativa | Por qué no |
|---|---|
| Sesión con cookie en el servidor | Obliga a guardar estado y a manejar CSRF; la API es sin estado por diseño |
| Permisos declarados solo en `SecurityFilterChain` | No se podrían probar sin levantar el contexto de Spring, y la matriz de la wiki no tendría dónde comprobarse |
| Proveedor externo de identidad (OAuth) | Infraestructura y costo desproporcionados para seis usuarios en un solo taller |
| Dejar el portal abierto por placa | Es un hueco de privacidad: permite ver cuánto paga un tercero por su reparación |

**Consecuencias.**

- ✅ Los permisos se prueban como cualquier regla de negocio, sin red ni base de datos.
- ✅ El codificador de claves y el emisor de tokens son puertos: cambiar BCrypt por Argon2 no toca ninguna regla.
- ✅ Un usuario desactivado pierde todos sus permisos aunque acierte la clave.
- ✅ El login responde igual si el usuario no existe o si la clave es incorrecta, para no revelar qué usuarios son válidos.
- ❌ El secreto del token es obligatorio y de 32 caracteres mínimo; sin él la aplicación no arranca. Es deliberado: un secreto por defecto equivale a no tener firma.
- ❌ El token se guarda en `localStorage` del navegador, lo que lo expone a XSS. Una cookie `httpOnly` sería más resistente pero exige manejo de cookies y CSRF en el backend. **Queda como deuda registrada.**
- ❌ Revocar un token antes de que expire no es posible sin añadir una lista de revocación. Con ocho horas de vigencia se acepta.

---

## Plantilla para nuevas decisiones

```markdown
## ADR-0NN · Título

**Contexto.** Qué problema o fuerza obliga a decidir.

**Decisión.** Qué se eligió, en una frase.

**Alternativas descartadas.** Tabla con cada opción y la razón de descartarla.

**Consecuencias.** Lo bueno con ✅ y lo que se paga con ❌.

**Estado.** Propuesta · Aceptada · Reemplazada por ADR-0MM
```
