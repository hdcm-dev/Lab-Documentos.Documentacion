# 10 · IA: modelos, SDD, agentes y Claude

> **Propósito**: destilar `Guides/IA/` salvo la familia AI Layer (ver 09): la guía de estudio de
> modelos de IA `IA-Model/` (15 piezas, prefijo `IAM-`), la guía de Claude Code `Claude-Guide/`
> (reglas, memoria, agentes, skills, MCP y cómo llevar conocimiento a los prompts), la metodología
> `SDD-Guide/` y el material de `references/` (13 fichas de especialidad `AG-xx` y los prompts de
> refinamiento documental). Sirve para saber qué responde cada archivo y cuál abrir.
> **Fuente primaria**: los 40 archivos del dominio (frontmatter YAML de `IA-Model/`; encabezados e
> índices internos del resto), `CHANGELOG.md` y la historia git de esas rutas.
> **Vigencia**: ia-db 3.0 · Lab-Documentos main ed622b1 (2026-12-09) · generado 2026-12-10
> Rutas relativas a la raíz del repo. Cantidades: inventario `wc -l` de la etapa 0.

## §1 En una pantalla

- **Cuatro familias, tres orígenes.** `IA-Model/` se generó en el repo (2026-11-07, `origin:
  ia-generated`, frontmatter propio); `Claude-Guide/` se escribió en el repo (ee8228e, 2026-11-18,
  sin frontmatter, con marcas de evidencia `LEÍDO`/`PROPUESTA`); `SDD-Guide/` y `references/`
  llegaron escritos desde el proyecto *Motor DSL de Generación de Documentos* (fechados en abril
  de 2026; entraron al repo el 2026-09-13) y sus IDs (`AG-xx`, `SA-xx`, `NB-xx`, `CU-xx`…) son de
  ese proyecto, no de este repo. Los `ACT-xx` de `IA-Model/` (actores) no equivalen a los `AG-xx`.
- **Nombres raros:** `Spec-Driven Development-SDD.md` lleva un espacio y `prompt_refinanmiento.md`
  una errata; en la shell, citarlos entre comillas.
- **Qué pregunta responde cada familia:** `IA-Model/` = *qué es un modelo y cómo se trabaja con
  él* (de tokens a elegir modelo); `Claude-Guide/` = *cómo se gobierna a Claude Code* (dónde se
  escribe una regla, memoria, agentes definidos, skills, MCP); `SDD-Guide/` = *el método* de trabajo
  con dos agentes bajo especificación; `references/` = *los perfiles y los prompts* de revisión.
- **Novedad 3.0:** `Claude-Guide/` reemplaza al antiguo directorio `Claude-Guide.md/` (que tenía
  extensión `.md`); suma `General-Guide.md` (1 126 líneas) y `Metodologias-Guide.md` (432). La
  familia no tiene entrada en `CHANGELOG.md` (H-10.01).
- **Estado:** las 15 piezas de `IA-Model/` siguen `status: borrador`; nada del dominio cambió desde
  ee8228e. 40 archivos, 15 346 líneas.

## §2 Inventario

### §2.1 Árbol con cantidades

```
Guides/IA/                                  (sin .md sueltos en la raíz de IA/)
├── IA-Model/            15 arch.  8 924 l.  guía 18: modelos de IA (IAM-M0…M3, IAM-01…11)
├── Claude-Guide/         3 arch.  1 565 l.  Claude Code: reglas, memoria, agentes, MCP
├── SDD-Guide/            4 arch.    836 l.  metodología de prompting colaborativo bajo SDD
├── references/
│   ├── agentes-especialidades/ 15 arch. 3 308 l.  README + 13 fichas AG + tabla
│   ├── refinamiento_docs/       2 arch.   705 l.  prompt maestro y variante SA-xx
│   └── notas/                   1 arch.     8 l.  atajos de VS Code
└── Dot-Net-Integration-AI-Layer-Guide/  → fuera de este índice (ver 09)
```

El glob `Guides/IA/*.md` de la sección Fuentes no tiene hoy ningún archivo (comprobado con `ls`).

### §2.2 `IA-Model/` (todas `status: borrador`, `origin: ia-generated`, `audience: [humano, agente]`)

| Archivo | doc_id | Líneas | last_review | confidence | owner | Qué es |
|---|---|---:|---|---|---|---|
| `IA-Model-Guide.md` | IAM-M0 | 165 | 2026-11-07 | alta | ACT-06 | Portada, tabla de contenido, rutas formativa y de consulta |
| `Marco-De-Referencia.md` | IAM-M1 | 319 | 2026-11-07 | media | ACT-06 | Catálogos ESC/CTX/ACT, glosario bilingüe, grafías |
| `Cohesion-Global.md` | IAM-M2 | 289 | 2026-11-10 | alta | ACT-06 | Grafo, autocontenido/no-delta, fronteras, dueño único de labs |
| `Convenciones.md` | IAM-M3 | 387 | 2026-11-07 | alta | ACT-06 | Reglamento editorial: frontmatter, APA 7, ejemplo operable, protocolo, vigencia, plantilla |
| `01-Representacion-Del-Lenguaje.md` | IAM-01 | 568 | 2026-11-07 | alta | ACT-06 | Tokens, vocabulario, embeddings, coseno, ventana |
| `02-Arquitectura-Transformer.md` | IAM-02 | 643 | 2026-11-07 | alta | ACT-06 | Atención, decoder-only, posición, MoE |
| `03-Del-Modelo-Base-Al-Asistente.md` | IAM-03 | 745 | 2026-11-07 | alta | ACT-06 | Base/instruct, alineación, muestreo, prompting, razonamiento, alucinación |
| `04-Datos-Y-Corpus.md` | IAM-04 | 630 | 2026-11-07 | alta | ACT-05 | Formatos, limpieza, deduplicación, licencias y procedencia |
| `05-Preentrenamiento-Y-Leyes-De-Escala.md` | IAM-05 | 624 | 2026-11-07 | alta | ACT-06 | Objetivo autoregresivo, pérdida/perplejidad, checkpoints, `C ≈ 6·N·D` |
| `06-Ajuste-Fino-Y-Alineacion.md` | IAM-06 | 819 | 2026-11-10 | alta | ACT-06 | SFT, LoRA/QLoRA, RLHF/DPO, cadena HF → GGUF → banco |
| `07-Evaluacion-Y-Metricas.md` | IAM-07 | 874 | 2026-11-07 | alta | ACT-04 | Perplejidad, métricas de tarea, benchmarks, LLM-juez, eval propio |
| `08-Inferencia-Local.md` | IAM-08 | 759 | 2026-11-07 | alta | ACT-06 | Motores, GGUF, cuantización, memoria, paso 0 del banco |
| `09-Bases-Vectoriales-Y-RAG.md` | IAM-09 | 877 | 2026-11-10 | alta | ACT-06 | Embeddings aplicados, ANN, motores vectoriales, pipeline RAG |
| `10-Multimodalidad-Y-Generacion-No-Textual.md` | IAM-10 | 607 | 2026-11-07 | alta | ACT-06 | VLM, audio, difusión |
| `11-Panorama-Y-Ecosistema-Abierto.md` | IAM-11 | 618 | 2026-11-07 | media | ACT-06 | Pesos abiertos vs open source, licencias, model cards, selección |

Frontmatter comprobado con `grep` en las 15 piezas. El `CHANGELOG.md` daba 8 880 líneas al alta
(`CHANGELOG.md#L84-L88`); hoy son 8 924 tras el cierre de PD-01/PD-02.

### §2.3 Resto del dominio

| Ruta | Líneas | Encabezado declarado | Qué es |
|---|---:|---|---|
| `Guides/IA/Claude-Guide/General-Guide.md` | 1 126 | sin frontmatter; fuentes consultadas el 2026-11-13 | Guía general de Claude Code (12 secciones) |
| `Guides/IA/Claude-Guide/Metodologias-Guide.md` | 432 | sin frontmatter | Cuatro metodologías para llevar conocimiento a los prompts |
| `Guides/IA/Claude-Guide/Fast-Guide.md` | 7 | sin H1; un solo `##` | Nota: continuar solo al restablecerse el límite de uso |
| `Guides/IA/SDD-Guide/Metodologia-Prompting-SDD-Guide.md` | 671 | 1.0 · 2026-04-06 · Activo | Núcleo: prompting colaborativo Claude ↔ Copilot |
| `Guides/IA/SDD-Guide/Spec-Driven Development-SDD.md` | 79 | s/d | Los tres niveles de SDD y marco de decisión |
| `Guides/IA/SDD-Guide/Secciones-Disciplinas-Especialidades-Tables.md` | 80 | s/d | Tablas: secciones `00…11` de `/docs/`, especialidades, trazabilidad |
| `Guides/IA/SDD-Guide/References.md` | 6 | s/d | Tres URL de Panaversity Agent Factory, sin título |
| `Guides/IA/references/agentes-especialidades/README.md` | 74 | 2026-04-04 | Índice de las 13 especialidades y orden de lectura |
| `Guides/IA/references/agentes-especialidades/AG-*.md` (13) | 3 204 | s/d | Una ficha por especialidad (187–286 líneas c/u) |
| `Guides/IA/references/agentes-especialidades/tabla-caracterizacion-agentes.md` | 30 | 1.0 · 2026-04-03 | Tabla de caracterización: las mismas filas que §1 del siguiente (`diff` vacío) |
| `Guides/IA/references/refinamiento_docs/agentes-refinamiento-docs.md` | 515 | 1.0 · 2026-04-03 | Perfiles, criterios y prompt maestro de orquestación |
| `Guides/IA/references/refinamiento_docs/prompt_refinanmiento.md` | 190 | s/d | Variante «lista para ejecutar» (SA-01…SA-12) |
| `Guides/IA/references/notas/tools.md` | 8 | sin título | Atajos de vista previa Markdown en VS Code |

### §2.4 Historia git del dominio

f94a981 (2026-09-13) ingresan SDD, `references/` y `Fast-Guide.md` en `Guides/` · 82b2fe1 (2026-09-28)
los mueve a `Guides/IA/` (renombres al 100 %) · 38d41ec (2026-11-07) alta de `IA-Model/` · 0a42e44
(2026-11-10) cierre de PD-01/PD-02 · ee8228e (2026-11-18) `Claude-Guide/` (PR #78, merge ece5a63).
`git log --follow` sobre un archivo de cada familia; ningún commit toca el dominio después de ee8228e.

## §3 Mapa interno: `IA-Model/` (guía 18)

### §3.1 Qué promete y cómo está armada

Para un lector **sin conocimiento previo de IA**, con terminal y programación básica (ACT-01),
cerrar habiendo servido un modelo local, hablado por API con muestreo controlado, ajustado uno
chico, medido con un eval propio, indexado un corpus con RAG y elegido un modelo leyendo su *model
card* (`Guides/IA/IA-Model/IA-Model-Guide.md#L41-L62`). Forma criterio, no es tutorial de una
herramienta (`Guides/IA/IA-Model/IA-Model-Guide.md#L18-L22`); doble audiencia humano/agente. Piso de
hardware: CTX-01, CPU x86-64 con 8–16 GB; los laboratorios pegan contra un **banco de ensayo**
(servidor Ollama, CTX-03) nombrado `http://localhost:11434` o `$OLLAMA_HOST`, reemplazable por una
instalación propia siguiendo IAM-08.

Cada temático sigue la misma plantilla de seis secciones (Definición · Aplicación por escenario ·
Ejemplos · Bloque didáctico · Criterios de calidad · Anexo), con 2 a 3 laboratorios operables como
tope (`Guides/IA/IA-Model/Convenciones.md#L144-L155`; plantilla en
`Guides/IA/IA-Model/Convenciones.md#L299-L369`; el reglamento editorial en detalle, ver 14).

### §3.2 Piezas marco

| Pieza | Qué responde | Dónde |
|---|---|---|
| M0 portada | Audiencia, tabla de contenido, rutas formativa y de consulta, cómo leer | `Guides/IA/IA-Model/IA-Model-Guide.md#L86-L138` |
| M1 marco | ESC-01…07 · CTX-01…06 · ACT-01…06 | `Guides/IA/IA-Model/Marco-De-Referencia.md#L52-L115` |
| M1 glosario | Forma canónica única por término; normalización de grafías e idioma | `Guides/IA/IA-Model/Marco-De-Referencia.md#L116-L270` |
| M2 cohesión | Grafo, autocontenido/no-delta, fronteras, dueño único de laboratorios | `Guides/IA/IA-Model/Cohesion-Global.md#L62-L224` |
| M3 reglamento | Frontmatter e IDs, citado APA 7, ejemplo operable, «protocolo», profundidad, vigencia (en detalle, ver 14) | `Guides/IA/IA-Model/Convenciones.md#L36-L298` |

Catálogos de M1: ESC-01…07 (elegir, servir, RAG, adaptar, evaluar, multimodal, integrar en app),
CTX-01…06 (CPU 8–16 GB como piso, GPU, banco en red, API de terceros, sin internet, CI) y
ACT-01…06 (lector, integrador, operador del banco, evaluador, curador de datos, mantenedor).

### §3.3 Temáticos: qué responde cada uno

| Núcleo | Pregunta que responde | Secciones clave |
|---|---|---|
| IAM-01 | ¿Cómo ve el texto un modelo? Token, vocabulario, embedding, coseno, ventana | `Guides/IA/IA-Model/01-Representacion-Del-Lenguaje.md#L41-L189` |
| IAM-02 | ¿Qué máquina lo mueve? Atención, bloque, máscara causal, posición, MoE | `Guides/IA/IA-Model/02-Arquitectura-Transformer.md#L42-L237` |
| IAM-03 | ¿Por qué responde distinto cada vez? Base/instruct, muestreo, razonamiento, alucinación | `Guides/IA/IA-Model/03-Del-Modelo-Base-Al-Asistente.md#L47-L232` |
| IAM-04 | ¿Qué datos entran y con qué licencia? Formatos, limpieza, deduplicación, procedencia | `Guides/IA/IA-Model/04-Datos-Y-Corpus.md#L40-L184` |
| IAM-05 | ¿Cuánto cuesta preentrenar? Objetivo autoregresivo, perplejidad, leyes de escala | `Guides/IA/IA-Model/05-Preentrenamiento-Y-Leyes-De-Escala.md#L42-L189` |
| IAM-06 | ¿Cómo lo adapto? SFT, LoRA/QLoRA, RLHF/DPO, cadena hasta el servicio | `Guides/IA/IA-Model/06-Ajuste-Fino-Y-Alineacion.md#L45-L172` |
| IAM-07 | ¿Cómo sé si mejoró? Protocolo, métricas, benchmarks, contaminación, LLM-juez, eval propio | `Guides/IA/IA-Model/07-Evaluacion-Y-Metricas.md#L47-L303` |
| IAM-08 | ¿Cómo lo sirvo en mi máquina? Motor, GGUF, cuantización, memoria y métricas | `Guides/IA/IA-Model/08-Inferencia-Local.md#L50-L224` |
| IAM-09 | ¿Cómo le pregunto a mis documentos? Embeddings aplicados, índice ANN, motores, RAG | `Guides/IA/IA-Model/09-Bases-Vectoriales-Y-RAG.md#L46-L250` |
| IAM-10 | ¿Y con imagen o audio? VLM, audio, difusión | `Guides/IA/IA-Model/10-Multimodalidad-Y-Generacion-No-Textual.md#L45-L190` |
| IAM-11 | ¿Qué modelo elijo? Pesos abiertos, licencias, model card, familias, criterio, destilación | `Guides/IA/IA-Model/11-Panorama-Y-Ecosistema-Abierto.md#L46-L277` |

### §3.4 Rutas de lectura y grafo

**Ruta formativa** (`Guides/IA/IA-Model/IA-Model-Guide.md#L86-L117`), orden topológico del grafo:

```
M0 → M1 → 01 → 02 → 03 → 08 → 04 → 05 → 06 → 07 → 09 → 10 → 11
```

08 va temprano a propósito (depende sólo de 02 y 03 y deja servido el modelo del «paso 0»); 04 → 05
→ 06 → 07 es el ciclo de vida y se lee en bloque; 11 cierra siempre (único sumidero, capa
volátil); M3 no está en la fila: se consulta al primer laboratorio o a la primera cifra.

**Grafo de dependencias directas** (`Guides/IA/IA-Model/Cohesion-Global.md#L62-L135`):

| Núcleo | Depende de | Por qué |
|---|---|---|
| 01 | — | Punto de entrada |
| 02 | 01 | La atención opera sobre tokens y embeddings |
| 03 | 02 | Base/instruct presupone el decoder-only |
| 04 | 03 | Los pares instrucción→respuesta motivan los formatos de dataset |
| 05 | 04 | Preentrenar es consumir un corpus |
| 06 | 05 | El ajuste parte de un checkpoint |
| 07 | 03, 06 | Sin muestreo fijado no hay corridas comparables |
| 08 | 02, 03 | Parámetros y ventana dimensionan la memoria |
| 09 | 01, 08 | Embeddings de 01; servir por API, de 08 |
| 10 | 02, 03 | El VLM es un transformer con otro frente |
| 11 | 05–10 | Elegir modelo exige todo el recorrido |

Invariantes que debe conservar el mantenedor: **acíclico** (un ciclo se resuelve moviendo
contenido, no con una flecha) e **IAM-11 único sumidero**. M1 no es nodo: es apoyo permanente.

**Ruta de consulta** («estoy acá, qué leo», `Guides/IA/IA-Model/IA-Model-Guide.md#L119-L138`):

| Necesidad | Entrada | Apoyo |
|---|---|---|
| Elegir modelo (ESC-01) | 11 | 08 (memoria) |
| Montar y servir local (ESC-02) | 08 | 02, 03 |
| Responde mal o distinto cada vez | 03 | 07 |
| Preguntar a mis documentos (ESC-03) | 09 | 01, 08 |
| Adaptar a mi dominio (ESC-04) | 06 (abre con la decisión prompt / RAG / ajuste) | 04 |
| Evaluar o comparar (ESC-05) | 07 | 03 |
| Imagen o audio (ESC-06) | 10 | 02 |
| Integrar en una app (ESC-07) | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md` | — |
| Término dudoso | M1 §5–§6 | — |
| Una cifra no coincide con la web | 11 + M3 §6 (gana la web) | `last_review` |
| Un laboratorio no reproduce | M3 §3 y §4 | 08 |
| Por qué la guía está organizada así; dónde termina un núcleo | M2 (grafo, fronteras) | M3 §7 |

M2 completa el mapa con las **fronteras entre núcleos** (qué tema es de quién), las lecturas
declaradas del pedido y el procedimiento de mantenimiento del grafo
(`Guides/IA/IA-Model/Cohesion-Global.md#L169-L277`).

## §4 Mapa interno: `Claude-Guide/`

### §4.1 `General-Guide.md`: qué responde cada sección

Guía de estudio autocontenida; idea eje: **dónde se escribe una instrucción determina cuándo y con
qué fuerza se aplica** (`Guides/IA/Claude-Guide/General-Guide.md#L65-L79`). Marca cada afirmación
como `LEÍDO` (documentación oficial), `MEDIDO`, `PROPUESTA` (criterio propio), `SIN MEDIR` o
`ABIERTO` (`Guides/IA/Claude-Guide/General-Guide.md#L1-L11`).

| § | Pregunta que responde | Cita |
|---|---|---|
| 1.1 | ¿Es cosa del modelo, de la herramienta o de la práctica? (planos Claude / Claude Code / manejo) | `Guides/IA/Claude-Guide/General-Guide.md#L81-L106` |
| 1.2 | Marco propio: escenarios S1–S4, contextos C1–C4, actores | `Guides/IA/Claude-Guide/General-Guide.md#L108-L141` |
| 2 | ¿Cómo escribo una regla verificable? Ambigüedades típicas; ejemplo de la regla de imágenes; imágenes visibles en la vista previa | `Guides/IA/Claude-Guide/General-Guide.md#L145-L203` |
| 3 | ¿Regla, memoria, `CLAUDE.md`, hook, skill, agente, MCP o plugin? | `Guides/IA/Claude-Guide/General-Guide.md#L207-L235` |
| 4 | Memoria persistente: dónde vive, tipos `user`/`feedback`/`project`/`reference`, índice, ciclo, límites | `Guides/IA/Claude-Guide/General-Guide.md#L239-L341` |
| 4.7 | ¿Cuándo entra cada mecanismo al contexto y cuánto cuesta? | `Guides/IA/Claude-Guide/General-Guide.md#L343-L383` |
| 5 | Compactar `MEMORY.md` sin perder memorias; caso medido: 249 líneas y 32 KB → 155 líneas y 21,6 KB, mismos 245 enlaces (medir líneas **y** bytes) | `Guides/IA/Claude-Guide/General-Guide.md#L387-L411` |
| 6 | Carpetas de trabajo: memoria, scratchpad, carpeta compartida con `LEEME.md`, worktrees | `Guides/IA/Claude-Guide/General-Guide.md#L415-L438` |
| 7 | Agentes definidos: ubicación, campos, automejora, invocación, conocimientos | `Guides/IA/Claude-Guide/General-Guide.md#L442-L602` |
| 8 | Mapa de `~/.claude/` y del repo, precedencia de ajustes, scopes MCP, versionado, diagnóstico | `Guides/IA/Claude-Guide/General-Guide.md#L606-L719` |
| 9 | ¿Qué gana si memoria y prompt chocan? | `Guides/IA/Claude-Guide/General-Guide.md#L721-L779` |
| 10 | Recuperar conocimiento: escalera E0–E4, transportes, configuración MCP, metadatos, búsqueda, ingesta, selectividad por entorno, seguridad, diagnóstico | `Guides/IA/Claude-Guide/General-Guide.md#L781-L1069` |
| 11–12 | Glosario (28 términos) y fuentes oficiales (consultadas el 2026-11-13) | `Guides/IA/Claude-Guide/General-Guide.md#L1071-L1126` |

### §4.2 `Metodologias-Guide.md`

Compara cuatro maneras de que un agente trabaje **siguiendo una norma propia** y cierra con dos
casos; complementa a `General-Guide.md` (`Guides/IA/Claude-Guide/Metodologias-Guide.md#L1-L9`).

| Metodología | Responde a | Cuándo conviene | Cita |
|---|---|---|---|
| Citar rutas en el prompt | Todo, a mano | Prompts únicos, normas que cambian seguido, constancia exacta de la versión | `Guides/IA/Claude-Guide/Metodologias-Guide.md#L59-L86` |
| Skill | **Cómo** se hace | Norma reutilizable por tipo de tarea | `Guides/IA/Claude-Guide/Metodologias-Guide.md#L88-L132` |
| Agente definido | **Quién** lo hace | Rol con criterio propio que aprende (memoria) | `Guides/IA/Claude-Guide/Metodologias-Guide.md#L134-L180` |
| Servicio MCP | **De dónde** sale | Muchos conocimientos, varios hosts, filtro por entorno | `Guides/IA/Claude-Guide/Metodologias-Guide.md#L182-L228` |

Tabla comparativa (invocación, configuración, costo de contexto, otro host, aprende, versionado) en
`Guides/IA/Claude-Guide/Metodologias-Guide.md#L230-L254`: **no son excluyentes**; el agente es el
*quién*, la skill el *cómo* y el MCP el *de dónde*.

| Caso | Pedido | Recomendación | Cita |
|---|---|---|---|
| 1 | Guía de estudio con mesa de expertos | Sin recomendación: el mismo prompt escrito de cuatro formas; con skills, agentes o MCP el prompt sólo dice *qué* | `Guides/IA/Claude-Guide/Metodologias-Guide.md#L256-L272` |
| 2 | Sistema .NET con el estilo de un panel existente (capas: sistema de diseño → HTML → Blazor) | Agentes definidos (constructor y revisor) sobre una skill que fija orden y reglas | `Guides/IA/Claude-Guide/Metodologias-Guide.md#L274-L391` |

Cierra con 6 preguntas guía y glosario (`Guides/IA/Claude-Guide/Metodologias-Guide.md#L393-L432`).

### §4.3 `Fast-Guide.md`

Una nota: continuar solo al restablecerse el límite de uso (Claude Code v2.1.234 o posterior), por
`/config` o con `/config autoContinueAtUsageLimit=true` (`Guides/IA/Claude-Guide/Fast-Guide.md#L1-L7`); ver H-10.02.

## §5 Mapa interno: `SDD-Guide/`

### §5.1 Los tres niveles

`Guides/IA/SDD-Guide/Spec-Driven Development-SDD.md#L7-L65`, basado en Panaversity Agent Factory:

| Nivel | Idea | Cuándo |
|---|---|---|
| 1 · Spec-First | La spec guía la implementación y luego se descarta | Sesión única, prototipos, bugs puntuales |
| 2 · Spec-Anchored (estándar de equipo) | Spec y código vivos; el cambio de spec precede al de código | Equipo de 2+, compliance, mantenimiento 6+ meses |
| 3 · Spec-as-Source (experimental) | La spec es el artefacto; el código se regenera («specs idénticas no dan código idéntico») | CRUD repetitivo, código desechable, tests robustos |

Recomendación: empezar en Spec-First y migrar a Spec-Anchored con equipo u horizonte largo.

### §5.2 Metodología de prompting colaborativo Claude ↔ Copilot

Versión 1.0, 2026-04-06, «Activo», validada en el Motor DSL (.NET/MAUI, 12 secciones
documentales; cifras de casos de uso y tests declaradas por el documento, sin verificar)
(`Guides/IA/SDD-Guide/Metodologia-Prompting-SDD-Guide.md#L1-L20`).

| Rol | Qué hace | Cita |
|---|---|---|
| Claude | Arquitecto de prompts y estratega documental; proyecto persistente con knowledge base; no modifica archivos del repo, diseña las instrucciones | `Guides/IA/SDD-Guide/Metodologia-Prompting-SDD-Guide.md#L22-L47` |
| Copilot | Ejecutor en el IDE con acceso al filesystem; sigue la lectura prescrita | `Guides/IA/SDD-Guide/Metodologia-Prompting-SDD-Guide.md#L48-L59` |
| Humano | Orquesta, copia prompts, revisa y aprueba | `Guides/IA/SDD-Guide/Metodologia-Prompting-SDD-Guide.md#L60-L70` |

```
1 Contextualización → 2 Definición de la idea → 3 Prompt especializado (Claude→Copilot)
   → 4 Ejecución y revisión humana → 5 Prompt de coherencia → 6 Refinamiento ─┐
   ↑──────────────────────────────────────────────────────────────────────────┘
```

| § | Qué responde | Cita |
|---|---|---|
| 4 | Las 6 fases, cada una con prompt típico y tabla de caracterización | `Guides/IA/SDD-Guide/Metodologia-Prompting-SDD-Guide.md#L72-L310` |
| 5 | 7 patrones: lectura antes de acción · uno a la vez con confirmación · diagnóstico antes de plan · corrección de desvío · decisión de arquitectura embebida · verificación y deploy · coherencia pre-cambio | `Guides/IA/SDD-Guide/Metodologia-Prompting-SDD-Guide.md#L312-L423` |
| 6–7 | 13 especialidades AG-ROOT…AG-11, flujo de trazabilidad, secciones `00…11` de `/docs/` | `Guides/IA/SDD-Guide/Metodologia-Prompting-SDD-Guide.md#L425-L498` |
| 8 | Ejemplo completo del concepto al sprint | `Guides/IA/SDD-Guide/Metodologia-Prompting-SDD-Guide.md#L500-L565` |
| 9 | Anti-patrones | `Guides/IA/SDD-Guide/Metodologia-Prompting-SDD-Guide.md#L567-L579` |
| 10 | Adaptación a otro proyecto (no todas las secciones; coherencia cada 2–3 sprints) | `Guides/IA/SDD-Guide/Metodologia-Prompting-SDD-Guide.md#L581-L595` |
| 12 | Cadena de trazabilidad | `Guides/IA/SDD-Guide/Metodologia-Prompting-SDD-Guide.md#L642-L661` |

**Cadena de trazabilidad**: Visión (`00`) → NB-xx (`01`) → CU-xx → RN-xx (`02`) → ADR (`05`) →
US-xx → BT-xx (`06`) → TK-xx (`07`) → casos de prueba (`08`) → pipeline (`09`).

**Anti-patrones**: mega-prompt inicial · aprobar sin revisar · Copilot sin lectura previa ·
sesiones largas (máx. 2–3 casos de uso) · Claude sin ver la salida de Copilot · mezclar lectura y
escritura en interfaces de proveedor · prompt sin `dotnet build`/`dotnet test` final.

`Secciones-Disciplinas-Especialidades-Tables.md` repite las tablas de §6–§7 (resumen por sección,
especialidades, flujo de trazabilidad, mapeo agente → documentación): 43 filas de tabla en cada uno,
17 idénticas y el resto con diferencias de negritas o de redacción (`comm` de las filas).

## §6 Mapa interno: `references/`

### §6.1 Catálogo de especialidades AG-xx

Índice en `Guides/IA/references/agentes-especialidades/README.md#L25-L41`; carpeta `docs/` del
proyecto de origen que gestiona cada una (coincide con la línea 3 de cada ficha). Perfiles
abreviados: el título completo de varias fichas es doble (p. ej. AG-00 «Product Manager / Analista
de Negocio», AG-10 «Technical Writer / Developer Advocate»):

| ID | Perfil | Carpeta | Artefactos |
|---|---|---|---|
| AG-ROOT | Arquitecto de Soluciones Senior | `docs/README.md` | Árbol documental, coherencia cruzada |
| AG-00 | Product Manager | `00_contexto/` | Visión, alcance, roadmap, acuerdo de equipo |
| AG-01 | Analista de Negocio Senior | `01_necesidades_negocio/` | NB-xx, criterios de éxito |
| AG-02 | Analista Funcional | `02_especificacion_funcional/` | CU-xx, RN-xx, DSL, modelo conceptual |
| AG-03 | Especialista DX | `03_ux-ui/` | Experiencia del desarrollador |
| AG-04 | Ingeniero de Prompts | `04_prompts_ai/` | System prompt, guardrails, few-shot, evaluación |
| AG-05 | Arquitecto de Software Senior | `05_arquitectura_tecnica/` | ADR, contratos, pipeline |
| AG-06 | Scrum Master / Agile Coach | `06_backlog-tecnico/` | Backlog, US-xx, BT-xx |
| AG-07 | Gestión de Proyectos Ágiles | `07_plan-sprint/` | Planes de sprint, TK-xx |
| AG-08 | Ingeniero QA / SDET | `08_calidad_y_pruebas/` | Estrategia, DoD, cobertura, quality gates |
| AG-09 | Ingeniero DevOps | `09_devops/` | CI/CD, SemVer, NuGet |
| AG-10 | Technical Writer | `10_developer_guide/` | Guías de integración, tutoriales |
| AG-11 | Developer Advocate | `11_examples/` | Apps de referencia ejecutables |

**Estructura fija de cada ficha**: §1 ¿Qué es? · §2 Tareas · §3 Especificaciones que produce ·
§4 Criterios de calidad · §5 Preguntas guía · §6 Plantilla base · §7 Anti-patrones (ejemplo:
`Guides/IA/references/agentes-especialidades/AG-04-ingeniero-prompts.md#L1-L12`). La plantilla de
§6 va embebida con sus propios `#`/`##`, de modo que `grep '^#'` da encabezados falsos.

**Uso y orden** (`Guides/IA/references/agentes-especialidades/README.md#L45-L74`): leer la ficha
antes de escribir, usar la plantilla, aplicar §4 como lista de control al revisar y lanzar el
prompt maestro al refinar. Orden: AG-00 → 01 → 02 → (03 + 04) → 05 → 06 → 07 → 08 → 09 → 10 → 11
→ AG-ROOT.

### §6.2 Prompts de refinamiento

| Archivo | Contenido | Subagentes |
|---|---|---|
| `agentes-refinamiento-docs.md` | §1 caracterización · §2 competencias y criterios por agente · §3 prompt maestro · §4 uso completo y parcial · §5 control de cambios | 12 «sub-agentes» numerados 1–12 |
| `prompt_refinanmiento.md` | El mismo prompt «listo para ejecutar», con consolidación ampliada | `SA-01…SA-12` |

Reglas comunes (`Guides/IA/references/refinamiento_docs/agentes-refinamiento-docs.md#L346-L358`):
**no modificar archivos**, sólo analizar y reportar; español y Markdown; cada subagente entrega
hallazgos (ID · severidad Alta/Media/Baja · archivo · descripción), propuestas y evaluación 1–10 en
completitud, coherencia y calidad; verificar kebab-case con sufijo `_v1.0.md`, enlaces internos y
contradicciones. La consolidación agrega tablero de salud, top 10, plan por impacto/esfuerzo y
dependencias entre hallazgos (`Guides/IA/references/refinamiento_docs/agentes-refinamiento-docs.md#L460-L471`).

Correspondencia SA ↔ AG (`Guides/IA/references/refinamiento_docs/prompt_refinanmiento.md#L35-L150`):
SA-01 = AG-ROOT, SA-02 = AG-00 … SA-11 = AG-09 y **SA-12 = AG-10 + AG-11** (los ejemplos no tienen
subagente propio). Por eso `SA-03` es el Analista de Negocio (AG-01), no AG-03.

**Nota suelta**: `Guides/IA/references/notas/tools.md#L1-L8` son atajos de vista previa Markdown
en VS Code (`Ctrl+K V`, `Ctrl+Shift+V`); no es material de IA.

## §7 Conceptos y decisiones clave

| Concepto o decisión | Qué dice la fuente | Cita |
|---|---|---|
| Temático autocontenido y no-delta | Prerrequisitos declarados al abrir («Antes de leer»); nunca exige una versión anterior de sí mismo | `Guides/IA/IA-Model/Cohesion-Global.md#L137-L168` |
| Dueño único de laboratorio | Cada ejemplo operable existe una vez; los demás enlazan | `Guides/IA/IA-Model/Cohesion-Global.md#L194-L224` |
| Reglamento de M3 (detalle, ver 14) | Ejemplo operable (entorno + versiones fijadas + salida esperada) o `[ilustrativo]`, nunca ambiguo; toda cifra medida con su bloque «protocolo»; intuición antes que fórmula y 350–700 líneas por temático; las cifras de modelos concretos viven sólo en 11 (capa volátil) | `Guides/IA/IA-Model/Convenciones.md#L142-L298` |
| Banco y paso 0 | El banco va siempre parametrizado (`$OLLAMA_HOST`, nunca la dirección de un equipo); todo laboratorio contra él empieza por el paso 0 (`curl` a `/api/tags`); `entorno_validado` del frontmatter dice motor, modelo, CTX y fecha de la corrida | `Guides/IA/IA-Model/Convenciones.md#L157-L192` |
| Ollama no entrena | El ajuste vive en Hugging Face (PEFT + TRL) y viaja: LoRA → fusión → GGUF → `ollama create` → banco | `Guides/IA/IA-Model/06-Ajuste-Fino-Y-Alineacion.md#L146-L172` |
| `C ≈ 6·N·D` | Cómputo de entrenar un transformer: 6 FLOPs por parámetro por token | `Guides/IA/IA-Model/05-Preentrenamiento-Y-Leyes-De-Escala.md#L137-L150` |
| Cuantización | Bytes de pesos ≈ parámetros × bpw / 8; calcular antes de descargar | `Guides/IA/IA-Model/08-Inferencia-Local.md#L142-L178` |
| Eval propio | 10–50 casos reales, métrica fijada antes, protocolo con digest; batería de regresión | `Guides/IA/IA-Model/07-Evaluacion-Y-Metricas.md#L261-L303` |
| Pesos abiertos ≠ open source | Primero hay pesos descargables; qué se puede hacer es la pregunta de la licencia | `Guides/IA/IA-Model/11-Panorama-Y-Ecosistema-Abierto.md#L74-L109` |
| Criterio de selección | Orden fijo por costo: licencia → cabe en el hardware → preselección por *model card* → eval propio; umbral fijado **antes** de medir; registrar etiqueta, digest y fecha | `Guides/IA/IA-Model/11-Panorama-Y-Ecosistema-Abierto.md#L226-L254` |
| Pipeline RAG | Ingesta (troceo, embeddings, índice) y consulta (mismo modelo de embeddings, top-k) | `Guides/IA/IA-Model/09-Bases-Vectoriales-Y-RAG.md#L168-L220` |
| Dónde fijar un comportamiento | Siempre y sin excepción → hook; preferencia con criterio → memoria; propio de la tarea → prompt; norma extensa de un rol → skill precargada; cuerpo grande → MCP | `Guides/IA/Claude-Guide/General-Guide.md#L207-L235` |
| Límite del índice de memoria | Se cargan las primeras 200 líneas o 25 KB de `MEMORY.md` (también en la documentación oficial) | `Guides/IA/Claude-Guide/General-Guide.md#L334-L341` |
| Memoria y conocimiento son distintos | La memoria la escribe el agente; el conocimiento es norma curada y se conecta por cita, skill precargada o MCP | `Guides/IA/Claude-Guide/General-Guide.md#L548-L604` |
| Precedencia citado > recuperado (`PROPUESTA`) | Verbos *aplicar* (norma), *leer* (indexado), *consultar* (búsqueda) | `Guides/IA/Claude-Guide/General-Guide.md#L548-L604` |
| Convivencia de reglas | No hay motor de precedencia: decide el modelo; declarar la precedencia por escrito y llevar lo crítico a hooks | `Guides/IA/Claude-Guide/General-Guide.md#L721-L753` |
| Escalera E0–E4 (`PROPUESTA`) | Ruta → plugin → MCP stdio con FTS → MCP por HTTP → híbrida; se sube por condición medible | `Guides/IA/Claude-Guide/General-Guide.md#L802-L836` |
| Transporte | stdio local o Streamable HTTP; SSE marcado como obsoleto | `Guides/IA/Claude-Guide/General-Guide.md#L838-L853` |
| Secretos en `.mcp.json` | Se versiona `${VAR}`; con `claude mcp add` el shell expande y queda guardado el valor | `Guides/IA/Claude-Guide/General-Guide.md#L855-L915` |
| Contrato de metadatos (`PROPUESTA`) | Toda respuesta trae alias, versión, repo, ruta, sha, fecha de indexado, visibilidad, perfiles y secciones devueltas; sin `sha` ni fecha no es verificable | `Guides/IA/Claude-Guide/General-Guide.md#L917-L935` |
| Medir antes de lo semántico | ~30 consultas reales, recall@5 y MRR contra un umbral fijado antes; RRF para fusionar | `Guides/IA/Claude-Guide/General-Guide.md#L937-L974` |
| Git es la fuente de verdad | El índice se regenera; push desde CI o pull desde el servidor | `Guides/IA/Claude-Guide/General-Guide.md#L976-L999` |
| Selectividad por entorno (`PROPUESTA`) | Filtrar por perfil y visibilidad antes de rankear; desde un repo público no se devuelve conocimiento privado, y eso lo decide el servidor | `Guides/IA/Claude-Guide/General-Guide.md#L1001-L1011` |
| Seguridad | La red privada no es autenticación; lo que devuelve una tool es dato, no instrucción | `Guides/IA/Claude-Guide/General-Guide.md#L1012-L1025` |
| SDD nivel 2 | El cambio de spec precede al de código | `Guides/IA/SDD-Guide/Spec-Driven Development-SDD.md#L26-L36` |

## §8 Laboratorios y ejemplos

### §8.1 Laboratorios de `IA-Model/` (dueño único, `Guides/IA/IA-Model/Cohesion-Global.md#L194-L224`)

| Dueño | Laboratorios | Dónde |
|---|---|---|
| IAM-01 | Ejemplos 1–3: tokens reales, tokens vs palabras, coseno a mano | `Guides/IA/IA-Model/01-Representacion-Del-Lenguaje.md#L248-L449` |
| IAM-02 | Lab 1 atención en numpy; Lab 2 `ollama show` | `Guides/IA/IA-Model/02-Arquitectura-Transformer.md#L280-L513` |
| IAM-03 | 03-A base vs instruct y muestreo; 03-B zero vs few-shot; 03-C streaming | `Guides/IA/IA-Model/03-Del-Modelo-Base-Al-Asistente.md#L259-L613` |
| IAM-04 | Validar dataset; deduplicación exacta; casi-duplicados y contaminación por n-gramas | `Guides/IA/IA-Model/04-Datos-Y-Corpus.md#L202-L500` |
| IAM-05 | L1 modelo juguete en CPU; L2 la cuenta `C ≈ 6·N·D` | `Guides/IA/IA-Model/05-Preentrenamiento-Y-Leyes-De-Escala.md#L229-L507` |
| IAM-06 | 6.A dataset SFT; 6.B receta LoRA de HF al banco; DPO [ilustrativo] | `Guides/IA/IA-Model/06-Ajuste-Fino-Y-Alineacion.md#L222-L681` |
| IAM-07 | 07-A mini-eval propio con protocolo; 07-B LLM-juez contrastado | `Guides/IA/IA-Model/07-Evaluacion-Y-Metricas.md#L332-L712` |
| IAM-08 | 08-A montar y servir (paso 0); 08-B tokens/s; 08-C estimar memoria | `Guides/IA/IA-Model/08-Inferencia-Local.md#L276-L624` |
| IAM-09 | Embeddings y ranking; mini-RAG sin framework; chunking a dos tamaños | `Guides/IA/IA-Model/09-Bases-Vectoriales-Y-RAG.md#L303-L732` |
| IAM-10 | 10-A describir imagen sembrada; 10-B alucinación con imagen; difusión [ilustrativo] | `Guides/IA/IA-Model/10-Multimodalidad-Y-Generacion-No-Textual.md#L216-L474` |
| IAM-11 | 11.A model card real; 11.B decisión guiada con la tabla | `Guides/IA/IA-Model/11-Panorama-Y-Ecosistema-Abierto.md#L307-L476` |

**Cómo se usan**: todo laboratorio que pegue contra el banco empieza por el **paso 0** (verificar
el acceso) de `Guides/IA/IA-Model/08-Inferencia-Local.md#L287-L436`; se declaran reproducibles en
CTX-01 o marcan su contexto. Estado de las deudas (`CHANGELOG.md#L70-L82`): el tramo final del 6.B
se sirvió de verdad el 2026-11-10 (la corrida completa de entrenamiento se cortó por costo medido y
rige la reducida); la revisión del modelo de embeddings de IAM-09 quedó fijada en los bloques
«Protocolo de la cifra». `entorno_validado` de IAM-06 dice «sí» con esas salvedades
(`Guides/IA/IA-Model/06-Ajuste-Fino-Y-Alineacion.md#L1-L13`).

### §8.2 Ejemplos de las otras familias

| Ejemplo | Para qué | Cita |
|---|---|---|
| Regla de imágenes, original vs precisa | Ver cómo una regla ambigua se vuelve verificable | `Guides/IA/Claude-Guide/General-Guide.md#L164-L185` |
| Agente `verificador-evidencia` | Definición mínima de un agente con `memory: project` | `Guides/IA/Claude-Guide/General-Guide.md#L444-L478` |
| `.mcp.json` stdio, remoto y de plugin | Configuración con `${VAR}` y `${CLAUDE_PLUGIN_ROOT}` | `Guides/IA/Claude-Guide/General-Guide.md#L855-L915` |
| Del concepto al sprint (Motor DSL) | El ciclo de 6 fases aplicado | `Guides/IA/SDD-Guide/Metodologia-Prompting-SDD-Guide.md#L500-L565` |
| Plantilla de documento de prompt | Few-shot, guardrails, evaluación (AG-04) | `Guides/IA/references/agentes-especialidades/AG-04-ingeniero-prompts.md#L130-L235` |

## §9 Relaciones con otros índices

| Desde | Hacia | Naturaleza |
|---|---|---|
| ESC-07 de IAM-M1 y ruta de consulta de M0 | La guía de integración .NET (ver 09) | Se referencia, no se duplica; enlace comprobado |
| IAM-09 (RAG) y `General-Guide` §10 (búsqueda léxica/semántica, embeddings fijados por versión) | Entre sí y con la capa de IA .NET (ver 09) | Mismo tema en dos planos: teoría de RAG y servicio MCP de conocimiento; no se enlazan entre sí (`grep` sin resultados en ambos sentidos) |
| `SDD-Guide/` | `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/95-Transversales/Spec-Driven-Development.md` (`DOC-SDD`, 524 líneas, `vigente`; ver 01) | Dos tratamientos de SDD sin enlace mutuo: el de 01 cita prácticas verificables y marca su criterio propio; éste es el método de un proyecto concreto |
| `SDD-Guide/` | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/95-Transversales/Spec-Driven-Development.md` (`TEM-SDD`, 452 líneas; ver 04) y `TEM-07-Marco-SDD.md` del sistema documentador (ver 12) | Otras dos piezas sobre SDD: el contrato OpenAPI como especificación y la traza de la documentación a un marco SDD |
| AG-xx, SDD y refinamiento | `Guides/Despliegue/DevOps-Guide/plan-mejoras-devops_v1.0.md` (ver 08) | La nombra como «convenciones internas» bajo `/devs/agentes-especialidades/`, `/devs/metodologia-sdd/` y `/devs/refinamiento_docs/`, rutas que no existen en el repo (H-10.14) |
| AG-03, AG-06, AG-07 | UX y Scrum/Jira (ver 11) | Mismas disciplinas del proyecto de origen |
| AG-05 (ADR, C4) | Arquitectura .NET (ver 05) | Perfil, no contenido |
| AG-08 (estrategia, DoD) | Testing (ver 07) | Perfil, no contenido |
| AG-09 (CI/CD, SemVer, NuGet) | Ramas, CI/CD y DevOps (ver 08) | Perfil, no contenido |
| AG-10 y prompts de refinamiento | Documentación técnica (ver 01) y sistema documentador (ver 12) | Revisión documental por especialidad |
| `General-Guide` §10 (conocimientos, indexados, perfiles) y `Metodologias-Guide` | Sistema documentador (ver 12) y convenciones (ver 14) | Usa `Knowledge-*.md` y *Profiles* sin enlazar a una norma concreta del repo |
| Frontmatter `doc_id`/`traces`, prefijos `IAM-`, `AG-`, `SA-` | Convenciones y glosario (ver 14) | Lo transversal va allá |
| `CHANGELOG.md` | `IA-Model/` | Entradas 2026-11-07 (alta) y 2026-11-10 (PD-01/PD-02); `Claude-Guide/` sin entrada |

Fuera de `Guides/IA/`, sólo `CHANGELOG.md` nombra estas carpetas por su ruta real (`grep -rl` sobre
`*.md`); el plan de DevOps las nombra con rutas viejas. La sigla SDD aparece además en `AGENTS.md`
(allí `SDD-B` es el alias de un servicio, no la metodología) y en las guías de documentación
técnica, de API y del sistema documentador.

## §10 Hallazgos del dominio

| ID | Hallazgo | Evidencia y cómo se comprobó |
|---|---|---|
| H-10.01 | `Claude-Guide/` (PR #78, ee8228e) **no tiene entrada en `CHANGELOG.md`**, a diferencia de `IA-Model/` | `grep -in claude CHANGELOG.md` sin resultados; entradas de IA-Model en `CHANGELOG.md#L70-L92` |
| H-10.02 | `Fast-Guide.md` indica `/config autoContinueAtUsageLimit=true`, pero la documentación oficial dice que la forma `key=value` **no puede volver a encenderla** (sólo apagarla); la continuación automática ya viene encendida en sesiones interactivas con suscripción de claude.ai. Versión v2.1.234 confirmada | `Guides/IA/Claude-Guide/Fast-Guide.md#L1-L7`; página oficial abierta (ver Fuentes) |
| H-10.03 | **3 enlaces relativos rotos que se ven como enlace**: 2 en el README del catálogo, que apunta a `../agentes-refinamiento-docs.md` (real: `../refinamiento_docs/agentes-refinamiento-docs.md`), y 1 en AG-07 (ruta `../08_calidad_y_pruebas/…` del proyecto de origen). Otros 32 destinos inexistentes son ejemplos dentro de bloques de código o de código en línea (plantillas de AG-ROOT, AG-01, 07, 10, 11 y 6 marcadores ilustrativos de `General-Guide`) y no se renderizan como enlace | Script que resuelve cada `](ruta)` relativo contra la copia de ed622b1 (441 enlaces), con cercas de código según CommonMark (una cerca con info string no cierra) y revisión a mano del código en línea; `Guides/IA/references/agentes-especialidades/README.md#L1-L8`, `Guides/IA/references/agentes-especialidades/README.md#L74-L74`, `Guides/IA/references/agentes-especialidades/AG-07-gestion-proyectos-agiles.md#L110-L110` |
| H-10.04 | El prompt maestro dice «13 subcarpetas temáticas» y su variante «12 secciones (00 a 11)» | `Guides/IA/references/refinamiento_docs/agentes-refinamiento-docs.md#L342-L342`; `Guides/IA/references/refinamiento_docs/prompt_refinanmiento.md#L10-L11` |
| H-10.05 | `prompt_refinanmiento.md` arranca con un resto de chat («Basándome en el documento de agentes…») y su nombre tiene errata | `Guides/IA/references/refinamiento_docs/prompt_refinanmiento.md#L1-L3` |
| H-10.06 | Dos numeraciones de subagentes: `SA-03` es AG-01; `SA-12` cubre AG-10 y AG-11 | `Guides/IA/references/refinamiento_docs/prompt_refinanmiento.md#L35-L150` |
| H-10.07 | `IA-Model/` nombra la integración .NET como «guía 16 del repositorio» en 11 líneas de 10 piezas, sin enlace (M0 sí enlaza por ruta) | `grep -rn 'guía 16'`; p. ej. `Guides/IA/IA-Model/Marco-De-Referencia.md#L65-L65` |
| H-10.08 | Cinco temáticos superan las 700 líneas de su propio contrato (`IAM-03`: 745, `IAM-06`: 819, `IAM-07`: 874, `IAM-08`: 759, `IAM-09`: 877); los cinco declaran el apartamiento | `Guides/IA/IA-Model/Convenciones.md#L245-L249`; `grep -n 'Apartamiento declarado'` |
| H-10.09 | Encabezados `#` dentro de bloques de código engañan a `grep '^#'`: plantilla embebida en `Convenciones.md`, `## Proyecto X` y `## Solicitudes` en `General-Guide`, plantillas de las fichas AG (AG-04 muestra dos «## 7») | `Guides/IA/IA-Model/Convenciones.md#L328-L358`; `Guides/IA/Claude-Guide/General-Guide.md#L402-L406` |
| H-10.10 | `General-Guide` cita dos dominios oficiales: `docs.claude.com` en el cuerpo y `code.claude.com` en §12; la marca `MEDIDO` sólo aparece en la leyenda (las mediciones se dicen en prosa) | `Guides/IA/Claude-Guide/General-Guide.md#L1106-L1126`; `grep -c` de marcas |
| H-10.11 | Abreviaturas de carpetas distintas dentro del mismo documento SDD: §7 usa `06_backlog-tecnico/`, §12 `06_backlog`, `02_especificacion`, `08_calidad` | `Guides/IA/SDD-Guide/Metodologia-Prompting-SDD-Guide.md#L642-L661` |
| H-10.12 | Archivos sin título ni contexto: `References.md` (3 URL), `notas/tools.md` (nota de VS Code bajo IA), `Fast-Guide.md` (sin H1, comando fuera de bloque de código) | `Guides/IA/SDD-Guide/References.md#L1-L6`; `Guides/IA/references/notas/tools.md#L1-L8` |
| H-10.13 | Referencias a un expediente externo (expediente 0001, folios 011, 021–023) que vive en el repo de documentación, no en éste | `Guides/IA/IA-Model/IA-Model-Guide.md#L14-L28`; `CHANGELOG.md#L80-L82` |
| H-10.14 | El plan de mejoras de DevOps nombra este material como «convenciones internas» en `/devs/agentes-especialidades/`, `/devs/metodologia-sdd/` y `/devs/refinamiento_docs/`, rutas que no existen; hoy viven en `Guides/IA/references/` y `Guides/IA/SDD-Guide/` | `Guides/Despliegue/DevOps-Guide/plan-mejoras-devops_v1.0.md#L369-L369`; `ls` sin resultado |
| H-10.15 | AG-ROOT abre una cerca de código con info `text` dentro de su plantilla (cerca con info `markdown`), ambas de tres comillas invertidas: el bloque se cierra recién en la línea 175 y la estructura interna queda ambigua para herramientas que no siguen CommonMark (un `grep` ingenuo toma la plantilla como texto normal) | `Guides/IA/references/agentes-especialidades/AG-ROOT-arquitecto-soluciones.md#L113-L179` |

Resuelto desde la ia-db anterior: el directorio `Claude-Guide.md/` (con extensión) ya no existe.

## §11 Para la pregunta X, leé la fuente Y

| Pregunta | Fuente |
|---|---|
| ¿Por dónde empiezo a estudiar modelos de IA? | `Guides/IA/IA-Model/IA-Model-Guide.md#L86-L117` |
| ¿Qué es un token o un embedding? | `Guides/IA/IA-Model/01-Representacion-Del-Lenguaje.md#L69-L133` |
| ¿Cómo funciona la atención? | `Guides/IA/IA-Model/02-Arquitectura-Transformer.md#L71-L103` |
| ¿Por qué el mismo prompt da respuestas distintas? | `Guides/IA/IA-Model/03-Del-Modelo-Base-Al-Asistente.md#L133-L163` |
| ¿Cómo limpio y deduplico un dataset? | `Guides/IA/IA-Model/04-Datos-Y-Corpus.md#L97-L151` |
| ¿Cuánto cómputo lleva entrenar? | `Guides/IA/IA-Model/05-Preentrenamiento-Y-Leyes-De-Escala.md#L137-L189` |
| ¿LoRA, QLoRA, DPO? ¿Cómo llevo el ajuste a Ollama? | `Guides/IA/IA-Model/06-Ajuste-Fino-Y-Alineacion.md#L87-L172` |
| ¿Cómo armo un eval propio? | `Guides/IA/IA-Model/07-Evaluacion-Y-Metricas.md#L261-L303` |
| ¿Entra este modelo en mi RAM? | `Guides/IA/IA-Model/08-Inferencia-Local.md#L142-L224` |
| ¿Cómo armo un RAG y lo diagnostico? | `Guides/IA/IA-Model/09-Bases-Vectoriales-Y-RAG.md#L168-L250` |
| ¿Qué cambia con imagen o audio? | `Guides/IA/IA-Model/10-Multimodalidad-Y-Generacion-No-Textual.md#L70-L178` |
| ¿Qué licencia tiene y qué modelo elijo? | `Guides/IA/IA-Model/11-Panorama-Y-Ecosistema-Abierto.md#L110-L254` |
| ¿Qué escenario, contexto o actor es ESC-xx/CTX-xx/ACT-xx? | `Guides/IA/IA-Model/Marco-De-Referencia.md#L52-L115` |
| ¿Cómo debe quedar un laboratorio o una cifra? | `Guides/IA/IA-Model/Convenciones.md#L142-L225` |
| ¿Cómo compruebo que el banco responde antes de un laboratorio (paso 0)? | `Guides/IA/IA-Model/Convenciones.md#L173-L192`; completo en `Guides/IA/IA-Model/08-Inferencia-Local.md#L287-L436` |
| ¿Dónde pongo una regla para Claude Code? | `Guides/IA/Claude-Guide/General-Guide.md#L207-L235` |
| ¿Cómo funciona la memoria y por qué no ve una memoria? | `Guides/IA/Claude-Guide/General-Guide.md#L239-L341` |
| ¿Cómo achico `MEMORY.md`? | `Guides/IA/Claude-Guide/General-Guide.md#L387-L411` |
| ¿Cómo defino e invoco un agente reutilizable? | `Guides/IA/Claude-Guide/General-Guide.md#L442-L546` |
| ¿Qué gana si la memoria y el prompt chocan? | `Guides/IA/Claude-Guide/General-Guide.md#L721-L779` |
| ¿Cómo configuro un servidor MCP sin versionar el token? | `Guides/IA/Claude-Guide/General-Guide.md#L855-L915` |
| ¿Cuándo paso de citar rutas a un servicio de conocimiento? | `Guides/IA/Claude-Guide/General-Guide.md#L802-L836` |
| ¿Qué conocimiento puede devolver un servicio según el repo o el entorno? | `Guides/IA/Claude-Guide/General-Guide.md#L1001-L1025` |
| ¿Hace falta búsqueda semántica? ¿Cómo lo mido? | `Guides/IA/Claude-Guide/General-Guide.md#L937-L974` |
| ¿Skill, agente definido o MCP? | `Guides/IA/Claude-Guide/Metodologias-Guide.md#L230-L254` |
| ¿Qué nivel de SDD me conviene? | `Guides/IA/SDD-Guide/Spec-Driven Development-SDD.md#L55-L65` |
| ¿Cómo reparto el trabajo entre Claude y Copilot? | `Guides/IA/SDD-Guide/Metodologia-Prompting-SDD-Guide.md#L72-L310` |
| ¿Qué revisa cada especialidad y con qué criterios? | Ficha `AG-xx` §4 en `Guides/IA/references/agentes-especialidades/`; resumen en `Guides/IA/references/refinamiento_docs/agentes-refinamiento-docs.md#L33-L329` |
| ¿Cómo lanzo una revisión multiagente de `docs/`? | `Guides/IA/references/refinamiento_docs/agentes-refinamiento-docs.md#L330-L506` |

## Fuentes

`Guides/IA/IA-Model/**`, `Guides/IA/SDD-Guide/**`, `Guides/IA/references/**`, `Guides/IA/Claude-Guide/**`, `Guides/IA/*.md`

- Frontmatter de las 15 piezas de `IA-Model/`; encabezados (`grep -n '^#'`, filtrando bloques de
  código) e índices internos de los 40 archivos; extractos citados arriba.
- `CHANGELOG.md` (entradas 2026-11-07 y 2026-11-10); commits 82b2fe1, 38d41ec, 0a42e44, ee8228e.
- `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/95-Transversales/Spec-Driven-Development.md`
  (sólo encabezado y `grep`, para la relación de §9).
- Comprobación de enlaces: script propio que resuelve cada enlace relativo contra la copia de
  ed622b1, con cercas de código según CommonMark; `wc -l` del inventario de la etapa 0; `diff` de
  tablas entre `tabla-caracterizacion-agentes.md` y el prompt maestro, y entre las dos piezas SDD;
  `git log --follow` para el origen de SDD y `references/`.
- Documentación oficial de Claude Code, abierta el 2026-12-10 para H-10.02 y §7:
  <https://code.claude.com/docs/en/interactive-mode#wait-for-a-usage-limit-to-reset> («Automatic
  continue is on by default in interactive sessions signed in with a claude.ai subscription.
  Requires Claude Code v2.1.234 or later»; «`/config autoContinueAtUsageLimit=false` also works […]
  but the `key=value` form can't turn it back on»); <https://code.claude.com/docs/en/memory#how-it-works>
  («the first 200 lines or 25KB of `MEMORY.md`, whichever comes first, load at session start»).
- Base de partida: índice 10 de la ia-db 2.x (re-verificado; no se trasladó ninguna cifra sin medir).
