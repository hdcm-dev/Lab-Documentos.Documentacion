# 09 · IA Layer .NET

> **Propósito**: destilar la familia `Dot-Net-Integration-AI-Layer-Guide` (el libro de integración de una capa de IA en .NET, el libro de diseño conversacional, los 17 ejemplos compilables, la demo MovilidadUrbana.Asistente, el arnés, las compuertas y la lámina LD-01) para que un agente responda las preguntas del dominio y sepa qué archivo abrir.
> **Fuente primaria**: `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md` y `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md`; el código, en `Examples/` y `Demos/` de la misma carpeta.
> **Vigencia**: ia-db 3.0 · Lab-Documentos main ed622b1 (2026-12-09) · generado 2026-12-10.
> **Convención**: en la prosa, «la carpeta» es `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/`; las citas llevan siempre la ruta completa. Nada se ejecutó: las cifras de corridas son las que declara la fuente.

## §1 En una pantalla

| Pregunta | Respuesta corta | Dónde |
|---|---|---|
| ¿Qué es la familia? | Un libro de estudio (GUIA-NET-IA 1.2.0, vigente, 2026-11-11) para sumar una capa de IA a una app .NET 10 que ya existe, más un libro hermano de diseño conversacional (GUIA-DISENO-CONVERSACIONAL 1.6.0, vigente, 2026-11-15) | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L1-L19`, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L1-L18` |
| ¿Sobre qué caso? | Movilidad Urbana: ABM de localidades y encuesta de movilidad, copiado de Lab-E2E.WebBlazor en el commit `8fb4c3a` | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L133-L133`, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L3145-L3145`, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/README.md#L137-L151` |
| ¿Qué enseña? | 10 principios (P-1…P-10), dos escaleras (conocimiento y agencia), 13 ADR, 17 ejemplos y una demo de 6 pasos (PD-1…PD-6) | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L196-L216`, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L790-L839` |
| ¿Con qué stack? | `Microsoft.Extensions.AI` 10.11.0 como base, Microsoft Agent Framework 1.26.0 para workflows y agentes, ModelContextProtocol 2.3.0, OllamaSharp 5.5.0; SK 1.81.0 sólo para migrar | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/Directory.Packages.props#L16-L72`, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L2327-L2335` |
| ¿Contra qué modelo? | Ollama local: chat `qwen3.5:4b`, embeddings `qwen3-embedding:0.6b`, `num_ctx` 8192, todo por variable; sin servidor, todo corre con `--fake` | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/_Comun/MovilidadUrbana.Asistente.Comun/AI/ConfiguracionDelModelo.cs#L25-L75` |
| ¿Cómo se verifica? | Arnés `tools/verificar.sh` (Docker + SDK 10.0, turnos por recurso) y compuertas AC-6…AC-9 y R-PRIV; en la demo, AC-5 (prueba de arquitectura) y AC-10 (`diff-base.sh`); ningún workflow de CI del repo lo corre | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/README.md#L20-L36` |
| ¿Qué fija el frontmatter? | Integración: `tope_palabras` 60000, `sdk_validado` .NET SDK 10.0.403 en `mcr.microsoft.com/dotnet/sdk:10.0`, `related` → guía de arquitectura .NET. Conversacional: `tope_palabras` 67000, `related` → libro de integración. Esquema del frontmatter: ver 14 | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L11-L19`, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L11-L17` |
| ¿Y los conocimientos K1–K8? | Se mudaron el 2026-11-19 a la base de conocimientos de la organización (privada); queda un README puntero con alias | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conocimientos/README.md#L1-L36` |

Idea central: **el código decide y el modelo propone**. Las reglas viven en el código; toda escritura pasa por un caso de uso con aprobación humana; el dato exacto se consulta, nunca se recupera por parecido; una conducta del modelo se informa como k de M con intervalo, no como compuerta (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L198-L216`).

## §2 Inventario

### §2.1 Cantidades (del inventario del dominio, revisión ed622b1)

| Ruta bajo la carpeta | Archivos de texto | Líneas | Qué es |
|---|---:|---:|---|
| `Dot-Net-Integration-AI-Layer-Guide.md` | 1 | 4.909 | libro de integración (prólogo, 7 partes, cierre, anexos A–H) |
| `Dot-Net-Integration-AI-Layer-Guide.md.refs` | 1 | 187 | lista «[REF-nn] autor» (ver §7, H3) |
| `Conversational-Design-Framework-Guide.md` | 1 | 4.249 | libro de diseño conversacional (base B, 5 partes, cierre, anexos A–I) |
| `.markdownlint.jsonc` | 1 | 11 | reglas de lint locales (MD025 apagada: los libros usan `#` por Parte) |
| `Conocimientos/` | 1 | 36 | README puntero a K1–K8 mudados |
| `Examples/` | 313 | 25.710 | 17 ejemplos + `_Comun/` + 5 archivos de raíz |
| `Demos/` | 114 | 7.213 | demo `MovilidadUrbana.Asistente` + props comunes |
| `tools/` | 39 | 2.431 | arnés, compuertas, 24 oráculos jq |
| `Compuertas/` | 2 | 32 | formato de listas externas + `ac6.excepciones` |
| `Laminas/` | 4 | 683 | lámina LD-01: definición, LEEME y 2 generadores (más SVG y JPG binarios) |
| **Total** | **477** | **45.461** | más 2 binarios (SVG y JPG de LD-01) |

La carpeta no tiene README propio: la puerta de entrada es el libro de integración y, para el código, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/README.md#L1-L18`.

### §2.2 Árbol comentado

```text
Guides/IA/Dot-Net-Integration-AI-Layer-Guide/
├── Dot-Net-Integration-AI-Layer-Guide.md(.refs)   libro de construcción (GUIA-NET-IA)
├── Conversational-Design-Framework-Guide.md       libro de diseño (GUIA-DISENO-CONVERSACIONAL)
├── Conocimientos/README.md                        puntero: K1–K8 en la base privada
├── Examples/                                      17 consolas net10.0 (consola + pruebas NUnit en un .csproj)
│   ├── Directory.{Build.props,Build.targets,Packages.props}, README.md, .gitignore
│   ├── _Comun/  Dominio · Persistencia · Asistente.Comun (+ .Pruebas) · Humo (plantilla)
│   └── 01-Chat-Y-Streaming … 17-Observabilidad-Y-Pipeline
├── Demos/MovilidadUrbana.Asistente/               un host: API /api/v1 + página Blazor de chat
│   ├── src/ (Domain, Application, Infrastructure/{AI,Persistence,Sessions}, Controllers, Components…)
│   ├── tests/ (raíz = caso base · Cableado/ sin red · ConModelo/ Category LLM)
│   └── tools/demo.sh, tools/diff-base.sh, compose.yaml, ejemplo.json, entradas.v1.json
├── tools/      verificar.sh (689 l.), compuerta-*.sh/.py, comparar-ac9.py, contar.sh, oraculos/*.jq (24)
├── Compuertas/ README.md (formato de COMPUERTAS_DIR) + ac6.excepciones
└── Laminas/    LD-01 (.def.json, .svg, .jpg, LEEME.md) + Generadores/ld01.py, verificar_ld01.py
```

### §2.3 Historia

Los 32 commits que tocan la carpeta hasta ed622b1 (son todos) van del 2026-11-02 (la guía entra a docs-guard como «Guía 16», 0.12.0 en revisión) al 2026-11-19 (be986aa, conocimientos mudados). Hitos: 1.0.0 vigente el 2026-11-02 con el checklist D-23 cerrado; 1.1.0 suma §16.8 Docs as Code (2026-11-03); 1.2.0 suma §3.7 la frontera del asistente (2026-11-11); el libro conversacional nace 1.0.0 el 2026-11-11 y llega a 1.6.0 el 2026-11-15; la lámina LD-01 se dibuja el 2026-11-12. Nada cambió en la carpeta entre be986aa y ed622b1. El nombre histórico «Guía 16» explica los rastros de numeración vieja (ver §7, H1).

## §3 Mapa de la estructura interna

### §3.1 Libro de integración (GUIA-NET-IA)

| Parte · capítulo | Responde | Líneas |
|---|---|---|
| Prólogo · 0 | OA por actor (tabla única), rutas de lectura, requisitos, rótulos de evidencia, anclas | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L29-L180` |
| I · 1 Fundamentos | P-1…P-10 y su relación con capas y capítulos | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L181-L272` |
| II · 2 «IA ya es parte del stack» | de la diapositiva a una solución con contrato | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L276-L358` |
| II · 3 Escenarios, contextos y actores | ESC-01…05, CTX-*, ACT-*, ¿vale la pena?, diseñar para respuestas erróneas, §3.7 frontera | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L359-L756` |
| II · 4 Mapa conceptual | capas, las dos escaleras, tablas por escenario y artefacto, mapa de la demo | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L757-L968` |
| III · 5 La capa en la arquitectura | dónde vive, puerto propio frente a `IChatClient`, antipatrones, ADR-01 | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L972-L1236` |
| III · 6 Hablar con un modelo | `IChatClient`, streaming, salida estructurada, pipeline, DI, adaptadores, ADR-02 | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L1237-L1468` |
| IV · 7 Estrategias de conocimiento | carril del dato exacto, escalones 0–3, cachés, ventanas, ADR-04 | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L1472-L1637` |
| IV · 8 RAG en .NET | embeddings, ingesta, `VectorStore`, citas, medir la recuperación, riesgos, ADR-05 | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L1638-L1815` |
| V · 9 Herramientas, agentes y orquestación | escalera de agencia, herramientas, aprobación, workflows, MAF, uno o varios agentes, MCP | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L1819-L2110` |
| V · 10 Marcos comparados | M.E.AI, MAF, SK, SDK OpenAI, LangGraph; migrar desde SK | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L2111-L2363` |
| VI · 11 Probar y evaluar | doble de `IChatClient`, corridas k/M, M.E.AI.Evaluation, LLM juez, oro, ADR-10 | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L2367-L2525` |
| VI · 12 Asegurar | mapa OWASP por escenario, inyección, agencia excesiva, datos personales, MCP, secretos | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L2526-L2732` |
| VI · 13 Operar y desplegar | OpenTelemetry, costo y latencia, local/servidor/nube, contenedor, Aspire, realimentación | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L2733-L2940` |
| VII · 14 Decisiones | ADR-01…ADR-13 y lo que el registro no decide | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L2944-L3135` |
| VII · 15 La demo | tabla de delta, imagen redibujada, PD-1…PD-6, siete tensiones, evidencia, límites | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L3136-L3354` |
| VII · 16 Caso aplicado: Geometría | capa especificada (no construida) sobre Lab-Geometria; §16.8 Docs as Code | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L3355-L3631` |
| Cierre · 17 | autoevaluación por OA | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L3635-L3882` |
| Anexos A–H | plantillas, listas por actor, glosario, 207 referencias, laboratorio, versiones, lecturas, procedencia | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L3883-L4909` |

Patrón de cada capítulo temático (5–9, 11–13, 16): definición → aplicación por escenario → ejemplo → decisión (ADR) → preguntas guía → criterios de calidad, con anclas `cN-k` (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L136-L150`). Rótulos de evidencia: `[REF-nn]`, «criterio de la guía», NO VERIFICADO, NO EJECUTADO; «conducta» (pasó una vez) frente a «tasa» (k de M con IC95 Clopper-Pearson) (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L152-L162`).

Rutas de lectura por actor: tronco común = caps. 0–4, §5.2–5.3 y §15.2; ACT-DEV lee todo; ACT-ARQ, ACT-OPS y ACT-SEC tienen su selección; quien viene de SK, §10.7 y el ejemplo 14 (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L112-L124`).

### §3.2 Libro de diseño conversacional (GUIA-DISENO-CONVERSACIONAL)

Guía académica: un criterio (la frontera por competencia), un método de ocho etapas E0–E7 con plantillas y tres casos (Movilidad Urbana, Geometría, PushDispatch) (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L28-L31`). Suma a los rótulos del libro de integración uno propio, «experiencia propia medida», como conducta o como tasa k de M (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L158-L159`).

| Bloque | Responde | Líneas |
|---|---|---|
| 0 Cómo usar el libro | OA por rol, rutas, rótulos, mapa de plantillas | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L28-L212` |
| Base B · Criterio y juicio | principios del turno T-n, árbol del turno, regla de aclaración, rúbrica | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L213-L454` |
| I · 1–2 Fundamentos | qué es diseñar una conversación; nueve principios P-1…P-9 | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L455-L781` |
| II · 3–6 Marco | anillos de competencia, vocabulario del inexperto, destinos y enlace profundo, «el código elige, el modelo redacta» | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L782-L1585` |
| III · 7–14 Método | flujo E0→E7 y una etapa por capítulo (E0 compuerta de ajuste … E6 maqueta y crítica) | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L1586-L2893` |
| IV · 15–16 Producción | E7 plan de medición; mover la frontera y cuándo abandonar | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L2894-L3256` |
| V · 17–18 Integración | puentes hacia el libro de integración; PushDispatch diseñado desde cero | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L3257-L3652` |
| Cierre · 19 y anexos A–I | autoevaluación, plantillas A.1–A.8, listas por rol, glosario, REF-001…025, rúbrica R1–R14 | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L3653-L4249` |

### §3.3 Archivos de apoyo

| Archivo | Responde | Cita |
|---|---|---|
| `Examples/README.md` | cómo se corre, variables, turnos, vías, contrato de cada ejemplo, compuertas, procedencia y delta del dominio | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/README.md#L1-L151` |
| `Demos/MovilidadUrbana.Asistente/README.md` | recorrido PD-1…PD-6, capas, herramientas, sesión, ayuda RAG, cómo se corre, pruebas, delta, qué queda afuera | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Demos/MovilidadUrbana.Asistente/README.md#L15-L230` |
| `Compuertas/README.md` | qué archivos lleva `COMPUERTAS_DIR` y cómo los arma un clon limpio | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Compuertas/README.md#L5-L28` |
| `Laminas/LEEME.md` | LD-01: zonas, generación, regeneración, apartamientos A1–A8 | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Laminas/LEEME.md#L1-L54` |
| `Conocimientos/README.md` | alias de K1–K8 y tabla de renumeración de secciones | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conocimientos/README.md#L8-L36` |

## §4 Conceptos y decisiones clave

### §4.1 Los diez principios del libro de integración

| Id | Principio | En una línea |
|---|---|---|
| P-1 | Contrato antes que modelo | el núcleo depende de interfaces propias; el modelo, detrás de un adaptador |
| P-2 | Proveedor reemplazable | se elige en la raíz de composición; cambiar de adaptador no prueba otro proveedor |
| P-3 | Dónde corre se decide por los datos | local, servidor compartido o nube según datos, concurrencia, costo; modelo provisional |
| P-4 | El dato exacto se consulta | conteos y cifras por caso de uso, nunca por recuperación por parecido |
| P-5 | Usar no es almacenar | el índice depende del modelo de embeddings: si cambia, se reindexa |
| P-6 | Actuar por casos de uso, con aprobación | desde el escalón 1, toda escritura pide aprobación sobre argumentos que arma el código |
| P-7 | Mínima agencia | si una función resuelve, se escribe la función |
| P-8 | La salida es una propuesta | las reglas viven en el código; la salida inválida es un camino normal |
| P-9 | Una sola cadena transversal | opciones en un solo lugar y orden; contenido sensible sólo donde se permite |
| P-10 | Evidencia del tipo correcto | garantía del código en cada build; conducta del modelo como k de M, tendencia y no compuerta |

Fuente: `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L196-L216`. **Choque de identificadores:** el libro conversacional tiene sus propios P-1…P-9 (§4.7), con otro significado; citá siempre con el libro («integración P-6», «conversacional P-3»).

### §4.2 Las dos escaleras y el carril aparte

| Escalón | Conocimiento («¿qué sabe?») | Agencia («¿qué puede hacer?») | En Movilidad Urbana |
|---|---|---|---|
| −1 | función sin modelo | función sin modelo | validar el CP; la encuesta de tres pasos (10) |
| 0 | contexto fijo | llamada única / salida estructurada | requisitos en instrucciones (01); frase → localidad (03, PD-3) |
| 1 | contexto completo con prefijo estable | llamada con herramientas | padrón entero (05); conteo (08, PD-1); baja con aprobación (11, PD-6) |
| 2 | RAG | workflow (camino fijo en código) | ayuda con cita (07, PD-2); redactor y verificador (12) |
| 3 | RAG agéntico | agente (el modelo dirige el bucle) | sin ejemplo: ningún pedido del caso lo necesita |

Carril aparte: el dato exacto va por herramienta sobre el caso de uso, nunca RAG; la aprobación humana rige desde agencia 1; «uno o varios agentes» es una dimensión cruzada (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L790-L839`).

### §4.3 Escenarios y contextos

- ESC-01 asistente sobre datos propios · ESC-02 búsqueda semántica · ESC-03 extracción estructurada · ESC-04 herramientas y agentes · ESC-05 exposición por MCP (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L366-L382`).
- Contextos: CTX-LOCAL/NUBE, CTX-PROTO/PROD, CTX-PUB/SENS, CTX-EXISTENTE/NUEVA. El libro trabaja en CTX-EXISTENTE × CTX-LOCAL × CTX-PROTO (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L383-L416`).
- Actores ACT-DEV, ACT-ARQ, ACT-OPS, ACT-SEC (y ACT-USR en §3.7) dan los prefijos de los OA: D, A, O, S, más 0 (todos) y SK (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L72-L76`).

### §4.4 Registro de decisiones (cap. 14)

| ADR | Tema | Decisión |
|---|---|---|
| ADR-01 | Dónde vive la llamada | puerto propio en Application + adaptador en Infrastructure/AI; para el chat, sesión de Infrastructure/AI; `IChatClient` en Application sólo en prototipo, como deuda |
| ADR-02 | Contrato y adaptador | `IChatClient`/`IEmbeddingGenerator` con OllamaSharp; `/v1` OpenAI sólo en 02; el paquete M.E.AI.Ollama, descartado por deprecado |
| ADR-03 | Local, servidor o nube | local, por variable; `qwen3.5:4b` provisional y no comparado |
| ADR-04 | Herramienta, contexto fijo, prefijo o RAG | herramienta para datos exactos; contexto fijo para los requisitos; RAG enseñado en PD-2 sobre un corpus que no lo necesita, declarado |
| ADR-05 | Almacén vectorial | `InMemory` reconstruido al arrancar (12 fragmentos que salen del código); vectores en la base sólo si ya los tiene; `SqliteVec` (preview) no se elige |
| ADR-06 | Herramientas y aprobación | sobre el caso de uso; toda escritura aprobable con pedido armado por el código |
| ADR-07 | Escalón de agencia | PD-3/PD-4 en 0; PD-1/PD-5 en 1; PD-6 en 1 con estado, sin MAF |
| ADR-08 | La salida es una propuesta | `TryGetResult`, campos anulables, número aceptado sólo si aparece en el texto |
| ADR-09 | Pipeline transversal | una capa `ConfigureOptions` junto al adaptador; contenido en telemetría sólo en Development |
| ADR-10 | Pruebas y evaluación | cableado en cada build + corridas con registro y oráculo + LLM juez como tendencia |
| ADR-11 | Capas | carpetas de un ensamblado con prueba de arquitectura obligatoria |
| ADR-12 | Estado de la aprobación y ciclo del cliente | `IChatClient` singleton; herramientas por circuito; pedido pendiente en el circuito |
| ADR-13 | Hosts de la demo | un host sobre la copia de la API con lo mínimo de la web |

Fuente: `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L2968-L3123`. Lo que el registro no decide (sincrónico o en cola, entre otros): `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L3124-L3128`.

### §4.5 Marcos: criterio de elección

1. Empezar por M.E.AI (llamada, salida estructurada, herramientas). 2. Subir a MAF por un mecanismo (estado entre peticiones, checkpoints, pausa humana, varios agentes), no por el nombre. 3. SK sólo si ya está; migrar por §10.7. 4. SDK de OpenAI directo, dentro del adaptador. 5. LangGraph sólo si el grafo ya existe y alguien opera su servidor. SK y MAF dependen de M.E.AI (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L2118-L2132`, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L2327-L2335`).

### §4.6 Seguridad y operación (lo propio del dominio)

- Mapa OWASP LLM 2025 por escenario con control mínimo en código; LLM01 (inyección) se atiende con la procedencia: el texto que la aplicación no escribió no monta escrituras o sólo corre aprobado (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L2533-L2540`, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L3033-L3033`).
- Datos personales: `resumir_encuesta` devuelve un tipo sin `Nombre` ni `Edad`; cultura `es-AR` resuelta con `GarantiaNumerica` (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L3296-L3308`).
- Telemetría con `UseOpenTelemetry`; `EnableSensitiveData` sólo por ambiente; endpoint, modelo y `num_ctx` por variable, sin valores en el repo, sin manejador estándar de resiliencia (OA-O1, OA-O2: `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L97-L98`).
- Invariante de versiones (AC-6): una sola versión por familia y sin previews, salvo `Azure.AI.OpenAI` 2.9.0-beta.1, transitivo de SK en 14; los `Microsoft.Extensions.*` del runtime se resuelven en dos o tres versiones y quedan fuera del invariante tal como está escrito (Anexo F.3) (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L4817-L4825`, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Compuertas/ac6.excepciones#L4-L4`).

### §4.7 Diseño conversacional: criterio y método

| Pieza | Contenido | Cita |
|---|---|---|
| Nueve principios | P-1 frontera por competencia · P-2 por qué no alcanza una pantalla · P-3 el código elige, el modelo redacta · P-4 no prometer lo que el software no hace · P-5 «no está en la ayuda» antes que inventar · P-6 el vocabulario marca la frontera · P-7 aceptar por tasa · P-8 aceptar en el sitio real · P-9 medir sin guardar el texto | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L616-L695` |
| Principios del turno | T-1 responder la pregunta que se hizo · T-2 preguntar sólo lo que cambia la respuesta y no se puede inferir · T-3 el código decide lo verificable · T-4 nunca un callejón · T-5 llevar a la acción · T-6 la forma la decide la naturaleza del dato · T-7 honestidad sobre los límites · T-8 la mejora se juzga donde la ve el usuario. Ante un choque ganan los de proceso: P-4 y P-5 siempre, después P-3 | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L226-L245`, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L727-L727` |
| Cuatro anillos | 1 operar el producto · 2 entender el dominio · 3 lo de al lado · afuera (rechazo amable) | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L790-L806` |
| Flujo E0→E7 | E0 ajuste · E1 inventario (A.1) · E2 anillos (A.2) · E3 glosario (A.3) · E4 destinos y herramientas (A.4) · E5 batería ×3 y aceptación (A.5, A.6) · E6 maqueta y crítica · E7 medición (A.7); compuertas G0–G6 con firma por rol | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L1614-L1652` |
| Puentes al libro de integración | cada plantilla A.n alimenta un capítulo (§5, §7–8, §9, §11–14) | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L3279-L3326` |
| Caso PushDispatch | producto de notificaciones push, cinco roles, recorrido E0→E7 y lecciones medidas (conducta, no tasa) | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L3439-L3606` |
| Rúbrica | R1–R14, puntaje 0–2 | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L4191-L4232` |

El libro de integración resume esta frontera en su §3.7 (cuatro anillos, glosario y sinónimos, OA-A7): `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L497-L503`.

### §4.8 Caso aplicado Geometría y Docs as Code (cap. 16)

- La capa sobre Lab-Geometria se **especificó, no se construyó**: V1 (tres pistas graduadas por observación) y V2 (borrador de comentario que el docente firma); ADR-IA-01…06 mapeadas a las del libro (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L3355-L3371`, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L3432-L3439`).
- §16.8 Docs as Code dentro de una capa de IA: «tres puertas» votadas 2 a 1 por una mesa de expediente que vive en otro repositorio; el segundo caso es un servicio privado nombrado sólo por alias (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L3476-L3500`).

### §4.9 Conocimientos K1–K8 (puntero)

El README remite a ocho conocimientos que viven en la base de conocimientos de la organización (privada, versión 2.0), citados hoy por alias y sección: K1 especificación de la capa (`AI-Layer-Integration-Designing-Specification`), K2 consola asistente en Blazor, K3 verificación y aceptación, K4 método de trabajo, K5 diseño conversacional, K6 corpus, funciones y enlaces profundos, K7 estrategia de pruebas, K8 consola de chat como interfaz. Las citas viejas `K<n> §x` se leen contra el commit `8791fb1` de este repo con la tabla de renumeración; el acceso se pide por issue (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conocimientos/README.md#L3-L36`). El libro llama a K1 «Conocimiento de especificación» (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L171-L175`).

## §5 Laboratorio: ejemplos, demo, arnés y lámina

### §5.1 Contrato común de los ejemplos

- Cada `Examples/NN-Nombre/` es un único `.csproj` `net10.0` (consola y pruebas NUnit juntas), con `README.md`, `ejemplo.json` (recurso, turno, fase, entradas con SHA-256, comando y vías opcionales) y entradas congeladas; cliente siempre por `FabricaDeClientes`; argumentos `--fake`, `--verificar`, `--plazo-s`; registro R-LLM por corrida; datos sólo de Movilidad Urbana (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/README.md#L104-L122`).
- Pruebas sin red con `dotnet test --filter "Category!=LLM"`; las de modelo llevan `[Category("LLM")]` y se saltan con `PredicadoDeSalto` (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/_Comun/MovilidadUrbana.Asistente.Comun/AI/PredicadoDeSalto.cs#L12-L114`). Conteo propio (grep sobre ed622b1): 441 líneas `[Test]`/`[TestCase` en `Examples/`; 15 archivos llevan el atributo `[Category("LLM")]`, uno por ejemplo salvo 10 y 14, que no llaman al modelo (otros 3 sólo lo nombran en comentarios).
- Variables: todo sale del entorno, ningún archivo tiene una dirección. `OLLAMA_ENDPOINT`/`OLLAMA_MODEL` = servidor de chat; `OLLAMA_PROPIO_*` = «segundo servidor» (el nombre es histórico: chat de 02 y 05, juez de 15 y embeddings); `OLLAMA_EMBED_*`; `EMB_PLAN` (EMB-A/B/C, defecto EMB-B); `RLLM_DIR`; `RLLM_MAQUINA` es un **rol**, nunca el nombre del equipo; en los modos con modelo el arnés no da defectos y sale con 2 si falta una (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/README.md#L50-L73`).
- Paquetes con gestión central y fijación de transitivos; el SHA-256 del props queda en cada ensamblado como `PaquetesHash` (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/Directory.Build.targets#L1-L16`).

### §5.2 Mapa de los 17 ejemplos

| Nº | Ilustra (sección · OA) | Qué demuestra | Archivo para abrir |
|---|---|---|---|
| 01 | §6.1–6.2 · D1 | `IChatClient` con OllamaSharp, instrucciones en `ChatOptions`, historial explícito | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/01-Chat-Y-Streaming/Application/AsistenteDeAyuda.cs#L23-L92` |
| 02 | §6.6 · D1 | adaptador nativo frente a `/v1`; cambia sólo la raíz de composición | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/02-Cambio-De-Adaptador/Program.cs#L148-L224` |
| 03 | §6.3 · D2 | `TryGetResult`, campos anulables, reglas antes de guardar | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/03-Salida-Estructurada/Application/Localidades/AltaDesdeTextoService.cs#L38-L124` |
| 04 | §6.3 · D2 | el modelo propone texto, el código normaliza a claves de `Catalogos` | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/04-Normalizacion-Contra-Catalogo/Infrastructure/AI/NormalizadorDeCatalogo.cs#L11-L99` |
| 05 | §7.3–7.5 · D3 | con y sin prefijo estable, simulador de caché; mide tiempos, no calidad | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/05-Contexto-Completo-Con-Prefijo/Application/PrefijoEstable.cs#L6-L33` |
| 06 | §8.1, 8.2, 8.5 · D4 | embeddings, oro v1, top-k frente a líneas base, calibración | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/06-Embeddings-Y-Busqueda-Semantica/Application/CorridaDeBusqueda.cs#L28-L226` |
| 07 | §8.3–8.5 · D4 | RAG sobre VectorData InMemory, citas validadas en código, caso «No sé» | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/07-RAG-Con-Citas/Application/OraculoDeCitas.cs#L13-L47` |
| 08 | §9.2–9.3 · D5 | herramientas de lectura, sesión puesta por el código, tope del bucle | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/08-Primera-Herramienta-Solo-Lectura/Garantias.cs#L10-L82` |
| 09 | §9.4–9.5 · D5, S2 | caso de uso como herramienta; escritura sólo con aprobación | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/09-Caso-De-Uso-Como-Herramienta/Application/Aprobacion/ServidorDeAprobaciones.cs#L15-L111` |
| 10 | §9.6 · D6 | la misma encuesta como función y como workflow MAF; sin modelo | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/10-Workflow-Y-Contraejemplo/Application/Workflows/EncuestaComoWorkflow.cs#L98-L124` |
| 11 | §9.5, 9.7 · D6, S4 | agente MAF con baja bajo aprobación | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/11-Agente-Con-Aprobacion/Garantias.cs#L24-L169` |
| 12 | §9.6, 9.8 · D7 | uno frente a dos agentes en camino fijo; compara costo | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/12-Uno-O-Varios-Agentes/Application/Workflows/CaminoDelResumen.cs#L21-L135` |
| 13 | §9.9, 12.5 · D8 | servidor MCP (`MapMcp`, loopback) y cliente como `AIFunction` | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/13-Servidor-Y-Cliente-MCP/Infrastructure/Mcp/ServidorMcp.cs#L21-L106` |
| 14 | §10.7 · SK1 | `[KernelFunction]` frente a `[Description]` + `AIFunctionFactory`; sin modelo | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/14-Anotaciones-SK-vs-MEAI/Infrastructure/AI/Comparador.cs#L39-L115` |
| 15 | §11.2–11.6 · D9, O3 | cableado + evaluadores deterministas + LLM juez con caché de reporte | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/15-Pruebas-Y-Evaluacion/Application/EvaluadoresDeterministas.cs#L28-L132` |
| 16 | §12.2–12.3, 12.7 · S1, S2 | texto inyectado en datos; política de origen y aprobación impiden escribir | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/16-Inyeccion-Indirecta/Application/Origen/PoliticaDeOrigen.cs#L51-L69` |
| 17 | §13.1–13.3 · O1 | `UseOpenTelemetry` con exportador en memoria, `EnableSensitiveData`, caché con contador | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/17-Observabilidad-Y-Pipeline/Infrastructure/PipelineObservado.cs#L38-L78` |

Mapa oficial con dificultad, servidor y qué dejó la corrida: `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L4580-L4606`. Lo que no corrió contra el modelo y por qué (10 y 14 por diseño; 02 sin nube para no sumar una credencial a un repo público; la fragmentación nunca): `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L4724-L4740`.

Estado declarado en los manifiestos: 02 «no medido» (el pedido por `/v1` con tope de salida no respondió en 600 s; el Anexo E.1 da 02 como «conducta» por lo demás) (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/02-Cambio-De-Adaptador/ejemplo.json#L2-L2`); 15, 41/52 salidas interpretables del juez, por debajo del mínimo fijado de 45/52, y juez y generador son el mismo modelo (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/15-Pruebas-Y-Evaluacion/ejemplo.json#L2-L2`).

### §5.3 `_Comun/`

| Proyecto | Para qué | Cita |
|---|---|---|
| `MovilidadUrbana.Dominio` | entidades, reglas y casos de uso copiados de `8fb4c3a`, cada archivo con cabecera `// Procedencia:` | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/README.md#L137-L151` |
| `MovilidadUrbana.Persistencia` | EF Core SQLite, repositorios por sesión, siembra de 20 encuestas | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/README.md#L13-L13`, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/README.md#L148-L148` |
| `MovilidadUrbana.Asistente.Comun` | capa única de opciones, fábrica de clientes, guarda de truncado, registro R-LLM, dobles (`GuionChatClient` para `--fake`, espía, embeddings FNV-1a) | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/_Comun/MovilidadUrbana.Asistente.Comun/AI/FabricaDeClientes.cs#L9-L34`, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/_Comun/MovilidadUrbana.Asistente.Comun/Pruebas/GuionChatClient.cs#L30-L110` |
| `Humo` | consola mínima que cumple el contrato; plantilla | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/_Comun/Humo/Program.cs#L1-L69` |

La tabla de delta del dominio respecto del caso base clasifica cada cambio en «agregado por la IA», «modificado a causa de la IA» o «modificado por otro motivo» (por ejemplo, `LocalidadRules.ProvinciaValida` pasa de «no vacío» a clave exacta del catálogo) (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/README.md#L137-L151`).

### §5.4 Demo `MovilidadUrbana.Asistente`

- Un host (ADR-13): API `/api/v1` del caso base + página Blazor de chat; capas como carpetas de un ensamblado (ADR-11); sin `/mcp` (va en 13), sin Dockerfile ni `PublishContainer` (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Demos/MovilidadUrbana.Asistente/README.md#L223-L230`).
- Cinco herramientas del chat: `listar_localidades`, `contar_localidades`, `resumir_encuesta` (lectura); `agregar_localidad`, `eliminar_localidad` (escritura con aprobación y `GuardaDeOrigen`) (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Demos/MovilidadUrbana.Asistente/src/MovilidadUrbana.Asistente/Infrastructure/AI/Chat/HerramientasDelAsistente.cs#L31-L35`).
- Limitador de concurrencia al modelo: `Permisos` 1, `Cola` 2, reintentar en 30 s (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Demos/MovilidadUrbana.Asistente/src/MovilidadUrbana.Asistente/Concurrencia/LimitadorDelModelo.cs#L15-L21`).
- Host sólo en loopback, puerto 8080 (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Demos/MovilidadUrbana.Asistente/compose.yaml#L47-L48`); Ollama de embeddings fijado por digest (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Demos/MovilidadUrbana.Asistente/compose.yaml#L56-L56`), SDK por etiqueta móvil `sdk:10.0` (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Demos/MovilidadUrbana.Asistente/compose.yaml#L19-L19`).
- Pruebas (recontadas con grep): Cableado 68, raíz 13 (caso base), ConModelo 4 (`[Category("LLM")]`, tres humos PD-2, PD-3, PD-6 y los embeddings de PD-2). La prueba de arquitectura (AC-5, ADR-11) tiene seis reglas y recorre firmas, atributos y el IL de los métodos, porque el compilador no impide la violación entre carpetas: `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Demos/MovilidadUrbana.Asistente/tests/MovilidadUrbana.Asistente.Tests/Cableado/ArquitecturaTests.cs#L1-L18`.

| Paso | Pedido | Escalón | Cierra por | Hermano |
|---|---|---|---|---|
| PD-1 | «¿Cuántas localidades tengo en Corrientes?» | agencia 1, dato exacto | cableado | 08, 12 |
| PD-2 | `POST /api/v1/ayuda` «¿Cuántos dígitos lleva el CP?» | conocimiento 2 (sube de más, declarado) | humo | 07 |
| PD-3 | `POST /api/v1/localidades/desde-texto` | agencia 0 | humo | 03 |
| PD-4 | `POST /api/v1/encuestas/desde-texto` («bondi», «avion») | agencia 0 | cableado | 04 |
| PD-5 | alta de Goya con CP inválido y corrección | agencia 1 con aprobación | cableado | 09 |
| PD-6 | «Borrá Resistencia» | agencia 1 con estado y aprobación | humo | 11 |

Fuente: `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L3224-L3235`; recorrido en el README: `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Demos/MovilidadUrbana.Asistente/README.md#L15-L26`.

Cómo se corre (desde la carpeta de la demo): `tools/demo.sh build | pruebas | embeddings | humo | host guion|modelo | parar`, o `docker compose up demo` con `EMB_PLAN` y `ASISTENTE_MODO` (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Demos/MovilidadUrbana.Asistente/README.md#L113-L147`). `tools/diff-base.sh` compara la demo contra el caso base `8fb4c3a` (AC-10) (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Demos/MovilidadUrbana.Asistente/tools/diff-base.sh#L1-L17`).

### §5.5 Arnés y compuertas (`tools/`, `Compuertas/`)

| Herramienta | Qué hace | Cita |
|---|---|---|
| `verificar.sh` | arnés de `Examples/`: `build`, `correr <carpeta> [--con-modelo]`, `fase` (3a, lan, 3b), vías `extension`, `embeddings` y `estabilidad`, `medidor`, `tasa k m`; turnos con `TURNO_CMD` | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/tools/verificar.sh#L12-L40` |
| AC-6 en el arnés | versiones únicas y previews admitidas desde `ac6.excepciones` | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/tools/verificar.sh#L331-L354` |
| `compuerta-ac7.sh` / `compuerta-rpriv.sh` | R-PRIV: direcciones privadas (RFC 1918 y 6598), rutas personales, nombres en registros; fallan cerradas sin `COMPUERTAS_DIR`; `rpriv` corre en el build | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/tools/compuerta-ac7.sh#L1-L17`, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/tools/compuerta-rpriv.sh#L1-L6` |
| `compuerta-ac8.sh` | identificadores de otros dominios (RD-PO-4) | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/tools/compuerta-ac8.sh#L1-L12` |
| `compuerta-cabeceras.sh` | ninguna cabecera ni credencial en los cuerpos capturados | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/tools/compuerta-cabeceras.sh#L1-L14` |
| `compuerta-referencias.sh` | falla si el libro o un README cita un archivo inexistente | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/tools/compuerta-referencias.sh#L1-L20` |
| `compuerta-intervalos.py` + `.tsv` | recalcula cada IC95 y k/M de la prosa contra los registros | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/tools/compuerta-intervalos.py#L1-L20` |
| `comparar-ac9.py` | AC-9: bloques de código del libro frente a sus archivos; cifras de medición | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/tools/comparar-ac9.py#L1-L18` |
| `verificar-markdown.py` | lint del libro y del árbol, con mapa de excepciones | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/tools/verificar-markdown.py#L1-L12` |
| `contar.sh` | palabras de prosa por Parte contra el tope del front matter | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/tools/contar.sh#L1-L20` |
| `recalcular-oraculos.sh` + `oraculos/*.jq` (24) | recalcula cada oráculo desde el registro R-LLM | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/tools/recalcular-oraculos.sh#L1-L14` |
| `diff-dominio.sh` | `Domain/` de `_Comun` idéntico al de la demo | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/tools/diff-dominio.sh#L1-L10` |

Las listas de las compuertas viven **fuera** del repo en `COMPUERTAS_DIR`; el repo guarda sólo su formato, y las compuertas informan `ruta:línea`, nunca el texto (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Compuertas/README.md#L5-L28`). Requisitos de host: Docker, bash, jq y GNU grep; .NET sólo en contenedor (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L131-L131`).

### §5.6 Lámina LD-01

«Aplicación conversacional — arquitectura de referencia»: 29 partes, 8 zonas (usuario, interfaz, orquestador del turno, mecanismos, datos, respuesta, proveedores, gobierno), 36 conexiones; genérica, sin productos ni modelos. Se corrige sólo el `.def.json`; el SVG nunca se edita a mano; `ld01.py` compone A3 y exporta JPG, `verificar_ld01.py` revisa numeración, referencias, largo de respuestas y solapes. Declara 8 apartamientos (A1–A8) respecto del conocimiento de estilo de láminas, que vive en otro repositorio (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Laminas/LEEME.md#L1-L54`). Sus fuentes son los dos libros y K1–K7 tal como estaban en el commit `1403c46` (2026-11-11) (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Laminas/LEEME.md#L8-L8`; ver §7, H11).

## §6 Relaciones con otros índices

| Tema | Relación | Índice |
|---|---|---|
| Arquitectura .NET de referencia | el libro la declara en `related`; capas Domain/Application/Infrastructure, puerto y adaptador | ver 05 |
| Organización del código | capas como carpetas o proyectos (ADR-11), CPM y `Directory.*.props` | ver 03 |
| Diseño de API | la demo conserva la API `/api/v1` del caso base y suma `desde-texto` y `ayuda` | ver 04 |
| Modelos, RAG, agentes | la guía IA-Model remite a este libro para «integrar el modelo en una aplicación» (`Guides/IA/IA-Model/IA-Model-Guide.md#L134-L134`) | ver 10 |
| Seguridad y UX | OWASP LLM 2025, diseño de la interacción, rutas por actor | ver 11 |
| CI y docs-guard | la guía entró a docs-guard; ningún workflow corre `Examples/` ni la demo | ver 12 y ver 00 §3.4 |
| Sistema documentador | sus conocimientos se mudaron en el mismo commit que K1–K8 (`CHANGELOG.md#L38-L46`); la mini demo de Movilidad Urbana con CI es de ese sistema, no de esta guía | ver 12 |
| Documentación técnica y Docs as Code | §16.8 aplica Docs as Code a la capa de IA | ver 01 |
| Front matter, `[REF-nn]`, niveles, glosario | convenciones transversales | ver 14 |
| Mapa general | lugar de esta familia en el repo | ver 00 |

## §7 Hallazgos del dominio

| # | Hallazgo | Evidencia | Cómo se comprobó |
|---|---|---|---|
| H1 | **Numeración vieja en el código de los ejemplos.** Los comentarios de `.csproj` y `Program.cs` citan una sección menos que el README y el libro (03 cita §5.3; el libro, §6.3). El libro renumeró y conserva anclas `sM` con M = N − 1, pero el código quedó con la numeración anterior | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/03-Salida-Estructurada/03-Salida-Estructurada.csproj#L1-L8`, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/03-Salida-Estructurada/README.md#L3-L3`, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L176-L178` | grep de `§N.k` en la cabecera de cada `.csproj`/`Program.cs` frente al README, 02–17 |
| H2 | **Modelo por defecto contradictorio.** Los README de 05 y 15 y el `Program.cs` de 15 dicen que `OLLAMA_PROPIO_MODEL` vale `qwen2.5:0.5b` por defecto; el código y el README de `Examples/` dicen `qwen3.5:4b` (`qwen2.5:0.5b` fue el modelo chico de las corridas de la 0.11.0, según el Anexo H) | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/05-Contexto-Completo-Con-Prefijo/README.md#L42-L42`, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/15-Pruebas-Y-Evaluacion/README.md#L58-L58`, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/_Comun/MovilidadUrbana.Asistente.Comun/AI/ConfiguracionDelModelo.cs#L72-L72`, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/README.md#L63-L63`, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L4901-L4901` | grep de `qwen2.5` y de `qwen` en el código |
| H3 | **`.refs` desactualizado.** Tiene 187 entradas (REF-01…REF-213); el Anexo D define 207, hasta REF-233: faltan REF-214…REF-233 (Docs as Code y diseño conversacional, sumados en 1.1.0 y 1.2.0). Ningún script de la fuente lee archivos `.refs`. Que falte REF-02 no es error: el Anexo D declara números «estables y no correlativos» | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md.refs#L183-L187`, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L4543-L4574`, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L4299-L4299` | comparación de conjuntos de ids; grep de `.refs` en scripts y tools |
| H4 | **Acoplamiento entre ejemplos.** El README dice que cada carpeta «se compila sola», pero 07 enlaza fuentes y oro de 06, y 15 enlaza cuatro archivos de 07 y dos de 06 | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/README.md#L3-L3`, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/07-RAG-Con-Citas/07-RAG-Con-Citas.csproj#L19-L21`, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/15-Pruebas-Y-Evaluacion/15-Pruebas-Y-Evaluacion.csproj#L22-L28` | sed sobre los csproj |
| H5 | **Ruta del espacio de trabajo del autor en repo público.** 14 README de `Examples/` dicen «desde la carpeta de la guía» con una ruta absoluta del workspace local, en vez de una relativa | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/README.md#L22-L22` | grep en los `.md` de la carpeta (14 archivos) |
| H6 | **Índice de anexos del libro conversacional desfasado.** La tabla dice «REF-001 a REF-022» y «Plantillas A.1–A.7», pero el Anexo D define 25 referencias y existe A.8 (guía de estilo) | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L3777-L3780`, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L3946-L3946` | grep de `REF-0nn` en el Anexo D |
| H7 | **Medición de extensión vieja.** El Anexo E.8 da 59.325 palabras (99 % del tope de 60.000) medidas el 2026-11-01, antes de sumar §16.8 y §3.7; la cifra vigente puede superar el tope (sin verificar: no se corrió `contar.sh`) | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L4742-L4745` | lectura de la fecha frente a la historia de versiones |
| H8 | **Líneas vencidas en un archivo congelado.** Las entradas de la demo citan `LocalidadesTests.cs l. 50 y l. 102`; hoy están en 51–52 y 104. El archivo está fijado por SHA: cambiarlo exige una v2 | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Demos/MovilidadUrbana.Asistente/entradas.v1.json#L4-L4`, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Demos/MovilidadUrbana.Asistente/tests/MovilidadUrbana.Asistente.Tests/LocalidadesTests.cs#L51-L52` | sed sobre los dos archivos |
| H9 | **AC-6 en dos implementaciones.** `demo.sh` (jq, sin excepciones) y `verificar.sh` (con `ac6.excepciones`): la demo no admite previews y el arnés admite una | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Demos/MovilidadUrbana.Asistente/tools/demo.sh#L121-L130`, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/tools/verificar.sh#L331-L354` | lectura de los dos scripts |
| H10 | **Enlaces internos sanos.** 2.784 enlaces relativos en los `.md` de la carpeta, 0 rotos (archivo existente y ancla del mismo archivo; las anclas entre archivos no se comprobaron) | todos los `.md` de la carpeta | script propio de lectura sobre la copia |
| H11 | **Lámina LD-01 tomada de fuentes anteriores.** El LEEME declara como fuentes los libros y K1–K7 en el commit `1403c46` (2026-11-11), cuando los dos libros estaban en 1.2.0; después llegaron K8 (2026-11-15) y las versiones 1.3–1.6 del libro conversacional. No se comprobó si el contenido de la lámina quedó desfasado | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Laminas/LEEME.md#L8-L8`, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L5-L5` | `git show 1403c46:` del frontmatter de ambos libros; historia de la carpeta |

Otros menores (de las fichas de lote): `AssemblyName` mezclado (siete ejemplos sin prefijo numérico); `comando` de `ejemplo.json` con y sin `--fake`; clases homónimas parecidas pero no idénticas (`ServidorDeAprobaciones` en 09, 11 y 16; `GrabadorDeLlamadas` en seis); `VersionesTests` de la demo verifica 10 de sus 13 versiones; imágenes por etiqueta móvil (`sdk:10.0`, `python:3.12-slim`) salvo Ollama, que va por digest. Dos archivos públicos nombran repositorios o carpetas de trabajo ajenos al repo: el LEEME de LD-01 (repositorio del conocimiento de estilo, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Laminas/LEEME.md#L41-L41`) y §16.8 (ruta del expediente de la mesa, `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L3478-L3478`); no son claves ni direcciones, pero conviene revisarlos con el criterio de publicación (el dato no se reproduce acá).

## §8 Para la pregunta X, leé la fuente Y

| Pregunta | Leé |
|---|---|
| ¿Hace falta un modelo para este pedido? | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L436-L457` |
| ¿Puerto propio o `IChatClient` en Application? | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L1072-L1159` |
| ¿Cómo armo el pipeline y las opciones del proveedor? | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L1271-L1338` |
| ¿Contexto fijo, prefijo estable o RAG? | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L1510-L1573` |
| ¿Qué caché sirve para qué y qué ventana configurar? | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L1542-L1564` |
| ¿Cómo mido la recuperación antes que la respuesta? | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L1723-L1731` |
| ¿Cuándo pedir aprobación humana? | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L1895-L1936` |
| ¿Workflow o agente? ¿Uno o varios? | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L1937-L1995` |
| ¿Cómo expongo y consumo MCP? | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L1996-L2072` |
| Vengo de Semantic Kernel | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L2238-L2314` |
| ¿Qué afirma una prueba sobre un sistema no determinista? | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L2374-L2422` |
| ¿Cómo leo un LLM juez y sus sesgos? | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L2423-L2446` |
| ¿Qué riesgos OWASP aplican a mi escenario? | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L2533-L2584` |
| ¿Local, servidor compartido o nube? | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L2783-L2794` |
| ¿Qué versión de cada paquete y qué está deprecado? | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L4747-L4825` |
| ¿Qué tensiones aparecieron al integrar la capa? | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L3296-L3308` |
| ¿Cómo corro un ejemplo sin modelo? | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/README.md#L20-L48` |
| ¿Qué variables lee el código? | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Examples/README.md#L50-L74` |
| ¿Cómo registro una corrida contra el modelo? | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L4688-L4723` |
| ¿Cómo levanto la demo? | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Demos/MovilidadUrbana.Asistente/README.md#L91-L150` |
| ¿Qué cambió la demo respecto del caso base? | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Demos/MovilidadUrbana.Asistente/README.md#L183-L222` |
| ¿Qué responde el asistente y qué rechaza? (frontera) | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L790-L876` |
| ¿Por dónde empiezo a diseñar la conversación? | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L1707-L1742` |
| ¿Cuándo NO construir un asistente? | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L1883-L1896` |
| ¿Cómo armo la batería y los criterios de aceptación? | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L2582-L2657` |
| ¿Cuándo muevo la frontera o abandono? | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L3117-L3185` |
| ¿Qué capítulo del libro de integración consume cada plantilla? | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L3279-L3362` |
| ¿Qué pasó en un caso real (PushDispatch)? | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conversational-Design-Framework-Guide.md#L3599-L3631` |
| ¿Dónde están hoy K1–K8 y cómo leo una cita vieja? | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Conocimientos/README.md#L19-L36` |
| ¿Cómo regenero la lámina? | `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Laminas/LEEME.md#L24-L37` |

## Fuentes

`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/**`

- Los dos libros (frontmatter, índices internos y secciones citadas), su `.refs`, `.markdownlint.jsonc` y los README/LEEME de `Conocimientos/`, `Examples/`, `Demos/MovilidadUrbana.Asistente/`, `Compuertas/` y `Laminas/`.
- Fichas de lote 09a (`Examples/`) y 09b (`Demos/`, `tools/`, `Compuertas/`, `Laminas/`), integradas y citadas a la fuente original; citas puntuales recomprobadas con sed y grep.
- Inventario del dominio (cantidades e historia git de la carpeta, últimos 32 commits).
- Fuera de la carpeta, sólo para relaciones: `CHANGELOG.md` (mudanza de conocimientos) y `Guides/IA/IA-Model/IA-Model-Guide.md` (remisión a este libro).
