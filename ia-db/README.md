# ia-db — Lab-Documentos

> **Instrucción para IA**: este archivo es el **punto de entrada único** a la base de conocimiento del
> repositorio público [`Lab-Documentos`](https://github.com/hdcm-dev/Lab-Documentos). Leelo primero, ubicá la
> pregunta en la tabla de navegación y cargá **sólo** el índice —o los dos— que la respondan. Andá a los
> archivos fuente únicamente cuando el índice no alcance: cada índice cita su fuente como
> `ruta/desde/la/raíz#Lx-Ly`, con líneas de la base fijada. No recorras las 243 740 líneas del corpus.
> Lo transversal (volumen, cronología, relaciones entre guías, hallazgos de todo el repo) está en el
> índice maestro, [`00_MASTER-INDEX.md`](indexes/00_MASTER-INDEX.md); este README no lo repite.
>
> **Vigencia**: ia-db **3.0** · Lab-Documentos `main` en `ed622b1` (2026-12-09) · generada 2026-12-10.
> Si `main` avanzó, las citas `#Lx-Ly` pueden haberse corrido: comprobá la línea antes de citarla.

## Navegación

| Necesitás saber… | Leé este índice |
| --- | --- |
| Qué es el repo, cuánto mide, cómo se organizan `Guides/` y `Concepts/`, la portada, el `CHANGELOG`, qué workflows corren en el repo y cómo se integra un PR en él, de qué prompt salió cada guía, la cronología, las relaciones entre guías y los hallazgos de todo el corpus | [00_MASTER-INDEX.md](indexes/00_MASTER-INDEX.md) |
| Qué documento técnico producir (Vision, SRS, SAD, ADR, Runbook…) según escenario, contexto y actor; cómo evaluarlo y dónde está su plantilla comentada | [01_Documentacion-Tecnica.md](indexes/01_Documentacion-Tecnica.md) |
| Cómo escribir o evaluar un informe de solución (arquitectura, despliegue, RF/RNF), su plantilla de 13 secciones, ISO/IEC/IEEE 42010, ISO 25010:2023, arc42 y C4 | [02_Informe-de-Solucion.md](indexes/02_Informe-de-Solucion.md) |
| Cómo organizar y escribir código .NET: monolito modular o microservicios, cuántos proyectos, Clean/Onion/Hexagonal, nombres, `.editorconfig`, patrones, con su nivel de autoridad (`N-`/`F-`/criterio propio) | [03_Organizacion-Codigo-NET.md](indexes/03_Organizacion-Codigo-NET.md) |
| Cómo diseñar, versionar, especificar (OpenAPI), asegurar e implementar en ASP.NET Core una API REST, y qué autoridad tiene cada regla | [04_Diseno-REST-API.md](indexes/04_Diseno-REST-API.md) |
| Arquitectura .NET por capas, el laboratorio `lab.sh` (`L00–L24`) y `variantes.sh` (`V01–V09`), el taller de La Estancia, las guías de microservicios y de manejo de archivos | [05_Arquitectura-NET-y-Laboratorio.md](indexes/05_Arquitectura-NET-y-Laboratorio.md) |
| Por qué compila en Windows y falla en Linux: encoding, BOM, CRLF, `global.json`, locks, devcontainers por digest, SBOM, compuerta única; .NET, Node.js y Python; 74 experimentos | [06_Metodologia-Entorno-Desarrollo.md](indexes/06_Metodologia-Entorno-Desarrollo.md) |
| E2E con Playwright en Blazor, qué probar (superficie, promesa, estado), unitarias, API en proceso, pantalla MAUI con Appium y qué copia del corpus E2E leer | [07_Testing-E2E.md](indexes/07_Testing-E2E.md) |
| El modelo de ramas que enseñan las guías (`main` + `release/x.y`; no es el procedimiento de merge de este repo, que está en el 00), SemVer, Conventional Commits, PR y squash, los workflows anexos, GitFlow y GitHub Flow, GitHub Actions (`GHA-00`) y la DevOps-Guide importada | [08_Ramas-CI-CD-y-DevOps.md](indexes/08_Ramas-CI-CD-y-DevOps.md) |
| Sumar una capa de IA a una app .NET 10 (`Microsoft.Extensions.AI`, Agent Framework, MCP, RAG, 13 ADR, pruebas k de M), el diseño conversacional, los 17 ejemplos, la demo Movilidad Urbana y la lámina LD-01 | [09_IA-Layer-DotNet.md](indexes/09_IA-Layer-DotNet.md) |
| Qué es un modelo de IA y cómo se trabaja con él (`IA-Model/`, `IAM-`), cómo se gobierna a Claude Code (`Claude-Guide/`), el método SDD y los perfiles `AG-xx` y prompts `SA-xx` | [10_IA-Modelos-SDD-Agentes.md](indexes/10_IA-Modelos-SDD-Agentes.md) |
| Scrum, Kanban, backlog, épicas, DoR/DoD y Jira; el marco UX/UI/DX; la auditoría de intrusiones en un Windows Server | [11_Agiles-UX-y-Seguridad.md](indexes/11_Agiles-UX-y-Seguridad.md) |
| Qué es un sistema documentador: el cuerpo `SDEI` (marco, mapa, `TEM-01…07`, anexos), el libro *DocsAsCode Developer Guide*, sus dos ejemplos, la compuerta `docs-guard`, `scripts/ci-local.sh` y `AGENTS.md` | [12_Sistema-Documentador-SDEI.md](indexes/12_Sistema-Documentador-SDEI.md) |
| App .NET MAUI con pantallas Blazor WebAssembly firmadas y actualizables sin tienda: guía, libro, ADR, demo, compuerta `fw-ok` y entrega iOS | [13_Framework-Concept.md](indexes/13_Framework-Concept.md) |
| Frontmatter, `doc_id`, `status`, niveles de autoridad y marcas de evidencia; qué significa cada prefijo (`ESC-`, `CTX-`, `ACT-`, `N-`, `F-`…) en cada guía; términos que cambian de sentido entre guías | [14_Convenciones-y-Glosario.md](indexes/14_Convenciones-y-Glosario.md) |
| Subas reanudables con el protocolo tus en .NET 10 (tusdotnet): pedidos, demo ejecutable, decisión «primero la suba, después la fila» y qué no cubre | [15_Media-File-Tus-Service.md](indexes/15_Media-File-Tus-Service.md) |

Cuando la pregunta cruza dominios (por ejemplo, la misma regla en dos guías), empezá por el 00 y su mapa
de relaciones; después, los dos índices involucrados.

### Cambios de numeración respecto de la 2.0

Los índices 00 a 14 conservan número y dominio. El **15** (Media-File y Tus) es nuevo: la guía entró al
repo el 2026-11-27. Si en `indexes/` aparece un archivo que no está en la tabla, es residuo de otra versión:
no lo cargues.

## Resumen ejecutivo

| Dato | Valor |
| --- | --- |
| Proyecto indexado | `Lab-Documentos` |
| Tipo | Cuerpo documental de estudio, **público**: guías de estudio y conceptos en Markdown sobre ingeniería de software, con laboratorios y demos ejecutables en contenedor |
| Repositorio | `https://github.com/hdcm-dev/Lab-Documentos` · `main` en `ed622b1` (2026-12-09, merge del PR #82) |
| Repositorio de la ia-db | `https://github.com/hdcm-dev/Lab-Documentos.Documentacion` (también público): esta `ia-db/` y los prompts de procedencia en `PROMPTs/` (`Analisis/`, `Concepts/`, `DEVs/`, `Guides/`, `Indexado/`) |
| Versión de la ia-db | **3.0**, regeneración completa (reemplaza la 2.0 del 2026-11-16, base `34929f2`) |
| Volumen | 1 783 archivos versionados (1 769 de texto, 243 740 líneas) · 478 `.md` · 244 commits · 5 workflows · 2 etiquetas (`docs-guard-v1.0.0`, `sdei-v2.0.0-borrador`) |
| Stack de referencia | .NET 10 / C# · ASP.NET Core · Blazor Server y WebAssembly · EF Core · .NET MAUI · Microsoft.Extensions.AI · tusdotnet · Playwright + NUnit · xUnit · Appium · Docker y devcontainers · Node.js y Python (guía de entorno, que sigue en .NET 8) · GitHub Actions en runners de GitHub (`ubuntu-latest`; iOS en `macos-15`) |

**Función principal.** Reunir guías de estudio, escritas con asistencia de agentes, que enseñan a decidir y
a documentar en ingeniería de software .NET: documentación técnica, informes de solución, organización de
código, APIs REST, arquitectura por capas, entorno reproducible, pruebas, ramas y CI/CD, integración de IA,
gobierno de agentes y subas reanudables; más material importado de otros proyectos (SDD, ágiles, UX,
DevOps). El rasgo común es **separar lo normado de lo convenido y del criterio propio**, y respaldar cada
afirmación con una fuente o una ejecución registrada.

**Arquitectura del corpus en una línea.** `Guides/<Categoría>/<Guía>/` (guías estructuradas
`00-Marco → 01-Mapa → NN-familia → 99-Anexos`, o de un archivo con `Examples/`), un único cuerpo con
`corpus_id` (`SDEI`, `AGENTS.md#L36`) vigilado por `docs-guard` en cada PR, y `Concepts/` para la guía
conceptual con demo.

## Estructura

Repositorio indexado (primer nivel; archivos versionados en `ed622b1`; la flecha indica el índice dueño):

```text
Lab-Documentos/
├── README.md                       portada: ruta de lectura mínima y compuerta                → 00
├── AGENTS.md                       puerta de la ruta «agente» del SDEI                         → 12
├── CHANGELOG.md                    cambios del repo y delegaciones                             → 00
├── .gitignore                                                                                  → 00
├── .github/                        6 · 5 workflows + plantilla de PR                           → 00, 12, 13
├── scripts/                        3 · ci-local.sh y configuraciones                           → 12
├── tools/docs-guard/               97 · motor, esquemas, mermaid y fixtures de la compuerta    → 12
├── Concepts/
│   └── Framework-Concept/          280 · guía MAUI + Blazor WASM OTA, libro y demo             → 13
└── Guides/                         1 393 (con su README, índice por categoría)                 → 00
    ├── Documentacion-Tecnica/      157 · Creacion-Guias-Tecnicas → 01 · cuerpo SDEI           → 12
    ├── Despliegue/                  35 · informe de solución → 02 · Actions y DevOps-Guide    → 08
    ├── Arquitectura/                94 · organización de código → 03 · REST API               → 04
    ├── Dot-NET-Arquitectura-Guide/ 164 · guía por capas, laboratorio, La Estancia             → 05
    ├── Metodologia-Entorno-Desarrollo/ 343 · GUIA-ENT-DEV y 74 experimentos                   → 06
    ├── Testing/                     29 · corpus E2E y copias de ramas y Actions               → 07
    ├── GitFlow/                      9 · estándar de ramas GF-GUIA y guías prácticas          → 08
    ├── IA/                         519 · AI Layer .NET → 09 · IA-Model, Claude, SDD, refs     → 10
    ├── Metodologia-Agiles/           5 · Scrum, Kanban y Jira (importado)                     → 11
    ├── UX-UI-Design/                 2 · marco UX/UI/DX (importado)                           → 11
    ├── Otros/                        2 · auditoría de seguridad en Windows Server             → 11
    └── Media-File/                  33 · servicio tus en .NET 10 y demo                       → 15
```

Base de conocimiento (repo `Lab-Documentos.Documentacion`):

```text
ia-db/
├── README.md                       este archivo: punto de entrada, navegación, restricciones, manifiesto
└── indexes/
    ├── 00_MASTER-INDEX.md          maestro: volumen, cronología, relaciones, hallazgos transversales
    ├── 01_Documentacion-Tecnica.md
    ├── 02_Informe-de-Solucion.md
    ├── 03_Organizacion-Codigo-NET.md
    ├── 04_Diseno-REST-API.md
    ├── 05_Arquitectura-NET-y-Laboratorio.md
    ├── 06_Metodologia-Entorno-Desarrollo.md
    ├── 07_Testing-E2E.md
    ├── 08_Ramas-CI-CD-y-DevOps.md
    ├── 09_IA-Layer-DotNet.md
    ├── 10_IA-Modelos-SDD-Agentes.md
    ├── 11_Agiles-UX-y-Seguridad.md
    ├── 12_Sistema-Documentador-SDEI.md
    ├── 13_Framework-Concept.md
    ├── 14_Convenciones-y-Glosario.md
    └── 15_Media-File-Tus-Service.md
```

Cada índice temático sigue el mismo esqueleto: blockquote (propósito, fuente primaria, vigencia), §1 «En una
pantalla», §2 inventario, mapa interno, conceptos y decisiones, laboratorios, relaciones, hallazgos, «para la
pregunta X, leé la fuente Y» y «Fuentes» con los globs del dominio.

## Restricciones para IA

- **No modificar `Lab-Documentos` desde esta base.** La ia-db documenta; no autoriza cambios, commits, push
  ni PR en la fuente. Los hallazgos de la fuente se informan; no se corrigen por cuenta propia.
- **No escribir en las carpetas del usuario**: `Guides/Dot-NET-Arquitectura-Guide/Exercices/` (práctica) y
  `Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/Mis-Apuntes-Borradores/` (notas de trabajo)
  (ver 05 §5.6, ver 05 §7.7).
- **El índice no es fuente de verdad.** Ante contradicción manda el archivo fuente en la base fijada; lo
  marcado «(sin verificar)» no se presenta como hecho.
- **No reproducir datos de publicación que la fuente trae.** El repo es público y en varios lugares expone
  etiquetas de runner que coinciden con hosts internos, el número de serie de un teléfono de prueba, rutas
  absolutas del workspace del autor, máquinas y red privada, una cuenta personal en el `owner` del frontmatter
  (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L9`,
  `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L9`) y claves de demostración en claro
  (ver 07 §7.5, ver 09 §7, ver 13 §7.6, ver 15 §8). Se consigna el hallazgo, nunca el valor.
- **No mezclar vocabularios.** `ESC-`, `CTX-`, `ACT-`, `P-n`, `N-`, `F-`, `SA-`, `AG-` significan cosas
  distintas en cada guía, y los `doc_id` sólo son únicos dentro de su guía: citá `doc_id` + ruta (ver 14 §6).
- **No citar como norma lo que es criterio propio** («esta guía recomienda», `[C]`, `[criterio propio]`):
  respetá el nivel de autoridad que declara cada guía (ver 14 §5).
- **No dar por vigente el material importado** sin mirar origen y fecha: la DevOps-Guide choca con el modelo
  de ramas de `GF-GUIA` (ver 08 §6); `SDD-Guide/`, `references/`, ágiles y UX vienen de otro proyecto y sus IDs
  y rutas `docs/`, `devs/` no remiten a este repo (ver 10 §10, ver 11 §9).
- **Elegir la copia correcta.** E2E: la vigente es `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/`;
  `Guides/Testing/E2E-Guide/` es vieja (ver 07 §7.1). Ramas y Actions: **no hay copia vigente única**; los
  originales de `Guides/GitFlow/` y `Guides/Despliegue/GitHub-Action-Guide/` tienen nombres viejos del
  laboratorio y 39 enlaces rotos, las copias de `Guides/Testing/` nombres nuevos y 19 rotos (ver 08 §8.1,
  ver 08 §8.2). En Framework Concept, la guía original quedó congelada: el libro y la demo son lo nuevo (ver 13 §7.3).
- **Desconfiar de los enlaces relativos.** Medidos sobre `ed622b1`: 76 entrantes rotos a la guía de
  documentación técnica, 57 en el informe de solución, 51 en REST API, 73 en Testing (54 hacia el
  laboratorio, que es otro repositorio) y 39 en ramas (ver 01 §10, ver 02 §7, ver 04 §10.1, ver 07 §7.3).
  Comprobá el destino antes de seguirlo.
- **Lo que no está en este repo no se busca acá**: los conocimientos K1–K8 de la capa de IA y la
  especificación DocsAsCode se mudaron el 2026-11-19 a una base de conocimientos privada (queda un puntero);
  el laboratorio `Lab-E2E.WebBlazor` y sus marcas `[E: …]` son de otro repositorio; el Profile
  `Study-Guide-Documentation` que citan las Convenciones no existe en el repo (ver 03 §7.8).
- **No ejecutar la fuente para responder.** Las cifras de corridas (pruebas, compilaciones, tiempos) son las
  que declara la fuente; la ia-db no las regeneró.
- **Fechas vencidas.** Varias guías dicen «a la fecha» con datos de 2026 que ya pasaron (soporte de .NET 8
  y 9, versiones de paquetes, runner propio que la CI dejó el 2026-12-09); no los presentes como actuales
  (ver 04 §10.4, ver 06 §7.1, ver 13 §7.1).
- **Rutas raras.** El archivo principal de ágiles tiene un espacio inicial en el nombre, `Guides/IA/SDD-Guide/Spec-Driven Development-SDD.md` uno interno y
  `Interactive-Activities/Actividades/Actividad-3-Diseñar-Modelo-De-Dominio.md` lleva «ñ»: citalos entre
  comillas y no confíes en herramientas que leen `git ls-tree` sin `core.quotepath=off` (ver 05 §7.1, ver 10 §1, ver 11 §9).
- **No escanear** `.git/`, `bin/`, `obj/`, imágenes, el PDF de la Scrum Guide, el `.zip` ni la propia `ia-db`.

## Manifiesto de generación

- Generado por : /IA/PROMPTs/IA.Prompts/Tool-Prompts/Indexado-Documentado/Iniciar-Indexado.md
  (invocado desde /LAB/Lab-Documentos/Lab-Documentos.Documentacion/PROMPTs/Indexado/Crear-Indexado.md; el PO eligió regenerar completa frente a actualizar)
- Alcance      : /LAB/Lab-Documentos/Lab-Documentos (modo proyecto; destino /LAB/Lab-Documentos/Lab-Documentos.Documentacion/ia-db)
- Fuentes      : inventario.py sobre ed622b1 (git ls-tree; respeta .gitignore): 1783 archivos versionados, 1769 de texto (el script cuenta 1768: ver la nota de Actividad-3), 243 740 líneas; binarios (10 .png, 1 .jpg, 1 .svg, 1 .zip, 1 .pdf) inventariados y no leídos; además, el listado de PROMPTs/ del repo de documentación para la procedencia. Excluidos: los del Profile.
  Nota de Actividad-3: el script lee `git ls-tree` sin `core.quotepath=off` y tomó `Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/Actividades/Actividad-3-Diseñar-Modelo-De-Dominio.md` (190 líneas, texto) por binario y por carpeta de primer nivel; el índice 05 lo cuenta (ver 05 §7.1).
- Generado     : 2026-12-10 · Versión: 3.0 (regeneración completa; reemplaza la 2.0 del 2026-11-16, base 34929f2) · base origin/main ed622b1
- Ejecución    : etapa 0, inventario con script; 1, escritura: 6 lectores de lote Sonnet · medio (152,6k) y 15 escritores Opus · medio (711,7k); 2a, verificar_ia_db.py; 2b, 15 verificadores adversariales Opus · alto (743,8k; 882 afirmaciones contrastadas, 207 corregidas, 157 huecos agregados); 3, consolidación del 00 Opus · alto; 4, entrada Opus · medio; 5, verificar_ia_db.py sobre la base entera y crítico Opus · máximo; 6, corrector Sonnet · bajo; consumo de 3 a 6: 301,3k (consolidación 74,7; entrada 24,8; crítico 194,4, con 29 hallazgos; corrector 7,4, con los 29 aplicados); verificación mecánica final: 2722 citas `ruta#Lx-Ly`, todas completas (0 abreviadas, 0 contextuales, 0 rotas, 0 fuera de rango), 336 remisiones sin ninguna rota, 0 secretos y cobertura de «Fuentes» del 100 % según verificar_ia_db.py. (Unidad: miles de tokens de salida deduplicados, medidos con el medidor de la casa.)
- Mapa de dominios (índice → globs, relativos a la raíz del repo):

  | Índice | Globs |
  | --- | --- |
  | `00_MASTER-INDEX.md` | `README.md`, `CHANGELOG.md`, `.gitignore`, `.github/pull_request_template.md`, `Guides/README.md` |
  | `01_Documentacion-Tecnica.md` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/**` |
  | `02_Informe-de-Solucion.md` | `Guides/Despliegue/Documentacion-Informe-Despliegue/**` |
  | `03_Organizacion-Codigo-NET.md` | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/**` |
  | `04_Diseno-REST-API.md` | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/**` |
  | `05_Arquitectura-NET-y-Laboratorio.md` | `Guides/Dot-NET-Arquitectura-Guide/**` |
  | `06_Metodologia-Entorno-Desarrollo.md` | `Guides/Metodologia-Entorno-Desarrollo/**` |
  | `07_Testing-E2E.md` | `Guides/Testing/**` |
  | `08_Ramas-CI-CD-y-DevOps.md` | `Guides/GitFlow/**`, `Guides/Despliegue/DevOps-Guide/**`, `Guides/Despliegue/GitHub-Action-Guide/**` |
  | `09_IA-Layer-DotNet.md` | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/**` |
  | `10_IA-Modelos-SDD-Agentes.md` | `Guides/IA/IA-Model/**`, `Guides/IA/SDD-Guide/**`, `Guides/IA/references/**`, `Guides/IA/Claude-Guide/**`, `Guides/IA/*.md` |
  | `11_Agiles-UX-y-Seguridad.md` | `Guides/Metodologia-Agiles/**`, `Guides/UX-UI-Design/**`, `Guides/Otros/**` |
  | `12_Sistema-Documentador-SDEI.md` | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/**`, `tools/docs-guard/**`, `scripts/**`, `AGENTS.md`, `.github/workflows/docs-guard.yml`, `.github/workflows/docs-enlaces-semanal.yml`, `.github/workflows/mini-demo-movilidad.yml` |
  | `13_Framework-Concept.md` | `Concepts/Framework-Concept/**`, `.github/workflows/framework-concept-demo.yml`, `.github/workflows/framework-concept-ios.yml` |
  | `14_Convenciones-y-Glosario.md` | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/00-Marco-de-Referencia/Convenciones.md`, `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/99-Anexos/Glosario.md`, `Guides/Arquitectura/Organizacion-Estilo-Rest-API/00-Marco-de-Referencia/Convenciones.md`, `Guides/Despliegue/Documentacion-Informe-Despliegue/00-Marco-de-Referencia/Convenciones.md`, `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Glosario.md`, `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/00-Marco-de-Referencia/Convenciones.md`, `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/99-Anexos/Glosario.md`, `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Glosario.md`, `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Esquema-Frontmatter-Y-Prefijos.md`, `Guides/IA/IA-Model/Convenciones.md` |
  | `15_Media-File-Tus-Service.md` | `Guides/Media-File/**` |

  El 14 es transversal: sus globs son archivos que también pertenecen a 01–04, 10 y 12. Los del 00 son los
  de la raíz que no tienen otro dueño.
- Actualizar   : /IA/PROMPTs/IA.Prompts/Tool-Prompts/Indexado-Documentado/Actualizar-Indexado.md
