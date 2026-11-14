# Estrategia de Pruebas

## 1. Pirámide

```
        ╱╲        Aceptación  ·  ~20  ·  los escenarios Gherkin de las historias
       ╱──╲
      ╱    ╲      Integración ·  ~60  ·  adaptadores reales contra Mongo y mocks HTTP
     ╱──────╲
    ╱        ╲    Unitarias   · ~250  ·  dominio puro, sin Spring ni base de datos
   ╱──────────╲
```

La base es ancha a propósito: el valor del sistema está en las reglas del dominio, y esas se prueban sin levantar nada.

| Nivel | Qué prueba | Herramientas | Tiempo objetivo |
|---|---|---|---|
| Unitarias | Entidades, máquina de estados, cálculos | JUnit 5, AssertJ | < 10 s el conjunto |
| Integración | Repositorios, clientes HTTP, controladores | Testcontainers, WireMock, MockMvc | < 2 min |
| Aceptación | Flujos completos de las historias | Cucumber sobre la API | < 5 min |

## 2. Qué se prueba en cada nivel

### Unitarias · el dominio sin andamios

El dominio no depende de Spring ni de MongoDB, así que sus pruebas son objetos planos.

```java
@Test
void cambiarEstado_deRecibidaAFacturada_lanzaTransicionInvalida() {
    OrdenTrabajo orden = OrdenTrabajoMother.recibida();

    assertThatThrownBy(() -> orden.cambiarEstado(EstadoOrden.FACTURADA))
        .isInstanceOf(TransicionInvalidaException.class)
        .hasMessageContaining("EN_DIAGNOSTICO");
}
```

El mensaje de la excepción se verifica porque forma parte del contrato: la API lo devuelve al cliente enumerando las transiciones válidas.

**Cobertura obligatoria en este nivel:**

- Las once transiciones legales y una muestra representativa de las ilegales.
- Cálculo de `total`, `iva` y saldo pendiente, incluidos los redondeos.
- Invariantes: stock no negativo, kilometraje no decreciente, pagos que no exceden la factura.
- Cálculo del mantenimiento preventivo según tipo de vehículo.

### Integración · los adaptadores contra algo real

| Qué se prueba | Contra qué |
|---|---|
| Repositorios Mongo | MongoDB real levantado con Testcontainers, nunca una base embebida |
| Cliente DIAN | WireMock con respuestas de éxito, rechazo y caída |
| Gateway de WhatsApp | WireMock, incluida la verificación de firma del webhook |
| Controladores | MockMvc verificando códigos HTTP y forma del error |

Las pruebas de repositorio corren contra Mongo de verdad porque lo que se quiere verificar es precisamente el comportamiento del motor: índices únicos, discriminador, transacciones.

### Aceptación · los escenarios de las historias

Los bloques Gherkin de [Historias de Usuario](05-Historias-de-Usuario) **son** las pruebas de aceptación. Se ejecutan con Cucumber contra la API desplegada en un perfil de prueba.

```gherkin
Escenario: Stock insuficiente
  Dado que el repuesto "FILT-009" tiene stock 1
  Cuando registro el consumo de 3 unidades
  Entonces el sistema rechaza el consumo
  Y la orden pasa a estado "EN_ESPERA_REPUESTO"
  Y se genera una orden de compra en borrador
```

Escribir el escenario antes que el código es lo que impide que «terminado» signifique cosas distintas para quien programa y para quien recibe.

## 3. Cobertura

| Capa | Mínimo | Razón |
|---|---|---|
| `dominio` | **90 %** | Es donde viven las reglas. Un hueco aquí es un error en producción |
| `aplicacion` | 80 % | Orquestación; parte se cubre desde aceptación |
| `infraestructura` | 60 % | El valor está en integración, no en cobertura de línea |
| `api` | 70 % | Mapeos y códigos de estado |

La cobertura es un indicador, no una meta. Un 95 % con aserciones vacías vale menos que un 70 % que ejerce los casos de borde.

## 4. Casos de borde que no pueden faltar

Estos salen de los riesgos y las reglas documentadas, no de la imaginación.

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Transición ilegal de la orden | `409` enumerando las transiciones válidas |
| 2 | Consumo que dejaría stock negativo | Rechazo + orden a `EN_ESPERA_REPUESTO` + orden de compra |
| 3 | Dos usuarios editan la misma orden | El segundo recibe `409` por bloqueo optimista |
| 4 | El mismo webhook llega dos veces | Procesado una sola vez (idempotencia) |
| 5 | Webhook con firma inválida | `401`, sin cambio de estado |
| 6 | Respuesta de WhatsApp en texto libre | Sin cambio de estado, conversación marcada |
| 7 | La DIAN rechaza la factura | `estadoDian = RECHAZADA`, orden sigue en `CERRADA` |
| 8 | El proveedor DIAN no responde | Tres reintentos, luego `PENDIENTE_ENVIO` |
| 9 | Pago que excede el saldo | `422` indicando el saldo real |
| 10 | Placa duplicada | `409` |
| 11 | Kilometraje menor al registrado | Rechazo indicando el último valor conocido |
| 12 | Cita en horario sin cupo | Rechazo con tres alternativas |
| 13 | Escáner OBD-II no responde | Permite diagnóstico manual; la orden avanza igual |
| 14 | Cotización sin ítems | Rechazo |
| 15 | Cierre con orden en espera de repuesto | Rechazo |

## 5. Datos de prueba

**Object Mother** para construir entidades en estados conocidos:

```java
OrdenTrabajoMother.recibida();
OrdenTrabajoMother.cotizada().conTotal(300_000);
OrdenTrabajoMother.enReparacion().conMecanico(MecanicoMother.disponible());
```

Es preferible a repetir constructores de diez parámetros en cada prueba: cuando la entidad cambia, se ajusta un solo archivo.

**Reglas de los datos de prueba:**

- Cada prueba crea lo que necesita; ninguna depende del orden de ejecución.
- La base se limpia entre pruebas de integración.
- Nada de datos reales de clientes. Documentos y teléfonos son ficticios.

## 6. Qué no se prueba

Decirlo explícitamente evita discusiones en revisión:

- Getters y setters sin lógica.
- Configuración de Spring (que el contexto levante se verifica con una sola prueba de humo).
- Bibliotecas de terceros.
- La interfaz gráfica, en esta fase.

## 7. Integración continua

Al abrir una PR:

1. Compilación.
2. Pruebas unitarias.
3. Pruebas de integración con Testcontainers.
4. Verificación de cobertura mínima del dominio.
5. Análisis estático.

Si algo falla, la PR no se integra. Un repositorio donde `main` a veces está roto deja de servir como referencia.
