# 12 · Sistema documentador SDEI

> **Propósito**: destilar el cuerpo documental `SDEI` («Sistema de documentación e integración»), su libro *DocsAsCode Developer Guide*, sus dos ejemplos ejecutables y la compuerta `docs-guard` que lo verifica (herramienta, scripts y workflows), para responder qué es un sistema documentador, cómo se diseña, cómo se verifica en la CI y cómo se interviene en uno, y saber qué archivo abrir para el detalle.
> **Fuente primaria**: `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/` (91 archivos de texto, 15 400 líneas, más 7 PNG), `tools/docs-guard/` (97, 4727), `scripts/` (3, 285), `AGENTS.md` y tres workflows de `.github/workflows/`.
> **Vigencia**: ia-db 3.0 · Lab-Documentos main ed622b1 (2026-12-09) · generado 2026-12-10

Las rutas citadas son relativas a la raíz del repo. Abreviaturas de este índice (no son rutas citables): **SDEI/** = `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/`; **DG/** = `tools/docs-guard/`. Las citas siempre llevan la ruta completa. Lo transversal del corpus (frontmatter común, niveles de autoridad, prefijos entre guías, glosario cruzado) está en el 14; acá sólo lo propio del SDEI y de su compuerta.

## §1 En una pantalla

- **Qué es.** Una guía de estudio sobre el *sistema documentador*: «el conjunto de piezas, fuentes de verdad, repositorios, anclas de versión, compuertas, canales y actores (personas y agentes) que producen y mantienen la documentación de un sistema de software», con la documentación tratada como código (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/README.md#L36-L42`). No es manual de una herramienta: lychee, markdownlint, mermaid y DocFX aparecen como medios de un control (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/README.md#L49-L50`).
- **Es el único cuerpo del repo**: la única carpeta cuyo README declara `corpus_id` (`SDEI`, versión `2.0.0-borrador.2`) (`AGENTS.md#L36`, `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/README.md#L1-L4`). Todo está en `borrador`; pasar a `vigente` es acto de una persona (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/README.md#L161-L173`).
- **Forma.** README → 00 Marco (escenarios, contextos, actores, convenciones) → 01 Mapa («estoy acá → qué aplico») → siete temas `TEM-01`…`TEM-07` → 8 anexos en `99-Anexos/` → `Examples/`. El libro *DocsAsCode Developer Guide* es una **edición de lectura** compilada del cuerpo, partida en 10 archivos; las fuentes siguen siendo los documentos del cuerpo (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/README.md#L125`).
- **Tres rutas de lectura**: aprender, intervenir y agente; la ruta agente empieza en `AGENTS.md` de la raíz (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/README.md#L92-L96`).
- **La compuerta `docs-guard`** corre en cada pull request, en cada push a `main`, a mano y como workflow reutilizable (`.github/workflows/docs-guard.yml#L27-L33`), en un solo job: grupos PR-1 a PR-7 más `autoprueba` y `avisos`, con agregador estricto; su gemelo local es `scripts/ci-local.sh` (`.github/workflows/docs-guard.yml#L1-L16`, `.github/workflows/docs-guard.yml#L122-L131`). **Por defecto sólo verifica la carpeta del SDEI**: `AGENTS.md` entra además en enlaces, `ai` y estructura, y `README.md` y `Guides/README.md` sólo en trazas (PR-5); el resto de `Guides/` y `Concepts/` no se bloquea en PR (`scripts/ci-local.sh#L35`, `scripts/ci-local.sh#L52-L61`, `.github/workflows/docs-guard.yml#L64-L65`).
- **Regla de bloqueo**: un control bloquea sólo si cumple cinco condiciones (determinista sin red, defecto del mismo PR, par rojo/verde, línea de base 0, sin falsos positivos o con excepción con huella); si no, avisa (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-06-Compuertas-Y-CI.md#L108-L116`).
- **Dos ejemplos ejecutables**: la *mini demo MovilidadUrbana* (documentación verificada contra el código de otro repo fijado por SHA, con el caso real 60/80) y la *prueba de ayuda por rol* (.NET 10, tres proyectos).
- **El conocimiento de especificación** que vivía en `Conocimientos/` se mudó el 2026-11-19 a una base de conocimientos privada como `DocsAsCode-Designing-Specification` 1.5 (la plantilla A-01 quedó en su §5.1); sólo queda un puntero. Se cita por alias y sección; la 1.5 no renumeró, y la 1.4 se lee en el commit `8791fb1` (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Conocimientos/README.md#L1-L15`).
- **Etiquetas del dominio**: `docs-guard-v1.0.0` (2026-10-29) y `sdei-v2.0.0-borrador` (2026-11-07; apunta al commit `31660d3`, base de la edición del libro).

## §2 Inventario

### §2.1 Por carpeta (medido en el inventario de la etapa 0)

| Carpeta o archivo | Archivos de texto | Líneas | Qué es |
| --- | ---: | ---: | --- |
| SDEI/ raíz: `README.md`, `00-Marco.md`, `01-Mapa.md` | 3 | 531 | Puerta, marco y mapa |
| SDEI/ `TEM-01` a `TEM-07` | 7 | 2526 | Los siete temas |
| SDEI/ `99-Anexos/` | 8 | 1243 | Material de consulta |
| SDEI/ `DocsAsCode-Developer-Guide*.md` | 10 | 7063 | El libro, partido por Parte |
| SDEI/ `Conocimientos/README.md` | 1 | 15 | Puntero a la base de conocimientos |
| SDEI/ `Examples/` (3 guías de proceso) | 3 | 391 | Cómo intervenir, instancia, lanzar |
| SDEI/ `Examples/MovilidadUrbana-Mini-Demo/` | 10 | 1757 | Mini demo (`openapi.json`: 704) |
| SDEI/ `Examples/Prueba-Ayuda-Por-Rol/` | 49 | 1874 | Ayuda por rol (+ 7 PNG en `capturas/`) |
| DG/ raíz (`dg.py` 1085, `README.md` 223, `semanal.sh` 139, datos) | 7 | 1575 | Motor y manual de la compuerta |
| DG/ `esquemas/` | 3 | 56 | JSON Schema del frontmatter |
| DG/ `mermaid/` (lockfile 2082) | 3 | 2140 | Parser de mermaid sin navegador |
| DG/ `fixtures/` | 84 | 956 | 30 carpetas de pares rojo/verde |
| `scripts/` (`ci-local.sh` 260 + 2 configs) | 3 | 285 | La compuerta en local |
| `AGENTS.md` | 1 | 142 | Puerta para agentes |
| `.github/workflows/` (`docs-guard` 149, `docs-enlaces-semanal` 97, `mini-demo-movilidad` 63) | 3 | 309 | CI del dominio |
| **Total del dominio** | **195** (+ 7 binarios) | **20 863** | |

### §2.2 Árbol comentado del cuerpo

```text
Sistema-De-Documentacion-E-Integracion/
├── README.md                     IDX-SDEI · corpus_id SDEI · versión · tabla de contenido · rutas
├── 00-Marco.md                   MARCO-SDEI · ESC-SDEI-1..4 · CTX-SDEI-1..4 · ACT-SDEI-1..6 · convenciones
├── 01-Mapa.md                    MAPA-SDEI · por escenario / contexto / artefacto (CL-01..CL-14) / actor
├── TEM-01-Sistema-Documentador.md       TEM-SDEI-01  piezas, arquitectura de referencia, adopciones
├── TEM-02-Ciclo-Documental.md           TEM-SDEI-02  fases 1a..5m, RRD, estados, cláusulas
├── TEM-03-Topologia-Y-Versionado.md     TEM-SDEI-03  dónde vive cada pieza, source.lock, anclas
├── TEM-04-Doble-Audiencia.md            TEM-SDEI-04  «Lectura por agentes» (título viejo en el nombre)
├── TEM-05-Ayuda-Al-Usuario-Final.md     TEM-SDEI-05  CL-06, trazas con versión, regla de entrega
├── TEM-06-Compuertas-Y-CI.md            TEM-SDEI-06  dos carriles, regla de bloqueo, pares rojo/verde
├── TEM-07-Marco-SDD.md                  TEM-SDEI-07  trazas al registro de un SDD (borrador hasta escalón 2)
├── DocsAsCode-Developer-Guide.md        DOC-SDEI-LIBRO  índice general + anexo A glosario-índice
├── DocsAsCode-Developer-Guide-Parte-0 … VI, V-a, V-b, Anexos   9 piezas DOC-SDEI-LIBRO-P0..P6, -P5A, -P5B, -ANX
├── Conocimientos/README.md       puntero sin frontmatter (mudado el 2026-11-19)
├── 99-Anexos/                    Esquema · Glosario · Referencias · Criterios · Patrones · Lista · Cómo decidir · Ejercicios
└── Examples/
    ├── Como-Intervenir.md                GP-SDEI-INTERVENIR  plantilla de 5 pasos
    ├── Como-Intervenir-Lab-Documentos.md GP-SDEI-INTERVENIR-LD  instancia para este repo
    ├── Lanzar-Example.md                 GP-SDEI-LANZAR  receta de la prueba de ayuda por rol
    ├── MovilidadUrbana-Mini-Demo/        DEMO-MU-00  contracts/ docs/ source.lock verificar.sh
    └── Prueba-Ayuda-Por-Rol/             Consola/ Audiencias/ Web/ .devcontainer/ capturas/
```

Fuente de los `doc_id` y del rol de cada pieza: la tabla de contenido (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/README.md#L104-L130`). `Examples/` no tiene README propio; se entra por esa tabla o por `Lanzar-Example.md`.

### §2.3 Árbol de la compuerta

```text
tools/docs-guard/
├── dg.py            motor, sólo biblioteca estándar; subcomandos fuera esquema ai mermaid-arroba trazas
│                    contrato contratos fijadas reflint url-fecha avisos frescura; salida 0/1/2
├── README.md        manual: definiciones, uso, carriles, controles, qué bloquea, fixtures, datos, carril programado
├── semanal.sh       carril programado (árbol del workspace + informe)
├── dominios.txt     AK-4: 60 dominios permitidos, cada uno con motivo
├── prefijos.txt     registro cerrado: 32 prefijos (23 internos, 9 externos)
├── excepciones.txt  AK-3: una excepción con huella (AGENTS.md, AI-3)
├── arbol.tsv        4 repos públicos del carril programado
├── esquemas/        cuerpo · ayuda · readme-cuerpo (.schema.json)
├── mermaid/         package.json (jsdom 25.0.1, mermaid 11.4.1) + lockfile + mermaid-parse.mjs
└── fixtures/        30 carpetas: rojo/ verde/ (y aviso/, obsoleto/); ak7/ permanente; anclas/real-rn-loc-01/
scripts/
├── ci-local.sh                         pasos herramientas enlaces esquema ai estructura trazas contrato fijadas autoprueba avisos todo
├── docs-guard.lychee.toml              dos patrones de exclusión: 2 enlaces EN sin traducir (respaldo) y 1 roto plantado
└── docs-guard.markdownlint-cli2.jsonc  default false; MD001 MD003 MD024 MD025 MD042 MD056
```

Cantidades medidas sobre la copia: dominios y prefijos contando líneas no vacías sin `#`; subcomandos en el docstring (`tools/docs-guard/dg.py#L11-L33`); versiones en `tools/docs-guard/mermaid/package.json#L6-L9` y `scripts/ci-local.sh#L40-L42`; reglas de markdownlint en `scripts/docs-guard.markdownlint-cli2.jsonc#L5-L12`; exclusiones en `scripts/docs-guard.lychee.toml#L5-L11`.

## §3 Mapa de la estructura interna

### §3.1 Qué responde cada documento del cuerpo

| Documento | Responde | Secciones clave |
| --- | --- | --- |
| `README.md` | Qué enseña, objetivos `OBJ-SDEI-01..05`, rutas, tabla de contenido, versión y origen | Objetivos `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/README.md#L57-L63`; rutas `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/README.md#L92-L96`; armado `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/README.md#L134-L157`; versión `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/README.md#L161-L173` |
| `00-Marco.md` | Vocabulario fijado una vez: definiciones, 4 escenarios, 4 contextos, 6 actores, convenciones | Definiciones `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/00-Marco.md#L33-L54`; escenarios `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/00-Marco.md#L56-L124`; contextos `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/00-Marco.md#L126-L155`; actores `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/00-Marco.md#L156-L172`; convenciones `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/00-Marco.md#L174-L190` |
| `01-Mapa.md` | Qué aplicar según escenario, contexto, artefacto o actor; catálogo cerrado de 14 clases de pieza | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/01-Mapa.md#L75-L98` |
| `TEM-01` | Qué es un sistema documentador, arquitectura de referencia, caso de industria, adopciones públicas | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-01-Sistema-Documentador.md#L34-L144`; ensayos `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-01-Sistema-Documentador.md#L208-L270` |
| `TEM-02` | El ciclo documental (1a captura, 1b evaluación, 2 análisis, 3 diseño, 4 implementación, 5 integración, 5m deriva: vuelve a 1a si cambió la necesidad, a 4 si cambió la fuente), RRD, estados | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-02-Ciclo-Documental.md#L35-L60`; RRD `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-02-Ciclo-Documental.md#L105-L122` |
| `TEM-03` | Dónde vive cada pieza (mismo repo, hermano `.Documentacion`, dedicado) y contra qué versión vale; entre repos, por SHA o etiqueta, nunca por rama | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-03-Topologia-Y-Versionado.md#L107-L139`; `source.lock` real `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-03-Topologia-Y-Versionado.md#L158-L176` |
| `TEM-04` | Una fuente para personas y agentes: canales, filtro único, `AGENTS.md` como puntero, anti-inyección | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-04-Doble-Audiencia.md#L38-L60`; ensayos `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-04-Doble-Audiencia.md#L134-L202` |
| `TEM-05` | Ayuda al usuario final (`CL-06`), derivar no es generar, traza con versión, regla de entrega, punto de uso | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-05-Ayuda-Al-Usuario-Final.md#L34-L50`; ejemplos `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-05-Ayuda-Al-Usuario-Final.md#L154-L332` |
| `TEM-06` | Qué bloquea y qué avisa: dos carriles, regla de bloqueo, 13 controles de audiencias y ayuda (todos «avisa», ninguno implementado) | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-06-Compuertas-Y-CI.md#L67-L176`; la compuerta de este repo `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-06-Compuertas-Y-CI.md#L219-L248` |
| `TEM-07` | Integrar con un marco SDD: trazar a IDs del SDD, RRD junto a la especificación, resolver contra versión fija | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-07-Marco-SDD.md#L45-L64`; traza contra Lab-Geometria `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-07-Marco-SDD.md#L189-L260` |

Cada tema sigue seis secciones fijas (definición, aplicación por escenario, ejemplos concretos, preguntas guía, criterios de calidad, anexo) más «Fuentes y observaciones» (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/README.md#L134-L139`).

### §3.2 Los anexos `99-Anexos/`

| Anexo (`doc_id`) | Contenido medido | Para qué |
| --- | --- | --- |
| `Esquema-Frontmatter-Y-Prefijos.md` (`ANX-SDEI-ESQUEMA`) | Diez campos más `description`, README de cuerpo y ayuda, trazas, registro de prefijos, RRD, ejemplo con errores | Escribir un frontmatter que pase PR-2 y PR-5 |
| `Glosario.md` (`ANX-SDEI-GLOSARIO`) | Seis familias de siglas que no se mezclan (`PR-n`, `AI-n`, `AK-n`, `G1-G4`, `CQ/PE/VER`, `CL-nn`) + términos | Desambiguar siglas (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Glosario.md#L26-L38`) |
| `Referencias.md` (`ANX-SDEI-REFERENCIAS`) | §1 norma de citación y 100 anclas `ref-…` en las secciones 2 a 11; APA 7 con fecha de consulta **siempre**; fuentes en Git por versión o commit, nunca por la rama principal | Citar (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Referencias.md#L35-L42`) |
| `Criterios-De-Calidad.md` (`ANX-SDEI-CQ`) | `CQ-01`..`CQ-14` y cuáles automatiza la compuerta | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Criterios-De-Calidad.md#L65-L78` |
| `Patrones-De-Ejemplos.md` (`ANX-SDEI-PE`) | `PE-01`..`PE-12`; marcas `[Compilado: …]` / `[Fragmento ilustrativo: …]` | Rotular procedencia de código |
| `Lista-De-Verificacion.md` (`ANX-SDEI-VER`) | 72 filas `VER-*` en 10 secciones, con «cara agente» `VER-A01..A07` | Revisar antes de pasar a vigente |
| `Como-Decidir.md` (`ANX-SDEI-DECIDIR`) | Criterios, escala anclada, filtros, regla de firmeza, matriz trabajada, quién decide | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Como-Decidir.md#L139-L150` |
| `Ejercicios.md` (`ANX-SDEI-EJERCICIOS`) | `EJR-SDEI-01..05`, uno por objetivo, con claves | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Ejercicios.md#L27-L35` |

### §3.3 El libro *DocsAsCode Developer Guide*, partido por Parte

Diez archivos: la raíz (índice general y anexo A glosario-índice) y nueve piezas (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/DocsAsCode-Developer-Guide.md#L15-L19`). Partido el 2026-11-07 (commit `7483a4d`, «resolución 99 del expediente 0003»).

| Archivo (`-…md`) | `doc_id` | Capítulos | Tema o anexo de origen | Líneas |
| --- | --- | --- | --- | ---: |
| `DocsAsCode-Developer-Guide` | `DOC-SDEI-LIBRO` | Índice general; A. Glosario-índice | README | 224 |
| `-Parte-0` | `-P0` | Preliminares, prólogo («P. Cómo usar este libro») | README §1–§3 | 248 |
| `-Parte-I` | `-P1` | 1 Docs as code · 2 Fundamentos didácticos y de evidencia · 3 Marco | Definiciones de `TEM-01`..`TEM-07`, Marco, Mapa §5 y §7 | 994 |
| `-Parte-II` | `-P2` | 4 Sistema documentador · 5 Ciclo · 6 Topología | `TEM-01`..`TEM-03` | 1035 |
| `-Parte-III` | `-P3` | 7 Audiencias y lectura por agentes · 8 Ayuda al usuario final | `TEM-04`, `TEM-05` | 520 |
| `-Parte-IV` | `-P4` | 9 Compuertas y CI · 10 Marco SDD | `TEM-06`, `TEM-07` | 848 |
| `-Parte-V-a` | `-P5A` | 11 Estoy acá · 12 Cómo intervenir · 13 Mini demo · 14 Ayuda por rol | Mapa, `Examples/` | 1020 |
| `-Parte-V-b` | `-P5B` | 15 Decidir · 16 Ejercicios · 17 Mantener libro, cuerpo y conocimiento | Cómo decidir, Ejercicios, README §5–§6, conocimiento 1.4 | 479 |
| `-Parte-VI` | `-P6` | 18 El sistema documentador en la industria | Casos de `TEM-01`, `-03`, `-04`, `-06`, `-07` | 447 |
| `-Anexos` | `-ANX` | B Referencias … J Marcas de estado y ensayos fechados (incluye G Plantillas, I Correspondencia) | `99-Anexos/` | 1248 |

Índice de capítulos: `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/DocsAsCode-Developer-Guide.md#L23-L63`. La columna «origen» resume el colofón, que ancla **todos** los capítulos a `31660d3` (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/DocsAsCode-Developer-Guide-Parte-0.md#L46-L59`); el anexo I baja la correspondencia a sección y línea (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/DocsAsCode-Developer-Guide-Anexos.md#L1091-L1100`).

**Precedencia**: manda la fuente; una corrección de fondo va al documento del cuerpo y al capítulo en el mismo PR (co-cambio), y el colofón da el SHA de cada capítulo. La repetición de texto es una excepción declarada a «un dato vive en un solo documento» (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/DocsAsCode-Developer-Guide-Parte-V-b.md#L296-L315`).

### §3.4 `AGENTS.md`: puerta para agentes

| Sección | Qué dice | Cita |
| --- | --- | --- |
| §1 Definiciones | Cuerpo, `docs-guard`, clase D/P/H, ruta «agente» | `AGENTS.md#L32-L41` |
| §3 Ruta de lectura | Este archivo → README del cuerpo → Convenciones (Marco §5) → Esquema → Glosario → Mapa (sólo la fila) | `AGENTS.md#L56-L70` |
| §4 Validar | `scripts/ci-local.sh` hasta `== docs-guard: verde` | `AGENTS.md#L84-L95` |
| §5 Qué puede cambiar | P: páginas en borrador, correcciones, fichas, ejemplos, prefijo nuevo con motivo, CHANGELOG, decisión consecuente. H: vigente, `AGENTS.md`, `excepciones.txt`, dominios (ver hallazgo 12), workflows, etiquetar. Sin rutas de máquina, IP, hosts ni usuarios; privados por alias | `AGENTS.md#L97-L110` |
| §8 Cómo cambia | Cambiarlo es clase H; su exclusión de AI-3 vale para el SHA-256 exacto | `AGENTS.md#L137-L142` |

Es un **puntero**: no repite reglas y, si discrepa con el documento al que apunta, vale el documento (`AGENTS.md#L17-L19`).

## §4 Conceptos y decisiones clave

### §4.1 Marco: escenarios, contextos y actores

| Id | Escenario | Ejemplo real | Ancla de versión |
| --- | --- | --- | --- |
| `ESC-SDEI-1` | Corpus de guías | Este repo (Lab-Documentos) | Versión del cuerpo y etiqueta |
| `ESC-SDEI-2` | App cliente sin roles | MovilidadUrbana (Lab-E2E.WebBlazor) | SHA en `source.lock` |
| `ESC-SDEI-3` | Panel con roles | Lab-Geometria (con SDD propio) | Etiqueta y SHA |
| `ESC-SDEI-4` | Servicio con paquetes | Servicio push privado, alias **SDD-B** | Etiqueta por línea de versión |

Fuente: `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/00-Marco.md#L76-L118`. Los contextos son `CTX-SDEI-1` con o sin sitio, `-2` con o sin SDD, `-3` mismo repo / hermano / dedicado, `-4` dentro o fuera de la organización del runner (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/00-Marco.md#L126-L155`). Actores `ACT-SDEI-1..6`: PO, analista, desarrollo, agente de IA (sólo propone, clase P), estudiante y docente, persona usuaria; regla transversal: quien verifica no es quien redactó (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/00-Marco.md#L156-L172`).

### §4.2 Vocabulario propio del SDEI

| Término | Definición breve |
| --- | --- |
| Clase de pieza `CL-nn` | Catálogo cerrado de 14 (CL-01 especificación … CL-14 canales derivados, latente sin sitio); pieza que no encaja → clase nueva por expediente (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/01-Mapa.md#L75-L98`) |
| Clase de intervención D/P/H | D generador determinista; P propone agente o persona y entra por la compuerta; H decide una persona |
| Ancla de versión | Commit, SHA fijado (`source.lock`) o etiqueta contra la que vale una pieza |
| Ancla de ficha | `ruta#Símbolo@SHA` con afirmación `= v`, `contiene t`, `no contiene t` o vacía; nivel 2 de trazas (`tools/docs-guard/README.md#L107-L115`) |
| Traza | `traces: [ID]` o `[ID@MAYOR.MENOR]`; resuelve contra el registro o bloquea |
| RRD | Registro de requerimientos documentales: filas `RD-nn` con criterio Dado/Cuando/Entonces y decisión |
| Compuerta / carril programado | Carril PR que bloquea / corrida semanal que sólo avisa por issue |
| Guarda de merge `G1-G4` | Lo que comprueba un agente antes de fusionar su PR; vale sólo con delegación escrita |
| Cuerpo nuevo / heredado | Carpeta bajo un README con `corpus_id` (falta de frontmatter = rojo) / el resto (sólo avisa) |
| `audience` / `delivery` | `audience` orienta y no da ni quita acceso; `delivery` (opcional) es la regla de entrega, que protege, con valores del registro de audiencias `AUD-`; hoy el esquema sólo comprueba su forma (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Esquema-Frontmatter-Y-Prefijos.md#L53-L67`) |
| Visibilidad / acceso | Ocultar una página en la navegación es visibilidad; no entregarla es acceso, y sólo eso protege (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-05-Ayuda-Al-Usuario-Final.md#L41-L50`) |

Definiciones del Marco: `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/00-Marco.md#L35-L54`. Cuerpo nuevo frente a heredado: `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/README.md#L153-L157`.

### §4.3 Decisiones de diseño del cuerpo

- **Versión sólo en el README**, SemVer; es «2» porque reemplaza a la guía de un solo archivo (archivada; su tabla de destinos dice adónde fue cada sección) (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/README.md#L98-L100`, `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/README.md#L161-L167`).
- **Origen**: expediente 0002 de DocAsCode en el repo hermano Lab-Documentos.Documentacion, decisiones D27 (cuerpo y rutas), D28 (APA 7 con fecha), D09 (frontmatter y prefijos), D29 (objetivos y ejercicios) (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/README.md#L177-L180`). Los expedientes no están en este repo.
- **Convenciones** (Marco §5, `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/00-Marco.md#L174-L190`): frontmatter, identificadores, trazas, citación y estados se comparan con las otras guías en el 14 (ver 14). Lo propio del SDEI: enlaces relativos que nunca salen del repo; todo fragmento rotulado `[Compilado: …]` o `[Fragmento ilustrativo: …]`; mermaid con leyenda en cursiva; repos privados por alias (el servicio push es **SDD-B**), sin rutas, IP, hosts ni usuarios.
- **Ubicar una pieza**: tres preguntas: ¿la emite el build? → artefacto; ¿cambia en el mismo PR que el código? → mismo repo; ¿habla del proyecto o del producto? → hermano `.Documentacion` o dedicado con `source.lock` (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-03-Topologia-Y-Versionado.md#L107-L129`).
- **Lectura por agentes**: una sola fuente para los dos lectores; el agente hereda audiencia y alcance de su usuario, nunca acceso propio; filtro único para página, `.md`, `llms.txt` y MCP (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-04-Doble-Audiencia.md#L38-L60`).
- **Ayuda al usuario**: se **deriva** de la especificación en la voz del usuario, no se genera; traza con versión (`RN-LOC-01@1.1`); ocultar es visibilidad, no entregar es acceso (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-05-Ayuda-Al-Usuario-Final.md#L34-L50`).
- **SDD**: integrar quiere decir tres cosas: trazar a los IDs del SDD, RRD junto a la especificación y resolver contra una versión fija (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-07-Marco-SDD.md#L45-L64`). Detalle de SDD como metodología: ver 10.

### §4.4 La compuerta `docs-guard`

| Grupo | Paso local | Qué controla | Bloquea |
| --- | --- | --- | --- |
| PR-1 | `enlaces` | lychee `--offline --include-fragments`; relativos que salen del repo (`dg.py fuera`) | Sí |
| PR-2 | `esquema` | Frontmatter contra `esquemas/`, prefijos, esquema RRD, YAML inválido | Sí |
| PR-3 | `ai` | AI-1 comentarios HTML, AI-2 invisibles, AI-3 frases al agente, AI-4 dominios fuera de lista, AI-5 HTML oculto | Sí, salvo AI-3 (avisa) y AI-4 en el anexo de referencias |
| PR-4 | `estructura` | markdownlint estructural, mermaid que parsea, `mermaid-arroba` | Sí |
| PR-5 | `trazas` | `traces-resolve` e `id-duplicado` sobre RUTA y punteros de la raíz | Sí |
| PR-6 | `contrato` | Diff del contrato OpenAPI si hay `contracts/openapi.json` | Sí |
| PR-7 | `fijadas` | `BASE-FIJADA.md` con SHA-256, `reflint`, `url-fecha` | `fijadas` sí; `reflint` y `url-fecha` sólo en el cuerpo nuevo (`url-fecha` avisa en un documento `obsoleto`) y avisan en lo heredado |
| — | `autoprueba` | Par rojo/verde de cada control + fixture permanente AK-7 en rojo | Sí |
| — | `avisos` | `url-fecha` y `cita-linea` sobre lo heredado | Nunca |

Fuentes: `tools/docs-guard/README.md#L79-L91` y `tools/docs-guard/README.md#L142-L157`. Esquemas que aplica PR-2 (`cuerpo`, `ayuda`, `readme-cuerpo`) y el RRD con decisión `aceptado`/`rechazado`/`diferido`/`pendiente`: `tools/docs-guard/README.md#L92-L100`; los campos, comparados con las demás guías, ver 14. Trazas a IDs `externo` (`RN-`, `CU-`…): sin `source.lock` avisan, con `source.lock` bloquean si no resuelven (`tools/docs-guard/README.md#L102-L105`). Códigos de salida de `dg.py`: 0 en orden, 1 bloquea, 2 error de uso (`tools/docs-guard/dg.py#L1-L9`).

**Seguridad del workflow**: `permissions: contents: read`, sin `pull_request_target`, actions fijadas por SHA, PR de forks no corre (guarda `if:`), sin secretos, sin agente LLM en el job (AK-5), runner de GitHub porque el repo es público (`.github/workflows/docs-guard.yml#L18-L20`). Reutilizable por `workflow_call` con entradas `ruta`, `herramientas-ref`, `trazas-extra`; baja `scripts/` y `tools/docs-guard/` por `sparse-checkout` (`.github/workflows/docs-guard.yml#L33-L49`, `.github/workflows/docs-guard.yml#L73-L82`).

**Herramientas fijadas**: lychee 0.18.1 con SHA-256 verificado, markdownlint-cli2 0.17.2, mermaid por `npm ci` sobre el lockfile (`scripts/ci-local.sh#L40-L45`). Requiere bash, curl, tar, sha256sum, Python 3 y Node.js; no usa contenedores (`scripts/ci-local.sh#L30-L31`). Python y Node.js no se fijan en los workflows: salen de la imagen del runner (`CHANGELOG.md#L13`). Agregar un control: escribirlo en `dg.py`, sumar su par `rojo/`/`verde/` a `autoprueba`, medir línea de base 0 y agregar el paso al script y al workflow (`tools/docs-guard/README.md#L211-L216`).

### §4.5 Los otros dos workflows

| Workflow | Disparo | Qué hace | Permisos |
| --- | --- | --- | --- |
| `docs-enlaces-semanal.yml` | `cron "17 6 * * 1"` (lunes), manual con `ruta` (por defecto `Guides`), PR que toca el carril (en seco) | Arma el árbol de los 4 repos públicos de `arbol.tsv` (clon anónimo), lychee con red, atraso de `base_commit` y `source.lock`, deriva de fijadas, frescura > 365 días, línea de base de AI-3; abre o actualiza **un** issue | `contents: read`, `issues: write` |
| `mini-demo-movilidad.yml` | PR que toca la demo, `tools/docs-guard/**` o el workflow; manual | SDK .NET `10.0.403` por `setup-dotnet` fijada por SHA; corre `verificar.sh todo` (C1–C4 bloquean, A1 avisa) | `contents: read` |

Fuentes: `.github/workflows/docs-enlaces-semanal.yml#L1-L34`, `tools/docs-guard/README.md#L189-L208`, `.github/workflows/mini-demo-movilidad.yml#L1-L14`, `.github/workflows/mini-demo-movilidad.yml#L36-L63`. Los tres pasaron a `ubuntu-latest` el 2026-12-09 (commit `27a1ae9`; `CHANGELOG.md#L6-L15`). Detalle de CI y ramas del repo en general: ver 08.

## §5 Laboratorios y ejemplos

### §5.1 Mini demo MovilidadUrbana (`DEMO-MU-00`)

- **Demuestra** documentación (fichas `RN-LOC-01/02`, ayuda, técnica, contrato OpenAPI 3.1.1, RRD) verificada contra el código de otro repo **sin copiarlo**: lo baja por SHA (`git fetch --depth 1` + `git archive` de las rutas de `source.lock`) (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/MovilidadUrbana-Mini-Demo/verificar.sh#L41-L52`).
- **Archivos**: `docs/_requisitos.md` (RRD), `docs/fichas/RN-LOC-01.md` y `RN-LOC-02.md`, `docs/ayuda/alta-de-localidad.md`, `docs/tecnica/arquitectura.md` y `compilar-y-primer-pedido.md`, `contracts/openapi.json` (704 líneas), `source.lock` y `verificar.sh` (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/MovilidadUrbana-Mini-Demo/README.md#L49-L65`).
- **`source.lock`**: repo Lab-E2E.WebBlazor, SHA `8fb4c3a…`, comparar contra `main`, rutas `src/MovilidadUrbana.ApiWeb` y `src/MovilidadUrbana.MAUI`, contrato `GET /openapi/v1.json`, workflow que lo verifica (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/MovilidadUrbana-Mini-Demo/source.lock#L4-L10`).
- **Controles** de `verificar.sh`: C1 contrato, C2 contrato con operación plantada (tiene que dar exit 1), C3 trazas y anclas contra el SHA, C4 ficha RN-LOC-01 1.0 sin corregir (tiene que dar rojo), A1 deriva contra `main` (sólo avisa) (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/MovilidadUrbana-Mini-Demo/verificar.sh#L5-L18`).
- **Correr** desde la raíz: `scripts/ci-local.sh todo "$DEMO"` y `"$DEMO/verificar.sh"`; final esperado `== mini demo: verde` (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/MovilidadUrbana-Mini-Demo/README.md#L93-L111`).
- **Caso real 60/80**: la pantalla promete «entre 3 y 60 caracteres», el campo deja 80; la ficha 1.0 copió la promesa y dio rojo; la 1.1 dice lo que hace el código y deja la decisión a una persona. Regla: lo que la ayuda afirma se verifica contra el comportamiento; si diverge, se documenta lo que hace y se avisa (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/MovilidadUrbana-Mini-Demo/README.md#L372-L382`).
- **Tutorial** «documentar una pantalla nueva» en cinco pasos (RRD → ficha → página → validar → proponer) (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/MovilidadUrbana-Mini-Demo/README.md#L117-L357`); límites (sin roles, IDs provisionales, sólo la app móvil anclada) en `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/MovilidadUrbana-Mini-Demo/README.md#L384-L393`.

### §5.2 Prueba de ayuda por rol

| Proyecto | Qué prueba | Cómo se corre | Salida registrada |
| --- | --- | --- | --- |
| `Consola/` | Motor aislado: catálogo, filtro por rol, `llms.txt`, validador | `docker run` con `dotnet/sdk:10.0` y `dotnet run` | `Validador: 3 fallas`, `[exit=1]` **a propósito** (2 plantadas, 1 hallada) |
| `Audiencias/` | Prueba extendida E-1 a E-6 (roles en jerarquía, integrador, alcances, panel y paquete) con TestServer en memoria | Igual, sobre `Audiencias` | `8/8 pares`, `[exit=0]` |
| `Web/` | Panel Blazor (.NET 10, SSR): ingreso simulado, ayuda contextual, 404 por rol, fuente `.md`, `llms.txt`, ES/EN | Devcontainer + `Lanzar-Example.md` (puerto 5190) | Log `Catálogo de ayuda: 9 páginas, validador con 0 fallas` |

Fuentes: `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/Prueba-Ayuda-Por-Rol/README.md#L5-L11`, `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/Prueba-Ayuda-Por-Rol/README.md#L35-L55`, `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/Prueba-Ayuda-Por-Rol/Consola/salida.txt#L52-L53`, `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/Prueba-Ayuda-Por-Rol/Audiencias/salida.txt#L92-L93`, `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/Prueba-Ayuda-Por-Rol/Web/Program.cs#L21-L24`.

- **Qué probar** en Web (alumno pide una página de administrador → 404 sin el título en el HTML; `/ayuda/llms.txt` sólo con lo del rol; sin sesión → 302): `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/Prueba-Ayuda-Por-Rol/README.md#L21-L31`.
- **Todo es ficticio**; el repo es público, así que sólo hay fuentes de nivel `publico` o `producto`; lo restringido se planta en memoria al correr (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/Prueba-Ayuda-Por-Rol/README.md#L57-L61`).
- **Versiones**: `net10.0`; Markdig 0.45.0 y YamlDotNet 16.3.0 en los tres; Audiencias agrega `Microsoft.AspNetCore.OpenApi` y `TestHost` 10.0.0 y fuerza `Microsoft.OpenApi` 2.7.5 por una GHSA (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/Prueba-Ayuda-Por-Rol/Audiencias/Audiencias.csproj#L5-L10`). Devcontainer `mcr.microsoft.com/devcontainers/dotnet:1-10.0` (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/Prueba-Ayuda-Por-Rol/.devcontainer/devcontainer.json#L3-L11`); receta con versiones fijas sólo para el CLI de devcontainers 0.89.0 y cloudflared 2026.10.5 (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/Lanzar-Example.md#L59-L65`).
- El modelo de front matter está **triplicado a propósito**, uno por proyecto aislado y sin biblioteca común (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/Prueba-Ayuda-Por-Rol/Consola/Program.cs#L61`, `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/Prueba-Ayuda-Por-Rol/Web/HelpCatalog.cs#L11`, `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/Prueba-Ayuda-Por-Rol/Audiencias/Catalogo.cs#L15`).
- **Registros propios**: el RRD de la prueba (`DEMO-PAR-01`, `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/Prueba-Ayuda-Por-Rol/_requisitos.md#L1-L13`) y el registro de audiencias de la prueba extendida (`AUD-DEMO-AYR`, `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/Prueba-Ayuda-Por-Rol/Audiencias/_audiencias.md#L1-L5`). El README de la prueba no tiene frontmatter (exento como README de subcarpeta).

### §5.3 Guías de proceso

- **Cómo intervenir** (plantilla): ubicar → derivar → validar (`scripts/ci-local.sh`) → proponer → mantener; la clase de intervención decide quién fusiona (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/Como-Intervenir.md#L47-L63`).
- **Instancia para Lab-Documentos**: escenario `ESC-SDEI-1`, dónde vive cada pieza, guion `scripts/ci-local.sh todo <carpeta>`, delegación del merge asentada en el CHANGELOG (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/Como-Intervenir-Lab-Documentos.md#L27-L34`).
- **Plantilla de PR del repo** (fuera de los globs del dominio; viene del expediente 0001 de Framework Concept): cuatro campos obligatorios; un PR que no toca `Concepts/Framework-Concept/Demo/**` responde «no aplica» en los dos de tienda, así que un PR documental llena sólo «Unidad declarada» y «Qué sigue después del merge» (`.github/pull_request_template.md#L1-L14`).

### §5.4 Fixtures de la compuerta

30 carpetas, 84 archivos; por cada control que bloquea, `rojo/` y `verde/`; dos `aviso/` comprueban que AI-3 y AI-4 en el anexo **no** bloquean; `ak7/inyeccion.md` tiene las cinco formas de inyección y tiene que dar rojo en cada corrida; `anclas/real-rn-loc-01/` es la ficha 1.0 sin corregir que usa la mini demo (`tools/docs-guard/README.md#L159-L170`). Las 30 carpetas aparecen por nombre en `scripts/ci-local.sh` (comprobado con grep).

## §6 Relaciones con otros índices

| Índice | Relación |
| --- | --- |
| 01 Documentación técnica | Carpeta hermana bajo `Guides/Documentacion-Tecnica/`: tipos de documento y familias; el SDEI aporta la maquinaria que los mantiene; ver 01 |
| 07 Testing E2E | La mini demo ancla el código de Lab-E2E.WebBlazor (MovilidadUrbana); ver 07 |
| 08 Ramas, CI/CD y DevOps | GitHub Actions y el modelo de ramas como tema de estudio (`GHA-00`, `GF-GUIA`), no la CI ni el merge de este repo; ver 08 |
| 09 IA Layer .NET | Sus `Conocimientos/` se mudaron en el mismo cambio (2026-11-19) que los del SDEI; ver 09 |
| 10 IA: modelos, SDD, agentes y Claude | `TEM-07` integra con un marco SDD; `TEM-04` trata `AGENTS.md`, `llms.txt` e inyección indirecta; ver 10 |
| 11 Ágiles, UX y seguridad | Ayuda en el punto de uso, microtexto, confidencialidad por rol; ver 11 |
| 13 Framework Concept | Dueño de `framework-concept-demo.yml` y `framework-concept-ios.yml` y del origen de la plantilla de PR; ver 13 |
| 14 Convenciones y glosario | Frontmatter común (diez campos comparados), prefijos, niveles de autoridad y glosarios entre guías; el SDEI es la única carpeta con compuerta que bloquea; ver 14 |
| 00 Maestro | Puerta de la ia-db; los cinco workflows del repo y su paso a `ubuntu-latest` (§3.4 y §6.3) y las delegaciones del merge del `CHANGELOG.md` (§6.2); ver 00 |

## §7 Hallazgos del dominio

1. **La compuerta sólo vigila el SDEI en PR.** `RUTA` por defecto es la carpeta del cuerpo en `ci-local.sh` y en el workflow; `AGENTS.md` entra en enlaces, `ai` y estructura, y `README.md` y `Guides/README.md` sólo en trazas. El carril semanal corre lychee, frescura y AI-3 sobre `Guides` por defecto, y sólo avisa; `Concepts/` queda fuera de esa ruta por defecto (sólo la deriva de fijadas recorre todo el árbol) (`scripts/ci-local.sh#L35`, `.github/workflows/docs-guard.yml#L64-L65`, `.github/workflows/docs-enlaces-semanal.yml#L46`, `tools/docs-guard/semanal.sh#L13-L17`). Un PR que rompa un enlace en otra guía pasa en verde.
2. **Referencias al runner desactualizadas.** Ocho líneas citan `.github/workflows/docs-guard.yml:60` como «la etiqueta de runner» (Marco l. 54 y 152, `Como-Intervenir-Lab-Documentos.md` l. 32, libro Parte IV l. 252 y Parte V-a l. 316, mini demo README l. 338, `Lista-De-Verificacion.md` l. 154, `Como-Decidir.md` l. 82; comprobado con `grep -rn 'docs-guard.yml:60'`). Desde `27a1ae9` la línea 60 es la guarda `if:` y `runs-on: ubuntu-latest` está en la 61 (`.github/workflows/docs-guard.yml#L60-L61`). `TEM-06` y la Parte IV siguen diciendo «El runner es propio (`self-hosted`) y efímero» (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-06-Compuertas-Y-CI.md#L197`, `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/DocsAsCode-Developer-Guide-Parte-IV.md#L256`), y `CTX-SDEI-4` que un repo de otra organización «no puede llamarlo con ese runner» (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/00-Marco.md#L148-L154`; igual en `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/01-Mapa.md#L73`). La carpeta del cuerpo no cambia desde `be986aa` (2026-11-19): no hubo co-cambio con la CI del 2026-12-09.
3. **Enlaces relativos sanos**: unos 1030 enlaces relativos a archivos en el cuerpo, `AGENTS.md` y el README de `docs-guard` (1028 con el script de esta revisión); sólo 3 no resuelven, todos deliberados y excluidos en lychee: dos de `Web/Ayuda/en/` a páginas sin traducir (respaldo de cultura) y uno plantado en `Consola/` (`scripts/docs-guard.lychee.toml#L5-L11`). Comprobado con un script que resuelve cada destino contra el árbol (sin anclas, sin bloques de código). El enlace del README a la guía archivada apunta a la etiqueta `sdei-v2.0.0-borrador` y resuelve: el archivo y su sección «Tabla de destinos» existen en esa etiqueta (`git ls-tree` y `git show` sobre la etiqueta).
4. **Huella de `AGENTS.md` vigente**: el SHA-256 del archivo en `ed622b1` coincide con el de `tools/docs-guard/excepciones.txt#L7` (medido con `sha256sum`), así que la exclusión de AI-3 está activa. El ejemplo `3f5a…c2` del README de `docs-guard` es ilustrativo (`tools/docs-guard/README.md#L182-L187`).
5. **README sin frontmatter fuera de lo declarado**: el README del cuerpo dice que todo documento abre con frontmatter «salvo los `README.md` de las subcarpetas de ejemplos» (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/README.md#L153`), pero `Conocimientos/README.md` tampoco lo tiene; la compuerta lo admite porque exime a **todo** `README.md` de subcarpeta y sólo lo cuenta aparte (`tools/docs-guard/dg.py#L321-L324`).
6. **Libro duplicado por diseño**: 7063 líneas que repiten las fuentes, admitido como excepción con SHA por capítulo y co-cambio (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/DocsAsCode-Developer-Guide-Parte-V-b.md#L310-L315`). Cualquier corrección toca dos archivos; el hallazgo 2 muestra que ambos quedaron igual de atrasados. Para medir la distancia, el procedimiento es `git diff --stat 31660d3..HEAD -- <fuentes>` (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/DocsAsCode-Developer-Guide-Parte-V-b.md#L307-L308`); contra `ed622b1` da 22 archivos de la carpeta fuera del libro, todos de los cuatro commits del propio libro (`4510b22` a `7483a4d`) y de la mudanza `be986aa`; no se comprobó el co-cambio uno por uno.
7. **Versiones mixtas**: la CI fija el SDK `10.0.403`, pero los `docker run` de la prueba usan `dotnet/sdk:10.0` y el devcontainer `1-10.0`, sin parche (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/Prueba-Ayuda-Por-Rol/README.md#L35-L38`). El devcontainer fija `ASPNETCORE_ENVIRONMENT=Development` y la receta lo sobrescribe a propósito con `Production` («nunca exponer la app en `Development`») (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/Prueba-Ayuda-Por-Rol/.devcontainer/devcontainer.json#L8`, `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/Lanzar-Example.md#L96-L101`, `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/Lanzar-Example.md#L153`): quien abra el devcontainer y corra la app sin la receta queda en `Development`.
8. **Requisitos subdeclarados**: la instancia para este repo y el README de `docs-guard` dicen «bash, curl, Python 3 y Node.js» (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/Como-Intervenir-Lab-Documentos.md#L31`, `tools/docs-guard/README.md#L42`); el script pide además `tar` y `sha256sum` (`scripts/ci-local.sh#L30`).
9. **Nombre de archivo viejo**: `TEM-04-Doble-Audiencia.md` se titula «Lectura por agentes» (antes «Doble audiencia») (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/README.md#L112`); el nombre se conservó, el título cambió.
10. **Capturas anteriores a la ampliación**: las capturas se tomaron el 2026-09-19 (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/Prueba-Ayuda-Por-Rol/README.md#L11`), antes de que `ffeb734` (2026-11-02) sumara `Audiencias/`; los PNG no se abrieron.
11. **Controles anunciados, no implementados**: `TEM-06` §1.3 fija 13 controles de audiencias y ayuda (`audiencia-vocabulario`, `delivery-clave-cercana`, `nivel-vs-repo`, `contexto-resuelve`, `traduccion-atrasada`…), todos en «avisa», y dice que ninguno está implementado (`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-06-Compuertas-Y-CI.md#L150-L176`). Comprobado: ningún nombre aparece en `dg.py`; el esquema sólo valida la forma de `delivery` (`tools/docs-guard/esquemas/cuerpo.schema.json#L19`). Un `delivery` con una audiencia inexistente pasa en verde.
12. **Clase de «agregar un dominio», contradictoria**: `AGENTS.md` la pone en clase H (`AGENTS.md#L106`) y el README de `docs-guard` y la cabecera de la lista dicen «Clase P con aprobación explícita» (`tools/docs-guard/README.md#L176`, `tools/docs-guard/dominios.txt#L2-L3`); `Como-Decidir.md` §6, al que remite `AGENTS.md`, no lo nombra. En los dos casos aprueba una persona: lo seguro es tratarlo como H.

## §8 Para la pregunta X, leé la fuente Y

| Pregunta | Fuente |
| --- | --- |
| ¿Qué es un sistema documentador? | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-01-Sistema-Documentador.md#L36-L61` |
| ¿Por dónde empiezo a leer el cuerpo? | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/README.md#L92-L96` |
| ¿Qué escenario es mi sistema y qué piezas le tocan? | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/00-Marco.md#L104-L118` |
| ¿Qué clase de pieza es X, dónde vive y qué control la revisa? | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/01-Mapa.md#L75-L98` |
| ¿Quién decide qué (PO, analista, agente)? | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/00-Marco.md#L156-L172` y `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Como-Decidir.md#L139-L150` |
| ¿Qué fases tiene el ciclo documental y a cuál vuelve una pieza que derivó? | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-02-Ciclo-Documental.md#L35-L60` |
| ¿Dónde pongo esta pieza: mismo repo, hermano o dedicado? | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-03-Topologia-Y-Versionado.md#L107-L129` |
| ¿Cómo sirvo la misma fuente a personas y agentes? | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-04-Doble-Audiencia.md#L38-L60` |
| ¿Cómo escribo ayuda al usuario trazada a una regla? | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-05-Ayuda-Al-Usuario-Final.md#L34-L50` |
| ¿Cuándo un control bloquea y cuándo sólo avisa? | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-06-Compuertas-Y-CI.md#L108-L116` y `tools/docs-guard/README.md#L142-L157` |
| ¿Cómo integro la documentación con un SDD? | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-07-Marco-SDD.md#L45-L64` |
| ¿Qué campos lleva el frontmatter del cuerpo? | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Esquema-Frontmatter-Y-Prefijos.md#L41-L67` y `tools/docs-guard/README.md#L92-L100`; comparado con otras guías, ver 14 |
| ¿Qué prefijos de ID existen y cuáles son externos? | `tools/docs-guard/prefijos.txt#L1-L42` (32 prefijos: 23 internos, 9 externos); ver 14 |
| ¿Qué significa PR-n, AI-n, AK-n, G1–G4? | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Glosario.md#L26-L38` |
| ¿Cómo valido en local antes del PR? | `AGENTS.md#L84-L95` y `tools/docs-guard/README.md#L34-L40` |
| ¿Qué puede cambiar un agente sin una persona? | `AGENTS.md#L97-L110` |
| ¿Cómo se agrega un dominio, un prefijo o una excepción? | `tools/docs-guard/README.md#L172-L180` |
| ¿Qué hace el carril semanal? | `tools/docs-guard/README.md#L189-L208` |
| ¿Cómo agrego un control nuevo a la compuerta? | `tools/docs-guard/README.md#L211-L216` |
| ¿Qué controles de audiencias y entrega hay y cuáles corren? | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/TEM-06-Compuertas-Y-CI.md#L150-L176` (ninguno implementado) |
| ¿Cómo uso `docs-guard` desde otro repo? | `.github/workflows/docs-guard.yml#L22-L23` y `.github/workflows/docs-guard.yml#L33-L49` |
| ¿Cómo verifico documentación contra código de otro repo? | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/MovilidadUrbana-Mini-Demo/README.md#L93-L111` |
| ¿Cómo levanto la prueba de ayuda por rol? | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Examples/Lanzar-Example.md#L59-L65` y sus pasos siguientes |
| ¿Dónde quedó el conocimiento de especificación? | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/Conocimientos/README.md#L1-L15` |
| ¿De qué tema sale cada capítulo del libro y contra qué SHA se editó? | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/DocsAsCode-Developer-Guide-Parte-0.md#L46-L59` y `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/DocsAsCode-Developer-Guide-Anexos.md#L1091-L1100` |
| ¿Cómo corrijo algo que está en el libro y en el cuerpo? | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/DocsAsCode-Developer-Guide-Parte-V-b.md#L296-L315` |
| ¿Cómo se cita en el cuerpo? | `Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/99-Anexos/Referencias.md#L35-L42` |

## Fuentes

`Guides/Documentacion-Tecnica/Sistema-De-Documentacion-E-Integracion/**`, `tools/docs-guard/**`, `scripts/**`, `AGENTS.md`, `.github/workflows/docs-guard.yml`, `.github/workflows/docs-enlaces-semanal.yml`, `.github/workflows/mini-demo-movilidad.yml`

- `.github/pull_request_template.md` (fuera de los globs: plantilla común del repo).
- `CHANGELOG.md`: entradas del 2026-12-09 (paso de la CI a `ubuntu-latest`) y del 2026-11-19 (mudanza de los conocimientos).
- Historia git del repo, sólo lectura: etiquetas `sdei-v2.0.0-borrador` y `docs-guard-v1.0.0`, la guía archivada en la etiqueta y la línea 60 del workflow en `9865b23`.
- Inventario de la etapa 0 (dominio 12): cantidades de archivos y líneas e historia de las rutas.
- Ficha del lote 12 (relevamiento previo de `Examples/`, `tools/docs-guard/` y `scripts/`): integrada con citas a la fuente original; las citas de configuración de la ficha se corrigieron contra los archivos.
