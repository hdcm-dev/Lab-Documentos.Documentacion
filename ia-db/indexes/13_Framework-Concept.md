# 13 · Framework Concept

> **Propósito**: destilar la guía de estudio «Framework Concept» (apps .NET MAUI con pantallas Blazor WebAssembly
> que se actualizan desde un servidor propio sin pasar por las tiendas), su libro unificado, su Conocimiento, su ADR,
> la demo compilable y los dos workflows que la verifican, para responder preguntas del dominio sin abrir los 281
> archivos y saber cuál abrir para el detalle.
> **Fuente primaria**: `Concepts/Framework-Concept/Developer-Guide.md` (`FC-GUIA-INDICE`, único índice del conjunto
> por la decisión P10, aunque quedó con el estado viejo: para el estado al día manda el libro, ver 13 §7.3) y, para leer de corrido, `Concepts/Framework-Concept/MAUI-Framework-Developer-Guide.md`
> (`FC-GUIA-LIBRO`); el estado real de la demo, en `Concepts/Framework-Concept/Demo/README.md`.
> **Vigencia**: ia-db 3.0 · Lab-Documentos main ed622b1 (2026-12-09) · generado 2026-12-10

## §1 En una pantalla

- **Qué es.** Una guía de estudio para construir una app .NET MAUI cuyas pantallas de negocio se escriben en Razor,
  corren como Blazor WebAssembly **sin AOT** dentro de un WebView y se bajan firmadas desde un canal propio; la app se
  parte en **contenedor nativo** (se instala por tienda, cambia poco) y **contenido** (se baja y se activa en el
  próximo arranque en frío). Las encuestas viajan como datos JSON versionados
  (`Concepts/Framework-Concept/Developer-Guide.md#L31-L45`).
- **Por qué así.** Google Play prohíbe que una app se actualice por otro camino que la tienda, salvo código que corre
  en una máquina virtual o intérprete con acceso indirecto a las API (JavaScript en un WebView); por eso todo acceso
  al teléfono pasa por un puente (`Concepts/Framework-Concept/Developer-Guide.md#L125-L137`).
- **Seis reglas que no se negocian**: bajar no es aplicar; nada sin firma (ECDSA P-256, el índice vence a los 30 días);
  sólo hacia adelante; el puente es un contrato; lo pendiente no se toca; ningún PR entra en rojo (`fw-ok`)
  (`Concepts/Framework-Concept/Developer-Guide.md#L171-L181`).
- **Tres capas de documentos**: la guía original (índice + `00` a `08` + `99`, 2026-10-26), el libro unificado
  (2026-11-01, 12 capítulos y 8 anexos) y el Conocimiento para arrancar proyectos (2026-11-01). La guía original
  quedó congelada a propósito (ADR-0001): el libro y la demo son lo más nuevo.
- **La demo** (261 archivos, 28 058 líneas): 9 proyectos .NET 10 (Core, Shell MAUI Android+iOS, Content Blazor WASM,
  Tools, Receptor, Shell.Diseno y tres suites NUnit), guion único `scripts/guion.sh`, compuerta local
  `scripts/ci-local.sh` y parches de «rojo provocado».
- **La CI**: `framework-concept-demo.yml` (compuerta del PR; `fw-ok` es el único check requerido de `main`) y
  `framework-concept-ios.yml` (entrega en el simulador de iOS, fuera de la compuerta). Los dos corren en runners de
  GitHub: iOS en `macos-15` desde el 2026-11-18 y la compuerta en `ubuntu-latest` desde el 2026-12-09 (ver 13 §5.6).
- **Estado abierto más importante**: el tiempo al primer render (TPR) en el teléfono de medida **NO CUMPLE** el umbral
  de 5 000 ms (`Concepts/Framework-Concept/Demo/README.md#L537-L539`).
- **Choque principal**: buena parte de la guía original quedó desactualizada frente a la demo y la CI (runner propio,
  iOS «sólo diseño», puente 1.1.0/1.2.0, citas por número de línea que se corrieron). Ver 13 §7. Entre la base de la
  2.0 (34929f2) y ed622b1 la carpeta `Concepts/Framework-Concept/` no cambió: sólo cambiaron los dos workflows
  (`git log 34929f2..ed622b1`: 574c1ee, 27a1ae9, 16a320f).

## §2 Inventario

Cantidades medidas por el inventario del dominio (281 archivos de texto, 35 455 líneas, más 1 binario).

| Grupo | Archivos | Líneas | Notas |
|---|---:|---:|---|
| Raíz: `README.md`, `Developer-Guide.md`, `MAUI-Framework-Developer-Guide.md`, `Framework-APP.md` | 4 | 3 845 | El libro solo tiene 2 865 líneas |
| Capítulos `00-Marco.md` a `08-Cohesion-Global.md` y `99-Anexos.md` | 10 | 2 479 | Todos `status: borrador`, `last_review: 2026-10-26` |
| `Conocimientos/` | 2 | 400 | Knowledge (386) + README (14) |
| `Decisiones/` | 2 | 118 | ADR-0001 (94) + README (24) |
| `Demo/` | 261 | 28 058 | + `semilla/paquetes/contenido-1.0.0.zip` (binario, no leído) |
| `.github/workflows/framework-concept-*.yml` | 2 | 555 | demo 229, ios 326 |
| **Total** | **281** | **35 455** | |

Subcarpetas de `Demo/` (de la ficha de relevamiento, contadas sobre el inventario):

| Subcarpeta | Arch. | Líneas | Qué es |
|---|---:|---:|---|
| raíz (README, DISENO, MAPA, sln, slnf, props, global.json) | 8 | 1 579 | Documentación y cadena de herramientas |
| `src/FrameworkConcept.Core/` | 55 | 4 354 | Núcleo `net10.0` sin MAUI |
| `src/FrameworkConcept.Shell/` | 81 | 9 397 | Contenedor nativo MAUI (4 105 líneas son `Data/Compilado/`, generado) |
| `src/FrameworkConcept.Content/` | 32 | 3 946 | Contenido Blazor WASM |
| `tests/` (Core 14 · Update 9 · Gate 14) | 37 | 4 753 | NUnit |
| `tools/` (Tools 11 · Receptor 8 · Shell.Diseno 2) | 21 | 1 912 | CLI de publicación, doble del servidor, diseño EF |
| `scripts/` | 6 | 942 | `guion.sh` (608), `ci-local.sh`, `contenedor.sh`, `imagen.sh`, `modelo-compilado.sh`, `humo-ios.sh` |
| `definiciones/` + `semilla/` | 6 | 656 | Encuesta como datos; semilla embebida |
| `infra/keycloak/` | 2 | 290 | Emisor OIDC de ensayo |
| `etapas/`, `versionado/`, `ci/receta/ios/`, `contenedor/`, `claves/`, `.config/` | 13 | 229 | Parches, versiones, receta iOS, Dockerfile, clave pública |

## §3 Mapa de la estructura interna: qué responde cada documento

### §3.1 Guía original (2026-10-26)

| Documento | Id | Responde | Secciones clave |
|---|---|---|---|
| `README.md` | `GUIA-PORTADA` | Por dónde empezar; aclara que no es índice | `Concepts/Framework-Concept/README.md#L22-L45` |
| `Developer-Guide.md` | `FC-GUIA-INDICE` | La idea en una página, recorrido con la demo, 10 ejercicios, rojos provocados, limitaciones | tabla de documentos `Concepts/Framework-Concept/Developer-Guide.md#L81-L104` |
| `00-Marco.md` | `FC-MARCO-REFERENCIA` | Vocabulario, siete escenarios `ESC-1`…`ESC-7`, contextos, actores, mapa «estoy acá → qué aplico» | `Concepts/Framework-Concept/00-Marco.md#L92-L157` |
| `01-Actualizacion-Sin-Tienda.md` | `FC-TEM-01` | N1: canal firmado, activación, rollback, semilla, políticas de tienda | `Concepts/Framework-Concept/01-Actualizacion-Sin-Tienda.md#L40-L143` |
| `02-Cascaron-Puente-Y-Capacidades.md` | `FC-TEM-02` | N2: puente, catálogo, predicado de compatibilidad, base local, outbox, encuestas como datos | `Concepts/Framework-Concept/02-Cascaron-Puente-Y-Capacidades.md#L41-L193` |
| `03-Integracion-Y-Versionado.md` | `FC-TEM-03` | N3: ramas, protección, líneas de versión (conceptos) | `Concepts/Framework-Concept/03-Integracion-Y-Versionado.md#L43-L156` |
| `04-Estrategia-De-Pruebas.md` | `FC-TEM-04` | N4: capas, compuerta mínima, rojos provocados | `Concepts/Framework-Concept/04-Estrategia-De-Pruebas.md#L40-L97` |
| `05-La-Demo-Como-Caso-De-Estudio.md` | `FC-TEM-05` | N5: cómo está armada la demo y de dónde sale | `Concepts/Framework-Concept/05-La-Demo-Como-Caso-De-Estudio.md#L40-L113` |
| `06-Procedimientos-PR-Integracion-Versionado.md` | `FC-TEM-06` | Los pasos: `fw-ok`, proteger `main`, qué versión sube cada cambio, fusionar y publicar | `Concepts/Framework-Concept/06-Procedimientos-PR-Integracion-Versionado.md#L180-L321` |
| `07-Red-Y-Autenticacion.md` | `FC-TEM-07` | Estado de red, política de acciones, OIDC + PKCE, desbloqueo con la seguridad del teléfono | `Concepts/Framework-Concept/07-Red-Y-Autenticacion.md#L45-L230` |
| `08-Cohesion-Global.md` | `FC-TEM-08` | Núcleos ↔ documentos, contratos entre núcleos, contradicciones resueltas | `Concepts/Framework-Concept/08-Cohesion-Global.md#L103-L116` |
| `99-Anexos.md` | `FC-ANEXO-99` | Glosario, fuentes, trazabilidad P1–P13 a folios, mapa guía↔demo, pendientes, apartamientos | `Concepts/Framework-Concept/99-Anexos.md#L193-L245` |

Cada tema `01`–`07` repite el mismo molde: Resumen ejecutivo, Definición, Aplicación por escenario, Ejemplos
concretos, Preguntas guía, Criterios de calidad, Anexo (plantilla comentada), Observaciones, Referencias; `06` agrega
§8 «Procedimientos» (apartamiento X-2) (`Concepts/Framework-Concept/99-Anexos.md#L221-L245`).

### §3.2 Libro unificado `MAUI-Framework-Developer-Guide.md` (2026-11-01, «1.0.0-borrador», reedición 04)

| Parte | Capítulo | Líneas |
|---|---|---|
| Prólogo | Cómo usar el libro; convención de marcas | `Concepts/Framework-Concept/MAUI-Framework-Developer-Guide.md#L53-L102` |
| I Fundamentos | 1 App híbrida que se actualiza sola y trabaja sin red · 2 Marco de referencia (escenarios, contextos CTX) | `Concepts/Framework-Concept/MAUI-Framework-Developer-Guide.md#L103-L572` |
| II Mecanismo | 3 OTA firmada con rollback · 4 Contenedor nativo y contrato del puente · 5 Base local y outbox · 6 Red y sesión | `Concepts/Framework-Concept/MAUI-Framework-Developer-Guide.md#L573-L1513` |
| III Ingeniería | 7 Integración y versionado · 8 Estrategia de pruebas · 9 Seguridad del entorno y cuentas en la industria | `Concepts/Framework-Concept/MAUI-Framework-Developer-Guide.md#L1514-L2033` |
| IV Práctica | 10 La demo y ejercicios · 11 Cohesión y mantenimiento de la guía | `Concepts/Framework-Concept/MAUI-Framework-Developer-Guide.md#L2034-L2364` |
| V Industria | 12 El framework en la industria (Apple 2.5.2/4.7/4.7.2, Play, SaaS de *live updates*) | `Concepts/Framework-Concept/MAUI-Framework-Developer-Guide.md#L2365-L2502` |
| Anexos | A Glosario · B Referencias R1… · C Folios y ensayos · D Mapa libro↔demo · E Marcas de estado · F Plantillas · G Diferencias con `Framework-APP.md` · H Historia de tramos y corrida fechada | `Concepts/Framework-Concept/MAUI-Framework-Developer-Guide.md#L2503-L2865` |

El libro reúne la guía original en un texto autocontenido; sus rutas son relativas a `Concepts/Framework-Concept/`
(`Concepts/Framework-Concept/MAUI-Framework-Developer-Guide.md#L17-L20`). A diferencia de la guía original, ya usa
«contenedor nativo» y registra el ensayo en el simulador de iOS 26
(`Concepts/Framework-Concept/MAUI-Framework-Developer-Guide.md#L485`). Anexo H.2 fija la última corrida fechada
(2026-11-01): `Core.Tests` 220, `Update.Tests` 102, `Gate.Tests` 56 + 2 omitidas (58 con `FC_GATE_BASE`); contrato del
puente 1.2.0 con 21 métodos, 4 eventos y 3 entradas de catálogo
(`Concepts/Framework-Concept/MAUI-Framework-Developer-Guide.md#L2834-L2852`).

### §3.3 Conocimiento, ADR y borrador

| Documento | Responde | Cita |
|---|---|---|
| `Conocimientos/Knowledge-App-Hibrida-OTA-Offline-First.md` (v1.0, Vigente, 2026-11-01) | Cuándo conviene una app híbrida con OTA y cuándo no; 13 principios P-1…P-13 con criterio; arquitectura de referencia; contrato del puente; OTA (firma, staging, rollback, economía de datos); outbox; sesión y equipos compartidos; métricas de arranque; checklist de arranque | `Concepts/Framework-Concept/Conocimientos/Knowledge-App-Hibrida-OTA-Offline-First.md#L44-L93` |
| `Conocimientos/README.md` | Convención de citas del Conocimiento (`[ruta:líneas]`, `[Libro §x]`, `[Rn]`) y marcas **propuesta** / **NO VERIFICADO** / **NO EJECUTADO** | `Concepts/Framework-Concept/Conocimientos/README.md#L11-L14` |
| `Decisiones/ADR-0001-Contenedor-Nativo.md` (aceptado, 2026-11-02) | El término «contenedor nativo» (*native shell*) reemplaza a «cascarón»; regla de uso y alcance del renombre | `Concepts/Framework-Concept/Decisiones/ADR-0001-Contenedor-Nativo.md#L31-L52` |
| `Decisiones/README.md` | Tabla de ADR; un ADR no se reescribe, se sustituye por otro | `Concepts/Framework-Concept/Decisiones/README.md#L17-L24` |
| `Framework-APP.md` | Borrador original del PO (2026-10-03): qué se quiere, el punto crítico, login, cámara, red, SQLite, puente, decisiones abiertas, riesgos | `Concepts/Framework-Concept/Framework-APP.md#L1-L4` |

### §3.4 Documentos de la demo

| Documento | Responde | Cita |
|---|---|---|
| `Demo/README.md` (541 l.) | Qué hace falta, cómo se compila y se prueba, cómo se corre, iOS, carpetas, dónde está cada decisión P1–P13 en el código, historia de tramos A1–A4 y TPR | `Concepts/Framework-Concept/Demo/README.md#L231-L246` |
| `Demo/DISENO-RED-Y-AUTENTICACION.md` (726 l.) | Diseño del incremento de red combinada, sesión OIDC, política de acciones, receptor que valida el token, contrato del puente, Keycloak de ensayo, plan de pruebas (folio 038) | `Concepts/Framework-Concept/Demo/DISENO-RED-Y-AUTENTICACION.md#L30-L50` |
| `Demo/MAPA-CASO-BASE.md` (74 l.) | De dónde sale cada archivo copiado de `MovilidadUrbana.MAUI` (Lab-E2E.WebBlazor, commit `8fb4c3a`) y qué se le cambió | `Concepts/Framework-Concept/Demo/MAPA-CASO-BASE.md#L1-L12` |
| `Demo/etapas/README.md` | Los tres parches de rojo provocado y qué tiene que pasar | `Concepts/Framework-Concept/Demo/etapas/README.md#L10-L16` |

## §4 Conceptos y decisiones clave

### §4.1 Vocabulario propio (ADR-0001)

| Término | Inglés | Qué es |
|---|---|---|
| **contenedor nativo** | *native shell* (sin. *native wrapper*) | La app MAUI de tienda: aloja el WebView, el puente y el verificador de firma; no trae pantallas de negocio |
| **app híbrida con contenido OTA** | *hybrid app with OTA content* | El modelo completo. **No es Blazor Hybrid** (que compila las pantallas en el binario) |
| **contenido web** | *web content* | Pantallas Blazor WASM que corren en el WebView |
| **paquete de actualización OTA** | *OTA update bundle* | Lo que se distribuye: se baja, se verifica la firma, se sirve desde el disco |
| cascarón (coloq.) | — | Sólo remisión; sigue vivo en nombres de archivo, código (`FrameworkConcept.Shell`, `PuenteDelCascaron`) y en la guía original |

Fuente: `Concepts/Framework-Concept/Decisiones/ADR-0001-Contenedor-Nativo.md#L31-L42`. Riesgo declarado:
`FrameworkConcept.Shell` puede confundirse con `Microsoft.Maui.Controls.Shell` (plantilla de navegación que la demo
no usa); se mitiga con una nota en el glosario, sin renombrar código
(`Concepts/Framework-Concept/Decisiones/ADR-0001-Contenedor-Nativo.md#L87-L94`). Glosario completo de la guía:
`Concepts/Framework-Concept/99-Anexos.md#L28-L79`; equivalencias de nombres del modelo: `Concepts/Framework-Concept/99-Anexos.md#L81-L89`.

### §4.2 Las trece decisiones del expediente 0001 (P1–P13)

Las marca la guía entre paréntesis. Las fija el dictamen de la ronda 2 (folio 035; algunas con folios adicionales,
p. ej. 036 para P1 y 038 para P4); el folio 037 trae el plan de aplicación A1–A5 y el cierre. Los folios están en el
repositorio de documentación, fuera de este repo (sin verificar desde acá). Trazabilidad a folios y a temas:
`Concepts/Framework-Concept/99-Anexos.md#L133-L145`.

| P | Tema | Dónde en la guía | Dónde en el código |
|---|---|---|---|
| P1 | Modelo de contenido (Blazor WASM sin AOT; encuestas como datos; TPR ≤ 5 s) | `FC-TEM-01` | `Content.csproj` (`RunAOTCompilation=false`) |
| P2 | Canal de actualización: índice firmado por canal y mayor, `expires`, retiradas | `FC-TEM-01` | `Core/Contracts/Canal/`, `Core/Update/` |
| P3 | Puente `Call(sobre)`; contrato = tabla + catálogo + transporte; rango con techo | `FC-TEM-02` | `Core/Contracts/Puente/`, `RangoDeVersion.cs` |
| P4 | Entrada del usuario (login, desbloqueo) | `FC-TEM-07` | `Core/Auth/`, `Shell/Auth/` |
| P5 | Datos locales: EF Core SQLite detrás de `IDb` | `FC-TEM-02` | `Shell/Data/` |
| P6 | Procedimiento de PR: un workflow, `fw-ok` único check, guarda de fork | `FC-TEM-03`, `FC-TEM-06` | `framework-concept-demo.yml` |
| P7 | Cuatro líneas de versión | `FC-TEM-03`, `FC-TEM-06` | `versionado/`, `VersionSemantica.cs` |
| P8 | Compuerta mínima (6 pasos) | `FC-TEM-04` | `scripts/ci-local.sh`, `tests/` |
| P9 | iOS | `FC-TEM-02`, `FC-TEM-03` | `Shell/Platforms/iOS/`, `framework-concept-ios.yml` |
| P10 | Estructura de la guía: un único índice | conjunto | — |
| P11 | Alcance de la demo (dominio copiado del caso base) | `FC-TEM-05` | `MAPA-CASO-BASE.md` |
| P12 | Capacidades: catálogo frente al manifiesto | `FC-TEM-02` | `CatalogoDeCapacidades.cs`, `ManifiestoContenido.cs` |
| P13 | Encuestas entre versiones: la respuesta viaja con su versión de definición | `FC-TEM-02` | `RespuestaDeEncuesta.cs`, `definiciones/` |

Columna «código»: la tabla del README (`Concepts/Framework-Concept/Demo/README.md#L231-L246`) cubre P1, P2, P3, P4,
P7, P12 y P13; las filas de P5, P6, P8, P9 y P11 salen de los comentarios `// P<n>` y de los workflows (por ejemplo,
P5 en `Concepts/Framework-Concept/Demo/src/FrameworkConcept.Shell/MauiProgram.cs#L30`).

### §4.3 Mecanismo de actualización (N1)

- **Ciclo**: el actualizador consulta el índice en segundo plano, baja paquete y definiciones a *staging*, verifica,
  y activa en el **próximo arranque en frío**, antes de mostrar (P2) (`Concepts/Framework-Concept/Developer-Guide.md#L173-L175`).
- **Rollback por evidencia positiva**: una versión se confirma sólo si el contenido avisa `Listo`; tras
  `CargasSinListoParaFallar = 2` cargas sin `Listo` vuelve a la anterior y la marca fallida
  (`Concepts/Framework-Concept/Demo/src/FrameworkConcept.Core/Update/Actualizador.cs#L39`). Sólo cuentan los arranques
  en que el WebView empezó a cargar la versión (pidió `_framework/dotnet.js`); el 2 es criterio de la demo, no valor de
  producto (`Concepts/Framework-Concept/Demo/README.md#L91-L97`).
- **Firma**: ES256 (ECDSA P-256 + SHA-256, formato IEEE P1363) sobre el índice, con la criptografía de la plataforma y
  sin NuGet (`Concepts/Framework-Concept/Demo/src/FrameworkConcept.Core/Update/FirmaEs256.cs#L7-L11`);
  en el repo sólo está la clave **pública** de demostración (`Demo/claves/publica-demo.pem`).
- **Valores de producto** (confirmados por el PO en el folio 036): WebView mínimo 94, iOS mínimo 16.4, vigencia del
  índice 30 días, renovación 7 días, reanudación 15 min, aviso de retiro 30 días, 3 paquetes retenidos en el servidor,
  2 versiones en el teléfono, 1 arranque hasta aplicar una obligatoria
  (`Concepts/Framework-Concept/Demo/src/FrameworkConcept.Core/Contracts/ParametrosDeProducto.cs#L10-L34`). El piso de
  iOS 16.4 lleva en el código la marca «Diseño sin ensayo, NO VERIFICADO»
  (`Concepts/Framework-Concept/Demo/src/FrameworkConcept.Core/Contracts/ParametrosDeProducto.cs#L12-L13`).
- **Semilla**: contenido 1.0.0 y definición v1 embebidos en el APK para el primer arranque sin red
  (`Demo/semilla/`, generada con `guion.sh semilla` pero versionada).

### §4.4 Contrato del puente (N2)

- **Un solo método**: `PuenteDelCascaron.Call(sobre)`; una operación nueva es una fila de la `TablaDeMetodos` y un caso
  en `DespachadorDelPuente`, no un método C# nuevo. La llamada viaja como `POST /__hwvInvokeDotNet` al mismo origen
  (`Concepts/Framework-Concept/Demo/src/FrameworkConcept.Shell/Bridge/PuenteDelCascaron.cs#L9-L17`).
- **Estado en ed622b1**: versión **1.3.0** (`Concepts/Framework-Concept/Demo/src/FrameworkConcept.Core/Contracts/Puente/ContratoDelPuente.cs#L18`,
  igual en `Demo/versionado/puente.json`); `contrato.json` (472 l.) trae 21 métodos (`actions.*`, `auth.*` ×7,
  `bridge.handshake`/`ready`, `device.info`, `documents.*` ×4, `encuestas.*` ×2, `network.status`, `outbox.*` ×2),
  4 eventos (`actions/auth/network/outbox.changed`) y 3 entradas de catálogo (`auth.session` 1.1.0, `device.info` 1.0.0,
  `network.status` 1.1.0) (`Concepts/Framework-Concept/Demo/src/FrameworkConcept.Core/Contracts/contrato.json#L1-L10`).
- **Historia**: 1.0.0 (E02) → 1.1.0 (incremento de red) → 1.2.0 (login tradicional) → 1.3.0 (eventos por
  `ScriptEnLaVista`, el mismo camino en Android e iOS) (`Concepts/Framework-Concept/Demo/DISENO-RED-Y-AUTENTICACION.md#L8`;
  `Concepts/Framework-Concept/Demo/README.md#L114-L116`). Los conteos de 1.2.0 (libro, Anexo H.2) y de 1.3.0 coinciden:
  el cambio no agregó métodos.
- **Instantánea**: `Gate.Tests` compara el código con `contrato.json`; cambiar el contrato sin subir el puente es el
  rojo r01 (`Concepts/Framework-Concept/Developer-Guide.md#L494`).
- **Ningún token cruza el puente**: el contenido recibe `auth.session`, nunca el secreto
  (`Concepts/Framework-Concept/Developer-Guide.md#L237-L242`).

### §4.5 Las cuatro líneas de versión (P7)

| Línea | Fuente única | Valor en ed622b1 | La sube… (sale por) |
|---|---|---|---|
| Contenedor nativo | `Demo/versionado/version-cascaron.props` (`ApplicationDisplayVersion` + `ApplicationVersion` entero monótono) | 1.0.0 / build 1 | permisos, XAML, código nativo, SDK, MAUI (tienda) |
| Puente | `Demo/versionado/puente.json` (= `ContratoDelPuente.Version` = `contrato.json`) | 1.3.0 | tabla de métodos, catálogo o transporte (menor o mayor) |
| Contenido | `Demo/versionado/contenido.json` (SemVer sin pre-release; el empaquetador agrega `+<commit>`) | 1.0.0 | Razor, CSS, JS del contenido (canal) |
| Definición | `version` de cada `definiciones/<encuesta>/vN.json` | v1, v2 | una encuesta: `vN.json` nuevo con `version` + 1 (canal, sin contenido nuevo) |

Más la **fase** (`Demo/versionado/fase.json` = «diseño»), desvío de nombre declarado frente a `rutas.json` de P7
(`Concepts/Framework-Concept/Demo/versionado/fase.json#L1-L4`). Qué versión sube cada cambio:
`Concepts/Framework-Concept/06-Procedimientos-PR-Integracion-Versionado.md#L276-L287`; la instantánea de `Gate.Tests`
comprueba que `puente.json`, `ContratoDelPuente.Version` y `contrato.json` coincidan.

### §4.6 Red y autenticación (FC-TEM-07, folio 038)

- Por defecto el ingreso y el desbloqueo son pantallas del contenido (`-p:FcPantallasDeSesion=Contenido`) con
  formulario propio (`-p:FcModoDeIngreso=Formulario`); el contenedor nativo canjea con Direct Access Grant (ROPC), que
  sólo habilita el emisor de ensayo; en producción corresponde OAuth 2.0 for First-Party Applications o el modo
  Navegador (RFC 8252) (`Concepts/Framework-Concept/Developer-Guide.md#L231-L245`).
- Refresh sellado en el Keystore (`BIOMETRIC_STRONG|DEVICE_CREDENTIAL`); bloqueo en frío y tras 5 min en segundo plano.
- La biometría abre un secreto, no es identidad (P-11 del Conocimiento).
- Emisor de ensayo: Keycloak 26.7.5 en contenedor, realm `fc-demo`, cliente público `fc-demo-app`
  (`Concepts/Framework-Concept/Demo/infra/keycloak/keycloak.sh#L13`); el realm trae usuarios de ensayo cuyas credenciales
  no se transcriben aquí.
- Propiedades de compilación del Shell: `FcCanal` (dev, beta o prod), `FcCanalUrl` (sólo HTTPS), `FcKeyId`,
  `FcModoDeIngreso` (`Formulario` o `Navegador`), `FcOidcAutoridad` (vacía = sesión por dispositivo, sin cuenta),
  `FcOidcClienteId`, `FcPantallasDeSesion` (`Contenido` o `Cascaron`), `FcReceptorUrl`; además `FcDestinos` fija los
  destinos (`Concepts/Framework-Concept/Demo/src/FrameworkConcept.Shell/FrameworkConcept.Shell.csproj#L88-L107`).

### §4.7 Compuerta del PR y `fw-ok` (P6, P8)

- **Los seis pasos de P8 más el paso 0** (base del PR), idénticos en local y en CI: 0 base del PR · 1 build sin MAUI
  con avisos como error · 2 `Core.Tests` ·
  3 `Update.Tests` · 4 `Gate.Tests` · 5 publish + empaquetado del contenido · 6 APK android-arm64
  (`Concepts/Framework-Concept/Demo/scripts/ci-local.sh#L2-L21`).
- **`fw-ok`** es el único check requerido de `main`, agregador estricto: `skipped` y `cancelled` son rojo; la única
  omisión legítima es la declarada (el PR no toca la demo); un PR desde un fork deja `alcance` en `skipped` y por eso
  rojo (`.github/workflows/framework-concept-demo.yml#L190-L229`).
- **Alcance sin `paths`**: el workflow siempre dispara y el job `alcance` decide si el PR toca `Demo/**` o el propio
  workflow (`.github/workflows/framework-concept-demo.yml#L55-L84`); si toca `global.json` o `Directory.Build.props`
  avisa que P6.8 exige prueba en dispositivo «manual: con registro».
- Por qué un agregador: GitHub toma un job omitido como éxito en un check obligatorio
  (`Concepts/Framework-Concept/MAUI-Framework-Developer-Guide.md#L1550-L1552`).

### §4.8 Cuándo conviene y cuándo no (Conocimiento §1)

| Conviene si… | No conviene si… |
|---|---|
| Pantallas y reglas cambian más rápido que una revisión de tienda | Lo que cambia seguido es nativo (cámara, sensores, permisos) |
| Se usa donde la red falta o es cara y el dato no puede perderse | Exige arranque instantáneo (la demo mide 6,9–7,3 s contra 5 s) |
| Hay un equipo que opere un canal firmado | App de consumo individual cuyo modelo de amenazas manda cerrar ante riesgo |
| Las tiendas admiten el contenido descargado | Nadie custodiará las claves de firma |

Alternativas: PWA, nativa pura o un SaaS de *live updates* (CodePush se retiró). Prioridad cuando chocan:
seguridad > integridad del dato > disponibilidad > velocidad de arranque, marcada como **propuesta**
(`Concepts/Framework-Concept/Conocimientos/Knowledge-App-Hibrida-OTA-Offline-First.md#L44-L93`).

## §5 La demo y cómo se usa

### §5.1 Proyectos

| Proyecto | SDK / destino | Qué demuestra |
|---|---|---|
| `FrameworkConcept.Core` | `net10.0` | Dominio y reglas portados; contratos (puente, canal, encuestas); actualizador; red y sesión como funciones puras |
| `FrameworkConcept.Shell` | MAUI, `net10.0-android` (+ `net10.0-ios` en macOS); Android mín. 24.0, iOS mín. 16.4 | Contenedor nativo: servidor de contenido local, puente, cofre de sesión, monitor de red, outbox, actualización |
| `FrameworkConcept.Content` | `Sdk.BlazorWebAssembly`, sin AOT | Pantallas Razor (`Inicio`, `Localidades`, `Encuesta`), renderizador de encuestas, puente simulado para el navegador |
| `FrameworkConcept.Tools` | Exe | CLI: `claves`, `empaquetar`, `publicar-definicion`, `firmar`, `retirar`, `firma-invalida`, `verificar`, `contrato`, `tpr` |
| `FrameworkConcept.Receptor` | `Sdk.Web` | Doble del servidor: canal estático + `/respuestas`, token OIDC opcional |
| `FrameworkConcept.Shell.Diseno` | `net10.0` | Regenerar `Shell/Data/Compilado/` (modelo EF precompilado, sin código dinámico en iOS) |
| `Core.Tests` / `Update.Tests` / `Gate.Tests` | NUnit | Dominio y contrato / actualizador / compuerta (instantánea, definiciones, catálogo, sin AOT, semilla) |

Destinos del Shell: `Concepts/Framework-Concept/Demo/src/FrameworkConcept.Shell/FrameworkConcept.Shell.csproj#L24-L28`;
sin AOT: `Concepts/Framework-Concept/Demo/src/FrameworkConcept.Content/FrameworkConcept.Content.csproj#L18`; comandos de
Tools: `Concepts/Framework-Concept/Demo/tools/FrameworkConcept.Tools/Program.cs#L10-L24`. Atributos `[Test]` +
`[TestCase]` contados con `grep` en ed622b1: Core 216 (+1 `[TestCaseSource]`), Update 102, Gate 58 (+2
`[TestCaseSource]`); son atributos, no casos ejecutados (la ficha daba 228/109/70 porque sumaba `[TestFixture]`). La
última corrida fechada (2026-11-01) dio 220 / 102 / 56 + 2 omitidas (ver 13 §3.2).

### §5.2 Cómo se compila (sin instalar nada en la máquina)

Todo corre dentro del contenedor de compilación con `scripts/contenedor.sh` (imagen `fc-demo-build:<12 caracteres del
sha256 del Dockerfile>`, volumen NuGet propio) (`Concepts/Framework-Concept/Demo/README.md#L28-L36`):

```bash
scripts/contenedor.sh dotnet build FrameworkConcept.Demo.SinMaui.slnf -c Release   # todo menos el Shell
scripts/contenedor.sh dotnet test tests/FrameworkConcept.Core.Tests -c Release
scripts/contenedor.sh dotnet build src/FrameworkConcept.Shell -c Debug -p:RuntimeIdentifier=android-arm64 -p:AndroidPackageFormat=apk
```

Compuerta local equivalente a la CI: `scripts/ci-local.sh` (`--hasta 4` para lo rápido; `FC_BASE_REF`, `FC_GATE_BASE`).

### §5.3 Versiones fijadas

| Pieza | Valor | Cita |
|---|---|---|
| SDK | 10.0.400, `rollForward: latestPatch` (sin `workloadVersion`) | `Concepts/Framework-Concept/Demo/global.json#L1-L6` |
| MAUI | 10.0.20; avisos como error con `CI=true` | `Concepts/Framework-Concept/Demo/Directory.Build.props#L18-L26` |
| Imagen local | `dotnet/sdk:10.0.400-noble` por digest; workload set 10.0.400.1; JDK 17 | `Concepts/Framework-Concept/Demo/contenedor/Dockerfile#L13` |
| CI de PR | SDK y workload set **10.0.403**; JDK 21 de la imagen del runner | `.github/workflows/framework-concept-demo.yml#L37-L38` |
| iOS | Xcode 26.0 (17A324), runtime iOS 26.0.1 (23A8464), iPhone 17 Pro, .NET 10.0.400, workloads por manifiesto | `Concepts/Framework-Concept/Demo/ci/receta/ios/versiones.env#L11-L34` |

### §5.4 Cómo se corre: el guion único

`scripts/guion.sh <subcomando>`: `claves`, `build`, `test`, `publicar v1|v2|sin-listo`, `definicion`, `firmar`,
`verificar`, `firma-invalida`, `retirar`, `semilla`, `tls`, `respuestas`, `servir`, `tunel`, `parar`, `apk`,
`dispositivo`, `instalar`, `demo`, `tpr`, `humo`, `limpiar` (`Concepts/Framework-Concept/Demo/scripts/guion.sh#L584-L608`).

Recorrido canónico v1 → v2 sin tienda (`Concepts/Framework-Concept/Demo/README.md#L81-L89`):

| Paso | Acción | Qué tiene que pasar |
|---|---|---|
| 1 | Abrir la app | Instala la semilla (contenido 1.0.0, definición v1) |
| 2 | `parar`; tomar una encuesta | «Por enviar: 1» en el outbox |
| 3 | `publicar v2`, `definicion v2`, `firmar`, `servir`; abrir en frío | Se sigue viendo 1.0.0; el outbox se envía; 1.1.0 queda en staging |
| 4 | Abrir en frío | Se activa 1.1.0 (cabecera azul, «Novedades»); encuesta nueva con v2 |
| 5 | `respuestas` | La respuesta v1 aceptada con `versionDefinicion: 1` (P13) |
| 6 | `firma-invalida`; abrir en frío; `firmar` | `Rechazado FirmaInvalida`, sigue 1.1.0 |
| 7 | `publicar sin-listo`, `firmar`; abrir en frío cuatro veces | 1.2.0 se activa sin `Listo`; en el cuarto arranque vuelve a 1.1.0 y queda fallida |

Sin dispositivo: `guion.sh humo` (el README dice 47 comprobaciones) y
`src/FrameworkConcept.Content/Testing/probar-en-navegador.sh` (Playwright en contenedor; el README dice 40). Las dos
cifras no se volvieron a contar (sin verificar).

### §5.5 Ejercicios guiados y rojos provocados

Los diez ejercicios de `Developer-Guide` §6 (1–5 sin dispositivo; 3–6 conviene hacerlos en una copia):

| Ej. | Qué se practica | Ej. | Qué se practica |
|---|---|---|---|
| 1 | Compilar sin instalar nada | 6 | Publicar, firmar y romper la firma |
| 2 | La compuerta en verde | 7 | Encuesta corregida sin subir la versión (rojo esperado) |
| 3 | Un PR que rompe una regla (M-13) | 8 | El contenido en un navegador |
| 4 | Un aviso que se vuelve error | 9 | Recorrido v1 → v2 en un dispositivo |
| 5 | El receptor sin teléfono | 10 | Red y cuenta |

Fuente: `Concepts/Framework-Concept/Developer-Guide.md#L255-L486`. Rojos provocados (tabla completa en
`Concepts/Framework-Concept/Developer-Guide.md#L487-L500`):

| Parche o cambio | Suite | Resultado esperado |
|---|---|---|
| `etapas/M-13-codigo-postal-cinco-digitos.patch` | `Core.Tests` | 6 fallas, `rc=1` |
| `etapas/aviso-promovido-a-error.patch` | Build con `CI=true` | CS0219 |
| `etapas/error-de-compilacion-en-el-cascaron.patch` | APK (paso 6) | CS0029 en `App.cs` |
| Contrato cambiado sin subir el puente / pregunta editada sin subir `version` / capacidad sin permiso / AOT / `navigator.geolocation` / `CI=true` sin base | `Gate.Tests` | r01, r07, r12, r16, r17, r18 |
| Clave revocada, anti-rollback, marca pendiente | `Update.Tests` | Cada caso en rojo (E02, fuera del repo) |

Los parches se aplican con `patch -p1 <` y se deshacen con `patch -R -p1`
(`Concepts/Framework-Concept/Demo/etapas/README.md#L1-L16`).

### §5.6 Workflows

| Workflow | Disparo | Runner | Jobs / bloques | Rol |
|---|---|---|---|---|
| `framework-concept-demo.yml` | `pull_request`, `workflow_dispatch` (sin `paths`) | `ubuntu-latest` | `alcance` → `compuerta` (pasos 0–5) → `apk` (paso 6) → `fw-ok` | Compuerta obligatoria; `permissions: contents: read`, sin secretos, guarda de mismo repo |
| `framework-concept-ios.yml` | `push` a `main` con `paths` sobre `Demo/**` y el propio workflow (excluye `**.md`), `workflow_dispatch` | `macos-15`, 120 min | RECETA → XCODE (.xip con SHA-256 y caché) → SIMULADOR → DOTNET → WORKLOADS → verificar receta → MANIFIESTO → BUILD Release `iossimulator-arm64` → HUMO (marca «FC-MARCA primer-render») → evidencia | Entrega, **no** forma parte de `fw-ok` |

Fuentes: `.github/workflows/framework-concept-demo.yml#L1-L23` y `.github/workflows/framework-concept-ios.yml#L1-L47`.
Paso a runners de GitHub, en dos tiempos (`git log` en ed622b1): iOS a `macos-15` el 2026-11-18 por decisión del PO
(574c1ee, PR #79) y la compuerta a `ubuntu-latest` el 2026-12-09 (27a1ae9 y 16a320f, PR #82, el merge de ed622b1),
con SDK y workload set 10.0.403 fijados en el workflow. Justificación (repo público: minutos gratis, y GitHub
desaconseja runners propios en repos públicos): `.github/workflows/framework-concept-ios.yml#L12-L18` y
`.github/workflows/framework-concept-demo.yml#L7-L8`. El .xip de Xcode se baja de un tercero y se fija por SHA-256 y
caché; la imagen `macos-15` no es fija y el manifiesto la registra (`.github/workflows/framework-concept-ios.yml#L27-L35`).

### §5.7 Plataformas verificadas

| Plataforma | Estado en la demo (ed622b1) |
|---|---|
| Emulador Android 13 x86_64, WebView 155 | Recorridos completos de E02 (v1→v2) y E03 (red y cuenta) |
| Teléfono de medida (moto g42) | Contenido servido (E01), TPR Release y login por formulario; sin recorrido completo |
| Android con WebView 83 | El runtime de Blazor .NET 10 no arranca (E01) |
| Simulador iOS 26 | Verificado: arranque con TPR, contenido local, puente, login por formulario y navegador, Keychain; TPR 1,6–1,7 s en frío sin intérprete (`Concepts/Framework-Concept/Demo/README.md#L209`) |
| iPhone real, Secure Enclave | NO VERIFICADO |

Fuentes: `Concepts/Framework-Concept/Developer-Guide.md#L516-L524` (Android) y `Concepts/Framework-Concept/Demo/README.md#L112-L120` (iOS).

## §6 Relaciones con otros índices

| Tema | Dónde |
|---|---|
| Modelo de ramas y GitHub Actions en general | ver 08 |
| Los demás workflows del repo (`docs-guard`, `docs-enlaces-semanal`, `mini-demo-movilidad`) | ver 12 |
| Organización de soluciones .NET (Domain/Application del Core portado) | ver 03 |
| Arquitectura .NET y el laboratorio de referencia | ver 05 |
| Pruebas E2E (el caso base viene de Lab-E2E.WebBlazor; Playwright) | ver 07 |
| Expedientes, mesas evaluadoras, SDD y Conocimientos como formato | ver 10 |
| Seguridad (OIDC, PKCE, almacenamiento de secretos) y UX del flujo de actualización | ver 11 |
| Metodología de entorno (contenedor de compilación, versiones fijas) | ver 06 |
| Frontmatter, `doc_id`, niveles de autoridad, marcas NO VERIFICADO, glosario entre guías | ver 14 |
| Mapa del repo y prioridades entre dominios | ver 00 |

## §7 Hallazgos del dominio

### §7.1 La guía original describe una CI que ya no existe

`Developer-Guide.md`, `00-Marco.md`, `03-…`, `04-…`, `06-…` y `99-Anexos.md` dicen que la compuerta
corre en un runner propio `[self-hosted, …]` (por ejemplo `Concepts/Framework-Concept/Developer-Guide.md#L247-L253`,
`Concepts/Framework-Concept/06-Procedimientos-PR-Integracion-Versionado.md#L100`,
`Concepts/Framework-Concept/99-Anexos.md#L57`), pero en ed622b1 los cuatro jobs usan `ubuntu-latest`
(`.github/workflows/framework-concept-demo.yml#L44`). Comprobado con `grep -n 'self-hosted\|runner propio'` sobre los
`.md` del dominio: 11 menciones en 6 archivos (también `03-Integracion-Y-Versionado.md`); el libro y el Conocimiento no lo nombran. Además, el mensaje de `fw-ok`
citado por `06` («no corre en el runner propio», «workflow, L182–L185»,
`Concepts/Framework-Concept/06-Procedimientos-PR-Integracion-Versionado.md#L57`) ya no está en esas líneas ni con ese
texto: hoy está en `.github/workflows/framework-concept-demo.yml#L207-L210`; la tabla de decisión de `fw-ok` de `06`
dice derivar de «L171–L204» (`Concepts/Framework-Concept/06-Procedimientos-PR-Integracion-Versionado.md#L119`), pero el
agregador está hoy en L190–L229 (la tabla en sí sigue siendo correcta). El libro cita `fw-ok` en
`framework-concept-demo.yml:166-170` (`Concepts/Framework-Concept/MAUI-Framework-Developer-Guide.md#L1554-L1559`),
pero el job empieza en la línea 190.

### §7.2 Citas por número de línea que se corrieron

La guía original fija fragmentos «por número de línea» y ADR-0001 la congeló por eso
(`Concepts/Framework-Concept/Decisiones/ADR-0001-Contenedor-Nativo.md#L64-L66`), pero el código sí cambió. Comprobado con
`grep -n`:

| Cita en la guía | Dice | En ed622b1 |
|---|---|---|
| `Developer-Guide` §5, función `arrancar` de `guion.sh` L329–L344 | — | `arrancar()` empieza en L334 |
| `Developer-Guide` §6, `limpiar` en `guion.sh` L540–L544 | — | `cmd_limpiar()` está en L575 |

Cita de la guía: `Concepts/Framework-Concept/Developer-Guide.md#L186-L188`. En cambio, la cita de `99-Anexos` §6 y
`08` §6 a `CofreDeSesion.cs` L128 **sigue en su lugar**: L128 todavía dice «Una huella nueva invalida la clave
(borrador §4)» (`Concepts/Framework-Concept/Demo/src/FrameworkConcept.Shell/Auth/CofreDeSesion.cs#L128`, con la misma
idea en L15 y L85–L87), y la contradicción con el apartamiento H-1 (medido: con PIN o patrón, enrolar otra huella no
invalida la clave) sigue **sin resolver** (`Concepts/Framework-Concept/08-Cohesion-Global.md#L114`).

### §7.3 Estado congelado frente a la demo actual

| Tema | Guía original (2026-10-26) | Demo / libro (ed622b1) |
|---|---|---|
| iOS | «sólo diseño», NO VERIFICADO, sin Mac (`Concepts/Framework-Concept/Developer-Guide.md#L523`) | Verificado en el simulador de iOS 26 y con workflow propio (`Concepts/Framework-Concept/Demo/README.md#L112-L120`) |
| Versión del puente | 1.0.0 → 1.1.0 → 1.2.0 (`Concepts/Framework-Concept/Developer-Guide.md#L228-L229`); `DISENO-RED-Y-AUTENTICACION.md` titula su §6 «1.1.0 (1.2.0 …)» (`Concepts/Framework-Concept/Demo/DISENO-RED-Y-AUTENTICACION.md#L449`), aunque su tabla de estado ya dice 1.3.0 (L8); el libro mezcla 1.2.0 (Anexo H.2) y 1.3.0 (`Concepts/Framework-Concept/MAUI-Framework-Developer-Guide.md#L1625`) | 1.3.0 en código, `puente.json` y README |
| `Demo/` sin commit | «todavía no tiene commit» (`Concepts/Framework-Concept/Developer-Guide.md#L530-L531`) | Entró en el mismo commit que la guía (9936d6a, 2026-10-26) |
| Proyectos | «Ocho proyectos» (`Concepts/Framework-Concept/Developer-Guide.md#L201-L204`): la lista omite `Shell.Diseno` | La `.sln` tiene 9; el `.slnf` sin MAUI tiene 8 (todos menos el Shell) |
| Plan A5 (entrega por PR y protección de `main`) | «pendiente» (`Concepts/Framework-Concept/Developer-Guide.md#L526-L527`) | La misma guía dice que `main` ya exige `fw-ok` (API, 2026-10-29) y que falta sólo ver un PR en rojo sin poder fusionarse (`Concepts/Framework-Concept/Developer-Guide.md#L509`) |

Es coherente con la decisión de no tocar los capítulos fuente, pero un lector que entra por el único índice
(`Developer-Guide.md`) recibe el estado viejo; el libro es la versión al día. Para el detalle técnico, preferir libro y
demo.

### §7.4 Inconsistencias de cadena de herramientas

- SDK y workload: imagen local y receta iOS con 10.0.400 / 10.0.400.1; CI de PR con 10.0.403
  (`.github/workflows/framework-concept-demo.yml#L37-L38`); `global.json` lo admite por `latestPatch`.
- JDK 17 en la imagen local (`Concepts/Framework-Concept/Demo/README.md#L14`) contra JDK 21 en la CI
  (`.github/workflows/framework-concept-demo.yml#L174-L181`).
- El Dockerfile dice que el workload set es «el mismo número que workloadVersion de global.json»
  (`Concepts/Framework-Concept/Demo/contenedor/Dockerfile#L51-L52`), pero `global.json` no tiene `workloadVersion`
  (`Concepts/Framework-Concept/Demo/global.json#L1-L6`); el workflow sí lo aclara (`.github/workflows/framework-concept-demo.yml#L12-L15`).

### §7.5 Vocabulario en transición (deliberado)

«Cascarón» sigue en prosa: 14 menciones en `Developer-Guide.md`, 10 en `99-Anexos.md` (sin «contenedor nativo»), y
también en el libro (35, frente a 112 de «contenedor nativo»), aunque ADR-0001 incluye el libro en el alcance del
renombre; el ADR difiere el renombre de prosa a un PR aparte
(`Concepts/Framework-Concept/Decisiones/ADR-0001-Contenedor-Nativo.md#L74-L76`). Conteo con `grep -ci`, sin separar
prosa de nombres de archivo e identificadores (que el ADR excluye), así que el resto en el libro puede ser legítimo
(sin verificar caso por caso). «App Shell model» (el falso amigo que el ADR manda quitar) ya no está en `README.md`,
el libro ni `99-Anexos.md`; sólo queda en el propio ADR, que lo descarta
(`Concepts/Framework-Concept/Decisiones/ADR-0001-Contenedor-Nativo.md#L41`).

### §7.6 Otros hallazgos medidos

- **Enlace roto en el borrador**: `Framework-APP.md` enlaza `Cascaron-Aplicacion-Maui.md`, que no existe en la carpeta
  (comprobado con `ls` en la copia) (`Concepts/Framework-Concept/Framework-APP.md#L3-L4`); el propio anexo lo declara
  (apartamiento X-1). Su título dice «Blazor Hybrid», justo lo que ADR-0001 dice que el modelo **no** es. Además nombra
  un repositorio privado, decisión declarada del PO (`Concepts/Framework-Concept/99-Anexos.md#L218`); el índice no lo
  reproduce.
- **Enlaces desde la raíz del espacio de trabajo** (`](/LAB/…`): 222 enlaces en los 12 `.md` de la guía original y la
  portada (78 de ellos a `Lab-Documentos.Documentacion`, otro repositorio); conteo con `grep -o` en ed622b1. Decisión
  declarada (X-4) frente a la obligación de rutas relativas (`Concepts/Framework-Concept/99-Anexos.md#L243`); en la
  vista web del repo público esos enlaces no resuelven. El libro, el Conocimiento y el ADR usan rutas relativas.
- **Nombres de máquinas del entorno en un repo público**: la guía original nombra el runner propio y el emulador del
  laboratorio, y `Demo/` (README, `DISENO-…`, `guion.sh`, `keycloak.sh`) nombra máquinas y la red privada (13 líneas
  en `Demo/`, por `grep`); el índice no los reproduce. `99-Anexos` justificaba dejarlos porque «están en el workflow
  publicado» (`Concepts/Framework-Concept/99-Anexos.md#L231-L232`), algo que dejó de ser cierto con 27a1ae9.
- **Duplicado exacto**: `Demo/definiciones/encuesta-movilidad/v1.json` y `Demo/semilla/definiciones/encuesta-movilidad/v1.json`
  (167 líneas cada uno; idénticos según `cmp` en ed622b1); esperable porque la semilla se genera pero queda versionada.
- **Encabezados fuera del esquema**: `Framework-APP.md` y `Conocimientos/README.md` no tienen frontmatter; el
  Conocimiento usa el encabezado propio de los Conocimientos (Alias, Naturaleza, Versión, Estado); el ADR declara
  `doc_type: proceso` (`Concepts/Framework-Concept/Decisiones/ADR-0001-Contenedor-Nativo.md#L3`). El esquema, ver 14.
- **Dos `CofreDeSesion.cs`** en el mismo namespace: `Shell/Auth/` (197 l.) y `Shell/Platforms/iOS/Auth/` (360 l.);
  se compila uno u otro según la plataforma.
- **README de la demo a medio actualizar**: la intro habla de «una app Android» (`Concepts/Framework-Concept/Demo/README.md#L3`)
  y la tabla de carpetas describe el Shell como «app MAUI para Android»
  (`Concepts/Framework-Concept/Demo/README.md#L216`), aunque compila también para iOS; la tabla no lista `ci/`.
- **Pruebas fuera de la CI**: `guion.sh humo` y `probar-en-navegador.sh` no son pasos de `fw-ok`; la CI de iOS no corre
  las suites NUnit.
- **Pendientes de la guía con estado viejo**: `99-Anexos` §6 todavía lista «registro en la ia-db… pendiente» y
  «`Demo/` no tiene commit» (`Concepts/Framework-Concept/99-Anexos.md#L215-L216`).

## §8 Para la pregunta X, leé la fuente Y

| Pregunta | Fuente |
|---|---|
| ¿Qué es esto y por dónde empiezo? | `Concepts/Framework-Concept/README.md#L22-L31` y `Concepts/Framework-Concept/Developer-Guide.md#L123-L181` |
| ¿Por qué las tiendas permiten bajar contenido y qué no está verificado (`.wasm`)? | `Concepts/Framework-Concept/01-Actualizacion-Sin-Tienda.md#L68-L101`; libro cap. 12 |
| ¿Cómo funciona el canal firmado, staging y rollback? | Libro cap. 3 (`Concepts/Framework-Concept/MAUI-Framework-Developer-Guide.md#L575-L839`); `Demo/src/FrameworkConcept.Core/Update/Actualizador.cs` |
| ¿Cómo agrego una operación al puente sin romper el contrato? | Libro cap. 4 (`Concepts/Framework-Concept/MAUI-Framework-Developer-Guide.md#L840-L1098`); `Demo/src/FrameworkConcept.Core/Contracts/contrato.json` |
| ¿Cómo trabaja sin red (outbox, base local)? | Libro cap. 5 (`Concepts/Framework-Concept/MAUI-Framework-Developer-Guide.md#L1099-L1294`) |
| ¿Cómo es el login, el desbloqueo y la política según la red? | Libro cap. 6 (`Concepts/Framework-Concept/MAUI-Framework-Developer-Guide.md#L1295-L1513`); `Concepts/Framework-Concept/Demo/DISENO-RED-Y-AUTENTICACION.md#L137-L427` |
| ¿Qué versión subo con cada cambio? | `Concepts/Framework-Concept/06-Procedimientos-PR-Integracion-Versionado.md#L276-L300` |
| ¿Cuándo sale `fw-ok` en verde o en rojo? | `.github/workflows/framework-concept-demo.yml#L190-L229`; `Concepts/Framework-Concept/06-Procedimientos-PR-Integracion-Versionado.md#L109-L120` |
| ¿Cómo compilo y corro la demo? | `Concepts/Framework-Concept/Demo/README.md#L10-L111` |
| ¿Cómo provoco un rojo para practicar? | `Concepts/Framework-Concept/Demo/etapas/README.md#L1-L16`; `Concepts/Framework-Concept/Developer-Guide.md#L316-L340` |
| ¿Cómo se construye para iOS y qué está verificado? | `Concepts/Framework-Concept/Demo/README.md#L112-L210`; `.github/workflows/framework-concept-ios.yml#L1-L35` |
| ¿Cuánto tarda en arrancar y por qué no cumple? | `Concepts/Framework-Concept/Demo/README.md#L505-L541`; libro Anexo H.3 |
| ¿Conviene esta arquitectura para mi proyecto? | `Concepts/Framework-Concept/Conocimientos/Knowledge-App-Hibrida-OTA-Offline-First.md#L44-L93` y su checklist (`Concepts/Framework-Concept/Conocimientos/Knowledge-App-Hibrida-OTA-Offline-First.md#L337-L355`) |
| ¿Qué quedó sin verificar y qué limitaciones siguen abiertas? | `Concepts/Framework-Concept/99-Anexos.md#L193-L220`; `Concepts/Framework-Concept/Developer-Guide.md#L502-L514`; libro Anexo E |
| ¿De dónde sale cada archivo del dominio portado? | `Concepts/Framework-Concept/Demo/MAPA-CASO-BASE.md#L1-L74` |
| ¿Por qué «contenedor nativo» y no «cascarón»? | `Concepts/Framework-Concept/Decisiones/ADR-0001-Contenedor-Nativo.md#L19-L52` |
| ¿Qué pedía originalmente el PO? | `Concepts/Framework-Concept/Framework-APP.md` (fuera del conjunto); diferencias en el libro, Anexo G |
| ¿Qué contradicciones se resolvieron y cuáles siguen abiertas? | `Concepts/Framework-Concept/08-Cohesion-Global.md#L103-L116` |

## Fuentes

`Concepts/Framework-Concept/**`, `.github/workflows/framework-concept-demo.yml`, `.github/workflows/framework-concept-ios.yml`

- Inventario del dominio 13 (cantidades, historia git de las rutas) y ficha de relevamiento del lote 13 (`Demo/**`),
  ambos de la etapa 0 de esta regeneración; lo tomado de la ficha se cita a la fuente original.
- Inventario general del repo en ed622b1 (último commit: merge del PR #82).
