# 02 · Informe de solución

> **Propósito**: destilar la guía de estudio que enseña a escribir el informe que describe una solución de software —arquitectura, despliegue y resolución de requisitos funcionales y no funcionales— y su plantilla formal, para que un agente responda las preguntas del dominio sin abrir los 30 archivos y sepa cuál abrir para el detalle.
>
> **Fuente primaria**: `Guides/Despliegue/Documentacion-Informe-Despliegue/` (30 archivos Markdown, 5348 líneas, todos `status: vigente`, `origin: ia-assisted`, `last_review: 2026-07-21`).
>
> **Vigencia**: ia-db 3.0 · Lab-Documentos main ed622b1 (2026-12-09) · generado 2026-12-10

## §1 En una pantalla

| Pregunta | Respuesta corta | Dónde |
|---|---|---|
| ¿Qué es la guía? | Cuerpo formativo para redactar **un informe transversal** que sintetiza arquitectura, despliegue y resolución de RF/RNF, más un modelo formal listo para presentar | `Guides/Despliegue/Documentacion-Informe-Despliegue/README.md#L16-L20` |
| ¿Qué pedido la origina? | «contar con un documento que describa la solución propuesta en términos de arquitectura, despliegue y resolución de requisitos…» (cae en `ESC-2`) | `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Escenarios.md#L22-L26` |
| ¿Con qué ejemplo? | Un único **sistema de gestión de audiencias** en el borde (`CTX-3`): grabación por terminal, operación con el centro caído, subida diferida de videos; .NET 10, ASP.NET Core, Blazor, Worker Services, PostgreSQL | `Guides/Despliegue/Documentacion-Informe-Despliegue/README.md#L24` |
| ¿Cómo está armada? | Marco (4 escenarios, 4 contextos, 8 actores, convenciones) → mapa conceptual → 5 familias (10 naturaleza, 20 arquitectura, 30 despliegue, 40 requisitos, 50 redacción) → anexos | `Guides/Despliegue/Documentacion-Informe-Despliegue/README.md#L40-L116` |
| ¿Cuál es la idea central? | El informe es **transversal, sintético y orientado a una decisión**; contiene una descripción de arquitectura según ISO/IEC/IEEE 42010 pero no se agota en ella | `Guides/Despliegue/Documentacion-Informe-Despliegue/10-Naturaleza-del-Informe/Que-es-y-que-no-es.md#L28-L34` |
| ¿Qué corrige del material corriente? | 25010:2023 tiene **nueve** características (Safety nueva; Usability→Interaction Capability, Portability→Flexibility); arc42 y C4 son marcos con licencia CC, no normas; «solución» sólo se define con TOGAF | `Guides/Despliegue/Documentacion-Informe-Despliegue/README.md#L175` |
| ¿Dónde está la plantilla? | `ANEXO-PLANTILLA`: frontmatter del informe y 13 secciones comentadas con propósito, contenido, preguntas guía y frase de referencia | `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Plantilla-del-Informe.md#L32-L213` |
| ¿Qué NO hace? | No reescribe SAD, SRS, Deployment Guide ni ADR (guía hermana, ver 01); no enseña .NET; no prescribe proceso | `Guides/Despliegue/Documentacion-Informe-Despliegue/README.md#L150-L154` |

Tres entradas de uso declaradas: **aprender** (leer en el orden de los directorios), **escribir ya** (mapa conceptual + plantilla), **evaluar uno ajeno** (lista de verificación + «Criterios de calidad» de cada tema) — `Guides/Despliegue/Documentacion-Informe-Despliegue/README.md#L28-L36`.

Ruta de lectura en cuatro tramos (1 marco y mapa, el único obligatorio; 2 familia 10; 3 familias 20, 30 y 40; 4 familia 50 y anexos) y rutas cortas por rol — `Guides/Despliegue/Documentacion-Informe-Despliegue/README.md#L120-L144`:

| Rol | Ruta corta |
|---|---|
| Arquitecto que escribe (`ACT-01`) | Tramo 1 → familia 10 → plantilla → familias 20/30/40 → familia 50 |
| Responsable de despliegue (`ACT-04`) | Tramo 1 → familia 30 → topología y distribución → operación |
| Solicitante técnico o evaluador (`ACT-03`, `ACT-08`) | Mapa → `TEM-QUE-ES` → lista de verificación → criterios de calidad de cada tema |
| Analista de requisitos (`ACT-05`) | Tramo 1 → familia 40 → `TEM-RNF` → plantilla |

## §2 Inventario

### §2.1 Árbol con cantidades (`wc -l` en ed622b1)

```text
Guides/Despliegue/Documentacion-Informe-Despliegue/      30 archivos · 5348 líneas
├── README.md                                             175   índice GUIA-INDICE
├── 00-Marco-de-Referencia/                               632   (4)
│   ├── Escenarios.md        177   MARCO-ESCENARIOS
│   ├── Contextos.md         175   MARCO-CONTEXTOS
│   ├── Convenciones.md      161   MARCO-CONVENCIONES
│   └── Actores.md           119   MARCO-ACTORES
├── 01-Mapa-Conceptual/Mapa-Conceptual.md                 106   MAPA-CONCEPTUAL
├── 10-Naturaleza-del-Informe/                            769   (4)  FAM-NAT
│   ├── README.md             69
│   ├── Que-es-y-que-no-es.md 237  TEM-QUE-ES
│   ├── Estandares-y-Marcos.md 220 TEM-ESTANDARES
│   └── Audiencia-y-Proposito.md 243 TEM-AUDIENCIA
├── 20-Arquitectura/                                      783   (4)  FAM-ARQ
│   ├── README.md             80
│   ├── Vista-de-Componentes.md 233 TEM-COMPONENTES
│   ├── Vistas-y-Diagramas.md 246  TEM-VISTAS
│   └── Decisiones-de-Arquitectura.md 224 TEM-DECISIONES
├── 30-Despliegue/                                        788   (4)  FAM-DESP
│   ├── README.md             72
│   ├── Topologia-y-Entornos.md 237 TEM-TOPOLOGIA
│   ├── Distribucion-e-Instalacion.md 220 TEM-DISTRIBUCION
│   └── Operacion-y-Resiliencia.md 259 TEM-OPERACION
├── 40-Requisitos/                                        540   (3)  FAM-REQ
│   ├── README.md             71
│   ├── Requisitos-Funcionales.md 200 TEM-RF
│   └── Requisitos-No-Funcionales.md 269 TEM-RNF
├── 50-Redaccion/                                         845   (4)  FAM-RED
│   ├── README.md             81
│   ├── Estructura-del-Documento.md 266 TEM-ESTRUCTURA
│   ├── Criterio-de-Redaccion.md 242 TEM-CRITERIO
│   └── Errores-Frecuentes.md 256  TEM-ERRORES
└── 99-Anexos/                                            710   (5)
    ├── Plantilla-del-Informe.md 232 ANEXO-PLANTILLA
    ├── Referencias.md        198  ANEXO-REFERENCIAS
    ├── Lista-de-Verificacion.md 114 ANEXO-CHECK
    ├── Glosario.md            87  ANEXO-GLOSARIO
    └── Pendientes.md          79  ANEXO-PENDIENTES
```

### §2.2 Datos del cuerpo

| Medida | Valor | Cómo se obtuvo |
|---|---:|---|
| Archivos / líneas | 30 / 5348 | `wc -l` sobre los 30 archivos en ed622b1; la tabla del README da «≈5 400» y no cuenta las 175 líneas del propio README (`Guides/Despliegue/Documentacion-Informe-Despliegue/README.md#L160-L171`) |
| Bloques Mermaid | 23 (22 fuera del README + 1 en el README) | `grep -r '```mermaid'` en la copia |
| Referencias con ID | 26: `N-01`..`N-18`, `G-01`..`G-04`, `O-01`, `F-01`, `F-02`, `P-01` | filas de las tablas de `ANEXO-REFERENCIAS` |
| Términos de glosario | 36 (39 filas `^| ` menos los 3 encabezados de bloque) | `grep -c '^| '` en `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Glosario.md#L22-L78` |
| Historia git de la carpeta | 1 commit en la ruta actual: `82b2fe1` 2026-09-28, «reorganización de Guides/ por categoría» (la movió); con `--follow` sobre el README aparece además `f94a981` 2026-09-13 | `git log ed622b1 -- <carpeta>` |
| Frontmatter | 30 de 30 con `status: vigente`, `origin: ia-assisted`, `confidence: alta`, `last_review: 2026-07-21`; ninguno lleva campo `version` (el esquema no lo prevé); `doc_id` sin duplicados | grep de los campos; esquema en `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Convenciones.md#L40-L58` |

## §3 Mapa de la estructura interna (qué responde cada documento)

### §3.1 Marco de referencia y mapa

| Documento | Pregunta que responde | Extracto útil |
|---|---|---|
| `MARCO-ESCENARIOS` | ¿Desde qué situación se escribe? | Tabla comparativa ESC-1..4 `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Escenarios.md#L109-L118` |
| `MARCO-CONTEXTOS` | ¿Qué forma arquitectónica tiene el sistema? | Ejemplo de audiencias `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Contextos.md#L77-L117`; tabla CTX-1..4 `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Contextos.md#L129-L138` |
| `MARCO-ACTORES` | ¿Quién produce, aporta, consume y aprueba cada sección? | Matriz P/C/A/V `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Actores.md#L62-L77` |
| `MARCO-CONVENCIONES` | IDs, frontmatter, estructura de siete partes, niveles de autoridad, frontera con la guía hermana (lo común a las guías: ver 14) | `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Convenciones.md#L24-L99`, `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Convenciones.md#L131-L155` |
| `MAPA-CONCEPTUAL` | «Estoy acá, ¿qué leo?» por escenario, contexto y parte del informe; cruce escenario × parte | `Guides/Despliegue/Documentacion-Informe-Despliegue/01-Mapa-Conceptual/Mapa-Conceptual.md#L35-L91` |

### §3.2 Familias temáticas

| Familia · ID | Documento | Qué responde |
|---|---|---|
| 10 `FAM-NAT` | `TEM-QUE-ES` | Definición del informe, qué no es (SAD, SRS, Deployment Guide, manual), relación con 42010 |
| | `TEM-ESTANDARES` | Los cinco referentes por autoridad y el **mapa central** parte del informe ↔ 42010 / 4+1 / arc42 / C4 |
| | `TEM-AUDIENCIA` | Estratificación en tres capas y cómo el propósito (integrarse, auditar, heredar) cambia qué incluir |
| 20 `FAM-ARQ` | `TEM-COMPONENTES` | Componentes con responsabilidad; granularidad *container* de C4; no la estructura de carpetas |
| | `TEM-VISTAS` | Qué diagramas lleva el informe (contexto, componentes, despliegue, 1–2 flujos) |
| | `TEM-DECISIONES` | ADR embebido de cuatro campos; 3 a 5 decisiones estructurantes; el resto se remite al ADR |
| 30 `FAM-DESP` | `TEM-TOPOLOGIA` | Nodos y artefactos (UML), diagrama de despliegue, entornos |
| | `TEM-DISTRIBUCION` | Hosting y empaquetado .NET por componente; FDD frente a SCD; instalación por terminal |
| | `TEM-OPERACION` | Operación degradada, recuperabilidad y cola diferida; FTP frente a tus |
| 40 `FAM-REQ` | `TEM-RF` | Trazabilidad requisito → mecanismo, sólo de los significativos, con IDs del SRS |
| | `TEM-RNF` | Las nueve características de 25010:2023, RNF medibles, mecanismo y medida |
| 50 `FAM-RED` | `TEM-ESTRUCTURA` | Modelo de diez secciones en tres estratos y su trazabilidad a 42010 |
| | `TEM-CRITERIO` | La voz (hechos, ritmo, sin relleno, prosa) y frases «así no / así sí» |
| | `TEM-ERRORES` | Catálogo de nueve antipatrones con síntoma y corrección |

Cada familia tiene un `README.md` con su ID (`FAM-NAT`, `FAM-ARQ`, `FAM-DESP`, `FAM-REQ`, `FAM-RED`). Los temáticos siguen la estructura de siete partes común a las guías de estudio (ver 14); lo propio de este dominio es que la familia 50 cambia los ejemplos por pares «así no / así sí» — `Guides/Despliegue/Documentacion-Informe-Despliegue/50-Redaccion/README.md#L38-L42`.

### §3.3 Anexos

| Anexo | Qué contiene | Cita |
|---|---|---|
| `ANEXO-PLANTILLA` | Frontmatter YAML del informe + 13 secciones con propósito, contenido, preguntas guía y frase de referencia | `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Plantilla-del-Informe.md#L32-L213` |
| `ANEXO-CHECK` | Revisión general, por sección (las 13 de la plantilla), por escenario, por contexto, y un **bloque YAML para agentes** | `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Lista-de-Verificacion.md#L24-L114` |
| `ANEXO-REFERENCIAS` | 26 fuentes en cinco prefijos (N, G, O, F, P), linaje y fuentes no verificadas | `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Referencias.md#L24-L198` |
| `ANEXO-GLOSARIO` | 36 términos en tres bloques (informe y marco, requisitos y calidad, despliegue y .NET) y tres pares confundibles | `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Glosario.md#L22-L87` |
| `ANEXO-PENDIENTES` | Estado (todo «Completo»), fuentes sin verificar, convenciones sin fijar, extensiones no abordadas, registro de revisión | `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Pendientes.md#L22-L79` |

## §4 Conceptos y decisiones clave

### §4.1 Qué es el informe (y qué no)

- **Definición**: documento transversal que sintetiza en una sola pieza la arquitectura, el despliegue y la resolución de requisitos, dirigido a un lector que quiere comprender el enfoque para decidir. Tres rasgos indispensables: transversal, sintético, orientado a una decisión — `Guides/Despliegue/Documentacion-Informe-Despliegue/10-Naturaleza-del-Informe/Que-es-y-que-no-es.md#L28-L34`.
- **Problema que resuelve**: integración de vistas para una decisión; un SAD, un SRS y una Deployment Guide leídos por separado no responden «¿cómo se sostiene esto en conjunto?» — `Guides/Despliegue/Documentacion-Informe-Despliegue/10-Naturaleza-del-Informe/Que-es-y-que-no-es.md#L36-L40`.
- **No es**: SAD completo (lo referencia), SRS (cruza, no cataloga), Deployment Guide (mapa, no instructivo), manual de usuario — `Guides/Despliegue/Documentacion-Informe-Despliegue/10-Naturaleza-del-Informe/Que-es-y-que-no-es.md#L42-L52`.
- **Relación con 42010**: el informe *contiene* una AD conforme a `N-01` y además responde «¿dónde corre?» y «¿cómo resuelve sus requisitos?» — `Guides/Despliegue/Documentacion-Informe-Despliegue/10-Naturaleza-del-Informe/Que-es-y-que-no-es.md#L90-L98`.
- **Situación en el catálogo de siete familias**: intersección de Análisis (2), Arquitectura (3) y Operativa (5); Desarrollo y Usuarios fuera de alcance — `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Convenciones.md#L139-L155`.

### §4.2 Escenarios × contextos (los dos ejes de todo el cuerpo)

| | `ESC-1` En diseño | `ESC-2` Construida | `ESC-3` En evolución | `ESC-4` Evaluación |
|---|---|---|---|---|
| Lo afirmado | Intención fundamentada | Hecho verificable | Contraste actual→objetivo | Juicio sobre lo ajeno |
| Riesgo dominante | Hipótesis como hechos | Intención en vez de realidad | Vender el destino sin costear el viaje | Premiar la forma |
| Vista de despliegue | Prevista | Real | Doble | Observada o ausente |

Fuente: `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Escenarios.md#L109-L118`. Los escenarios se combinan; la transición típica es ESC-1 → ESC-2, y diseñar el informe de diseño pensando en el as-built ahorra reescribirlo — `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Escenarios.md#L122-L135`.

| | `CTX-1` Monolito | `CTX-2` Cliente-servidor | `CTX-3` Borde distribuido | `CTX-4` Multiservicio |
|---|---|---|---|---|
| Peso del despliegue | Bajo | Medio | Alto | Alto |
| Operación offline | No aplica | A veces | Requisito central | Rara vez |
| Riesgo de redacción | Carpetas en vez de arquitectura | Olvidar contratos | Subestimar instalación y resiliencia | Aplanar: todo con igual detalle |
| Diagramas útiles | Capas | Componentes + despliegue | Despliegue detallado + flujos | Niveles de zoom C4 |

Fuente: `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Contextos.md#L129-L138`. Los contextos están ordenados por complejidad de despliegue creciente (`Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Contextos.md#L20`) y se definen **por forma de despliegue**, a diferencia de los de las guías hermanas (por tipo de trabajo en la de documentación técnica, por relación con el consumidor en la de REST) — `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Contextos.md#L142-L146`.

### §4.3 Actores y estratificación

- Ocho actores: `ACT-01` arquitecto (autor), `ACT-02` desarrollador, `ACT-03` solicitante técnico (destinatario por defecto), `ACT-04` despliegue y operación, `ACT-05` analista de requisitos o PO, `ACT-06` decisor, `ACT-07` redactor técnico, `ACT-08` auditor — `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Actores.md#L24-L58`.
- Patrón de la matriz: `ACT-01` produce casi todo, pero casi nada sin un aporte (`A`) de otro; columna de aportes vacía = informe escrito de memoria — `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Actores.md#L75`.
- Error de actor más común: escribir para uno mismo; el simétrico, escribir todo para el decisor. Antídoto: **estratificar** — `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Actores.md#L79-L85`.
- Tres capas: resumen ejecutivo (`ACT-06`, se entiende solo), cuerpo técnico (`ACT-03`), anexos (`ACT-04`); cada capa se entiende con las anteriores y no exige las siguientes — `Guides/Despliegue/Documentacion-Informe-Despliegue/10-Naturaleza-del-Informe/Audiencia-y-Proposito.md#L69-L96`.
- El propósito reordena el contenido: «decidir integrarse» → bordes y contratos; «auditar la calidad» → trazabilidad RNF ↔ mecanismo ↔ evidencia; «heredar el mantenimiento» → despliegue, operación degradada, rationale, deuda — `Guides/Despliegue/Documentacion-Informe-Despliegue/10-Naturaleza-del-Informe/Audiencia-y-Proposito.md#L98-L110`.

### §4.4 Referentes normativos y marcos (mapa central)

| Referente | Nivel | Qué aporta al informe |
|---|---|---|
| `N-01` ISO/IEC/IEEE 42010:2022 | Normativo | Qué debe contener una AD (cláusula 6): stakeholders, concerns, viewpoints, views, correspondences, decisiones con rationale; no prescribe notación. Ojo: la propia guía declara que el texto interno de las cláusulas no se leyó (sólo el PDF de muestra) |
| `O-01` Kruchten 4+1 (1995) | Obra de referencia | Cinco vistas; la **física** es el despliegue |
| `G-01` arc42 v9 (CC BY-SA 4.0) | Marco | 12 secciones; despliegue = §7, calidad = §10, decisiones = §9 |
| `G-02` C4 (CC BY 4.0) | Marco | Context → Container → Component → Code; diagrama de despliegue suplementario; no cubre calidad ni rationale |
| `G-03` TOGAF | Marco | Única definición citada de *Solution Architecture* |

Fuente: `Guides/Despliegue/Documentacion-Informe-Despliegue/10-Naturaleza-del-Informe/Estandares-y-Marcos.md#L28-L40`. El mapa parte del informe ↔ referentes y sus tres lecturas (C4 deja huecos que arc42 cubre; el despliegue es la parte con genealogía más sólida y la más descuidada; las *correspondences* son el requisito que peor se cumple) están en `Guides/Despliegue/Documentacion-Informe-Despliegue/10-Naturaleza-del-Informe/Estandares-y-Marcos.md#L64-L78`. La distinción punto de vista (convención) / vista (aplicación) de 42010: `Guides/Despliegue/Documentacion-Informe-Despliegue/10-Naturaleza-del-Informe/Estandares-y-Marcos.md#L42-L46`.

Los cuatro niveles de autoridad (normativo, marco, de facto, criterio propio) los fija `MARCO-CONVENCIONES` y `ANEXO-REFERENCIAS` los proyecta sobre cinco prefijos (`N`, `G`, `O`, `F`, `P`) — `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Referencias.md#L24-L36`. Lo transversal de esa convención va en el índice de convenciones (ver 14). Los IDs de fuente son locales a esta guía: `N-01` es 42010 aquí y otra cosa en otras guías.

El resto de las fuentes, con su estado (según la guía, todas verificadas el 2026-07-21; las ISO sólo contra su PDF de muestra, advertencia en `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Referencias.md#L193`):

| ID | Fuente | Para qué |
|---|---|---|
| `N-02` / `N-03` | ISO/IEC/IEEE 42020:2019 · 42030:2019 | Procesos y evaluación de arquitectura |
| `N-04` / `N-05` | ISO/IEC 25010:2023 (2.ª ed., 2023-11) · 25002:2024 | Modelo de calidad de producto; uso de los modelos SQuaRE |
| `N-06` | ISO/IEC/IEEE 29148:2018 | Requisitos; reemplaza IEEE 830-1998, 1233-1998 y 1362-1998 |
| `N-07` | OMG UML 2.5.1 (`formal/2017-12-05`) | Nodos y artefactos de la vista de despliegue |
| `N-09`..`N-17` | Microsoft Learn (las páginas de ASP.NET Core, con el moniker `aspnetcore-10.0`) | Publicación FDD/SCD, Kestrel/IIS/Nginx, servicio de Windows, Worker, contenedor sin Docker, MSIX/ClickOnce, MAUI |
| `N-18` | Npgsql | Proveedor PostgreSQL y EF Core; no es norma: va en `N` por ser la fuente oficial del proveedor |
| `G-04` | SAD de RUP | Plantilla histórica organizada por las vistas de 4+1 |
| `F-02` | `draft-ietf-httpbis-resumable-upload` | Internet-Draft, no RFC; la revisión se reverifica al citar |
| `P-01` | Mermaid, sintaxis C4 | Marcada experimental: por eso los C4 se dibujan con `flowchart` |

Fuente: `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Referencias.md#L40-L172`.

### §4.5 Arquitectura en el informe

- **Componentes**: cada uno con nombre que signifique algo, responsabilidad y relaciones; granularidad por defecto = *container* de C4 («algo que necesita estar en ejecución para que el sistema funcione») — `Guides/Despliegue/Documentacion-Informe-Despliegue/20-Arquitectura/Vista-de-Componentes.md#L28-L38`. Antipatrón: listar `Domain`, `Application`, `Infrastructure`… — `Guides/Despliegue/Documentacion-Informe-Despliegue/20-Arquitectura/Vista-de-Componentes.md#L20`.
- **Diagramas** (criterio propio): contexto, componentes a nivel container, despliegue y uno o dos flujos dinámicos; el nivel de código casi nunca entra; «un diagrama que no responde una pregunta que el lector se hace, sobra» — `Guides/Despliegue/Documentacion-Informe-Despliegue/20-Arquitectura/Vistas-y-Diagramas.md#L62-L80`.
- **Decisiones**: el informe embebe las 3 a 5 decisiones que dan forma a la solución, en formato compacto de cuatro campos (contexto, decisión, alternativas, consecuencias), y remite el catálogo al ADR; una decisión que no cede nada no merece espacio — `Guides/Despliegue/Documentacion-Informe-Despliegue/20-Arquitectura/Decisiones-de-Arquitectura.md#L34-L54`.
- Frase rectora tomada de la guía REST (ver 04): «una restricción relajada con su razón registrada es una decisión de arquitectura; sin razón registrada es una omisión» — `Guides/Despliegue/Documentacion-Informe-Despliegue/20-Arquitectura/Decisiones-de-Arquitectura.md#L20`.

### §4.6 Despliegue en el informe

- **Vista física** = correspondencia software ↔ cómputo; notación UML (`N-07`): *device node*, *execution environment node*, *artifact*, *deployment*, *communication path*. La semántica de la cláusula 19 está parafraseada del índice de la especificación, no leída (la guía lo declara) — `Guides/Despliegue/Documentacion-Informe-Despliegue/30-Despliegue/Topologia-y-Entornos.md#L28-L40`, `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Pendientes.md#L47`.
- **Entornos**: se describe producción como referencia y se señala en qué difieren desarrollo y prueba; en `CTX-3`, un entorno de prueba sin terminal física **no** valida la resiliencia — `Guides/Despliegue/Documentacion-Informe-Despliegue/30-Despliegue/Topologia-y-Entornos.md#L107-L119`.
- **Hosting .NET**: Kestrel directo o tras proxy (IIS / Nginx + systemd), Worker Service con `UseWindowsService()`, imágenes OCI con `dotnet publish -t:PublishContainer` sin Docker, escritorio con MSIX/ClickOnce — `Guides/Despliegue/Documentacion-Informe-Despliegue/30-Despliegue/Distribucion-e-Instalacion.md#L63-L75`.
- **Asimetría FDD/SCD**: centro con FDD (runtime controlado, pipeline único), terminal con SCD (máquina del cliente, actualización distribuida) — `Guides/Despliegue/Documentacion-Informe-Despliegue/30-Despliegue/Distribucion-e-Instalacion.md#L94-L109`.
- En el borde la instalación es un **procedimiento repetido** (14 salas = 14 instalaciones de cada pieza); el informe describe su forma y decisiones y remite el paso a paso a la Installation Guide — `Guides/Despliegue/Documentacion-Informe-Despliegue/30-Despliegue/Distribucion-e-Instalacion.md#L79-L92`.

### §4.7 Operación y resiliencia (el corazón del ejemplo)

Tres comportamientos que definen el sistema de audiencias, todos narrados con la misma terna **disparador · estado local · reconciliación** — `Guides/Despliegue/Documentacion-Informe-Despliegue/30-Despliegue/Operacion-y-Resiliencia.md#L62-L90`:

| Comportamiento | Disparador | Estado local | Reconciliación |
|---|---|---|---|
| Operación degradada | Se pierde el enlace o el backend no responde | La audiencia corre contra estado local; el Worker graba a disco | Eventual; en conflicto gana la terminal |
| Recuperabilidad | Cae el escritorio | Estado persistido fuera de la memoria del proceso | Al reabrir, ofrece continuar |
| Cola diferida | Se cierra la audiencia | Videos encolados en cola persistente | Worker sube en segundo plano, reintenta, notifica al backend |

**FTP (`N-08`, RFC 959, STD 9) frente a tus (`F-01`, 1.0.0)**: tus reanuda con `HEAD` + `PATCH` y las cabeceras `Upload-Offset` / `Tus-Resumable`; el draft IETF de subidas reanudables (`F-02`) es un Internet-Draft, no un RFC. Elegir protocolo por la propiedad («los videos son grandes y el enlace se corta»), no por moda — `Guides/Despliegue/Documentacion-Informe-Despliegue/30-Despliegue/Operacion-y-Resiliencia.md#L92-L104`. Diagrama de secuencia de la subida con corte al 80 % y reanudación: `Guides/Despliegue/Documentacion-Informe-Despliegue/30-Despliegue/Operacion-y-Resiliencia.md#L106-L143`. La implementación de tus en el repo es de otro dominio (ver 15).

### §4.8 Requisitos funcionales y no funcionales

- **RF**: `N-06` ISO/IEC/IEEE 29148:2018 separa *Functions* de atributos; el informe **traza, no numera**: IDs `RF-` tomados del SRS, sólo los significativos; inventar IDs crea dos fuentes de verdad — `Guides/Despliegue/Documentacion-Informe-Despliegue/40-Requisitos/Requisitos-Funcionales.md#L28-L34`. Tabla ejemplo `RF-01`..`RF-05` (requisito → mecanismo → evidencia): `Guides/Despliegue/Documentacion-Informe-Despliegue/40-Requisitos/Requisitos-Funcionales.md#L95-L99`.
- **RNF = requisito de calidad medible** en tres partes: característica de `N-04`, enunciado de la condición, criterio de verificación con umbral — `Guides/Despliegue/Documentacion-Informe-Despliegue/40-Requisitos/Requisitos-No-Funcionales.md#L30-L34`.
- **Las nueve características de ISO/IEC 25010:2023**: Functional Suitability, Performance Efficiency, Compatibility, Interaction Capability, Reliability, Security, Maintainability, Flexibility, Safety — `Guides/Despliegue/Documentacion-Informe-Despliegue/40-Requisitos/Requisitos-No-Funcionales.md#L36-L52`.
- **Advertencia de autoridad**: sólo nombres de características, subcaracterísticas de Safety, renombres y altas de 2023 son literales del prólogo; el resto de subcaracterísticas se **reconstruyó desde 2011** y está marcado así — `Guides/Despliegue/Documentacion-Informe-Despliegue/40-Requisitos/Requisitos-No-Funcionales.md#L58-L72`.
- **Safety ≠ Security**: Security protege información; Safety protege del daño en el mundo (en audiencias, no perder una grabación con valor legal es más Safety) — `Guides/Despliegue/Documentacion-Informe-Despliegue/40-Requisitos/Requisitos-No-Funcionales.md#L74`.
- **Atributo ≠ restricción de diseño** (distinción de `N-06`): «recuperar en menos de cinco segundos» se mide contra 25010; «usar PostgreSQL» es restricción de diseño y se justifica en un ADR — `Guides/Despliegue/Documentacion-Informe-Despliegue/40-Requisitos/Requisitos-No-Funcionales.md#L90`, `Guides/Despliegue/Documentacion-Informe-Despliegue/40-Requisitos/Requisitos-No-Funcionales.md#L230`.
- **Los tres RNF definitorios del ejemplo**: operar con el centro caído → *Reliability* (availability y fault tolerance) con borde de *Safety* (operational constraint); recuperar tras la caída del escritorio → *Reliability* · recoverability; subir en segundo plano → *Performance Efficiency* (capacity y time behaviour) con apoyo de fault tolerance — `Guides/Despliegue/Documentacion-Informe-Despliegue/40-Requisitos/Requisitos-No-Funcionales.md#L131-L166`.
- Tabla ejemplo `RNF-01`..`RNF-07` (característica, pregunta, requisito, mecanismo): `Guides/Despliegue/Documentacion-Informe-Despliegue/40-Requisitos/Requisitos-No-Funcionales.md#L172-L180`.

### §4.9 Estructura y redacción

Modelo de **diez secciones en tres estratos** (`TEM-ESTRUCTURA`) — `Guides/Despliegue/Documentacion-Informe-Despliegue/50-Redaccion/Estructura-del-Documento.md#L48-L66`:

| Estrato | Secciones | Respaldo principal |
|---|---|---|
| Resumen (decisor) | 1 Resumen ejecutivo | Criterio propio (ni 42010 ni arc42 lo exigen) |
| Cuerpo (solicitante técnico) | 2 Contexto y alcance · 3 Requisitos que gobiernan · 4 Estrategia · 5 Arquitectura · 6 Despliegue · 7 Resolución de requisitos · 8 Decisiones · 9 Riesgos | arc42 §1+§3, §4, §5, §6+§10, §7, §9, §11 (no usa §2 ni §8); `N-01`; `N-04`; `N-06`; `N-07`; C4; 4+1 |
| Anexos (despliegue, auditor) | 10 Anexos | arc42 §12 |

Tres decisiones que se apartan de arc42: requisitos **antes** de la arquitectura; resolución de requisitos como sección propia (las *correspondences*); arquitectura y despliegue separados — `Guides/Despliegue/Documentacion-Informe-Despliegue/50-Redaccion/Estructura-del-Documento.md#L68-L74`. Trazabilidad de cada elemento de la cláusula 6 de 42010 a una sección: `Guides/Despliegue/Documentacion-Informe-Despliegue/50-Redaccion/Estructura-del-Documento.md#L76-L90`.

**La voz** (según `Rule-Narrative-Voice`): hechos, no intenciones; ritmo variado; sin relleno; prosa donde va prosa. El tiempo verbal como instrumento: en `ESC-2`, presente sólo para lo verificable señalando el sistema — `Guides/Despliegue/Documentacion-Informe-Despliegue/50-Redaccion/Criterio-de-Redaccion.md#L66-L84`.

**Nueve antipatrones** — `Guides/Despliegue/Documentacion-Informe-Despliegue/50-Redaccion/Errores-Frecuentes.md#L34-L50`:

| # | Antipatrón | Dónde aparece más |
|---|---|---|
| 1 | Carpetas en vez de arquitectura | `CTX-1` |
| 2 | Intención en vez de realidad | `ESC-2` |
| 3 | Vender el destino sin costear el viaje | `ESC-3` |
| 4 | Autoridad sin fuente («es el estándar») | Todos |
| 5 | Muro de detalle sin jerarquía | `CTX-4` |
| 6 | Despliegue subestimado | `CTX-3` |
| 7 | Resumen que no se entiende solo | Todos, ante `ACT-06` |
| 8 | Diagrama que no coincide con el texto | Todos |
| 9 | RNF sin métrica | Todos, agudo en `CTX-3` |

## §5 La plantilla y la lista de verificación: cómo se usan

### §5.1 `ANEXO-PLANTILLA` (el modelo formal)

Uso: se copia la estructura, se responde cada pregunta guía y se borran los comentarios. El orden sirve tal cual a `ESC-2`; en `ESC-1` cada sección lleva estado (decidido / propuesto / por confirmar); en `ESC-3` arquitectura y despliegue se desdoblan en actual y objetivo — `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Plantilla-del-Informe.md#L24-L30`.

Frontmatter del informe (campos, sin valores): `titulo`, `version`, `fecha`, `estado`, `autor`, `destinatario`, `escenario`, `contexto`, `sistema_verificado_contra`, `alcance.incluye/excluye` — `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Plantilla-del-Informe.md#L36-L51`.

| # | Sección de la plantilla | Línea | Documento que la desarrolla |
|---:|---|---:|---|
| 1 | Resumen ejecutivo | 55 | `TEM-AUDIENCIA`, `TEM-ESTRUCTURA` |
| 2 | Introducción y alcance | 69 | — |
| 3 | Contexto y objetivos | 79 | — (`N-01` *stakeholders* y *concerns*) |
| 4 | Visión general de la arquitectura | 93 | — (arc42 §4 *Solution Strategy*) |
| 5 | Vista de componentes | 103 | `TEM-COMPONENTES` |
| 6 | Vistas y comportamiento | 122 | `TEM-VISTAS` |
| 7 | Vista de despliegue | 134 | `TEM-TOPOLOGIA`, `TEM-DISTRIBUCION` |
| 8 | Operación y resiliencia | 144 | `TEM-OPERACION` |
| 9 | Resolución de requisitos funcionales | 154 | `TEM-RF` |
| 10 | Resolución de requisitos no funcionales | 164 | `TEM-RNF` |
| 11 | Decisiones de arquitectura y trade-offs | 182 | `TEM-DECISIONES` |
| 12 | Riesgos y pendientes | 196 | — (arc42 §11) |
| 13 | Anexos del informe | 206 | — |

Encabezados medidos con `grep -n '^## '` en `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Plantilla-del-Informe.md#L55-L213`; la columna «documento» sale del «Lo desarrolla» de cada sección de la plantilla (5 a 11) y de la tabla por parte del mapa conceptual (1: `Guides/Despliegue/Documentacion-Informe-Despliegue/01-Mapa-Conceptual/Mapa-Conceptual.md#L63-L78`); en 2, 3, 4 y 12 la plantilla sólo nombra el marco que la respalda (`Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Plantilla-del-Informe.md#L81`, `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Plantilla-del-Informe.md#L95`, `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Plantilla-del-Informe.md#L198`). Ojo: el orden de la plantilla **no** es el de `TEM-ESTRUCTURA` (hallazgo H3, en §7).

### §5.2 `ANEXO-CHECK` (evaluar un informe)

- Revisión general, por sección, condicional por escenario y por contexto — `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Lista-de-Verificacion.md#L24-L82`.
- **Bloque para agentes**: YAML en tres grupos —`general` y `por_seccion` con `si | no` (`resumen_se_entiende_solo`, `cada_RNF_con_metrica`, `cada_RNF_nombra_caracteristica_25010`, …); `condicional` con `escenario`, `contexto` y campos `si | no | na` (`esc2_divergencias_declaradas`, `ctx3_instalacion_por_terminal_descrita`, …)— y `hallazgos: []`; la ausencia de un campo obligatorio para el escenario o contexto es un hallazgo — `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Lista-de-Verificacion.md#L83-L112`.
- El par métrica / característica 25010 es «el corazón de la evaluación» — `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Lista-de-Verificacion.md#L114`.

### §5.3 Ejemplos sintéticos del sistema de audiencias

| Ejemplo | Dónde |
|---|---|
| Diagrama y tabla de componentes del sistema | `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Contextos.md#L79-L115` |
| Tres decisiones embebidas (grabar en el borde, videos en servidor de archivos y metadatos en PostgreSQL, offline-first) y una de migración FTP → tus | `Guides/Despliegue/Documentacion-Informe-Despliegue/20-Arquitectura/Decisiones-de-Arquitectura.md#L108-L153` |
| Diagrama de despliegue `CTX-3` en Mermaid | `Guides/Despliegue/Documentacion-Informe-Despliegue/30-Despliegue/Topologia-y-Entornos.md#L64-L105` |
| Distribución por componente (FDD/SCD, MSIX, systemd) | `Guides/Despliegue/Documentacion-Informe-Despliegue/30-Despliegue/Distribucion-e-Instalacion.md#L94-L109` |
| Secuencia de subida diferida con tus | `Guides/Despliegue/Documentacion-Informe-Despliegue/30-Despliegue/Operacion-y-Resiliencia.md#L106-L143` |
| Frases «así no / así sí» | `Guides/Despliegue/Documentacion-Informe-Despliegue/50-Redaccion/Criterio-de-Redaccion.md#L129-L181` |

Los ejemplos se declaran **sintéticos**: ilustran cómo se redacta, no reproducen un documento ni la configuración de un sistema real — `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Convenciones.md#L107`, `Guides/Despliegue/Documentacion-Informe-Despliegue/30-Despliegue/Distribucion-e-Instalacion.md#L96`. No hay laboratorios ni código ejecutable en el dominio.

## §6 Relaciones con otros índices

| Índice | Relación |
|---|---|
| ver 01 Documentación técnica | Guía hermana `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/`: SAD, SRS, ADR, HLD, Deployment/Installation/Operations Guide, Runbook. Esta guía los **compone y referencia**, no los reescribe (`Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Convenciones.md#L131-L135`). Los enlaces hacia allá están rotos (hallazgo H1, en §7) |
| ver 04 Diseño REST API | Contextos propios «por relación con el consumidor» que no coinciden con estos; de allí viene la frase sobre restricciones relajadas |
| ver 05 Arquitectura .NET y laboratorio | Hosting, Worker Services y Blazor aparecen aquí sólo como vocabulario de ejemplo |
| ver 08 Ramas, CI/CD y DevOps | La guía convive en `Guides/Despliegue/` con DevOps-Guide y GitHub-Action-Guide; «pipeline al centro» se nombra sin desarrollarse |
| ver 14 Convenciones y glosario | Frontmatter, cuatro niveles de autoridad, prefijos de ID, choques de IDs entre guías |
| ver 15 Media-File y Tus | Implementación de tus en .NET (`Guides/Media-File/Tus-Service/`); aquí tus es sólo la opción de protocolo de subida reanudable |
| ver 12 Sistema documentador SDEI | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/` es vecino de la guía hermana (relación no desarrollada en la fuente) |
| ver 00 maestro | Ubicación del dominio en el repo |

## §7 Hallazgos del dominio

| # | Hallazgo | Evidencia y cómo se comprobó |
|---:|---|---|
| H1 | **57 enlaces relativos rotos** (de 283 enlaces relativos a archivos fuera de bloques de código; 226 resuelven). 54 apuntan a la guía hermana con la ruta vieja `Guides/Despliegue/Documentacion-Tecnica/...`, que hoy vive en `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/` (los 14 destinos existen allí); 1 a `Guides/Despliegue/Organizacion-Estilo-Rest-API/...` (hoy en `Guides/Arquitectura/`); 2 a `IA.Prompts/PromptFramework/Rules/` (`Rule-Narrative-Voice`, `Rule-Dual-Audience`), fuera del repo | Script Python que resuelve cada `](ruta)` relativo contra el árbol de ed622b1. Ejemplo: `Guides/Despliegue/Documentacion-Informe-Despliegue/README.md#L152`. La rotura es coherente con la reorganización `82b2fe1` (2026-09-28), posterior a la revisión de la guía |
| H2 | **El README declara «ningún enlace interno roto»** y 22 diagramas, con revisión del 2026-07-21; la afirmación de enlaces quedó vencida por H1. El recuento Mermaid cuadra si se excluye el diagrama del propio README (23 en total) | `Guides/Despliegue/Documentacion-Informe-Despliegue/README.md#L173`; `last_review` idéntico en los 30 archivos |
| H3 | **Dos órdenes de informe que chocan**: `TEM-ESTRUCTURA` propone 10 secciones con los requisitos **antes** de la arquitectura (sección 3) y lo defiende como decisión; `ANEXO-PLANTILLA` usa 13 secciones con RF y RNF en 9–10, **después** del despliegue, y aun así dice que el fundamento «de este orden» está en `TEM-ESTRUCTURA`. `ANEXO-CHECK` revisa por las 13 de la plantilla. `ANEXO-PENDIENTES` sólo registra la duda de fusionar secciones, no el choque de orden. Para escribir, la plantilla es lo copiable; para justificar el orden, `TEM-ESTRUCTURA` | `Guides/Despliegue/Documentacion-Informe-Despliegue/50-Redaccion/Estructura-del-Documento.md#L50-L74`, `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Plantilla-del-Informe.md#L18`, `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Plantilla-del-Informe.md#L154-L164`, `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Lista-de-Verificacion.md#L39-L57`, `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Pendientes.md#L57` |
| H4 | **Subcaracterística y umbral de `RNF-01`/`RNF-02` varían entre documentos** (ejemplos sintéticos): la tabla de `TEM-RNF` clasifica `RNF-01` como «Reliability · availability» y la plantilla como «Reliability — fault tolerance»; el texto de `TEM-RNF` declara ambas, así que es matiz, no error. El umbral de recuperación de `RNF-02` es «menos de cinco segundos» en la prosa de `TEM-RNF`, «< X s» en su tabla y «< 10 s» en la plantilla. Ante la duda, `TEM-RNF` desarrolla el tema | `Guides/Despliegue/Documentacion-Informe-Despliegue/40-Requisitos/Requisitos-No-Funcionales.md#L135`, `Guides/Despliegue/Documentacion-Informe-Despliegue/40-Requisitos/Requisitos-No-Funcionales.md#L174-L175`, `Guides/Despliegue/Documentacion-Informe-Despliegue/40-Requisitos/Requisitos-No-Funcionales.md#L22`, `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Plantilla-del-Informe.md#L176-L177` |
| H5 | **Choque de identificadores entre guías**: `CTX-1` significa otra cosa en las guías hermanas, y el arquitecto es `ACT-01` aquí y `ACT-03` en la de documentación técnica (la propia fuente lo advierte) | `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Contextos.md#L144`, `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Actores.md#L30` |
| H6 | **Ubicación y descubrimiento**: la guía está bajo `Guides/Despliegue/` aunque su objeto es documentación (su hermana quedó en `Guides/Documentacion-Tecnica/`); ningún `.md` fuera de la carpeta la enlaza por nombre, sólo `Guides/README.md` lista la categoría `Despliegue/` | grep de `Documentacion-Informe-Despliegue` en todo el árbol (0 resultados fuera de la carpeta); `Guides/README.md#L25` |
| H7 | Pendientes declarados por la propia guía: cláusulas internas de las ISO `N-01`..`N-06` (sólo PDF de muestra), cláusula 19 de UML, estructura del SAD de RUP, cifra «seis procesos, 37 actividades» de 42020, imágenes *chiseled/distroless*, revisión vigente del draft `F-02` | `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Pendientes.md#L40-L53`, `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Referencias.md#L189-L198` |
| H8 | **IDs de requisitos: prescripción y pendiente se contradicen**. `TEM-RF` fija que los `RF-`/`RNF-` del informe son los mismos de la SRS y que inventar IDs crea dos fuentes de verdad; `ANEXO-PENDIENTES` lista como convención sin fijar si el informe reusa los IDs del SRS o mantiene los propios con tabla de correspondencia | `Guides/Despliegue/Documentacion-Informe-Despliegue/40-Requisitos/Requisitos-Funcionales.md#L32`, `Guides/Despliegue/Documentacion-Informe-Despliegue/40-Requisitos/Requisitos-No-Funcionales.md#L34`, `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Pendientes.md#L58` |

Vigencia: las fuentes se verificaron el 2026-07-21 según la guía; este índice no re-verificó URLs externas ni normas (sin verificar). Linaje registrado: 42010:2022 ← 2011 ← IEEE 1471-2000; 25010:2023 ← 2011; 29148:2018 ← IEEE 830/1233/1362 — `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Referencias.md#L176-L185`.

## §8 Para la pregunta X, leé la fuente Y

| Pregunta | Fuente |
|---|---|
| ¿Qué es un informe de solución y en qué se diferencia de un SAD o un SRS? | `Guides/Despliegue/Documentacion-Informe-Despliegue/10-Naturaleza-del-Informe/Que-es-y-que-no-es.md#L26-L52` |
| ¿Arc42 es un estándar? ¿Qué exige 42010? | `Guides/Despliegue/Documentacion-Informe-Despliegue/10-Naturaleza-del-Informe/Estandares-y-Marcos.md#L28-L62` |
| ¿Qué parte del informe corresponde a qué sección de arc42 / nivel de C4? | `Guides/Despliegue/Documentacion-Informe-Despliegue/10-Naturaleza-del-Informe/Estandares-y-Marcos.md#L64-L78` |
| Estoy en un escenario o contexto dado: ¿por dónde empiezo? | `Guides/Despliegue/Documentacion-Informe-Despliegue/01-Mapa-Conceptual/Mapa-Conceptual.md#L35-L59` |
| ¿Quién aprueba o aporta cada sección? | `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Actores.md#L62-L77` |
| ¿Cómo escribo para decisor, técnico y operador a la vez? | `Guides/Despliegue/Documentacion-Informe-Despliegue/10-Naturaleza-del-Informe/Audiencia-y-Proposito.md#L69-L110` |
| ¿Qué granularidad de componentes muestro? | `Guides/Despliegue/Documentacion-Informe-Despliegue/20-Arquitectura/Vista-de-Componentes.md#L26-L40` |
| ¿Qué diagramas incluyo? | `Guides/Despliegue/Documentacion-Informe-Despliegue/20-Arquitectura/Vistas-y-Diagramas.md#L62-L80` |
| ¿Cómo narro una decisión sin copiar el ADR? | `Guides/Despliegue/Documentacion-Informe-Despliegue/20-Arquitectura/Decisiones-de-Arquitectura.md#L34-L54` |
| ¿Cómo dibujo el despliegue (nodos, artefactos, entornos)? | `Guides/Despliegue/Documentacion-Informe-Despliegue/30-Despliegue/Topologia-y-Entornos.md#L26-L120` |
| ¿FDD o SCD? ¿MSIX, systemd, contenedor? | `Guides/Despliegue/Documentacion-Informe-Despliegue/30-Despliegue/Distribucion-e-Instalacion.md#L63-L109` |
| ¿Cómo describo la operación con el centro caído y la subida diferida? | `Guides/Despliegue/Documentacion-Informe-Despliegue/30-Despliegue/Operacion-y-Resiliencia.md#L62-L143` |
| ¿FTP o tus? | `Guides/Despliegue/Documentacion-Informe-Despliegue/30-Despliegue/Operacion-y-Resiliencia.md#L92-L104` |
| ¿Cómo trazo RF sin copiar el SRS? | `Guides/Despliegue/Documentacion-Informe-Despliegue/40-Requisitos/Requisitos-Funcionales.md#L26-L53` |
| ¿Cuáles son las características de 25010:2023 y qué cambió desde 2011? | `Guides/Despliegue/Documentacion-Informe-Despliegue/40-Requisitos/Requisitos-No-Funcionales.md#L36-L72` |
| ¿Cómo hago medible un RNF? | `Guides/Despliegue/Documentacion-Informe-Despliegue/40-Requisitos/Requisitos-No-Funcionales.md#L30-L34` |
| ¿En qué orden van las secciones y por qué? | `Guides/Despliegue/Documentacion-Informe-Despliegue/50-Redaccion/Estructura-del-Documento.md#L48-L90` (y el choque H3) |
| ¿Cómo suena un buen informe? | `Guides/Despliegue/Documentacion-Informe-Despliegue/50-Redaccion/Criterio-de-Redaccion.md#L66-L84` |
| ¿Qué errores busco al revisar? | `Guides/Despliegue/Documentacion-Informe-Despliegue/50-Redaccion/Errores-Frecuentes.md#L34-L128` |
| Dame la plantilla | `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Plantilla-del-Informe.md#L24-L232` |
| ¿Cómo valida un agente un informe? | `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Lista-de-Verificacion.md#L83-L114` |
| ¿Qué fuente respalda tal afirmación y con qué fuerza? | `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Referencias.md#L24-L175` |
| ¿Qué quedó sin verificar o sin fijar? | `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Pendientes.md#L40-L71` |
| ¿La guía trata la vista de seguridad, la de datos, costos y capacidad o la presentación oral? (no: extensiones no abordadas) | `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Pendientes.md#L62-L69` |
| ¿Qué tono le toca a la arquitectura, el despliegue, los requisitos o las decisiones en mi escenario? | `Guides/Despliegue/Documentacion-Informe-Despliegue/01-Mapa-Conceptual/Mapa-Conceptual.md#L82-L91` |
| ¿RF-/RNF- propios o los del SRS? (ver H8) | `Guides/Despliegue/Documentacion-Informe-Despliegue/40-Requisitos/Requisitos-Funcionales.md#L32`, `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Pendientes.md#L58` |
| ¿Qué términos se confunden (arquitectura/diseño, estándar/plantilla)? | `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Glosario.md#L79-L87` |

## Fuentes

`Guides/Despliegue/Documentacion-Informe-Despliegue/**`

- Recuentos propios sobre ed622b1: `wc -l` de los 30 archivos, `git log` (con y sin `--follow`) de la carpeta, conteo de bloques Mermaid, de `doc_id` y de filas del glosario.
- `Guides/README.md` (categorías de Guides) y los árboles `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/`, `Guides/Arquitectura/Organizacion-Estilo-Rest-API/` y `Guides/Media-File/Tus-Service/`, consultados sólo para comprobar destinos de enlaces y relaciones.
- Comprobación de enlaces: resolución de cada enlace relativo `](…)` de los 30 archivos contra el árbol de ed622b1, excluyendo bloques de código.
