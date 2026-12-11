# 14 · Convenciones y glosario

> **Propósito**: lo que conviene saber antes de leer cualquier guía de Lab-Documentos: cómo se identifica un documento (frontmatter, `doc_id`, `status`, `last_review`), cómo se marca de dónde sale cada afirmación (niveles de autoridad y marcas de evidencia), por qué el mismo prefijo significa cosas distintas en cada guía y qué términos cruzan guías con sentidos distintos. Sólo lo que se repite entre guías o choca; lo propio de cada dominio está en su índice.
> **Fuente primaria**: las cinco piezas de convenciones (`Convenciones.md` de cuatro guías «Study-Guide» y de IA-Model), los cuatro glosarios de anexo y el esquema de frontmatter del SDEI, más el registro `tools/docs-guard/prefijos.txt` y un relevamiento del frontmatter de los 478 archivos Markdown del repo (ver §2).
> **Vigencia**: ia-db 3.0 · Lab-Documentos main ed622b1 (2026-12-09) · generado 2026-12-10

Las rutas citadas son relativas a la raíz del repo. Abreviaturas de guía usadas en este índice:

| Sigla | Guía (carpeta) | Índice dueño |
|---|---|---|
| DOC | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/` | 01 |
| INF | `Guides/Despliegue/Documentacion-Informe-Despliegue/` | 02 |
| COD | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/` | 03 |
| API | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/` | 04 |
| IAM | `Guides/IA/IA-Model/` | 10 |
| SDEI | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/` | 12 |
| FC | `Concepts/Framework-Concept/` | 13 |

## §1 En una pantalla

- **Hay tres generaciones de convenciones, no una.** (a) Las cuatro guías «Study-Guide» de julio de 2026 (DOC, COD, API, INF) comparten un `MARCO-CONVENCIONES` casi idéntico: frontmatter de diez campos, estructura de siete secciones y prefijos `ESC-/CTX-/ACT-/FAM-` más `TEM-/ANEXO-` (COD, API, INF) o `DOC-/MET-/ARQ-` (DOC) (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Convenciones.md#L22-L75`; `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/00-Marco-de-Referencia/Convenciones.md#L24-L76`). (b) El SDEI (octubre-noviembre de 2026) formaliza ese esquema como contrato verificable por la compuerta `docs-guard`, con vocabulario cerrado y registro cerrado de prefijos (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Esquema-Frontmatter-Y-Prefijos.md#L17-L19`). (c) IA-Model (noviembre de 2026) adopta el frontmatter y agrega reglas propias: `owner` sólo con un `ACT-NN`, prefijo `IAM-`, citado APA y bloque «protocolo» para cifras (`Guides/IA/IA-Model/Convenciones.md#L58-L87`; `Guides/IA/IA-Model/Convenciones.md#L106-L113`; `Guides/IA/IA-Model/Convenciones.md#L193-L197`).
- **El resto de las guías no sigue ese esquema**: GitFlow, Testing, GitHub Actions, Dot-NET y Metodología de entorno tienen frontmatter con valores fuera del vocabulario (`origin: agente`, `origin: ai-assisted`, `status: en construcción`, `confidence` en texto libre); siete carpetas y dos archivos de la raíz no tienen frontmatter (ver §2.2).
- **La compuerta sólo vigila el SDEI.** `docs-guard` corre por defecto sobre la carpeta del SDEI, más `AGENTS.md` en enlaces, `ai`, estructura y trazas, y `README.md` y `Guides/README.md` sólo en trazas (`scripts/ci-local.sh#L49-L53`; `.github/workflows/docs-guard.yml#L36-L49`; `.github/workflows/docs-guard.yml#L64-L65`, donde el valor por defecto rige para todos los disparadores). Lo demás no se valida: por eso conviven `doc_id` repetidos y prefijos sin registrar.
- **Niveles de autoridad**: COD tiene tres (normativo, convención de facto, criterio propio); API e INF tienen cuatro (agregan «guía de organización» o «marco»); el SDEI rotula **[criterio propio]**; IA-Model separa hecho, inferencia y criterio propio; las guías fuera de ese esquema tienen marcas propias (ver §5).
- **Prefijos que chocan**: `ESC-1` es «Desarrollo de software nuevo» en DOC, «Sistema nuevo» en COD, «API nueva» en API y «Solución en diseño» en INF; `ACT-01` es Product Owner en DOC y arquitecto en COD, API e INF. `MARCO-CONVENCIONES`, `MARCO-ESCENARIOS`, `MARCO-CONTEXTOS` y `MARCO-ACTORES` están declarados cuatro veces cada uno (ver §6 y §10).
- **Glosario**: hay cuatro anexos de glosario (COD, INF, DOC, SDEI) más el glosario bilingüe de IA-Model dentro de su marco; API no tiene el suyo aunque su convención lo enlaza. Los términos que cambian de sentido entre guías («capa», «solución», «artefacto», «traza», «escenario», «compuerta», «doble audiencia») están en §7; dónde está el glosario de cada guía, en §7.4.

## §2 Inventario

### §2.1 Las fuentes de este índice

| Archivo | Líneas | `doc_id` | `status` | `last_review` |
|---|---:|---|---|---|
| `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Convenciones.md` | 107 | `MARCO-CONVENCIONES` | vigente | 2026-07-18 |
| `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/00-Marco-de-Referencia/Convenciones.md` | 130 | `MARCO-CONVENCIONES` | vigente | 2026-07-19 |
| `Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Convenciones.md` | 161 | `MARCO-CONVENCIONES` | vigente | 2026-07-20 |
| `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Convenciones.md` | 161 | `MARCO-CONVENCIONES` | vigente | 2026-07-21 |
| `Guides/IA/IA-Model/Convenciones.md` | 387 | `IAM-M3` | borrador | 2026-11-07 |
| `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Esquema-Frontmatter-Y-Prefijos.md` | 218 | `ANX-SDEI-ESQUEMA` | borrador | 2026-11-02 |
| `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Glosario.md` | 126 | `ANEXO-GLOSARIO` | vigente | 2026-07-18 |
| `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/99-Anexos/Glosario.md` | 245 | `ANEXO-GLOSARIO` | vigente | 2026-07-20 |
| `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Glosario.md` | 87 | `ANEXO-GLOSARIO` | vigente | 2026-07-21 |
| `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Glosario.md` | 108 | `ANX-SDEI-GLOSARIO` | borrador | 2026-11-02 |

Complementos: `tools/docs-guard/prefijos.txt` (42 líneas, el registro que lee la compuerta), `Guides/IA/IA-Model/Marco-De-Referencia.md` §5 (glosario bilingüe de IA-Model) y `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/00-Marco.md` §5 (tabla de convenciones del SDEI).

### §2.2 Frontmatter por guía (relevamiento propio)

Método: script de solo lectura sobre la copia de ed622b1; un archivo «tiene frontmatter» si empieza con `---` y cierra el bloque; se cuentan las claves `clave: valor` del bloque. Se comprobó que ningún `.md` usa fin de línea CRLF, así que ninguno quedó afuera por eso.

| Carpeta | `.md` | Con frontmatter | Con `doc_id` | Prefijos de `doc_id` | `status` | `last_review` |
|---|---:|---:|---:|---|---|---|
| DOC | 59 | 59 | 59 | `DOC` 30, `ARQ` 7, `FAM` 7, `MET` 6, `MARCO` 4, `ANEXO` 3, `GUIA`, `MAPA` | vigente | 2026-07-18 |
| COD | 38 | 38 | 38 | `TEM` 21, `FAM` 6, `MARCO` 4, `ANEXO` 4, `ANALISIS`, `GUIA`, `MAPA` | vigente | 2026-07-19 a 07-20 |
| API | 56 | 55 | 55 | `TEM` 40, `FAM` 10, `MARCO` 4, `ANEXO` 1 | vigente | 2026-07-20 |
| INF | 30 | 30 | 30 | `TEM` 14, `FAM` 5, `ANEXO` 5, `MARCO` 4, `GUIA`, `MAPA` | vigente | 2026-07-21 |
| SDEI | 60 | 58 | 41 | `DOC` 10, `DEMO` 9, `ANX` 8, `TEM` 7, `GP` 3, `AUD`, `IDX`, `MAPA`, `MARCO` | borrador (41) | 2026-10-27 a 11-07 |
| IAM | 15 | 15 | 15 | `IAM` 15 | borrador (15) | 2026-11-07 a 11-10 |
| FC | 22 | 15 | 15 | `FC` 14, `GUIA` 1 | borrador 14, vigente 1 | 2026-10-26 a 11-02 |
| `Guides/GitFlow/` | 6 | 6 | 6 | `GF`, `GHF` | vigente | 2026-08-23 a 09-01 |
| `Guides/Testing/` | 23 | 12 | 12 | `E2E`, `GF`, `GHA`, `GHF` | vigente | 2026-08-23 a 09-09 |
| `Guides/Despliegue/GitHub-Action-Guide/` | 1 | 1 | 1 | `GHA` | vigente | 2026-08-31 |
| `Guides/Dot-NET-Arquitectura-Guide/` | 15 | 2 | 2 | `GUIA` | vigente, «en construcción» | 2026-09-24 a 09-25 |
| `Guides/Metodologia-Entorno-Desarrollo/` | 14 | 1 | 1 | `GUIA` | vigente | 2026-10-09 |
| `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/` | 24 | 2 | 2 | `GUIA` | vigente | 2026-11-11 a 11-15 |
| `Guides/Otros/Seguridad-Red-Windows-Guide/` | 2 | 2 | 2 | `GUIA`, `CUADERNO` | vigente | 2026-09-18 |
| Sin frontmatter | 39 | 0 | 0 | — | — | — |
| `tools/` | 71 | 42 | 31 | `TEM`, `ANX`, `RD`, `DEMO`, `FIX`, `IDX`, `ZZZ` (fixtures) | borrador, draft, obsoleto | 2026-10-27 a 10-28 |
| Raíz (`AGENTS.md`, `README.md`, `Guides/README.md`) | 3 | 3 | 3 | `IDX`, `LAB`, `GUIAS` | vigente 2, borrador 1 | 2026-10-28 |

«Sin frontmatter» suma `Guides/Despliegue/DevOps-Guide/` (4), `Guides/IA/Claude-Guide/` (3), `Guides/IA/SDD-Guide/` (4), `Guides/IA/references/` (18), `Guides/Media-File/Tus-Service/` (2), `Guides/Metodologia-Agiles/Scrum-Guide/` (4), `Guides/UX-UI-Design/UX-UI-Guide/` (2), `CHANGELOG.md` y `.github/pull_request_template.md`. Total del repo: 478 archivos `.md` (`git ls-tree` de ed622b1; uno tiene «ñ» en el nombre y un conteo que filtre nombres entrecomillados da 477), 341 con frontmatter, 313 con `doc_id`.

Valores observados fuera de los fixtures: `origin` `ia-assisted` 219, `ia-generated` 41, `agente` 19, `ai-assisted` 3 y **ninguno `human`**; `status` `vigente` 210, `borrador` 71, `en construcción` 1; `confidence` `alta` 219, `media` 60, texto libre 3. Tampoco hay ningún `obsoleto` fuera de `tools/`. Para filtrar por vigencia no hay un esquema único: `status` y `last_review` donde hay frontmatter, `version` donde la guía la declara (Dot-NET, Metodología de entorno, AI Layer) y nada en las carpetas sin frontmatter.

## §3 Mapa de la estructura interna: qué responde cada fuente

| Pregunta | Dónde está la respuesta |
|---|---|
| ¿Qué campos lleva un frontmatter y qué valores admite cada uno? | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Esquema-Frontmatter-Y-Prefijos.md#L41-L56` |
| ¿Qué es `delivery` y por qué no es `audience`? | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Esquema-Frontmatter-Y-Prefijos.md#L58-L66` |
| ¿Qué lleva el README de un cuerpo (`corpus_id`, `version`) y una página de ayuda? | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Esquema-Frontmatter-Y-Prefijos.md#L68-L78` |
| ¿Cómo resuelve una traza `traces: [ID@1.0]`? | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Esquema-Frontmatter-Y-Prefijos.md#L80-L106` |
| ¿Qué prefijos están registrados y cuáles son internos o externos? | `tools/docs-guard/prefijos.txt#L1-L42` (manda) y su explicación en `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Esquema-Frontmatter-Y-Prefijos.md#L108-L153` |
| ¿Qué error da la compuerta ante cada defecto de frontmatter? | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Esquema-Frontmatter-Y-Prefijos.md#L196-L202` |
| ¿Cómo está escrita cada guía «Study-Guide» (estructura de 7 secciones)? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Convenciones.md#L63-L75` y sus pares en COD, API e INF |
| ¿Qué nivel de autoridad tiene una afirmación? | COD `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/00-Marco-de-Referencia/Convenciones.md#L84-L96`; API `Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Convenciones.md#L84-L97`; INF `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Convenciones.md#L84-L97` |
| ¿Cómo cita IA-Model y qué exige a cada tipo de fuente? | `Guides/IA/IA-Model/Convenciones.md#L104-L140` |
| ¿Cómo se publica una cifra medida en IA-Model? | `Guides/IA/IA-Model/Convenciones.md#L193-L199` (bloque «protocolo») |
| ¿Qué se revisa por calendario y qué por evento? | `Guides/IA/IA-Model/Convenciones.md#L251-L289` |
| ¿Qué siglas de controles hay en el SDEI (PR-, AI-, AK-, G, CL-)? | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Glosario.md#L26-L37` |
| ¿Qué pares de términos se confunden? | COD `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/99-Anexos/Glosario.md#L230-L245`; INF `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Glosario.md#L79-L87`; DOC `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Glosario.md#L120-L126` |

## §4 Conceptos y decisiones clave

### §4.1 El frontmatter común y sus tres versiones

Los diez campos son los mismos en las tres generaciones; lo que cambia es qué vocabulario se admite y si alguien lo verifica.

| Campo | Study-Guide (DOC, COD, API, INF) | SDEI (contrato de `docs-guard`) | IA-Model |
|---|---|---|---|
| `doc_id` | Prefijo de la guía, sin registro | Prefijo del registro cerrado, guion y sufijo en mayúsculas | `IAM-M0`..`IAM-M3`, `IAM-01`..`IAM-11` |
| `doc_type` | 6 valores: `tema`, `marco-de-referencia`, `familia`, `mapa`, `anexo`, `indice` | 15 valores (suma `anexo-referencias`, `guia-practica`, `guia-de-estudio`, `operativa`, `study-note`, `rrd`, `proceso`, `ficha`, `registro-audiencias`) | 5 (sin `familia`) |
| `status` | `vigente`, `borrador`, `obsoleto` | Igual; pasar a `vigente` es acto de una persona | Igual; obsoleto con el reemplazo en `traces` |
| `origin` | `human`, `ia-assisted`, `ia-generated` | Igual; gatilla la revisión según origen (`CQ-14`) | Igual |
| `confidence` | `alta`, `media`, `baja`; obligatorio si `origin` no es `human` | Igual | Igual |
| `owner` | Texto libre (nombre de la guía) | Texto | Sólo el ID del actor (`ACT-06`) |
| `last_review` | `AAAA-MM-DD` | Igual; aviso a los 365 días | Fecha de la última revisión deliberada, no del último commit |
| `audience` | `[humano, agente]` | Lista cerrada de 10 valores; `agente` sólo como valor heredado | `[humano, agente]` |
| `traces` | «IDs de documentos relacionados» | Cada traza tiene que resolver; puede ser `[]` | Prerrequisitos del grafo más el siguiente de la ruta |
| Extra | — | `description` obligatorio (10 a 160 caracteres); `delivery` opcional | `entorno_validado` en documentos con laboratorio |

Fuentes: `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/00-Marco-de-Referencia/Convenciones.md#L41-L60`, `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Esquema-Frontmatter-Y-Prefijos.md#L41-L56`, `Guides/IA/IA-Model/Convenciones.md#L38-L73` y `Guides/IA/IA-Model/Convenciones.md#L273-L287`.

Reglas comunes a las tres: los campos que no aplican se omiten, no se dejan vacíos (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Convenciones.md#L40-L42`), y `origin` con `confidence` son «el mecanismo por el cual un lector distingue lo verificado de lo inferido» (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Convenciones.md#L59`). La excepción explícita: el SDEI exige `traces` aunque sea `[]` (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Esquema-Frontmatter-Y-Prefijos.md#L54`).

**`corpus_id` y `version` viven sólo en el README de un cuerpo**; un tema no repite la versión (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Esquema-Frontmatter-Y-Prefijos.md#L77-L78`). Hoy el único cuerpo declarado es `SDEI` (`AGENTS.md#L36`). IA-Model, en cambio, no tiene campo `version` y lee la vigencia en `last_review` (`Guides/IA/IA-Model/Convenciones.md#L70-L73`); Dot-NET, Metodología de entorno y AI Layer sí ponen `version` en cada guía (relevamiento de §2.2).

**`audience` orienta, `delivery` entrega.** El agente es un lector, no una audiencia: hereda la de su usuario. Por eso `agente` queda en el vocabulario sólo como valor heredado, y las cuatro guías Study-Guide y IA-Model, que escriben `audience: [humano, agente]`, usan hoy ese valor heredado (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Esquema-Frontmatter-Y-Prefijos.md#L58-L64`).

### §4.2 Estados y vigencia

| Estado | Quién lo cambia | Fuente |
|---|---|---|
| `borrador` → `vigente` | Una persona (clase H en el SDEI) | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/00-Marco.md#L186` |
| `vigente` → `obsoleto` | Con el `doc_id` del reemplazo en `traces` (IA-Model) | `Guides/IA/IA-Model/Convenciones.md#L286-L287` |
| `last_review` > 365 días | Aviso del carril programado (`frescura`), nunca bloquea | `tools/docs-guard/dg.py#L33` |

Lectura práctica: las cuatro guías Study-Guide figuran íntegras como `vigente` con revisiones de julio de 2026; el SDEI e IA-Model figuran íntegros como `borrador` pese a ser más nuevos y estar más verificados. `status` mide el acto de promoción, no la calidad.

### §4.3 Trazas e identificadores estables

En todas las guías los enlaces citan el identificador porque «los archivos se mueven, los IDs no» (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Convenciones.md#L26`). Sólo el SDEI lo hace verificable:

- Nivel 1: `traces: [ID]` o `[ID@MAYOR.MENOR]` en el frontmatter. Nivel 2: `ruta#Símbolo@SHA` en una ficha, hacia el código (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Esquema-Frontmatter-Y-Prefijos.md#L84-L87`).
- El registro se genera solo con los `doc_id` de todo el repositorio y los encabezados que empiezan con un ID (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Esquema-Frontmatter-Y-Prefijos.md#L89-L92`).
- Un ID declarado dos veces es ambiguo y da rojo (`traza-ambigua`); además, declarar un ID que otro archivo ya declara da `id-duplicado` aunque nadie lo trace (`tools/docs-guard/dg.py#L21-L24`).
- Entre repositorios, la cita es `Repo@ancla:corpus_id/doc_id` con enlace permanente al SHA (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/00-Marco.md#L181`).

### §4.4 Estructura del documento temático

DOC, COD, API e INF imponen la misma estructura de siete secciones; dicen que la fija el Profile `Study-Guide-Documentation`, que no está en el repo (ver 03 §7.8): resumen ejecutivo, definición, aplicación por escenario (las cuatro `ESC` y los `CTX`), ejemplos concretos, preguntas guía, criterios de calidad y anexo (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Convenciones.md#L63-L75`). Una fila de escenario que no aplica se conserva y se explica. DOC la declara «sin variaciones»; COD, API e INF admiten una sola desviación cada una:

| Guía | Desviación admitida | Fuente |
|---|---|---|
| DOC | Ninguna declarada | — |
| COD | Variante de catálogo (`TEM-ANTI`) | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/00-Marco-de-Referencia/Convenciones.md#L78-L80` |
| API | Variante de catálogo (`TEM-STATUS`) | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Convenciones.md#L78-L80` |
| INF | Variante de redacción (familia `FAM-RED`, pares «así no / así sí») | `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Convenciones.md#L78-L80` |
| IAM | Plantilla propia de seis secciones con «bloque didáctico» | `Guides/IA/IA-Model/Convenciones.md#L299-L358` |

### §4.5 Reglas de estilo que se repiten

| Regla | Dónde |
|---|---|
| Prosa técnica en las zonas narrativas; listas sólo para enumeraciones reales; tablas sin celdas largas; diagramas en Mermaid | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Convenciones.md#L97-L101` (igual en COD, API, INF) |
| Un concepto se desarrolla en un solo documento; el resto enlaza | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Convenciones.md#L105-L107`; en IA-Model, la regla vive una vez y se cita (`Guides/IA/IA-Model/Convenciones.md#L16-L19`) |
| Términos técnicos establecidos en inglés se dejan en inglés y se registran en el glosario | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Convenciones.md#L131-L133`; `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Convenciones.md#L115-L117` |
| Forma canónica única por término, cursiva en la primera aparición, sigla expandida la primera vez | `Guides/IA/IA-Model/Marco-De-Referencia.md#L120-L143` |
| Castellano rioplatense con voseo; jerarquía de autoridad lingüística RAE/ASALE y guía de estilo de Microsoft | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/00-Marco.md#L188-L189` |
| Diagramas C4 dibujados con `flowchart` y `subgraph`, no con `C4Context` | `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Convenciones.md#L109-L111` |
| Mermaid que no compila bloquea la promoción del documento | `Guides/IA/IA-Model/Convenciones.md#L282-L285` |
| Dominio de ejemplo compartido: sistema de reserva de salas (DOC, COD, API); INF usa gestión de audiencias | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Convenciones.md#L105`; `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Convenciones.md#L105` |
| Ejemplos sintéticos, declarados como tales; nada de repositorios privados | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/00-Marco-de-Referencia/Convenciones.md#L106`; SDEI: alias para lo privado, sin rutas, IP, hosts ni usuarios (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/00-Marco.md#L187`) |

## §5 De dónde sale cada afirmación: niveles de autoridad y marcas

### §5.1 Niveles de autoridad por guía

| Nivel | COD (3) | API (4) | INF (4) | Cómo se marca |
|---|---|---|---|---|
| Normativo | Publicado por Microsoft | RFC, OpenAPI, documentación de Microsoft | ISO/IEC/IEEE, RFC, OMG, Microsoft | COD: la página de Microsoft Learn o del SDK; API: `N-xx` y sección exacta; INF: `N-xx` y designación exacta |
| Guía de organización / marco | — | Microsoft, Google, Zalando: vale para quien la adopta | arc42, C4, TOGAF, SAD de RUP | Se nombra la organización o el marco |
| Convención de facto | Práctica dominante sin especificación | Igual, con evidencia `P-xx` | Igual, con evidencia | Se declara como convención |
| Criterio propio | «esta guía recomienda» | Igual | Igual | Fórmula literal |

Fuentes: `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/00-Marco-de-Referencia/Convenciones.md#L84-L92`, `Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Convenciones.md#L84-L93`, `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Convenciones.md#L84-L93`.

Las tres coinciden en que es «la convención más importante de la guía», y cada una trae su advertencia: Clean Architecture presentada como estándar de Microsoft (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/00-Marco-de-Referencia/Convenciones.md#L94`), casi nada de lo llamado «REST» es REST según Fielding (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Convenciones.md#L97`), «arc42 no es un estándar» (`Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Convenciones.md#L95`). DOC no define niveles: exige citar estándares por designación exacta «solo cuando lo que se les atribuye es verificable» y declarar el criterio propio (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Convenciones.md#L89-L93`).

### §5.2 Identificadores de fuente: mismas letras, listas distintas

| Guía | Prefijos de fuente en su `ANEXO-REFERENCIAS` | Fuente |
|---|---|---|
| COD | `N-xx` normativo, `F-xx` de facto y `O-xx` obras (p. ej., `O-05` Cockburn); su convención no enumera los prefijos | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/99-Anexos/Referencias.md#L175-L177` |
| API | La convención enumera cuatro (`N-`, `F-`, `O-`, `P-`), pero su anexo declara cinco: agrega `G-` guía de organización (Google, Zalando…) | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Convenciones.md#L37`; `Guides/Arquitectura/Organizacion-Estilo-Rest-API/99-Anexos/Referencias.md#L24-L34` |
| INF | `N-`, `G-` guías de organización y marcos con autor, `O-`, `F-`, `P-` | `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Convenciones.md#L37` |
| DOC | Sin IDs de fuente ni `Referencias.md`: cita estándares por designación exacta | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Convenciones.md#L91` |
| SDEI, IAM | Sin IDs: APA 7 autor-año; el SDEI enlaza anclas `ref-apellido-año` | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/00-Marco.md#L182`; `Guides/IA/IA-Model/Convenciones.md#L106-L113` |

`N-01` es Framework Design Guidelines en COD, RFC 9110 en API e ISO/IEC/IEEE 42010:2022 en INF (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/99-Anexos/Referencias.md#L30`; `Guides/Arquitectura/Organizacion-Estilo-Rest-API/99-Anexos/Referencias.md#L48`; `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Referencias.md#L46`): los IDs de fuente son locales a cada guía. Una cita `N-xx` sólo se resuelve dentro del `99-Anexos/Referencias.md` de su guía.

### §5.3 Marcas de evidencia en el texto

| Marca | Guía | Qué significa | Fuente |
|---|---|---|---|
| «esta guía recomienda» | COD, API, INF (y 2 archivos de DOC, 1 de AI Layer) | Criterio propio | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Convenciones.md#L93` |
| **[criterio propio]** | SDEI (18 archivos) | Lo que no sale de una fuente, separado de los hechos | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/00-Marco.md#L183` |
| `[Compilado: ruta, l. x–y]` / `[Fragmento ilustrativo: motivo]` | SDEI (15 archivos con la segunda) | Origen de cada fragmento de código | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/00-Marco.md#L185` |
| «criterio de esta guía» | IAM (4 archivos), API (16), FC (8), COD (3), INF, Dot-NET, Metodología de entorno | Criterio del autor, nunca disfrazado de hecho | `Guides/IA/IA-Model/Convenciones.md#L132-L140` |
| **[ilustrativo]** en el título del ejemplo | IAM | Se lee, no se corre; no promete salida | `Guides/IA/IA-Model/Convenciones.md#L144-L151` |
| «no verificado», «requiere verificación» | IAM (regla dura); aparece en DOC, API, SDEI, COD | Lo no comprobado no se afirma | `Guides/IA/IA-Model/Convenciones.md#L138-L140` |
| Bloque «protocolo» colapsable | IAM | Toda cifra medida con su corrida | `Guides/IA/IA-Model/Convenciones.md#L193-L199` |
| `confidence` en texto libre («alta en lo capturado en laboratorio; media en lo rotulado como criterio…») | Dot-NET, Metodología de entorno | Mezcla el nivel de confianza con la marca de evidencia | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L8` |

Conteo de archivos: `grep -rli` sobre `Guides/` y `Concepts/` de la copia, por carpeta de guía (para `[Fragmento ilustrativo` con el corchete; sin él son 16).

### §5.4 Marcas de las guías fuera del esquema común

Las guías que no usan el frontmatter normado tienen su propio sistema de marcas, y las letras se reutilizan con otro sentido: `[E]` es evidencia en GitHub Actions y E2E, pero GitFlow no la tiene; `[Bnn]` de Metodología de entorno es una fuente bibliográfica.

| Guía | Fuente externa | Criterio propio | Comprobado | No comprobado | Fuente |
|---|---|---|---|---|---|
| GitFlow | **[F]** (Anexo E) | **[C]** convención del equipo | — | — | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L25-L35` |
| GitHub Actions | **[F: ID]** | **[C]** | **[E: ID]** con fecha de lectura | — | `Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L38-L48` |
| E2E | — | **[C]** | **[E: ruta]**, **[V]** por ejecución | — | `Guides/Testing/E2E-Guide/Quick-Guide-ABM.md#L27-L33` |
| Dot-NET | `[Autor, año]` (Anexo E) | «Criterio de esta guía» | Salida registrada, **[Compilado]**, **[Compilado sin captura]** | **[Fragmento ilustrativo: motivo]** | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L81-L91` |
| Metodología de entorno | `[Bnn]` (Anexo D), experimento `En-m` | **[criterio]** | **[observado]** | **[no verificado]**, **[interpretación]** | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L85-L97` |
| AI Layer | `[REF-nn]` (Anexo D) | «criterio de la guía» | Corrida registrada; tasa k de M con IC95 de Clopper-Pearson | NO VERIFICADO, NO EJECUTADO | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L153-L161` |
| FC (libro MAUI) | `[archivo:líneas]` | — | — | NO VERIFICADO, NO EJECUTADO, ESPECULACIÓN, HISTÓRICO (fecha), VARIANTE NO FUSIONADA | `Concepts/Framework-Concept/MAUI-Framework-Developer-Guide.md#L85-L97` |

Las siete carpetas sin frontmatter (§2.2) tampoco marcan procedencia: ninguna de las marcas de §5.3 y §5.4 aparece en ellas (búsqueda sobre la copia), así que no separan norma, práctica y criterio propio.

## §6 Prefijos: tabla por guía y choques

### §6.1 Prefijos del aparato de cada guía

| Prefijo | DOC | COD | API | INF | SDEI | IAM | Registro |
|---|---|---|---|---|---|---|---|
| `ESC-` | 4: `ESC-1`..`ESC-4` | 4 | 4 (+ `ESC-4a`, `ESC-4b`) | 4 | `ESC-SDEI-1`..`4` | `ESC-01`..`ESC-07` | interno |
| `CTX-` | 3 | 4 | 4 | 4 | `CTX-SDEI-1`..`4` | `CTX-01`..`CTX-06` | interno |
| `ACT-` | 10 | 6 | 7 | 8 | `ACT-SDEI-1`..`6` | `ACT-01`..`ACT-06` | interno |
| `FAM-` | familias documentales | familias temáticas | familias temáticas | familias temáticas | — | — | interno |
| `TEM-` | — (usa `DOC-`) | temas | temas | temas | `TEM-SDEI-01`..`07` | — (usa `IAM-NN`) | interno |
| `DOC-`, `MET-`, `ARQ-` | tipo de documento, método ágil, modelo de arquitectura | — | — | — | `DOC-` también en SDEI | — | interno |
| `ANEXO-` | anexos | anexos | anexos | anexos | — (usa `ANX-`) | — | **no registrado** |
| `MARCO-` / `MAPA-` | sí | sí | `MARCO-` | sí | `MARCO-SDEI`, `MAPA-SDEI` | — | interno |
| `IAM-` | — | — | — | — | — | todo el cuerpo | **no registrado** |

Fuentes: `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Convenciones.md#L26-L34`, `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/00-Marco-de-Referencia/Convenciones.md#L28-L35`, `Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Convenciones.md#L28-L35`, `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Convenciones.md#L28-L35`, `Guides/IA/IA-Model/Convenciones.md#L76-L87`, `tools/docs-guard/prefijos.txt#L7-L32`. Cantidades de `ESC`, `CTX` y `ACT`: encabezados y filas de cada `00-Marco-de-Referencia/` y de `Guides/IA/IA-Model/Marco-De-Referencia.md#L57-L106`. El registro tiene 32 prefijos: 23 internos y 9 externos (`tools/docs-guard/prefijos.txt#L8-L42`).

### §6.2 El mismo identificador, cosas distintas

| ID | DOC | COD | API | INF |
|---|---|---|---|---|
| `ESC-1` | Desarrollo de software nuevo | Sistema nuevo | API nueva | Solución en diseño |
| `ESC-4` | Evaluación de un producto sólo desde afuera | Evaluación de código ajeno | Evaluación de una API ajena | Evaluación de una solución ajena |
| `CTX-1` | Web y cliente interactivo | Aplicación web o cliente interactivo | API pública | Monolito desplegable único |
| `CTX-3` | Fullstack | Biblioteca reutilizable | Backend de aplicación propia | Sistema distribuido en el borde |
| `ACT-01` | Product Owner | Arquitecto de software | Arquitecto de API | Arquitecto de la solución |
| `ACT-03` | Arquitecto de software | Responsable técnico | Desarrollador consumidor | Solicitante técnico |

Fuentes: `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Escenarios.md#L55`, `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/00-Marco-de-Referencia/Escenarios.md#L40`, `Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Escenarios.md#L48`, `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Escenarios.md#L53`, para `CTX` `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Contextos.md#L26-L28`, `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/00-Marco-de-Referencia/Contextos.md#L89`, `Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Contextos.md#L109`, `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Contextos.md#L131`, y `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Actores.md#L28-L30`, `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/00-Marco-de-Referencia/Actores.md#L28-L30`, `Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Actores.md#L28-L30`, `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Actores.md#L26` y `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Actores.md#L36`. En IA-Model, `ESC-01` es entender y elegir un modelo, `CTX-01` el equipo local sólo CPU y `ACT-01` el estudiante-lector (`Guides/IA/IA-Model/Marco-De-Referencia.md#L59`; `Guides/IA/IA-Model/Marco-De-Referencia.md#L80`; `Guides/IA/IA-Model/Marco-De-Referencia.md#L101`). Fuera de estas guías, `ESC-01` es además «se escribe una pantalla nueva» en E2E y «Windows + Visual Studio» en Metodología de entorno (`Guides/Testing/E2E-Guide/Beginner-Guide.md#L255`; `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L385`).

Regla de lectura: **un `ESC-n`, `CTX-n` o `ACT-nn` sin guía no significa nada**. Siempre resolverlo contra el `00-Marco-de-Referencia/` de la guía donde aparece. El SDEI lo resolvió para su cuerpo agregando el `corpus_id` como segundo segmento (`ESC-SDEI-1`, `ANX-SDEI-CQ`), «porque el registro es único para todo el repositorio y otras guías ya declaran `ESC-1` o `MARCO-CONVENCIONES`» (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Esquema-Frontmatter-Y-Prefijos.md#L151-L153`). FC hizo lo mismo con su prefijo propio `FC-` (`tools/docs-guard/prefijos.txt#L19-L20`).

### §6.3 Choques de siglas fuera de los `doc_id`

| Sigla | Sentido A | Sentido B |
|---|---|---|
| `P` | `P-xx`: fuente de evidencia de plataformas reales (API, INF) | Clase de intervención P, «propone un agente o una persona» (SDEI, `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Glosario.md#L54`) |
| `G` | `G-xx`: guía de organización o marco con autor (INF y el anexo de API) | `G1`–`G4`: guarda de merge de la conformación automática (SDEI, `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Glosario.md#L35`) |
| `RF` | Prefijo externo registrado: requisito funcional (`tools/docs-guard/prefijos.txt#L34`) | «veredicto RF-02» de un expediente, en IA-Model (`Guides/IA/IA-Model/Convenciones.md#L18-L19`) |
| `N` | `N-xx`: fuente normativa (COD, API, INF), local a cada guía | `N09 §7`: documento de expediente citado en el registro (`tools/docs-guard/prefijos.txt#L1`) |
| `PR-`, `AI-`, `AK-`, `CL-` | Grupos de controles, anti-inyección y clases de pieza del SDEI | Las seis familias «no se mezclan» (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Glosario.md#L28-L37`) |
| `P-n`, `T-n` (capa de IA) | `P-1`…`P-10`: principios del libro de integración (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L186-L216`) | `P-1`…`P-9`: otros principios, los del libro conversacional, más sus `T-1`…`T-8` del turno (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L223-L239`); citar siempre con el libro (ver 09) |
| `SA-`, `AG-` (material importado) | En `Guides/IA/references/`: `SA-02` Product Manager / Analista de Negocio, `SA-03` Analista de Negocio Senior, `SA-05` Especialista DX (`Guides/IA/references/refinamiento_docs/prompt_refinanmiento.md#L44-L73`); `AG-03` es el especialista DX (ver 10) | En la guía UX, `SA-03` es la documentación de UX que parte de los casos de uso de `SA-02` (`Guides/UX-UI-Design/UX-UI-Guide/metodologia-uix-ux.md#L61`); el Estudio de Scrum agrupa `AG-02/AG-03` como especificación funcional y UX (`Guides/Metodologia-Agiles/Scrum-Guide/Estudio-Guide.md#L38`; ver 11) |
| `E-`, `C-`, `A-` (ramas) | En `GF-GUIA`: `E-08` rechazo de un cambio, `C-1` sin release abierta, actor `A-OPS` | En `GHA-00`: `E-08` corte de versión y release, `C-1` runner alojado por GitHub, actor `A-DEVOPS`; tabla completa: ver 08 §8.4 |

### §6.4 Prefijos de la industria (externos)

DOC usa dentro de sus ejemplos `RF-`, `RNF-`, `RN-`, `CU-`, `ADR-`, `TC-`, `RSK-` y `FLU-` (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Glosario.md#L103-L116`); COD sólo `ADR-`, `RN-` y `CU-` (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/00-Marco-de-Referencia/Convenciones.md#L37`). El registro los declara **externos**: se resuelven contra el SHA del `source.lock` del sistema documentado; sin `source.lock` sólo avisan («no verificable») y con él bloquean. El registro suma `NB-` (necesidad de negocio) (`tools/docs-guard/prefijos.txt#L33-L42`).

## §7 Glosario de términos que cruzan guías

Sólo términos que aparecen en dos o más guías, o cuyo sentido cambia entre guías. Columna G: glosario (COD, INF, DOC, SDEI, IAM); la definición es un resumen.

### §7.1 Términos con sentidos distintos (choques)

| Término | Sentido en una guía | Sentido en otra | Fuentes |
|---|---|---|---|
| Capa | COD: agrupación lógica del código por responsabilidad (*layer*), distinta de *tier* | SDEI: nivel del microtexto de un campo (`etiqueta · pista · info · ejemplo · validacion`); IAM: capa estable o volátil del contenido | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/99-Anexos/Glosario.md#L50`; `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Glosario.md#L50`; `Guides/IA/IA-Model/Convenciones.md#L253-L260` |
| Solución | COD: agrupador de proyectos para las herramientas (`.sln`, `.slnx`); no es unidad de despliegue | INF: arquitectura de solución (TOGAF), o en su acepción práctica el sistema propuesto o construido | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/99-Anexos/Glosario.md#L198`; `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Glosario.md#L29`; `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Convenciones.md#L97` |
| Artefacto | DOC: documento concreto y nombrado, con dueño y audiencia | INF: pieza física desplegable sobre un nodo (UML) | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Glosario.md#L32`; `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Glosario.md#L37` |
| Traza | DOC: vínculo entre dos elementos que permite seguir un requisito hasta su verificación | SDEI: dependencia declarada en `traces` que tiene que resolver contra el registro | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Glosario.md#L33`; `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Glosario.md#L105` |
| Escenario | DOC: situación de partida que decide si la documentación decide, describe o infiere | SDEI: tipo de sistema que se documenta; IAM: objetivo del lector frente a los modelos (elegir, montar, RAG…) | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Glosario.md#L28`; `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Glosario.md#L73`; `Guides/IA/IA-Model/Marco-De-Referencia.md#L54-L65` |
| Contexto | DOC: tipo de software (web, backend, fullstack) | SDEI: variante que cruza los escenarios; no confundir con `contexto:` de una página de ayuda; IAM: entorno de hardware, datos y despliegue (CPU, GPU, servidor, API de terceros, sin internet, contenedor/CI) | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Glosario.md#L29`; `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Glosario.md#L60`; `Guides/IA/IA-Model/Marco-De-Referencia.md#L78-L85` |
| Actor | DOC: rol con autoridad sobre ciertos documentos; alias *stakeholder* | SDEI: rol en el sistema documentador; no confundir con el rol de un producto | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Glosario.md#L30`; `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Glosario.md#L43` |
| Compuerta | COD: verificación de CI, cobertura o compilación que impide avanzar | SDEI: el carril PR de `docs-guard` (PR-1 a PR-7); IAM: compuerta de compilación Mermaid | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/99-Anexos/Glosario.md#L65`; `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Glosario.md#L57`; `Guides/IA/IA-Model/Convenciones.md#L282-L285` |
| Doble audiencia | DOC: propiedad de un documento que sirve a la vez a una persona y a un agente | SDEI: nombre anterior del tema `TEM-04`, ahora «Lectura por agentes»; el agente es lector, no audiencia | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Glosario.md#L35`; `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Glosario.md#L68` |
| Audiencia / rol | Frontmatter de las Study-Guide: `[humano, agente]` | SDEI: audiencia orienta y no da acceso; rol es perfil del producto y una dimensión de entrega | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Glosario.md#L48`; `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Glosario.md#L99` |

### §7.2 Términos compartidos con sentido estable

| Término | Definición resumida | Glosarios que lo traen |
|---|---|---|
| ADR | Registro de una decisión de arquitectura con contexto, alternativas o consecuencias | DOC `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Glosario.md#L53`; INF `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Glosario.md#L41`; COD distingue RFC (para decidir) de ADR (lo decidido) en `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/99-Anexos/Glosario.md#L244` |
| SRS | Especificación de requisitos de software | DOC `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Glosario.md#L46`; INF (con ISO/IEC/IEEE 29148) `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Glosario.md#L58` |
| Monolito | Sistema desplegado como una unidad; no significa código desordenado | COD `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/99-Anexos/Glosario.md#L138`; DOC `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Glosario.md#L92` |
| Hexagonal (puertos y adaptadores) | Dominio que define puertos; el exterior provee adaptadores (Cockburn 2005); no es estándar de Microsoft | COD `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/99-Anexos/Glosario.md#L112`; DOC `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Glosario.md#L95` |
| SDD | Desarrollo guiado por especificación: la especificación es la fuente de verdad del código | DOC `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Glosario.md#L97`; SDEI `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Glosario.md#L101-L102` (incluye `SDD-B`, alias de un repo privado) |
| Normativo / convención de facto | Niveles de autoridad (§5.1) | COD `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/99-Anexos/Glosario.md#L60` y `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/99-Anexos/Glosario.md#L156` |
| Frontmatter | Bloque YAML al principio del archivo | SDEI `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Glosario.md#L76`; definición operativa en `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Esquema-Frontmatter-Y-Prefijos.md#L36` |
| Fuente de verdad | El lugar del que sale lo que una pieza afirma; si discrepan, manda la fuente | SDEI `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Glosario.md#L77`; mismo principio para tablas y archivos de la compuerta en `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Esquema-Frontmatter-Y-Prefijos.md#L215-L216` |
| Cuerpo documental | Carpeta con README que declara `corpus_id` y `version` | SDEI `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Glosario.md#L63`; `AGENTS.md#L36` |
| Ia-db | Índice para agentes en el repositorio hermano `.Documentacion`, anclado con `base_commit`; es un índice, no un marco SDD | SDEI `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Glosario.md#L79` |

### §7.3 Pares que cada glosario advierte

| Glosario | Pares | Fuente |
|---|---|---|
| COD | *Layer*/*tier*, solución/sistema, proyecto/proceso, contrato/entidad, DTO/modelo de presentación, plano estructural/plano de dominio, monolito/código desordenado, CQRS/event sourcing, Repository/`DbSet`, `RootNamespace`/`AssemblyName`, RFC/ADR, normativo/de facto | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/99-Anexos/Glosario.md#L230-L245` |
| INF | Arquitectura/diseño, estándar/plantilla, usabilidad y portabilidad (renombradas en ISO/IEC 25010:2023) | `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Glosario.md#L79-L87` |
| DOC | Términos que evita: «documentación» a secas, «documentar el código», «arquitectura» por estructura de carpetas | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Glosario.md#L120-L126` |
| SDEI | Deriva (lo afirmado contra lo que hace el código) frente a atraso (commits del SHA fijado) | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Glosario.md#L64` |

### §7.4 Dónde está el glosario completo de cada guía

| Guía | Glosario |
|---|---|
| DOC, COD, INF | `99-Anexos/Glosario.md` de cada una (§2.1) |
| API | No tiene: su convención enlaza `../99-Anexos/Glosario.md`, que no existe (§10) |
| SDEI | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Glosario.md#L39` (términos) y `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Glosario.md#L26` (siglas) |
| IAM | `Guides/IA/IA-Model/Marco-De-Referencia.md#L116-L144` (glosario bilingüe y sus reglas) |
| Dot-NET | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2730` (Anexo D) |
| Metodología de entorno | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L3165` (Anexo C) |
| E2E | `Guides/Testing/E2E-Guide/Beginner-Guide.md#L1768` (Anexo D) |
| GitFlow / GitHub Actions | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1635` / `Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L2461` (Anexo A de cada una) |
| AI Layer (dos libros) | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L4182`; `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L4011` (Anexo C de cada uno) |
| FC | `Concepts/Framework-Concept/99-Anexos.md#L28`; `Concepts/Framework-Concept/MAUI-Framework-Developer-Guide.md#L2505` |
| Seguridad de red Windows | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L1254` (§13) |
| UX/UI | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L1529` (Apéndice A) |

## §8 Laboratorios y ejemplos de las convenciones

- **Ejemplo completo de frontmatter válido** (`TEM-SDEI-03`) y tabla «si cambiás… la compuerta dice»: `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Esquema-Frontmatter-Y-Prefijos.md#L175-L202`.
- **Pares rojo/verde** de cada control de frontmatter, trazas y duplicados: `tools/docs-guard/fixtures/` (los `doc_id` repetidos allí, como `TEM-901` o `ANX-916`, son intencionales). Detalle de la compuerta: ver 12.
- **Plantilla del documento temático de IA-Model**, lista para copiar: `Guides/IA/IA-Model/Convenciones.md#L299-L358`.
- **Cómo usarlos**: para escribir un documento en el SDEI, partir del ejemplo y correr la compuerta local (`scripts/ci-local.sh`, nombrado en `.github/workflows/docs-guard.yml#L16`). Para las guías Study-Guide no hay validador: el frontmatter se copia de su `MARCO-CONVENCIONES`.

## §9 Relaciones con otros índices

| Índice | Qué toma de este | Qué queda allá |
|---|---|---|
| 00 maestro | Tabla de generaciones de convenciones y choques de prefijos | Mapa general del repo |
| 01 Documentación técnica | Frontmatter, prefijos `DOC-/MET-/ARQ-`, glosario DOC | Contenido de cada tipo de documento |
| 02 Informe de solución | Cuatro niveles con «marco», prefijos `G-xx` | Cómo se compone el informe |
| 03 Organización de código .NET | Tres niveles, `N-/F-/O-`, pares *layer*/*tier* | Las convenciones de código mismas |
| 04 Diseño REST API | Cuatro niveles, `P-xx`, idioma | Diseño de APIs |
| 05 Arquitectura .NET y laboratorio | Marcas de procedencia de Dot-NET, `status: en construcción`, `confidence` en texto libre | La guía y su laboratorio |
| 06 Metodología de entorno | Marcas `[Bnn]`/**[criterio]**/**[observado]**, `ESC-01` propio | El contenido de la guía |
| 07 Testing E2E | Prefijo `E2E-`, marcas `[E]`/`[V]`/`[C]` y copias en `Lab-E2E.WebBlazor-Guides` | Contenido de pruebas |
| 08 Ramas, CI/CD y DevOps | Prefijos `GF-`, `GHF-`, `GHA-` fuera del registro, marcas `[F]`/`[C]`/`[E]` | Contenido de ramas y workflows |
| 09 IA Layer .NET | Marcas `[REF-nn]` y NO VERIFICADO | Los dos libros de la capa |
| 10 IA: modelos, SDD, agentes y Claude | Convenciones `IAM-`, APA, protocolo, vigencia | El temario de modelos |
| 12 Sistema documentador SDEI | Esquema, registro, trazas, marcas | La compuerta `docs-guard` y el método |
| 11 Ágiles, UX y seguridad | Carpetas sin frontmatter ni marcas; `doc_id` `CUADERNO` sin registrar | El contenido de esas guías |
| 13 Framework Concept | Prefijo `FC-`, marcas de estado del libro | El contenido del concepto |

## §10 Hallazgos del dominio

1. **`doc_id` repetidos entre guías.** Fuera de los fixtures quedan 18 `doc_id` declarados en más de un archivo: `MARCO-CONVENCIONES`, `MARCO-ESCENARIOS`, `MARCO-CONTEXTOS` y `MARCO-ACTORES` cuatro veces cada uno; `ANEXO-GLOSARIO`, `ANEXO-REFERENCIAS`, `MAPA-CONCEPTUAL` y `GUIA-INDICE` tres veces; `ANEXO-CHECK`, `ANEXO-PENDIENTES`, `FAM-ARQ` dos; y siete IDs de GitFlow, GitHub Actions y E2E duplicados en `Guides/Testing/Lab-E2E.WebBlazor-Guides/` (copias). Según la regla del SDEI serían `id-duplicado` y toda traza a ellos, `traza-ambigua` (`tools/docs-guard/dg.py#L744-L746`); no rompen la CI sólo porque `docs-guard` no recorre esas carpetas (`.github/workflows/docs-guard.yml#L36-L39`). Método: script sobre la copia (§2.2).
2. **Prefijos fuera del registro cerrado.** `ANEXO`, `ANALISIS`, `IAM`, `GF`, `GHF`, `GHA`, `E2E`, `CUADERNO`, `LAB` y `GUIAS` se usan como prefijo de `doc_id` y no están en `tools/docs-guard/prefijos.txt#L7-L42`. El bloque del registro se titula «Aparato de la guía (Creacion-Guias-Tecnicas, Convenciones)» pero registra `ANX`, cuando esa guía usa `ANEXO-` (`tools/docs-guard/prefijos.txt#L7-L18`); el detalle de DOC está en 01. IA-Model dice que `IAM-` fue «verificado libre de colisiones» (`Guides/IA/IA-Model/Convenciones.md#L78-L79`), pero no lo registró. `LAB` y `GUIAS` son los `doc_id` de `README.md` y `Guides/README.md`, que sí entran a PR-5 como `trazas-extra`.
3. **El anexo y el registro no coinciden.** `prefijos.txt` tiene `GUIA` («guía de estudio de Guides/ sin espacio de prefijos propio») (`tools/docs-guard/prefijos.txt#L32`) y la tabla del anexo no lo lista (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Esquema-Frontmatter-Y-Prefijos.md#L114-L146`). Por la regla del propio anexo, manda el archivo y el anexo debía corregirse en el mismo PR (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Esquema-Frontmatter-Y-Prefijos.md#L215-L216`).
4. **Valores fuera del vocabulario.** `origin: agente` (GitFlow, Testing, GitHub Actions: 19 archivos), `origin: ai-assisted` (Dot-NET y Metodología de entorno: 3), `status: en construcción` (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquiectura-Interactive-Guide.md#L6-L7`), `confidence` y `audience` en texto libre (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L8-L11`) y `doc_type` propios (`study-guide`, `study-guide-activity`, `documento-tematico`, `documento-integrador`, `guia-rapida`, `guia-estudio`, `cuaderno-ejercicios`, `caso-de-diseño`, `metodo-propuesto`, `analisis`, y en FC `libro` y `portada`). Ninguno pasaría PR-2 si la carpeta entrara a la compuerta (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Esquema-Frontmatter-Y-Prefijos.md#L43-L50`).
5. **Enlaces rotos hacia la guía hermana de documentación técnica.** API e INF enlazan `../../Documentacion-Tecnica/…` como si la guía viviera en `Guides/<área>/Documentacion-Tecnica/`; la carpeta real es `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/`. Comprobado resolviendo cada destino relativo con `os.path.exists` sobre la copia: 54 enlaces rotos en INF, 21 en API y 1 en COD (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/README.md#L149`); en las fuentes de este índice, `Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Convenciones.md#L105` y `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Convenciones.md#L135`. Se rompieron con la reorganización `82b2fe1` (2026-09-28), que movió esta guía a `Creacion-Guias-Tecnicas/` y las de API e INF a sus categorías (comprobado en la historia: ver 01 §1 y ver 04 §10.4).
6. **Otros enlaces rotos en las fuentes.** API enlaza `ANEXO-GLOSARIO` en `../99-Anexos/Glosario.md`, que no existe: su `99-Anexos/` sólo tiene `Referencias.md` (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Convenciones.md#L133`). INF enlaza `Rule-Narrative-Voice.md` y `Rule-Dual-Audience.md` con cuatro `../`, rutas que salen del repositorio (`Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Convenciones.md#L161`; `Guides/Despliegue/Documentacion-Informe-Despliegue/20-Arquitectura/Vistas-y-Diagramas.md#L202`), lo que el SDEI prohíbe (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/00-Marco.md#L181`).
7. **IA-Model apunta a la numeración vieja de la ia-db.** Dice que su frontmatter es el normado por el «índice `10_Convenciones-y-Glosario.md` §1.1» (`Guides/IA/IA-Model/Convenciones.md#L40-L41`; repetido en `Guides/IA/IA-Model/Convenciones.md#L383`). En la ia-db 3.0 ese contenido está en este índice 14; el índice 10 es ahora el de IA.
8. **`status` no mide calidad.** Las Study-Guide figuran 100 % `vigente` con revisión única de julio de 2026; SDEI, IA-Model y FC, más recientes y verificados, figuran casi todos como `borrador` (§2.2). El carril `frescura` avisará las Study-Guide a partir de julio de 2027 (365 días, `tools/docs-guard/dg.py#L33`), si alguna vez entran a su alcance.
9. **API se contradice sobre sus IDs de fuente.** Su convención enumera cuatro prefijos (`N-`, `F-`, `O-`, `P-`) y su anexo de referencias declara cinco, con `G-` para las guías de organización, que el texto usa (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Convenciones.md#L37`; `Guides/Arquitectura/Organizacion-Estilo-Rest-API/99-Anexos/Referencias.md#L24-L36`). Para resolver un `G-xx` de API manda el anexo.
10. **Nadie declara `origin: human`.** Fuera de los fixtures, los 282 archivos con `origin` se reparten entre `ia-assisted`, `ia-generated` y las grafías fuera de vocabulario (§2.2). Por la regla común, todos necesitan `confidence` (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Esquema-Frontmatter-Y-Prefijos.md#L49-L50`), y la revisión según origen (`CQ-14`) alcanza a todo el SDEI.

## §11 Para la pregunta X, leé la fuente Y

| Pregunta | Fuente |
|---|---|
| ¿Qué valores admite `doc_type` o `audience`? | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Esquema-Frontmatter-Y-Prefijos.md#L46-L53` |
| ¿Puedo crear un prefijo nuevo? | Sólo por PR que lo agregue a `tools/docs-guard/prefijos.txt#L1` (y al anexo); ejemplo de cómo elegir uno existente en `AGENTS.md#L126-L131` |
| ¿Qué significa `ESC-2` en este documento? | El `00-Marco-de-Referencia/Escenarios.md` de su guía (§6.2) |
| ¿Qué es `N-04` o `P-07`? | El `99-Anexos/Referencias.md` de la misma guía (§5.2); DOC no tiene ese anexo ni IDs de fuente |
| ¿Cómo marco algo que no verifiqué? | IAM `Guides/IA/IA-Model/Convenciones.md#L132-L140`; SDEI `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/00-Marco.md#L183-L185` |
| ¿Una plantilla (arc42, C4) cuenta como norma? | No: es nivel «marco», vale para quien la adopta; la norma es ISO/IEC/IEEE 42010: `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Convenciones.md#L91-L95` |
| ¿Por qué Google AIP no es estándar REST? | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Convenciones.md#L95` |
| ¿Las Framework Design Guidelines siguen siendo normativas? | Sí, para bibliotecas, con aviso de desactualización: `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/00-Marco-de-Referencia/Convenciones.md#L96` |
| ¿Cómo cito un RFC o una norma ISO? | Designación exacta, sección y año: `Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Convenciones.md#L143`; `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Convenciones.md#L125-L127` |
| ¿Qué hago con una cifra de modelos concretos? | Sólo en la tabla del documento 11 de IA-Model; la cifra histórica con cita primaria fechada queda exenta: `Guides/IA/IA-Model/Convenciones.md#L262-L271` |
| ¿Qué siglas usa la compuerta? | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Glosario.md#L26-L37` |
| ¿Qué lee primero un agente en el repo? | `AGENTS.md#L58-L68` (este archivo, el README del cuerpo, las convenciones del Marco, el esquema y el glosario del SDEI) |
| ¿Quién puede cerrar un cambio (clases D/P/H)? | `AGENTS.md#L38`; `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Glosario.md#L54` |
| ¿Dónde está el glosario de la guía X? | §7.4 |

## Fuentes

`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/00-Marco-de-Referencia/Convenciones.md`, `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/99-Anexos/Glosario.md`, `Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Convenciones.md`, `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Convenciones.md`, `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Glosario.md`, `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Convenciones.md`, `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Glosario.md`, `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Glosario.md`, `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Esquema-Frontmatter-Y-Prefijos.md`, `Guides/IA/IA-Model/Convenciones.md`

Otras fuentes consultadas:

- `tools/docs-guard/prefijos.txt`, `tools/docs-guard/dg.py` (encabezado de uso y control de trazas), `.github/workflows/docs-guard.yml` (alcance).
- `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/00-Marco.md` §5, `AGENTS.md` §1 y §3.
- `Guides/IA/IA-Model/Marco-De-Referencia.md` §2 a §5.
- `99-Anexos/Referencias.md` de COD, API e INF (prefijos de fuente y `N-01`).
- Secciones de marcas y glosarios de GitFlow, GitHub Actions, E2E, Dot-NET, Metodología de entorno, AI Layer, FC, Seguridad de red Windows y UX/UI (§5.4 y §7.4).
- `00-Marco-de-Referencia/Escenarios.md`, `Contextos.md` y `Actores.md` de DOC, COD, API e INF (encabezados y primeras filas).
- Frontmatter de los 478 `.md` del repo (relevamiento por script, §2.2), en particular `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md`, `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquiectura-Interactive-Guide.md`, `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md`, `Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md`, `README.md` y `Guides/README.md`.
