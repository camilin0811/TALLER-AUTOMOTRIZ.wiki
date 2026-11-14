# Mockups

Wireframes de las cuatro interfaces principales. Son **de baja a media fidelidad**: definen estructura, jerarquía de información y flujo, no la identidad visual final. Los colores que aparecen son funcionales (estados, alertas), no de marca.

Cada mockup indica las historias de usuario que materializa.

---

## 1. Portal web del cliente · Estado del vehículo

**Historias:** [HU-18](05-Historias-de-Usuario#hu-18--consultar-el-estado-del-vehículo)

![Portal del cliente](images/mockup-portal-estado.svg)

### Decisiones de diseño

| Elemento | Por qué está |
|---|---|
| **Línea de tiempo de estados** | Es la respuesta a la pregunta que hoy se hace por teléfono. El punto actual se resalta con anillo y los futuros quedan en gris. |
| **Estado en texto, no solo color** | La etiqueta dice `EN REPARACIÓN`. Un usuario con daltonismo no debe depender del verde para entenderla. |
| **Nombre del mecánico** | Reduce la ansiedad del cliente y da a quién referirse si llama. |
| **Botón de factura deshabilitado con explicación** | Un botón inerte sin motivo genera soporte. La nota dice cuándo estará disponible. |
| **Totales alineados a la derecha** | Convención de lectura de cifras; facilita comparar montos. |

---

## 2. WhatsApp · Aprobación de la cotización

**Historias:** [HU-07](05-Historias-de-Usuario#hu-07--aprobar-la-cotización-por-whatsapp)

![Aprobación por WhatsApp](images/mockup-whatsapp-cotizacion.svg)

Este no es una pantalla del sistema: es la conversación tal como la ve el cliente en su teléfono. Se documenta porque **es la interfaz más usada del producto** y la que resuelve el cuello de botella del negocio.

### Decisiones de diseño

| Elemento | Por qué está |
|---|---|
| **Desglose completo en el mensaje** | El cliente aprueba sin salir de WhatsApp. Pedirle que entre a un portal reintroduce la fricción que queremos eliminar. |
| **Palabras clave en mayúscula** | `APRUEBO` y `NO ACEPTO` son fáciles de escribir y de parsear sin ambigüedad. |
| **Vigencia explícita** | Evita que una cotización vieja se apruebe con precios desactualizados. |
| **Confirmación inmediata tras aprobar** | Cierra el bucle: el cliente sabe que su mensaje se recibió y qué sigue. |
| **Respuesta libre no rompe nada** | Si el cliente escribe cualquier otra cosa, la conversación se marca para atención humana. Ver el escenario correspondiente en HU-07. |

El recuadro punteado no es parte de la interfaz: documenta el recorrido técnico del webhook, detallado en [Motores de Automatización](04-Motores-de-Automatizacion#4-m2--manejador-de-notificaciones).

---

## 3. Tablet del mecánico · Orden en ejecución

**Historias:** [HU-05](05-Historias-de-Usuario#hu-05--ejecutar-diagnóstico-con-el-escáner-obd-ii), [HU-10](05-Historias-de-Usuario#hu-10--registrar-avance-y-repuestos-consumidos), [HU-11](05-Historias-de-Usuario#hu-11--cerrar-la-orden)

![Tablet del mecánico](images/mockup-tablet-mecanico.svg)

### Decisiones de diseño

| Elemento | Por qué está |
|---|---|
| **Maestro-detalle en horizontal** | El mecánico no pierde el contexto de sus otras órdenes al trabajar en una. |
| **Objetivos táctiles grandes** | Se opera con guantes y manos sucias. Los botones de acción miden 44 px de alto como mínimo. |
| **Códigos OBD-II en monoespaciada** | Son alfanuméricos y se confunden fácil (`P0128` / `P0I28`). La monoespaciada los desambigua. |
| **Lista de tareas con marcado** | Da sensación de avance y evita olvidos en trabajos de varios pasos. |
| **«Registrar repuesto» separado de «Finalizar»** | Son acciones de peso distinto. Finalizar dispara facturación, así que no puede quedar junto a una acción rutinaria. |
| **Estado del mecánico en la barra** | `Disponible` es lo que ve recepción al asignar. Que el mecánico lo vea evita asignaciones a quien está ocupado. |

---

## 4. Panel administrativo · Tablero de órdenes

**Historias:** [HU-03](05-Historias-de-Usuario#hu-03--crear-la-orden-de-trabajo-al-recibir-el-vehículo), [HU-09](05-Historias-de-Usuario#hu-09--asignar-un-mecánico), [HU-12](05-Historias-de-Usuario#hu-12--reposición-automática-por-stock-mínimo), [HU-20](05-Historias-de-Usuario#hu-20--reportes-operativos)

![Panel de recepción](images/mockup-panel-recepcion.svg)

### Decisiones de diseño

| Elemento | Por qué está |
|---|---|
| **Cuatro indicadores arriba** | Responden de un vistazo: qué está en curso, qué está frenado y cuánto se facturó. Es la primera pantalla de la jornada. |
| **«Esperan aprobación» destacado** | Es el objetivo O1. Tenerlo visible convierte la métrica en acción diaria. |
| **Alerta de reposición en línea** | La orden de compra automática necesita revisión humana antes de enviarse. Si solo fuera una notificación, se perdería. |
| **`sin asignar` en texto tenue** | Señala el hueco sin gritarlo; recepción sabe que ahí falta una acción. |
| **Buscar por placa primero** | El cliente llega diciendo la placa, no el número de orden. |

---

## Criterios transversales

Estos criterios aplican a las cuatro interfaces y son verificables en revisión.

| Criterio | Regla |
|---|---|
| **Contraste** | Texto sobre fondo con relación mínima 4.5:1 (WCAG AA). |
| **Color nunca solo** | Todo estado comunicado por color lleva también texto. |
| **Jerarquía tipográfica** | Tres niveles como máximo por pantalla. |
| **Acciones destructivas o irreversibles** | Nunca adyacentes a acciones frecuentes; piden confirmación. |
| **Estados vacíos** | Toda lista define qué mostrar cuando no hay datos. |
| **Errores** | Explican qué pasó y qué hacer, con el dato concreto (por ejemplo, el saldo pendiente real). |
| **Responsive** | El portal del cliente se usa mayoritariamente desde teléfono; el panel administrativo desde escritorio. |

## Pendiente

- Pantallas de inventario y de facturación.
- Estados de carga y error de cada vista.
- Prototipo navegable para prueba con el recepcionista antes de implementar.
