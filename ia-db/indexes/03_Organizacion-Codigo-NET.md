# 03 · Organización de código .NET

> **Propósito:** destilar la guía de estudio «Organización, estilo y patrones de código en .NET» para que un agente pueda responder qué decidir (despliegue, proyectos, capas, nombres, estilo, patrones), con qué nivel de autoridad, y qué archivo abrir para el detalle.
> **Fuente primaria:** `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/` (38 archivos Markdown, 11 321 líneas).
> **Vigencia:** ia-db 3.0 · Lab-Documentos main ed622b1 (2026-12-09) · generado 2026-12-10.
> **Cómo citar:** las rutas son relativas a la raíz del repo; `#Lx-Ly` son líneas de ed622b1.

Abreviatura usada en las tablas: **G** = `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo`. En las citas entre comillas invertidas la ruta va siempre completa.

---

## §1 En una pantalla

- **Qué es.** Un cuerpo formativo (no un manual de C#) sobre cómo se organiza y se escribe código .NET: desde cuántas unidades desplegables tiene un sistema hasta si una constante va en PascalCase (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/README.md#L14-L22`).
- **Eje de orden.** Seis familias = seis niveles de decisión, leídos **de lo caro a lo barato de revertir**: servicios → soluciones → organización interna → nomenclatura → estilo; patrones de código en relación bidireccional con la organización interna (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/01-Mapa-Conceptual/Mapa-Conceptual.md#L24-L50`).
- **Distinción rectora.** Cómo se despliega y cómo se organiza el código son ejes **independientes**: monolito modular, gran bola de barro, microservicios y monolito distribuido son las cuatro combinaciones (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/01-Mapa-Conceptual/Mapa-Conceptual.md#L54-L65`).
- **Rasgo distintivo.** Toda afirmación normativa declara su nivel: normativo de Microsoft (`N-xx`), convención de facto (`F-xx`) o criterio propio («esta guía recomienda») (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/00-Marco-de-Referencia/Convenciones.md#L84-L96`). El detalle transversal de esa convención está en el 14 (ver 14).
- **Posiciones de la guía** (criterio propio, salvo indicación):
  - Monolito modular como punto de partida de todo sistema no trivial; partir sólo con criterio verificable.
  - Carpetas primero; proyectos `.csproj` sólo ante una de cuatro razones concretas.
  - Hexagonal, Onion y Clean «dicen lo mismo»: la única decisión real es invertir o no la dependencia hacia el dominio.
  - Cada representación (entidad, persistencia, DTO, presentación) pertenece a la capa que la consume.
  - Estructura en inglés y dominio en el idioma del negocio es combinación admitida; lo que falla es mezclar idiomas **dentro** de un plano.
  - Estilo: automatizar con `.editorconfig`; local permisivo, canalización estricta.
- **Tecnología de referencia.** .NET 10, C#, ASP.NET Core y Blazor *interactive server*; dominio de ejemplo: reserva de salas, sintético (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/README.md#L141-L151`).
- **Evidencia empírica.** Inspección de `dotnet/runtime`, `dotnet/aspnetcore` y `dotnet/efcore` (consultados el 2026-07-19) para separar lo que Microsoft prescribe de lo que hace (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/20-Organizacion-de-Soluciones/Estructura-de-Solucion.md#L84-L94`).

---

## §2 Inventario

### §2.1 Árbol con cantidades (medido en el inventario de etapa 0)

```text
G/                                          38 archivos · 11 321 líneas
├── README.md                                1 ·   159   GUIA-INDICE
├── 00-Marco-de-Referencia/                  4 ·   469   escenarios, contextos, actores, convenciones
├── 01-Mapa-Conceptual/                      1 ·   180   tablas de entrada y cruces
├── 10-Arquitectura-de-Servicios/            5 · 1 428   FAM-SRV  (caro de revertir)
├── 20-Organizacion-de-Soluciones/           5 · 1 468   FAM-SOL
├── 30-Organizacion-Interna/                 6 · 1 862   FAM-INT
├── 40-Nomenclatura/                         4 · 1 642   FAM-NOM  (mayor densidad normativa)
├── 50-Estilo-de-Codificacion/               4 · 1 871   FAM-EST  (barato de revertir)
├── 60-Patrones-de-Codigo/                   3 ·   669   FAM-PAT
├── 61-Analisis-Integral/                    1 ·   591   ANALISIS-INTEGRAL (fuera del índice de la guía)
└── 99-Anexos/                               4 ·   982   plantillas, listas, glosario, referencias
```

### §2.2 Estado y fechas

| Dato | Valor | Cómo se midió |
|---|---|---|
| `status` en frontmatter | `vigente` en los 38 | `grep '^status'` sobre cada archivo |
| `last_review` | 2026-07-19 (marco, README de familias 10/40/50/60, listas, plantillas) y 2026-07-20 (resto) | `grep '^last_review'` |
| Historia git de la carpeta | en su ruta actual, un solo commit: `82b2fe1` 2026-09-28, «docs(guides): reorganización de Guides/ por categoría e ingreso del corpus E2E»; antes de la mudanza, el contenido entró con `f94a981` 2026-09-13, mensaje «.» | `git log` sobre la carpeta y `git log --follow` sobre el README, en ed622b1 |
| Fuentes registradas | 20 normativas (`N-01`…`N-20`), 7 de facto (`F-01`…`F-07`), 8 obras (`O-01`…`O-08`) | conteo de filas en `99-Anexos/Referencias.md` |
| Enlaces relativos internos | 498, 1 roto (§7.1) | script propio sobre la copia (archivo y ancla) |
| Diagramas | 25 bloques `mermaid` | `grep -c` de la apertura del bloque |
| Campo de versión | no hay: el frontmatter sólo trae `last_review` | campos de `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/00-Marco-de-Referencia/Convenciones.md#L45-L58` |

---

## §3 Mapa de la estructura interna (qué responde cada documento)

### §3.1 Marco y mapa

| Archivo (bajo G) | ID | Responde | Cita |
|---|---|---|---|
| `00-Marco-de-Referencia/Escenarios.md` | `MARCO-ESCENARIOS` | Las 4 situaciones: `ESC-1` sistema nuevo, `ESC-2` evolución estructural, `ESC-3` normalización, `ESC-4` evaluación de código ajeno (actividad transversal, no etapa) | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/00-Marco-de-Referencia/Escenarios.md#L24-L38` |
| `00-Marco-de-Referencia/Contextos.md` | `MARCO-CONTEXTOS` | Los 4 entornos con su árbol: `CTX-1` web/cliente, `CTX-2` servicio/API, `CTX-3` biblioteca, `CTX-4` distribuida | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/00-Marco-de-Referencia/Contextos.md#L24-L37` |
| `00-Marco-de-Referencia/Actores.md` | `MARCO-ACTORES` | Seis roles (`ACT-01`…`ACT-06`): qué decide y qué no cada uno | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/00-Marco-de-Referencia/Actores.md#L24-L35` |
| `00-Marco-de-Referencia/Convenciones.md` | `MARCO-CONVENCIONES` | Prefijos de ID, frontmatter, estructura de documento, tres niveles de autoridad, «no duplicar» (detalle transversal: ver 14) | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/00-Marco-de-Referencia/Convenciones.md#L24-L130` |
| `01-Mapa-Conceptual/Mapa-Conceptual.md` | `MAPA-CONCEPTUAL` | «Estoy acá, ¿qué leo?»: tablas por escenario, por contexto y por decisión (30 preguntas), cruces escenario×familia y actor×familia, ruta de lectura en 5 tramos | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/01-Mapa-Conceptual/Mapa-Conceptual.md#L69-L180` |

Cada familia tiene además su `README.md` con `doc_id` `FAM-*` (la confusión que la familia deshace, sus documentos y cómo se relaciona con el resto). Sólo el de `FAM-SRV` figura en las tablas de abajo; los otros cinco (`20-…`, `30-…`, `40-…`, `50-…`, `60-…/README.md`, de 74 a 88 líneas) tienen la misma función. Dos aportan contenido propio: `FAM-NOM` delimita el alcance de las *Framework Design Guidelines* (§4.10) y `FAM-EST` separa nomenclatura («qué palabras») de estilo («cómo se dispone el texto») (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/50-Estilo-de-Codificacion/README.md#L26-L32`).

### §3.2 Familia 1 — Arquitectura de servicios (`FAM-SRV`): ¿cuántas unidades desplegables?

| Archivo | ID | Responde |
|---|---|---|
| `10-Arquitectura-de-Servicios/README.md` | `FAM-SRV` | La confusión despliegue/código y la advertencia sobre el costo de revertir |
| `10-Arquitectura-de-Servicios/Monolito.md` | `TEM-MONO` | Una unidad desplegable como elección por defecto legítima; ventajas reales; «monolith first» |
| `10-Arquitectura-de-Servicios/Monolito-Modular.md` | `TEM-MODU` | Módulos con límites que **hace cumplir un mecanismo**; 4 mecanismos; 3 modos de comunicación |
| `10-Arquitectura-de-Servicios/Microservicios.md` | `TEM-MICRO` | Qué resuelve y qué no; costos uno por uno; monolito distribuido; ley de Conway |
| `10-Arquitectura-de-Servicios/Criterios-de-Particion.md` | `TEM-PART` | Árbol de decisión, 5 criterios verificables, extracción incremental, ADR de ejemplo |

### §3.3 Familia 2 — Organización de soluciones (`FAM-SOL`): ¿cuántos proyectos?

| Archivo | ID | Responde |
|---|---|---|
| `20-Organizacion-de-Soluciones/Topologias-de-Solucion.md` | `TEM-TOPO` | 5 topologías (`T1`…`T5`), 3 preguntas que deciden, proyectos vs procesos |
| `20-Organizacion-de-Soluciones/Estructura-de-Solucion.md` | `TEM-SLN` | Anatomía del repo, `.sln` vs `.slnx`, `src/`/`eng/`/tests, monorepo |
| `20-Organizacion-de-Soluciones/Tipos-de-Proyecto.md` | `TEM-SDK` | El atributo `Sdk` como definición real del tipo de proyecto; catálogo oficial |
| `20-Organizacion-de-Soluciones/Build-Compartido.md` | `TEM-BUILD` | `Directory.Build.props/.targets`, `Directory.Packages.props`, `global.json` |

### §3.4 Familia 3 — Organización interna (`FAM-INT`): ¿cómo se reparte el código?

| Archivo | ID | Responde |
|---|---|---|
| `30-Organizacion-Interna/Modelos-de-Capas.md` | `TEM-CAPAS` | N capas, Hexagonal, Onion, Clean: origen, diferencias reales, ninguno es estándar de Microsoft |
| `30-Organizacion-Interna/Vertical-Slice.md` | `TEM-SLICE` | Organizar por funcionalidad; tensión con capas; Screaming Architecture |
| `30-Organizacion-Interna/Carpetas-o-Proyectos.md` | `TEM-CVP` | La decisión práctica más frecuente; la única diferencia que importa |
| `30-Organizacion-Interna/Espacios-de-Nombres.md` | `TEM-NS` | Patrón normativo, relación con carpetas, `RootNamespace`, `global using` |
| `30-Organizacion-Interna/Modelos-y-Contratos.md` | `TEM-MODELOS` | Las 4 representaciones de un concepto, dónde vive cada una, idioma por planos |

### §3.5 Familia 4 — Nomenclatura (`FAM-NOM`): ¿cómo se llaman las cosas?

| Archivo | ID | Responde |
|---|---|---|
| `40-Nomenclatura/Capitalizacion.md` | `TEM-CAPS` | Tabla normativa por elemento, constantes, acrónimos, prefijos con su autoridad |
| `40-Nomenclatura/Nombrado-de-Tipos-y-Miembros.md` | `TEM-NOMB` | Categoría gramatical, sufijos, nombrado de tests, lenguaje ubicuo, español/inglés, Blazor |
| `40-Nomenclatura/Antipatrones-de-Nombrado.md` | `TEM-ANTI` | 12 antipatrones, de más a menos verificable, con versión mala y corrección |

### §3.6 Familia 5 — Estilo de codificación (`FAM-EST`): ¿cómo se dispone el texto?

| Archivo | ID | Responde |
|---|---|---|
| `50-Estilo-de-Codificacion/Formato-y-Llaves.md` | `TEM-FORMATO` | Allman, K&R, 1TBS, GNU, Whitesmiths; C# usa Allman; indentación, orden de miembros, `#region`, comentarios |
| `50-Estilo-de-Codificacion/Convenciones-de-Lenguaje.md` | `TEM-LENG` | `var`, cuerpos de expresión, anulables, `record`, `switch`, `async`, `using`, nivel superior |
| `50-Estilo-de-Codificacion/Automatizacion-del-Estilo.md` | `TEM-AUTO` | `.editorconfig`, familias de reglas, severidades, analizadores, normalización `ESC-3` |

### §3.7 Familia 6 — Patrones de código (`FAM-PAT`) y análisis

| Archivo | ID | Responde |
|---|---|---|
| `60-Patrones-de-Codigo/Patrones-de-Endpoint.md` | `TEM-ENDP` | Minimal APIs vs controllers, `MapGroup`, paralelo con otros ecosistemas |
| `60-Patrones-de-Codigo/Patrones-de-Acceso-a-Datos.md` | `TEM-DATOS` | Repository sobre EF Core (los dos lados), repositorio genérico, Specification, CQRS, migraciones |
| `61-Analisis-Integral/Analisis-Integral.md` | `ANALISIS-INTEGRAL` | 4 preguntas sobre el modelo `Models/Repositories/Services/Controllers/DTOs`: tesis «no desapareció, fue re-encuadrado»; ejemplos en dominio de turnos |

### §3.8 Anexos

| Archivo | ID | Uso | Contenido medido |
|---|---|---|---|
| `99-Anexos/Plantillas.md` | `ANEXO-PLANTILLAS` | Arrancar un repo | 10 plantillas: esqueleto, `Directory.Build.props`, `Directory.Packages.props`, `global.json`, `.editorconfig`, 3 `.csproj` (web, prueba, biblioteca), `.git-blame-ignore-revs`, `.gitattributes` |
| `99-Anexos/Listas-de-Verificacion.md` | `ANEXO-CHECK` | Revisar, evaluar, normalizar | 5 listas, 69 ítems (`- [ ]`): arranque 18, partir 12, normalizar 10, código ajeno 15, biblioteca 14 |
| `99-Anexos/Glosario.md` | `ANEXO-GLOSARIO` | Términos y pares confundibles | 64 líneas que abren con negrita (entradas A–V) + tabla de pares |
| `99-Anexos/Referencias.md` | `ANEXO-REFERENCIAS` | Respaldo de cada afirmación | `N-01`…`N-20`, `F-01`…`F-07`, `O-01`…`O-08`, conceptos sin fuente normativa |

Plantillas: `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/99-Anexos/Plantillas.md#L24-L377`. Listas: `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/99-Anexos/Listas-de-Verificacion.md#L24-L161`.

### §3.9 Forma común de cada documento temático

Cada `TEM-*` repite el mismo esqueleto, lo que permite ir directo a una sección: Resumen ejecutivo → Definición (Qué es · Qué problema resuelve · Qué NO es) → cuerpo → Aplicación por escenario (`ESC-1`…`ESC-4`) → Ejemplos concretos → Preguntas guía → Criterios de calidad (con antipatrones) → Anexo cuando aplica. `TEM-ANTI` usa la «variante de catálogo». La regla está en `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/00-Marco-de-Referencia/Convenciones.md#L64-L82`; es la estructura común de las guías «Study-Guide» (ver 14).

---

## §4 Conceptos y decisiones clave

### §4.1 Los seis niveles y el costo de revertir

| Nivel | Familia | Pregunta | Costo de revertir | Decide (`R`) |
|---|---|---|---|---|
| 1 | `FAM-SRV` | ¿Cuántas unidades desplegables? | caro | `ACT-01` |
| 2 | `FAM-SOL` | ¿Cuántos proyectos y cómo se agrupan? | medio | `ACT-01` |
| 3 | `FAM-INT` | ¿Cómo se reparte el código adentro? | medio | `ACT-01` y `ACT-02` |
| 4 | `FAM-NOM` | ¿Cómo se llaman las cosas? | barato | `ACT-03` y `ACT-06` |
| 5 | `FAM-EST` | ¿Cómo se dispone el texto? | barato | `ACT-03` |
| — | `FAM-PAT` | ¿Qué formas estructurales? (bidireccional con `FAM-INT`) | medio | `ACT-02` |

Costos: `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/01-Mapa-Conceptual/Mapa-Conceptual.md#L24-L50`. Matriz R/C/A: `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/01-Mapa-Conceptual/Mapa-Conceptual.md#L151-L162`. `ESC-3` (normalización) pesa sólo en las familias baratas; `FAM-SRV` no admite normalización (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/01-Mapa-Conceptual/Mapa-Conceptual.md#L134-L147`).

### §4.2 Despliegue: monolito, monolito modular, microservicios

- **Monolito** = una unidad que se compila, publica y ejecuta junta; «monolito» no implica código enredado. Es «la elección por defecto razonable para un sistema nuevo» y apartarse exige justificación (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/10-Arquitectura-de-Servicios/Monolito.md#L17-L22`). «Monolith first» se atribuye a Fowler, con su objeción (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/10-Arquitectura-de-Servicios/Monolito.md#L96-L105`).
- **Monolito modular** = una unidad desplegable con módulos cuyos límites los hace cumplir **algo distinto de la buena voluntad** (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/10-Arquitectura-de-Servicios/Monolito-Modular.md#L17-L22`). Cuatro mecanismos, de más a menos fuerza:

| Mecanismo | Qué falla si se viola | Fuerza |
|---|---|---|
| Proyectos con `ProjectReference` dirigido | compilación | máxima |
| `internal` + `InternalsVisibleTo` | compilación | máxima |
| Analizador o prueba de arquitectura | build o prueba | alta |
| Convención revisada por humanos | nada automático | baja |

  Fuente: `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/10-Arquitectura-de-Servicios/Monolito-Modular.md#L62-L76`. Comunicación entre módulos: llamada directa a interfaz pública, mediador en proceso, eventos en proceso (con la trampa de manejarlos dentro o fuera de la transacción) (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/10-Arquitectura-de-Servicios/Monolito-Modular.md#L158-L169`).
- **Microservicios** = varias unidades publicadas de forma independiente **y** cada una dueña exclusiva de sus datos; las dos condiciones van juntas. Resuelven escalar una parte, publicar sin coordinar, contener fallas y heterogeneidad tecnológica; **no** resuelven el desorden del código (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/10-Arquitectura-de-Servicios/Microservicios.md#L17-L22`). Costos ciertos desde el día uno: consistencia eventual, transacciones distribuidas, observabilidad, versionado de contratos, latencia, operación (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/10-Arquitectura-de-Servicios/Microservicios.md#L75-L92`).
- **Monolito distribuido**: diagnóstico con dos síntomas, basta uno: base de datos compartida o despliegues que deben coordinarse (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/10-Arquitectura-de-Servicios/Microservicios.md#L99-L115`).

Tabla comparativa de 16 dimensiones (unidades, quién verifica límites, transacción, consistencia, latencia, costo de partir después, equipos que soporta, etc.): `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/10-Arquitectura-de-Servicios/Criterios-de-Particion.md#L202-L227`. Sólo en 4 filas gana microservicios: escalado, despliegue independiente, aislamiento, heterogeneidad. Dos filas son criterio propio declarado, no observación: «equipos que soporta bien» (1 a 2, 1 a 4, varios) y «requiere `ACT-05` dedicado» (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/10-Arquitectura-de-Servicios/Criterios-de-Particion.md#L225-L225`).

### §4.3 Criterios de partición (`TEM-PART`)

Todo lo cuantificado acá (los cinco criterios, su orden, el veto, «un orden de magnitud», «cuatro equipos», «seis meses») es **criterio propio**: ninguna fuente lo respalda, y la guía lo dice (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/10-Arquitectura-de-Servicios/Criterios-de-Particion.md#L80-L84`).

| # | Criterio | Cómo se verifica | Umbral | Cita |
|---|---|---|---|---|
| 1 (veto) | ¿Los datos se separan sin transacciones distribuidas? | tablas del módulo y operaciones que escriben a ambos lados | ninguna operación del camino frecuente escribe atómicamente a ambos lados | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/10-Arquitectura-de-Servicios/Criterios-de-Particion.md#L86-L94` |
| 2 | ¿Razones de cambio distintas? | historial: % de commits del módulo que tocan el resto (6–12 meses) | la mayoría de los cambios no deben arrastrar cambios afuera | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/10-Arquitectura-de-Servicios/Criterios-de-Particion.md#L96-L102` |
| 3 | ¿Perfiles de escalado distintos? | telemetría en el pico, no estimaciones | un orden de magnitud sostenido; 2–3× se absorbe | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/10-Arquitectura-de-Servicios/Criterios-de-Particion.md#L104-L110` |
| 4 | ¿Equipos que se bloquean? | tiempo de espera entre «listo» y «publicado» | 1 equipo: no aplica; 2: proceso; 4 o más: sólido | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/10-Arquitectura-de-Servicios/Criterios-de-Particion.md#L112-L118` |
| 5 | ¿Disponibilidad o aislamiento distintos? | requisitos escritos, incidentes | requisito exigible o incidente ocurrido; incluye cumplimiento normativo | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/10-Arquitectura-de-Servicios/Criterios-de-Particion.md#L120-L128` |

Árbol de decisión: veto de datos → algún disparador medido → límite = Bounded Context estable → ¿`ACT-05` puede operar una unidad más? → extraer **un** servicio con *strangler fig* y volver a medir (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/10-Arquitectura-de-Servicios/Criterios-de-Particion.md#L52-L76`). El árbol y la lista no coinciden del todo (§7.3). Toda conclusión, también «no partir», merece un ADR; el de ejemplo es `ADR-014` «El módulo de notificaciones permanece en el monolito», con disparador de revisión: `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/10-Arquitectura-de-Servicios/Criterios-de-Particion.md#L319-L358`.

### §4.4 Topologías de solución (`TEM-TOPO`)

Tres preguntas deciden: (1) ¿hay un consumidor que **no puede referenciar** un proyecto (móvil, WASM, terceros)? → proyecto de contratos (`T4`/`T5`), es restricción y no preferencia; (2) ¿algo necesita desplegarse o escalar aparte y los datos se separan? → `T4`; (3) ¿hace falta que el compilador verifique la dirección de dependencias? No → `T1`; sí → `T2` si el límite que importa es entre capas, `T3` si es entre superficies de entrada (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/20-Organizacion-de-Soluciones/Topologias-de-Solucion.md#L50-L69`).

| | `T1` único | `T2` capas | `T3` Web+API 1 proc. | `T4` 2 procesos | `T5` + clientes |
|---|:---:|:---:|:---:|:---:|:---:|
| Proyectos | 1 | 4 | 5 | 6 | 7+ |
| Desplegables | 1 | 1 | 1 | 2 | 2+ |
| Límite entre capas | disciplina | compilador | compilador | compilador | compilador |
| Proyecto de contratos | no | no | opcional | sí | sí |
| Cambio de contrato | — | — | compila o no | despliegue coordinado | versionado |

Fuente: `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/20-Organizacion-de-Soluciones/Topologias-de-Solucion.md#L234-L245`. Proyectos y procesos son ejes independientes: 1 proyecto en N instancias es escalado horizontal, no partición (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/20-Organizacion-de-Soluciones/Topologias-de-Solucion.md#L221-L230`).

- **`Contracts` no referencia `Domain`**: es la regla que sostiene `T5`; `Contracts` es un proyecto sin referencias, de tipos planos, y se trata como `CTX-3` aunque no se publique (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/20-Organizacion-de-Soluciones/Topologias-de-Solucion.md#L211-L215`).
- En `T3`, los controllers de un ensamblado referenciado **se descubren solos** (`N-17`); `AddApplicationPart` sólo hace falta si se rompe alguna de sus tres condiciones (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/20-Organizacion-de-Soluciones/Topologias-de-Solucion.md#L132-L139`).

### §4.5 Repositorio, solución, SDK y build compartido

| Tema | Lo que dice la guía | Autoridad | Cita |
|---|---|---|---|
| `.sln` vs `.slnx` | `.slnx` es XML, sin GUID, menos conflictos; CLI lo soporta desde SDK 9.0.200; existe `dotnet sln migrate`; en .NET 10 `dotnet new sln` crea `.slnx`; soporte en versiones de Visual Studio: la guía no afirma nada (no verificado); recomienda verificar la canalización antes de migrar | `N-11` | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/20-Organizacion-de-Soluciones/Estructura-de-Solucion.md#L52-L72` |
| `src/` + tests | `src/`, `eng/` y tests separados: de facto unánime; «`tests/` en la raíz y en plural» **no** lo respalda ninguno de los tres repos de Microsoft (2 de 3 anidan, 2 de 3 usan `test`) | `F-01`, `F-07` | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/20-Organizacion-de-Soluciones/Estructura-de-Solucion.md#L76-L98` |
| Otras carpetas | `perf/`, `samples/`, `docs/` (con `docs/adr/`), `eng/`/`build/`/`tools/`; ninguna especificada | facto | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/20-Organizacion-de-Soluciones/Estructura-de-Solucion.md#L100-L110` |
| Carpetas de solución | deben replicar el disco; las virtuales sólo para archivos sueltos de la raíz | propio | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/20-Organizacion-de-Soluciones/Estructura-de-Solucion.md#L112-L118` |
| Tipo de proyecto | lo define el atributo `Sdk`: `Microsoft.NET.Sdk`, `.Web`, `.Razor`, `.BlazorWebAssembly`, `.Worker`; además `Aspire.AppHost.Sdk` y `MSTest.Sdk`; `.Web` ya incluye `.Razor` | `N-10` | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/20-Organizacion-de-Soluciones/Tipos-de-Proyecto.md#L56-L74` |
| `Directory.Build.props/.targets` | MSBuild sube desde el `.csproj` y **se detiene en el primer** `Directory.Build.props`: no se acumulan; `.props` se importa al principio (el proyecto puede sobrescribir), `.targets` al final (gana sobre el proyecto); van propiedades comunes y análisis, **no** referencias de paquete funcionales (p. ej. EF Core) | `N-09` | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/20-Organizacion-de-Soluciones/Build-Compartido.md#L54-L110` |
| `Directory.Packages.props` | gestión central de versiones, anclaje transitivo, `VersionOverride`; «desde NuGet 6.2 y SDK 6.0.300» es dato de verificación parcial según la propia guía | `N-08` | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/20-Organizacion-de-Soluciones/Build-Compartido.md#L111-L171` |
| `global.json` | fija el SDK; `rollForward` (`disable`, `patch`, `latestFeature`, `latestMajor`), con `latestFeature` como «compromiso habitual» en el ejemplo (`10.0.300`); `allowPrerelease: false`. Otra guía del repo recomienda distinto (§7.7) | `N-13` | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/20-Organizacion-de-Soluciones/Build-Compartido.md#L172-L197` |

### §4.6 Carpetas o proyectos (`TEM-CVP`)

La única diferencia que importa: con proyectos, **el compilador** hace cumplir la dirección de la dependencia; con carpetas, la revisión humana (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/30-Organizacion-Interna/Carpetas-o-Proyectos.md#L17-L22`). El intercambio es garantía contra agilidad (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/30-Organizacion-Interna/Carpetas-o-Proyectos.md#L133-L148`).

**Esta guía recomienda** empezar con carpetas y partir sólo ante una de cuatro razones (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/30-Organizacion-Interna/Carpetas-o-Proyectos.md#L152-L169`):

1. Reutilización real (existente, no prevista) desde otra solución.
2. Empaquetar como NuGet (el contexto pasó a `CTX-3`).
3. Violación **repetida** de la dirección pese a la revisión: se invoca de forma reactiva, no preventiva.
4. Un consumidor que no puede referenciar el proyecto: hecho comprobable, no juicio.

Complemento: «disciplina de proyectos sin los proyectos» (carpetas tratadas como ensamblados, lo que no cruza el límite es `internal`, la regla escrita en un ADR o una prueba de arquitectura) (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/30-Organizacion-Interna/Carpetas-o-Proyectos.md#L169-L169`). Mecanismos intermedios: `internal` (limita al ensamblado, así que **dentro de un proyecto único no separa capas**), `InternalsVisibleTo` con uso legítimo para el proyecto de pruebas, analizadores Roslyn y pruebas de arquitectura; ninguno equivale al compilador (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/30-Organizacion-Interna/Carpetas-o-Proyectos.md#L94-L113`).

### §4.7 Modelos de capas y Vertical Slice

| Modelo | Origen (según la guía) | Mecanismo |
|---|---|---|
| N capas / Layered | `O-02` (Fowler), descrito en `N-12` | dependencia estrictamente descendente |
| Hexagonal / Ports & Adapters | `O-05`, Cockburn, 2005-09-04 | puertos y adaptadores |
| Onion | `O-06`, Palermo, 2008-07-29 | anillos concéntricos |
| Clean Architecture | `O-04`, Martin, 2017 | regla de dependencia |

Encabezados de cada modelo: `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/30-Organizacion-Interna/Modelos-de-Capas.md#L58-L135`. **Ninguno es estándar de Microsoft**: `N-12` los describe sin prescribirlos y `dotnet new` no genera ninguno (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/30-Organizacion-Interna/Modelos-de-Capas.md#L17-L22`). Hexagonal, Onion y Clean «dicen lo mismo»: la decisión real es binaria, invertir o no la dependencia hacia el dominio (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/30-Organizacion-Interna/Modelos-de-Capas.md#L136-L159`).

| Situación | Modelo que rinde |
|---|---|
| App interna, un desarrollador, CRUD | ninguno: carpetas por funcionalidad |
| Línea de negocio con reglas moderadas | N capas con dominio sin dependencias hacia abajo |
| Reglas densas y vida larga | Hexagonal, Onion o Clean, da igual cuál |
| Biblioteca (`CTX-3`) | inversión obligatoria |
| Integración con externos volátiles | Hexagonal (puertos de salida) |

Fuente: `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/30-Organizacion-Interna/Modelos-de-Capas.md#L354-L364`.

**Vertical Slice** (`O-07`, Bogard): «el código que cambia junto vive junto»; no es alternativa a las capas sino combinable, y la combinación es lo más frecuente (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/30-Organizacion-Interna/Vertical-Slice.md#L17-L22`). Disposición que la guía recomienda para sistemas medianos: cortes verticales en el primer nivel, capas dentro del corte cuando la funcionalidad lo justifica y un dominio compartido arriba para lo transversal (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/30-Organizacion-Interna/Vertical-Slice.md#L90-L90`). Screaming Architecture se trata como concepto atribuido sin fuente primaria (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/30-Organizacion-Interna/Vertical-Slice.md#L56-L64`).

### §4.8 Espacios de nombres (`TEM-NS`)

- Única parte de la organización interna que Microsoft especifica de forma **normativa** (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/30-Organizacion-Interna/Espacios-de-Nombres.md#L18-L18`): `<Empresa>.<Producto|Tecnología>[.<Funcionalidad>][.<Subespacio>]` (`N-01`); el ejemplo de aplicación interna omite la empresa (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/30-Organizacion-Interna/Espacios-de-Nombres.md#L54-L72`).
- El SDK compone el espacio de nombres = `RootNamespace` + ruta de carpeta; mover un archivo sin ajustarlo deja una inconsistencia **que el compilador no señala** (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/30-Organizacion-Interna/Espacios-de-Nombres.md#L76-L82`).
- `RootNamespace` vs `AssemblyName`: por defecto iguales al nombre del `.csproj`; divergen legítimamente en dos casos (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/30-Organizacion-Interna/Espacios-de-Nombres.md#L84-L97`).
- `ImplicitUsings` activado; `global using` propios en **un solo archivo** dedicado y **nunca** con espacios de nombres de infraestructura (un `global using Microsoft.EntityFrameworkCore;` lleva el acceso a datos a todas las capas sin rastro) (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/30-Organizacion-Interna/Espacios-de-Nombres.md#L221-L241`).
- En `CTX-3` el espacio de nombres es contrato: renombrarlo rompe a todo consumidor (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/30-Organizacion-Interna/Espacios-de-Nombres.md#L20-L20`).

### §4.9 Modelos, DTOs y contratos (`TEM-MODELOS`)

Regla: **cada representación pertenece a la capa que la consume, no a la que la produce** (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/30-Organizacion-Interna/Modelos-y-Contratos.md#L19-L20`).

| Representación | La cambia | Vive en | Ejemplo |
|---|---|---|---|
| Entidad de dominio | una regla de negocio | `Domain/` | `Reserva` |
| Modelo de persistencia (opcional) | un cambio de esquema | `Infrastructure/Persistence/` o la misma clase | `ReservaRecord` |
| Contrato / DTO | una versión de la API | proyecto de contratos o borde de la API | `ReservaResponse` |
| Modelo de presentación | un cambio de pantalla | junto al componente | `ReservaFilaVm` |

Fuente: `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/30-Organizacion-Interna/Modelos-y-Contratos.md#L52-L82`. El dominio no conoce el DTO; mapea la capa que expone. Cuántas hay lo decide la topología: en `T1`/`T2` no hay DTO de contrato (introducirlo es sobreingeniería); el salto está entre `T3` y `T4` (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/30-Organizacion-Interna/Modelos-y-Contratos.md#L323-L337`).

**Idioma por planos** (dueño del tema: `TEM-MODELOS`): plano estructural (`Domain`, `Application`, `Services`…) y plano del dominio (`Reserva`, `Sala`…) se deciden por separado; la combinación «estructura en inglés, dominio en el idioma del negocio» es admitida, y todo en español también es coherente; lo que falla es mezclar dentro de un plano (`Application.Puertos`) (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/30-Organizacion-Interna/Modelos-y-Contratos.md#L86-L104`). `DTOs` y `Models` como segmentos y el sufijo `Model` dicen poco (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/30-Organizacion-Interna/Modelos-y-Contratos.md#L106-L142`).

### §4.10 Nomenclatura

Capitalización (síntesis de la tabla normativa, `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/40-Nomenclatura/Capitalizacion.md#L62-L92`):

| Elemento | Convención | Autoridad |
|---|---|---|
| Namespace, tipo, método, propiedad, evento, campo público | PascalCase | `N-02` |
| **Constante `const`** y `static readonly` | **PascalCase** (no `SCREAMING_SNAKE_CASE`) | `N-02` |
| Interfaz / parámetro genérico | `I…` / `T…` | `N-01` |
| Atributo / excepción | sufijo `Attribute` / `Exception` | `N-01` |
| Método asíncrono | sufijo `Async` | `F-04` |
| Campo privado de instancia | `_camelCase` | `F-02` (documentado en `N-05`) |
| Campo privado estático | `s_camelCase` | `F-03`, estilo de `dotnet/runtime`, no norma general de Microsoft |
| Campo `[ThreadStatic]` | `t_camelCase` | práctica de `dotnet/runtime` sólo en prosa; a diferencia de `s_`, no está como regla en su `.editorconfig` |
| Parámetro / local / constante local | camelCase | `N-02` / `N-05` |

- Constantes en PascalCase: `int.MaxValue`, `string.Empty` (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/40-Nomenclatura/Capitalizacion.md#L96-L115`).
- Acrónimos: dos letras, ambas mayúsculas (`IO`, `UI`); tres o más, PascalCase (`Xml`, no `XML`) (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/40-Nomenclatura/Capitalizacion.md#L163-L175`).
- Prefijos y sufijos con su autoridad (`I`, `T`, `_`, `s_`/`t_`, `Async`: cuatro fuentes con pesos distintos); la atribución equivocada es «endémica» (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/40-Nomenclatura/Capitalizacion.md#L204-L287`). `EnforceCodeStyleInBuild` sin `.editorconfig` «parece verificar y no verifica» (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/40-Nomenclatura/Capitalizacion.md#L439-L443`).
- Alcance de las *Framework Design Guidelines* (`N-01`…`N-04`): reimpresión de la edición de 2008, escritas para **frameworks**; su rigor completo se justifica en `CTX-3`, pero la capitalización de `N-02` conviene igual en los cuatro contextos (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/40-Nomenclatura/README.md#L36-L42`).
- Categoría gramatical (`N-04`): tipos sustantivos, métodos verbos, eventos con tiempo verbal; `N-03` prohíbe abreviaturas y húngara (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/40-Nomenclatura/Nombrado-de-Tipos-y-Miembros.md#L17-L22`).
- Sufijos normativos (`Exception`, `Attribute`, `EventArgs`, `Collection`) frente a convencionales (`Service`, `Repository`, `Handler`…) (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/40-Nomenclatura/Nombrado-de-Tipos-y-Miembros.md#L137-L178`).
- Tests: tres estilos legítimos (`Metodo_Escenario_ResultadoEsperado`, `Should_X_When_Y` y prosa con guiones bajos); la elección es de `ACT-03` y **no es automatizable**; el guion bajo se admite porque nadie invoca un test desde código; las clases de prueba siguen la convención normal (`ServicioReservasTests`) (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/40-Nomenclatura/Nombrado-de-Tipos-y-Miembros.md#L179-L213`).
- Español o inglés: el vocabulario del framework no se elige; los sufijos de rol siguen al plano estructural; `Exception`/`EventArgs` siempre en inglés; rutas HTTP en kebab-case (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/40-Nomenclatura/Nombrado-de-Tipos-y-Miembros.md#L246-L278`).

Los 12 antipatrones de `TEM-ANTI`, ordenados de más a menos verificable (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/40-Nomenclatura/Antipatrones-de-Nombrado.md#L17-L22`):

| # | Antipatrón | # | Antipatrón |
|---|---|---|---|
| 1 | Notación húngara | 7 | Números mágicos y nombres de un carácter |
| 2 | Prefijo `C` en clases | 8 | Sufijo `Impl` |
| 3 | Prefijo `m_` | 9 | Prefijo `Base` mal usado |
| 4 | Abreviaturas y contracciones | 10 | Sinónimos inconsistentes |
| 5 | Nombres genéricos vacíos (`Manager`, `Helper`) | 11 | Enum plural sin `[Flags]` y singular con `[Flags]` |
| 6 | Nombres que mienten | 12 | CRUD sobre un dominio que no es CRUD |

Detalle: `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/40-Nomenclatura/Antipatrones-de-Nombrado.md#L44-L469`; qué se automatiza y qué no: `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/40-Nomenclatura/Antipatrones-de-Nombrado.md#L549-L568`.

### §4.11 Estilo de codificación y su automatización

- **C# usa Allman** (normativo, `N-06`; `F-06` lo reafirma) (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/50-Estilo-de-Codificacion/Formato-y-Llaves.md#L158-L164`); Java y JavaScript usan K&R sin argumento técnico que lo justifique. Casi todo el formato es arbitrario: la pregunta útil es «cuál usa este repositorio» (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/50-Estilo-de-Codificacion/Formato-y-Llaves.md#L18-L22`). Criterio propio: llaves siempre, también en bloques de una sentencia (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/50-Estilo-de-Codificacion/Formato-y-Llaves.md#L172-L172`), y ningún `#region` en código escrito a mano (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/50-Estilo-de-Codificacion/Formato-y-Llaves.md#L311-L319`).
- **Convenciones de lenguaje**: separa preferencia de corrección disfrazada: `var` y los cuerpos de expresión son estilo; anulables (qué compila), `record` (cómo se comparan instancias) y `async void` (dónde termina una excepción) no lo son (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/50-Estilo-de-Codificacion/Convenciones-de-Lenguaje.md#L18-L22`). `var` cuando el tipo es evidente del lado derecho (`N-06`) (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/50-Estilo-de-Codificacion/Convenciones-de-Lenguaje.md#L46-L59`). `async void` sólo en manejadores de eventos; detectarlo exige `VSTHRD100` (`N-16`, paquete aparte) elevada a `error`; `CancellationToken` se acepta y propaga, último parámetro (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/50-Estilo-de-Codificacion/Convenciones-de-Lenguaje.md#L312-L338`). `ConfigureAwait(false)`: innecesario en ASP.NET Core y Blazor Server (no hay `SynchronizationContext`), recomendado en bibliotecas `CTX-3` (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/50-Estilo-de-Codificacion/Convenciones-de-Lenguaje.md#L295-L310`).
- **Familias de reglas** en `.editorconfig`: `IDExxxx` estilo, `CAxxxx` calidad (pueden señalar defectos reales), opciones `dotnet_`/`csharp_` (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/50-Estilo-de-Codificacion/Automatizacion-del-Estilo.md#L106-L116`).
- **Severidades**: `none`, `silent`, `suggestion`, `warning`, `error`. Recomendación asimétrica: local `dotnet build` permisivo y canalización `dotnet build -warnaserror`; `TreatWarningsAsErrors` incondicional en `Directory.Build.props` no funciona (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/50-Estilo-de-Codificacion/Automatizacion-del-Estilo.md#L221-L248`).
- **Normalización (`ESC-3`)** en cinco pasos: anunciar y elegir momento → declarar la regla en `.editorconfig` primero → un commit por clase de cambio (`dotnet format whitespace`, `style`, `analyzers`) sin cambios funcionales → registrar los commits en `.git-blame-ignore-revs` → **elevar la severidad en el mismo commit que normaliza**. En repos grandes, normalizar por carpeta con un `.editorconfig` intermedio; la normalización oportunista no funciona (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/50-Estilo-de-Codificacion/Automatizacion-del-Estilo.md#L372-L436`).
- **`EnforceCodeStyleInBuild`**: sin él, las reglas `IDExxxx` sólo existen en el editor y la canalización no detecta nada; va en `Directory.Build.props` (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/50-Estilo-de-Codificacion/Automatizacion-del-Estilo.md#L279-L290`).

### §4.12 Patrones de código

- **Endpoints**: Minimal APIs y controllers están soportados de forma permanente, y la creencia de que las Minimal APIs son «para prototipos» es la que el documento desarma (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/60-Patrones-de-Codigo/Patrones-de-Endpoint.md#L18-L20`); la diferencia real es que los controllers traen una organización gratis que las Minimal APIs exigen decidir, y la sobrecarga sólo pesa en carga sintética o muy alto tráfico (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/60-Patrones-de-Codigo/Patrones-de-Endpoint.md#L52-L69`). Paso intermedio: `MapGroup` (desde .NET 7) + extracción a métodos de extensión, antes de migrar a controllers (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/60-Patrones-de-Codigo/Patrones-de-Endpoint.md#L73-L80`); en `ESC-1` recomienda route handlers con `MapGroup` desde el primer endpoint (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/60-Patrones-de-Codigo/Patrones-de-Endpoint.md#L160-L160`).
- **Repository sobre EF Core**: debate genuino, sin decreto; tabla de cuándo conviene cada opción; combinación defendible: repositorios para escrituras y `DbContext` con proyecciones para lecturas (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/60-Patrones-de-Codigo/Patrones-de-Acceso-a-Datos.md#L52-L88`).
- **Repositorio genérico** `IRepositorio<T>`: casi siempre falla (fuga de `IQueryable` o métodos que no alcanzan, y trata cada tabla como unidad en vez del agregado) (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/60-Patrones-de-Codigo/Patrones-de-Acceso-a-Datos.md#L92-L98`).
- **Specification**: sólo cuando la cantidad de métodos de consulta ya es un problema medible y los criterios se repiten; por anticipado es «la abstracción sobre la abstracción sobre el ORM» (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/60-Patrones-de-Codigo/Patrones-de-Acceso-a-Datos.md#L102-L106`).
- **CQRS** no implica event sourcing, dos bases, bus o mediador, ni consistencia eventual; afinidad directa con Vertical Slice (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/60-Patrones-de-Codigo/Patrones-de-Acceso-a-Datos.md#L110-L125`).
- **Migraciones**: viven junto al `DbContext`; las genera una persona; `Database.Migrate()` al arranque es simple pero compite con varias instancias; la alternativa es un script idempotente (`dotnet ef migrations script`) como paso separado del despliegue (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/60-Patrones-de-Codigo/Patrones-de-Acceso-a-Datos.md#L156-L169`).

### §4.13 El análisis integral (modelo antiguo → modelo actual)

| Pregunta | Qué responde | Cita |
|---|---|---|
| 1 | Qué pasó con DAO, MVC, Repository, DTO y Entity: era organización por tipo técnico; `TurnoModel` colapsa hasta cuatro tipos | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/61-Analisis-Integral/Analisis-Integral.md#L28-L101` |
| 2 | Equivalencia de los modelos nuevos con el anterior; la única diferencia es binaria (inversión) | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/61-Analisis-Integral/Analisis-Integral.md#L102-L266` |
| 3 | Cómo especificar a un equipo estructura y namespaces: topología → carpetas/proyectos → nomenclatura | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/61-Analisis-Integral/Analisis-Integral.md#L267-L369` |
| 4 | `Domain`, `Infrastructure`, `Contracts`, `record` y POCO; mapeo; cuántas representaciones según topología | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/61-Analisis-Integral/Analisis-Integral.md#L370-L551` |

Tesis: el modelo «no desapareció ni fue reemplazado por otro; fue re-encuadrado»; es N capas por tipo técnico y sigue siendo legítimo (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/61-Analisis-Integral/Analisis-Integral.md#L18-L18`). La síntesis nombra las cuatro decisiones que el modelo antiguo dejaba implícitas: dirección de la dependencia, eje de agrupación, cuántas representaciones según la topología y quién verifica los límites (compilador o disciplina). Encabezados: `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/61-Analisis-Integral/Analisis-Integral.md#L28-L44`; síntesis final: `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/61-Analisis-Integral/Analisis-Integral.md#L552-L563`. Usa el dominio de **turnos** (no reserva de salas) y la combinación «estructura en inglés, dominio en español» (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/61-Analisis-Integral/Analisis-Integral.md#L16-L26`).

---

## §5 Ejemplos, plantillas y cómo se usan

La carpeta no tiene laboratorios ejecutables ni proyectos: todo el código es **sintético** y está incrustado en Markdown (bloques `csharp`, `xml`, `json`, `ini`, `bash` y diagramas `mermaid`). El hilo conductor es el sistema de reserva de salas (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/README.md#L149-L151`).

| Necesidad | Dónde está el ejemplo | Cita |
|---|---|---|
| Arrancar un repositorio con todo el andamiaje | 10 plantillas comentadas | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/99-Anexos/Plantillas.md#L24-L377` |
| `.csproj` de contratos y `Program.cs` de `T3` | ejemplos de `TEM-TOPO` | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/20-Organizacion-de-Soluciones/Topologias-de-Solucion.md#L293-L354` |
| Configuración completa de build (reserva de salas) | caso sintético en `TEM-BUILD` | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/20-Organizacion-de-Soluciones/Build-Compartido.md#L229-L321` |
| Monolito modular con proyectos y registro de módulos | ejemplos de `TEM-MODU` | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/10-Arquitectura-de-Servicios/Monolito-Modular.md#L249-L349` |
| Inversión de dependencia y árbol de carpetas por modelo | ejemplos de `TEM-CAPAS` | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/30-Organizacion-Interna/Modelos-de-Capas.md#L197-L353` |
| Un corte vertical completo y su contraejemplo | `TEM-SLICE` | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/30-Organizacion-Interna/Vertical-Slice.md#L144-L316` |
| Jerarquía de las 4 representaciones, en inglés y en español | `TEM-MODELOS` | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/30-Organizacion-Interna/Modelos-y-Contratos.md#L143-L322` |
| `.editorconfig` comentado | anexo de `TEM-AUTO` | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/50-Estilo-de-Codificacion/Automatizacion-del-Estilo.md#L529-L616` |
| Revisión automatizada por un agente | comandos de inspección de archivos sobre las listas | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/99-Anexos/Listas-de-Verificacion.md#L162-L181` |

Uso previsto según la guía: estudiar de corrido siguiendo los cinco tramos; resolver algo concreto con la tabla de decisión; evaluar código ajeno con las listas y los «Criterios de calidad» de cada documento (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/README.md#L26-L34`). Los hashes del ejemplo de `.git-blame-ignore-revs` son ilustrativos.

---

## §6 Relaciones con otros índices

| Índice | Relación | Evidencia en la fuente |
|---|---|---|
| 01 Documentación técnica | Guía hermana con el mismo dominio de reserva de salas; su serie `90-Modelos-de-Arquitectura/` (monolítico, capas, hexagonal, microservicios, cliente-servidor, comparativa) trata los mismos modelos desde la documentación (ver 01) | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/README.md#L149-L149` (enlace roto, §7.1) |
| 04 Diseño REST API | La guía REST remite a `TEM-ENDP`, `TEM-MODELOS`, `TEM-PART`, `TEM-CAPAS` y `TEM-MICRO`; tiene su propio documento Minimal APIs vs controllers (ver 04) | `Guides/Arquitectura/Organizacion-Estilo-Rest-API/80-Implementacion-en-NET/Minimal-APIs-y-Controllers.md#L18-L22` |
| 05 Arquitectura .NET y laboratorio | Otra guía de arquitectura .NET (`Guides/Dot-NET-Arquitectura-Guide/`), con código compilable; su `Microservicios-Guide.md` se solapa con `TEM-MICRO` y ninguna de las dos enlaza a la otra (ver 05) | comprobado con `grep` en ambos sentidos (0 enlaces) |
| 06 Metodología de entorno | Recomienda por defecto distinto que `TEM-BUILD` sobre `global.json` (§7.7) (ver 06) | `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L325-L326` |
| 07 Testing E2E | Convenciones de nombre de tests y proyectos de prueba se tratan acá sólo como organización (ver 07) | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/40-Nomenclatura/Nombrado-de-Tipos-y-Miembros.md#L179-L200` |
| 08 Ramas, CI/CD y DevOps | La compuerta `-warnaserror` en la canalización y `.git-blame-ignore-revs` tocan CI y git (ver 08) | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/50-Estilo-de-Codificacion/Automatizacion-del-Estilo.md#L235-L248` |
| 14 Convenciones y glosario | Frontmatter, prefijos `ESC/CTX/ACT/FAM/TEM/ANEXO`, tres niveles de autoridad y pares confundibles del glosario son transversales (ver 14) | `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/99-Anexos/Glosario.md#L230-L245` |

Enlaces entrantes (comprobados con `grep` sobre todo el repo): sólo seis archivos de la guía REST nombran esta guía: `Guides/Arquitectura/Organizacion-Estilo-Rest-API/95-Transversales/Arquitectura-y-REST.md#L20-L24` (modelos de capas y servicios), su `95-Transversales/README.md`, `00-Marco-de-Referencia/Convenciones.md`, `20-Diseno-de-Recursos/Modelado-de-Recursos.md`, `80-Implementacion-en-NET/README.md` y `Minimal-APIs-y-Controllers.md`. `Guides/README.md` enlaza la carpeta `Arquitectura/`, no esta guía por nombre (`Guides/README.md#L24-L24`).

---

## §7 Hallazgos del dominio

### §7.1 Enlace roto a la guía hermana

`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/README.md#L149-L149` enlaza `../Documentacion-Tecnica/README.md`, que resuelve a `Guides/Arquitectura/Documentacion-Tecnica/README.md`: no existe. La guía hermana con el dominio de reserva de salas está en `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/README.md`, es decir, el destino correcto sería `../../Documentacion-Tecnica/Creacion-Guias-Tecnicas/README.md`. Cómo se comprobó: script que resolvió los 498 enlaces relativos (archivo y ancla con slug estilo GitHub) de la carpeta en la copia de ed622b1; fue el único roto. Origen comprobado: en `82b2fe1^` la guía vivía en `Guides/Organizacion-Estilo-Patrones-Codigo/` y la hermana en `Guides/Documentacion-Tecnica/` (con `README.md`), así que el enlace resolvía; la reorganización `82b2fe1` (2026-09-28) movió ambas a niveles distintos y no lo actualizó (`git ls-tree` de `82b2fe1^`).

### §7.2 Documento huérfano: el análisis integral

`61-Analisis-Integral/Analisis-Integral.md` (591 líneas) no figura en la tabla de contenido del README (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/README.md#L46-L137`) ni en el mapa conceptual, y ningún archivo del repo lo enlaza (`grep` de `Analisis-Integral` y `ANALISIS-INTEGRAL`: sólo aparece en sí mismo). Además cambia el dominio de ejemplo a turnos (lo declara, `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/61-Analisis-Integral/Analisis-Integral.md#L22-L22`) y declara `doc_type: analisis`, valor que no está entre los que fija `MARCO-CONVENCIONES` (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/00-Marco-de-Referencia/Convenciones.md#L48-L48`). Un lector que entra por el README o el mapa no lo encuentra.

### §7.3 El árbol de partición y la lista de criterios no coinciden

El árbol de `TEM-PART` pregunta, tras el veto de datos, por escalado → equipos → disponibilidad → **restricción tecnológica o normativa** (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/10-Arquitectura-de-Servicios/Criterios-de-Particion.md#L56-L67`). La lista textual enumera datos → **razones de cambio distintas** → escalado → equipos → disponibilidad/aislamiento, y agrupa lo normativo dentro del criterio 5 (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/10-Arquitectura-de-Servicios/Criterios-de-Particion.md#L86-L128`). El criterio 2 no es nodo del árbol (sólo aparece cerca, como «¿cambió poco en 6 meses?» del Bounded Context), y la restricción tecnológica no es criterio de la lista.

### §7.4 «Tres» o «cuatro» representaciones

`TEM-MODELOS` fija **cuatro** representaciones (dominio, persistencia opcional, contrato, presentación) (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/30-Organizacion-Interna/Modelos-y-Contratos.md#L52-L59`), mientras `TEM-DATOS` habla de «las **tres** representaciones —entidad de dominio, DTO y modelo de presentación—» remitiendo a ese mismo documento (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/60-Patrones-de-Codigo/Patrones-de-Acceso-a-Datos.md#L129-L131`). Es coherente si se cuenta la persistencia como opcional, pero el texto no lo dice.

### §7.5 Vigencia y respaldo

- Todos los documentos dicen `vigente` con `last_review` de julio de 2026; la carpeta sólo registra el commit de reorganización de septiembre. Las afirmaciones dependientes de versión (.NET 10 crea `.slnx` por defecto, soporte desde SDK 9.0.200, `global.json` de ejemplo con `10.0.300`) conviene re-verificarlas antes de usarlas como hecho actual (sin verificar contra Microsoft Learn en esta indexación).
- En `ANEXO-REFERENCIAS`, las 27 fuentes normativas y de facto llevan estado «Verificado» (`F-01`, `F-03` y `F-04` «con matiz»); las 8 obras (`O-xx`) no llevan columna de estado, y dos traen nota de reserva (fecha de `O-05`, ISBN de `O-02`) (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/99-Anexos/Referencias.md#L136-L153`). «Monolith first», Strangler Fig y la ley de Conway están marcados por la propia guía como no verificados en fuente primaria (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/99-Anexos/Referencias.md#L157-L171`).
- Los umbrales de partición y las filas «equipos que soporta bien» y «requiere `ACT-05` dedicado» son criterio propio declarado (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/10-Arquitectura-de-Servicios/Criterios-de-Particion.md#L80-L84`, `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/10-Arquitectura-de-Servicios/Criterios-de-Particion.md#L225-L225`).

### §7.6 Solapamiento con la guía REST

`TEM-ENDP` (Minimal APIs vs controllers) y `Guides/Arquitectura/Organizacion-Estilo-Rest-API/80-Implementacion-en-NET/Minimal-APIs-y-Controllers.md` tratan la misma elección; la REST declara que su foco es otro y remite a `TEM-ENDP`. Difieren en el **nivel de autoridad**, no en la recomendación: la REST afirma que la documentación oficial ya no es neutral y recomienda Minimal APIs para proyectos nuevos (su `N-24`) (`Guides/Arquitectura/Organizacion-Estilo-Rest-API/80-Implementacion-en-NET/Minimal-APIs-y-Controllers.md#L18-L22`); `TEM-ENDP` presenta ambos como soportados de forma permanente y recomienda route handlers en `ESC-1` como criterio propio (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/60-Patrones-de-Codigo/Patrones-de-Endpoint.md#L18-L18`, `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/60-Patrones-de-Codigo/Patrones-de-Endpoint.md#L160-L160`). Su anexo registra `N-18` (Minimal APIs overview), pero el cuerpo de `TEM-ENDP` no lo cita (`grep`). La postura oficial no se contrastó con Microsoft Learn en esta indexación (sin verificar; ver 04).

### §7.7 `global.json`: dos recomendaciones por defecto en el repo

`TEM-BUILD` presenta `rollForward: latestFeature` como «compromiso habitual» y dice que con `global.json` el build es reproducible (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/20-Organizacion-de-Soluciones/Build-Compartido.md#L186-L197`). La guía de metodología de entorno (`last_review` 2026-10-09, posterior) llama «fijar» sólo a `version` + `rollForward: disable`, y de un `rollForward` permisivo dice que «hace cumplir el piso, no el valor» (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L325-L326`). No se contradicen en el hecho, sí en el valor por defecto; ninguna de las dos remite a la otra. Al usar este índice para un `global.json`, leer ambas (ver 06).

### §7.8 Dependencias de identidad fuera de la guía

- La estructura de los documentos «la fija el Profile `Study-Guide-Documentation`» (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/00-Marco-de-Referencia/Convenciones.md#L66-L66`), que no está en el repo (`find` por nombre: sin resultados).
- `MARCO-CONVENCIONES` dice «los archivos se mueven, los IDs no» (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/00-Marco-de-Referencia/Convenciones.md#L26-L26`), pero `GUIA-INDICE`, `MARCO-*`, `MAPA-CONCEPTUAL`, `ANEXO-GLOSARIO`, `ANEXO-CHECK` y `ANEXO-REFERENCIAS` se repiten en otras guías del repo: un ID de esta guía sólo es único dentro de su carpeta. El inventario de repeticiones está en el 14 (ver 14).

---

## §8 Para la pregunta X, leé la fuente Y

| Pregunta | Abrí | Sección |
|---|---|---|
| ¿Por dónde empiezo según mi situación o mi contexto? | `G/01-Mapa-Conceptual/Mapa-Conceptual.md` | tablas por escenario y por contexto: `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/01-Mapa-Conceptual/Mapa-Conceptual.md#L69-L91` |
| ¿Monolito o microservicios? ¿Cuándo parto un servicio? | `G/10-Arquitectura-de-Servicios/Criterios-de-Particion.md` | árbol y cinco criterios |
| ¿Cómo hago cumplir los límites entre módulos sin partir? | `G/10-Arquitectura-de-Servicios/Monolito-Modular.md` | «Cómo se hacen cumplir los límites» |
| ¿Tengo un monolito distribuido? | `G/10-Arquitectura-de-Servicios/Microservicios.md` | «Los dos síntomas diagnósticos» |
| ¿Un proyecto o varios? ¿Web y API juntos? ¿Clientes móviles? | `G/20-Organizacion-de-Soluciones/Topologias-de-Solucion.md` | tres preguntas y `T1`…`T5` |
| ¿`.sln` o `.slnx`? ¿`src/` y `tests/`? | `G/20-Organizacion-de-Soluciones/Estructura-de-Solucion.md` | archivo de solución; disposición de carpetas |
| ¿Qué SDK uso en el `.csproj`? | `G/20-Organizacion-de-Soluciones/Tipos-de-Proyecto.md` | catálogo oficial |
| ¿Dónde van las versiones NuGet? ¿Qué pongo en `global.json`? | `G/20-Organizacion-de-Soluciones/Build-Compartido.md` | `Directory.Packages.props`; `global.json` (y §7.7) |
| ¿Capas en carpetas o en proyectos? | `G/30-Organizacion-Interna/Carpetas-o-Proyectos.md` | «El criterio de esta guía» |
| ¿Clean, Onion o Hexagonal? | `G/30-Organizacion-Interna/Modelos-de-Capas.md` | «Qué comparten…» y «Cuándo cada modelo se justifica» |
| ¿Por capa o por funcionalidad? | `G/30-Organizacion-Interna/Vertical-Slice.md` | «Capas y cortes: la tensión real» |
| ¿Cómo nombro los namespaces? ¿`global using`? | `G/30-Organizacion-Interna/Espacios-de-Nombres.md` | convención normativa; `global using` |
| ¿Dónde van los DTOs? ¿Inglés o español? | `G/30-Organizacion-Interna/Modelos-y-Contratos.md` | cuatro representaciones; dos planos |
| ¿PascalCase o camelCase? ¿`_` o `s_`? ¿`XmlDocument`? | `G/40-Nomenclatura/Capitalizacion.md` | tabla normativa; acrónimos |
| ¿Cómo llamo a una clase, un método o un test? | `G/40-Nomenclatura/Nombrado-de-Tipos-y-Miembros.md` | sufijos; nombrado de tests |
| ¿Por qué no `Manager`, `Helper`, `Impl`? | `G/40-Nomenclatura/Antipatrones-de-Nombrado.md` | antipatrones 5 y 8 |
| ¿Allman o K&R? ¿`#region`? | `G/50-Estilo-de-Codificacion/Formato-y-Llaves.md` | «C# usa Allman»; `#region` |
| ¿`var`? ¿`record`? ¿`async void`? | `G/50-Estilo-de-Codificacion/Convenciones-de-Lenguaje.md` | secciones homónimas |
| ¿Cómo hago cumplir el estilo y normalizo sin romper `git blame`? | `G/50-Estilo-de-Codificacion/Automatizacion-del-Estilo.md` | severidad; `ESC-3` |
| ¿Minimal APIs o controllers? | `G/60-Patrones-de-Codigo/Patrones-de-Endpoint.md` | comparación; `MapGroup` |
| ¿Repositorio sobre EF Core? ¿CQRS? | `G/60-Patrones-de-Codigo/Patrones-de-Acceso-a-Datos.md` | debate; CQRS |
| ¿Qué pasó con `Models/Repositories/Services/DTOs`? | `G/61-Analisis-Integral/Analisis-Integral.md` | preguntas 1 a 4 |
| ¿Qué reviso en un repositorio ajeno? | `G/99-Anexos/Listas-de-Verificacion.md` | lista 4 |
| ¿Esta regla es de Microsoft o es convención? | `G/99-Anexos/Referencias.md` | secciones 1 a 4 |

Las 30 preguntas frecuentes con su documento están en `Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/01-Mapa-Conceptual/Mapa-Conceptual.md#L99-L130`.

---

## Fuentes

`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/**`

Además se consultaron, sólo para relaciones y comprobación de enlaces:

- `Guides/Arquitectura/Organizacion-Estilo-Rest-API/80-Implementacion-en-NET/Minimal-APIs-y-Controllers.md`
- `Guides/Arquitectura/Organizacion-Estilo-Rest-API/95-Transversales/Arquitectura-y-REST.md`
- Los otros cuatro archivos de la guía REST que enlazan esta (sólo la línea del enlace)
- `Guides/Documentacion-Tecnica/Creacion-Guias-Tecnicas/README.md` (existencia, destino correcto del enlace roto) y el listado de su `90-Modelos-de-Arquitectura/`
- `Guides/Dot-NET-Arquitectura-Guide/` (listado de archivos y `grep` de enlaces, sin lectura de contenido)
- `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md` (filas de `global.json`, §7.7)
- `Guides/README.md` (fila «Arquitectura»)
- Inventario de etapa 0 (totales por archivo y historia git de la carpeta).
