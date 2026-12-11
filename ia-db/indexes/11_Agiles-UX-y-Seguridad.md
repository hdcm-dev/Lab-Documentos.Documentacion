# 11 · Ágiles, UX y seguridad

> **Propósito:** destilar las guías de metodologías ágiles (Scrum, Kanban y Jira), de UX/UI/DX y de seguridad de red en un servidor Windows, para responder las preguntas del dominio y saber qué archivo abrir para el detalle.
> **Fuente primaria:** `Guides/Metodologia-Agiles/`, `Guides/UX-UI-Design/` y `Guides/Otros/` del repositorio público Lab-Documentos.
> **Vigencia:** ia-db 3.0 · Lab-Documentos main ed622b1 (2026-12-09) · generado 2026-12-10
> **Cómo citar:** cada cita es `ruta/desde/la/raíz#Lx-Ly`. Ojo: el archivo principal de ágiles tiene un **espacio inicial** en el nombre (`Scrum-Guide/ Metodologias-…`); la ruta se cita tal cual, con el espacio (§9, H1). En la shell, entre comillas.
> **Advertencia de lectura:** los IDs que usan las guías ágiles y UX (`US-xx`, `EP-xx`, `BT-xx`, `NB-xx`, `CU-xx`, `RN-xx`, `SA-xx`, `AG-xx`, `FU-xx`, `WF-xx`) y las rutas `docs/NN_…` y `devs/…` son del proyecto de origen (Motor DSL y una plantilla SDD) o ilustrativos: no remiten a documentos de este repo (§9, H3).

---

## §1 En una pantalla

| Carpeta | Qué hay | Archivos de texto | Líneas | Para qué sirve |
|---|---|---:|---:|---|
| `Guides/Metodologia-Agiles/Scrum-Guide/` | Referencia de ágiles + Jira, guía práctica de Jira, guía de estudio de Scrum, caso de estudio, PDF oficial de la Scrum Guide 2020 | 4 (+1 PDF) | 4290 | Arrancar y operar un proyecto con Scrum/Kanban y llevarlo en Jira |
| `Guides/UX-UI-Design/UX-UI-Guide/` | Marco teórico UX/UI/DX y guía de los entregables UX del agente SA-03 | 2 | 2038 | Decidir proceso, normas, métricas y patrones de UX, UI y DX |
| `Guides/Otros/Seguridad-Red-Windows-Guide/` | Guía de auditoría e investigación de intrusiones en un Windows Server, con cuaderno de ejercicios | 2 | 1555 | Investigar un servidor sospechoso y practicar pentesting en laboratorio aislado |
| **Total** | | **8 (+1 binario)** | **7883** | |

Ideas fuerza del dominio:

1. **Ágiles:** Scrum para proyecto nuevo con equipo estable y PO disponible; Kanban para mantenimiento, soporte o demanda impredecible, y para el equipo sin experiencia que quiere empezar simple; SAFe o LeSS desde 3 equipos; principio: «Empezar simple y agregar complejidad solo cuando el equipo la necesite» (`Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L2706-L2722`).
2. **Backlog antes que tablero:** el primer artefacto es el Product Backlog en cuatro pasos (Visión → Épicas → US con MoSCoW → DoR y DoD) (`Guides/Metodologia-Agiles/Scrum-Guide/Estudio-Guide.md#L44-L143`).
3. **Épica = capacidad funcional completa**, no actor: «primero identificá la capacidad, después fijate quién la usa» (`Guides/Metodologia-Agiles/Scrum-Guide/Estudio-Guide.md#L521-L565`).
4. **UX, UI y DX son un continuo:** DX es UX cuando el humano es un desarrollador y la interfaz es código, contratos y errores (`Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L42-L45`).
5. **Seguridad:** leer antes que cambiar, lo volátil primero, registrar las propias acciones; el caso se reconstruye con tres eventos: 4625 en ráfaga (fuerza bruta), 4624 tipo 10 desde IP pública (acceso) y 1102 (borrado del log, «el corazón del caso») (`Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L170-L227`, `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L360-L521`).
6. **Pentesting sólo con autorización escrita, alcance explícito y no daño**, y en laboratorio aislado (`Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L974-L985`).

---

## §2 Inventario

### §2.1 Árbol con cantidades (líneas de ed622b1, del inventario de la etapa 0)

```text
Guides/
├── Metodologia-Agiles/
│   └── Scrum-Guide/
│       ├── " Metodologias-Agiles-Jira-Guide.md"   2836  (nombre con espacio inicial)
│       ├── guia-organizacion-proyecto-jira.md        721
│       ├── Estudio-Guide.md                          594
│       ├── Caso-De-Estudio-1-Guide.md                139
│       └── 2020-Scrum-Guide-US.pdf                   (binario: sólo se inventaría)
├── UX-UI-Design/
│   └── UX-UI-Guide/
│       ├── UX-UI-Guide.md                           1714
│       └── metodologia-uix-ux.md                     324
└── Otros/
    └── Seguridad-Red-Windows-Guide/
        ├── Beginning-Security-Windows-Network-Guide.md  1292
        └── Cuaderno-Ejercicios-Seguridad-Windows.md      263
```

### §2.2 Ficha de cada documento

| Documento | Versión / estado declarado | Fecha | Frontmatter YAML | Público |
|---|---|---|---|---|
| `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md` | «Versión 1.0», «Activo»; control de cambios hasta 1.5 (`Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L1-L8`, `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L2823-L2836`) | 2026-04-13/14 | No | Desarrolladores y estudiantes |
| `Guides/Metodologia-Agiles/Scrum-Guide/guia-organizacion-proyecto-jira.md` | 1.0, sin campo de estado; «Basado en» una guía de otro repositorio (`Guides/Metodologia-Agiles/Scrum-Guide/guia-organizacion-proyecto-jira.md#L1-L8`) | 2026-04-14 | No | Quien da de alta un proyecto en Jira |
| `Guides/Metodologia-Agiles/Scrum-Guide/Estudio-Guide.md` | «Versión 1.0», sin campo de estado; control de cambios hasta 1.1; se autodenomina `guia-de-estudio.md` (`Guides/Metodologia-Agiles/Scrum-Guide/Estudio-Guide.md#L1-L8`, `Guides/Metodologia-Agiles/Scrum-Guide/Estudio-Guide.md#L585-L594`) | 2026-04-15 | No | Quien arranca Scrum desde cero |
| `Guides/Metodologia-Agiles/Scrum-Guide/Caso-De-Estudio-1-Guide.md` | 1.0, sin campo de estado; se autodenomina `caso-de-estudio-1.md` (`Guides/Metodologia-Agiles/Scrum-Guide/Caso-De-Estudio-1-Guide.md#L1-L9`) | 2026-04-15 | No | Práctica de redacción de US |
| `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md` | 1.0, «Aprobado», norma APA 7, audiencia UTN; el pie lo llama `marco-teorico-ux-ui_v1.0.md` (`Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L1-L12`, `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L1714-L1714`) | 2026-04-25 | No | Profesionales y estudiantes avanzados |
| `Guides/UX-UI-Design/UX-UI-Guide/metodologia-uix-ux.md` | 1.0, «Borrador» (`Guides/UX-UI-Design/UX-UI-Guide/metodologia-uix-ux.md#L1-L8`) | 2026-04-25 | No | Quien produce los entregables UX de SA-03 |
| `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md` | `doc_id: GUIA-PRINCIPAL`, `status: vigente`, `origin: ia-assisted` (`Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L1-L12`) | last_review 2026-09-18 | Sí | `[humano, agente]` |
| `Guides/Otros/Seguridad-Red-Windows-Guide/Cuaderno-Ejercicios-Seguridad-Windows.md` | `doc_id: CUADERNO`, `status: vigente` (`Guides/Otros/Seguridad-Red-Windows-Guide/Cuaderno-Ejercicios-Seguridad-Windows.md#L1-L12`) | last_review 2026-09-18 | Sí | `[humano]` |

Historia git de las tres carpetas: un único commit visible en el inventario, `82b2fe1` (2026-09-28, «reorganización de Guides/ por categoría e ingreso del corpus E2E»). Las fechas internas de abril son anteriores al ingreso: los documentos llegaron ya escritos. Ninguna de las tres carpetas tiene `README.md` propio; `Guides/README.md` las enlaza a secas en sus filas «Metodologías», «UX/UI» y «Otros» (`Guides/README.md#L29-L32`).

Orden de lectura sugerido para ágiles (propuesta de este índice; ningún archivo declara secuencia): Estudio → Caso de estudio → guía de organización en Jira → guía integral como consulta.

---

## §3 Mapa de Metodologia-Agiles (qué responde cada documento)

### §3.1 Referencia integral: Metodologías Ágiles y Jira (2836 líneas)

Ruta: `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md`. Se presenta como «fuente única» para entender ágiles, Jira y su relación con SDD; declara que las metodologías gobiernan **cómo** se ejecuta el trabajo «desde el Product Backlog hacia abajo» (`Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L147-L194`). Tres bloques:

| Bloque | Secciones | Responde | Cita |
|---|---|---|---|
| Propósito y relación con SDD | 1 | Para quién es; cadena Visión → … → DevOps con rutas `docs/NN_…` | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L147-L194` |
| Manifiesto | 2 | 4 valores, 12 principios, historia, Waterfall vs Ágil | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L195-L255` |
| Scrum | 3 | Pilares, valores, roles, artefactos, eventos con timebox, reglas del sprint, diagrama | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L256-L476` |
| Kanban | 4 | Principios, tablero con WIP, métricas, Scrum vs Kanban, cuándo Kanban | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L477-L561` |
| Otras | 5 | XP, SAFe, LeSS, Scrumban y tabla comparativa | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L562-L625` |
| User Stories | 6 | Vocabulario, formato, INVEST, Given/When/Then, jerarquía, estimación, priorización | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L626-L948` |
| Métricas | 7 | Velocity, burndown, burnup, CFD, lead y cycle time | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L949-L1076` |
| Anti-patrones | 8 | Backlog, ceremonias y adicionales (PO ausente, daily de 45 min, sprint elástico…) | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L1077-L1120` |
| Jira: base | 9–10 | Qué es, tipos de proyecto, tipos de issue, campos, prioridades, workflow, nomenclatura | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L1125-L1268` |
| Jira: configuración y uso | 11–13 | Proyecto Scrum paso a paso, flujo diario por ceremonia, reportes y JQL | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L1269-L1527` |
| Jira: releases e integraciones | 14–15 | Fix Versions como hitos, mapeo SDD → Jira, Git (Smart Commits), CI/CD, Confluence, chat, automatizaciones | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L1528-L1673` |
| Técnicas complementarias | 16 | Vertical slicing, Walking Skeleton, Tracer Bullet, Story/Example/Impact Mapping, Spike, ATDD, Mob, Shape Up, Dual-Track | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L1674-L2665` |
| Arranque | 17 | Diagnóstico, elección de metodología, checklist de Sprint 0, orden de artefactos, errores | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L2666-L2822` |

Cada técnica de la sección 16 sigue el mismo molde: «Qué es», ejemplo del proyecto Motor DSL, ejemplo web (e-commerce, SaaS, fintech, delivery) y «cuándo usarlo / no usarlo». La tabla de decisión está en `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L2646-L2665`.

### §3.2 Guía práctica: organizar un proyecto en Jira (721 líneas)

Ruta: `Guides/Metodologia-Agiles/Scrum-Guide/guia-organizacion-proyecto-jira.md`. Versión operativa y condensada de la anterior, con ejemplos por ámbito.

| Parte | Responde | Cita |
|---|---|---|
| 1 — Elementos típicos | Conceptos, tipos de issue, jerarquía con alcance temporal, campos obligatorios, prioridades ↔ MoSCoW, workflow, reportes, JQL | `Guides/Metodologia-Agiles/Scrum-Guide/guia-organizacion-proyecto-jira.md#L45-L184` |
| 2 — Metodologías de Jira | Scrum, Kanban, cuándo cada una, Team-managed vs Company-managed, técnicas de descomposición | `Guides/Metodologia-Agiles/Scrum-Guide/guia-organizacion-proyecto-jira.md#L185-L234` |
| 3 — Paso a paso | Crear proyecto, board, épicas, US, sub-tareas, releases, componentes, sprints, flujo diario, integraciones | `Guides/Metodologia-Agiles/Scrum-Guide/guia-organizacion-proyecto-jira.md#L235-L586` |
| 4 — Ejemplos | E-commerce, app de delivery, SaaS B2B (CRM), Motor DSL | `Guides/Metodologia-Agiles/Scrum-Guide/guia-organizacion-proyecto-jira.md#L587-L703` |
| Anti-patrones | Tabla problema → solución: todo «Must» (forzar 60/20/20), épicas sin descomponer (stories de 3–8 SP), board fantasma, sprint elástico, refinamiento inexistente (10 % del sprint), daily de 45 min, velocity como KPI individual, US como tarea técnica | `Guides/Metodologia-Agiles/Scrum-Guide/guia-organizacion-proyecto-jira.md#L704-L721` |

### §3.3 Guía de estudio: cómo arrancar con Scrum (594 líneas)

Ruta: `Guides/Metodologia-Agiles/Scrum-Guide/Estudio-Guide.md`. Didáctica, orientada a ejemplos.

| Sección | Responde | Cita |
|---|---|---|
| 1 | Cuándo estás listo: idea, qué da y pide el sistema, cómo lo quiere el cliente (equivalencias AG-00 a AG-03) | `Guides/Metodologia-Agiles/Scrum-Guide/Estudio-Guide.md#L30-L43` |
| 2 | Los 4 pasos del Product Backlog, con DoR y DoD típicos | `Guides/Metodologia-Agiles/Scrum-Guide/Estudio-Guide.md#L44-L143` |
| 3 | Tres ejemplos completos: clínica (turnos), ferretería (inventario), cursos online | `Guides/Metodologia-Agiles/Scrum-Guide/Estudio-Guide.md#L144-L480` |
| 4 | Agrupar US en épicas: vista por épica y consolidada por prioridad | `Guides/Metodologia-Agiles/Scrum-Guide/Estudio-Guide.md#L481-L520` |
| 5 | Criterios para definir una épica | `Guides/Metodologia-Agiles/Scrum-Guide/Estudio-Guide.md#L521-L565` |
| 6 | El patrón de ocho elementos que se repite en cualquier dominio | `Guides/Metodologia-Agiles/Scrum-Guide/Estudio-Guide.md#L566-L584` |

### §3.4 Caso de estudio 1: tickets desde una app MAUI híbrida (139 líneas)

Ruta: `Guides/Metodologia-Agiles/Scrum-Guide/Caso-De-Estudio-1-Guide.md`. Corrige US mal escritas aplicando la guía de estudio.

| Sección | Responde | Cita |
|---|---|---|
| 1–2 | El caso (query parameter → REST → impresora térmica) y las US originales | `Guides/Metodologia-Agiles/Scrum-Guide/Caso-De-Estudio-1-Guide.md#L21-L51` |
| 3 | Cuatro problemas: actor técnico, implementación en el enunciado, escenarios sueltos, estructura incompleta | `Guides/Metodologia-Agiles/Scrum-Guide/Caso-De-Estudio-1-Guide.md#L52-L80` |
| 4 | US reescritas («Como operador…») y criterios Given/When/Then por US | `Guides/Metodologia-Agiles/Scrum-Guide/Caso-De-Estudio-1-Guide.md#L81-L118` |
| 5 | Tabla problema → regla de la guía que aplica | `Guides/Metodologia-Agiles/Scrum-Guide/Caso-De-Estudio-1-Guide.md#L119-L130` |

---

## §4 Mapa de UX-UI-Design

### §4.1 Marco teórico de UX/UI/DX (1714 líneas)

Ruta: `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md`. Usa títulos de nivel 1 por capítulo. Propone tres rutas de lectura: diseñador, desarrollador/integrador de APIs y auditor académico (`Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L46-L55`).

| Cap. | Tema | Responde | Cita |
|---|---|---|---|
| 1 | Encuadre | Propósito, alcance UX/UI/DX como continuo, rutas de lectura, 10 preguntas guía | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L34-L72` |
| 2 | Fundamentos | HCI, usabilidad, UX, UI, IxD, AI (arquitectura de información), accesibilidad, service design, DX; Cuadro 1 | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L73-L164` |
| 3 | Procesos | Garrett, Doble Diamante, Design Thinking, Lean UX, Design Sprint; Cuadro 2 y criterios | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L165-L265` |
| 4 | Principios | 10 heurísticas de Nielsen, 8 reglas de Shneiderman, leyes (Fitts, Hick-Hyman, Miller, Tesler, Jakob, Postel); Cuadro 3 | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L266-L388` |
| 5 | Normas | ISO 9241-210:2019, ISO 9241-11:2018, WCAG 2.2, WAI-ARIA 1.2, IEEE 1063 e ISO/IEC 26514 | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L389-L484` |
| 6 | Sistemas de diseño | Atomic Design, ITCSS, Material 3, HIG, Carbon, Polaris; Cuadro 5 | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L485-L615` |
| 7 | Investigación y métricas | Personas, journeys, blueprint, JTBD, card sorting, A/B, eye-tracking, SUS, NPS, CES; Cuadro 6 | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L616-L729` |
| 8 | Web | Responsive, mobile first, Core Web Vitals, arquitectura de información aplicada, patrones (forms, tablas, dashboards), accesibilidad, validación inline vs on-submit, casos reales, antipatrones | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L730-L937` |
| 9 | Móvil | Tipos de app, Material vs HIG, ergonomía táctil y thumb zones, navegación, inputs, accesibilidad, notificaciones, casos, antipatrones | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L938-L1131` |
| 10 | DX en REST APIs | Métricas (TTFC, DORA, SPACE), estándares, modelos de error, patrones, versionado, Diátaxis | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L1132-L1391` |
| 11 | Caso aplicado | Motor DSL multi-target: usuarios, renderizado, WCAG en el preview, tolerancias preview ↔ ticket | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L1392-L1491` |
| 12 | Síntesis | Tabla maestra pilar × proceso × norma × métrica y checklist verificativo | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L1492-L1528` |
| Ap. A–C | Glosario, bibliografía APA en 10 grupos, índice de los 10 cuadros | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L1529-L1714` |

### §4.2 Guía de documentación UX/UI para SA-03 (324 líneas)

Ruta: `Guides/UX-UI-Design/UX-UI-Guide/metodologia-uix-ux.md`. Es una pieza de la cadena SDD de agentes (SA-02 → SA-03 → SA-05), no teoría de UX. Parte de «Los tres artefactos que define el `rules.md`», archivo que no existe en el repo (`Guides/UX-UI-Design/UX-UI-Guide/metodologia-uix-ux.md#L21-L21`). El nombre «uix-ux» es probable errata de «ui-ux»; el título es «Guía de Documentación UX/UI».

| Sección | Responde | Cita |
|---|---|---|
| 1 | Qué cubren los tres entregables: `flujos-de-usuario`, `wireframes-descripcion`, `guia-experiencia` | `Guides/UX-UI-Design/UX-UI-Guide/metodologia-uix-ux.md#L19-L58` |
| 2 | Insumos: los que vienen de SA-02 (CU, RN, Given/When/Then) y los que se piden al cliente; 5 preguntas | `Guides/UX-UI-Design/UX-UI-Guide/metodologia-uix-ux.md#L59-L94` |
| 3 | Plantillas normalizadas de los tres documentos (FU-XX, WF-XX con estados de pantalla, guía de experiencia) | `Guides/UX-UI-Design/UX-UI-Guide/metodologia-uix-ux.md#L95-L296` |
| 4 | Cómo fluye la información de la conversación con el cliente hasta SA-05 (arquitectura) | `Guides/UX-UI-Design/UX-UI-Guide/metodologia-uix-ux.md#L297-L324` |

---

## §5 Mapa de Otros: seguridad de red en Windows

### §5.1 Guía principal: auditoría e investigación de intrusiones (1292 líneas)

Ruta: `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md`. Para principiantes sin formación en redes; cada comando dice qué esperar. Las salidas son **ilustrativas**, derivadas de un escenario ficticio (`Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L20-L25`).

| Sección | Responde | Cita |
|---|---|---|
| 1 | Red, IP y puerto; dominio y AD; escenario `SRV-MADERA01`; cuentas y privilegios; tipos de logon; línea de base e IoC | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L45-L118` |
| 2 | Cinco ideas: todo puede quedar registrado, Event ID, SID, correlación por identificadores, el atacante también lo sabe | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L119-L169` |
| 3 | No daño: efecto observador, orden de volatilidad (RFC 3227), mínima alteración, NIST SP 800-61, cuándo escalar | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L170-L227` |
| 4 | Registro de eventos: anatomía, cómo ejecutar los comandos, tres formas de leer, reloj y zona horaria | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L228-L359` |
| 5 | Accesos: 4624 (tipos de logon), 4625 (sub-estados, fuerza bruta), 1102 (borrado), 1100 y huecos | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L360-L521` |
| 6 | Persistencia: cuentas nuevas, servicios, tareas programadas, Autoruns | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L522-L632` |
| 7 | Lo vivo: conexiones, PID → proceso → archivo, sesiones, TCPView y Process Explorer | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L633-L769` |
| 8 | Auditoría faltante: básica vs avanzada, las tres mejoras, Sysmon, WEF | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L770-L859` |
| 9 | Método de caza: hipótesis, línea de tiempo, MITRE ATT&CK, hecho vs interpretación, checklist, causa raíz | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L860-L969` |
| 10 | Pentesting I: autorización, laboratorio aislado, metodología | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L970-L1041` |
| 11 | Pentesting II: Nmap, NetExec, BloodHound, ataques a credenciales, Metasploit/C2 y su huella | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L1042-L1139` |
| Ap. A | Montar el laboratorio, generar la evidencia (rol atacante) e investigar (rol defensor) | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L1140-L1191` |
| 12–13 | Referencias (Microsoft Learn, NIST, RFC, MITRE, herramientas) y glosario | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L1192-L1292` |

Cada sección cierra con «Preguntas guía».

### §5.2 Cuaderno de ejercicios (263 líneas)

Ruta: `Guides/Otros/Seguridad-Red-Windows-Guide/Cuaderno-Ejercicios-Seguridad-Windows.md`. Nueve bloques alineados con la guía (bloque 1 ↔ §1–2 … bloque 9 ↔ §10–11) (`Guides/Otros/Seguridad-Red-Windows-Guide/Cuaderno-Ejercicios-Seguridad-Windows.md#L38-L184`), un proyecto integrador (`Guides/Otros/Seguridad-Red-Windows-Guide/Cuaderno-Ejercicios-Seguridad-Windows.md#L185-L199`) y soluciones por bloque (`Guides/Otros/Seguridad-Red-Windows-Guide/Cuaderno-Ejercicios-Seguridad-Windows.md#L200-L263`). La «regla de oro» repite la de autorización (`Guides/Otros/Seguridad-Red-Windows-Guide/Cuaderno-Ejercicios-Seguridad-Windows.md#L14-L20`). Dos tipos de ejercicio: de **lectura** (sobre el escenario o salidas dadas, sin Windows) y de **laboratorio** (marcados 🧪, en el laboratorio del Apéndice A) (`Guides/Otros/Seguridad-Red-Windows-Guide/Cuaderno-Ejercicios-Seguridad-Windows.md#L16-L16`).

---

## §6 Conceptos y decisiones clave

### §6.1 Ágiles y Jira

| Concepto | Qué dice la fuente | Cita |
|---|---|---|
| Roles Scrum | PO decide qué y en qué orden; SM facilita y no asigna tareas; Development Team decide el cómo técnico | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L284-L294` |
| Eventos y timebox | Planning 2–4 h (sprint de 2 semanas), Daily 15 min, Review 1–2 h, Retro 1–1,5 h; refinamiento 1–2 h, «no es evento formal» | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L391-L404` |
| Duración del sprint | «1 a 4 semanas»; en el proyecto de ejemplo, 2 | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L405-L411` |
| Reglas del sprint | El Sprint Goal no cambia; no se agregan historias sin negociación; el PO puede cancelar; el DoD siempre se respeta | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L405-L424` |
| Scrum vs Kanban | Cadencia, roles, compromiso (Sprint Backlog vs WIP), métricas (velocity/burndown vs lead/cycle time, throughput, CFD) | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L538-L551` |
| INVEST | Seis atributos de una US (Bill Wake, 2003) con ejemplos ✅/❌ | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L726-L740` |
| Planning Poker | Fibonacci 1, 2, 3, 5, 8, 13, 21, ∞, ☕ | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L864-L888` |
| MoSCoW | Must ~60 % del esfuerzo; prioridades Jira Highest/High → Must, Medium → Should, Low → Could, Lowest → Won't | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L895-L914`, `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L1227-L1236` |
| WSJF | (valor + criticidad temporal + reducción de riesgo) / tamaño | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L915-L924` |
| Workflow Jira | To Do → In Progress → In Review → QA → Done, con vueltas atrás; opcionales Blocked y Ready for QA | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L1237-L1256` |
| Nomenclatura | ÉPICA-XX, US-XXX, TK-XXX (task), BT-XXX (sub-task), BUG-XXX | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L1257-L1268` |
| Mapeo SDD → Jira | Fase de roadmap = Fix Version; NB = Initiative/Label; CU = Linked issue; DoD = condiciones de transición | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L1573-L1591` |
| Smart Commits | Clave del issue en el commit + `#comment`, `#time`, `#transición` | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L1594-L1623` |
| Elegir metodología | Scrum, Kanban, Scrumban, Scrum + Sprint 0 + XP, SAFe o LeSS según condición | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L2706-L2722` |
| Sprint 0 | Checklist de arranque | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L2723-L2745` |
| Jerarquía | Iniciativa (trimestral/anual) → Épica (2–8 sprints) → US (1 sprint) → tarea técnica (horas a 2–3 días) → sub-tarea (horas) → Bug | `Guides/Metodologia-Agiles/Scrum-Guide/guia-organizacion-proyecto-jira.md#L78-L98` |
| Regla para clasificar | Demostrable y cabe en un sprint = Story; demostrable y no cabe = Épica | `Guides/Metodologia-Agiles/Scrum-Guide/guia-organizacion-proyecto-jira.md#L62-L77` |
| DoR y DoD | DoR: ≥3 escenarios, estimada, dependencias, wireframes, aprobada por el PO. DoD: PR aprobado, cobertura ≥70 %, CI verde, prueba manual, aceptada en la Review | `Guides/Metodologia-Agiles/Scrum-Guide/Estudio-Guide.md#L110-L143` |
| Épica | Capacidad funcional completa; criterios: independencia, tamaño (> 1 sprint), cohesión; por actor sólo si los flujos son independientes | `Guides/Metodologia-Agiles/Scrum-Guide/Estudio-Guide.md#L521-L565` |

### §6.2 UX, UI y DX

| Concepto | Qué dice la fuente | Cita |
|---|---|---|
| Nueve disciplinas | Foco, output, audiencia y norma de cada una (HCI … DX) | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L149-L164` |
| Elegir el proceso | Mal definido y con tiempo → Doble Diamante o Design Thinking; urgencia → Design Sprint; en producción con métricas → Lean UX; Garrett como vocabulario | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L255-L265` |
| Heurísticas | Nielsen (10) y Shneiderman (8), con ejemplo de checkout antes/después y cuadro comparativo | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L270-L305`, `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L368-L388` |
| WCAG 2.2 | POUR, niveles A/AA/AAA, cambios respecto de 2.1, cuadro aplicado a un formulario de pago | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L418-L463` |
| Métricas UX | SUS, NPS, CES y métricas de tarea; Cuadro 6 | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L687-L729` |
| Validación de formularios | Inline (Wroblewski, 2009) vs on-submit, Cuadro 7 | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L862-L894` |
| Ergonomía móvil | Fitts aplicado, thumb zones (Hoober); tamaños mínimos de toque: HIG 44 × 44 pt, Material 48 × 48 dp, WCAG 2.2 (2.5.8) 24 × 24 px CSS en AA, 2.5.5 44 × 44 px CSS en AAA | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L975-L999` |
| Métricas DX | TTFC / Time to Hello World, DORA y SPACE | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L1149-L1181` |
| Errores de API | El mismo error en cinco estilos, Cuadro 9, códigos HTTP correctos | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L1195-L1279` |
| Patrones DX | Idempotency keys, expandables, paginación por cursor, conditional requests, rate-limit headers, webhooks | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L1280-L1320` |
| Versionado | URL para APIs públicas con cambios lentos; header con fecha para SaaS con cambios frecuentes; query `?v=` desaconsejado (Cuadro 10) | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L1321-L1357` |
| Tolerancias preview ↔ ticket | ±0 en caracteres, columnas, wrapping y alto de texto; ±1 línea con QR/imagen; test de snapshot en CI | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L1458-L1481` |
| Tabla maestra | Pilar × proceso × norma × métrica primaria | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L1494-L1505` |
| Entregables SA-03 | Flujos (happy path, alternativos, errores, decisiones), wireframes textuales con estados, guía de experiencia | `Guides/UX-UI-Design/UX-UI-Guide/metodologia-uix-ux.md#L19-L58` |
| Dependencia SA-03 → SA-05 | «SA-05 no puede diseñar una API correctamente sin SA-03» | `Guides/UX-UI-Design/UX-UI-Guide/metodologia-uix-ux.md#L297-L324` |

### §6.3 Seguridad en Windows

| Concepto | Qué dice la fuente | Cita |
|---|---|---|
| Orden de volatilidad | Memoria → conexiones y procesos → sesiones → eventos → archivos → respaldos (RFC 3227) | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L176-L190` |
| Mínima alteración | Leer antes que cambiar; anotar cada comando, hora y cuenta; usar una cuenta separada | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L191-L199` |
| NIST SP 800-61 | La guía cubre sobre todo «detección y análisis»; contención y recuperación se escalan | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L200-L210` |
| 4624 y tipos de logon | Tipo 10 = RDP; con IP pública de origen es el indicio central del caso | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L364-L415` |
| 4625 y sub-estados | `0xC000006A` contraseña incorrecta de usuario existente (fuerza bruta); `0xC0000064` usuario inexistente (enumeración); `0xC0000072` deshabilitada; `0xC0000234` bloqueada. `0xC0000071` es del 4776, no del 4625 | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L416-L450` |
| 1102 | Vaciado del log de Seguridad; garantía sólo contra el vaciado completo; MITRE T1070.001 | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L451-L486` |
| Silencio como evidencia | 1100 y huecos temporales: un registro demasiado limpio es un IoC. El 1100 también aparece en cada apagado normal: suma sólo si no hubo apagado legítimo | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L487-L495` |
| Tres mejoras de auditoría | Creación de procesos (4688; no viene habilitada y la línea de comandos exige una política aparte: dos pasos), gestión de cuentas y grupos (4720, 4732/4728, 4724), acceso a recursos compartidos (5140) | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L797-L813` |
| Sysmon y WEF | Telemetría con su propio canal; centralizar para que un borrado local no destruya la prueba | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L814-L846` |
| MITRE ATT&CK | Mapeo del caso: T1110, T1136, T1543, T1053, T1071, T1070.001 | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L896-L910` |
| Checklist reproducible | Hora → lo vivo → accesos → persistencia → integración → preparación → escalar | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L915-L945` |
| Causa raíz | RDP publicado (se cierra el 3389, acceso por VPN), auditoría de fábrica (avanzada + Sysmon), cuentas con privilegios de más, sin evidencia centralizada (WEF) | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L946-L956` |
| Pentest legítimo | Autorización escrita, alcance explícito, no daño | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L974-L985` |

---

## §7 Ejemplos, casos y laboratorios

| Material | Dónde | Cómo se usa |
|---|---|---|
| Ejemplos de backlog completos (clínica, ferretería, cursos) | `Guides/Metodologia-Agiles/Scrum-Guide/Estudio-Guide.md#L144-L480` | Copiar el patrón Visión → Épicas → Backlog → DoR → DoD → criterios por US |
| Caso MAUI de impresión de tickets | `Guides/Metodologia-Agiles/Scrum-Guide/Caso-De-Estudio-1-Guide.md#L21-L130` | Ejercicio de corrección de US: comparar lo original con lo reescrito |
| Ejemplos Jira por ámbito (e-commerce, delivery, CRM, Motor DSL) | `Guides/Metodologia-Agiles/Scrum-Guide/guia-organizacion-proyecto-jira.md#L587-L703` | Plantilla de épicas, componentes y releases por tipo de producto |
| Ejemplos de técnicas (Motor DSL y web) | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L1674-L2665` | Cada técnica tiene un ejemplo propio y uno web |
| Cadena de artefactos de arranque | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L2746-L2805` | Orden: Visión → Épicas → … con plantilla de visión |
| Caso Motor DSL multi-target (UX/DX) | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L1392-L1491` | Aplicar heurísticas, WCAG y tolerancias a un producto con preview y salida física |
| Plantillas FU, WF y guía de experiencia | `Guides/UX-UI-Design/UX-UI-Guide/metodologia-uix-ux.md#L95-L296` | Rellenar para producir los entregables de SA-03 |
| Escenario `SRV-MADERA01` (ficticio) | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L70-L84` | Hilo conductor de todos los comandos y salidas ilustrativas: pyme ficticia, único servidor Windows Server 2019 (controlador de dominio + archivos + facturación) con RDP publicado a internet y «vicios de administración» heredados |
| Laboratorio aislado (hipervisor, víctima Windows Server 2019 de evaluación, Kali, red host-only) | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L986-L1008`, `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L1140-L1191` | Armar VMs, snapshot, atacar como atacante y luego investigar como defensor |
| Proyecto integrador | `Guides/Otros/Seguridad-Red-Windows-Guide/Cuaderno-Ejercicios-Seguridad-Windows.md#L185-L199` | Reproducir el caso completo y escribir un informe de una página con Event IDs, MITRE y causa raíz |

La guía de seguridad trae comandos ofensivos de laboratorio (por ejemplo, fuerza bruta con Hydra en `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L1157-L1183`): sólo valen dentro del laboratorio aislado y con autorización (`Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L974-L985`).

---

## §8 Relaciones con otros índices

| Tema de este dominio | Relación | Índice |
|---|---|---|
| Mapa de categorías de `Guides/` (filas «Metodologías», «UX/UI», «Otros») | El README de Guides es del maestro | ver 00 |
| Cadena SDD (Visión → Necesidades → Especificación → Arquitectura → Backlog) y agentes AG-00…AG-11 (AG-06 Scrum Master y AG-07 Gestión de Proyectos Ágiles), SA-02/SA-03/SA-05 | La guía Jira, la de estudio y la de SA-03 se apoyan en ella sin definirla | ver 10 |
| Scrum, Kanban, Canvas y Manifiesto como productores de documentación (`Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/80-Metodos-Agiles/`, `MET-SCRUM`, `MET-KANBAN`, `MET-CANVAS`…) | Corpus propio con frontmatter que trata los mismos métodos desde la documentación; no se enlazan con las guías de este dominio | ver 01 |
| UX y flujo de usuario como sección documental (`DOC-UX`) y arquitectura de seguridad de aplicaciones (`DOC-SECARQ`) | Contraparte documental del marco UX y de la seguridad; la guía Windows es operativa y forense, aquellas son de diseño | ver 01 |
| DX en REST APIs: modelos de error, códigos HTTP, versionado, paginación, idempotencia; `TEM-DX` y la familia de seguridad `FAM-SEG` | El marco UX los trata como experiencia del desarrollador; el diseño REST completo está en otro índice | ver 04 |
| Diátaxis, IEEE 1063, ISO/IEC 26514 y documentación como interfaz | Se mencionan en UX §5.5 y §10.7 | ver 01 |
| Smart Commits, ramas con clave de issue, Jira + CI/CD | La guía Jira remite a una guía de versionado que no está en el repo; el modelo de ramas del repo es otro | ver 08 |
| ATDD y Given/When/Then como pruebas de aceptación | Técnica 16.8 de la guía Jira (`Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L2179-L2304`); ningún índice trata ATDD, el más cercano es el de pruebas E2E | ver 07 |
| Frontmatter (`doc_id`, `status`, `traces`), prefijos de IDs (US, EP, BT, CU, RN) y glosario entre guías | Transversal | ver 14 |
| Motor DSL / ESC/POS como proyecto de ejemplo | Aparece en ágiles y UX; también en guías de IA y SDD | ver 10 |

---

## §9 Hallazgos del dominio

| # | Hallazgo | Evidencia | Impacto |
|---|---|---|---|
| H1 | **Nombre de archivo con espacio inicial:** `Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md`. La cabecera lo declara sin espacio. El verificador de la ia-db sólo reconoce citas sin espacios en la ruta, así que ignora las citas a este archivo; en la verificación 2b se comprobaron todas (rango dentro del archivo) con un script aparte. | Inventario de la etapa 0; `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L3-L3` | Enlaces frágiles; rutas difíciles de escribir en la terminal |
| H2 | **Enlace roto comprobado:** el Caso de estudio enlaza `guia-de-estudio.md`, que no existe; el archivo real es `Estudio-Guide.md`. | `Guides/Metodologia-Agiles/Scrum-Guide/Caso-De-Estudio-1-Guide.md#L1-L9`; comprobado resolviendo cada enlace relativo `](…)` de los 8 archivos contra el árbol de ed622b1 (es el único roto) | El lector no llega a la guía base |
| H3 | **Referencias huérfanas a otro repositorio:** la guía Jira cita `../docs/NN_…/…_v1.0.md` y `../devs/…` (product backlog, DoR, DoD, plantillas de review y retro, roadmap, AG-06 y AG-07, guía de versionado). No hay `docs/` ni `devs/` en Lab-Documentos; van en backticks, no como enlace. Los agentes AG-06 y AG-07 sí existen en `Guides/IA/references/agentes-especialidades/`. | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L167-L194`, `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L361-L361`, `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L386-L387`, `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L1081-L1081`, `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L1094-L1094`, `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L1617-L1617` | El lector busca archivos que no están; conviene leerlos como «del proyecto de origen» |
| H4 | **Metadatos desalineados con los nombres reales:** el Estudio se llama `guia-de-estudio.md`, el Caso `caso-de-estudio-1.md`, la guía SA-03 cierra como `SA-03_guia-documentacion-ux-ui_v1.0.md` y el marco UX como `marco-teorico-ux-ui_v1.0.md`; la guía Jira declara «Versión 1.0» pero su control de cambios llega a 1.5, y el Estudio, a 1.1; la de organización dice basarse en `devs/metodos-agiles/metodologias-agiles-jira.md` del repositorio de plantilla SDD. Huellas de importación desde otro repo. | `Guides/Metodologia-Agiles/Scrum-Guide/Estudio-Guide.md#L1-L8`, `Guides/Metodologia-Agiles/Scrum-Guide/Caso-De-Estudio-1-Guide.md#L1-L9`, `Guides/UX-UI-Design/UX-UI-Guide/metodologia-uix-ux.md#L297-L324`, `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L1714-L1714`, `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L1-L8`, `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L2823-L2836`, `Guides/Metodologia-Agiles/Scrum-Guide/Estudio-Guide.md#L585-L594`, `Guides/Metodologia-Agiles/Scrum-Guide/guia-organizacion-proyecto-jira.md#L1-L8` | Trazabilidad confusa |
| H5 | **Duplicación ágil:** la guía de organización repite tablas de la guía Jira casi literalmente (prioridades ↔ MoSCoW, Scrum vs Kanban, técnicas). El umbral para dividir una épica es inconsistente **dentro de cada una** de las dos guías: «más de 8 historias» en la tabla de jerarquía y «más de 8-10» en la regla práctica. | `Guides/Metodologia-Agiles/Scrum-Guide/guia-organizacion-proyecto-jira.md#L117-L130` vs `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L1227-L1236`; `Guides/Metodologia-Agiles/Scrum-Guide/guia-organizacion-proyecto-jira.md#L93-L93` vs `Guides/Metodologia-Agiles/Scrum-Guide/guia-organizacion-proyecto-jira.md#L289-L289`; `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L806-L806` vs `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L657-L657` | Dos fuentes para la misma regla; usar la guía Jira como canónica |
| H6 | **Tres nomenclaturas para la misma cadena SDD:** rutas `docs/00_contexto…` (guía Jira), códigos AG-00…AG-03 (Estudio) y SA-02/SA-03/SA-05 (guía UX). El Estudio agrupa «AG-02/AG-03: Especificación funcional y UX»; en `Guides/IA/references/agentes-especialidades/` AG-03 es el «Especialista en Developer Experience (DX)», aunque su carpeta SDD es `docs/03_ux-ui/`. Choque más fuerte en los SA: en la guía UX, SA-02 produce los CU, SA-03 es UX y SA-05 la arquitectura; en el prompt de refinamiento de `Guides/IA/references/`, SA-02 es Product Manager, SA-03 Analista de Negocio y SA-05 Especialista DX. | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L167-L194`, `Guides/Metodologia-Agiles/Scrum-Guide/Estudio-Guide.md#L30-L43`, `Guides/UX-UI-Design/UX-UI-Guide/metodologia-uix-ux.md#L59-L94`, `Guides/UX-UI-Design/UX-UI-Guide/metodologia-uix-ux.md#L297-L324`, `Guides/IA/references/agentes-especialidades/AG-03-especialista-dx.md#L1-L3`, `Guides/IA/references/refinamiento_docs/prompt_refinanmiento.md#L44-L73` | Choque de prefijos entre guías (para el 14) |
| H7 | **Vigencia:** la guía Jira usa «Development Team» como rol; la Scrum Guide de noviembre de 2020 (la carpeta trae un PDF con ese nombre, no leído y no enlazado desde ningún `.md`) dice «The Scrum Team consists of one Scrum Master, one Product Owner, and Developers» (versión oficial en línea, `https://scrumguides.org/scrum-guide.html`, consultada el 2026-12-10). La guía de seguridad cita NIST SP 800-61 Rev. 2 y avisa que existe Rev. 3 (2025); su tabla de fases es la de Rev. 2. | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L284-L294`, `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L1236-L1244`, `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L200-L210` | Terminología y marco a revisar |
| H8 | **Trazas sin destino:** el frontmatter de seguridad declara `traces: [ESC-TESTIGO, ESC-CORPUS, …]`; esos `doc_id` no aparecen en ningún otro archivo del repo (`grep -rl` en ed622b1). Además, el Apéndice A está entre §11 y §12, aunque el índice interno lo lista al final. | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L1-L12`, `Guides/Otros/Seguridad-Red-Windows-Guide/Cuaderno-Ejercicios-Seguridad-Windows.md#L1-L12`, `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L26-L44` | Trazabilidad declarada que no se puede seguir |
| H9 | **Frontmatter desparejo:** sólo los dos documentos de seguridad tienen YAML; los seis de ágiles y UX usan encabezado en negrita. La guía UX usa un `#` por capítulo. | §2.2 de este índice | Para la convención transversal (ver 14) |
| H10 | **Prefijo de épica doble:** el Estudio numera `EP-01…EP-05`; la tabla de nomenclatura de la guía Jira propone `ÉPICA-XX`. | `Guides/Metodologia-Agiles/Scrum-Guide/Estudio-Guide.md#L481-L506`, `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L1257-L1268` | Elegir uno al adoptar las guías |
| H11 | **`doc_id` genéricos:** `GUIA-PRINCIPAL` y `CUADERNO` no llevan prefijo de dominio; hoy no colisionan con otro `doc_id` del repo. | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L1-L12`, `Guides/Otros/Seguridad-Red-Windows-Guide/Cuaderno-Ejercicios-Seguridad-Windows.md#L1-L12` | Riesgo de colisión si entra otra guía con el mismo esquema (ver 14) |
| H12 | **Referencias ausentes en la guía SA-03:** cita un `rules.md` que no existe en el repo; el nombre de archivo «uix-ux» parece errata. Además, los dispositivos van a `PROJECT-README Sección 7` en la tabla de insumos y a la «Sección 4 (actores y dispositivos)» en el diagrama de la cadena. | `Guides/UX-UI-Design/UX-UI-Guide/metodologia-uix-ux.md#L21-L21`, `Guides/UX-UI-Design/UX-UI-Guide/metodologia-uix-ux.md#L70-L81`, `Guides/UX-UI-Design/UX-UI-Guide/metodologia-uix-ux.md#L297-L310` | La guía está en «Borrador»: leerla como esquema, no como norma |

Las demás anclas internas (`#…`) de los 8 archivos resolvieron contra sus propios títulos con una normalización tipo GitHub (sin verificar en el renderizador de GitHub).

---

## §10 Para la pregunta X, leé la fuente Y

| Pregunta | Fuente |
|---|---|
| ¿Qué son el Manifiesto Ágil y sus 12 principios? | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L195-L255` |
| ¿Qué hace cada rol de Scrum y qué no hace? | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L282-L351` |
| ¿Cuánto dura cada ceremonia y qué entra y sale de ella? | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L391-L404` |
| ¿Elijo Scrum o Kanban (o Scrumban, SAFe, LeSS)? | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L538-L561`, `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L2706-L2722` |
| ¿Cómo escribo una User Story y sus criterios de aceptación? | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L683-L796` |
| ¿Cómo estimo y priorizo (Planning Poker, MoSCoW, WSJF, valor/esfuerzo)? | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L847-L948` |
| ¿Qué miden velocity, burndown, burnup, CFD, lead y cycle time? | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L949-L1076` |
| ¿Qué anti-patrones ágiles hay y cómo se corrigen? | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L1077-L1120`, `Guides/Metodologia-Agiles/Scrum-Guide/guia-organizacion-proyecto-jira.md#L704-L721` |
| ¿Cómo creo y configuro un proyecto Scrum en Jira? | `Guides/Metodologia-Agiles/Scrum-Guide/guia-organizacion-proyecto-jira.md#L235-L586`, `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L1269-L1349` |
| ¿Qué tipo de issue uso y con qué prefijo? | `Guides/Metodologia-Agiles/Scrum-Guide/guia-organizacion-proyecto-jira.md#L62-L98`, `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L1257-L1268` |
| ¿Cómo uso JQL y los reportes de Jira? | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L1442-L1527` |
| ¿Dónde va cada artefacto SDD (fase, NB, CU, DoR, DoD) en Jira? | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L1573-L1591` |
| ¿Cómo vinculo commits y PR con Jira? | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L1592-L1673` |
| ¿Qué técnica de descomposición uso (slicing, skeleton, story mapping, spike…)? | `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L2646-L2665` |
| ¿Por dónde empiezo un proyecto ágil desde cero? | `Guides/Metodologia-Agiles/Scrum-Guide/Estudio-Guide.md#L30-L143`, `Guides/Metodologia-Agiles/Scrum-Guide/ Metodologias-Agiles-Jira-Guide.md#L2666-L2822` |
| ¿Cómo defino una épica? | `Guides/Metodologia-Agiles/Scrum-Guide/Estudio-Guide.md#L521-L565` |
| ¿Qué va en el DoR y en el DoD? | `Guides/Metodologia-Agiles/Scrum-Guide/Estudio-Guide.md#L110-L143` |
| ¿Qué errores típicos tiene una US mal escrita? | `Guides/Metodologia-Agiles/Scrum-Guide/Caso-De-Estudio-1-Guide.md#L52-L130` |
| ¿Qué diferencia hay entre UX, UI, IxD, AI y DX? | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L73-L164` |
| ¿Qué proceso de diseño elijo? | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L245-L265` |
| ¿Qué heurísticas y leyes aplico para evaluar una interfaz? | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L266-L388` |
| ¿Qué exige WCAG 2.2 y cómo pruebo accesibilidad? | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L418-L463`, `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L832-L861` |
| ¿Qué design system tomo de referencia? | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L555-L615` |
| ¿Cómo mido la UX (SUS, NPS, CES)? | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L687-L729` |
| ¿Qué cambia en móvil (thumb zones, navegación, permisos)? | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L938-L1131` |
| ¿Cómo diseño errores, versionado y docs de una API pensando en DX? | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L1132-L1391` |
| ¿Qué tolerancia acepto entre una vista previa y la salida física (ticket)? | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L1458-L1491` |
| ¿Qué checklist uso antes de cerrar un documento o diseño UX? | `Guides/UX-UI-Design/UX-UI-Guide/UX-UI-Guide.md#L1506-L1528` |
| ¿Qué entrega el agente SA-03 y qué le pido al cliente? | `Guides/UX-UI-Design/UX-UI-Guide/metodologia-uix-ux.md#L19-L94` |
| Sospecho que entraron a mi servidor Windows: ¿por dónde empiezo sin romper nada? | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L170-L227`, `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L915-L945` |
| ¿Cómo detecto fuerza bruta por RDP y un acceso conseguido? | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L364-L450` |
| ¿Cómo sé si borraron el registro de seguridad? | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L451-L508` |
| ¿Cómo busco cuentas, servicios o tareas de persistencia? | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L522-L632` |
| ¿Cómo veo conexiones y procesos sospechosos en vivo? | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L633-L769` |
| ¿Qué auditoría activo para la próxima vez (auditpol, Sysmon, WEF)? | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L770-L859` |
| ¿Cómo armo la línea de tiempo y la mapeo a MITRE ATT&CK? | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L860-L969` |
| ¿Cómo practico pentesting de forma legal y segura? | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L970-L1041`, `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L1140-L1191` |
| ¿Qué huella deja cada herramienta ofensiva? | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L1042-L1139` |
| ¿Dónde está la documentación oficial de cada evento? | `Guides/Otros/Seguridad-Red-Windows-Guide/Beginning-Security-Windows-Network-Guide.md#L1192-L1253` |
| Quiero ejercicios con solución | `Guides/Otros/Seguridad-Red-Windows-Guide/Cuaderno-Ejercicios-Seguridad-Windows.md#L38-L263` |

---

## Fuentes

`Guides/Metodologia-Agiles/**`, `Guides/UX-UI-Design/**`, `Guides/Otros/**`

- Inventario de la etapa 0 del indexado (dominio 11): cantidades de líneas, binario y commit `82b2fe1`.
- `Guides/README.md` (sólo para la fila de categorías; lo indexa el 00).
- `Guides/IA/references/agentes-especialidades/` (sólo para comprobar que AG-03 es «especialista DX» y que AG-06 y AG-07 existen; lo indexa el 10).
- `Guides/IA/references/refinamiento_docs/prompt_refinanmiento.md` (sólo para la numeración SA de H6; lo indexa el 10).
- Existencia y `doc_id` de las piezas relacionadas de §8 (`80-Metodos-Agiles/`, `DOC-UX`, `DOC-SECARQ`, `TEM-DX`, `FAM-SEG`); las indexan el 01 y el 04.
- Scrum Guide 2020 en línea (`https://scrumguides.org/scrum-guide.html`), sólo para H7.
- Comprobaciones propias sobre la copia de ed622b1: resolución de los enlaces relativos y anclas de los 8 archivos, `grep -rl` de `ESC-TESTIGO` y `ESC-CORPUS`, existencia de `docs/` y `devs/` en la raíz.
