# Estándares de Desarrollo

## 1. Entorno

| Herramienta | Versión |
|---|---|
| Java | 21 (LTS) |
| Spring Boot | 3.x |
| Maven | 3.9+ |
| MongoDB | 7.x (Atlas) |
| JUnit | 5 |

## 2. Estructura de paquetes

La estructura refleja la arquitectura hexagonal de [ADR-001](09-Decisiones-de-Arquitectura#adr-001--arquitectura-hexagonal).

```
com.taller
├── dominio
│   ├── modelo          Entidades y objetos de valor. Sin anotaciones de framework.
│   ├── evento          EventoDominio y sus subtipos
│   └── puerto          Interfaces que el dominio exige del exterior
├── aplicacion
│   ├── servicio        Casos de uso
│   └── manejador       Los cuatro manejadores de eventos
├── infraestructura
│   ├── persistencia    Adaptadores MongoDB
│   ├── integracion     WhatsApp, DIAN, pasarela, OBD-II
│   └── configuracion   Beans y propiedades
└── api
    ├── controlador     REST
    ├── dto             Entrada y salida
    └── mapeador        DTO ↔ dominio
```

**La regla que no se negocia:** `dominio` no importa nada de `infraestructura`, `api` ni de Spring. Si una clase de dominio necesita `@Document`, la decisión está mal tomada: el documento va en `persistencia` y se mapea.

## 3. Nomenclatura

| Elemento | Convención | Ejemplo |
|---|---|---|
| Clase | `PascalCase`, sustantivo | `OrdenTrabajo` |
| Interfaz de puerto | Sustantivo sin prefijo `I` | `OrdenTrabajoRepository` |
| Implementación | Puerto + tecnología | `OrdenTrabajoRepositoryMongo` |
| Servicio | Agregado + `Service` | `FacturacionService` |
| Evento | Participio pasado | `OrdenCerrada`, `CotizacionAprobada` |
| Manejador | `Manejador` + asunto | `ManejadorInventario` |
| Método | `camelCase`, verbo en infinitivo | `calcularTotal()` |
| Constante | `UPPER_SNAKE_CASE` | `IVA_GENERAL` |
| Prueba | `metodo_condicion_resultadoEsperado` | `cerrarOrden_conRepuestoPendiente_lanzaExcepcion` |

**Idioma.** El dominio se escribe en español porque el negocio se habla en español: `OrdenTrabajo`, no `WorkOrder`. Los términos técnicos del framework quedan en inglés (`Repository`, `Service`, `Controller`). No se mezclan dentro de un mismo identificador: nunca `OrdenRepository` junto a `WorkOrderService`.

## 4. Estilo de código

| Regla | Valor |
|---|---|
| Indentación | 4 espacios |
| Ancho de línea | 120 caracteres |
| Llaves | Siempre, incluso en bloques de una línea |
| `var` | Solo cuando el tipo es evidente en la misma línea |
| Campos | `private final` por defecto |
| Inyección | Por constructor. Nunca `@Autowired` en campos |
| `null` | No se devuelve de métodos públicos; usar `Optional` o lanzar excepción |
| Comentarios | Explican **por qué**, no **qué**. Un comentario que repite el código sobra |

## 5. Excepciones

| Situación | Excepción | Código HTTP |
|---|---|---|
| Recurso inexistente | `RecursoNoEncontradoException` | 404 |
| Transición de estado ilegal | `TransicionInvalidaException` | 409 |
| Stock insuficiente | `StockInsuficienteException` | 409 |
| Clave de negocio duplicada | `RecursoDuplicadoException` | 409 |
| Regla de negocio incumplida | `ReglaNegocioException` | 422 |
| Servicio externo caído | `IntegracionNoDisponibleException` | 503 |

Todas heredan de `TallerException`, que lleva `codigo` y `mensaje`. Un `@RestControllerAdvice` las traduce al formato de error descrito en [API REST](07-API-REST#formato-de-error).

No se usan excepciones para flujo normal. Que una cotización no haya sido respondida aún no es una excepción: es un estado.

## 6. Control de versiones

### Ramas

| Rama | Propósito |
|---|---|
| `main` | Siempre desplegable |
| `develop` | Integración |
| `feature/HU-07-aprobacion-whatsapp` | Una historia de usuario |
| `fix/calculo-iva-redondeo` | Corrección |

El nombre de la rama de funcionalidad lleva el identificador de la historia. Así se rastrea del código al requisito sin herramientas extra.

### Commits

Formato [Conventional Commits](https://www.conventionalcommits.org/):

```
<tipo>(<alcance>): <descripción en imperativo>
```

| Tipo | Uso |
|---|---|
| `feat` | Funcionalidad nueva |
| `fix` | Corrección de error |
| `refactor` | Cambio interno sin alterar comportamiento |
| `test` | Pruebas |
| `docs` | Documentación |
| `chore` | Dependencias, configuración |

Ejemplos:

```
feat(ordenes): validar transiciones con maquina de estados
fix(inventario): evitar stock negativo al consumir repuesto
test(facturacion): cubrir rechazo de la DIAN
docs(wiki): documentar el modelo de datos MongoDB
```

**Granularidad.** Un commit por cambio verificable, no uno gigante al final del día. Cada commit debe compilar y pasar las pruebas por sí solo.

### Pull requests

Una PR se integra cuando:

1. Las pruebas pasan.
2. La cobertura de la capa de dominio no baja.
3. Al menos una persona la revisó.
4. La descripción enlaza la historia de usuario que cierra.

## 7. Configuración y secretos

| Regla | Detalle |
|---|---|
| Nada de secretos en el repositorio | Ni en `application.yml`, ni en pruebas, ni en comentarios |
| Variables de entorno | `MONGODB_URI`, `WHATSAPP_TOKEN`, `DIAN_API_KEY`, `JWT_SECRET` |
| Plantilla versionada | `application-example.yml` con las claves y valores de ejemplo |
| Perfiles | `local`, `test`, `prod` |

Si un secreto se filtra a un commit, se rota la credencial. Reescribir la historia no basta: hay que asumir que ya se leyó.

## 8. Registro de eventos (logging)

| Nivel | Cuándo |
|---|---|
| `ERROR` | Falla que requiere intervención |
| `WARN` | Degradación: reintento, respuesta inesperada de un tercero |
| `INFO` | Hitos de negocio: orden creada, factura validada |
| `DEBUG` | Detalle para diagnóstico; apagado en producción |

Todo log de una petición lleva el `correlacionId` que también viaja en la respuesta de error. **Nunca** se registran tokens, contraseñas ni documentos de identidad completos.
