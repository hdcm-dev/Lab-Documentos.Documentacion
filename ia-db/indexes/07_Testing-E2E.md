# 07 · Testing E2E

> **Propósito**: destilar el dominio `Guides/Testing/` —pruebas de extremo a extremo con Playwright para
> .NET (Blazor *interactive server*), el método para decidir qué probar (superficie, promesa, estado),
> las pruebas sin navegador (unitarias, API en proceso, pantalla MAUI con Appium) y el material de
> ramas y CI que viaja copiado con el corpus— para responder preguntas sin abrir los 26 archivos de texto.
> **Fuente primaria**: `Guides/Testing/Lab-E2E.WebBlazor-Guides/` (copia vigente, §7.1); la copia
> `Guides/Testing/E2E-Guide/` es anterior al renombrado del laboratorio.
> **Vigencia**: ia-db 3.0 · Lab-Documentos main ed622b1 (2026-12-09) · generado 2026-12-10

## §1 En una pantalla

| Pregunta | Respuesta corta | Dónde |
|---|---|---|
| ¿Qué hay acá? | Dos carpetas: `E2E-Guide/` (2 archivos, copia vieja) y `Lab-E2E.WebBlazor-Guides/` (24 de texto + 3 imágenes): el corpus E2E, `Test-Guide/`, una guía de nomenclatura y copias de las guías de ramas y Actions | §2 |
| ¿Cuál copia leo? | `Lab-E2E.WebBlazor-Guides/E2E-Guide/`: usa los nombres en inglés que el laboratorio adoptó el 2026-09-18 y tiene el bloque «De qué va»; `E2E-Guide/` conserva los nombres viejos | §7.1 |
| ¿Por dónde entro? | `Mapa-Del-Conjunto.md` (E2E-03): qué documento responde qué, quién es dueño de cada tema y rutas por perfil | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Mapa-Del-Conjunto.md#L143-L204` |
| ¿Qué es una E2E? | Un recorrido completo de usuario sobre el sistema ensamblado, por la misma interfaz que usa una persona; virtud y costo a la vez | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L139-L152` |
| ¿Con qué? | `Microsoft.Playwright.NUnit` en un proyecto de la solución (no `@playwright/test` en Node), clase base `PageTest` | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L328-L373` |
| ¿Qué se prueba? | La **promesa** (verbo) de una **superficie**; los **estados** (sustantivos) son de dónde parte y adónde llega | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Mapa-Del-Conjunto.md#L76-L113` |
| ¿Qué no va en E2E? | Las reglas de dominio: bajan a unitarias (49 casos en 27 ms contra 22 E2E) | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L505-L545` |
| ¿Y sin navegador? | `Test-Guide/`: escenarios S1–S6, unitarias, API en proceso con `WebApplicationFactory`, pantalla nativa con Appium | `Guides/Testing/Lab-E2E.WebBlazor-Guides/Test-Guide/README.md#L13-L38` |
| ¿Cómo se ata al PR? | Un `e2e.yml` reutilizable dice **cómo**; `ci.yml` dice **cuándo**; la protección de rama exige el job resumen `ci-ok` (en el anexo de workflows se llama «CI aprobada») | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L1184-L1206`, `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L1296-L1312` |
| ¿Dónde está el laboratorio? | En otro repositorio (`Lab-E2E.WebBlazor`): los 54 enlaces relativos a él están rotos dentro de Lab-Documentos | §7.3 |
| ¿Qué está verificado? | 22 E2E en 4 configuraciones, 49 unitarias, 13 de API, 18 de ViewModel y 5 Appium, con fecha; los workflows del laboratorio, sólo en sintaxis | §5 |

## §2 Inventario

Medido en `dominio-07.md` (26 archivos de texto, 18 047 líneas, más 3 PNG).

```text
Guides/Testing/                                         26 texto · 18 047 líneas · 3 PNG
├── E2E-Guide/                       2 ·  2 137   COPIA VIEJA (nombres en español)
│   ├── Beginner-Guide.md               1 812   E2E-00
│   └── Quick-Guide-ABM.md                325   E2E-01
└── Lab-E2E.WebBlazor-Guides/       24 · 15 910   COPIA VIGENTE + material que viaja
    ├── E2E-Guide/                  11 ·  6 037   corpus E2E (+ Imagenes/: 3 PNG)
    │   ├── Beginner-Guide.md           1 816   E2E-00 guía de estudio
    │   ├── Quick-Guide-ABM.md            345   E2E-01 guía rápida
    │   ├── Caso-Encuesta-Page.md         437   E2E-02 caso de diseño
    │   ├── Mapa-Del-Conjunto.md          228   E2E-03 documento integrador
    │   ├── Del-Requerimiento-Al-Caso.md  714   E2E-04 método propuesto (confidence media)
    │   ├── Caso-HolaMundo-Page.md        861   sin frontmatter
    │   ├── Caso-Login-Page.md            465   sin frontmatter
    │   ├── Marco-La-Superficie-Verificable.md 446  sin frontmatter
    │   ├── Quick-Guide-Primer-Proyecto.md     537  sin frontmatter
    │   ├── Template-SDD-Aplicado.md      169   sin frontmatter
    │   └── Notas.GitHub.md                19   nota operativa
    ├── Test-Guide/                  4 ·  2 030   pruebas más allá del navegador
    │   ├── README.md                      55
    │   ├── Panorama-De-Pruebas-Automatizadas.md 1 030
    │   ├── Pruebas-Unitarias-Y-Arquitectura.md    476
    │   └── Pruebas-De-Interfaz-Por-Pantalla.md    469
    ├── workflows/                   4 ·    370   GF-AX-WF (copia del anexo de 08)
    │   ├── README.md 114 · ci.yml 92 · auditoria-convergencia.yml 90 · release.yml 74
    ├── Estandares-Modelo-Ramas.md      2 034   GF-GUIA   (copia, ver 08)
    ├── GitHub-Action-Guide.md          2 978   GHA-00    (copia, ver 08)
    ├── Guia-Practica-GitFlow.md        1 183   GF-09-ESCENARIOS (copia, ver 08)
    ├── Guia-Practica-GitHubFlow.md     1 072   GHF-GUIA  (copia, ver 08)
    └── Nomenclatura-Convensiones-Arquitecture-Dot-Net.md  206  sin frontmatter
```

| Bloque | Archivos | Líneas | % del dominio |
|---|---:|---:|---:|
| Corpus E2E vigente (`Lab-…/E2E-Guide/`) | 11 | 6 037 | 33 % |
| Copias de ramas, Actions y workflows | 8 | 7 637 | 42 % |
| `Test-Guide/` | 4 | 2 030 | 11 % |
| Copia vieja (`E2E-Guide/`) | 2 | 2 137 | 12 % |
| Nomenclatura .NET | 1 | 206 | 1 % |

Historia (las tres últimas de esas carpetas, según el inventario): `82b2fe1` 2026-09-28 reorganización de
`Guides/` por categoría **e ingreso del corpus E2E**; `b6bf31a` 2026-10-27 redacta el nombre de la app
privada en las GitHub-Action-Guide; `257d4aa` 2026-10-28 redacción con alias genéricos (U27, exp. 0002).
La entrada del repo es una fila de `Guides/README.md`: `Guides/README.md#L30-L30`.

## §3 Mapa de la estructura interna

### §3.1 El corpus E2E: qué responde cada documento

Las preguntas siguen la tabla del `Mapa-Del-Conjunto` (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Mapa-Del-Conjunto.md#L145-L158`);
las secciones clave y la fila de `Notas.GitHub` (que el Mapa no lista) son de este índice.

| Documento | Pregunta que contesta | Secciones clave |
|---|---|---|
| `Mapa-Del-Conjunto` (E2E-03) | ¿Qué leo para qué, y quién es dueño de cada tema? | §1 cadena · §2 vocabulario · §3.2 dueños · §3.3 por perfil |
| `Del-Requerimiento-Al-Caso` (E2E-04) | De un problema «tirado encima» a superficies, promesas y estados | §3 punto cero · §4 cinco preguntas · §5 recurso · §6 promesas por recurso · §10 evidencia |
| `Quick-Guide-Primer-Proyecto` | Crear el proyecto NUnit + Playwright y la primera prueba | §1 comandos · §2 Hola Mundo y testigo · §4 anexos |
| `Beginner-Guide` (E2E-00) | Escribir, estabilizar y atar a la CI una suite E2E | 9 capítulos + anexos A–F |
| `Quick-Guide-ABM` (E2E-01) | Camino corto para un ABM más | 7 pasos · matriz de 9 casos · trampas · lista |
| `Caso-HolaMundo-Page` | Qué probar en el caso mínimo (superficie interactiva) | §1 definiciones · §2 cinco preguntas · §4 testigo |
| `Caso-Login-Page` | Qué cambia con un adversario y SSR estático | §3 por qué no es interactiva · §6 hallazgo del guard |
| `Caso-Encuesta-Page` (E2E-02) | Acto que se recorre en tramos (asistente) | §3 la pregunta de corte · §6 dos promesas sin caso |
| `Marco-La-Superficie-Verificable` | Procedencia del vocabulario y adónde ir | §2 tres tradiciones · §6 aportes propios · §7 procedencia |
| `Template-SDD-Aplicado` | La superficie del lado de la vista (tokens, clases `mq-`) | §1 qué se aplicó · §3 criterios verificados |
| `Notas.GitHub` | Configuración de forks y runner propio | una sola opción de *Settings* |

### §3.2 La Beginner-Guide por capítulo

| Cap. | Tema | Rango |
|---|---|---|
| 1 | Qué es (definición, qué no es, pirámide, qué hace Playwright) | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L139-L245` |
| 2 | Marco: ESC-01..05, CTX-01..04, ACT-01..04 | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L247-L285` |
| 3 | Mapa conceptual por escenario, artefacto y síntoma | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L287-L324` |
| 4 | Anatomía: dónde vive, paquetes, carpetas, namespace, `.runsettings` | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L326-L487` |
| 5 | Qué testear: tres filtros, cobertura del lab, `data-testid`, antipatrones | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L489-L619` |
| 6 | Cómo se escribe un caso: forma, localizadores, aserciones que esperan, datos | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L621-L786` |
| 7 | Blazor con servidor: testigo, aislamiento, publicación, intermitencias, paralelismo, traza | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L788-L1167` |
| 8 | Workflows de GitHub Actions: principio, tres workflows, merge, `workflow_dispatch` | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L1169-L1548` |
| 9 | Evidencias: qué se verificó, qué no, dos errores frecuentes | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L1550-L1629` |
| A–F | Plantilla de clase base, plantilla de caso, listas C.1–C.3, glosario, fuentes, ruta | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L1631-L1816` |

### §3.3 `Test-Guide/`: tres documentos con marco propio

| Documento | Para quién | Secciones clave | Criterio en una línea |
|---|---|---|---|
| `Panorama-De-Pruebas-Automatizadas` | Quien ya hizo E2E y debe probar API, MAUI o dominio | §2 marco S1–S6 · §3 taxonomía · §4 capas de Clean Architecture · §8 mapa | `Guides/Testing/Lab-E2E.WebBlazor-Guides/Test-Guide/Panorama-De-Pruebas-Automatizadas.md#L1028-L1030` |
| `Pruebas-Unitarias-Y-Arquitectura` | Primera prueba sin navegador; qué doblar | §2 cinco propiedades · §3–4 dominio y aplicación · §5 dobles · §6–7 MVVM y MAUI | `Guides/Testing/Lab-E2E.WebBlazor-Guides/Test-Guide/Pruebas-Unitarias-Y-Arquitectura.md#L474-L476` |
| `Pruebas-De-Interfaz-Por-Pantalla` | Probar `MovilidadUrbana.MAUI` sin DOM | §3 tres niveles de localización · §4 herramientas · §5 lo hecho con un teléfono real | `Guides/Testing/Lab-E2E.WebBlazor-Guides/Test-Guide/Pruebas-De-Interfaz-Por-Pantalla.md#L467-L469` |

Anclas declaradas por el README: archivos de `Lab-E2E.WebBlazor` en el commit `946d023` **[E:]**, corridas **[V]**,
fuentes de la industria consultadas el 2026-09-12 **[B: n]** y criterio propio **[C]**
(`Guides/Testing/Lab-E2E.WebBlazor-Guides/Test-Guide/README.md#L8-L10`). Lo que **no** cubre (carga, contrato
entre servicios, mutación, seguridad, cobertura, iOS, Windows, emuladores en CI) está declarado en
`Guides/Testing/Lab-E2E.WebBlazor-Guides/Test-Guide/README.md#L51-L55`.

### §3.4 El material que viaja con el corpus

| Archivo | Qué es | Dueño real del tema |
|---|---|---|
| `workflows/ci.yml` | CI para tronco con ramas de release: `push`/`pull_request` a `main` y `release/**`, `merge_group`; cancela sólo en PR | ver 08 |
| `workflows/release.yml` | Publica al empujar un tag `v*`; construye el artefacto una sola vez | ver 08 |
| `workflows/auditoria-convergencia.yml` | `git cherry` diario y en `push` a `release/**`: correcciones de release que no volvieron a `main` | ver 08 |
| `workflows/README.md` (GF-AX-WF) | Supuestos, decisiones (un solo check obligatorio «CI aprobada», permisos mínimos, sin `container:` sobre el runner propio) y estado de verificación de los tres | ver 08 |
| `Estandares-Modelo-Ramas.md`, `Guia-Practica-GitFlow.md`, `Guia-Practica-GitHubFlow.md`, `GitHub-Action-Guide.md` | Copias de las guías de ramas y Actions (owner `Lab-GitFlow`) | ver 08 |
| `Nomenclatura-Convensiones-Arquitecture-Dot-Net.md` | Regla «estándar en inglés, dominio en español» y procedimiento de renombrado | ver 03 |

Disparadores: `Guides/Testing/Lab-E2E.WebBlazor-Guides/workflows/ci.yml#L11-L26`,
`Guides/Testing/Lab-E2E.WebBlazor-Guides/workflows/release.yml#L1-L12`,
`Guides/Testing/Lab-E2E.WebBlazor-Guides/workflows/auditoria-convergencia.yml#L1-L18`; tabla resumen en
`Guides/Testing/Lab-E2E.WebBlazor-Guides/workflows/README.md#L20-L30`; decisiones en
`Guides/Testing/Lab-E2E.WebBlazor-Guides/workflows/README.md#L67-L86`.

## §4 Conceptos y decisiones clave

### §4.1 La cadena y el vocabulario (superficie / promesa / estado)

```text
situación → propósito → actos → superficies → recurso → estados → pantallas → identificadores → casos
└──────── Del-Requerimiento-Al-Caso ────────┘  └─ casos de diseño ─┘  └──── Beginner ────┘
```
(`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Mapa-Del-Conjunto.md#L54-L72`)

| # | Concepto | Qué es | Dónde vive en la prueba |
|---|---|---|---|
| 1 | Acto | Unidad de trabajo que alguien necesita terminar | — (previo al código) |
| 2 | Superficie | Recorte con una promesa propia | La clase `[TestFixture]` |
| 3 | Recurso | Forma de diálogo elegida (formulario, asistente…) | Helpers e identificadores; **no se prueba en sí** |
| 4 | Estado de partida | Precondición | `[SetUp]` |
| 5 | Promesa del acto | Compromiso central («queda registrada») | Un `[Test]`, recorriendo **y recargando** |
| 6 | Promesas del recurso | Lo que agrega el diálogo («vuelvo atrás y no pierdo nada») | Un `[Test]` por cada una |
| 7 | Promesa negativa | Lo que **no** se puede hacer | Un `[Test]`; a veces comparando dos observaciones |
| 8 | Estado | Situación en que queda la superficie | Una aserción `Expect(...)`, nunca un caso propio |
| 9 | Identificador | Nombre para actuar desde afuera | `data-testid` → `GetByTestId` |
| — | Testigo | La app avisando que ya es interactiva | La clase base |
| — | Regla de dominio | «La edad mínima es 16» | Prueba **unitaria** |

Fuente: `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Mapa-Del-Conjunto.md#L76-L113`. Criterios de clase y
método: una clase por superficie (si el `[SetUp]` no sale natural, es un recorrido) y **un caso, un motivo de falla**
(`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Mapa-Del-Conjunto.md#L115-L125`).

**El segundo eje** (cuándo, dónde, quién) es el marco de la Beginner; el Mapa los cruza en **ESC-01**, donde se
aplican las cinco preguntas (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Mapa-Del-Conjunto.md#L127-L141`):

| Eje | Valores (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L253-L285`) |
|---|---|
| Escenarios | ESC-01 pantalla nueva · ESC-02 cambio en un PR (la CI corre la regresión) · ESC-03 prueba intermitente · ESC-04 despliegue (humo contra la URL) · ESC-05 regresión de fondo (todos los navegadores) |
| Contextos | CTX-01 máquina de desarrollo · CTX-02 runner de CI (headless) · CTX-03 entorno ya desplegado (no se levanta nada) · CTX-04 emulación móvil |
| Actores | ACT-01 quien desarrolla · ACT-02 QA / analista · ACT-03 DevOps · ACT-04 PO / autoridad de cambio |

### §4.2 Del requerimiento al caso (método propuesto, E2E-04)

- **Es un método propuesto, no práctica asentada**: los tres casos de diseño parten de pantallas ya hechas
  (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Del-Requerimiento-Al-Caso.md#L66-L73`).
- **Punto cero**: nadie llega con un requerimiento sino con una situación a cierta altura (solución, decisión,
  síntoma, meta, exploración) y a cada una le corresponde un movimiento (subir, al costado, bajar, acompañar)
  (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Del-Requerimiento-Al-Caso.md#L139-L158`).
- **Cinco preguntas de ida**: P1 actos · P2 quién · P3 si abandono, ¿queda algo hecho? · P4 qué tiene que estar
  listo · P5 qué puede faltar, fallar o tardar (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Del-Requerimiento-Al-Caso.md#L242-L296`).
- **El recurso se deriva** de si el acto es divisible y si sus partes prometen solas: formulario, asistente,
  pestañas, maestro-detalle, ABM, modal, página de llegada; el par que más se confunde es asistente contra
  pestañas (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Del-Requerimiento-Al-Caso.md#L298-L330`).
- **Evidencia declarada**: cuatro recursos existen en el laboratorio (formulario, asistente, ABM, modal); pestañas,
  maestro-detalle, página de llegada y el buscador modal de §6.5 son **analogía, a usar como hipótesis**
  (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Del-Requerimiento-Al-Caso.md#L632-L662`).

### §4.3 Decisiones técnicas del laboratorio E2E

| Decisión | Por qué | Cita |
|---|---|---|
| Proyecto .NET con `Microsoft.Playwright.NUnit`, no carpeta Node | El Explorador de pruebas de Visual Studio no integra el runner JS de Playwright; la otra opción (la de eShop) es igual de defendible; lo indefendible es tener las dos | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L328-L344` |
| Heredar de `PageTest` | Contexto y página nuevos por prueba; jerarquía `PlaywrightTest` → `BrowserTest` → `ContextTest` → `PageTest` | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L365-L373` |
| Paquetes fijados: `Microsoft.Playwright.NUnit` 1.62.0, `NUnit` 4.3.2, `NUnit3TestAdapter` 5.0.0, `Microsoft.NET.Test.Sdk` 17.14.0 | Es el único paquete específico de E2E; el resto es andamiaje de cualquier proyecto de pruebas | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L346-L362` |
| `[SetUpFixture]` en el namespace **raíz** de las pruebas aunque el archivo esté en `Infrastructure/` | En un namespace hijo no corre: la URL base llega vacía | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L400-L418` |
| `Infrastructure/` separada; una clase por pantalla; método = frase del caso | Legibilidad del reporte y reparto del paralelismo | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L375-L398` |
| Tres filtros: valor, riesgo de integración, costo de detectarlo de otro modo | Pasa tres: se escribe; dos: se discute; uno: va más abajo | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L491-L503` |
| Persistencia verificada **recargando**; formato `es-AR` fijado con `Locale` | Sin recarga se prueba el circuito, no la base | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L519-L535` |
| `data-testid` lo escribe quien escribe la vista | Agregarlo desde las pruebas vuelve cada caso una negociación | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L547-L563` |
| Testigo de interactividad `estado-app` | Un click antes del circuito se pierde sin rastro | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L804-L834` |
| Aislamiento por cookie de sesión en la app | Base SQLite compartida: las pruebas se pisan | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L836-L850` |
| El fixture publica la app e instala el navegador | Se prueba el binario publicado; CI publica autocontenido `linux-x64` una vez para toda la matriz | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L896-L912` |
| `ParallelScope.Fixtures`; workers sólo en `.runsettings` | `Children` rompe la integración Playwright-NUnit; el número en dos lugares diverge | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L1007-L1031` |
| Traza escrita a mano en `[TearDown]` | El adaptador .NET no tiene `trace: on-first-retry` | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L1082-L1096` |
| Un workflow reutilizable dice cómo; varios dicen cuándo | Evita pasos copiados y desactualizados | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L1184-L1206` |
| El merge se bloquea por protección de rama, no por el YAML | Que la CI corra no impide nada por sí solo | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L1296-L1312` |
| Un caso vive donde está la promesa que verifica, no donde está el dato que usa | Evita duplicar casos entre superficies | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Caso-Encuesta-Page.md#L337-L337` |
| Una corrección se hace en el documento dueño del tema; los demás enlazan | «Una configuración duplicada no es redundancia, es una contradicción esperando fecha» | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Mapa-Del-Conjunto.md#L160-L166` |

### §4.4 Catálogo de intermitencias (resumen)

| Síntoma | Causa | Corrección |
|---|---|---|
| Falla en CI, pasa local | Interacción antes de la interactividad | Testigo (§7.2 de la guía) |
| Falla sólo en paralelo | Estado compartido | Sesión por prueba |
| Falla en máquinas cargadas | Espera fija corta | Aserción con reintento |
| Falla en modales | Click durante animación | Estado del componente en vez de JS de terceros |
| Falla según el runner | Cultura o zona horaria | `Locale` y `TimezoneId` |
| Verde que no probó nada | Emulación móvil que cae a escritorio | Fallar si falta el descriptor |
| Falla cada tantas corridas, sólo en CI | Causa desconocida | Abrir la traza del caso fallido |
| Chromium muere en contenedor | `/dev/shm` chico | `--disable-dev-shm-usage` o `--shm-size` (medido innecesario a esta escala) |

Fuente: `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L986-L1005`. La versión corta, con
`@bind:event="oninput"`, `[SetUpFixture]` en namespace hijo y `WorkingDirectory`, está en
`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Quick-Guide-ABM.md#L294-L309`.

### §4.5 Los tres casos de diseño

| Caso | Superficie | Lo que enseña | Cita |
|---|---|---|---|
| HolaMundo | Interactiva (`InteractiveServer`) | Definiciones, cinco preguntas de la frase; «lo que la prueba necesita nombrar se declara en el marcado» | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Caso-HolaMundo-Page.md#L847-L861` |
| Login | SSR estático, sin testigo | Un ingreso interactivo no puede emitir la cookie: la restricción es del protocolo; la promesa tiene dos sujetos (usuario y adversario) | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Caso-Login-Page.md#L117-L145`, `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Caso-Login-Page.md#L181-L195` |
| Encuesta | Asistente de tres pasos | Un acto divisible es **una** superficie con estados; dos promesas quedaron sin caso | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Caso-Encuesta-Page.md#L341-L382` |

### §4.6 Procedencia del vocabulario (Marco)

Tres tradiciones: I especificación formal (promesa: Meyer; safety/liveness; la promesa negativa es una
**hiperpropiedad** 2-safety), II diseño centrado en el uso (superficie: contextos de interacción de Constantine
y Lockwood; estados: UI Stack), III especificación ejecutable (frase antes del caso, Arrange–Act–Assert; el
testigo es un `IdlingResource` de Espresso hecho a mano)
(`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Marco-La-Superficie-Verificable.md#L48-L60`,
`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Marco-La-Superficie-Verificable.md#L321-L340`). Lo que declara
como aporte propio: la cadena completa, el corte por promesa verificable, la distinción de estados por salida
ofrecida, la ausencia declarada en el sitio y la promesa de dos sujetos
(`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Marco-La-Superficie-Verificable.md#L356-L372`).

### §4.7 Más allá del navegador (Test-Guide)

| Escenario | Pregunta | Tipo | Herramienta .NET |
|---|---|---|---|
| S1 Regla | ¿La regla decide bien para cada entrada? | Unitaria pura | NUnit/xUnit/MSTest, `[TestCase]` |
| S2 Caso de uso | ¿El servicio con colaboradores da resultado y errores por campo? | Unitaria con dobles o integración | dobles a mano o biblioteca |
| S3 Contrato | ¿El proceso cumple su protocolo? | Integración en proceso | `WebApplicationFactory` |
| S4 Superficie | ¿La pantalla cumple su promesa? | E2E por navegador o por árbol de accesibilidad | Playwright.NUnit · Appium + UIAutomator2 |
| S5 Persistencia | ¿Se recupera igual con el motor real? | Integración con la base | EF Core sobre el motor real |
| S6 Regresión visual y de plataforma | ¿Se ve y comporta bien en este dispositivo, tamaño y sistema? | Por pantalla en el dispositivo | capturas, `adb` |

Fuentes: `Guides/Testing/Lab-E2E.WebBlazor-Guides/Test-Guide/Panorama-De-Pruebas-Automatizadas.md#L422-L460` y
`Guides/Testing/Lab-E2E.WebBlazor-Guides/Test-Guide/Panorama-De-Pruebas-Automatizadas.md#L952-L976`. Contextos:
C-Web, C-API, C-Móvil, C-Escritorio (fuera de lo verificado), C-CI. Cantidades del mapa: UnitTests 49 · MAUI.Tests 18 ·
ApiWeb.Tests 13 · E2ETests 22 (`Guides/Testing/Lab-E2E.WebBlazor-Guides/Test-Guide/README.md#L23-L38`).
Unitaria según las cinco propiedades de Microsoft (rápida, aislada, repetible, autoverificable, oportuna)
(`Guides/Testing/Lab-E2E.WebBlazor-Guides/Test-Guide/Pruebas-Unitarias-Y-Arquitectura.md#L65-L78`). En MAUI se
conectó un teléfono real por USB a un contenedor dueño único de `adb`
(`Guides/Testing/Lab-E2E.WebBlazor-Guides/Test-Guide/Pruebas-De-Interfaz-Por-Pantalla.md#L223-L241`).

- **Hueco declarado [C]**: la capa de aplicación no tiene suite propia; sus servicios se ejercitan desde la API
  (13) y los ViewModels (18) con el repositorio real sobre SQLite
  (`Guides/Testing/Lab-E2E.WebBlazor-Guides/Test-Guide/Panorama-De-Pruebas-Automatizadas.md#L566-L584`).
- **Criterio**: «cada prueba responde una sola pregunta, con el sistema bajo prueba más chico que pueda
  responderla» (`Guides/Testing/Lab-E2E.WebBlazor-Guides/Test-Guide/Panorama-De-Pruebas-Automatizadas.md#L1028-L1030`).
- **Lo que sólo vio el teléfono**: el teclado numérico es-AR convirtió «12,5» en «125», que pasó el dominio, la
  aplicación y las 18 pruebas del ViewModel; es el argumento del documento
  (`Guides/Testing/Lab-E2E.WebBlazor-Guides/Test-Guide/Pruebas-De-Interfaz-Por-Pantalla.md#L303-L318`).
- **Suite Appium** (`MovilidadUrbana.MAUI.UITests`, UIAutomator2): cinco casos, esperas por condición, `[SetUpFixture]`
  en el namespace raíz, no paralela; no corre en CI (`android.yml` sólo compila el APK)
  (`Guides/Testing/Lab-E2E.WebBlazor-Guides/Test-Guide/Pruebas-De-Interfaz-Por-Pantalla.md#L320-L354`).

### §4.8 Nomenclatura (lo que explica el renombrado)

Regla: «lo que viene del estándar va en inglés; lo que viene del problema va en español»; se aplicó a
`Lab-E2E.WebBlazor` el 2026-09-18 (commits `946d023` y `e9dea2a` de ese repo)
(`Guides/Testing/Lab-E2E.WebBlazor-Guides/Nomenclatura-Convensiones-Arquitecture-Dot-Net.md#L1-L11`). Tabla de
decisión: `Guides/Testing/Lab-E2E.WebBlazor-Guides/Nomenclatura-Convensiones-Arquitecture-Dot-Net.md#L27-L40`;
procedimiento de renombrado en seis pasos: `Guides/Testing/Lab-E2E.WebBlazor-Guides/Nomenclatura-Convensiones-Arquitecture-Dot-Net.md#L83-L186`.
Por eso la copia vigente dice `Infrastructure/TestAppServer.cs`, `E2ETestBase`, `AssemblyParallelism`,
`NavigationTests`, y la vieja `Infraestructura/ServidorDeLaAplicacion.cs`, `PruebaE2E`, `NavegacionTests`.

## §5 Laboratorios y ejemplos

El laboratorio **no está en este repositorio**: es `Lab-E2E.WebBlazor` (aplicación `MovilidadUrbana.Web`, más
`WebBlazor.HolaMundo` y la superficie de ingreso de `WebBlazor.Login`; desde el 2026-09-12 reúne también las del
antiguo `Lab-E2E.WebBlazor.Base`) (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Del-Requerimiento-Al-Caso.md#L632-L646`,
`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Template-SDD-Aplicado.md#L7-L8`). Lo que el corpus registra de él:

| Suite | Casos | Medición | Cita |
|---|---:|---|---|
| `MovilidadUrbana.E2ETests` | 22 (4 navegación + 9 localidades + 9 encuesta) | chromium 7 s, firefox 13 s, webkit 15 s, móvil 6 s (2026-08-23); 9 s con traza (2026-08-24) | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L1552-L1583` |
| `MovilidadUrbana.UnitTests` | 49 | 27 ms (2026-08-24) | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L1572-L1577` |
| ídem, otra corrida | 49 | 25 ms **[V 2026-09-12]** | `Guides/Testing/Lab-E2E.WebBlazor-Guides/Test-Guide/Pruebas-Unitarias-Y-Arquitectura.md#L71-L71` |
| `MovilidadUrbana.ApiWeb.Tests` / `MovilidadUrbana.MAUI.Tests` | 13 / 18 | **[V 2026-09-12]** | `Guides/Testing/Lab-E2E.WebBlazor-Guides/Test-Guide/Panorama-De-Pruebas-Automatizadas.md#L566-L584` |
| `MovilidadUrbana.MAUI.UITests` (Appium) | 5 | dos corridas 5/5 (3 min 21 s y 3 min 5 s) y una falsificación en rojo **[V 2026-09-13]** | `Guides/Testing/Lab-E2E.WebBlazor-Guides/Test-Guide/Pruebas-De-Interfaz-Por-Pantalla.md#L340-L354` |

Entorno de la verificación: imágenes `mcr.microsoft.com/dotnet/sdk:10.0` (SDK 10.0.400) y
`mcr.microsoft.com/playwright:v1.62.1-noble`; comandos del laboratorio `scripts/dotnet.sh dotnet build
Lab-E2E.WebBlazor.sln --configuration Release -warnaserror` y `scripts/pruebas.sh chromium|firefox|webkit`
(`EMULAR_MOVIL=true` para móvil) (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L1552-L1566`).
Los scripts son del laboratorio, no de este repo.

Matriz de nueve casos de un ABM (listado, alta inválida, alta con recarga, duplicado, edición, baja cancelada,
baja confirmada, vacío, aislamiento); el noveno prueba la infraestructura y se escribe una vez por proyecto;
lo que no aplica se declara «no aplica» (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Quick-Guide-ABM.md#L193-L217`).

**Lo que la guía declara no verificado**: Explorador de pruebas de Visual Studio, visor de trazas, los
workflows reales en Actions (sólo sintaxis), `NumberOfTestWorkers` sin `.runsettings`, invocación de `e2e.yml`
desde otro repo y las fuentes del anexo E (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L1585-L1594`).
Los workflows del anexo de ramas, en cambio, dicen que `ci.yml` **sí** corrió en Actions el 2026-08-25 y que
`release.yml` y `auditoria-convergencia.yml` siguen sin verificar en Actions
(`Guides/Testing/Lab-E2E.WebBlazor-Guides/workflows/README.md#L95-L114`); son afirmaciones de fechas distintas
sobre workflows distintos, no una contradicción.

Cómo se usa: las guías no se ejecutan desde Lab-Documentos. Para reproducir hace falta clonar `Lab-E2E.WebBlazor`
(sin verificar su ubicación pública) y seguir `Quick-Guide-Primer-Proyecto` §1 (`dotnet new nunit` + paquete
`Microsoft.Playwright.NUnit`) (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Quick-Guide-Primer-Proyecto.md#L26-L39`).

## §6 Relaciones con otros índices

| Tema | Relación | Índice |
|---|---|---|
| Modelo de ramas, GitFlow/GitHub Flow, GitHub Actions, anexo de workflows | Las copias de este dominio duplican las de `Guides/GitFlow/` y `Guides/Despliegue/` | ver 08 |
| Organización y nomenclatura de soluciones .NET | La guía de nomenclatura de acá es la regla aplicada al laboratorio | ver 03 |
| Arquitectura .NET, Clean Architecture y su laboratorio | `Test-Guide` mapea capas a tipos de prueba | ver 05 |
| Pruebas de API REST | `Pruebas-de-API.md` de la guía REST trata el escenario S3 desde el diseño de la API | ver 04 |
| Plantillas de casos y plan de pruebas de la documentación técnica | `Test-Plan.md` y `Test-Cases.md` de 60-Desarrollo | ver 01 |
| SDEI: mini demo MovilidadUrbana fijada a `Lab-E2E.WebBlazor` | Mismo laboratorio, otro uso | ver 12 |
| Estrategia de pruebas del Framework Concept | Otra estrategia: contenido en Chromium headless; bUnit y contrato con Playwright quedan para el tramo siguiente (`Concepts/Framework-Concept/04-Estrategia-De-Pruebas.md#L175-L182`) | ver 13 |
| Capa de IA en .NET | Su caso (Movilidad Urbana) se copió de `Lab-E2E.WebBlazor`; pruebas y evaluación propias | ver 09 |
| Metodología SDD y guía UX/UI | Vecinas de `Template-SDD-Aplicado` y del vocabulario superficie/estado; las tres bases que ese documento aplica no están en el repo (§7.4) | ver 10 y ver 11 |
| Frontmatter, `doc_id`, marcas `[E]`/`[V]`/`[C]`/`[F]`/`[B]`, prefijos ESC/CTX/ACT y S/C | Transversal | ver 14 |
| Mapa del repositorio y copias vigentes | — | ver 00 |

## §7 Hallazgos del dominio

### §7.1 Vigencia: dos copias del E2E-00 y el E2E-01

| Evidencia | `E2E-Guide/` (vieja) | `Lab-E2E.WebBlazor-Guides/E2E-Guide/` (vigente) |
|---|---|---|
| Frontmatter | idéntico: E2E-00 `last_review` 2026-08-23, E2E-01 2026-08-24 | idéntico (no se actualizó tras el renombrado) |
| Nombres del laboratorio | `Infraestructura/ServidorDeLaAplicacion.cs`, `PruebaE2E.cs`, `NavegacionTests.cs` (`Guides/Testing/E2E-Guide/Beginner-Guide.md#L375-L379`) | `Infrastructure/TestAppServer.cs`, `E2ETestBase.cs`, `NavigationTests.cs` (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L379-L383`), con restos sin renombrar (§7.4) |
| Coincide con el renombrado del 2026-09-18 | No | Sí (§4.8) |
| Bloque «De qué va / Para quién / Qué deja» | No | Sí (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L16-L18`) |
| Índice en Quick-Guide-ABM | No | Sí (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Quick-Guide-ABM.md#L29-L44`) |
| Hermanos (Mapa, Casos, Del-Requerimiento) | Ninguno | Los 9 restantes |
| Diferencias medidas con `diff` | — | 4 líneas de encabezado, rutas `../../` → `../../../` y los nombres renombrados |

**Conclusión**: la vigente es `Lab-E2E.WebBlazor-Guides/E2E-Guide/`. La carpeta `E2E-Guide/` es un remanente
anterior al 2026-09-18 que ninguna otra guía enlaza (búsqueda con `grep` de `Testing/E2E-Guide` en el repo: sin
resultados fuera del dominio). El frontmatter no permite distinguirlas: la evidencia es el contenido.

### §7.2 Las copias de ramas y Actions: más nuevas en nombres, rotas en enlaces

| Copia en `Testing/Lab-E2E.WebBlazor-Guides/` | Original | Diferencia medida (`diff`) |
|---|---|---|
| `Estandares-Modelo-Ramas.md` (2 034) | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/` (2 029) | 31 líneas: «De qué va», enlaces aplanados, `Persistence` vs `Persistencia` |
| `Guia-Practica-GitFlow.md` (1 183) | `Guides/GitFlow/Git-Flow-Guides/GitFlow-Practice-Guide/` (1 178) | 41 líneas: además `TestAppServer` vs `ServidorDeLaAplicacion` |
| `Guia-Practica-GitHubFlow.md` (1 072) | `Guides/GitFlow/Git-Flow-Guides/GitHubFlow-Practice-Guide/` (1 067) | 27 líneas: `LocalidadRepository` vs `RepositorioDeLocalidades` |
| `GitHub-Action-Guide.md` (2 978) | `Guides/Despliegue/GitHub-Action-Guide/` (2 974) | 14 líneas: «De qué va» y enlaces |
| `workflows/*.yml` (3) | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Anexos/workflows/` | 0 líneas: idénticos |
| `workflows/README.md` (114) | ídem `Anexos/workflows/README.md` (103) | 15 líneas: «De qué va», índice y enlaces |

Ejemplo del renombrado: `Guides/Testing/Lab-E2E.WebBlazor-Guides/Guia-Practica-GitFlow.md#L207-L207` frente a
`Guides/GitFlow/Git-Flow-Guides/GitFlow-Practice-Guide/Guia-Practica-GitFlow.md#L202-L202`. Lectura: los
originales tienen los nombres viejos y 39 enlaces rotos en 7 archivos (ver 08 §8.1); las copias, los nombres actuales del laboratorio y
19 enlaces rotos (§7.3). Ninguna de las dos es vigente del todo: conviene unificar (decisión de 08 y 00).

### §7.3 Enlaces rotos (comprobados)

Método: script propio que resuelve cada `](ruta)` relativo de los `.md` del dominio contra el árbol de ed622b1
(sin anclas, sin URL externas) y prueba si el destino existe. Resultado: **73 enlaces rotos en 13 archivos**.

| Patrón | Rotos | Archivos | Causa |
|---|---:|---|---|
| `../../../Lab-E2E.WebBlazor/…` (y `../../` en la copia vieja) | 54 | Casos (Encuesta 22, HolaMundo 19, Login 3), Marco 2, Beginner 3+3, Quick-ABM 1+1 | El laboratorio es otro repositorio; las rutas suponen un workspace hermano |
| `Anexos/workflows/…` | 16 | Estandares 10, GitFlow 3, GitHubFlow 2, GHA 1 | La copia aplanó carpetas: acá es `workflows/`, no `Anexos/workflows/` |
| `../../Guia-Practica-GitFlow.md` y `../README.md` | 3 | workflows/README 2, GHA 1 | Profundidad de la ubicación original; `Guides/Testing/README.md` no existe |

Además (no son enlaces markdown, no entran en la cuenta): las marcas **[E: ruta]** apuntan a rutas del laboratorio
y no se comprueban desde este repo. Las tres imágenes de `Imagenes/` existen.

### §7.4 Calidad y forma

- **12 de 23 `.md` con frontmatter**; sin él: Caso-HolaMundo, Caso-Login, Marco, Quick-Guide-Primer-Proyecto,
  Template-SDD-Aplicado, Notas.GitHub, Nomenclatura y los cuatro de `Test-Guide/`. El Mapa pide mirar
  `doc_type` y `confidence` primero (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Mapa-Del-Conjunto.md#L206-L222`).
- `Quick-Guide-Primer-Proyecto`: título duplicado «(E2E) E2E», línea 1 vacía y «La tabla de arriba» sin tabla
  (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Quick-Guide-Primer-Proyecto.md#L1-L15`).
- Los tres de `Test-Guide/` se presentan como de «`Guides/Test-Guide/`», ruta que no existe
  (`Guides/Testing/Lab-E2E.WebBlazor-Guides/Test-Guide/Panorama-De-Pruebas-Automatizadas.md#L7-L7`).
- Nombre de archivo con errata: `Nomenclatura-Convensiones-Arquitecture-Dot-Net.md` (mezcla idiomas y «Convensiones»).
- **Tres vocabularios de marco** conviven: ESC/CTX/ACT de la Beginner, S1–S6/C-* del Panorama y el eje
  superficie/promesa/estado; el Mapa cruza el primero con el tercero (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Mapa-Del-Conjunto.md#L127-L141`), pero ninguno cruza S1–S6 con ESC-01..05.
- `Template-SDD-Aplicado` cita tres bases (`Knowledge-Template-HTML-SDD-Default.md` y otras) que no están en el
  repo (búsqueda por nombre: sin resultados) (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Template-SDD-Aplicado.md#L1-L20`).
- **Contradicción interna de la Beginner §5.2**: dice que el laboratorio «no tiene ninguna prueba unitaria» y es
  una deuda (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L514-L520`), y veinte líneas
  después cita `tests/MovilidadUrbana.UnitTests` con 49 casos (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L535-L540`),
  sumados el 2026-08-24 (§9.1). La advertencia quedó vieja; vale la cifra.
- **Renombrado a medias en la copia vigente**: la tabla del §3.2 dice `Infrastructure/ServidorDeLaAplicacion.cs`,
  `Infrastructure/PruebaE2E.cs` y `Infrastructure/ParalelismoDelEnsamblado.cs` (carpeta nueva, archivo viejo)
  (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L305-L308`), contra el árbol del §4.3, que
  ya usa `TestAppServer.cs`, `E2ETestBase.cs` y `AssemblyParallelism.cs`; el ejemplo de namespace equivocado
  sigue diciendo `.Infraestructura` (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L415-L415`,
  `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Quick-Guide-ABM.md#L111-L111`).
- La guía de nomenclatura remite a `Guides/Arquitectura/Dot-NET-Arquitectura-Guide.md` con prefijo de workspace;
  esa ruta no existe: la guía está en `Guides/Dot-NET-Arquitectura-Guide/`
  (`Guides/Testing/Lab-E2E.WebBlazor-Guides/Nomenclatura-Convensiones-Arquitecture-Dot-Net.md#L205-L205`).
- `Quick-Guide-Primer-Proyecto` además: «epxlorador» en un título y el bloque titulado `e2e.yml` cuando el árbol
  muestra `e2e-holamundo.yml` (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Quick-Guide-Primer-Proyecto.md#L231-L242`).

### §7.5 Higiene de repo público

- La etiqueta del runner autoalojado (nombre de un host interno) aparece **27 veces en 12 archivos** del dominio
  (workflows, guías de ramas, Beginner, Quick-Guide-Primer-Proyecto y Notas.GitHub). No se transcribe acá.
- `Pruebas-De-Interfaz-Por-Pantalla` §5.1 transcribe la salida de `adb devices` con el número de serie del
  teléfono de prueba (`Guides/Testing/Lab-E2E.WebBlazor-Guides/Test-Guide/Pruebas-De-Interfaz-Por-Pantalla.md#L229-L234`).
- `Notas.GitHub` es una nota operativa a medio redactar: mezcla la opción para repos privados con un repo
  declarado público y propone «poner el repo en privado» (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Notas.GitHub.md#L9-L19`).
  El riesgo de fondo (en `pull_request` un runner propio ejecuta código sin revisar) está mejor explicado en
  `Guides/Testing/Lab-E2E.WebBlazor-Guides/workflows/README.md#L40-L60`.

### §7.6 Hallazgos que el propio corpus declara (anotados, no resueltos)

- **Login**: el `<NotAuthorized>` de `Routes.razor` es camino muerto (el middleware de cookies redirige antes con
  `returnurl`) y el mensaje `SesionRequerida` nunca se muestra; las pruebas se ajustaron a lo que la app hace
  (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Caso-Login-Page.md#L394-L419`).
- **Encuesta**: el paso direccionable `/encuesta/{Paso}` (la regla que impide saltear pasos) y el fallo al registrar
  (`boton-procesando`) no tienen caso; verificado el 2026-09-04
  (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Caso-Encuesta-Page.md#L341-L382`).
- **Beginner §9.3**: dos derivas reales entre documentación y sistema (un comentario de CI que prometía un reporte
  HTML inexistente; el número de workers declarado en dos lugares)
  (`Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L1596-L1617`).

## §8 Para la pregunta X, leé la fuente Y

| Pregunta | Fuente |
|---|---|
| ¿Por dónde empiezo según mi rol (QA, DevOps, PO)? | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Mapa-Del-Conjunto.md#L190-L204` |
| ¿Qué documento es dueño de cada tema (dónde corregir)? | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Mapa-Del-Conjunto.md#L160-L188` |
| ¿Cómo creo el proyecto NUnit + Playwright? | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Quick-Guide-Primer-Proyecto.md#L26-L39` |
| ¿Qué paquetes y qué clase base? | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L346-L373` |
| ¿Qué va en `.runsettings`? | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L419-L456` |
| ¿Qué recorridos automatizo y cuáles no? | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L491-L503` |
| ¿Qué antipatrones evitar? | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L565-L619` |
| ¿Cómo localizo y afirmo sin `sleep`? | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L660-L713` |
| ¿Cómo siembro y aíslo datos? | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L715-L786` |
| El click no hace nada a veces (Blazor Server) | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L804-L834` |
| La prueba es intermitente | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L986-L1005` y lista `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L1763-L1771` |
| ¿Cuánto paralelizo? | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L1007-L1031` |
| ¿Cómo diagnostico un rojo / guardo la traza? | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L1064-L1167` |
| ¿Cómo se arma `e2e.yml` reutilizable y su matriz? | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L1208-L1294` |
| ¿Cómo bloqueo el merge si falla? | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L1296-L1359` |
| Prueba de humo contra un entorno desplegado | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L1361-L1439` |
| Plantilla de clase base y de caso | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Beginner-Guide.md#L1631-L1736` |
| Camino corto para otro ABM | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Quick-Guide-ABM.md#L81-L293` |
| Me llega un pedido difuso: ¿cómo llego a casos? | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Del-Requerimiento-Al-Caso.md#L139-L296` |
| ¿Asistente o pestañas? ¿Modal? | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Del-Requerimiento-Al-Caso.md#L298-L387` |
| ¿Qué promesas trae cada recurso? | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Del-Requerimiento-Al-Caso.md#L388-L511` |
| ¿Superficie con login: qué cambia? | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Caso-Login-Page.md#L181-L221` |
| ¿De dónde salen «promesa» y «superficie»? | `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/Marco-La-Superficie-Verificable.md#L374-L394` |
| ¿Qué tipo de prueba para regla, servicio, API, base? | `Guides/Testing/Lab-E2E.WebBlazor-Guides/Test-Guide/Panorama-De-Pruebas-Automatizadas.md#L952-L976` |
| ¿Qué prueba cada capa de Clean Architecture? | `Guides/Testing/Lab-E2E.WebBlazor-Guides/Test-Guide/Panorama-De-Pruebas-Automatizadas.md#L533-L601` |
| ¿Qué doblo y qué dejo real? | `Guides/Testing/Lab-E2E.WebBlazor-Guides/Test-Guide/Pruebas-Unitarias-Y-Arquitectura.md#L227-L288` |
| ¿Cómo pruebo un ViewModel MAUI? | `Guides/Testing/Lab-E2E.WebBlazor-Guides/Test-Guide/Pruebas-Unitarias-Y-Arquitectura.md#L289-L402` |
| ¿Cómo pruebo una app MAUI sin DOM? | `Guides/Testing/Lab-E2E.WebBlazor-Guides/Test-Guide/Pruebas-De-Interfaz-Por-Pantalla.md#L91-L222` |
| ¿Qué workflows copio para tronco + release? | `Guides/Testing/Lab-E2E.WebBlazor-Guides/workflows/README.md#L20-L87` (original en ver 08) |
| ¿Cómo renombro una solución a «inglés/español»? | `Guides/Testing/Lab-E2E.WebBlazor-Guides/Nomenclatura-Convensiones-Arquitecture-Dot-Net.md#L83-L186` |

## Fuentes

`Guides/Testing/**`

- Corpus vigente: `Guides/Testing/Lab-E2E.WebBlazor-Guides/E2E-Guide/` (11 `.md` + 3 PNG, sólo nombre).
- Copia vieja comparada con `diff`: `Guides/Testing/E2E-Guide/Beginner-Guide.md`, `Guides/Testing/E2E-Guide/Quick-Guide-ABM.md`.
- `Guides/Testing/Lab-E2E.WebBlazor-Guides/Test-Guide/` (4), `workflows/` (4), guías de ramas y Actions (4) y
  `Nomenclatura-Convensiones-Arquitecture-Dot-Net.md`.
- Originales comparados con `diff` (dominio de 08): `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md`,
  `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Anexos/workflows/`, `Guides/GitFlow/Git-Flow-Guides/GitFlow-Practice-Guide/Guia-Practica-GitFlow.md`,
  `Guides/GitFlow/Git-Flow-Guides/GitHubFlow-Practice-Guide/Guia-Practica-GitHubFlow.md`,
  `Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md`.
- `Guides/README.md` (entrada a `Testing/`), `CHANGELOG.md` (sin entrada propia del corpus E2E; búsqueda por
  «Lab-E2E», «Testing/» y «corpus»).
- Búsquedas de relaciones: `Guides/Arquitectura/Organizacion-Estilo-Rest-API/80-Implementacion-en-NET/Pruebas-de-API.md`,
  `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/60-Desarrollo/Test-Plan.md`, `Concepts/Framework-Concept/04-Estrategia-De-Pruebas.md`
  (ubicación; de la estrategia del Framework Concept sólo sus observaciones).
- Inventario de la etapa 0 (`dominio-07.md`): cantidades, binarios e historia de las carpetas.
