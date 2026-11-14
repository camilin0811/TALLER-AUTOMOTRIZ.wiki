# Glosario

Términos del dominio automotriz, del negocio colombiano y de la arquitectura. Están aquí porque **el código los usa como nombres**: si el glosario y el código se separan, el modelo deja de comunicar.

## Dominio automotriz

| Término | Definición |
|---|---|
| **Cilindrada** | Volumen total de los cilindros del motor, en centímetros cúbicos. Aplica a automóviles y motocicletas, por eso vive en `Vehiculo` y no en las subclases. |
| **Línea** | Modelo específico dentro de una marca (Mazda **3**, Yamaha **FZ 2.0**). En Colombia se dice «línea», no «modelo», porque «modelo» se usa para el año. |
| **OBD-II** | *On-Board Diagnostics II*. Estándar de diagnóstico presente en vehículos desde finales de los noventa. Expone códigos de falla y lecturas de sensores por un conector normalizado. |
| **Código de falla (DTC)** | Código alfanumérico que reporta la computadora del vehículo. `P0128` indica termostato por debajo de temperatura de regulación. La letra señala el sistema: P motor y transmisión, C chasis, B carrocería, U red. |
| **ELM327** | Circuito integrado que traduce el protocolo OBD-II a comandos sobre serie o Bluetooth. Es el firmware del escáner del taller. |
| **VIN** | *Vehicle Identification Number*. Identificador único de 17 caracteres asignado por el fabricante. |
| **Orden de trabajo** | Documento que autoriza y registra la intervención sobre un vehículo. El agregado central del sistema. |
| **Bahía** | Puesto físico del taller donde se atiende un vehículo. Un vehículo esperando aprobación ocupa bahía sin generar ingreso: ese es el costo que ataca el objetivo O1. |
| **Mantenimiento preventivo** | Intervención programada por kilometraje o tiempo, antes de que ocurra la falla. |
| **Naked** | Categoría de motocicleta sin carenado. Usada como valor de `categoria` en `Motocicleta`. |
| **Motor de dos / cuatro tiempos** | Ciclo del motor de la motocicleta. Determina el tipo de lubricación y los intervalos de servicio. |

## Negocio y normativa colombiana

| Término | Definición |
|---|---|
| **DIAN** | Dirección de Impuestos y Aduanas Nacionales. Autoridad tributaria colombiana. |
| **Factura electrónica** | Documento fiscal que debe validarse ante la DIAN antes de entregarse al cliente. Sin validación no tiene efecto legal. |
| **CUFE** | *Código Único de Factura Electrónica*. Identificador que la DIAN devuelve al validar. Una factura sin CUFE no es válida fiscalmente. |
| **Proveedor tecnológico** | Empresa habilitada por la DIAN para transmitir facturas en nombre de terceros. Evita que el taller deba habilitarse por su cuenta. Ver [ADR-007](09-Decisiones-de-Arquitectura#adr-007--facturación-electrónica-vía-proveedor-autorizado). |
| **NIT** | Número de Identificación Tributaria. Identifica a proveedores y al propio taller. |
| **IVA** | Impuesto al valor agregado. Se calcula sobre el subtotal de la factura. |
| **Ley 1581 de 2012** | Ley colombiana de protección de datos personales. Obliga a consentimiento explícito y a borrado a solicitud del titular. |
| **Cotización** | Presupuesto que el cliente debe aprobar antes de que inicie el trabajo. |

## Arquitectura y diseño

| Término | Definición |
|---|---|
| **Agregado** | Conjunto de entidades que se trata como una unidad de consistencia. `OrdenTrabajo` es el agregado central: sus servicios, repuestos y cotización no se modifican por fuera de ella. |
| **Invariante** | Condición que siempre debe cumplirse. «El stock nunca es negativo» es un invariante, no una validación de formulario. |
| **Puerto** | Interfaz que el dominio declara para pedirle algo al exterior. `OrdenTrabajoRepository` es un puerto. |
| **Adaptador** | Implementación concreta de un puerto. `OrdenTrabajoRepositoryMongo` es un adaptador. |
| **Arquitectura hexagonal** | Estilo donde el dominio no depende de nada y la infraestructura depende del dominio. Ver [ADR-001](09-Decisiones-de-Arquitectura#adr-001--arquitectura-hexagonal). |
| **Evento de dominio** | Hecho ocurrido en el negocio, expresado en participio pasado: `OrdenCerrada`. Es inmutable. |
| **Idempotencia** | Propiedad de una operación que puede ejecutarse varias veces con el mismo efecto que una. Indispensable en los manejadores de eventos y en los webhooks. |
| **Webhook** | Petición HTTP que un sistema externo envía al nuestro cuando ocurre algo. Es el mecanismo que trae la aprobación del cliente desde WhatsApp. |
| **Bloqueo optimista** | Control de concurrencia que detecta escrituras simultáneas comparando una versión, en lugar de bloquear el registro. |
| **Discriminador** | Campo que indica el subtipo de un documento cuando varias clases comparten colección. Aquí es `tipo` en `vehiculos`. |
| **Máquina de estados** | Conjunto cerrado de estados y transiciones permitidas. Ver [ADR-009](09-Decisiones-de-Arquitectura#adr-009--máquina-de-estados-explícita-en-la-orden). |
| **MQTT** | Protocolo ligero de mensajería para dispositivos. Conecta el gateway IoT con el backend. |
| **Testcontainers** | Biblioteca que levanta servicios reales en contenedores durante las pruebas. |
| **Object Mother** | Patrón para construir objetos de prueba en estados conocidos. |

## Estados de la orden de trabajo

| Estado | Significado |
|---|---|
| `RECIBIDA` | El vehículo ingresó y se creó la orden |
| `EN_DIAGNOSTICO` | Se está evaluando la falla |
| `COTIZADA` | Hay presupuesto enviado al cliente, esperando respuesta |
| `APROBADA` | El cliente aceptó; puede asignarse mecánico |
| `RECHAZADA` | El cliente no aceptó; se coordina la entrega sin trabajo |
| `EN_REPARACION` | Hay un mecánico trabajando |
| `EN_ESPERA_REPUESTO` | Bloqueada por falta de inventario |
| `CERRADA` | Trabajo terminado, pendiente de facturar |
| `FACTURADA` | Factura emitida y validada ante la DIAN |
| `ENTREGADA` | El cliente recibió el vehículo. Estado terminal |

## Siglas

| Sigla | Significado |
|---|---|
| ADR | *Architecture Decision Record* |
| API | *Application Programming Interface* |
| CUFE | Código Único de Factura Electrónica |
| DTC | *Diagnostic Trouble Code* |
| DTO | *Data Transfer Object* |
| HU | Historia de usuario |
| JWT | *JSON Web Token* |
| OBD | *On-Board Diagnostics* |
| OT | Orden de trabajo |
| VIN | *Vehicle Identification Number* |
