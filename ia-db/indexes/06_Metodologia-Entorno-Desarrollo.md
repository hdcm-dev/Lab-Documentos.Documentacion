# 06 · Metodología de entorno de desarrollo

> **Propósito**: destilar el dominio `Guides/Metodologia-Entorno-Desarrollo/` —una guía de estudio de 3637
> líneas y su laboratorio `Examples/` (342 archivos, 74 experimentos)— sobre cómo obtener **el mismo resultado
> del mismo commit** en Windows con Visual Studio, Linux, WSL, devcontainers y CI: codificación y finales de
> línea, toolchain, dependencias, contenedores, procedencia y compuertas, en .NET, Node.js y Python, por
> separado y juntos. Sirve para responder sin abrir la guía y para saber qué sección o experimento abrir.
> **Fuente primaria**: `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md`
> (`doc_id: GUIA-ENT-DEV`, v1.1.0, `status: vigente`, `last_review: 2026-10-09`) y
> `Guides/Metodologia-Entorno-Desarrollo/Examples/README.md`.
> **Vigencia**: ia-db 3.0 · Lab-Documentos main ed622b1 (2026-12-09) · generado 2026-12-10. El dominio no cambió
> desde la ia-db 2.0 (`git diff 34929f2 ed622b1 -- Guides/Metodologia-Entorno-Desarrollo` vacío; último commit `68902e4`).

## §1 En una pantalla

- **Qué es**: una guía que parte de un caso (un sistema .NET heredado con unos cien `.cs`/`.razor` en cp1252 que
  compilaba en Windows y fallaba en Linux) y lo usa de hilo para recorrer, capa por capa, qué fijar, cómo hacerlo
  cumplir y cómo registrarlo (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L22-L24`, `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L119-L130`).
- **Idea central**: el entorno es una **pila de seis capas** (bytes del fuente → toolchain → grafo de
  dependencias → SO e imagen → proceso de build → metadatos/procedencia); cada capa tiene su fuente de verdad en
  el repo y, si el repo calla, la aporta la máquina (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L288-L316`). La
  tesis, literal: «**Lo que el repositorio no declara, lo aporta quien construye**» (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L178`).
- **Tesis operativa**: declarar no alcanza; hace falta una herramienta que **falle** (`npm ci`,
  `dotnet restore --locked-mode`, `uv sync --locked`, `global.json` con `rollForward: disable`) y una **compuerta
  única** igual en el hook y en la CI (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L267-L287`, `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1898-L1911`).
- **Un contenedor no lo resuelve todo**: fija la capa 4 (y la 2 si trae el toolchain), sólo por digest, y la 5 para
  quien usa la misma definición; no fija los bytes del fuente, ni el grafo, ni los metadatos (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L356-L359`).
- **Evidencia**: 223 fuentes fechadas (Anexo D, B01–B223) y 74 experimentos en contenedores con salidas
  versionadas; todo se corrió en Linux x86_64 con Docker, **nada en Windows** (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L26`, `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L3590-L3596`).
- **Ojo con la vigencia**: base .NET 8 / SDK 8.0.425, fuera de soporte desde el 2026-11-10 (lo avisa la propia
  guía); plantillas y solución siguen en `net8.0` (§7.1). Orden de adopción en 10 pasos: §4.11.

## §2 Inventario

### §2.1 Totales (del inventario de la etapa 0)

343 archivos de texto, 13 340 líneas. Último commit que tocó la carpeta: `68902e4` (2026-10-11).

| Carpeta / archivo | Archivos | Líneas | de ellas en `salidas/` | Capítulo de la guía |
|---|---:|---:|---|---|
| `Metodologia-Entorno-Desarrollo-Guide.md` | 1 | 3637 | — | §0–§12 y anexos A–F |
| `Examples/README.md` + `Examples/.gitignore` | 2 | 51 | — | índice del laboratorio |
| `Examples/N0-modelo-de-capas-y-reproducibilidad/` | 27 | 576 | 10 / 160 | §3 |
| `Examples/N1-codificacion-y-finales-de-linea/` | 39 | 1176 | 20 / 485 | §4 |
| `Examples/N2-politica-de-texto-y-remediacion/` | 27 | 1375 | 9 / 509 | §5 |
| `Examples/N3-fijacion-del-toolchain/` | 45 | 811 | 6 / 267 | §6 |
| `Examples/N4-congelamiento-de-dependencias/` | 28 | 810 | 7 / 332 | §7 |
| `Examples/N5-entornos-en-contenedores/` | 28 | 534 | 9 / 174 | §8 |
| `Examples/N6-procedencia-y-trazabilidad/` | 34 | 804 | 7 / 195 | §9 |
| `Examples/N7-compuertas-y-gobierno/` | 40 | 1423 | 10 / 474 | §10 |
| `Examples/N8-integracion-poliglota/` | 44 | 1431 | 8 / 428 | §11 |
| `Examples/A-plantillas/` | 28 | 712 | 1 / 126 | Anexo A |
| **Total** | **343** | **13 340** | 87 / 3150 | |

Por tipo: 97 `.sh`, 87 `.txt` (salidas), 27 `.json`, 15 `.csproj`, 15 `.cs`, 14 `.md`, 11 `.py`, 9 `.toml`, 10 sin extensión
(Dockerfile, hooks) y archivos de configuración (`.python-version`, `.nvmrc`, `.editorconfig`, `.gitattributes`…).

### §2.2 Árbol comentado

```text
Guides/Metodologia-Entorno-Desarrollo/
├── Metodologia-Entorno-Desarrollo-Guide.md   guía única (v1.1.0), 13 capítulos + anexos A–F
└── Examples/                                 laboratorio; todo corre en Docker
    ├── README.md                             tabla carpeta ↔ IDs E<n>-<m> ↔ cómo correr
    ├── N0-…/  capa1-bytes … capa6-procedencia   un experimento por capa (E0-1…E0-6, E0-2b, E0-5b)
    ├── N1-…/  e1-*.sh, generar.py, sonda-codepage/  matriz de lectores de texto (E1-01…E1-13)
    ├── N2-…/  politica/, tools/, e1-…e8-…       política .editorconfig/.gitattributes, compuerta, migración (E2-1…E2-8)
    ├── N3-…/  01-…06-                           global.json, SDK/compilador, Node engines, Python, chequeo (E3-1…E3-7)
    ├── N4-…/  e1-…e5-                           lock NuGet, CPM, source mapping, npm/pnpm/yarn, uv/pip/Poetry (E4-1…E4-5)
    ├── N5-…/  e1-…e8-                           qué fija un contenedor, etiqueta vs digest, devcontainer (E5-1…E5-8, E5-5b)
    ├── N6-…/  e1-…e6-, fuente-*/                metadatos, determinismo, npm pack, wheel, SLSA+cosign, SBOM (E6-1…E6-6, E6-2b)
    ├── N7-…/  compuerta/, 01-…07-               compuerta única, hooks, revisor, CI, pre-receive, bots (E7-1…E7-7, E7-5b)
    ├── N8-…/  solucion/, imagen/, e1-…e6-       repo políglota de referencia .NET+Node+Python (E8-1…E8-6)
    └── A-plantillas/  repo/, verificar.sh       las plantillas del Anexo A en sus rutas reales (EA-1)
```

Fuente del árbol: `Guides/Metodologia-Entorno-Desarrollo/Examples/README.md#L9-L20`.

## §3 Mapa de la estructura interna

### §3.1 La guía, sección por sección (qué responde cada una)

| Sección | Líneas | Responde |
|---|---|---|
| §0 Cómo usar | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L53-L116` | Alcance y exclusiones; dos lecturas (Recorrido/Consulta); ruta mínima de un experimento por capítulo; marcas de procedencia; cómo correr el lab |
| §1 El caso | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L117-L195` | Qué pasó, reproducción, por qué Windows lo tapaba, qué dejó abierta la corrección |
| §2 Marco de referencia | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L196-L262` | Escenarios ESC-01…05, contextos CTX-NET/NODE/PY/POLI, actores ACT-DEV/ARQ/OPS/REV, matrices |
| §3 Pila de capas | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L263-L433` | Vocabulario (fijar, congelar, determinista, reproducible, hermética, deriva); seis capas; qué fija cada mecanismo; mapa «estoy acá → qué aplico» |
| §4 Codificación y EOL | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L434-L639` | Cómo lee Roslyn un archivo sin BOM; `CS1056`; `CodePage`; cómo supone la codificación cada lector; cuándo el EOL cambia el programa |
| §5 Política de texto | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L640-L947` | Quién manda (`.editorconfig` vs `.gitattributes`); EOL; BOM por extensión; compuerta de texto; migración de un heredado |
| §6 Toolchain | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L948-L1152` | `global.json` y `rollForward`; Node (`.nvmrc`, `engines`, `devEngines`, `packageManager`); Python (`requires-python`, `.python-version`, `required-version`); gestores de versión |
| §7 Dependencias | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1153-L1343` | Lock NuGet, CPM, source mapping, RID; npm/pnpm/Yarn; uv/Poetry/pip/PEP 751 |
| §8 Contenedores | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1344-L1580` | Qué fija un contenedor; etiqueta o digest; `devcontainer.json`; convivencia con Visual Studio; imagen dev vs CI |
| §9 Procedencia | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1581-L1834` | Qué graba el SDK; build determinista; SBOM (formato, alcance); SLSA y firma |
| §10 Compuertas | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1835-L2107` | Dónde se verifica cada cosa; compuerta única; hooks; CI como árbitro; qué mira el revisor; descongelar; límites sin protección de rama; roles |
| §11 Solución políglota | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L2108-L2470` | Capítulo central: qué se rompe primero, política raíz, punto único de versiones, frontera de la build, imagen única o por componente, SBOM de los tres |
| §12 Hoja de ruta | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L2471-L2525` | Orden de adopción en 10 pasos, quién, qué queda verificable; contrato YAML |
| Anexo A | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L2526-L3113` | 18 plantillas comentadas (A.1–A.18) |
| Anexo B | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L3114-L3164` | Listas de verificación por actor |
| Anexo C | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L3165-L3257` | Glosario del dominio (86 términos) |
| Anexo D | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L3258-L3489` | Bibliografía B01–B223 con URL y fecha de consulta |
| Anexo E | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L3490-L3564` | Tabla de experimentos (66 filas, 74 IDs): ID, qué demuestra, carpeta, salida |
| Anexo F | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L3565-L3623` | Trazas a pedidos P-01…P-10 y R-nn; límites; no verificado; interpretaciones; datos volátiles |
| Control de cambios | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L3624-L3637` | 1.0.0-borrador → 1.0.0-rc.1 → 1.0.0 → 1.1.0, todo entre el 2026-10-07 y el 2026-10-09 |

### §3.2 Estructura repetida en §4–§11

Cada capítulo de §4 a §11 tiene nueve partes: Definición → Cómo funciona → Qué propone la industria → Aplicación
por escenario y contexto → Ejemplos → Preguntas guía → Criterios de calidad → Plantilla → Práctica (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L68`). Para la pregunta «cómo se
aplica en mi escenario», ir a la subsección n.4 del capítulo; para «cómo distingo una versión buena», a la n.7.

### §3.3 Marcas de procedencia (propias de esta guía)

`[Bnn]` (fuente del Anexo D, con fecha) · `E<n>-<m>` (experimento del Anexo E) · **[criterio]** (recomendación propia)
· **[no verificado]** (sin motivo escrito: «requiere Windows») · **[observado]** (medido, no descrito por el fabricante,
con versión) · **[interpretación]** (inferencia no medida). Fuente: `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L85-L99`.
Las convenciones de marcas comunes a varias guías van en el 14 (ver 14).

### §3.4 Marco de referencia (vocabulario por ID)

Escenarios ESC-01 Windows + VS (donde el problema no se ve) · ESC-02 Linux/macOS · ESC-03 WSL 2 · ESC-04 Devcontainer
· ESC-05 CI. Contextos CTX-NET · CTX-NODE · CTX-PY · CTX-POLI (variante transversal: heredado o nuevo). Actores
ACT-DEV · ACT-ARQ · ACT-OPS · ACT-REV (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L200-L233`). La procedencia se **produce** sólo en la CI; en las
estaciones sirve para diagnosticar **[criterio]** (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L250`).

## §4 Conceptos y decisiones clave

### §4.1 Vocabulario que la guía sostiene con un único sentido

| Término | Sentido adoptado | No confundir con |
|---|---|---|
| Capa | parte del entorno declarada en un mismo tipo de archivo, leída por una herramienta, que falla de un mismo modo | capa de imagen Docker |
| Declarar / hacer cumplir | escribir el valor / que una herramienta **falle** si no coincide (`engines` sólo advierte) | «el archivo existe» |
| Rango | NuGet elige la versión **más baja** que satisface; npm `^` y uv, la **más alta** | versión |
| Fijar (*pin*) | una versión exacta de **una** entrada | congelar |
| Congelar (*lock*) | resultado completo de la resolución (transitivas, hash) en un archivo generado | «congelar el entorno» |
| Determinista | propiedad de una herramienta | reproducible (propiedad de una build completa) |
| Hermética | sistema de build aislado del host; ningún nivel SLSA vigente la exige | contenedor |
| Deriva (*drift*) | diferencia entre lo declarado y lo construido sin commit que la explique | actualización por PR |
| Procedencia | atestación que identifica el artefacto por digest y dice cómo se produjo; desde SLSA L2 la genera y firma una plataforma alojada | registro sin firmar |

Fuente: `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L267-L287`. El glosario
completo del dominio está en el Anexo C (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L3165-L3257`).

### §4.2 Las seis capas

| Capa | Fuente de verdad (.NET · Node · Python) | Si el repo calla | Experimento |
|---|---|---|---|
| 1 · Bytes | `.editorconfig` + `.gitattributes` (iguales para los tres) | editor y git de cada estación | E0-1 |
| 2 · Toolchain | `global.json` · `.nvmrc`/`devEngines` · `.python-version`/`requires-python` | el SDK más alto instalado, el `PATH`, la imagen | E0-2 |
| 3 · Grafo | `packages.lock.json` (+CPM) · `package-lock.json` · `uv.lock` | el resolvedor, el día en que corre | E0-3a/b/c |
| 4 · SO e imagen | `FROM …@sha256:…`, `devcontainer.json` | el host o la etiqueta el día de la descarga | E0-4 |
| 5 · Proceso | script de build, `Directory.Build.props`, `SOURCE_DATE_EPOCH` | lo que cada uno tipea o configura | E0-5 |
| 6 · Metadatos | lo generan la CI y sus herramientas (registro, SBOM, atestación) | nadie: se pierde | E0-6 |

Regla de apilamiento: la falla de una capa inferior no se arregla en una superior; la única excepción es que la
imagen (4) puede **traer** el toolchain (2) sin ser su fuente de verdad
(`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L288-L316`). La tabla
«qué fija cada mecanismo y qué deja libre» (17 mecanismos) está en
`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L317-L342`.

### §4.3 Qué propiedad necesita un equipo **[criterio]**

No romper entre Windows, Linux y devcontainer → capas 1–4 declaradas y verificadas. Saber con qué se construyó
algo publicado → registro del entorno por capa grabado por la CI. Demostrar que un binario sale de un commit →
build reproducible + procedencia firmada. Aislar del host y la red → hermética, que excede a un equipo chico salvo
requisito externo (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L343-L355`).

### §4.4 Capa 1: codificación, EOL y política de texto (§4–§5 de la guía)

- **Mecanismo del caso**: sin BOM y sin `CodePage`, Roslyn intenta UTF-8 estricto y, si falla, decodifica con un
  *fallback*; en Linux eso deja U+FFFD, que no forma identificador (`CS1056`) y en un literal sólo corrompe el
  texto (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L453-L488`).
- **`CodePage`** es un remedio con dos trampas: con `CodePage` el compilador **no** prueba UTF-8 (contra lo que
  dice la documentación), así que un UTF-8 sin BOM sale como `AtenciÃ³n`; y con SDK 8.0.425 `CodePage=1252` falla a
  veces con `CS2016` según el estado de `VBCSCompiler` (con 10.0.400 compila, E1-03). **[criterio]** sirve para compilar
  hoy un árbol homogéneo en cp1252, no como política (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L489-L492`).
- **Por qué Windows lo tapaba**: la página de códigos por defecto es una entrada que **no está en el repo**; un
  contenedor vuelve el error reproducible pero no lo arregla (E5-1) (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L176-L181`).
- **EOL** **[criterio]**: `* text=auto` o `* text=auto eol=lf`; las dos dejan el índice en LF y no producen commits
  de EOL; la segunda conviene si hay literales multilínea o datos cuyo contenido importa en pruebas
  (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L683-L691`).
- **BOM por extensión**: UTF-8 para todo; la decisión real es dónde va BOM
  (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L692-L718`):

| Archivos | Política | Lo decide |
|---|---|---|
| `*.sh` y scripts con shebang | sin BOM, LF obligatorio | el kernel/shell |
| `*.json`, `*.py`, `pyproject.toml` | sin BOM | `JSON.parse`, `json.load`, `tomllib` |
| `*.ps1` | con BOM si hay Windows PowerShell 5.1 y texto no ASCII | PowerShell 5.1 |
| `*.cmd`, `*.bat` | sin BOM, CRLF | `cmd.exe` (CRLF) |
| `*.js`, `*.ts`, `*.css`, `*.md`, `*.yml` | sin BOM, LF | convención |
| `*.cs`, `*.csproj`, `*.props`, `*.targets` | con **o** sin BOM, una sola, **declarada** | el equipo |
| `*.razor`, `*.cshtml`, `*.sln` | con BOM | plantillas/CLI |
| `*.slnx` | sin BOM | la CLI |
| lock files | sin BOM, LF, sin exigir salto final | la herramienta que los escribe |

- **Familia .NET** **[criterio]**: repo nuevo → variante A (sin BOM); heredado en cp1252 → elegir A o B antes de la
  migración; heredado ya convertido con BOM (el caso) → variante B (`utf-8-bom`)
  (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L711-L715`).
- **Migración de un heredado**: tres commits separados (política, migración mecánica, `.git-blame-ignore-revs`),
  con un verificador que exige `0 con cambio de contenido` (E2-2) (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L744-L813`).

### §4.5 Capa 2: toolchain (§6)

- `global.json` selecciona el **SDK**, no el runtime ni la versión de C#. `rollForward`: ausente = `patch` (misma
  banda); `disable` = única fijación exacta; `latestPatch`/`latestFeature` = rango; `latestMajor` no fija nada.
  Si nada satisface, falla con `A compatible .NET SDK was not found` (E3-1)
  (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L991-L1007`).
- Fijar el SDK fija el compilador **en la CLI**; en Visual Studio depende del MSBuild del IDE, y VS instala una
  sola copia del SDK que reemplaza al actualizarse (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1004-L1006`).
- **Elección de `rollForward` [criterio]**, atada a los locks de NuGet: por defecto **con lock** (`disable` +
  `packages.lock.json` en ejecutables + `RestoreLockedMode` en CI + `NU1603` como error); alternativa **sin lock**
  (`latestPatch`/`latestFeature` + `NU1603` como error + SDK registrado por la CI). Mezclar lock con `rollForward`
  permisivo rompe con `NU1004` en CI (E3-6); la elección va en un ADR (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1052-L1059`).
- Node no tiene archivo propio: `.nvmrc` es convención de nvm; `engines` advierte; `devEngines` falla por
  defecto; `packageManager` lo hace cumplir pnpm, no npm **[criterio]**
  (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1008-L1013`).
- Python: `requires-python` es del **paquete**; `.python-version` elige el intérprete; `required-version` fija uv
  (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1014-L1017`).

### §4.6 Capa 3: dependencias (§7)

- NuGet: `packages.lock.json` con `RestorePackagesWithLockFile`; el lock que gobierna es el del ejecutable
  (`Exe` **o** `WinExe`); el conjunto de RID es parte del lock; CPM no es un lock; `nuget.config` con `<clear />` y
  mapeo de fuentes (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1192-L1209`).
  Trampa medida (E4-2): pedida 8.0.2 inexistente, NuGet resuelve 9.0.0 con `NU1603`; **con lock el aviso no
  aparece**. De ahí dos defensas: `NU1603` como error y una compuerta que compara `requested` con `resolved`
  (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1194`).
- npm: `npm install` reescribe el lock si no satisface los rangos (E4-4); `npm ci` lo exige
  (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1210-L1213`).
- Python: `uv.lock` es universal (incluye marcadores de Windows, E4-5); PEP 751 (`pylock.toml`) es *Final*, uv la
  exporta (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1214-L1219`).
- Mensajes de deriva que la compuerta espera: `NU1004`, `NU1403`, `EUSAGE`, «needs to be updated»
  (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1902-L1906`).

### §4.7 Capa 4: contenedores (§8)

| Capa | ¿La fija un contenedor? |
|---|---|
| 1 Bytes, EOL, bit de ejecución | No: llegan del host (E5-1, E5-3) |
| 2 Toolchain | Sí, si viene en la imagen y va por digest (E5-6) |
| 3 Grafo | No |
| 4 SO | Sí por digest; por etiqueta, no (E5-2) |
| 5 Proceso | En parte |
| 6 Metadatos | No |

Fuente: `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1363-L1372`.
Política de imagen **[criterio]**: digest en toda imagen que el repo nombra para construir lo publicado; en el
devcontainer «mismo SDK», no «misma imagen»; actualización como PR (un bot); cadencia al menos mensual; etiqueta
flotante sólo donde se quiere deriva. «Un equipo que fija digests y no tiene el punto 3 está peor que uno que usa
etiquetas: congeló vulnerabilidades» (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1399-L1416`). Hallazgo de E5-8:
los bytes de una DLL .NET gestionada los decide la capa 2 exacta, no la imagen; de ahí dos caminos de CI (imagen
propia por digest o runner alojado con acciones de *setup* por SHA)
(`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1409`).

**Visual Studio y devcontainers**: VS sólo documenta devcontainers para C++/CMake; para .NET no se encontró
documentación (hallazgo negativo a revalidar); Rider sí documenta abrirlos. Por eso **[criterio]**: «el repo
declara, las estaciones obedecen, la CI arbitra»; el devcontainer es una comodidad que reproduce la CI, no el lugar
de la política, y el artefacto publicado sale sólo de la CI
(`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1428-L1448`).

**Devcontainer**: con la CLI de referencia (`@devcontainers/cli` 0.89.0) `up`/`build` generan `devcontainer-lock.json`
y `--frozen-lockfile` falla si no coincide (E5-5); la CLI monta **la raíz del repo git**, no sólo la carpeta abierta
(E5-5b: en un monorepo expone todo el árbol) (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1417-L1427`).

### §4.8 Capas 5–6: proceso y procedencia (§9)

- Desde el SDK 8, Source Link viene incluido y el SHA va a `InformationalVersion`; `ContinuousIntegrationBuild=true`
  normaliza rutas sólo sobre `SourceRoot` de un repo git (E0-5b)
  (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1631-L1650`).
- SBOM: los «2026 Minimum Elements» de CISA agregan el contexto de generación; formato **[criterio]**: uno solo por
  solución, CycloneDX salvo que el consumidor pida SPDX (la versión ISO es la 2.2.1)
  (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1657-L1675`). Un SBOM puede
  describir el artefacto, los locks o el entorno, y en una build políglota son tres documentos distintos (E8-6)
  (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L315`).
- SLSA v1.2, Build Track L1–L3; ningún nivel exige reproducibilidad; el `builder.id` es «el único determinante» del
  nivel. Para el caso (privado, equipo chico) alcanza registro del entorno + SBOM **[criterio]**. BuildKit sale con
  `builder.id` vacío (no alcanza L1); firmarlo con cosign y una clave de la CI es, a lo sumo, «L1 firmado por un
  inquilino», nunca L2 (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1676-L1701`).

### §4.9 Compuertas y gobierno (§10)

- **Compuerta única**: un mismo script para hook (`--staged`), PR (`--base`) y main (sin argumentos); pasos texto,
  toolchain y grafo. Dos decisiones **[criterio]**: un archivo presente sin su herramienta es rojo, y la salida es
  una línea por paso (con commit y alcance) que sirve de registro del entorno. El alcance acota sólo el texto:
  toolchain y grafo miran el disco. Una herramienta que falta se informa como prerrequisito, no como violación
  (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1898-L1911`).
- **El hook se saltea, la CI no** (E7-1; `--no-verify`, y `core.hooksPath` se configura una vez por clon)
  (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1912-L1917`); sin protección de
  rama, la CI avisa pero no impide (E7-5): impedir exige rama protegida (en GitHub, gratis sólo en repos públicos;
  en privados de organización, plan Team), `pre-receive` propio o la compuerta en el acto de publicar
  (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1957-L1975`).
- **Descongelar**: todo lo que depende de la versión que se mueve, se mueve en el mismo PR **[criterio]**
  (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1937-L1956`). Cadencia
  **[criterio]**: parches de SDK e imagen mensuales con bot; mayores por ADR antes del fin de soporte (.NET 8 y 9:
  2026-11-10; .NET 10: 2028-11-14) (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1951`).
- Qué mira el revisor en un diff de entorno: `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1922-L1936`.
  Las reglas generales de ramas y CI van en el 08 (ver 08).

### §4.10 Solución políglota (§11)

- **Qué se rompe primero** (E8-1): dos políticas «globales» (BOM para todo, CRLF para todo) rompen lectores de los
  otros ecosistemas: shebang con BOM, `python3\r`, `JSON.parse`, `tomllib`
  (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L2143-L2164`).
- **Punto único de verdad**: un archivo de versión nativo por ecosistema, donde lo busca su herramienta
  (`global.json` y `.nvmrc` en la raíz; `.python-version` **dentro** del proyecto uv, porque uv no pasa el límite del
  proyecto: en la raíz, E8-2 usó 3.12.14 sin aviso); la compuerta lo vuelve «único»; mise/asdf, como lectores y no
  como fuente (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L2171-L2184`).
- **Frontera de la build**: A «MSBuild llama a todos» (lo que hace F5 en VS; exige Node y Python en la imagen del
  SDK; `Exec` corre `cmd.exe` en Windows y `sh` en el resto) o B «el orquestador llama a todos» (`build.sh`,
  `-p:ConstruirPoliglota=false`); **[criterio]** A en la estación, B en la CI; con `.esproj`, apagar
  `ShouldRunNpmInstall`, porque por defecto corre `npm install` y reescribe el lock
  (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L2189-L2216`).
- **Imagen única o por componente** (E8-5): misma DLL con las mismas versiones; imagen única para devcontainer y
  artefacto único; por componente sólo si se publican por separado
  (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L2217-L2242`, `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L2417-L2418`).

### §4.11 Hoja de ruta (§12)

| Paso | Qué | Valida con |
|---|---|---|
| 1–4 | Inventariar capa 1, política, migración mecánica, compuerta en CI y hook | E1-09, EA-1, E2-2, E2-3 |
| 5 | SDK con soporte + `global.json`/`devEngines`/`.python-version` (+ ADR de `rollForward`) | E3-1 |
| 6 | Congelar el grafo + restauración estricta | E4-1, E4-4, E4-5 |
| 7 | Dónde corre la CI: imagen propia por digest o runner alojado | E7-4 |
| 8a / 8b | Registro del entorno + SBOM / procedencia firmada si hay un tercero | A.17 / [no verificado] |
| 9 | Gobierno: CODEOWNERS, bots, ADR para descongelar | [no verificado] |
| 10 | Revisión políglota | E8-1…E8-6, EA-1 |

Los pasos 1–4 responden la primera pregunta del caso, 5–7 la segunda, 8a la tercera
(`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L2477-L2490`; contrato YAML en
`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L2491-L2517`).

### §4.12 Anexo A: plantillas y dónde viven verificadas

| Plantilla | Guía | Copia verificada en el lab |
|---|---|---|
| A.1 `.editorconfig` · A.2 `.gitattributes` | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L2530-L2604` | `Guides/Metodologia-Entorno-Desarrollo/Examples/A-plantillas/repo/.editorconfig` |
| A.3 `global.json` | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L2605-L2620` | `Guides/Metodologia-Entorno-Desarrollo/Examples/A-plantillas/repo/global.json` (8.0.425, `disable`) |
| A.4–A.6 MSBuild y NuGet | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L2621-L2714` | `Guides/Metodologia-Entorno-Desarrollo/Examples/A-plantillas/repo/Directory.Build.props` (lock en `Exe`/`WinExe`: `Guides/Metodologia-Entorno-Desarrollo/Examples/A-plantillas/repo/Directory.Build.targets#L9-L11`) |
| A.7 Node · A.8 Python | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L2715-L2770` | `Guides/Metodologia-Entorno-Desarrollo/Examples/A-plantillas/repo/web/package.json` |
| A.9 devcontainer · A.10 Dockerfile multi-runtime | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L2771-L2847` | `Guides/Metodologia-Entorno-Desarrollo/Examples/A-plantillas/repo/imagen/Dockerfile` |
| A.11 hook + compuerta · A.12 CI | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L2848-L2936` | `Guides/Metodologia-Entorno-Desarrollo/Examples/A-plantillas/repo/.github/workflows/ci.yml` |
| A.13 dependabot · A.14 CODEOWNERS · A.15 blame-ignore | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L2937-L3023` | `Guides/Metodologia-Entorno-Desarrollo/Examples/A-plantillas/repo/.github/dependabot.yml` |
| A.16 ADR de entorno · A.17 registro · A.18 `.gitignore` | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L3024-L3113` | `Guides/Metodologia-Entorno-Desarrollo/Examples/A-plantillas/repo/tools/ci/registrar-entorno.sh` |

El esqueleto `tools/ci/compuerta.sh` de A falla a propósito: la compuerta real es la de N7
(`Guides/Metodologia-Entorno-Desarrollo/Examples/A-plantillas/repo/tools/ci/compuerta.sh#L1-L6`).

## §5 Laboratorio `Examples/` y cómo se usa

### §5.1 Reglas comunes

- Todo corre en Docker con buildx, con red a los registros de imágenes y paquetes (`Guides/Metodologia-Entorno-Desarrollo/Examples/README.md#L22-L27`).
- Con credenciales de Docker Hub vencidas, un `DOCKER_CONFIG` temporal con los *plugins* enlazados (para que
  `buildx` no cambie de versión **[observado]**) (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L111`).
- Salidas de referencia en cada `salidas/`: corridas del 2026-10-07; una lista de ellas (E1-04, E1-05, E2, E3-1 a E3-6,
  E5-8, E7, E8-3, E8-5, E8-6, EA-1, entre otras) se rehízo el 2026-10-09 (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L3492`).
- Ruta mínima: E0-6, E1-01, E2-2, E3-1, E4-2, E5-1, E6-2, E7-1, E8-1; sólo N0 tiene tiempo medido (~1,5 min según la guía;
  «≈ 1 minuto» según `Guides/Metodologia-Entorno-Desarrollo/Examples/N0-modelo-de-capas-y-reproducibilidad/README.md#L31`)
  (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L70-L83`). Desde Windows, WSL 2 o Git Bash, sin probar **[no verificado]** (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L113`).

### §5.2 Núcleo por núcleo

| Núcleo | Demuestra (idea fuerza) | Cómo se corre | Imágenes |
|---|---|---|---|
| N0 | Un commit no basta: un experimento por capa, cambia una y mide | `bash correr-todo.sh` | por etiqueta: sdk 8.0/10.0, node 22, python 3.12 + uv |
| N1 | Cómo leen BOM/cp1252/CRLF Roslyn, Razor, Node, Python, git y shell | `sh correr-todo.sh` (~3 min) | etiquetas móviles (incl. `node:20-alpine`, `python:3-slim`) |
| N2 | Política, compuerta de texto, migración mecánica y su verificador | `bash correr-todo.sh` (construye `lab-n2-texto:local`) | sdk 8.0 por digest + `EditorConfig==0.17.1` |
| N3 | Qué SDK elige cada `global.json` (7 casos); Node engines; Python | `sh correr.sh` por subcarpeta o `correr-todo.sh` | por etiqueta, a propósito (mide qué trae cada una) |
| N4 | Rango vs lock; CPM; source mapping con paquete impostor | `run.sh` dentro del contenedor, ejemplo montado `:ro` | sin digest |
| N5 | Qué fija un contenedor; etiqueta vs digest; devcontainer; capa 4 vs artefacto | `bash eN-…/experimento.sh` | casi todo por digest; E5-8 usa etiquetas a propósito |
| N6 | Metadatos, determinismo, npm pack, wheel, SLSA + cosign, SBOM .NET | `bash eN-…/experimento.sh` (sin `correr-todo`) | mezcla; incluye `sdk:11.0-preview` |
| N7 | Compuerta única, hooks, revisor de cambios de entorno, pre-receive, bots | `bash correr-todo.sh` (construye 4 imágenes `lab-…:local`) | por digest, salvo `python:3.12-slim` de E7-6 |
| N8 | Repo políglota de referencia; fronteras A y B; imagen única vs por componente; SBOM unificado | construir `lab-n8-poliglota:local` y `:sdk10`, luego cada `experimento.sh` | por digest |
| A | Las 18 plantillas juntas en sus rutas reales, 10 pasos | `bash verificar.sh` | requiere `lab-n2-texto:local` y `lab-n8-poliglota:local`; los pasos 2, 2c, 3 y 5 usan etiquetas |

Citas: N0 `Guides/Metodologia-Entorno-Desarrollo/Examples/N0-modelo-de-capas-y-reproducibilidad/correr-todo.sh#L8-L20`; N1 `Guides/Metodologia-Entorno-Desarrollo/Examples/N1-codificacion-y-finales-de-linea/README.md#L34`;
N2 `Guides/Metodologia-Entorno-Desarrollo/Examples/N2-politica-de-texto-y-remediacion/correr-todo.sh#L5-L15`;
N3 `Guides/Metodologia-Entorno-Desarrollo/Examples/N3-fijacion-del-toolchain/correr-todo.sh#L8-L13`; N7 `Guides/Metodologia-Entorno-Desarrollo/Examples/N7-compuertas-y-gobierno/correr-todo.sh#L9-L25`;
N8 `Guides/Metodologia-Entorno-Desarrollo/Examples/N8-integracion-poliglota/README.md#L38-L44`;
A `Guides/Metodologia-Entorno-Desarrollo/Examples/A-plantillas/verificar.sh#L5-L6` y
`Guides/Metodologia-Entorno-Desarrollo/Examples/A-plantillas/README.md#L5-L14`.

### §5.3 Correspondencia de IDs (no siempre coinciden con los nombres de archivo)

E1-01…E1-13 son `E1-N1-01…` en los scripts de N1; E2-1…E2-8 son las carpetas `e1-…`…`e8-…` de N2 (E2-8 es un
relevamiento fechado, no se re-corre); E3-1…E3-6 son `01-…`…`06-…`; E3-7 no tiene carpeta, script ni salida (es
`docker image inspect` en el host; su resultado está sólo en la guía, `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1099`); E7-5b es `V7-01` (`Guides/Metodologia-Entorno-Desarrollo/Examples/README.md#L11-L20`, `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L3492`).

Nombres de script: `run.sh` en N2, N4 y N7 (salvo `04-…/correr.sh`), `correr.sh` en N3, `experimento.sh` en N0, N5,
N6 y N8.

### §5.4 Acoplamientos entre núcleos

N7 depende de N2 por ruta relativa (`Guides/Metodologia-Entorno-Desarrollo/Examples/N7-compuertas-y-gobierno/07-misma-compuerta-otros-ecosistemas/run.sh#L7`);
A, de las imágenes locales de N2 y N8 (`Guides/Metodologia-Entorno-Desarrollo/Examples/A-plantillas/verificar.sh#L5-L6`); E8-4, de `lab-n8-poliglota:sdk10`
(`Guides/Metodologia-Entorno-Desarrollo/Examples/N8-integracion-poliglota/README.md#L41-L44`). Ninguna CI corre `Examples/`; el carril semanal
`.github/workflows/docs-enlaces-semanal.yml#L16-L25` revisa enlaces y frescura de `Guides` (ver 12).

### §5.5 Versiones de herramientas del laboratorio

SDK .NET 8.0.425 y 10.0.400 (11.0.100-rc.1 para paquetes deterministas); Node 22.23.2 y 24.21.0; Python
3.12.14/3.12.15; uv 0.12.23 en todos los núcleos que lo usan; git 2.39.5 y 2.47.3 (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L13`).

## §6 Relaciones con otros índices

| Tema | Dónde | Relación |
|---|---|---|
| Ramas, CI/CD, GitHub Actions, despliegue | ver 08 | La guía excluye el despliegue y remite a `Guides/Despliegue/`; su `related` nombra `../GitFlow` y `../Despliegue` (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L16`, `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L57`). El 08 ya remite acá lo de entorno local y contenedores |
| Arquitectura .NET y su laboratorio | ver 05 | `related` incluye `../Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md` |
| Organización de código .NET (`global.json`, `Directory.Build.props`, CPM) | ver 03 | Aquí sólo como fijación de entorno (A.3–A.5); recomendación divergente en `rollForward` (§7.6) |
| Punto de entrada | — | Sólo `Guides/README.md#L29` enlaza la carpeta; ningún otro `.md` fuera del dominio enlaza la guía ni cita `GUIA-ENT-DEV` (grep en ed622b1) |
| Frontmatter, marcas de juicio comunes, glosario entre guías | ver 14 | Aquí sólo las marcas y términos propios (§3.3, §4.1) |

## §7 Hallazgos del dominio

### §7.1 Vigencia

1. **La base del laboratorio quedó fuera de soporte.** La guía fija SDK 8.0.425 como el del caso y avisa que .NET 8
   sale de soporte el 2026-11-10; un repo nuevo debería partir de 10.0
   (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L2619`). Al 2026-12-10 esa fecha
   pasó y el último cambio de la carpeta es del 2026-10-11 (`68902e4`): las plantillas de A y la solución N8 siguen
   en `net8.0` (`Guides/Metodologia-Entorno-Desarrollo/Examples/A-plantillas/repo/src/App/App.csproj#L4`,
   `Guides/Metodologia-Entorno-Desarrollo/Examples/N8-integracion-poliglota/solucion/src/Saludo/Saludo.csproj#L5`). .NET 10 tiene soporte hasta el 2028-11-14
   (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1951`). También están en la lista de datos volátiles Node 20 sin soporte (que N1 usa), Python 3.15 y uv 0.13
   (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L3620`).
2. **Las etiquetas móviles envejecen los experimentos.** La guía misma dice que reproducir hoy los que usan
   etiquetas puede dar otro parche; los que van por digest, no
   (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L3593`). Van por etiqueta N0, N1,
   N3 (a propósito) y N4, y parte de N6; N2, N5, N7, N8 y la imagen de A van por digest, pero también hay etiquetas
   en los pasos 2, 2c, 3 y 5 de A (`Guides/Metodologia-Entorno-Desarrollo/Examples/A-plantillas/verificar.sh#L50-L92`), en E5-8
   (`Guides/Metodologia-Entorno-Desarrollo/Examples/N5-entornos-en-contenedores/e8-capa4-y-artefacto/experimento.sh#L7-L11`) y en
   `Guides/Metodologia-Entorno-Desarrollo/Examples/N7-compuertas-y-gobierno/correr-todo.sh#L22`.
3. **Ninguna medición en Windows.** ESC-01 (Visual Studio) y ESC-03 (WSL) salen de documentación; lo no verificado
   (ACP 1252, VS al guardar, `global.json` en VS, bots reales, atestaciones alojadas, cosign sin clave):
   `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L3597-L3611`.

### §7.2 Inconsistencias medidas entre README y código

| Dónde | Qué dice | Qué hay |
|---|---|---|
| `Guides/Metodologia-Entorno-Desarrollo/Examples/N2-politica-de-texto-y-remediacion/README.md#L22-L23` | «`e1-…` a `e6-…`», «corre los seis experimentos» | `correr-todo.sh` corre siete (e1–e7) y existe `e8-repos-de-referencia` (`Guides/Metodologia-Entorno-Desarrollo/Examples/N2-politica-de-texto-y-remediacion/correr-todo.sh#L7-L15`) |
| `Guides/Metodologia-Entorno-Desarrollo/Examples/README.md#L16` | N5: «E5-1 … E5-7, E5-5b»; el README de N5 abre con «Siete experimentos» | existe `e8-capa4-y-artefacto` (E5-8), que el mismo README sí nombra en sus ampliaciones (`Guides/Metodologia-Entorno-Desarrollo/Examples/README.md#L42`) |
| `Guides/Metodologia-Entorno-Desarrollo/Examples/README.md#L14` | N3: «`sh correr.sh` en cada subcarpeta» | también hay `correr-todo.sh`, que corre los seis y suma a `salidas/E3-2.txt` la inspección de *targets* (ampliación de E3-2, no E3-7) (`Guides/Metodologia-Entorno-Desarrollo/Examples/N3-fijacion-del-toolchain/correr-todo.sh#L8-L13`) |
| `Guides/Metodologia-Entorno-Desarrollo/Examples/README.md#L31` | «N1 y N2 excluyen además sus carpetas `work/`» | también tienen `.gitignore` N6 (artefactos y `cosign.key`), N7 (`work/`) y N8 (`dist/`) (`Guides/Metodologia-Entorno-Desarrollo/Examples/N6-procedencia-y-trazabilidad/.gitignore`) |
| `Guides/Metodologia-Entorno-Desarrollo/Examples/A-plantillas/README.md#L5-L14` | tabla con los pasos 1 a 7 | `verificar.sh` llega a 10 pasos; lo explica la sección de ampliaciones (`Guides/Metodologia-Entorno-Desarrollo/Examples/README.md#L35`) |

### §7.3 Plantillas con marcadores y referencias a archivos ausentes

- `Guides/Metodologia-Entorno-Desarrollo/Examples/N7-compuertas-y-gobierno/compuerta/ci-compuerta.yml#L16` y `Guides/Metodologia-Entorno-Desarrollo/Examples/N8-integracion-poliglota/solucion/ci/github-actions.ejemplo.yml#L17`
  llevan el digest como marcador (son ejemplos, no workflows activos).
- El ejemplo de N8 usa `actions/checkout@v5` y `actions/attest@v4` sin SHA (`Guides/Metodologia-Entorno-Desarrollo/Examples/N8-integracion-poliglota/solucion/ci/github-actions.ejemplo.yml#L23-L41`),
  cosa que él mismo declara no verificada (`Guides/Metodologia-Entorno-Desarrollo/Examples/N8-integracion-poliglota/solucion/ci/github-actions.ejemplo.yml#L1-L4`), y llama a
  `./ci/construir-componente.sh`, marcado «(no incluido)» (`Guides/Metodologia-Entorno-Desarrollo/Examples/N8-integracion-poliglota/solucion/ci/github-actions.ejemplo.yml#L42`): `solucion/ci/` sólo
  contiene el `.yml` (comprobado con `ls`). Contrasta con A, que pinea checkout por SHA
  (v7.0.1) (`Guides/Metodologia-Entorno-Desarrollo/Examples/A-plantillas/repo/.github/workflows/ci.yml#L24`).

### §7.4 Diferencias deliberadas que parecen errores

- **Node de la plantilla A (24.21.0) ≠ Node de la solución N8 (22.23.2)**: EA-1 usa esa diferencia: `devEngines`
  pasa en 24.21.0 y falla con `EBADDEVENGINES` en la imagen de N8 (22.23.2)
  (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1097`). Unificarlos rompe el caso
  que falla de EA-1.
- **Python 3.12.14 vs 3.12.15**: la imagen `python:3.12-slim` local traía 3.12.14 y `.python-version` pide 3.12.15;
  la variante por componente falla por eso; la guía lo presenta como la deriva de una copia local de la etiqueta
  (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L2230`).
- **Copias y casi copias**: `global.json` y `tools/gen/.python-version` de A y N8 son idénticos (md5). Las tres
  políticas de texto **no** son iguales sin comentarios: N8 agrega reglas de sangría; la de N2 no tiene la regla de
  `*.ps1` ni la excepción de salto final para los locks, y su `.gitattributes` no declara los locks. La plantilla a
  copiar es la de A (`Guides/Metodologia-Entorno-Desarrollo/Examples/A-plantillas/repo/.editorconfig`, `Guides/Metodologia-Entorno-Desarrollo/Examples/A-plantillas/repo/.gitattributes`).

### §7.5 Salidas que ningún script de conjunto regenera

Existen y ningún script del lab los nombra (grep sobre los `.sh`): N1 `e1-reproduccion-guia-1.2.txt`; N2
`e2-squash-y-blame-host.txt` (el script `e2-migracion/squash-y-blame.sh` sí lo llama `run.sh`, con salida en
`e2-migracion.txt`); N5 `E5-5b-cli-flags.txt`; N6 `e2b-nupkg-sdk11-rc1.txt`; N7
`e7-prerrequisitos-de-la-compuerta.txt` (de `compuerta/probar-prerrequisitos.sh`, que `correr-todo.sh` no corre); N4
`e4-pnpm-yarn-multiplataforma.txt` y `e2-nuget-cpm-pinning-sdk10.txt`. N4, N5, N6 y N8 no tienen `correr-todo`.
Se capturaron a mano: regenerarlos exige el comando de su README. La guía reconoce
además tres mediciones de N8 sin script versionado
(`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L3595`).

### §7.6 Contradicciones y divergencias

- **Anexo E contra sí mismo**: su introducción dice que las carpetas `e1-…` a `e6-…` de N2 «no coinciden con el ID»
  (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L3492`), pero sus filas y el README de N2 las mapean 1 a 1 (e1 = E2-1 … e8 = E2-8)
  (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L3514-L3521`, `Guides/Metodologia-Entorno-Desarrollo/Examples/N2-politica-de-texto-y-remediacion/README.md#L56-L61`).
- **E3-7 sin rastro en el lab**: el Anexo E remite al README de N3 (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L3528`), que no lo
  menciona (grep de «E3-7», «8.0.424», «10.0.302»: nada); el dato vive sólo en la guía (8.0.424 → 8.0.425 y
  10.0.302 → 10.0.400, cambio de banda; `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1099`).
- **Con la guía de organización de código (`TEM-BUILD`, 2026-07-20)**: presenta `rollForward: latestFeature` como
  «compromiso habitual» y dice que con `global.json` «el build es reproducible»
  (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/20-Organizacion-de-Soluciones/Build-Compartido.md#L186-L197`); esta guía, posterior, recomienda `disable` con lock
  por defecto, muestra que un `rollForward` permisivo sólo hace cumplir el piso y reserva «reproducible» para
  la igualdad bit a bit (§4.1, §4.5). No se contradicen en el hecho, sí en la recomendación por defecto.

### §7.7 Enlaces

Comprobado con un script sobre la copia de ed622b1: los 79 enlaces relativos de los 14 `.md` del dominio resuelven
a archivos existentes, y las 40 anclas internas distintas de la guía (92 usos) coinciden con sus encabezados
(slug al estilo GitHub). No se probaron las URL externas del Anexo D.

## §8 Para la pregunta X, leé la fuente Y

| Pregunta | Fuente |
|---|---|
| ¿Por qué compila en Windows y no en Linux un `.cs` con acentos? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L453-L492` |
| ¿Qué síntoma corresponde a qué capa? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L360-L411` |
| ¿Con o sin BOM, por tipo de archivo? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L692-L718` |
| ¿`text=auto` o `eol=lf`? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L683-L691` |
| ¿Cómo migro cien archivos cp1252 sin ensuciar el blame? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L744-L813` |
| ¿`working-tree-encoding` o convertir? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L814-L817` |
| ¿Qué SDK elige mi `global.json`? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L991-L1007` y `Guides/Metodologia-Entorno-Desarrollo/Examples/N3-fijacion-del-toolchain/README.md` |
| ¿`rollForward: disable` (con lock) o `latestPatch` (sin lock)? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1052-L1059` |
| ¿Cómo fijo Node y su gestor de paquetes? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1008-L1013` |
| ¿nvm, fnm, uv, mise o asdf? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1018-L1030` |
| ¿Lock en NuGet: dónde, con qué RID, CPM? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1192-L1209` |
| ¿Qué hace `npm install` con el lock? ¿`uv.lock` vs `pylock.toml`? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1210-L1219` |
| ¿Sirve un contenedor para congelar todo? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1363-L1398` |
| ¿Etiqueta o digest? ¿Quién actualiza el digest? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1399-L1416` |
| ¿Visual Studio trabaja dentro de un devcontainer? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1428-L1448` |
| Repo clonado en Windows montado en Linux (CRLF, bit de ejecución) | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1449-L1464` |
| ¿Imagen de desarrollo igual a la de CI? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1465-L1477` |
| ¿Cómo sé con qué SDK se construyó una DLL? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1631-L1650` |
| ¿Qué SBOM y con qué alcance? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1657-L1675` |
| ¿Qué nivel SLSA alcanzo y cómo se verifica? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1676-L1701` |
| ¿Qué va en el registro del entorno? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L3055-L3095` |
| ¿Cómo hago una compuerta igual en hook y CI? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1898-L1911` y `Guides/Metodologia-Entorno-Desarrollo/Examples/N7-compuertas-y-gobierno/compuerta/compuerta.sh` |
| ¿Qué mira el revisor en un PR de entorno? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1922-L1936` y Anexo B.4 `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L3152-L3164` |
| ¿Qué pasa sin protección de rama (plan gratuito)? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1957-L1975` |
| ¿Cómo actualizo una versión congelada? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L1937-L1956` |
| ¿MSBuild llama a npm y uv, o un script llama a los tres? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L2189-L2216` |
| ¿Una imagen con tres runtimes o una por componente? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L2217-L2248` |
| ¿En qué orden adopto todo? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L2471-L2525` |
| ¿Qué experimento prueba X y dónde está su salida? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L3490-L3564` |
| ¿Qué no se verificó? | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L3597-L3619` |
| Plantillas listas para copiar | `Guides/Metodologia-Entorno-Desarrollo/Examples/A-plantillas/repo/` (verificadas por `Guides/Metodologia-Entorno-Desarrollo/Examples/A-plantillas/verificar.sh`) |
| Repo políglota de referencia | `Guides/Metodologia-Entorno-Desarrollo/Examples/N8-integracion-poliglota/solucion/` |

## Fuentes

`Guides/Metodologia-Entorno-Desarrollo/**`

- Guía: `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md` (leída por extractos); laboratorio: `Guides/Metodologia-Entorno-Desarrollo/Examples/README.md`
  y los README y scripts citados arriba, comprobados en la copia de ed622b1 (la ficha de lote 06, sólo como guía).
- Inventario de la etapa 0 (archivos, líneas, último commit `68902e4`) y comprobación propia de enlaces y anclas (§7.7).
