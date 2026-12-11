# 00 · Índice maestro

> **Propósito**: visión general de `Lab-Documentos` para decidir qué índice temático abrir: qué es el repositorio,
> cuánto pesa cada carpeta y qué índice la cubre, cómo se organizan `Guides/`, `Concepts/` y la raíz, de qué prompt
> salió cada guía, cómo se relacionan las guías, cómo evolucionó el repo y qué hallazgos cruzan dominios. El detalle
> de cada guía vive en los índices 01–15: acá sólo se remite.
> **Fuente primaria**: los archivos de la raíz (`README.md`, `AGENTS.md`, `CHANGELOG.md`, `.gitignore`,
> `.github/`), `Guides/README.md`, `git log` y `git ls-tree` de sólo lectura sobre `Lab-Documentos`, el inventario
> de la etapa 0, los índices 01–15 de esta ia-db y los prompts de `PROMPTs/` del repo de documentación.
> **Vigencia**: ia-db 3.0 · Lab-Documentos main ed622b1 (2026-12-09) · generado 2026-12-10

Rutas relativas a la raíz de `Lab-Documentos` salvo las que llevan el prefijo `Documentacion:` (raíz del repo
hermano `Lab-Documentos.Documentacion`). «(sin verificar)» marca lo que no se comprobó en esta etapa.

## §1 En una pantalla

| Dato | Valor |
|---|---|
| Qué es | Repositorio **público** de guías de estudio y conceptos sobre desarrollo de software, en Markdown y leído en GitHub, sin sitio publicado (`README.md#L14-L17`, `AGENTS.md#L43-L45`) |
| Para quién | Personas que estudian (las Study-Guide declaran rutas «aprender / resolver / evaluar») y agentes de código, que entran por `AGENTS.md` (`README.md#L25-L32`) |
| Archivos | **1 783** versionados: **1 769** de texto (**243 740** líneas) y 14 binarios (10 PNG, 1 JPG, 1 SVG, 1 PDF, 1 ZIP); 478 `.md`, 603 `.cs`, 124 `.sh`, 74 `.csproj` |
| Historia | **244** commits, **90** merges, del 2026-08-23 (`f7fa8c9`, «Initial commit») al 2026-12-09 (`ed622b1`, PR #82) |
| Etiquetas | `docs-guard-v1.0.0` (sobre `14d5a28`, creada el 2026-10-29) y `sdei-v2.0.0-borrador` (sobre `31660d3`, creada el 2026-11-07) |
| CI | 5 workflows en `.github/workflows/`, todos en runners de GitHub desde el 2026-12-09 (`CHANGELOG.md#L6-L15`) |
| Stack dominante | .NET 10 / C# · ASP.NET Core · Blazor (Server y WebAssembly) · EF Core · .NET MAUI · Microsoft.Extensions.AI · tusdotnet · Playwright + NUnit · Appium · Docker y devcontainers; .NET 8 sólo en el laboratorio de entorno (ver 06) |
| Único «cuerpo» | `SDEI`, la única carpeta con `corpus_id` y la única que la compuerta `docs-guard` bloquea en los PR; el resto son guías «heredadas» (`AGENTS.md#L36`, ver 12) |
| Rasgo común | Separar lo normado, lo convenido y el criterio propio, y respaldar cada afirmación con fuente o ejecución registrada; cada guía lo marca a su manera (ver 14 §5) |

### Qué índice abrir para cada familia

| Familia | Carpeta | Índice |
|---|---|---|
| Documentación técnica (28 tipos, 7 familias) | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/` | ver 01 |
| Informe de solución y despliegue | `Guides/Despliegue/Documentacion-Informe-Despliegue/` | ver 02 |
| Organización y estilo de código .NET | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/` | ver 03 |
| Diseño de APIs REST en ASP.NET Core | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/` | ver 04 |
| Arquitectura .NET por capas, laboratorio, taller, microservicios y archivos | `Guides/Dot-NET-Arquitectura-Guide/` | ver 05 |
| Entorno de desarrollo reproducible (74 experimentos) | `Guides/Metodologia-Entorno-Desarrollo/` | ver 06 |
| Pruebas E2E, unitarias, API y Appium | `Guides/Testing/` | ver 07 |
| Modelo de ramas, GitHub Actions, DevOps | `Guides/GitFlow/`, `Guides/Despliegue/GitHub-Action-Guide/`, `Guides/Despliegue/DevOps-Guide/` | ver 08 |
| Capa de IA en .NET y diseño conversacional | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/` | ver 09 |
| Modelos de IA, Claude Code, SDD y perfiles de agentes | `Guides/IA/IA-Model/`, `Claude-Guide/`, `SDD-Guide/`, `references/` | ver 10 |
| Scrum/Jira, UX/UI/DX y seguridad en Windows | `Guides/Metodologia-Agiles/`, `Guides/UX-UI-Design/`, `Guides/Otros/` | ver 11 |
| Sistema documentador (cuerpo `SDEI`), `docs-guard`, `AGENTS.md` | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/`, `tools/`, `scripts/` | ver 12 |
| App MAUI híbrida actualizable sin tienda | `Concepts/Framework-Concept/` | ver 13 |
| Frontmatter, prefijos, marcas y glosario entre guías | transversal (sin carpeta) | ver 14 |
| Subas reanudables con tus en .NET 10 | `Guides/Media-File/Tus-Service/` | ver 15 |

## §2 Inventario por carpeta

Cifras del inventario de la etapa 0 sobre ed622b1, corregidas por el archivo
`Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/Actividades/Actividad-3-Diseñar-Modelo-De-Dominio.md`
(190 líneas): el inventario lo contó como binario y como carpeta espuria `"Guides/` porque leyó `git ls-tree`
con las comillas que git pone a los nombres no ASCII (§7, T9). Aquí está sumado a su carpeta real.

| Carpeta | Archivos | De texto | Líneas | Índice |
|---|---:|---:|---:|---|
| `Guides/Arquitectura/` | 94 | 94 | 32 648 | 03 (38 · 11 321) y 04 (56 · 21 327) |
| `Guides/Despliegue/` | 35 | 35 | 11 175 | 02 (30 · 5 348) y 08 (`DevOps-Guide` 4 · 2 853; `GitHub-Action-Guide` 1 · 2 974) |
| `Guides/Documentacion-Tecnica/` | 157 | 150 | 36 100 | 01 (59 · 20 700) y 12 (91 · 15 400, más 7 PNG) |
| `Guides/Dot-NET-Arquitectura-Guide/` | 164 | 164 | 13 348 | 05 (corregido: el inventario daba 163 y 13 158) |
| `Guides/GitFlow/` | 9 | 9 | 4 874 | 08 |
| `Guides/IA/` | 519 | 517 | 60 807 | 09 (477 · 45 461, más SVG y JPG de LD-01) y 10 (40 · 15 346) |
| `Guides/Media-File/` | 33 | 33 | 3 337 | 15 |
| `Guides/Metodologia-Agiles/` | 5 | 4 | 4 290 | 11 (más el PDF de la Scrum Guide 2020) |
| `Guides/Metodologia-Entorno-Desarrollo/` | 343 | 343 | 13 340 | 06 |
| `Guides/Otros/` | 2 | 2 | 1 555 | 11 |
| `Guides/Testing/` | 29 | 26 | 18 047 | 07 (más 3 PNG) |
| `Guides/UX-UI-Design/` | 2 | 2 | 2 038 | 11 |
| `Guides/README.md` | 1 | 1 | 32 | 00 |
| **`Guides/` (total)** | **1 393** | **1 380** | **201 591** | el inventario daba 1 392 · 1 379 · 201 401 |
| `"Guides/` (espuria) | 0 | 0 | 0 | el inventario daba 1 archivo binario: es la Actividad-3, ya sumada arriba |
| `Concepts/Framework-Concept/` | 280 | 279 | 34 900 | 13 (más 1 ZIP de semilla) |
| `tools/docs-guard/` | 97 | 97 | 4 727 | 12 (2 082 líneas son el lockfile de mermaid, según 12) |
| `scripts/` | 3 | 3 | 285 | 12 |
| `.github/workflows/` | 5 | 5 | 864 | 12 (`docs-guard`, `docs-enlaces-semanal`, `mini-demo-movilidad`: 309) y 13 (`framework-concept-*`: 555) |
| `.github/pull_request_template.md` | 1 | 1 | 34 | 00 (origen en 13) |
| `AGENTS.md` | 1 | 1 | 142 | 12 |
| `README.md` · `CHANGELOG.md` · `.gitignore` | 3 | 3 | 1 197 | 00 |
| **Total** | **1 783** | **1 769** | **243 740** | el inventario daba 1 768 de texto y 243 550 líneas |

Los quince dominios no se superponen: la suma de los archivos de texto por índice (00: 5; 01: 59; 02: 30; 03: 38;
04: 56; 05: 164; 06: 343; 07: 26; 08: 14; 09: 477; 10: 40; 11: 8; 12: 195; 13: 281; 15: 33) da 1 769. El 14 no
tiene carpeta propia. Los dominios más grandes por líneas son 09 (45 461), 13 (35 455), 04 (21 327), 12 (20 863)
y 01 (20 700); por archivos, 09 y 06, por el código de sus ejemplos.

## §3 Organización

### §3.1 `Guides/`: las diez categorías del índice

`Guides/README.md` es el índice por categoría (`Guides/README.md#L21-L32`). Ocho de las diez filas enlazan sólo la
carpeta, no la guía.

| Categoría (`Guides/README.md`) | Qué enlaza | Guías que contiene | Índice |
|---|---|---|---|
| Documentación técnica | las dos guías por su README | Creación de guías técnicas · Sistema documentador (`SDEI`) | 01 · 12 |
| Arquitectura | `Arquitectura/` y `Dot-NET-Arquitectura-Guide/` (carpetas) | organización de código, REST API (README vacío, 0 bytes) · arquitectura .NET, interactiva, microservicios, archivos | 03 · 04 · 05 |
| Despliegue | `Despliegue/` (carpeta) | informe de solución · GitHub Actions (`GHA-00`) · DevOps-Guide importada | 02 · 08 |
| Control de versiones | `GitFlow/` (carpeta) | estándar del modelo de ramas (`GF-GUIA`) y prácticas GitFlow / GitHub Flow | 08 |
| IA | `IA/` (carpeta) | capa de IA .NET y diseño conversacional · IA-Model · Claude-Guide · SDD-Guide · references | 09 · 10 |
| Archivos y multimedia | la guía tus por su archivo (`Guides/README.md#L28`) | `Tus-Net-Service-Devel-Guide.md`; `Manejo-Archivos-Guide.md` (en 05) no figura | 15 |
| Metodologías | `Metodologia-Agiles/` y `Metodologia-Entorno-Desarrollo/` | Scrum/Jira · entorno de desarrollo | 11 · 06 |
| Pruebas | `Testing/` (carpeta) | corpus E2E, `Test-Guide/`, nomenclatura, copias de ramas y Actions | 07 |
| UX/UI | `UX-UI-Design/` (carpeta) | marco UX/UI/DX y entregables SA-03 | 11 |
| Otros | `Otros/` (carpeta) | auditoría de seguridad en red Windows | 11 |

El nombre de categoría no siempre coincide con el contenido: el informe de solución vive en `Despliegue/` aunque su
objeto es documentación (ver 02 §7), y la carpeta `GitFlow/` documenta un modelo que **no** es GitFlow, sino tronco
con ramas `release/x.y` (ver 08 §1).

### §3.2 `Concepts/`

Una sola carpeta, `Concepts/Framework-Concept/`: la guía original congelada (00–08 y 99, ADR-0001), el libro
unificado, `Decisiones/`, `Conocimientos/` y la `Demo/` compilable (261 archivos, 28 058 líneas) con su compuerta
`fw-ok`. El README del repo la describe sólo como «material conceptual de apoyo» (`README.md#L39`). Detalle: ver 13.

### §3.3 La raíz

| Archivo | Qué es | Dónde se trata |
|---|---|---|
| `README.md` | Portada humana (`LAB-DOCUMENTOS-README`, `vigente`): ruta mínima de lectura en 3 pasos, tabla de estructura y la compuerta `docs-guard` (`README.md#L25-L54`) | aquí |
| `AGENTS.md` | Puntero para agentes: definiciones (cuerpo, clases D/P/H), ruta de lectura del agente, cómo validar con `scripts/ci-local.sh`, qué puede y qué no puede cambiar (`AGENTS.md#L32-L110`) | ver 12 |
| `CHANGELOG.md` | Keep a Changelog con secciones por fecha y carpeta, más las **delegaciones del merge** vigentes (`CHANGELOG.md#L1-L4`, `CHANGELOG.md#L30-L36`) | aquí (§6) |
| `.gitignore` | Plantilla estándar de Visual Studio (`.gitignore#L1-L4`), una excepción para la receta de versiones de iOS (`.gitignore#L12-L14`), bases y salidas del laboratorio E2E y el archivo local de raíces de `docs-guard` (`.gitignore#L433-L447`) | aquí |
| `.github/pull_request_template.md` | Cuatro campos obligatorios (unidad, qué sigue, ficha de tienda, datos que se recogen); nació del expediente 0001 de Framework Concept y los dos campos de tienda piden «no aplica» si el PR no toca la demo (`.github/pull_request_template.md#L1-L5`, `.github/pull_request_template.md#L16-L34`) | aquí; resumen: ver 12 §5.3; sale de las decisiones P6.6 y P1 del expediente 0001: ver 13 §4.2 |

### §3.4 Los cinco workflows y su índice

| Workflow | Disparo | Runner | Índice dueño |
|---|---|---|---|
| `docs-guard.yml` | PR, push, manual y `workflow_call` (`.github/workflows/docs-guard.yml#L25-L33`) | `ubuntu-latest` (`.github/workflows/docs-guard.yml#L61`) | 12 |
| `docs-enlaces-semanal.yml` | programado, manual y PR por rutas (`.github/workflows/docs-enlaces-semanal.yml#L14-L27`) | `ubuntu-latest` | 12 |
| `mini-demo-movilidad.yml` | PR por rutas y manual (`.github/workflows/mini-demo-movilidad.yml#L16-L24`) | `ubuntu-latest` | 12 (mini demo del SDEI; no es de Framework Concept) |
| `framework-concept-demo.yml` | todo PR, **sin** `paths`: el alcance lo decide un job (`.github/workflows/framework-concept-demo.yml#L1-L23`); su `fw-ok` es el check requerido de `main` según 13 | `ubuntu-latest` | 13 |
| `framework-concept-ios.yml` | push por rutas y manual (`.github/workflows/framework-concept-ios.yml#L37-L47`) | `macos-15` (`.github/workflows/framework-concept-ios.yml#L74`) | 13 |

Los workflows del **modelo de ramas** que enseña el 08 (`ci.yml`, `release.yml`, `auditoria-convergencia.yml`)
no corren en este repo: viven como anexo para copiar (ver 08 §5). Ningún workflow compila los ejemplos de 05, 06,
09 ni la demo tus de 15.

## §4 Procedencia: qué prompt produjo cada guía

Los prompts del PO viven en `PROMPTs/` del repo de documentación y se leen sin modificarlos. `Guides/NN-…` numera
los pedidos en orden de llegada: esa es la numeración «guía 16», «guía 18» que aparece en el corpus (§7, T5).
Varios prompts declaran como destino otro repositorio del workspace: esas guías se escribieron allí y entraron a
`Lab-Documentos` después (en `f94a981` o en `82b2fe1`, §6).

| Carpeta de prompts | Guía producida (carpeta actual) | Evidencia | Índice |
|---|---|---|---|
| `Guides/01-Crear-Guia-Estudio-Modelo-Ramas` | Estándar del modelo de ramas (`GF-GUIA`), escrito para el laboratorio de GitFlow | `Documentacion:PROMPTs/Guides/01-Crear-Guia-Estudio-Modelo-Ramas/Guia-Estudio.md#L10-L20` | 08 |
| `Guides/02-Crear-Guia-GithubFlow` | Práctica de GitHub Flow (`GHF-GUIA`), mismo origen | `Documentacion:PROMPTs/Guides/02-Crear-Guia-GithubFlow/Crear-Guia-GithubFlow.md#L1-L14` | 08 |
| `Guides/03-GitHub-Action` | `Guides/Despliegue/GitHub-Action-Guide/` (`GHA-00`) | `Documentacion:PROMPTs/Guides/03-GitHub-Action/Guia-GitHub-Action-Estudio.md#L10-L22` | 08 |
| `Guides/04-Crear-E2E-Guide-Developer-Guide` | Corpus E2E; destino declarado en el repo de documentación del laboratorio E2E, llegó con `82b2fe1` | `Documentacion:PROMPTs/Guides/04-Crear-E2E-Guide-Developer-Guide/Crear-E2E-Guide-Developer-Guide.md#L27` | 07 |
| `Guides/05-Crear-Practica-Interactiva-Practica-GitHubFlow` | Práctica interactiva de GitHub Flow; nombra `Template-SDD-Aplicado` (hoy en `Guides/Testing/`) | `Documentacion:PROMPTs/Guides/05-Crear-Practica-Interactiva-Practica-GitHubFlow/Crear-Practica-Interactiva-GitHubFlow.md#L10-L14`, `Documentacion:PROMPTs/Guides/05-Crear-Practica-Interactiva-Practica-GitHubFlow/Crear-Practica-Interactiva-GitHubFlow.md#L153` | 08 · 07 |
| `Guides/06-Crear-Dot-NET-Arquitectura-Guide` (5 prompts) | Guía .NET (reedición), guía interactiva, conocimiento de reglas de negocio y taller de La Estancia | `Documentacion:PROMPTs/Guides/06-Crear-Dot-NET-Arquitectura-Guide/01-Reedicion-Arquitectura.md#L13-L17`, `Documentacion:PROMPTs/Guides/06-Crear-Dot-NET-Arquitectura-Guide/03-Actividad-Interactiva.md#L13-L17` | 05 |
| `Guides/07-Seguridad-Red-Windows-Guide` | Guía de seguridad y cuaderno (destino viejo `Guides/Seguridad-Red-Windows-Guide/`, hoy en `Guides/Otros/`) | `Documentacion:PROMPTs/Guides/07-Seguridad-Red-Windows-Guide/Crear-Seguridad-Red-Windows-Guide.md#L26-L30` | 11 |
| `Guides/08-Crear-Guia-Organizacion-Estilo-Patrones-Codigo` | Organización y estilo de código, a partir de apuntes de otro repo | `Documentacion:PROMPTs/Guides/08-Crear-Guia-Organizacion-Estilo-Patrones-Codigo/Crear-Guia-Organizacion-Estilo-Patrones-Codigo.md#L10-L18` | 03 |
| `Guides/09-Flujo-Trabajo-Desarrollo-Versionado` | Ninguna: el prompt está vacío (0 líneas) | `Documentacion:PROMPTs/Guides/09-Flujo-Trabajo-Desarrollo-Versionado/Crear-Guia-Flujo-Trabajo-Desarrollo-Versionado.md` | — |
| `Guides/10-Generacion-Documentacion-Informe-Despliegue` | Informe de solución (el sistema de audiencias del ejemplo sale del contexto del prompt) | `Documentacion:PROMPTs/Guides/10-Generacion-Documentacion-Informe-Despliegue/Generacion-Documentacion-Informe-Despliegue.md#L10-L22` | 02 |
| `Guides/11-Generacion-Documentacion-Tecnica` | Creación de guías técnicas (generada primero en otro repo) | `Documentacion:PROMPTs/Guides/11-Generacion-Documentacion-Tecnica/Crear-Guia-de-Estudio-Documentacion-Tecnica.md#L10-L22` | 01 |
| `Guides/12-Organizacion-Estilo-Patrones-Codigo` | Puntero de 5 líneas a un prompt de otro repo; su título dice «Rest API» aunque la carpeta es de patrones (sin verificar cuál de los dos produjo la guía) | `Documentacion:PROMPTs/Guides/12-Organizacion-Estilo-Patrones-Codigo/Crear-Guia-de-Organizacion-Estilo-Patrones-Codigo.md#L1-L3` | 03 |
| `Guides/13-Organizacion-Estilo-Rest-API` | REST API; sus objetivos repiten los de la guía de documentación técnica | `Documentacion:PROMPTs/Guides/13-Organizacion-Estilo-Rest-API/Crear-Guia-de-Organizacion-Estilo-Rest-API.md#L14-L21` | 04 |
| `Guides/14-Sistema-De-Documentador-Tecnico` | El apunte de un solo archivo (hoy archivado en la etiqueta `sdei-v2.0.0-borrador`) y el libro *DocsAsCode Developer Guide* | `Documentacion:PROMPTs/Guides/14-Sistema-De-Documentador-Tecnico/01-Crear-Analizar-Sistema-De-Documentador-Tecnico-Guide.md#L21`, `Documentacion:PROMPTs/Guides/14-Sistema-De-Documentador-Tecnico/02-Ajuste-Coherencia-Reedicion-Documentacion.md#L48` | 12 |
| `DEVs/Enchacement/01-Replanteo-Y-Analisis` | Cuerpo `SDEI` y `docs-guard` (expedientes 0002 y 0003 de DocsAsCode; sólo `OUTPUTs/`) | `Documentacion:PROMPTs/DEVs/Enchacement/01-Replanteo-Y-Analisis/OUTPUTs/Expedientes/` | 12 |
| `Guides/15-Metodologia-Entorno-Desarrollo` | Metodología de entorno, con mesa evaluadora | `Documentacion:PROMPTs/Guides/15-Metodologia-Entorno-Desarrollo/Crear-Analizar-Metodlogia-Entorno-Desarrollo.md#L35` | 06 |
| `Guides/16-IA-Layer` | Capa de IA .NET y diseño conversacional. Sólo hay `OUTPUTs/`: el prompt de origen que cita la reedición no está en la carpeta | `Documentacion:PROMPTs/Guides/16-IA-Layer/OUTPUTs/Crear-IA-Layer-Guide-Reedicion.md#L1-L8` | 09 |
| `Guides/17-IA-Estudio` | Temario inicial de estudio de IA a partir de una fuente externa que también cita `SDD-Guide/`; no hay guía con ese nombre (relación con 10, sin verificar) | `Documentacion:PROMPTs/Guides/17-IA-Estudio/01-Crear-Temario-Inicial.md#L10-L13` | 10 |
| `Guides/18-IA-Model` | `Guides/IA/IA-Model/` (expediente 0001; `CHANGELOG.md#L84`) | `Documentacion:PROMPTs/Guides/18-IA-Model/01-Crear-Study.Guide.md#L23` | 10 |
| `Concepts/01-Framework-Concept` (5 prompts) | Guía, demo, ajustes de autenticación e iOS, libro y Conocimiento | `Documentacion:PROMPTs/Concepts/01-Framework-Concept/01-Crear-Framework-Concept.md#L10-L30` | 13 |
| `DEVs/Fixs/01` a `04` | Mejoras del Beginner E2E (en el repo del laboratorio) y de las tres guías de ramas | `Documentacion:PROMPTs/DEVs/Fixs/02-Mejoras-Documetnacion-GitFlow-Practice-Guide/Mejoras-Documentacion.md#L1-L6` | 07 · 08 |
| `Indexado/` | Esta ia-db (crear y actualizar) | `Documentacion:PROMPTs/Indexado/Crear-Indexado.md#L1-L11` | — |
| `Analisis/` | Vacía | — | — |

**Sin prompt en `PROMPTs/`**: `Claude-Guide/` (PR #78), la guía tus (PR #81), `Microservicios-Guide.md` y
`Manejo-Archivos-Guide.md`, y el material importado de otros proyectos: `SDD-Guide/`, `references/`, Scrum/Jira,
UX/UI y `DevOps-Guide/` (ver 10 §1, ver 11 §1, ver 08 §6). Los `DEVs/` restantes (`Breaking-Change`, `Changed`,
`Features`, `Refactor`) sólo tienen un README de una o dos líneas que define la categoría; `Features/` suma `Ciclo-De-Mejoras/INPUTs/`.

## §5 Relaciones entre guías

### §5.1 Quién remite a quién (comprobado en los índices)

| Desde | Hacia | Cómo | Estado del enlace | Detalle |
|---|---|---|---|---|
| Informe de solución (02) | Documentación técnica (01) | Compone SAD, SRS, ADR, HLD y guías de operación sin reescribirlos | 54 enlaces rotos (ruta anterior a `82b2fe1`) | ver 02 §7, ver 01 §10 |
| REST API (04) | Documentación técnica (01) | Transversales `DOC-UX`, `DOC-SDD`, `DOC-API`, `ARQ-INDICE` | 21 rotos | ver 04 §10 |
| Organización de código (03) | Documentación técnica (01) | «Guía hermana», mismo dominio de reserva de salas | 1 roto (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/README.md#L149`) | ver 03 §7 |
| REST API (04) | Organización de código (03) | `TEM-ENDP`, `TEM-MODELOS`, `TEM-PART`, `TEM-CAPAS`, `TEM-MICRO` | sanos | ver 03 §6 |
| Metodología de entorno (06) | GitFlow, Despliegue y arquitectura .NET (08, 05) | campo `related` | sanos | ver 06 §6 |
| Capa de IA .NET (09) | Arquitectura .NET (05) | campo `related` | sano | ver 09 §6 |
| IA-Model (10) | Capa de IA .NET (09) | por ruta en M0; por número («guía 16») en 10 piezas | ruta sana; el número no enlaza | ver 10 §9 |
| Nomenclatura E2E (07) | Arquitectura .NET (05) | regla inglés/español | roto: ruta anterior al renombre `203ebd7` | ver 05 §7.3 |
| Tus (15) ↔ Manejo de archivos (05) | — | la general recomienda tusdotnet; la de tus lo implementa | **ninguna enlaza a la otra** | ver 15 §7 |

### §5.2 Temas que se tratan en más de una guía

| Tema | Dónde | Relación | Índices |
|---|---|---|---|
| SDD | `SDD-Guide/` (método de un proyecto importado), `DOC-SDD` (01), `TEM-SDD` (contrato OpenAPI, 04), `TEM-07` del SDEI | Cuatro tratamientos sin enlace mutuo | 10, 01, 04, 12 |
| Microservicios | `TEM-MICRO` (03), `Microservicios-Guide.md` (05), `ARQ-MICRO` (01) | Sin enlaces cruzados; la de 05 usa MediatR y AutoMapper, que la guía .NET principal descarta | 03, 05, 01 |
| Carpetas o proyectos | 03 «carpetas primero» · 05 «una carpeta no restringe nada» · 09 ADR-11 (capas como carpetas con prueba de arquitectura) | Posiciones distintas, cada una con su criterio | 03, 05, 09 |
| `global.json` y `rollForward` | `TEM-BUILD` (03) frente a la guía de entorno (06) | Recomendación por defecto divergente | ver 03 §7.7, ver 06 §7.6 |
| Minimal APIs o controllers | `TEM-ENDP` (03) y `TEM-MINIMAL` (04) | Tratado dos veces adrede; matiz sobre la recomendación oficial | ver 03 §7.6 |
| UX y DX | marco UX/UI/DX §10 (11), DX en REST (04), `DOC-UX` (01) | Sin enlaces | 11, 04, 01 |
| Scrum y ágiles | guía Jira y Estudio (11), `MET-SCRUM`/`MET-KANBAN` (01) | Sin enlaces | 11, 01 |
| RAG | `IAM-09` y `General-Guide` §10 (10), capa de IA (09) | Tres planos que no se enlazan | 10, 09 |
| Pruebas | corpus E2E (07), `Test-Plan`/`Test-Cases` (01), pruebas de API (04), estrategia de Framework Concept (13) | Ángulos distintos | 07, 01, 04, 13 |
| Subas reanudables | decisión F-01 del informe (02), recomendación (05), implementación (15) | Ninguna enlaza a otra | 02, 05, 15 |
| Laboratorio MovilidadUrbana (`Lab-E2E.WebBlazor`, otro repo) | base del corpus E2E (07), caso de la capa de IA (09, commit `8fb4c3a`), mini demo del SDEI (12), dominio de la demo FC (13) | Mismo caso, cuatro usos | 07, 09, 12, 13 |
| Proyecto Motor DSL | `SDD-Guide/`, `references/` (10), ágiles y UX (11), `DevOps-Guide/` (08) | Material importado con IDs de ese proyecto | 10, 11, 08 |
| Dominio «reserva de salas» | 01, 03, 04 | Ejemplo sintético compartido por las tres Study-Guide | 01, 03, 04 |

### §5.3 Qué copia leer

| Material | Copia que manda | La otra | Índice |
|---|---|---|---|
| Corpus E2E (E2E-00, E2E-01) | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/` | `Guides/Testing/E2E-Guide/`, remanente viejo sin enlaces entrantes | ver 07 §7.1 |
| Estándar de ramas, prácticas, `GHA-00` y workflows anexos | **Ninguna del todo**: los originales de `Guides/GitFlow/` y `Guides/Despliegue/` tienen nombres viejos del laboratorio y 39 enlaces rotos; las copias de `Guides/Testing/` tienen nombres nuevos y 19 rotos. Mismos `doc_id` | — | ver 08 §8.2, ver 07 §7.2 |
| Framework Concept | El libro unificado y `Demo/README.md` | La guía original 00–08 y 99, congelada por ADR-0001 (2026-11-02) | ver 13 §7.3 |
| SDEI | Los documentos del cuerpo (fuente) | El libro, edición de lectura compilada; el apunte de un solo archivo quedó archivado en la etiqueta `sdei-v2.0.0-borrador` (`CHANGELOG.md#L98-L114`) | ver 12 §1 |
| Arquitectura .NET | `Dot-NET-Arquitectura-Guide.md` v2.5.0 | La guía interactiva v0.4.0, atrasada respecto de la v2.5.0 | ver 05 §7.2 |
| Claude Code | `Guides/IA/Claude-Guide/` | El antiguo directorio `Claude-Guide.md/` (renombrado en el PR #78) | ver 10 §1 |
| Conocimientos K1–K8 y DocsAsCode | La base de conocimientos privada (fuera del repo) | Un `README.md` puntero por carpeta; las citas viejas se leen contra `8791fb1` (`CHANGELOG.md#L38-L51`) | ver 09 §1, ver 12 §1 |

## §6 Evolución

### §6.1 Commits por mes

| Mes | Commits | Merges | Hitos |
|---|---:|---:|---|
| 2026-08 | 9 | 4 | Alta del repo; PR #1 siembra una aplicación de práctica con pruebas E2E y PR #2 sus workflows de GitFlow |
| 2026-09 | 22 | 3 | `7cf7731` (2026-09-13, mensaje «.») retira la aplicación (58 archivos, incluidos `CODEOWNERS` y workflows); `f94a981` (mismo día, «.») ingresa 237 archivos de guías; reedición de la guía .NET (2026-09-18); renombre `203ebd7` (2026-09-20); `82b2fe1` (2026-09-28) reorganiza `Guides/` por categoría e ingresa el corpus E2E (PR #9) |
| 2026-10 | 79 | 35 | `68902e4` (2026-10-11, «.») ingresa la guía de entorno con su laboratorio (344 archivos, casi todos de esa carpeta); Framework Concept (PR #10, 2026-10-26); `docs-guard` completo (PR #16, 2026-10-27); cuerpo SDEI y `AGENTS.md` (2026-10-27) |
| 2026-11 | 131 | 47 | libro del SDEI; IA-Model (2026-11-07); conversacional 1.0.0 → 1.6.0 y K1–K8; base de la 2.0 (`34929f2`, PR #77, 2026-11-15); PR #78–#81 |
| 2026-12 | 3 | 1 | PR #82: la CI pasa al runner de GitHub |

Cinco commits llevan como mensaje sólo «.» (`f94a981`, `7cf7731`, `2cd8ea6`, `1fbdd23`, `68902e4`); los dos de
ingreso de guías mueven más de 100 000 líneas entre ambos.

### §6.2 `CHANGELOG.md`

43 entradas fechadas, del 2026-09-18 (`CHANGELOG.md#L672-L696`) al 2026-12-09 (`CHANGELOG.md#L6-L15`). Además de
los cambios, asienta las **delegaciones del merge** al agente que conduce cada unidad: fecha, quién decidió,
alcance, guarda G1–G4 con techo de espera, merge atado al SHA de la cabeza y nunca `squash`
(`CHANGELOG.md#L30-L36`, `CHANGELOG.md#L90-L96`, `CHANGELOG.md#L500-L507`). Qué guías no tienen entrada: §7, T8.

### §6.3 Lo que cambió desde la ia-db 2.0 (base `34929f2`, 2026-11-15)

| PR | Merge | Commit | Qué cambió | Índice |
|---|---|---|---|---|
| #78 | `ece5a63` (2026-11-18) | `ee8228e` | `Claude-Guide.md/` pasa a `Claude-Guide/` y suma `General-Guide.md` y `Metodologias-Guide.md` (+1 558 líneas); **sin entrada en el CHANGELOG** | 10 |
| #79 | `8791fb1` (2026-11-18) | `574c1ee` | La entrega de iOS corre sólo en `macos-15` de GitHub (`CHANGELOG.md#L53-L61`) | 13 |
| #80 | `40c9102` (2026-11-19) | `be986aa` | Los conocimientos K1–K8 de la capa de IA y el de especificación DocsAsCode se mudan a la base privada; quedan punteros (22 archivos, −6 444 líneas; `CHANGELOG.md#L38-L51`) | 09 · 12 |
| #81 | `19fa5b9` (2026-11-27) | `28d3b24`, `95a96df` | Guía y demo tus en .NET 10 (35 archivos, +3 359 líneas) y fila nueva en `Guides/README.md` (`CHANGELOG.md#L17-L36`) | 15 (nuevo) |
| #82 | `ed622b1` (2026-12-09) | `27a1ae9`, `16a320f` | Cuatro workflows pasan a `ubuntu-latest` con SDK 10.0.403 fijado por `setup-dotnet`; motivo: el repo es público (`CHANGELOG.md#L6-L15`) | 12 · 13 |

Neto entre `34929f2` y `ed622b1`: de 1 757 a 1 783 archivos (36 agregados, 10 borrados, 17 modificados, 1
renombre). La numeración de índices 00–14 se conserva; el 15 es nuevo. La 2.0 citaba la reorganización como
`9162e07`, un commit con el mismo mensaje y la misma fecha que **no** está en la historia de `main`: el de `main`
es `82b2fe1`.

## §7 Hallazgos transversales

Ordenados por cuánto pueden desviar a un agente que use esta base. Cada fila remite al índice con el detalle.

### T1. Enlaces relativos rotos (medidos sobre ed622b1)

| Guía | Enlaces relativos | Rotos | Causa principal | Índice |
|---|---:|---:|---|---|
| Informe de solución | 283 | 57 | ruta anterior a `82b2fe1` hacia la guía hermana (54) | ver 02 §7 |
| REST API | 644 | 51 (+3 falsos positivos) | 21 por `82b2fe1`; 28 a nombres que nunca existieron; 2 anexos inexistentes | ver 04 §10.1 |
| Testing | 236 | 73 en 13 archivos | 54 hacia el laboratorio, que es otro repo; 19 de las copias aplanadas | ver 07 §7.3 |
| Ramas y Actions (originales) | 89 | 39 en 7 archivos | mudanza a `Git-Flow-Guides/` y `82b2fe1` | ver 08 §8.1 |
| Framework Concept | 228 | 223 | 222 enlazan desde la raíz del workspace (`](/LAB/…`), que no resuelve en GitHub; 1 en el borrador | ver 13 §7.6 |
| `references/` y Claude-Guide | — | 3 visibles | destinos renombrados | ver 10 §10 |
| Arquitectura .NET (taller) | — | 2 y rutas viejas | carpetas renombradas en el taller | ver 05 §7.3 |
| Ágiles | 1 | 1 | `guia-de-estudio.md` inexistente | ver 11 §9 |
| Organización de código | 498 | 1 | profundidad anterior a `82b2fe1` | ver 03 §7.1 |
| SDEI | ~1 030 | 3 deliberados | — | ver 12 §7 |
| Documentación técnica · entorno · capa de IA · IA-Model · tus | 839 · 79 · 62 · 391 · 3 (a archivo; 01 y 09 suman también los enlaces que son sólo ancla: 847 y 2 784) | 0 | — | 01, 06, 09, 10, 15 |

Recuento de esta etapa con un script que salta los bloques de código (cerca de cierre sin info string) y comprueba
la existencia del destino, sin anclas: coincide con los índices en 02, 03, Testing, ramas (35 en `Guides/GitFlow/`
más 4 en `GHA-00`) y SDEI. **Regla para el agente**: comprobá el destino antes de seguir un enlace relativo.

### T2. Copias y vigencia: leer la que manda

Ver §5.3. Lo que más confunde: el estándar de ramas tiene dos copias con el mismo `doc_id` y ninguna vigente del
todo, y la guía original de Framework Concept describe una CI y un runner que ya no existen (ver 13 §7.1).

### T3. Lo que el corpus cita y no está en el repo

| Referencia | Quién la cita | Índice |
|---|---|---|
| Laboratorio `Lab-E2E.WebBlazor` y sus marcas `[E: …]` | corpus E2E, capa de IA, SDEI, Framework Concept | 07, 09, 12, 13 |
| Base de conocimientos privada (K1–K8, DocsAsCode, conformación de PR) | punteros `Conocimientos/README.md`, `CHANGELOG.md#L31` | 09, 12 |
| Profile `Study-Guide-Documentation` | las Convenciones de las cuatro Study-Guide y de IA-Model, y `Metodologias-Guide.md`: 6 archivos lo nombran, ninguno lo contiene | ver 03 §7.8 |
| Reglas de un PromptFramework externo | informe de solución (2 enlaces) | ver 02 §7 |
| Rutas `docs/` y `devs/` del proyecto de origen | guía Jira, plan de mejoras DevOps, `references/` | ver 11 §9, ver 10 §10 |
| Expedientes y folios del repo de documentación | IA-Model, Framework Concept, `CHANGELOG.md` | 10, 13 |

### T4. El mismo prefijo significa cosas distintas

`ESC-`, `CTX-`, `ACT-`, `P-n`, `N-`, `F-`, `SA-`, `AG-`, `E-0x`, `C-x`: cada guía los numera por su cuenta (por
ejemplo, el arquitecto es `ACT-01` en 02 y `ACT-03` en 01; `P-1…P-10` y `P-1…P-9` en los dos libros de 09). Hay
18 `doc_id` repetidos fuera de los fixtures y 10 prefijos fuera del registro de `docs-guard`. Citá siempre
`doc_id` + ruta. Tabla por guía y choques: ver 14 §6.

### T5. Numeraciones viejas que cruzan guías

| Numeración | Dónde aparece | Qué es hoy | Índice |
|---|---|---|---|
| «guía 16» | IA-Model en 10 piezas; conversacional (3 veces); ramas `guia16/…` | La capa de IA .NET: es el número de la carpeta de prompts `Guides/16-IA-Layer` del repo de documentación (§4), no una numeración del repo | ver 10 §10 |
| «Guía 18» | `CHANGELOG.md#L70-L96` | IA-Model (`Guides/18-IA-Model`) | 10 |
| índice `10_Convenciones-y-Glosario.md` | `Guides/IA/IA-Model/Convenciones.md#L40-L41`, `Guides/IA/IA-Model/Convenciones.md#L383` | Nombre del índice de convenciones de la ia-db anterior a la 2.0; desde la 2.0 (y en la 3.0) es el 14 | ver 14 §10 |
| anclas `cN-k` / `sM-k` | libro de integración de 09 | Anclas dobles para no romper los enlaces de la numeración vieja | ver 09 §7 |
| `9162e07` | maestro de la 2.0 | Fuera de `main`; la reorganización es `82b2fe1` (§6.3) | — |

### T6. Fechas vencidas que la propia guía anuncia

.NET 8 y .NET 9 terminaban soporte el 2026-11-10 y .NET 11 salía en noviembre de 2026, según las guías REST, .NET
y de entorno; el laboratorio de entorno sigue en `net8.0`. No se contrastó con Microsoft qué pasó después (sin
verificar). Ver 04 §10.4, ver 05 §7.5, ver 06 §7.1.

### T7. Publicación en un repo público

`AGENTS.md` prohíbe en lo versionado «rutas de una máquina, direcciones IP, hosts ni usuarios» y pide nombrar los
repos privados sólo por alias (`AGENTS.md#L109-L110`); la compuerta no lo controla y sólo vigila el SDEI. En la
fuente quedan, por tipo (esta base no reproduce ningún valor):

| Tipo | Dónde | Índice |
|---|---|---|
| Identificador de una cuenta personal en `owner` | frontmatter de la guía .NET y de la interactiva, de la guía de entorno y una entrada del `CHANGELOG.md` (2026-10-27) | ningún índice lo trata: `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L9`, `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquiectura-Interactive-Guide.md#L9`, `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L9`, `CHANGELOG.md#L456` |
| Nombre de un host interno como etiqueta del runner autoalojado | 12 archivos de `Guides/Testing/`, los originales de `Guides/GitFlow/` y `GHA-00`, la guía original de Framework Concept y su `Demo/`, y dos entradas del `CHANGELOG.md` (la del 2026-10-29 sobre el runner, que nombra un host también en el título, y la del 2026-10-27 sobre la compuerta) | ver 07 §7.5, ver 08 §8, ver 13 §7.6 |
| Red privada y máquinas del entorno | guía original de Framework Concept y `Demo/` (README, diseño y scripts) | ver 13 §7.6 |
| Ruta absoluta del workspace del autor | 14 README de `Examples/` de la capa de IA; `Contextos/` del taller .NET | ver 09 §7, ver 05 §7.3 |
| Número de serie del teléfono de prueba | `Pruebas-De-Interfaz` del corpus E2E | ver 07 §7.5 |
| Valores de demostración en claro, sin aviso de rotación | configuración, `compose.yaml`, script y guía tus | ver 15 §8 |
| Repos privados nombrados por ruta o nombre | `Framework-APP.md`, lámina LD-01 y §16.8 de la capa de IA, `CHANGELOG.md#L31` | 13, 09 |

Lo decide el PO; el arreglo es en la fuente, no en esta base.

### T8. Material sin entrada en el `CHANGELOG.md`

Búsqueda por nombre de carpeta en `CHANGELOG.md` (0 apariciones): `Claude-Guide/` (PR #78), la v2.5.0 de la guía
.NET, `Documentacion-Informe-Despliegue/`, `Organizacion-Estilo-Patrones-Codigo/`, `Organizacion-Estilo-Rest-API/`,
`Metodologia-Entorno-Desarrollo/`, el corpus E2E y su reorganización `82b2fe1`, `Estandares-Modelo-Ramas-Guide/`,
`GitHub-Action-Guide/`, `DevOps-Guide/`, `SDD-Guide/`, Scrum/Jira, UX/UI y seguridad. La guía de documentación
técnica aparece sólo en una corrección de enlaces. Además, la entrada del 2026-09-21 afirma que ningún documento
citaba las rutas viejas de las prácticas de ramas, y es falso (`CHANGELOG.md#L509-L515`; ver 08 §8.1).

### T9. Limitaciones de las herramientas de indexado

| Caso | Efecto | Índice |
|---|---|---|
| Nombre con «ñ» (`Actividad-3-Diseñar-Modelo-De-Dominio.md`, Unicode precompuesto) | `git ls-tree` sin `core.quotepath=off` (ni `-z`) lo devuelve entre comillas y con escapes octales: el inventario lo contó como binario y como carpeta `"Guides/`, y una cita con rango a ese archivo sale «no existe» en `verificar_ia_db.py` | ver 05 §7.1 |
| Nombres con espacio (`Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md`, `SDD-Guide/Spec-Driven Development-SDD.md`) | La expresión de citas del verificador no admite espacios: las citas a esos archivos quedan sin control automático | ver 11 §9, ver 10 §1 |
| Encabezados `#` dentro de bloques de código y cercas anidadas con info string | Un índice por `grep '^#'` o un contador de enlaces que alterna cercas a ciegas da cifras falsas | ver 10 §10 |
| Fichas de lote de la etapa 1 | Tenían cifras falsas que los verificadores corrigieron en 05, 06, 09 y 13 | 05, 06, 09, 13 |

### T10. La compuerta y el `status` no miden calidad

`docs-guard` bloquea sólo el cuerpo `SDEI` (más `AGENTS.md`, `README.md` y `Guides/README.md` en algunos
controles); el resto del corpus no se valida, por eso conviven `doc_id` repetidos, valores fuera de vocabulario y
guías sin frontmatter (Claude-Guide, SDD-Guide, references, DevOps, tus, ágiles, UX). Las Study-Guide figuran
100 % `vigente` con una sola revisión de julio, mientras SDEI, IA-Model y Framework Concept, más nuevos y
verificados, figuran en `borrador`. Ver 12 §7, ver 14 §10.

### T11. Quedó (sin verificar)

- Fechas reales de fin de soporte de .NET 8/9 y de la salida de .NET 11; estado del draft F-02 (04, 05, 06).
- Lo que el corpus afirma del laboratorio `Lab-E2E.WebBlazor` y si `Persistencia` o `Persistence` coincide con la
  aplicación real (07, 08); los PNG de capturas del SDEI y el PDF de Scrum, no abiertos (12, 11).
- Qué prompt produjo la guía de organización de código (08 o 12, §4) y la relación de `17-IA-Estudio` con 10.
- Si la extensión del libro de integración superó su tope de 60 000 palabras (09); si LaEstancia compila (05).
- Las URL externas de los anexos (las cubre el carril semanal `docs-enlaces-semanal`).

## §8 Para la pregunta X, leé el índice Y

| Pregunta | Índice |
|---|---|
| ¿Qué documento técnico escribo (Vision, SRS, SAD, ADR, Runbook) según escenario, contexto y actor? | ver 01 |
| ¿Cómo escribo o evalúo un informe de solución con arquitectura, despliegue y RF/RNF? | ver 02 |
| ¿Monolito modular o microservicios? ¿Cuántos proyectos, qué capas, qué nombres, qué `.editorconfig`? | ver 03 |
| ¿Cómo diseño, versiono, especifico en OpenAPI y aseguro una API REST en ASP.NET Core? | ver 04 |
| ¿Cómo construyo una solución .NET por capas paso a paso, con comandos y capturas? | ver 05 |
| ¿Por qué compila en Windows y falla en Linux? ¿Qué fijo (BOM, SDK, locks, imagen por digest, SBOM)? | ver 06 |
| ¿Qué pruebo en E2E y qué baja a unitarias? ¿Playwright, API en proceso, Appium? | ver 07 |
| ¿Qué modelo de ramas enseñan las guías de ramas (`GF-GUIA`), cómo se versiona y qué workflows trae el modelo? | ver 08 |
| ¿Cómo se integra un PR en este repo (delegación del merge, guarda G1–G4, commit de merge sin `squash`)? | §6.2 de este índice y ver 12 §5.3 |
| ¿Cómo sumo una capa de IA a una app .NET (M.E.AI, Agent Framework, MCP, RAG) y la pruebo? | ver 09 |
| ¿Qué es un modelo de IA, cómo se elige y cómo se gobierna a Claude Code? | ver 10 |
| ¿Qué son SDD y los perfiles `AG-xx`/`SA-xx`, y de qué proyecto vienen? | ver 10 |
| ¿Scrum o Kanban? ¿Cómo armo el backlog en Jira? ¿Qué entregables de UX? | ver 11 |
| ¿Cómo investigo una intrusión en un Windows Server? | ver 11 |
| ¿Qué es la compuerta `docs-guard`, qué bloquea y cómo la corro en local? | ver 12 |
| ¿Qué puede cambiar un agente en este repo y qué no? | ver 12 |
| ¿Cómo actualizo pantallas de una app MAUI sin pasar por la tienda? ¿Qué es `fw-ok`? | ver 13 |
| ¿Qué significa `ESC-`, `CTX-`, `N-`, `P-` en tal guía? ¿Qué campos lleva el frontmatter? | ver 14 |
| ¿Cómo implemento subas reanudables con tus y tusdotnet? | ver 15 |
| ¿Qué copia de una guía duplicada leo? | §5.3 de este índice |
| ¿Qué guías tratan el mismo tema y chocan? | §5.2 de este índice |
| ¿De qué prompt salió una guía? | §4 de este índice |
| ¿Qué cambió desde la ia-db 2.0? | §6.3 de este índice |
| ¿Qué datos sensibles quedaron en el repo público y dónde? | §7, T7 |
| ¿Puedo confiar en un enlace relativo de tal guía? | §7, T1 |
| ¿Qué workflow es de qué dominio? | §3.4 de este índice |

## Fuentes

`README.md`, `CHANGELOG.md`, `.gitignore`, `.github/pull_request_template.md`, `Guides/README.md`

- `AGENTS.md` y `.github/workflows/docs-guard.yml`, `.github/workflows/docs-enlaces-semanal.yml`,
  `.github/workflows/mini-demo-movilidad.yml`, `.github/workflows/framework-concept-demo.yml`,
  `.github/workflows/framework-concept-ios.yml` (sólo disparo y runner; el detalle es de 12 y 13).
- `git log`, `git ls-tree` (con `core.quotepath=off`) y `git diff --name-status` de sólo lectura sobre
  `Lab-Documentos` entre `f7fa8c9`, `34929f2` y `ed622b1`; etiquetas `docs-guard-v1.0.0` y `sdei-v2.0.0-borrador`.
- Inventario de la etapa 0 (totales, primer nivel, binarios, historia, etiquetas y archivos de la raíz), corregido
  como se indica en §2; archivo de trabajo, no versionado.
- Notas de los escritores (W1) y de los verificadores (W2) de esta regeneración, archivos de trabajo no versionados;
  lo tomado de ellas se comprobó en la fuente o en el índice que lo afirma.
- Los índices 01–15 de esta ia-db, en particular sus secciones de inventario, relaciones y hallazgos.
- `Documentacion:PROMPTs/Guides/` (01 a 18), `Documentacion:PROMPTs/Concepts/01-Framework-Concept/`,
  `Documentacion:PROMPTs/DEVs/`, `Documentacion:PROMPTs/Analisis/` y `Documentacion:PROMPTs/Indexado/`, sólo lectura.
- El maestro de la 2.0 se usó sólo como lista de preguntas; ninguna cifra sale de él.
