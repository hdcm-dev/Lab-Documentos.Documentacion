# 01 · Documentación técnica

> **Propósito**: destilar la guía de estudio «Documentación técnica» (`GUIA-INDICE`): qué tipos de documentación técnica de software existen, cuál producir según escenario, contexto y actor, cómo evaluar cada uno y dónde está su plantilla comentada.
> **Fuente primaria**: `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/` (59 archivos Markdown, 20 700 líneas).
> **Vigencia**: ia-db 3.0 · Lab-Documentos main ed622b1 (2026-12-09) · generado 2026-12-10

Las rutas citadas son relativas a la raíz del repo. Lo transversal del corpus (frontmatter, niveles de autoridad, prefijos, glosario entre guías): ver 14; acá sólo lo propio de esta guía. El sistema documentador SDEI, carpeta hermana `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/`: ver 12.

## §1 En una pantalla

- **Qué es**: un cuerpo documental formativo, no un manual de una tecnología. Responde «qué tipos existen, qué problema resuelve cada uno, cuál producir en cada situación y cómo distinguir una versión buena de una pobre» (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/README.md#L16-L20`).
- **Tres ejes de entrada** (el «marco de referencia»): 4 escenarios (`ESC-1`..`ESC-4`), 3 contextos (`CTX-1`..`CTX-3`) y 10 actores (`ACT-01`..`ACT-10`) (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/README.md#L20`, `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/README.md#L40-L49`).
- **Siete familias documentales** con 28 tipos de documento, uno por fila del catálogo de referencia; 9 artefactos más (casos de uso, reglas de negocio, coding standards, git workflow, CI/CD, disaster recovery, tutoriales, FAQ, guías rápidas) viven como secciones, no como documentos (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/README.md#L214-L220`).
- **Tres series que modulan** lo anterior sin agregar artefactos: métodos ágiles (80), modelos de arquitectura (90) y transversales UX y SDD (95): «no agregan artefactos nuevos pero cambian cuáles se exigen» (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/README.md#L20`; diagrama de modulación en `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/01-Mapa-Conceptual/Mapa-Conceptual.md#L24-L44`).
- **Dominio único de los ejemplos**: un sistema de reserva de salas, con .NET/C#, Blazor *interactive server*, ASP.NET MVC y .NET MAUI con MVVM como vocabulario ilustrativo (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Convenciones.md#L79-L87`).
- **Cada documento temático** tiene siete partes fijas: resumen, definición, aplicación por escenario, ejemplos, preguntas guía, **criterios de calidad** y **anexo con plantilla comentada**. No hay carpeta de plantillas: cada una cierra su documento (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Convenciones.md#L63-L77`, `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/README.md#L174`).
- **Tres modos de uso**: estudiar (en orden de carpetas), resolver algo concreto (mapa → tabla por escenario → documento → plantilla) o evaluar documentación ajena (tabla por artefacto → criterios de calidad) (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/README.md#L26-L34`).
- **Estado**: todos los archivos con `status: vigente`, `origin: ia-assisted`, `last_review: 2026-07-18`; `confidence: alta` salvo SDD (`media`); ninguno declara versión. Historia git: alta en f94a981 (2026-09-13, mensaje «.») en `Guides/Documentacion-Tecnica/<NN>/`, y mudanza a `Creacion-Guias-Tecnicas/` en 82b2fe1 (2026-09-28), los 59 como renombre sin cambios (R100). Nada posterior hasta ed622b1.

## §2 Inventario

### §2.1 Cantidades medidas (inventario de la etapa 0)

| Bloque | Carpeta | Archivos | Líneas | Declarado en el README |
|---|---|---:|---:|---|
| Marco de referencia | `00-Marco-de-Referencia/` | 4 | 747 | 4 · 747 |
| Mapa conceptual | `01-Mapa-Conceptual/` | 1 | 286 | 1 · 286 |
| Familia 1 · Visión | `10-Vision/` | 5 | 1 318 | |
| Familia 2 · Análisis | `20-Analisis/` | 3 | 1 121 | |
| Familia 3 · Arquitectura | `30-Arquitectura/` | 7 | 3 116 | |
| Familia 4 · Diseño | `40-Diseno/` | 5 | 1 766 | |
| Familia 5 · Operativa | `50-Operativa/` | 7 | 2 548 | |
| Familia 6 · Desarrollo | `60-Desarrollo/` | 6 | 2 224 | |
| Familia 7 · Usuarios | `70-Usuarios/` | 2 | 942 | (familias 1–7: 35 · 13 035) |
| Métodos ágiles | `80-Metodos-Agiles/` | 6 | 2 200 | 6 · 2 200 |
| Modelos de arquitectura | `90-Modelos-de-Arquitectura/` | 7 | 2 830 | 7 · 2 830 |
| Transversales | `95-Transversales/` | 2 | 1 043 | 2 · 1 043 |
| Anexos | `99-Anexos/` | 3 | **319** | 3 · **323** |
| Índice | `README.md` | 1 | **240** | 1 · **237** |
| **Total** | | **59** | **20 700** | 59 · 20 700 |

Fuente de lo declarado: `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/README.md#L224-L238`. Las dos diferencias en negrita están en §10.

Otras medidas propias (sobre la copia de ed622b1): 847 enlaces relativos Markdown, 0 rotos (resolución de ruta y de ancla, fuera de bloques de código); 87 diagramas Mermaid (85 bloques ```mermaid más 2 dentro de citas, en Runbook y Postmortem), que coincide con lo declarado.

### §2.2 Árbol

```text
Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/
├── README.md                     GUIA-INDICE · tabla de contenido, rutas de lectura, estado
├── 00-Marco-de-Referencia/       Escenarios · Contextos · Actores · Convenciones
├── 01-Mapa-Conceptual/           Mapa-Conceptual (tres tablas de entrada + dos cruces)
├── 10-Vision/                    README (FAM-VIS) · Vision-Document · BRD · PRD · Roadmap
├── 20-Analisis/                  README (FAM-ANA) · SRS · Modelo-de-Dominio
├── 30-Arquitectura/              README (FAM-ARQ) · SAD · HLD · ADR · Arquitectura-de-Seguridad · Threat-Model · RFC
├── 40-Diseno/                    README (FAM-DIS) · LLD · Modelo-de-Datos · API-Specification · Integration-Guide
├── 50-Operativa/                 README (FAM-OPE) · Installation · Deployment · Operations · Administrator · Runbook · Postmortem
├── 60-Desarrollo/                README (FAM-DEV) · Developer-Guide · Test-Plan · Test-Cases · Release-Notes · Change-Log
├── 70-Usuarios/                  README (FAM-USR) · User-Manual
├── 80-Metodos-Agiles/            README (MET-INDICE) · Manifiesto-y-Documentacion · Scrum · Kanban · Canvas · Comparativa-y-Criterios
├── 90-Modelos-de-Arquitectura/   README (ARQ-INDICE) · Cliente-Servidor · Modelo-de-Capas · Monolitico · Hexagonal · Microservicios · Comparativa-y-Criterios
├── 95-Transversales/             UX-UI-y-Flujo-de-Usuario (DOC-UX) · Spec-Driven-Development (DOC-SDD)
└── 99-Anexos/                    Glosario · Revision-de-Consistencia · Pendientes
```

El orden de las carpetas es el orden de lectura (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/README.md#L30`).

## §3 Mapa de la estructura interna

### §3.1 Marco de referencia y mapa: qué responde cada pieza

| Documento | ID | Responde | Dónde |
|---|---|---|---|
| Escenarios | `MARCO-ESCENARIOS` | ¿En qué situación estoy y qué naturaleza tiene lo que escribo (prescriptiva, descriptiva, inferencial)? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Escenarios.md#L24-L53` |
| Contextos | `MARCO-CONTEXTOS` | ¿Sobre qué tipo de software (web, backend, fullstack) y qué riesgo documental domina? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Contextos.md#L22-L41` |
| Actores | `MARCO-ACTORES` | ¿Quién produce, quién aprueba, hasta dónde llega cada rol? (mapa de autoridad y RACI por familia) | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Actores.md#L24-L37`, `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Actores.md#L219-L237` |
| Convenciones | `MARCO-CONVENCIONES` | Prefijos de ID, frontmatter, estructura de siete partes, estilo, «no duplicar» | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Convenciones.md#L22-L107` |
| Mapa conceptual | `MAPA-CONCEPTUAL` | «Estoy acá, ¿qué aplico?»: tabla por escenario, por contexto, por artefacto; cruces escenario × familia y actor × familia | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/01-Mapa-Conceptual/Mapa-Conceptual.md#L16-L22` |

Fichas que el marco trae como plantilla propia: la **ficha de encuadre de escenario** (escenario, contexto, rol, evidencia, entregables, criterio de terminación, fecha y versión observada) en `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Escenarios.md#L208-L224`, y el **acuerdo de alcance por rol** en `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Actores.md#L247-L259`.

### §3.2 Las siete familias: pregunta, artefactos y dueño

| Familia | ID | Pregunta | Artefactos (ID) | Índice de familia |
|---|---|---|---|---|
| 1 Visión | `FAM-VIS` | ¿Qué queremos construir? | `DOC-VISION`, `DOC-BRD`, `DOC-PRD`, `DOC-ROADMAP` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/10-Vision/README.md#L26-L39` |
| 2 Análisis | `FAM-ANA` | ¿Qué debe hacer el sistema? | `DOC-SRS` (con casos de uso y reglas), `DOC-DOMINIO` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/20-Analisis/README.md#L26-L35` |
| 3 Arquitectura | `FAM-ARQ` | ¿Cómo estará organizado? | `DOC-SAD`, `DOC-HLD`, `DOC-ADR`, `DOC-SECARQ`, `DOC-THREAT`, `DOC-RFC` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/30-Arquitectura/README.md#L30-L43` |
| 4 Diseño | `FAM-DIS` | ¿Cómo se implementa cada componente? | `DOC-LLD`, `DOC-DATOS`, `DOC-API`, `DOC-INTEGRACION` (UML detallado como sección del LLD) | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/40-Diseno/README.md#L16-L44` |
| 5 Operativa | `FAM-OPE` | ¿Cómo se instala, mantiene y opera? | `DOC-INSTALL`, `DOC-DEPLOY`, `DOC-OPERACION`, `DOC-ADMIN`, `DOC-RUNBOOK`, `DOC-POSTMORTEM` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/50-Operativa/README.md#L26-L42` |
| 6 Desarrollo | `FAM-DEV` | ¿Cómo trabajamos sobre el proyecto? | `DOC-DEVGUIDE`, `DOC-TESTPLAN`, `DOC-TESTCASES`, `DOC-RELEASE`, `DOC-CHANGELOG` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/60-Desarrollo/README.md#L26-L39` |
| 7 Usuarios | `FAM-USR` | ¿Cómo se utiliza el sistema? | `DOC-MANUAL` (con tutoriales, FAQ, guías rápidas) | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/70-Usuarios/README.md#L26-L39` |

Tabla completa con el propósito de cada documento: `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/README.md#L57-L132`. Los índices de familia no tienen todos la misma estructura (algunos con resumen ejecutivo, referencias de industria y criterio de suficiencia; otros sólo con artefactos, relaciones y enlaces).

### §3.3 Dónde evaluar y dónde está la plantilla de cada documento

Dueño = actor del campo `owner` del frontmatter. «Criterios» es la sección de criterios de calidad y antipatrones (la que distingue lo aceptable de lo que sólo lo parece); «Plantilla» es el anexo comentado hasta el final del archivo.

| ID | Dueño | Líneas | Criterios de calidad | Plantilla comentada |
|---|---|---:|---|---|
| `DOC-VISION` | ACT-01 | 278 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/10-Vision/Vision-Document.md#L183-L220` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/10-Vision/Vision-Document.md#L221-L278` |
| `DOC-BRD` | ACT-01 | 297 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/10-Vision/BRD.md#L202-L227` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/10-Vision/BRD.md#L228-L297` |
| `DOC-PRD` | ACT-01 | 317 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/10-Vision/PRD.md#L221-L248` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/10-Vision/PRD.md#L249-L317` |
| `DOC-ROADMAP` | ACT-01 | 293 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/10-Vision/Roadmap.md#L199-L226` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/10-Vision/Roadmap.md#L227-L293` |
| `DOC-SRS` | ACT-02 | 642 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/20-Analisis/SRS.md#L443-L477` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/20-Analisis/SRS.md#L478-L642` |
| `DOC-DOMINIO` | ACT-02 | 401 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/20-Analisis/Modelo-de-Dominio.md#L283-L319` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/20-Analisis/Modelo-de-Dominio.md#L320-L401` |
| `DOC-SAD` | ACT-03 | 634 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/30-Arquitectura/SAD.md#L488-L529` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/30-Arquitectura/SAD.md#L530-L634` |
| `DOC-HLD` | ACT-03 | 436 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/30-Arquitectura/HLD.md#L294-L327` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/30-Arquitectura/HLD.md#L328-L436` |
| `DOC-ADR` | ACT-03 | 672 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/30-Arquitectura/ADR.md#L532-L575` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/30-Arquitectura/ADR.md#L576-L672` |
| `DOC-SECARQ` | ACT-07 | 424 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/30-Arquitectura/Arquitectura-de-Seguridad.md#L302-L329` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/30-Arquitectura/Arquitectura-de-Seguridad.md#L330-L424` |
| `DOC-THREAT` | ACT-07 | 401 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/30-Arquitectura/Threat-Model.md#L276-L307` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/30-Arquitectura/Threat-Model.md#L308-L401` |
| `DOC-RFC` | ACT-03 | 406 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/30-Arquitectura/RFC.md#L308-L335` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/30-Arquitectura/RFC.md#L336-L406` |
| `DOC-LLD` | ACT-04 | 431 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/40-Diseno/LLD.md#L336-L361` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/40-Diseno/LLD.md#L362-L431` |
| `DOC-DATOS` | ACT-04 | 368 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/40-Diseno/Modelo-de-Datos.md#L276-L299` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/40-Diseno/Modelo-de-Datos.md#L300-L368` |
| `DOC-API` | ACT-04 | 507 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/40-Diseno/API-Specification.md#L412-L437` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/40-Diseno/API-Specification.md#L438-L507` |
| `DOC-INTEGRACION` | ACT-04 | 347 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/40-Diseno/Integration-Guide.md#L256-L281` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/40-Diseno/Integration-Guide.md#L282-L347` |
| `DOC-INSTALL` | ACT-06 | 349 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/50-Operativa/Installation-Guide.md#L239-L268` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/50-Operativa/Installation-Guide.md#L269-L349` |
| `DOC-DEPLOY` | ACT-06 | 418 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/50-Operativa/Deployment-Guide.md#L313-L344` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/50-Operativa/Deployment-Guide.md#L345-L418` |
| `DOC-OPERACION` | ACT-06 | 427 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/50-Operativa/Operations-Guide.md#L319-L352` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/50-Operativa/Operations-Guide.md#L353-L427` |
| `DOC-ADMIN` | ACT-06 | 352 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/50-Operativa/Administrator-Guide.md#L249-L278` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/50-Operativa/Administrator-Guide.md#L279-L352` |
| `DOC-RUNBOOK` | ACT-06 | 444 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/50-Operativa/Runbook.md#L345-L378` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/50-Operativa/Runbook.md#L379-L444` |
| `DOC-POSTMORTEM` | ACT-06 | 376 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/50-Operativa/Postmortem.md#L276-L307` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/50-Operativa/Postmortem.md#L308-L376` |
| `DOC-DEVGUIDE` | ACT-04 | 598 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/60-Desarrollo/Developer-Guide.md#L475-L508` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/60-Desarrollo/Developer-Guide.md#L509-L598` |
| `DOC-TESTPLAN` | ACT-05 | 357 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/60-Desarrollo/Test-Plan.md#L242-L277` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/60-Desarrollo/Test-Plan.md#L278-L357` |
| `DOC-TESTCASES` | ACT-05 | 507 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/60-Desarrollo/Test-Cases.md#L397-L436` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/60-Desarrollo/Test-Cases.md#L437-L507` |
| `DOC-RELEASE` | ACT-01 (redacta con ACT-09) | 323 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/60-Desarrollo/Release-Notes.md#L232-L267` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/60-Desarrollo/Release-Notes.md#L268-L323` |
| `DOC-CHANGELOG` | ACT-04 | 339 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/60-Desarrollo/Change-Log.md#L241-L282` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/60-Desarrollo/Change-Log.md#L283-L339` |
| `DOC-MANUAL` | ACT-09 | 817 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/70-Usuarios/User-Manual.md#L588-L635` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/70-Usuarios/User-Manual.md#L636-L817` |
| `DOC-UX` | ACT-08 | 519 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/95-Transversales/UX-UI-y-Flujo-de-Usuario.md#L393-L420` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/95-Transversales/UX-UI-y-Flujo-de-Usuario.md#L421-L519` |
| `DOC-SDD` | ACT-03 | 524 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/95-Transversales/Spec-Driven-Development.md#L380-L407` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/95-Transversales/Spec-Driven-Development.md#L408-L479` |

Los documentos de las series 80 y 90 siguen la misma pauta (criterios y anexo al final de cada uno); la serie 90 agrega una sección propia «Documentación que exige el modelo» en tercer lugar (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/90-Modelos-de-Arquitectura/README.md#L22-L31`). SDD trae además un Anexo B, lista de verificación previa a entregar una especificación a un agente (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/95-Transversales/Spec-Driven-Development.md#L480-L511`). Dos plantillas con forma propia: la del SAD sigue las 12 secciones de arc42 con vistas C4 (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/30-Arquitectura/SAD.md#L532`, `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/30-Arquitectura/SAD.md#L551-L619`) y la del runbook abre por «Impacto» y «Mitigación inmediata» y deja el contexto al final (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/50-Operativa/Runbook.md#L403-L438`).

### §3.4 Series que modulan: métodos, modelos y transversales

| Serie | Documentos | Pregunta que la ordena | Dónde |
|---|---|---|---|
| Métodos ágiles (`MET-INDICE`) | Manifiesto, Scrum, Kanban, Canvas, Comparativa | ¿Qué documentación produce, exige y elimina el método, y quién paga por ella? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/80-Metodos-Agiles/README.md#L16-L37` |
| Modelos de arquitectura (`ARQ-INDICE`) | Cliente-servidor, Capas, Monolítico, Hexagonal, Microservicios, Comparativa | ¿Qué artefacto vuelve obligatorio cada modelo? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/90-Modelos-de-Arquitectura/README.md#L32-L44` |
| Transversales | `DOC-UX`, `DOC-SDD` | Cómo se especifica la vivencia del usuario; la especificación como fuente del código generado por IA | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/01-Mapa-Conceptual/Mapa-Conceptual.md#L229-L238` |

- **Elegir método**: seis variables (escenario, contexto, tamaño de equipo, madurez, previsibilidad exigida, marco regulatorio); la regulatoria «tiene poder de veto» sobre las otras cinco (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/80-Metodos-Agiles/Comparativa-y-Criterios.md#L20`, `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/80-Metodos-Agiles/Comparativa-y-Criterios.md#L64-L144`); árbol de decisión (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/80-Metodos-Agiles/Comparativa-y-Criterios.md#L145-L180`) y ficha de decisión de método como anexo (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/80-Metodos-Agiles/Comparativa-y-Criterios.md#L310-L373`).
- **Elegir modelo**: atributos ISO/IEC 25010 y costo documental por modelo, criterios por escenario y contexto, árbol de decisión y puntos de no retorno (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/90-Modelos-de-Arquitectura/Comparativa-y-Criterios.md#L36-L215`); la elección se registra como ADR (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/90-Modelos-de-Arquitectura/Comparativa-y-Criterios.md#L268`).
- **Métodos × familias**: el método pesa fuerte en análisis, diseño y desarrollo, y poco en operativa y usuarios, que siguen el ritmo de la entrega real (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/80-Metodos-Agiles/README.md#L93-L110`).
- **Modelos × familias**: los modelos no son un menú excluyente; hay dos ejes (despliegue: cliente-servidor, monolito, microservicios; organización interna: capas, hexagonal) y se combinan (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/90-Modelos-de-Arquitectura/README.md#L45-L84`). La tabla modelo × familia muestra que microservicios es el más caro de documentar y que hexagonal y microservicios exigen trabajo de dominio (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/90-Modelos-de-Arquitectura/README.md#L85-L102`).

### §3.5 Anexos

| Anexo | Para qué abrirlo | Dónde |
|---|---|---|
| Glosario (`ANEXO-GLOSARIO`) | Término canónico, definición y alias de los términos del oficio; distingue el glosario de la guía de los glosarios de plantilla (vocabulario del sistema documentado) | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Glosario.md#L16-L23` |
| Revisión de consistencia (`ANEXO-REVISION`) | Acta de la revisión: qué se verificó, defectos corregidos, decisiones de criterio propio | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Revision-de-Consistencia.md#L24-L86` |
| Pendientes (`ANEXO-PENDIENTES`) | Backlog vivo: `HUE-01`..`HUE-07`, `VER-01`..`VER-02`, `CNV-01`..`CNV-02` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Pendientes.md#L26-L87` |

El glosario cierra con «términos que esta guía evita deliberadamente» (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Glosario.md#L120-L126`).

Pendientes por prioridad (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Pendientes.md#L26-L84`):

| Prioridad | Entradas |
|---|---|
| 1 Disperso sin fuente única | `HUE-01` métricas DORA y de flujo (Developer Guide, Test Plan, Kanban); `HUE-02` gobierno documental: «enseña a producir documentación y a evaluarla, pero no a mantenerla viva» |
| 2 Sin dueño | `HUE-03` guía de transición para migraciones (`ESC-2`), sin `doc_id`; `HUE-04` catálogo de errores de API traducido a mensajes de interfaz |
| 3 No cubierto | `HUE-05` eventos y CQRS (candidato más fuerte); `HUE-06` estimación contractual; `HUE-07` Kano y story mapping (método, no artefacto) |
| 4 Verificación | `VER-01` revisión 2023 de ISO/IEC 25010; `VER-02` normas ISO citadas sin texto, por licencia |
| 5 Convención | `CNV-01` `[Sin publicar]` contra `[Unreleased]`; `CNV-02` traza cruzada Release Notes ↔ Change Log en la 1.3.1 |

Orden recomendado: consolidar antes de agregar (`HUE-01`, `HUE-02` antes que `HUE-05`); lo resuelto se borra de Pendientes y se registra en el `CHANGELOG.md` del repo (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Pendientes.md#L90-L92`).

## §4 Cuál producir: escenario, contexto y actor

### §4.1 Los cuatro escenarios

| ID | Escenario | Naturaleza de lo que se escribe | Qué producir primero |
|---|---|---|---|
| `ESC-1` | Desarrollo nuevo | Prescriptiva: decide antes del código | Vision → BRD/PRD → SRS + dominio → SAD + ADR → diseño + Test Plan → Developer Guide → operativa y usuarios |
| `ESC-2` | Migración | Doble: descriptiva del origen, prescriptiva del destino | SRS reconstruido, dominio y datos del origen; **Test Plan de paridad** y tabla de equivalencias (en el SAD) como puente; SAD/ADR/HLD, Deployment con corte y vuelta atrás, guía de transición |
| `ESC-3` | Evaluación con código | Descriptiva y reconstructiva | Inventario → SAD observado → modelo de datos → dominio inferido → requisitos implícitos y ADR retrospectivos → despliegue y convenciones reales → API e integraciones, amenazas |
| `ESC-4` | Evaluación desde afuera | Inferencial, con confianza declarada | Catálogo de funciones y flujos (alta); roadmap, dominio, reglas, modelo de negocio, API pública (media); arquitectura (baja, como hipótesis) |

Fuentes: `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Escenarios.md#L26-L31` y `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/01-Mapa-Conceptual/Mapa-Conceptual.md#L49-L116`.

Reglas que conviene recordar:

- **ESC-1**: el error de secuencia más caro es saltar del paso 2 (BRD/PRD) al 4 (SAD/ADR) (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/01-Mapa-Conceptual/Mapa-Conceptual.md#L67`).
- **ESC-2**: confundir el registro (describir el destino o prescribir el origen) es el fallo característico; el criterio de paridad vive completo en el Test Plan (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/01-Mapa-Conceptual/Mapa-Conceptual.md#L82`, `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/60-Desarrollo/Test-Plan.md#L69-L88`). La operativa es «●» en migración: corte, coexistencia y vuelta atrás es donde las migraciones fallan (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/01-Mapa-Conceptual/Mapa-Conceptual.md#L240-L256`).
- **ESC-3**: se avanza de lo que la evidencia sostiene sin interpretación hacia lo que exige inferencia; la distancia entre la documentación existente y el sistema real es en sí un hallazgo que se reporta (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/01-Mapa-Conceptual/Mapa-Conceptual.md#L99`).
- **ESC-4**: no aplican Runbook, Operations, Installation, Deployment, Administrator, LLD, Change Log interno, Postmortem ni Developer Guide; pedirlos es «pedir ficción» (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/01-Mapa-Conceptual/Mapa-Conceptual.md#L114`). Probar autenticación ajena o forzar límites es intrusión, no relevamiento: se pide acceso y se pasa a `ESC-3` (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Escenarios.md#L184-L186`).
- Recorrido habitual de un producto largo: ESC-4 → ESC-3 → ESC-2 → ESC-1 → ESC-3 (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Escenarios.md#L33-L53`).

### §4.2 Los tres contextos

| ID | Contexto | Riesgo documental dominante | Lo que más cambia |
|---|---|---|---|
| `CTX-1` | Web y cliente interactivo | Documentar pantallas y no flujos | Estados de interfaz, accesibilidad (WCAG), ciclo de vida del componente |
| `CTX-2` | Backend y servicios | Documentar endpoints y no el dominio | Contratos, idempotencia, garantías; el «manual de usuario» muta en API Spec + guía de integración |
| `CTX-3` | Fullstack | Documentar cada mitad y perder la traza | La costura cliente/servidor como decisión; orden de despliegue |

Fuente: `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Contextos.md#L24-L28`. Peso alto, medio o bajo por contexto en 28 filas de artefactos (agrupa BRD/PRD e Installation/Deployment y suma casos de uso y reglas de negocio como filas propias): `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/01-Mapa-Conceptual/Mapa-Conceptual.md#L118-L155`.

### §4.3 Actores: quién produce y quién aprueba

| Familia | Produce | Aprueba |
|---|---|---|
| Visión | `ACT-01` Product Owner | `ACT-01` |
| Análisis | `ACT-02` Analista | `ACT-01` |
| Arquitectura | `ACT-03` Arquitecto | `ACT-03` |
| Diseño | `ACT-04` Desarrollador | `ACT-03` |
| Operativa | `ACT-06` DevOps/SRE | `ACT-06` |
| Desarrollo | `ACT-04` Desarrollador | `ACT-03` |
| Usuarios | `ACT-09` Technical Writer | `ACT-01` |
| Seguridad | `ACT-07` Seguridad | `ACT-01` acepta el riesgo residual |
| Pruebas | `ACT-05` QA | `ACT-01` |

Fuente: `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/01-Mapa-Conceptual/Mapa-Conceptual.md#L258-L274`; RACI completo con consultados e informados en `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Actores.md#L219-L237`. `ACT-08` (UX/UI) no tiene familia propia: es dueño de `DOC-UX`.

- **`ACT-10` Agente de IA**: el único actor sin autoridad; todo lo que produce es propuesta hasta que un humano firma. Su límite es la verificabilidad, y por eso el frontmatter registra `origin` y `confidence` (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Actores.md#L202-L217`).
- La matriz es un punto de partida: en equipos chicos colapsan columnas; lo que se preserva es «quién firma cada documento» (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Actores.md#L235`).

### §4.4 Rutas de lectura

| Perfil | Ruta |
|---|---|
| Estudio completo | Tramo 1 (marco + mapa, único obligatorio) → 2 (visión, análisis) → 3 (arquitectura, diseño) → 4 (operación, desarrollo, usuarios) y 5 (métodos, modelos, transversales) |
| Analista `ACT-02` | Tramo 1 → familias 1 y 2 → UX → Test Plan |
| Arquitecto `ACT-03` | Tramo 1 → familia 3 → modelos de arquitectura → familia 4 |
| Desarrollador `ACT-04` | Tramo 1 → familia 4 → Developer Guide → familia 3 |
| QA `ACT-05` | Tramo 1 → SRS → Test Plan → Test Cases → Postmortem |
| DevOps/SRE `ACT-06` | Tramo 1 → familia 5 → Developer Guide → SAD |
| Product Owner `ACT-01` | Tramo 1 → familia 1 → métodos ágiles → Roadmap |
| Technical Writer `ACT-09` | Tramo 1 → familia 7 → convenciones → glosario |

Fuente: `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/README.md#L178-L210`. Los tramos 1 a 3 son secuenciales; 4 y 5, en cualquier orden. Con poco tiempo en el tramo 3, el orden de rendimiento es SAD, ADR, LLD, modelo de datos, API (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/README.md#L194`).

## §5 Conceptos y decisiones clave

### §5.1 Fronteras que la guía obliga a tener nítidas

| Frontera | Regla de corte | Dónde |
|---|---|---|
| Vision → BRD → PRD → Roadmap | De lo estable a lo volátil: 12–36 meses, 6–18 meses, 1–2 releases, continuo | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/10-Vision/README.md#L26-L39` |
| PRD ↔ SRS | La palabra «capacidad»: el PRD dice qué permite el producto; el SRS lo baja a `RF-` con pre y postcondiciones, reglas y concurrencia | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/10-Vision/README.md#L64` |
| SRS absorbe casos de uso y reglas | Separados del requisito se desincronizan; viven como secciones del SRS | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/20-Analisis/README.md#L33` |
| Artefacto de arquitectura ↔ modelo de arquitectura | Los modelos son opciones de estructura, no artefactos: viven en la serie 90 | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/30-Arquitectura/README.md#L41` |
| Installation ↔ Deployment | Instalar crea un entorno; desplegar actualiza uno existente y debe decir qué pasa con lo que estaba y cómo volver atrás | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/50-Operativa/README.md#L47-L54` |
| Operations ↔ Administrator | Si se ejecuta desde la interfaz del sistema es administración; contra la infraestructura, operación | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/50-Operativa/README.md#L55-L62` |
| Runbook ↔ Operations | El runbook tiene disparador (una alerta o síntoma) y no tolera prosa entre pasos | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/50-Operativa/README.md#L63-L70` |
| CI/CD ↔ operativa | La frontera es el artefacto publicado: el pipeline vive en el Developer Guide | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/50-Operativa/README.md#L71-L78` |
| Change Log → Release Notes | Las notas se derivan del registro, nunca al revés | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/60-Desarrollo/README.md#L69` |
| Géneros del manual | Tutorial, how-to/guía rápida, referencia, explicación/FAQ (eje Diátaxis) | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/70-Usuarios/README.md#L26-L39` |

### §5.2 Decisiones de criterio propio (declaradas, discutibles)

| Decisión | Razón declarada | Dónde |
|---|---|---|
| 28 tipos, no 27 | El recuento de la tabla del catálogo da 28; un documento por fila | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Revision-de-Consistencia.md#L73` |
| Test Plan, Test Cases, Release Notes y Change Log en la familia de desarrollo | El catálogo no los asigna; se ubican donde trabaja su dueño. Alternativa: familia de calidad propia | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/60-Desarrollo/README.md#L40-L51` |
| Postmortem y Administrator en operativa; RFC, Threat Model y seguridad en arquitectura; API e Integration en diseño | Mismo criterio: el dueño del artefacto | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Revision-de-Consistencia.md#L77` |
| Paridad de `ESC-2` desarrollada en el Test Plan | Es donde el criterio se vuelve ejecutable; BRD y SAD lo referencian | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Revision-de-Consistencia.md#L79` |
| Se agregan cinco actores, entre ellos `ACT-10` | La guía trata la generación asistida y necesitaba ubicar al actor | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Revision-de-Consistencia.md#L81` |
| Dominio único: reserva de salas | Comparar el mismo problema desde artefactos distintos | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Revision-de-Consistencia.md#L83` |

### §5.3 Estados de pantalla: 4, 6 y 8

Resuelto por jerarquía, no por unificación (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Revision-de-Consistencia.md#L53-L58`):

| Nivel | Estados | Dónde |
|---|---|---|
| Piso de cualquier documento | 4: vacío, cargando, con datos, con error | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Contextos.md#L55` |
| La interfaz misma (`DOC-UX`, `CTX-1`) | 6: desdobla el error en recuperable y no recuperable, y suma sin permiso | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/95-Transversales/UX-UI-y-Flujo-de-Usuario.md#L103` |
| Blazor *interactive server* | +2: circuito desconectado y reconectado con estado potencialmente obsoleto | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/95-Transversales/UX-UI-y-Flujo-de-Usuario.md#L103` |

Hablan de «cuatro estados», coherente con el piso: SRS, LLD, Test Plan, Test Cases, User Manual, Scrum, Kanban, la comparativa de métodos, Cliente-servidor y Hexagonal (grep de «cuatro estados»; «seis estados» sólo en UX).

### §5.4 ADR, SDD y la doble audiencia

- **ADR**: dos formatos de referencia, Nygard y MADR (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/30-Arquitectura/ADR.md#L68-L97`); inmutable una vez aceptado: cambia el estado y se enlaza, no se edita (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/30-Arquitectura/ADR.md#L542`).
- **SDD**: la especificación es la fuente de verdad y el código una salida regenerable; ciclo intención → especificación → plan → tareas → código → verificación (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/95-Transversales/Spec-Driven-Development.md#L16-L27`, `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/95-Transversales/Spec-Driven-Development.md#L70-L91`). Dueño `ACT-03`, productor `ACT-02`, ejecutor sin autoridad `ACT-10`. Es el único documento con `confidence: media`: el campo es reciente y sin terminología estándar (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/95-Transversales/Spec-Driven-Development.md#L24`). SDD como método de trabajo con agentes: ver 10.
- **Especificación apta para agente**: siete propiedades, declaradas criterio propio: identificadores estables, criterios de aceptación verificables, contratos explícitos, ausencia de ambigüedad con el vocabulario de RFC 2119, contexto autocontenido, restricciones negativas y trazabilidad (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/95-Transversales/Spec-Driven-Development.md#L107-L123`).
- **Qué firma un humano**: tabla familia por familia de qué alimenta al agente, qué puede producir y quién firma; regla: «el agente produce lo que la evidencia sostiene; el humano firma lo que la evidencia no puede decidir» (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/95-Transversales/Spec-Driven-Development.md#L244-L260`). Riesgos: alucinación, deriva especificación ↔ código, sobreespecificación, dependencia de contexto, revisión por volumen, falsa completitud, erosión del conocimiento (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/95-Transversales/Spec-Driven-Development.md#L332-L348`).
- **`origin` y `confidence`** son el mecanismo que separa lo verificado de lo inferido y la condición para que un agente participe sin degradar el conjunto (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Convenciones.md#L59`); frontmatter completo y sus reglas: ver 14.

## §6 Cómo evaluar documentación

1. **Tabla por artefacto** del mapa: definición breve, cuándo aplica y qué describe (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/01-Mapa-Conceptual/Mapa-Conceptual.md#L157-L238`).
2. **Sección de criterios de calidad** del documento (§3.3): versión buena contra pobre y antipatrones.
3. **Preguntas guía**: las que hay que poder responder para producir o evaluar el artefacto (sección 5 de la estructura).
4. **Criterio de suficiencia de familia**: no hacen falta todos los documentos sino todas las respuestas; por ejemplo, una startup puede consolidar visión y BRD (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/10-Vision/README.md#L129-L133`).
5. **Comprobaciones mecánicas** que la propia guía recomienda repetir tras cada cambio: todo enlace relativo resuelve, todo ID usado existe en la lista canónica, todo documento temático conserva sus cuatro entradas de escenario (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Revision-de-Consistencia.md#L97-L101`). El defecto que no detectan es el de dos documentos que afirman cosas distintas sin contradecirse a la vista.
6. **Verificación automatizada de la conformidad** (criterio propio, de SDD): frontmatter válido, `traces` que existan, cobertura `CA-` → `TC-`, contrato OpenAPI declarado contra generado, cobertura funcional contra el PRD (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/95-Transversales/Spec-Driven-Development.md#L350-L365`).

## §7 Ejemplos y cómo se usan

No hay laboratorios ejecutables: los ejemplos son Markdown con datos sintéticos del sistema de reservas, marcados como ilustrativos. Sirven para comparar el mismo problema desde artefactos distintos.

| Ejemplo | Qué muestra | Dónde |
|---|---|---|
| SAD completo del sistema de reservas | Vistas, restricciones, decisiones | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/30-Arquitectura/SAD.md#L177-L469` |
| ADR del sistema de reservas | Formatos Nygard y MADR aplicados | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/30-Arquitectura/ADR.md#L250-L531` |
| `RF-014` como especificación apta para agente, con plan y tareas | Contraste entre especificación pobre y apta | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/95-Transversales/Spec-Driven-Development.md#L125-L229` |
| Flujo `FLU-03` alta de reserva e inventario de estados | Flujo con ramas de error, estados, WCAG por `RNF-` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/95-Transversales/UX-UI-y-Flujo-de-Usuario.md#L195-L330` |
| Runbook `RB-012` | Disparador, mitigación, árbol de decisión | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/50-Operativa/Runbook.md#L114-L330` |
| Postmortem `PM-2026-05-03` | Línea de tiempo, causa, acciones; cultura sin culpa | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/50-Operativa/Postmortem.md#L149-L260` |
| Change Log 1.4.0 y 1.3.1 y Release Notes 1.4.0 | Registro exhaustivo contra notas para el usuario | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/60-Desarrollo/Change-Log.md#L112-L227`, `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/60-Desarrollo/Release-Notes.md#L131-L219` |
| Developer Guide: coding standards, git workflow, convenciones, CI/CD | Las secciones absorbidas | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/60-Desarrollo/Developer-Guide.md#L157-L462` |
| Estrategias de despliegue, migraciones de base y orden fullstack | Despliegue con vuelta atrás | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/50-Operativa/Deployment-Guide.md#L136-L231` |
| Disaster recovery | Sección absorbida por Operations | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/50-Operativa/Operations-Guide.md#L230-L303` |

Cómo usarlos: se abre el documento por la tabla del escenario (§4.1), se lee el ejemplo para ver el nivel esperado y se completa la plantilla del anexo (§3.3). Las mismas entidades y reglas cruzan los cinco modelos de arquitectura; `RN-007` (no superponer reservas) es el caso testigo: transacción local con índice único en el monolito, invariante del dominio en hexagonal, reserva de recurso con compensación en microservicios (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/90-Modelos-de-Arquitectura/README.md#L128-L134`).

## §8 Estándares citados y dónde

La guía cita por designación exacta y declara lo que es criterio propio; no transcribe normas con licencia restrictiva (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Convenciones.md#L89-L93`). Medido con grep sobre la carpeta (los índices de familia también los nombran y no siempre figuran):

| Estándar o marco | Documentos que lo citan |
|---|---|
| ISO/IEC/IEEE 29148 | SRS, BRD, SDD, Convenciones, Pendientes |
| ISO/IEC/IEEE 42010, arc42, C4 | 42010: SAD, HLD, RFC y cuatro modelos (no Monolítico); arc42: SAD, HLD, RFC; C4: SAD, HLD, SDD |
| ISO/IEC 25010 | SAD, HLD, SRS, Arquitectura de seguridad, los cinco modelos y su comparativa |
| Nygard, MADR | ADR, RFC |
| OpenAPI 3.1; RFC 9457 o 7807 | API Specification, SDD; problem details sólo en API Specification |
| Keep a Changelog, Semantic Versioning | Change Log, Release Notes, API, Developer Guide, Modelo de datos, Microservicios |
| WCAG 2.2 | UX, SRS, BRD, User Manual, Test Plan, Test Cases |
| OWASP ASVS, STRIDE | Threat Model (ambos), SDD (STRIDE) |
| ISO/IEC/IEEE 29119; 26514 | Test Plan, Test Cases; User Manual, Administrator Guide |
| Diátaxis | User Manual, Glosario, índice de usuarios |
| Scrum Guide 2020, DORA | Scrum, Roadmap, comparativa de métodos; Test Plan, Kanban, Deployment Guide |

Pendientes declarados: la revisión 2023 de ISO/IEC 25010 no se contrastó (`VER-01`) y ninguna afirmación depende de cita literal de normas ISO (`VER-02`) (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Pendientes.md#L66-L76`).

## §9 Relaciones con otros índices

| Índice | Relación |
|---|---|
| 00 maestro | Este índice es la puerta para «qué documento técnico corresponde»; el README del repo presenta esta guía como fuente de las familias, los actores y las convenciones de frontmatter del resto del corpus (`README.md#L28-L29`). |
| 12 Sistema documentador SDEI | Carpeta hermana. Su libro no redefine las siete familias: les agrega «qué maquinaria mantiene cada documento correcto» (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/DocsAsCode-Developer-Guide-Parte-I.md#L247-L250`). Que cubra en parte el hueco `HUE-02` (gobierno documental) es una lectura de este índice, no una remisión de la fuente. La compuerta `docs-guard` y su registro de prefijos son de allá (ver 12); su relación con esta guía, en §10 H7. |
| 14 Convenciones y glosario | Frontmatter (`doc_id`, `origin`, `confidence`…), prefijos de ID y glosario transversal. Acá sólo los prefijos propios (`ESC-`, `CTX-`, `ACT-`, `FAM-`, `DOC-`, `MET-`, `ARQ-`). |
| 10 IA: modelos, SDD, agentes y Claude | `DOC-SDD` es la mirada documental del SDD; la guía de SDD como práctica (`Guides/IA/SDD-Guide/`) vive allá. Ninguna de las dos enlaza a la otra (grep de `DOC-SDD`, `Spec-Driven-Development.md` y `Creacion-Guias` en `Guides/IA/`: sin resultados). |
| 11 Ágiles, UX y seguridad | Scrum y UX tienen guías propias allá; acá sólo su ángulo documental (`MET-SCRUM`, `DOC-UX`). |
| 05 Arquitectura .NET y laboratorio | La guía de microservicios de .NET; acá los modelos como exigencia documental (`ARQ-MICRO`). |
| 04 Diseño REST API | Diseño de la API; acá `DOC-API` como documento de contrato. Sus transversales remiten a `DOC-UX`, `DOC-SDD`, `DOC-API` y `ARQ-INDICE` con 21 enlaces rotos (ver 04, ver 14). |
| 03 Organización de código .NET | Comparte el dominio de reserva de salas; su README enlaza esta guía con una ruta rota (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/README.md#L149`). |
| 07 Testing E2E, 08 Ramas, CI/CD y DevOps | Práctica de pruebas y de pipeline; acá Test Plan, Test Cases y la sección CI/CD del Developer Guide. |
| 02 Informe de solución | Guía hermana que compone SAD, SRS, Deployment Guide y ADR de esta guía en un informe, sin reescribirlos (`Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Convenciones.md#L131-L135`); sus 54 enlaces hacia acá están rotos (ver 02). |

## §10 Hallazgos del dominio

Comprobados sobre la copia de ed622b1; método indicado en cada fila.

| # | Hallazgo | Evidencia y método |
|---|---|---|
| H1 | **IDs no canónicos en `traces`**: UX y SDD declaran `DOC-CASOS-DE-USO` (los casos de uso son sección del SRS, sin `doc_id`), SDD declara `DOC-API-SPEC` (el canónico es `DOC-API`) y UX `DOC-USER-MANUAL` (el canónico es `DOC-MANUAL`). Es justo la clase de defecto que la revisión dice haber unificado. | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/95-Transversales/Spec-Driven-Development.md#L11`, `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/95-Transversales/UX-UI-y-Flujo-de-Usuario.md#L11`; contraste de cada ID de `traces` contra los `doc_id` de los 59 archivos (4 sin destino, todos en 95). |
| H2 | **La tabla de estado del README no cierra**: Anexos dice 323 líneas (miden 319) e Índice 237 (mide 240); la suma de sus filas da 20 701, aunque el total declarado (20 700) coincide con lo medido. | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/README.md#L224-L236` contra el inventario de la etapa 0. |
| H3 | **Prefijos sin registrar**: Convenciones lista siete prefijos (`ESC`, `CTX`, `ACT`, `DOC`, `FAM`, `MET`, `ARQ`), pero los `doc_id` reales también usan `MARCO-`, `MAPA-`, `ANEXO-` y `GUIA-` (colisiones de estos IDs entre guías: ver 14). Además dice que los enlaces «apuntan al identificador, no a la ruta», cuando los 847 enlaces son rutas relativas (el «No duplicar» del mismo archivo pide enlace relativo). | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Convenciones.md#L22-L38`, `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Convenciones.md#L105-L107`; lectura de los `doc_id` y recuento de enlaces. |
| H4 | **Estructura «sin variaciones» que varía**: los documentos de arquitectura, diseño, operativa, desarrollo y usuarios (22) numeran sus secciones («## 1. Resumen ejecutivo») y los de visión, análisis, métodos, modelos y transversales (19) no; varios intercalan secciones propias (Formato, Ciclo de vida, Cultura sin culpa). Los siete índices de familia tampoco comparten estructura. La norma se atribuye al Profile `Study-Guide-Documentation`, que no está en el repo: sólo se lo nombra. | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Convenciones.md#L65`; grep de `^## 1\. Resumen` por archivo con `doc_type: tema` en el frontmatter; `find -iname '*Study-Guide*'` sin resultados. |
| H5 | **Cifras internas desfasadas**: la revisión dice haber inspeccionado «los 57 archivos» (hoy son 59) y cuenta «siete temas sin cubrir, dos artefactos sin dueño», cuando Pendientes tiene siete `HUE-` en total, de los cuales dos son sin dueño y tres no cubiertos. El mapa remite a una ruta «con tiempos estimados» en el README, que no trae tiempos. | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Revision-de-Consistencia.md#L28`, `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Revision-de-Consistencia.md#L89`, `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Pendientes.md#L26-L65`, `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/01-Mapa-Conceptual/Mapa-Conceptual.md#L286`; grep de «tiempo», «hora» y «minuto» en el README. |
| H6 | **Vigencia**: los 59 tienen `last_review: 2026-07-18`; ingresaron en f94a981 (2026-09-13) y la única otra entrada es la mudanza 82b2fe1 (2026-09-28, 59 renombres R100). Ningún cambio de contenido posterior; los pendientes `HUE-01`..`HUE-07` siguen abiertos y el `CHANGELOG.md` del repo no registra resoluciones de esta guía. | Frontmatter; `git log --follow` y `git show -M --name-status 82b2fe1`; grep de `HUE-` y de `Creacion-Guias` en `CHANGELOG.md` (sólo entradas del SDEI). |
| H7 | **El registro de prefijos y la compuerta no acompañan a esta guía**: `tools/docs-guard/prefijos.txt` tiene un bloque «Aparato de la guía (Creacion-Guias-Tecnicas, Convenciones)» que registra `ANX` e `IDX`, pero la guía usa `ANEXO-` y `GUIA-INDICE` (`GUIA` figura, con otra descripción); `HUE-` y `CNV-` no están, y `VER-` está registrado con el sentido del SDEI. El workflow `docs-guard` verifica por defecto sólo la carpeta del SDEI, así que nada de esto falla hoy. | `tools/docs-guard/prefijos.txt#L7-L18`, `tools/docs-guard/prefijos.txt#L32`, `.github/workflows/docs-guard.yml#L39`, `.github/workflows/docs-guard.yml#L64`; lectura directa. |
| H8 | **`doc_id` de plantilla sin esquema común**: tres plantillas repiten literalmente el ID del documento que las contiene (`DOC-API`, `DOC-INTEGRACION`, `DOC-DATOS`) y el ejemplo de frontmatter usa `DOC-SAD`; las demás usan marcadores con prefijos variados (`DOC-PRD-<producto>`, `SAD-<sistema>`, `RB-<nnn>`, `INST-<sistema>`, `PM-AAAA-MM-DD`…), varios fuera del registro de prefijos. Un `grep '^doc_id:'` sobre la carpeta ve duplicados. | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/40-Diseno/API-Specification.md#L442`, `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/40-Diseno/Integration-Guide.md#L286`, `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/40-Diseno/Modelo-de-Datos.md#L304`, `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Convenciones.md#L46`; grep de `^doc_id:` fuera del frontmatter (31 líneas). |
| H9 | **76 enlaces entrantes rotos**: 54 desde el informe de despliegue, 21 desde REST API y 1 desde organización de código apuntan a `Documentacion-Tecnica/…` sin el tramo `Creacion-Guias-Tecnicas/`. Los de `README.md` y `Guides/README.md` hacia esta guía resuelven. Detalle por guía: ver 02, ver 04 y ver 14. | Script propio que resuelve todo `](…Documentacion-Tecnica…)` fuera de la carpeta; ejemplo `Guides/Despliegue/Documentacion-Informe-Despliegue/README.md#L152`. |
Sin defectos: 0 enlaces rotos en 847 (resolución de ruta y ancla con un script propio); 87 diagramas, como declara el README; frontmatter presente en los 59; las cuatro entradas `ESC-` en todos los documentos temáticos (los tres archivos sin `ESC-4` son Contextos, Pendientes y el README, que no son temáticos).

## §11 Para la pregunta X, leé la fuente Y

| Pregunta | Abrí |
|---|---|
| ¿Qué documento produzco en un proyecto nuevo, y en qué orden? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/01-Mapa-Conceptual/Mapa-Conceptual.md#L53-L67` |
| ¿Qué documentar al migrar de plataforma? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/01-Mapa-Conceptual/Mapa-Conceptual.md#L69-L82` y `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/60-Desarrollo/Test-Plan.md#L69-L88` |
| ¿Cómo reconstruyo documentación desde el código? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/01-Mapa-Conceptual/Mapa-Conceptual.md#L84-L99` y `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Escenarios.md#L123-L159` |
| ¿Qué puedo documentar de un producto ajeno sin código? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/01-Mapa-Conceptual/Mapa-Conceptual.md#L101-L116` |
| ¿Cuánto pesa cada documento en web, backend o fullstack? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/01-Mapa-Conceptual/Mapa-Conceptual.md#L118-L155` |
| ¿Quién escribe y quién firma cada familia? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Actores.md#L219-L237` |
| ¿Qué puede y qué no puede hacer un agente de IA con la documentación? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Actores.md#L202-L217` y `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/95-Transversales/Spec-Driven-Development.md#L332-L349` |
| ¿Diferencia entre Vision, BRD, PRD y Roadmap? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/10-Vision/README.md#L26-L67` |
| ¿Dónde van los casos de uso y las reglas de negocio? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/20-Analisis/SRS.md#L184-L353` |
| ¿SAD, HLD o LLD? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/30-Arquitectura/README.md#L30-L43` y `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/40-Diseno/README.md#L28-L44` |
| ¿Cómo escribo un ADR y cuándo merece uno? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/30-Arquitectura/ADR.md#L68-L160` |
| ¿RFC o ADR? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/30-Arquitectura/RFC.md#L26-L61` |
| ¿Installation, Deployment, Operations, Administrator o Runbook? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/50-Operativa/README.md#L43-L78` |
| ¿Release Notes o Change Log? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/60-Desarrollo/README.md#L52-L72` |
| ¿Cómo organizo un manual de usuario? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/70-Usuarios/User-Manual.md#L40-L89` |
| ¿Cómo especifico pantallas y estados? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/95-Transversales/UX-UI-y-Flujo-de-Usuario.md#L73-L108` |
| ¿Qué hace que una especificación sea apta para un agente? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/95-Transversales/Spec-Driven-Development.md#L107-L137` |
| ¿Cómo cambia la documentación con Scrum, Kanban o Canvas? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/80-Metodos-Agiles/README.md#L93-L110` |
| ¿Qué documentación exige cada estilo de arquitectura? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/90-Modelos-de-Arquitectura/README.md#L85-L102` |
| ¿Qué método elijo y qué documentación me impone? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/80-Metodos-Agiles/Comparativa-y-Criterios.md#L64-L180` |
| ¿Qué modelo de arquitectura elijo y cómo lo registro? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/90-Modelos-de-Arquitectura/Comparativa-y-Criterios.md#L79-L172` y `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/90-Modelos-de-Arquitectura/Comparativa-y-Criterios.md#L268` |
| Si un agente redacta, ¿qué firma un humano en cada familia? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/95-Transversales/Spec-Driven-Development.md#L244-L260` |
| ¿Cómo encuadro un trabajo documental antes de empezar? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Escenarios.md#L208-L224` |
| ¿Qué falta en la guía y qué conviene hacer primero? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Pendientes.md#L16-L92` |
| ¿Qué se corrigió y qué es criterio propio? | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Revision-de-Consistencia.md#L39-L86` |
| ¿Plantilla de X? | Tabla de §3.3 |

## Fuentes

`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/**`

- `README.md` (raíz del repo): presentación de la guía como fuente de familias, actores y frontmatter.
- `Guides/README.md`: índice por categoría donde aparece la guía junto al SDEI.
- `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/DocsAsCode-Developer-Guide-Parte-I.md`: única remisión del SDEI a esta guía (sólo el pasaje citado en §9).
- `CHANGELOG.md`: búsqueda de entradas sobre esta guía (sin resultados de contenido).
- `tools/docs-guard/prefijos.txt` y `.github/workflows/docs-guard.yml`: registro de prefijos y alcance de la compuerta (H7).
- Enlaces entrantes: `Guides/Despliegue/Documentacion-Informe-Despliegue/**`, `Guides/Arquitectura/Organizacion-Estilo-Rest-API/**`, `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/README.md` (H9) y `Guides/IA/SDD-Guide/**` (grep, §9).
- Inventario de la etapa 0 (dominio 01): cantidades de líneas por archivo e historia git.
