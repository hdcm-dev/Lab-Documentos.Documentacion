# 04 · Diseño REST API

> **Propósito**: destilar la guía de estudio «Organización y estilo de REST API en .NET» (12 carpetas, 55 documentos con contenido): qué responde cada familia y cada documento, qué decide la guía y con qué nivel de autoridad, qué dice de ASP.NET Core (.NET 10) y qué archivo abrir para el detalle.
> **Fuente primaria**: `Guides/Arquitectura/Organizacion-Estilo-Rest-API/**` (y su anexo de fuentes `99-Anexos/Referencias.md`).
> **Vigencia**: ia-db 3.0 · Lab-Documentos main ed622b1 (2026-12-09) · generado 2026-12-10
> **Fecha de la fuente**: todos los documentos llevan `last_review: 2026-07-20` y `status: vigente`; las afirmaciones «a la fecha» de la guía son de julio de 2026 (§10.4).

Notación: en las tablas de §3 los documentos se nombran relativos a su carpeta dentro de `Guides/Arquitectura/Organizacion-Estilo-Rest-API/` («90-…/» abrevia la carpeta); las citas van siempre con la ruta completa. Los identificadores (`FAM-`, `TEM-`, `ESC-`, `CTX-`, `ACT-`, `N-`, `G-`, `F-`, `O-`, `P-`) son los de la propia guía.

## §1 En una pantalla

- **Qué es**: guía de estudio sobre diseño de APIs HTTP «REST» con implementación en ASP.NET Core; dominio de ejemplo sintético: un **sistema de reserva de salas**, compartido con las guías hermanas (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Convenciones.md#L105-L107`).
- **Idea rectora**: en APIs REST circula mucha prescripción sin fuente; toda afirmación normativa se clasifica en **cuatro niveles de autoridad** (normativo · guía de organización · convención de facto · criterio propio, marcado «esta guía recomienda») (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Convenciones.md#L84-L97`). La fórmula «esta guía recomienda» aparece 111 veces (grep sin distinguir mayúsculas; 43 en minúscula).
- **Tesis de fondo**: casi nada de lo que la industria llama REST es REST según Fielding; de 500 APIs públicas, el 4,2 % cumple hipermedia (`O-04`, datos de alrededor de 2018, «la mejor evidencia cuantitativa disponible») (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/10-Fundamentos-REST/README.md#L20`, `Guides/Arquitectura/Organizacion-Estilo-Rest-API/10-Fundamentos-REST/Que-es-REST.md#L93`); el destino práctico es el nivel 2 de Richardson (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/10-Fundamentos-REST/README.md#L31`).
- **Estructura**: marco (escenarios `ESC-1..4`, contextos `CTX-1..4`, actores `ACT-01..07`) + 10 familias temáticas + anexo de referencias con 131 fuentes identificadas.
- **Plataforma**: .NET 10 LTS como referencia; .NET 11 sólo como contraste (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/80-Implementacion-en-NET/README.md#L26-L32`).
- **No hay código ejecutable**: no hay proyectos ni scripts; el material práctico son 268 bloques `http`, 120 `csharp`, 61 diagramas Mermaid, 54 `yaml` y 24 `json`; casi todo documento cierra con un anexo (plantilla, ficha o checklist) (§8).
- **Estado del empaquetado**: el `README.md` de la raíz de la guía está **vacío (0 bytes)** y no existe mapa conceptual, aunque 8 documentos lo trazan como `MAPA-CONCEPTUAL` (§10.2).

## §2 Inventario

### §2.1 Árbol con cantidades

Medido en el inventario de la etapa 0 (56 archivos de texto, 21 327 líneas, sin binarios).

| Carpeta | ID de familia | Archivos | Líneas | Pregunta que responde |
|---|---|---:|---:|---|
| `00-Marco-de-Referencia/` | (marco, sin README) | 4 | 739 | ¿Desde qué situación, contexto y rol se lee? |
| `10-Fundamentos-REST/` | `FAM-FUN` | 5 | 1 880 | ¿Qué es REST y qué de lo que llamamos REST lo es? |
| `20-Diseno-de-Recursos/` | `FAM-REC` | 5 | 2 215 | ¿Qué recursos hay, cómo se nombran y relacionan? |
| `30-Semantica-HTTP/` | `FAM-HTTP` | 6 | 2 539 | Métodos, códigos, cabeceras, caché, idempotencia |
| `40-Contratos-y-Representaciones/` | `FAM-CON` | 6 | 2 347 | Forma del JSON, colecciones, filtros, PATCH, errores |
| `50-Evolucion-y-Versionado/` | `FAM-EVO` | 4 | 1 392 | Versionar, romper o no, deprecar y retirar |
| `60-Especificacion-y-Documentacion/` | `FAM-ESP` | 4 | 1 346 | OpenAPI, design-first, clientes y contrato |
| `70-Seguridad-y-Robustez/` | `FAM-SEG` | 4 | 1 654 | Auth, protección de superficie, resiliencia |
| `80-Implementacion-en-NET/` | `FAM-NET` | 7 | 3 672 | Cómo se hace en ASP.NET Core / .NET 10 |
| `90-Guias-de-la-Industria/` | `FAM-IND` | 5 | 1 668 | Qué prescriben Microsoft, Google, Zalando y otros |
| `95-Transversales/` | `FAM-TRA` | 4 | 1 327 | Arquitectura, experiencia del consumidor, SDD |
| `99-Anexos/` | `ANEXO-REFERENCIAS` | 1 | 548 | Fuentes con nivel, estado y fecha de verificación |
| `README.md` (raíz) | — | 1 | 0 | Vacío |
| **Total** | | **56** | **21 327** | |

Historia git (comprobada con `git log` y `git diff -M` en `ed622b1`): la guía entró completa en `f94a981` (2026-09-13, 56 archivos, 21 327 líneas) como `Guides/Organizacion-Estilo-Rest-API/`, y `82b2fe1` (2026-09-28, reorganización de `Guides/` por categoría) la movió a `Guides/Arquitectura/` sin cambiar una línea (renombre al 100 %). `git log` sobre la ruta actual sólo muestra `82b2fe1`.

### §2.2 Tipos de documento (frontmatter)

| `doc_type` | Cantidad | `confidence: media` |
|---|---:|---|
| `marco-de-referencia` | 4 | — |
| `familia` (README) | 10 | `FAM-TRA` |
| `tema` | 40 | `TEM-ACCIONES`, `TEM-ARQ`, `TEM-DX`, `TEM-SDD` |
| `anexo` | 1 | — |

Todo lo demás declara `confidence: alta` (50 de 55). Ojo al contar: 8 archivos traen bloques de plantilla con `last_review: AAAA-MM-DD` o `doc_type: tema | marco-de-referencia | …` que no son frontmatter real (por ejemplo `Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Convenciones.md#L41-L60`); un grep ingenuo los suma. El esquema del frontmatter y su semántica son transversales: ver 14.

## §3 Mapa de la estructura interna

Cada documento temático sigue la estructura fija Resumen · Definición · Aplicación por escenario (`ESC-1..4` + cambio por `CTX`) · Ejemplos · Preguntas guía · Criterios de calidad · Anexo (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Convenciones.md#L64-L76`); la fija el Profile `Study-Guide-Documentation`, común a las guías hermanas (ver 14). `TEM-STATUS` es la única variante de catálogo admitida (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Convenciones.md#L78-L80`).

### §3.1 Marco (`00-Marco-de-Referencia/`)

| Documento | ID | Qué responde |
|---|---|---|
| `Convenciones.md` | `MARCO-CONVENCIONES` | Prefijos de ID, frontmatter, estructura, niveles de autoridad, idioma, «no duplicar» |
| `Escenarios.md` | `MARCO-ESCENARIOS` | `ESC-1` API nueva · `ESC-2` exposición/migración · `ESC-3` evolución en producción · `ESC-4` evaluación de API ajena (`4a` con código, `4b` sólo desde afuera) |
| `Contextos.md` | `MARCO-CONTEXTOS` | `CTX-1` pública · `CTX-2` interna entre servicios · `CTX-3` backend de app propia · `CTX-4` integración con externos |
| `Actores.md` | `MARCO-ACTORES` | Siete actores, su autoridad y la matriz de responsabilidad por decisión |

### §3.2 `FAM-FUN` — Fundamentos REST

| Documento | ID | Qué responde |
|---|---|---|
| `Que-es-REST.md` | `TEM-REST` | Las seis restricciones de Fielding (`O-01`) y la distancia con el uso corriente |
| `Modelo-de-Madurez.md` | `TEM-RMM` | Niveles 0-3 de Richardson (`O-03`); el nivel 2 como destino práctico |
| `Hipermedia.md` | `TEM-HATEOAS` | Qué promete HATEOAS, la medición de `O-04`, formatos, el `Link` de paginación |
| `REST-y-Alternativas.md` | `TEM-ALT` | REST frente a GraphQL, gRPC, tRPC, SOAP y mensajería; efecto de HTTP/2 y HTTP/3 |

Tabla de la familia: `Guides/Arquitectura/Organizacion-Estilo-Rest-API/10-Fundamentos-REST/README.md#L26-L35`.

### §3.3 `FAM-REC` — Diseño de recursos (orden deliberado: modelar → nombrar → jerarquizar → acciones)

| Documento | ID | Qué responde |
|---|---|---|
| `Modelado-de-Recursos.md` | `TEM-RECURSOS` | Qué entidades son recursos y con qué granularidad |
| `Nomenclatura-de-URIs.md` | `TEM-URI` | Sustantivo, plural, casing, idioma, IDs, barra final, extensiones |
| `Jerarquias-y-Relaciones.md` | `TEM-JERARQ` | Cuándo un recurso cuelga de otro; profundidad máxima |
| `Operaciones-No-CRUD.md` | `TEM-ACCIONES` | Dónde va «cancelar una reserva»: cuatro opciones y tabla de decisión |

Tabla: `Guides/Arquitectura/Organizacion-Estilo-Rest-API/20-Diseno-de-Recursos/README.md#L26-L34`.

### §3.4 `FAM-HTTP` — Semántica HTTP

| Documento | ID | Qué responde |
|---|---|---|
| `Metodos.md` | `TEM-METODOS` | Los ocho métodos de RFC 9110 §9.3 con sus propiedades; `PUT`/`POST`/`PATCH` |
| `Codigos-de-Estado.md` | `TEM-STATUS` | Catálogo por clase; renombres de RFC 9110; `400/422`, `401/403`, `404/403`, `409/412`, `500/503` |
| `Cabeceras-y-Negociacion.md` | `TEM-HEADERS` | Negociación, `Vary`, `Location`, `Link`, cabeceras propias, `Retry-After` |
| `Cache-y-Peticiones-Condicionales.md` | `TEM-CACHE` | RFC 9111, `ETag` fuerte/débil, `304`, por qué se usa poco |
| `Idempotencia-y-Concurrencia.md` | `TEM-IDEM` | Idempotencia de protocolo vs. de negocio, `Idempotency-Key`, `If-Match` + `412` |

Tabla: `Guides/Arquitectura/Organizacion-Estilo-Rest-API/30-Semantica-HTTP/README.md#L28-L36`.

### §3.5 `FAM-CON` — Contratos y representaciones

| Documento | ID | Qué responde |
|---|---|---|
| `Formato-y-Nomenclatura-de-Campos.md` | `TEM-CAMPOS` | Casing y tipos de los campos JSON; fechas, enums, nulos, envoltorio |
| `Colecciones-y-Paginacion.md` | `TEM-PAG` | Forma de una lista; offset vs. cursor; total |
| `Filtrado-Orden-y-Seleccion.md` | `TEM-FILTRO` | Filtros, orden y selección de campos |
| `Actualizaciones-Parciales.md` | `TEM-PATCH` | `PATCH` vs. `PUT`; JSON Patch vs. Merge Patch; el problema del nulo |
| `Manejo-de-Errores.md` | `TEM-ERR` | RFC 9457 Problem Details, modelos de la industria, validación múltiple |

Tabla: `Guides/Arquitectura/Organizacion-Estilo-Rest-API/40-Contratos-y-Representaciones/README.md#L28-L36`.

### §3.6 `FAM-EVO` — Evolución y versionado

| Documento | ID | Qué responde |
|---|---|---|
| `Estrategias-de-Versionado.md` | `TEM-VERS` | Cinco emplazamientos de la versión, contradicción `G-04`/`G-05`/`G-06`, qué usan Stripe, GitHub, Shopify, Twilio, Azure |
| `Compatibilidad-y-Cambios-Rompientes.md` | `TEM-BREAK` | Tabla cambio → ¿rompe?, casos contraintuitivos, principio de robustez |
| `Deprecacion-y-Retiro.md` | `TEM-DEPR` | Ciclo anuncio → deprecación → sunset → retiro; cabeceras `Deprecation` y `Sunset` |

Tabla: `Guides/Arquitectura/Organizacion-Estilo-Rest-API/50-Evolucion-y-Versionado/README.md#L28-L34`.

### §3.7 `FAM-ESP` — Especificación y documentación

| Documento | ID | Qué responde |
|---|---|---|
| `OpenAPI.md` | `TEM-OPENAPI` | Qué es un documento OpenAPI, versiones 3.0/3.1/3.2/4.0 y cómo lo produce ASP.NET Core |
| `Design-First-y-Code-First.md` | `TEM-DESIGNFIRST` | Escribir la especificación antes o derivarla; costos de cada camino |
| `Generacion-de-Clientes-y-Pruebas-de-Contrato.md` | `TEM-CLIENTES` | Qué se genera desde la especificación y cómo se verifica la implementación |

Tabla: `Guides/Arquitectura/Organizacion-Estilo-Rest-API/60-Especificacion-y-Documentacion/README.md#L28-L34`.

### §3.8 `FAM-SEG` — Seguridad y robustez

| Documento | ID | Qué responde |
|---|---|---|
| `Autenticacion-y-Autorizacion.md` | `TEM-AUTH` | API key, Basic, Bearer/JWT, OAuth 2.0, mTLS; roles, políticas, autorización por instancia |
| `Proteccion-de-la-Superficie.md` | `TEM-PROT` | Rate limiting (algoritmos, `503` vs. `429`, campos RateLimit), CORS, filtración de información |
| `Resiliencia-y-Reintentos.md` | `TEM-RESIL` | Reintentos seguros, backoff con jitter, circuit breaker, `Microsoft.Extensions.Http.Resilience` |

Tabla: `Guides/Arquitectura/Organizacion-Estilo-Rest-API/70-Seguridad-y-Robustez/README.md#L28-L34`. Las tres comparten una checklist de seguridad: la completa está en el anexo de `TEM-AUTH` y las otras dos la amplían (no es duplicado).

### §3.9 `FAM-NET` — Implementación en .NET

| Documento | ID | Qué responde |
|---|---|---|
| `Minimal-APIs-y-Controllers.md` | `TEM-MINIMAL` | Los dos modelos, la recomendación oficial, `MapGroup`, `TypedResults`, filtros |
| `Organizacion-del-Proyecto-API.md` | `TEM-PROYECTO` | Dónde viven los endpoints, `Program.cs`, qué genera `dotnet new webapi` |
| `Serializacion-y-Modelos.md` | `TEM-SERIAL` | System.Text.Json, `JsonSerializerDefaults.Web`, enums, fechas, DTO vs. entidad |
| `Validacion.md` | `TEM-VALID` | DataAnnotations, validación nativa de .NET 10, FluentValidation, traducción al contrato |
| `Consumo-desde-Blazor-y-MAUI.md` | `TEM-CONSUMO` | `IHttpClientFactory`, typed clients, Blazor server/WASM, MVC, MAUI; Kiota y Refit |
| `Pruebas-de-API.md` | `TEM-PRUEBAS` | `WebApplicationFactory`, niveles de prueba, caminos de error, archivos `.http` |

Tabla: `Guides/Arquitectura/Organizacion-Estilo-Rest-API/80-Implementacion-en-NET/README.md#L52-L61`.

### §3.10 `FAM-IND`, `FAM-TRA` y anexo

| Documento | ID | Qué responde |
|---|---|---|
| `90-…/Microsoft-y-Azure.md` | `TEM-GMS` | Por qué Microsoft hoy son dos guías (Azure y Graph) que se contradicen |
| `90-…/Google-AIP.md` | `TEM-GGOOGLE` | El sistema de AIPs; `name` como clave primaria |
| `90-…/Zalando-y-otras.md` | `TEM-GOTRAS` | Zalando, GOV.UK, adidas, Heroku, JSON:API; cuáles siguen vivas |
| `90-…/Comparativa-y-Criterios.md` | `TEM-GCOMP` | Tabla decisión × guía, contradicciones, cómo elegir o escribir la guía propia |
| `95-…/Arquitectura-y-REST.md` | `TEM-ARQ` | Microservicios, hexagonal, monolito, capas desde la API; patrón BFF |
| `95-…/Experiencia-del-Consumidor.md` | `TEM-DX` | DX: portal, guía de inicio, sandbox, changelog; tiempo hasta el primer `200` |
| `95-…/Spec-Driven-Development.md` | `TEM-SDD` | OpenAPI como fuente de verdad ejecutable y como insumo para un agente |
| `99-Anexos/Referencias.md` | `ANEXO-REFERENCIAS` | 131 fuentes con nivel, estado y fecha; obsoletos; advertencias; no verificadas |

Tablas: `Guides/Arquitectura/Organizacion-Estilo-Rest-API/90-Guias-de-la-Industria/README.md#L28-L35` y `Guides/Arquitectura/Organizacion-Estilo-Rest-API/95-Transversales/README.md#L26-L32`.

### §3.11 Fronteras declaradas entre documentos

Para saber cuál abrir cuando dos temas se tocan:

| Decisión | Dónde | Cita |
|---|---|---|
| Casing de segmentos de URI; filtro en ruta o en query | `TEM-URI` | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/20-Diseno-de-Recursos/README.md#L59-L62` |
| Casing de campos JSON y de parámetros de query | `TEM-CAMPOS` | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/20-Diseno-de-Recursos/README.md#L60-L61` |
| Sintaxis del filtro / forma de la colección / su paginación | `TEM-FILTRO` / `TEM-RECURSOS` / `TEM-PAG` | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/20-Diseno-de-Recursos/README.md#L63-L65` |
| Qué significa `429` / cómo se dimensiona el límite | `TEM-STATUS` / `TEM-PROT` | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/30-Semantica-HTTP/README.md#L66` |
| Validación como mecánica / como frontera de seguridad | `TEM-VALID` / `TEM-PROT` | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/70-Seguridad-y-Robustez/README.md#L65` |
| Idempotencia / si un reintento es seguro | `TEM-IDEM` / `TEM-RESIL` (depende del primero) | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/70-Seguridad-y-Robustez/README.md#L67` |
| Minimal APIs vs. controllers | `TEM-MINIMAL` (contrato) y `TEM-ENDP` de la guía de código (organización): duplicación deliberada y declarada | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/80-Implementacion-en-NET/README.md#L96` |

## §4 Marco de lectura propio del dominio

### §4.1 Escenarios × contextos (resumen)

| | `ESC-1` nueva | `ESC-2` migración | `ESC-3` evolución | `ESC-4` evaluación |
|---|---|---|---|---|
| Riesgo dominante | Sobrediseñar o postergar lo caro | Filtrar el modelo interno | Romper consumidores en silencio | Dar por cierto lo inferido |
| Artefacto de salida | OpenAPI revisada | Mapa recurso ↔ sistema | Política de versionado y deprecación | Informe del contrato observado |
| Conduce | `ACT-01` | `ACT-01` + `ACT-05` | `ACT-06` + `ACT-01` | `ACT-04` o `ACT-03` |

Fuente: `Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Escenarios.md#L114-L122`.

| | `CTX-1` pública | `CTX-2` interna | `CTX-3` app propia | `CTX-4` integración |
|---|---|---|---|---|
| Cambio rompiente | Versión nueva + deprecación | Coordinable | Web sí, móvil no | No se decide de este lado |
| OpenAPI | Es el producto | Genera clientes y pruebas | Genera el cliente tipado | Se consume la del proveedor |
| Versionado | Explícito y publicado | Ligero o ninguno | Explícito si hay clientes instalados | Impuesto |
| Rate limiting | Necesario y publicado | Por protección | Poco relevante | Se lo padece |

Fuente: `Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Contextos.md#L107-L117`. Actores y su autoridad (`ACT-07` seguridad y operaciones tiene veto): `Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Actores.md#L24-L34`. Los contextos de esta guía **no coinciden** con los de otras guías de la serie: el mismo `CTX-1` significa cosas distintas en cada una (lo advierte la guía de despliegue; ver 02 y ver 14).

### §4.2 Fuentes: cinco prefijos sobre cuatro niveles

El anexo proyecta los cuatro niveles de autoridad sobre cinco prefijos (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/99-Anexos/Referencias.md#L24-L36`). Cantidades contadas con grep sobre las filas del anexo:

| Prefijo | Qué agrupa | Fuerza | Filas |
|---|---|---|---:|
| `N-xx` | RFC, OpenAPI, OASIS, Microsoft Learn | Estándar; se cita con sección | 83 |
| `G-xx` | Guías de Microsoft (Azure, Graph), Google, Zalando, GOV.UK, adidas, Heroku | Vale para quien la adopta | 8 |
| `F-xx` | Drafts IETF, specs comunitarias, paquetes no Microsoft | No obliga; requiere evidencia `P` | 24 |
| `O-xx` | Fielding, Fowler, Neumann et al., Winand, MDN, gRPC | Origen de un concepto, no autoridad | 7 |
| `P-xx` | Stripe, GitHub, Shopify, Twilio, GraphQL | Prueba de qué se hace, no de qué corresponde | 9 |

`FAM-NET` agrega su propia escala de tres niveles para .NET: (a) prescripción normativa de Microsoft · (b) default de plantilla · (c) convención de comunidad (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/80-Implementacion-en-NET/README.md#L36-L48`). Confundir (b) con (a) es «la plantilla lo hace así, entonces es lo correcto».

### §4.3 Dónde hay norma y dónde no

La guía no arbitra por autoridad cuando no hay norma: explica qué problema resolvía cada organización.

| Materia | ¿Norma? | Cita |
|---|---|---|
| Semántica HTTP (métodos, códigos, caché, condicionales) | Sí: la familia con más respaldo normativo (RFC 9110/9111, `N-01`/`N-02`) | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/30-Semantica-HTTP/README.md#L20` |
| `Idempotency-Key` y campos `RateLimit` | Aparentan estándar y no lo tienen (drafts `F-01`, `F-02`) | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/30-Semantica-HTTP/README.md#L76` |
| Errores y modificación parcial | Sí: RFC 9457 (`N-04`); RFC 5789, 6902 y 7396 (`N-05`..`N-07`) | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/40-Contratos-y-Representaciones/README.md#L24` |
| Casing de campos JSON | No: Microsoft exige `camelCase` (`G-01`, `G-02`), Zalando `snake_case` («never camelCase», regla 118) | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/40-Contratos-y-Representaciones/README.md#L24` |
| URIs y recursos | Casi nada: RFC 3986 (`N-08`) fija la sintaxis, no plural ni casing | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/20-Diseno-de-Recursos/README.md#L22` |
| Versionado | No: ningún RFC; `N-60` enumera cinco enfoques y no prescribe ninguno; las guías se contradicen | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/50-Evolucion-y-Versionado/README.md#L110-L112` |

## §5 Conceptos y decisiones clave

Columna «Nivel»: N normativo · G guía de organización · F de facto · C criterio propio («esta guía recomienda»).

### §5.1 Fundamentos

| Tema | Posición de la guía | Nivel | Cita |
|---|---|---|---|
| Uso de «REST» | Acepción corriente; «REST según Fielding» cuando la distinción importa | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/10-Fundamentos-REST/README.md#L83-L85` |
| Cumplimiento de restricciones | No puntuarlo como nota | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/10-Fundamentos-REST/Que-es-REST.md#L152` |
| Madurez | Fijar el nivel objetivo para lo nuevo; en evaluación, registrar el nivel por endpoint | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/10-Fundamentos-REST/Modelo-de-Madurez.md#L134-L144` |
| Hipermedia | `Link` (RFC 8288, `N-10`) en `CTX-1` con clientes genéricos; «emitir enlaces sin exigirlos» | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/10-Fundamentos-REST/Hipermedia.md#L120-L148` |
| Estilo | Uno por defecto para todo el sistema, excepciones justificadas | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/10-Fundamentos-REST/REST-y-Alternativas.md#L232-L234` |

### §5.2 Recursos y URIs

| Tema | Posición | Nivel | Cita |
|---|---|---|---|
| Plural en colecciones | Plural (tres de cuatro guías mayores) | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/20-Diseno-de-Recursos/Nomenclatura-de-URIs.md#L112` |
| Casing de segmentos | `kebab-case` | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/20-Diseno-de-Recursos/Nomenclatura-de-URIs.md#L134` |
| Identificadores | Opacos y no secuenciales en `CTX-1` (y en `CTX-2`/`CTX-3` si el recurso es de un usuario) | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/20-Diseno-de-Recursos/Nomenclatura-de-URIs.md#L172` |
| Profundidad | Dos colecciones como norma, tres como excepción | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/20-Diseno-de-Recursos/Jerarquias-y-Relaciones.md#L128` |
| Barra final | Sin barra como canónica, `301` desde la otra | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/20-Diseno-de-Recursos/Nomenclatura-de-URIs.md#L200` |
| Extensiones (`.json`, `.pdf`) | No usarlas; negociar con `Accept`, salvo descargas para navegador | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/20-Diseno-de-Recursos/Nomenclatura-de-URIs.md#L210` |
| Convención heredada mala | Mantenerla; cambiarla sólo en versión mayor | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/20-Diseno-de-Recursos/Nomenclatura-de-URIs.md#L284` |
| Hijo de padre ajeno | `404`, con validación de la cadena completa probada | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/20-Diseno-de-Recursos/Jerarquias-y-Relaciones.md#L144` |
| Operaciones no CRUD | Orden: descubrir el recurso que falta → subrecurso de acción → recurso de proceso → `PATCH` de estado; presupuesto de verbos de un dígito | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/20-Diseno-de-Recursos/Operaciones-No-CRUD.md#L216-L239` |

### §5.3 Semántica HTTP

| Tema | Posición | Nivel | Cita |
|---|---|---|---|
| Respuesta tras escritura | `200` con recurso en `CTX-1`/`CTX-3`; `204` admisible en `CTX-2` | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/30-Semantica-HTTP/Codigos-de-Estado.md#L171` |
| `404` vs. `403` ante falta de permiso | Política por superficie, documentada: `404` uniforme si los IDs son adivinables y el recurso sensible (`CTX-1`); `403` uniforme si los IDs no son enumerables | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/30-Semantica-HTTP/Codigos-de-Estado.md#L297` |
| `DELETE` de lo inexistente | `404` en `CTX-1`; `204` si el consumidor reintenta automáticamente | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/30-Semantica-HTTP/Metodos.md#L100` |
| Cabeceras propias | Sin prefijo `X-`; prefijo de organización si hay riesgo de colisión | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/30-Semantica-HTTP/Cabeceras-y-Negociacion.md#L203` |
| `429` | No está en RFC 9110: lo define RFC 6585 (`N-03`) | N | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/99-Anexos/Referencias.md#L415` |
| `Idempotency-Key` | Convención de facto: el draft IETF (`F-01`) expiró sin llegar a RFC | F | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/99-Anexos/Referencias.md#L419` |

### §5.4 Contratos y representaciones

| Tema | Posición | Nivel | Cita |
|---|---|---|---|
| Casing de campos JSON | `camelCase` en APIs ASP.NET Core; decidir por API, no por campo | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/40-Contratos-y-Representaciones/Formato-y-Nomenclatura-de-Campos.md#L87-L198` |
| Enums en el contrato | Cadenas, no números | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/40-Contratos-y-Representaciones/Formato-y-Nomenclatura-de-Campos.md#L150` |
| Envoltorio | Recurso individual sin envoltorio; colección como objeto | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/40-Contratos-y-Representaciones/Formato-y-Nomenclatura-de-Campos.md#L186` |
| Colección | Objeto con miembro de elementos y de navegación; nada de array desnudo | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/40-Contratos-y-Representaciones/Colecciones-y-Paginacion.md#L60` |
| Navegación | Cuerpo para consumo programático; `Link` cuando el cliente lo interpreta | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/40-Contratos-y-Representaciones/Colecciones-y-Paginacion.md#L140` |
| Total | No por defecto; `has_more` o equivalente | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/40-Contratos-y-Representaciones/Colecciones-y-Paginacion.md#L152` |
| Paginación | Cursor («la forma que esta guía recomienda») | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/40-Contratos-y-Representaciones/Colecciones-y-Paginacion.md#L199` |
| Ausente vs. `null` | Ausente = «no aplica o no se solicitó»; `null` = «aplica y no tiene valor»; fijar la semántica y documentarla | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/40-Contratos-y-Representaciones/Formato-y-Nomenclatura-de-Campos.md#L156` |
| Filtros y orden | Parámetros con nombre propio primero; sintaxis de orden de JSON:API (`orden=-inicio,id`); campos filtrables como conjunto cerrado (lo no admitido, `400` con la lista de admitidos); cambiar el filtro invalida el cursor (`400`); el ID se devuelve siempre | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/40-Contratos-y-Representaciones/Filtrado-Orden-y-Seleccion.md#L100-L122` |
| Modificación | `PATCH` como verbo de modificación; `PUT` sólo cuando el reemplazo es lo que se quiere | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/40-Contratos-y-Representaciones/Actualizaciones-Parciales.md#L57` |
| Errores | RFC 9457 (`N-04`) con extensiones; código estable por error; `pointer` para cuerpos | N + C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/40-Contratos-y-Representaciones/Manejo-de-Errores.md#L128-L146` |
| Identificador de correlación | En todo `5xx` y en los `4xx` no evidentes | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/40-Contratos-y-Representaciones/Manejo-de-Errores.md#L190` |

### §5.5 Evolución y versionado

| Tema | Posición | Nivel | Cita |
|---|---|---|---|
| Cuánto versionar en `ESC-1` | Decidir y documentar la estrategia; implementar el mínimo (v1 visible) | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/50-Evolucion-y-Versionado/Estrategias-de-Versionado.md#L54` |
| Alcance | Versionado global; superficie separable = otra API | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/50-Evolucion-y-Versionado/Estrategias-de-Versionado.md#L227` |
| Orden por defecto | Explícito y documentado siempre | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/50-Evolucion-y-Versionado/Compatibilidad-y-Cambios-Rompientes.md#L229` |
| Campo desconocido (Postel revisado por RFC 9413, `N-14`, Informational) | Servidor: rechazo estricto (`400`) en `CTX-2`, tolerancia declarada en `CTX-1`. Cliente: «tolerar y registrar» | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/50-Evolucion-y-Versionado/Compatibilidad-y-Cambios-Rompientes.md#L264-L266` |
| `Deprecation` + `Sunset` | Emitir ambas aunque ningún consumidor las lea | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/50-Evolucion-y-Versionado/Deprecacion-y-Retiro.md#L147` |
| Ventanas | Más conservador con un campo deprecado que con una versión | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/50-Evolucion-y-Versionado/Deprecacion-y-Retiro.md#L207` |

Los cinco emplazamientos de la versión (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/50-Evolucion-y-Versionado/Estrategias-de-Versionado.md#L158-L166`):

| Opción | Ejemplo | Quién la prescribe | Quién la usa |
|---|---|---|---|
| Segmento de ruta | `/v1/salas` | Google AIP-185 (MUST), GOV.UK, Graph | Shopify (con fecha), Twilio (congelada) |
| Query string | `?api-version=2026-04-01` | Azure (MUST) | Azure |
| Cabecera propia | `X-GitHub-Api-Version` | Ninguna guía verificada | Stripe, GitHub |
| Media type | `Accept: application/vnd.x.v2+json` | Zalando (MUST, regla 114), Heroku | Ninguna de las cinco plataformas |
| Fecha | `2026-06-24.dahlia` | Azure (en query) | Stripe, GitHub, Shopify |

### §5.6 Especificación, seguridad y DX

| Tema | Posición | Nivel | Cita |
|---|---|---|---|
| Versión de OpenAPI | 3.1 como objetivo actual; 3.2 cuando .NET 11 llegue a GA; 4.0 «Moonwalk» sin base para planificar | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/60-Especificacion-y-Documentacion/OpenAPI.md#L235` |
| Operación especificada | Sólo si declara al menos una respuesta de error | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/60-Especificacion-y-Documentacion/OpenAPI.md#L417` |
| Design/code-first en `CTX-2` | Code-first con el documento emitido en el build, versionado y con diff revisado | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/60-Especificacion-y-Documentacion/Design-First-y-Code-First.md#L118` |
| Cliente generado | Generarlo una vez antes de implementar, sólo para mirarlo | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/60-Especificacion-y-Documentacion/Generacion-de-Clientes-y-Pruebas-de-Contrato.md#L56` |
| API key | Sólo servicio a servicio con permisos gruesos y rotación prevista | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/70-Seguridad-y-Robustez/Autenticacion-y-Autorizacion.md#L60` |
| Autorización | Exigir por defecto y eximir explícitamente | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/70-Seguridad-y-Robustez/Autenticacion-y-Autorizacion.md#L356` |
| Límites en `CTX-1` | Comunicarlos, elegir cabeceras sabiendo su estatus, documentar | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/70-Seguridad-y-Robustez/Proteccion-de-la-Superficie.md#L104` |
| Indicador de DX | Tiempo hasta ver un `200`; guía de inicio escrita antes del primer endpoint y validada por `ACT-03` | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/95-Transversales/Experiencia-del-Consumidor.md#L106-L157` |
| Agentes | Toda afirmación normativa con su nivel; diff automático de especificación en CI con decisión humana ante lo rompiente | C | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/95-Transversales/Spec-Driven-Development.md#L154-L190` |

## §6 Guías de la industria: dónde chocan

Tabla completa (decisión × siete guías) en `Guides/Arquitectura/Organizacion-Estilo-Rest-API/90-Guias-de-la-Industria/Comparativa-y-Criterios.md#L50-L68`; verificada al 2026-07-20.

| Decisión | Azure `G-01` | Graph `G-02` | Google `G-04` | Zalando `G-05` |
|---|---|---|---|---|
| Casing JSON | `camelCase` | `lowerCamelCase` (MUST) | `lower_snake_case` en protobuf; JSON no especificado | `snake_case` (MUST 118) |
| Versión | Query `api-version` con fecha | `v1.0` y `beta` en el path | `v1` en el path (MUST) | MUST NOT en URL; media type |
| Paginación | `value` + `nextLink` | `nextLink` (MUST) | `page_size`/`page_token`, tokens opacos | Cursor (SHOULD) |
| Error | `{"error":{…}}` + `x-ms-error-code` | `{"error":{code,message,target}}` | `google.rpc.Status` + `ErrorInfo` | problem+json (MUST 176) |
| Actualización | — | MUST NOT `PUT` | SHOULD `PATCH` | — |

- La guía original de Microsoft está **deprecada** (remoción declarada 2024-07-01) y la reemplazan Azure y Graph, que se contradicen entre sí (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/99-Anexos/Referencias.md#L403`).
- Contradicción tácita de fondo: todas las guías corporativas apuntan al nivel 2, no al 3 (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/10-Fundamentos-REST/README.md#L67`).
- Criterio para tomar partes de una guía: sólo si se puede explicar qué hace sin mencionar lo descartado (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/90-Guias-de-la-Industria/Comparativa-y-Criterios.md#L357`).
- Para `ESC-1`: determinar el contexto, elegir guía, decidir explícitamente los cinco puntos en conflicto (casing, versión, paginación, error, identificador), escribir la guía propia y montar el linter antes del primer endpoint (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/90-Guias-de-la-Industria/Comparativa-y-Criterios.md#L132`).

## §7 Implementación en ASP.NET Core (.NET 10)

Los siete hechos que, según la guía, «gobiernan la familia» (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/80-Implementacion-en-NET/README.md#L100-L110`):

| # | Hecho verificado | Contra qué creencia | Dónde se desarrolla |
|---|---|---|---|
| 1 | Microsoft recomienda **Minimal APIs** para proyectos nuevos (`N-24`) | «Minimal para demos, controllers para producción» | `TEM-MINIMAL` |
| 2 | La validación nativa de .NET 10 llegó a Minimal APIs y Blazor, **no a MVC** (`N-35`) | Controllers = más maduros | `TEM-VALID` |
| 3 | ASP.NET Core **no implementa RFC 9457**; su documentación mezcla RFC 7807, 9457 y 9110 (`N-63` abierto) | «ProblemDetails = RFC 9457» | `TEM-ERR` |
| 4 | Las plantillas de .NET 10 **no traen UI de OpenAPI**: sólo `AddOpenApi()` + `MapOpenApi()` en desarrollo | «Viene con Swagger UI» | `TEM-OPENAPI`, `TEM-PROYECTO` |
| 5 | `camelCase` es default de ASP.NET Core, no de System.Text.Json; `JsonSerializerDefaults.Web` implica cuatro cosas | «STJ es camelCase» | `TEM-SERIAL` |
| 6 | El rate limiter nativo rechaza con **`503`**, no `429` (`N-43`) | «Devuelve 429» | `TEM-PROT` |
| 7 | `Asp.Versioning` no es producto de Microsoft aunque vive en `github.com/dotnet/` | «Es oficial» | `TEM-VERS` |

Evidencia del 1: los títulos literales de la documentación oficial (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/80-Implementacion-en-NET/Minimal-APIs-y-Controllers.md#L56`). Evidencia del 6: cita literal de `N-43` (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/70-Seguridad-y-Robustez/Proteccion-de-la-Superficie.md#L75-L79`).

Otras decisiones .NET (criterio propio en las cuatro primeras filas; las dos últimas son hechos verificados):

| Tema | Posición | Cita |
|---|---|---|
| Enums | Como string en toda API que cruce un límite de despliegue | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/80-Implementacion-en-NET/Serializacion-y-Modelos.md#L113` |
| Fechas | `DateTimeOffset` sobre `DateTime` en el contrato | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/80-Implementacion-en-NET/Serializacion-y-Modelos.md#L156` |
| Mapeo DTO | A mano o proyección; mapeador automático sólo si la cantidad de tipos lo justifica | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/80-Implementacion-en-NET/Serializacion-y-Modelos.md#L202` |
| Consumo | Typed clients por defecto | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/80-Implementacion-en-NET/Consumo-desde-Blazor-y-MAUI.md#L58` |
| Pruebas | `WebApplicationFactory<TEntryPoint>` (`Microsoft.AspNetCore.Mvc.Testing`) como herramienta de primera parte | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/80-Implementacion-en-NET/Pruebas-de-API.md#L20` |
| Paquetes deprecados | `Microsoft.AspNetCore.Mvc.Versioning` (`F-10`) deprecado en NuGet desde agosto de 2022 (sigue como `Asp.Versioning`, `F-09`); `Microsoft.Extensions.Http.Polly` deprecado según `N-52` (→ `Microsoft.Extensions.Http.Resilience`), aunque sigue recibiendo servicing | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/99-Anexos/Referencias.md#L405` |

Más creencias que el anexo desmiente (§7 «Advertencias de estado» del anexo, una por párrafo):

| Creencia corriente | Lo que verificó la guía | Cita |
|---|---|---|
| Swashbuckle está muerto | Lo sacaron de la plantilla (`N-62`), pero está activo y soporta `net10.0` (`F-07`) | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/99-Anexos/Referencias.md#L439` |
| Con `Asp.Versioning`, `NewApiVersionSet()` | En Minimal APIs es `NewVersionedApi()` | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/99-Anexos/Referencias.md#L453` |
| NSwag está abandonado | Activo (`F-24`) | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/99-Anexos/Referencias.md#L455` |
| FluentValidation cambió de licencia | Falso: sigue Apache-2.0; la que cambió fue Fluent Assertions. Su riesgo es de *bus factor* | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/99-Anexos/Referencias.md#L463` |
| `IExceptionHandler` loguea igual en .NET 10 | Suprime los diagnósticos de las excepciones manejadas; se restablece con `ExceptionHandlerOptions.SuppressDiagnosticsCallback` (`N-29`) | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/99-Anexos/Referencias.md#L465` |
| Las cabeceras `X-RateLimit-*` son el estándar | `F-02` es un Internet-Draft con dos campos, `RateLimit-Policy` y `RateLimit` | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/99-Anexos/Referencias.md#L417` |
| `Sunset` y `Deprecation` pesan igual | `Sunset` (RFC 8594, `N-13`) es Informational; `Deprecation` (RFC 9745, `N-12`) es Proposed Standard, con otro formato | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/99-Anexos/Referencias.md#L421` |
| OData 4.02, Hydra «del W3C», OpenAPI 4.0 | Ninguno es especificación aprobada o publicada (`F-05`, `F-20`, `F-06`) | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/99-Anexos/Referencias.md#L425-L435` |
| GraphQL exige `200` con `errors` | Ninguna especificación de GraphQL lo prescribe | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/99-Anexos/Referencias.md#L427` |


## §8 Ejemplos, fichas y cómo se usan

No hay laboratorio ni proyecto compilable: los ejemplos son HTTP crudo y C# dentro de los documentos, siempre sobre el dominio de reservas, con las cabeceras que el ejemplo demuestra y nada más (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Convenciones.md#L109-L127`).

Casi todo documento cierra con un anexo práctico (45 secciones de anexo, contadas con grep). Los más útiles para producir un artefacto:

| Para producir… | Anexo |
|---|---|
| La guía de convenciones de una organización | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/90-Guias-de-la-Industria/Comparativa-y-Criterios.md#L435-L502` |
| Una política de versionado | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/50-Evolucion-y-Versionado/Estrategias-de-Versionado.md#L369-L416` |
| El plan de deprecación | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/50-Evolucion-y-Versionado/Deprecacion-y-Retiro.md#L296` |
| La revisión de un cambio rompiente | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/50-Evolucion-y-Versionado/Compatibilidad-y-Cambios-Rompientes.md#L366` |
| El catálogo de tipos de problema (errores) | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/40-Contratos-y-Representaciones/Manejo-de-Errores.md#L513` |
| La checklist de seguridad que firma `ACT-07` | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/70-Seguridad-y-Robustez/Autenticacion-y-Autorizacion.md#L480` |
| La política de códigos de estado | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/30-Semantica-HTTP/Codigos-de-Estado.md#L586` |
| Una especificación lista para un agente | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/95-Transversales/Spec-Driven-Development.md#L387` |
| La decisión de una operación no CRUD | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/20-Diseno-de-Recursos/Operaciones-No-CRUD.md#L553` |
| La ubicación de una API ajena en la escala de madurez | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/10-Fundamentos-REST/Modelo-de-Madurez.md#L359` |
| La ficha de ubicación (escenario) | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Escenarios.md#L168` |
| La evaluación de una prescripción ajena | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/90-Guias-de-la-Industria/Comparativa-y-Criterios.md#L504` |

Uso típico: ubicar escenario y contexto con las fichas del marco, recorrer la familia en el orden de su README y completar el anexo del documento. Para `ESC-4` (auditoría), el criterio de evaluación de `TEM-GCOMP` y la ficha de madurez por endpoint.

## §9 Relaciones con otros índices

| Índice | Relación |
|---|---|
| ver 03 | Guía hermana «Organización y estilo de patrones de código»: microservicios, criterios de partición, modelos de capas y `TEM-ENDP` (Minimal vs. controllers desde el código). Esta guía vuelve sobre Minimal APIs como excepción deliberada, desde el contrato HTTP (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Convenciones.md#L159-L161`) |
| ver 01 | Guía de documentación técnica (`Creacion-Guias-Tecnicas`): modelos de arquitectura (`ARQ-INDICE`), `DOC-UX`, `DOC-SDD`, `API-Specification`, `Integration-Guide`, `Change-Log`; `FAM-TRA` aporta la lectura desde la superficie HTTP (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/95-Transversales/README.md#L72-L84`) |
| ver 10 | SDD y agentes en general; `TEM-SDD` es el caso particular de contrato OpenAPI |
| ver 05 | Arquitectura .NET y su laboratorio (contexto de plataforma; esta guía no remite a él por enlace) |
| ver 07 | Pruebas E2E; aquí sólo pruebas de API con `WebApplicationFactory` y pruebas de contrato |
| ver 11 | UX y seguridad en general; aquí sólo la DX del consumidor y la seguridad de la superficie HTTP. La `UX-UI-Guide` tiene su propia sección «Developer Experience en REST APIs» (§10 y §B.6) sin enlace hacia esta guía ni niveles de autoridad |
| ver 02 | Guía del informe de solución y despliegue: contrasta sus `CTX-` con los de esta guía y la enlaza con una ruta rota (§10.2) |
| ver 14 | Frontmatter, niveles de autoridad, prefijos de ID y glosario entre guías |
| ver 00 | Mapa general del repositorio |

## §10 Hallazgos del dominio

### §10.1 Enlaces relativos rotos (comprobado)

Método: script Python que extrae cada `](destino)` no-URL de los 56 archivos y prueba `os.path.exists` sobre la ruta resuelta en la copia de `ed622b1` (re-medido en la verificación: mismas cifras). Resultado: **644 enlaces relativos, 54 que no resuelven, en 26 archivos**, de los cuales 3 son falsos positivos (la expresión regular de AIP-122 `[a-z0-9-]{0,61}[a-z0-9]` en `Modelado-de-Recursos.md`, `Nomenclatura-de-URIs.md` y `Google-AIP.md`). Quedan **51 rotos reales**:

| Causa | Cantidad | Ejemplo | Arreglo comprobado |
|---|---:|---|---|
| Enlace a la guía de documentación técnica con la ruta anterior a `82b2fe1` (`../../Documentacion-Tecnica/…`): 1 en `Convenciones.md`, 3 en `95-…/README.md`, 4 en `Arquitectura-y-REST.md`, 5 en `Spec-Driven-Development.md`, 8 en `Experiencia-del-Consumidor.md` | 21 | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/95-Transversales/Spec-Driven-Development.md#L22` | Los 9 destinos distintos existen en `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/…` (desde un tema: `../../../Documentacion-Tecnica/Creacion-Guias-Tecnicas/…`) |
| Nombre de archivo interno que nunca existió en la historia del repo (rotos desde que la guía entró en `f94a981`) | 28 | `Clientes-y-Pruebas-de-Contrato.md` (×5), `Proteccion-y-Limites.md` (×5), `Serializacion-Con-System-Text-Json.md` (×5), `Serializacion.md`, `Consumo-de-APIs.md`, `Resiliencia.md`, `Comparativa.md` (×2 c/u), `Deprecacion.md`, `Diseno-Primero.md`, `Especificacion-OpenAPI.md`, `Experiencia-del-Desarrollador.md`, `Errores-y-Problem-Details.md` (×1 c/u) | Equivalentes obvios: `Generacion-de-Clientes-y-Pruebas-de-Contrato`, `Proteccion-de-la-Superficie`, `Serializacion-y-Modelos`, `Consumo-desde-Blazor-y-MAUI`, `Resiliencia-y-Reintentos`, `Comparativa-y-Criterios`, `Deprecacion-y-Retiro`, `Design-First-y-Code-First`, `OpenAPI`, `Experiencia-del-Consumidor`; `70-…/Errores-y-Problem-Details.md` probablemente apunta a `40-…/Manejo-de-Errores` (sin verificar la intención) |
| Anexo que no existe | 2 | `Glosario.md` en `Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Convenciones.md#L133`; `Listas-de-Verificacion.md` en `Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Escenarios.md#L98` | Crear los anexos o quitar el enlace |

Ejemplos con línea: `Guides/Arquitectura/Organizacion-Estilo-Rest-API/30-Semantica-HTTP/README.md#L66` (`Proteccion-y-Limites.md`), `Guides/Arquitectura/Organizacion-Estilo-Rest-API/10-Fundamentos-REST/REST-y-Alternativas.md#L379` (`70-…/Errores-y-Problem-Details.md`), `Guides/Arquitectura/Organizacion-Estilo-Rest-API/50-Evolucion-y-Versionado/README.md#L80-L82`. Los enlaces a la guía hermana de código (`../../Organizacion-Estilo-Patrones-Codigo/…`) **sí** resuelven.

### §10.2 Piezas de entrada ausentes

- `README.md` de la raíz de la guía: **0 bytes** (confirmado con `git cat-file -s` en `ed622b1`). La guía hermana de código tiene README de 159 líneas y `01-Mapa-Conceptual/Mapa-Conceptual.md`; esta no tiene ninguno de los dos.
- `MAPA-CONCEPTUAL` figura en `traces` de 8 documentos (por ejemplo `Guides/Arquitectura/Organizacion-Estilo-Rest-API/10-Fundamentos-REST/README.md#L11`) sin documento con ese `doc_id`.
- `ANEXO-GLOSARIO` se cita en las convenciones como tabla de términos y ejemplo de prefijo (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Convenciones.md#L35`), pero `99-Anexos/` sólo tiene `Referencias.md`.
- `00-Marco-de-Referencia/` es la única carpeta sin README de familia.
- Enlace entrante roto: la guía de despliegue apunta a `../../Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Contextos.md` (le falta `Arquitectura/`) desde `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Contextos.md#L144`; es el único documento de fuera que enlaza esta guía (grep por el nombre de la carpeta).
- Ni el `README.md` ni el `CHANGELOG.md` ni el `AGENTS.md` de la raíz del repo nombran la guía (grep sin resultados); `Guides/README.md` sólo enlaza la carpeta `Arquitectura/` (`Guides/README.md#L24`), que no tiene README propio: se llega a la guía navegando carpetas.

### §10.3 Inconsistencias internas menores

- Prefijos de fuente: las convenciones enumeran cuatro (`N`, `F`, `O`, `P`) (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Convenciones.md#L37`), pero el anexo y todas las familias usan cinco, con `G-xx` para guías de organización (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/99-Anexos/Referencias.md#L24-L36`).
- Numeración de secciones: seis temas (los tres de `FAM-EVO` y los tres de `FAM-ESP`) usan «## 1. Resumen ejecutivo…»; los demás, encabezados sin número. No afecta el contenido.

### §10.4 Vigencia

- La guía fecha todo al 2026-07-20. Afirma que .NET 8 y .NET 9 terminan soporte el 2026-11-10 «a cuatro meses» y que .NET 11 (Preview 6) tendría GA en noviembre de 2026 (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/80-Implementacion-en-NET/README.md#L28-L30`). A la fecha de este índice (2026-12-10) ambas fechas ya pasaron: el fin de soporte de .NET 8/9 debería estar consumado y la GA de .NET 11 publicada (sin verificar). Lo afectado: el contraste .NET 11 en `FAM-NET`, la recomendación de OpenAPI 3.2 en `TEM-OPENAPI` y la tabla de versiones del anexo (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/99-Anexos/Referencias.md#L192-L201`).
- Sin cambios de contenido desde que entró al repo (`f94a981`): `82b2fe1` sólo movió la carpeta, y con ella también la guía de documentación técnica (de `Guides/Documentacion-Tecnica/` a `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/`), lo que rompió los 21 enlaces cruzados de §10.1 (comprobado en el árbol de `82b2fe1^`).
- El anexo fecha también el draft de los campos RateLimit (`F-02`): «activo (2026-05-23), expira 2026-11-24», otra fecha ya vencida al 2026-12-10 (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/99-Anexos/Referencias.md#L295`).
- El anexo aísla lo no verificado en su sección 8 y prohíbe citarlo (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/99-Anexos/Referencias.md#L471-L473`).

## §11 Para la pregunta X, leé la fuente Y

| Pregunta | Abrí |
|---|---|
| ¿Esto es «RESTful»? ¿Qué nivel de madurez tiene? | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/10-Fundamentos-REST/Que-es-REST.md` · `Guides/Arquitectura/Organizacion-Estilo-Rest-API/10-Fundamentos-REST/Modelo-de-Madurez.md` |
| ¿REST, GraphQL, gRPC o mensajería? | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/10-Fundamentos-REST/REST-y-Alternativas.md` |
| ¿Cómo nombro rutas, plural, casing, IDs? | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/20-Diseno-de-Recursos/Nomenclatura-de-URIs.md` |
| ¿Anido o no? ¿Cuántos niveles? | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/20-Diseno-de-Recursos/Jerarquias-y-Relaciones.md` |
| ¿Dónde pongo «cancelar», «aprobar»? | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/20-Diseno-de-Recursos/Operaciones-No-CRUD.md` |
| ¿`PUT`, `POST` o `PATCH`? | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/30-Semantica-HTTP/Metodos.md` · `Guides/Arquitectura/Organizacion-Estilo-Rest-API/40-Contratos-y-Representaciones/Actualizaciones-Parciales.md` |
| ¿Qué código de estado devuelvo? | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/30-Semantica-HTTP/Codigos-de-Estado.md` (anexo L586) |
| ¿ETag, caché, `304`, `If-Match`? | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/30-Semantica-HTTP/Cache-y-Peticiones-Condicionales.md` · `Guides/Arquitectura/Organizacion-Estilo-Rest-API/30-Semantica-HTTP/Idempotencia-y-Concurrencia.md` |
| ¿Cómo hago reintentos seguros e `Idempotency-Key`? | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/30-Semantica-HTTP/Idempotencia-y-Concurrencia.md` · `Guides/Arquitectura/Organizacion-Estilo-Rest-API/70-Seguridad-y-Robustez/Resiliencia-y-Reintentos.md` |
| ¿Cómo pagino, filtro y ordeno? | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/40-Contratos-y-Representaciones/Colecciones-y-Paginacion.md` · `Guides/Arquitectura/Organizacion-Estilo-Rest-API/40-Contratos-y-Representaciones/Filtrado-Orden-y-Seleccion.md` |
| ¿Qué forma tiene un error? Problem Details | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/40-Contratos-y-Representaciones/Manejo-de-Errores.md` |
| ¿`camelCase` o `snake_case`? Fechas, enums, nulos | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/40-Contratos-y-Representaciones/Formato-y-Nomenclatura-de-Campos.md` · `Guides/Arquitectura/Organizacion-Estilo-Rest-API/80-Implementacion-en-NET/Serializacion-y-Modelos.md` |
| ¿Dónde va la versión? ¿Esto rompe? | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/50-Evolucion-y-Versionado/Estrategias-de-Versionado.md` · `Guides/Arquitectura/Organizacion-Estilo-Rest-API/50-Evolucion-y-Versionado/Compatibilidad-y-Cambios-Rompientes.md` |
| ¿Cómo deprecar y retirar? | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/50-Evolucion-y-Versionado/Deprecacion-y-Retiro.md` |
| ¿Qué versión de OpenAPI? ¿Design-first? | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/60-Especificacion-y-Documentacion/OpenAPI.md` · `Guides/Arquitectura/Organizacion-Estilo-Rest-API/60-Especificacion-y-Documentacion/Design-First-y-Code-First.md` |
| ¿Kiota, NSwag, Refit? ¿Pruebas de contrato? | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/60-Especificacion-y-Documentacion/Generacion-de-Clientes-y-Pruebas-de-Contrato.md` |
| ¿API key, JWT u OAuth? ¿Autorización por recurso? | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/70-Seguridad-y-Robustez/Autenticacion-y-Autorizacion.md` |
| ¿Rate limiting, CORS, `429`? | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/70-Seguridad-y-Robustez/Proteccion-de-la-Superficie.md` |
| ¿Minimal APIs o controllers? | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/80-Implementacion-en-NET/Minimal-APIs-y-Controllers.md` |
| ¿Cómo organizo el proyecto y `Program.cs`? | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/80-Implementacion-en-NET/Organizacion-del-Proyecto-API.md` |
| ¿Dónde y cómo valido? | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/80-Implementacion-en-NET/Validacion.md` |
| ¿Cómo consumo desde Blazor, MVC o MAUI? | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/80-Implementacion-en-NET/Consumo-desde-Blazor-y-MAUI.md` |
| ¿Cómo pruebo la API? | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/80-Implementacion-en-NET/Pruebas-de-API.md` |
| ¿Qué dice Microsoft, Google o Zalando? ¿Cuál adopto? | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/90-Guias-de-la-Industria/Comparativa-y-Criterios.md` (y los tres documentos de la familia) |
| ¿BFF, hexagonal, microservicios vistos desde la API? | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/95-Transversales/Arquitectura-y-REST.md` |
| ¿Cómo documento para el integrador? | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/95-Transversales/Experiencia-del-Consumidor.md` |
| ¿Cómo le doy una API a un agente? | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/95-Transversales/Spec-Driven-Development.md` |
| ¿Este RFC o esta guía está vigente? ¿Qué cita es obsoleta? | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/99-Anexos/Referencias.md` (§6 obsoletos, §7 advertencias, §8 no verificadas) |
| ¿En qué escenario o contexto estoy? ¿Quién decide? | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Escenarios.md` · `Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Contextos.md` · `Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Actores.md` |

Citas obsoletas que la guía señala como error frecuente (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/99-Anexos/Referencias.md#L400-L407`): RFC 2616 y RFC 7231 → RFC 9110/9111 (con los renombres de `413`, `414` y `422`); RFC 7807 → RFC 9457 (Zalando regla 176 todavía cita 7807); Microsoft REST API Guidelines monolítica → Azure y Graph; paquetes `Microsoft.AspNetCore.Mvc.Versioning` y `Microsoft.Extensions.Http.Polly`. PayPal API Standards: repositorio retirado (404 según la guía).

## Fuentes

`Guides/Arquitectura/Organizacion-Estilo-Rest-API/**`

- Inventario de la etapa 0 (`dominio-04.md`, `inventario.md`): cantidades de archivos y líneas. Historia: `git log` y `git diff -M` sobre `f94a981` (entrada) y `82b2fe1` (renombre al 100 %), y el árbol de `Guides/` en `82b2fe1^`.
- `Guides/README.md` (enlace a `Arquitectura/`), `README.md`, `CHANGELOG.md` y `AGENTS.md` de la raíz (búsqueda de menciones, sin resultados).
- `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/` (existencia de los 9 destinos de los enlaces cruzados).
- `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/README.md` y `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/01-Mapa-Conceptual/Mapa-Conceptual.md` (comparación de la entrada de la guía hermana).
- `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Contextos.md` (advertencia de que los contextos de las guías no coinciden; enlace entrante roto).
- `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md` (sección «Developer Experience en REST APIs», sin enlace a esta guía).
