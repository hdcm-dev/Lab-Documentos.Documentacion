# 08 · Ramas, CI/CD y DevOps

> **Propósito**: destilar el modelo de ramas, versionado y pull requests adoptado por el repositorio
> (`GF-GUIA`), sus dos guías prácticas (GitFlow y GitHub Flow), los tres workflows anexos, la guía de
> estudio de GitHub Actions (`GHA-00`) y el material DevOps importado, para responder preguntas del
> dominio sin abrir los 14 archivos y saber cuál abrir para el detalle.
> **Fuente primaria**: `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md`
> (documento único, `status: vigente`); el resto del dominio se lee contra él.
> **Vigencia**: ia-db 3.0 · Lab-Documentos main ed622b1 (2026-12-09) · generado 2026-12-10

## §1 En una pantalla

| Pregunta | Respuesta corta | Dónde |
|---|---|---|
| ¿Qué modelo de ramas se adoptó? | **Tronco con ramas de release**: `main` + ramas cortas + `release/x.y`. No es GitFlow aunque la carpeta se llame `GitFlow/` | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L847-L878` |
| ¿Hay `develop`, `homologacion` o `produccion`? | No: homologación y producción son **ambientes**; entre ellos se mueven artefactos | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L875-L876` |
| ¿Dónde se corrige un defecto? | En `main`, con una prueba; después **cherry-pick** a la release (reglas 4 y 5) | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L904-L922` |
| ¿Única excepción? | Emergencia en producción: `hotfix/` desde el **tag**, PR a la release y retorno a `main` el mismo día | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L973-L1001` |
| ¿Versionado? | SemVer `MAJOR.MINOR.PATCH`, candidatas `-rcN`, demos `-demo.N`; commits Conventional Commits | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1172-L1188` |
| ¿Cómo se integra? | PR en borrador → revisión (1 aprobación; 2 en rutas de `CODEOWNERS`) → **squash merge** | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1425-L1450` |
| ¿Qué verifica la CI? | Compilación con advertencias como errores, descubrimiento de pruebas y regresión E2E; nada más hoy | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1431-L1436` |
| ¿Qué workflows trae el modelo? | `ci.yml`, `release.yml`, `auditoria-convergencia.yml` en `Anexos/workflows/` | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Anexos/workflows/README.md#L16-L25` |
| ¿Cómo se aprende Actions? | `GHA-00`: vocabulario → sintaxis → 10 escenarios con workflows reales del workspace | `Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L14-L26` |
| ¿Y la `DevOps-Guide`? | Material **importado** de otro proyecto (librería Motor DSL, `Ejemplo_IA_SDD_Template`); una de sus guías **choca** con el modelo adoptado | §6 de este índice |

Lo esencial en tres frases: GF-GUIA, escrito para el equipo del laboratorio de GitFlow, documenta en serio GitFlow pero adopta otro modelo, y lo
dice explícitamente (`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L637-L641`);
toda afirmación del cuerpo lleva marca **[F]** (fuente externa) o **[C]** (convención propia,
discutible) (`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L25-L35`);
y la DevOps-Guide responde a otro contexto (una librería NuGet con GitHub Flow estricto), así que no
se toma como norma del repositorio.

## §2 Inventario

### §2.1 Árbol del dominio (14 archivos de texto, 10 701 líneas)

```text
Guides/
├── GitFlow/                                           (sin README propio)
│   ├── Estandares-Modelo-Ramas-Guide/
│   │   ├── Estandares-Modelo-Ramas.md       2029  GF-GUIA · documento único, vigente
│   │   └── Anexos/workflows/
│   │       ├── README.md                     103  GF-AX-WF · contrato y verificación
│   │       ├── ci.yml                         92
│   │       ├── release.yml                    74
│   │       └── auditoria-convergencia.yml     90
│   └── Git-Flow-Guides/
│       ├── GitFlow-Practice-Guide/
│       │   ├── README.md                      91  GF-09 · rotación de roles
│       │   └── Guia-Practica-GitFlow.md     1178  GF-09-ESCENARIOS · 8 escenarios (00–07)
│       └── GitHubFlow-Practice-Guide/
│           ├── README.md                     150  GHF-IDX
│           └── Guia-Practica-GitHubFlow.md  1067  GHF-GUIA · 8 escenarios (00–07) + anexos
└── Despliegue/                                        (sin README propio)
    ├── GitHub-Action-Guide/
    │   └── GitHub-Action-Guide.md           2974  GHA-00 · guía de estudio
    ├── DevOps-Guide/                                  (importada, sin README ni frontmatter)
    │   ├── marco-teorico.md                 1637
    │   ├── guia-flujo-trabajo-versionado.md  714
    │   ├── plan-mejoras-devops_v1.0.md       400
    │   └── publish-nuget.md                  102
    └── Documentacion-Informe-Despliegue/              → no es de este dominio: ver 02
```

### §2.2 Cantidades por bloque

| Bloque | Archivos | Líneas | `owner` declarado | `last_review` |
|---|---:|---:|---|---|
| Estándar de ramas + anexos | 5 | 2 388 | Lab-GitFlow | 2026-08-23 |
| Guías prácticas (GitFlow, GitHub Flow) | 4 | 2 486 | Lab-GitFlow | 2026-08-23 (GitFlow) · 2026-08-25 (`GHF-IDX`) · 2026-09-01 (`GHF-GUIA`) |
| Guía de GitHub Actions | 1 | 2 974 | Lab-GitFlow | 2026-08-31 |
| DevOps-Guide (importada) | 4 | 2 853 | — (encabezado propio, sin frontmatter) | 2026-04-25 (marco, plan) · «Abril 2026» (guía de flujo) · sin fecha (`publish-nuget.md`) |

Historia git de estas carpetas (últimos tres commits): `82b2fe1` 2026-09-28 reorganización de
`Guides/` por categoría; `b6bf31a` 2026-10-27 y `257d4aa` 2026-10-28, redacciones de nombres
privados en la guía de Actions. La DevOps-Guide entró el 2026-09-13 (`f94a981`, commit sin mensaje descriptivo) en
`Guides/DevOps-Guide/` y pasó a `Guides/Despliegue/` con `82b2fe1` (`git log --follow` de sólo lectura).

### §2.3 Los workflows propios del repositorio no son de este índice

`.github/` tiene cinco workflows en `workflows/` (`docs-enlaces-semanal`, `docs-guard`,
`framework-concept-demo`, `framework-concept-ios`, `mini-demo-movilidad`) y una plantilla de PR.
No implementan el modelo de §4: son la CI del sistema documentador y de los laboratorios (ver 12 y 13; la
plantilla, ver 00). Lab-Documentos tampoco integra sus PR con ese modelo: sus delegaciones del merge piden commit
de merge, nunca `squash` (`CHANGELOG.md#L35`; ver 00 §6.2), y al generar esta base no tenía ramas `release/x.y`.

## §3 Mapa de la estructura interna

### §3.1 `Estandares-Modelo-Ramas.md` (GF-GUIA) — qué responde cada parte

Consolida 13 `doc_id` anteriores (GF-01…GF-08 y cinco anexos)
(`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1-L12`).

| Sección | Líneas | Responde |
|---|---|---|
| 1 Marco de referencia | 113–249 | Escenarios E-01…E-08, contextos C-1…C-4, actores A-PO…A-AUT |
| 2 Mapa conceptual | 250–346 | Entrada por escenario, rol, artefacto; rutas de lectura |
| 3 Fundamentos de Git | 347–507 | `merge`, `squash merge`, `rebase`, `cherry-pick`, `tag` |
| 4 GitFlow | 508–703 | El modelo de Driessen y su nota de 2020 |
| 5 Cómo elegir el modelo | 704–846 | Cuatro modelos comparados, criterio en tres preguntas, evidencia DORA |
| 6 Modelo adoptado | 847–1124 | Inventario de ramas, siete reglas, nomenclatura, excepción, guardarraíles, antipatrones |
| 7 Integración y versionado | 1125–1414 | Rama/tag/artefacto/ambiente, SemVer, ciclo de versión, promoción, QA por ambiente, demos, autorización |
| 8 PR y pruebas automatizadas | 1415–1634 | Ciclo del PR, tamaño, pipeline por disparador, protección de rama |
| Anexos A–E | 1635–2029 | Glosario, plantillas (issue, PR, commit, registro de release), listas por actor, preguntas, fuentes |

### §3.2 Guías prácticas

| Guía | Ejercita | Escenarios (orden de ejecución) | Cita |
|---|---|---|---|
| `Guia-Practica-GitFlow.md` | El modelo **adoptado** (tronco + release), pese al nombre | 00 → 01 → 03 → 02 → 04 → 05 → 06 → 07 | `Guides/GitFlow/Git-Flow-Guides/GitFlow-Practice-Guide/Guia-Practica-GitFlow.md#L82-L90` |
| `Guia-Practica-GitHubFlow.md` | GitHub Flow como **línea de base** no adoptada | 00 a 07 | `Guides/GitFlow/Git-Flow-Guides/GitHubFlow-Practice-Guide/README.md#L14-L23` |

Escenarios de la práctica del modelo adoptado
(`Guides/GitFlow/Git-Flow-Guides/GitFlow-Practice-Guide/Guia-Practica-GitFlow.md#L104-L115`):

| # | Escenario | Ejercita |
|---|---|---|
| 00 | Preparación | Repositorio, protección de rama, pipeline, `CODEOWNERS` |
| 01 | Funcionalidad nueva | Rama corta, PR, revisión, squash merge |
| 02 | Defecto con release abierta | Prueba que falla primero, cherry-pick, nueva candidata |
| 03 | Corte de release | Corte retroactivo, candidata, admisión, tag final, promoción |
| 04 | PR que rompe la regresión | E-08 |
| 05 | Emergencia en producción | Hotfix desde el tag y retorno obligatorio |
| 06 | Versión de demostración | Artefacto identificable y desechable |
| 07 | Cierre y auditoría | Convergencia (`git cherry`), higiene de ramas, retrospectiva |

Escenarios de GitHub Flow que no existen en el otro modelo: corrección hacia adelante sin hotfix,
cambio grande con feature flag y reversión
(`Guides/GitFlow/Git-Flow-Guides/GitHubFlow-Practice-Guide/Guia-Practica-GitHubFlow.md#L183-L194`).
Las tres consecuencias que la guía quiere hacer sentir: el defecto de producción se corrige en la
principal, hacen falta feature flags y hace falta regresión automatizada fuerte
(`Guides/GitFlow/Git-Flow-Guides/GitHubFlow-Practice-Guide/Guia-Practica-GitHubFlow.md#L110-L125`).

Ambas se diseñaron para un equipo de **tres personas** (I1, I2, I3) que rotan por los actores
(`Guides/GitFlow/Git-Flow-Guides/GitFlow-Practice-Guide/README.md#L29-L40`) y se ejecutan sobre el
repositorio externo `Lab-GitFlow` con `Lab-E2E.WebBlazor` como sistema bajo prueba
(`Guides/GitFlow/Git-Flow-Guides/GitFlow-Practice-Guide/README.md#L14-L19`).

### §3.3 `GitHub-Action-Guide.md` (GHA-00)

| Parte | Líneas | Responde |
|---|---|---|
| 1 Marco conceptual | 91–237 | CI, entrega vs despliegue continuo, pipeline/stage/puerta, qué prueba corre dónde |
| 2 Qué es Actions | 238–353 | Modelo de ejecución, dónde vive un workflow, interfaz |
| 3 Marco de referencia | 354–418 | Escenarios E-01…E-10, contextos C-1…C-5 (runners, público/privado), actores |
| 4 Mapa conceptual | 419–462 | Entrada por escenario, síntoma y artefacto |
| 5 Anatomía | 463–1114 | `name`, `on`, `permissions`, `concurrency`, `jobs`, `steps`, `if`, artefactos y caché, `GITHUB_ENV`/`OUTPUT`, contextos, `env` |
| 6 Composición | 1115–1351 | Workflows reutilizables, acciones, matrices |
| 7 Escenarios | 1352–2146 | Verificar PR y `main`, puertas, NuGet, FTP, imagen, móvil, release, entorno desplegado, regresión programada |
| 8 Cadena de suministro | 2147–2256 | SCA, SBOM, lo que el workspace no hace (firma, atestaciones) |
| 9 Operación | 2257–2460 | Runners, costo, secretos y permisos, protección de rama, diagnóstico |
| Anexos A–F | 2461–2974 | Glosario, plantillas comentadas, listas, preguntas, fuentes, catálogo de evidencia |

Usa una tercera marca, **[E: ID]**, para lo comprobado leyendo archivos del workspace el 2026-08-31
(`Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L38-L53`); los ID resuelven en el
catálogo del Anexo F, que apunta a workflows de **otros repositorios** del workspace
(`Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L2908-L2927`).

### §3.4 DevOps-Guide (importada)

| Archivo | Qué es | Contexto de origen | Cita |
|---|---|---|---|
| `marco-teorico.md` | Marco metodológico: CALMS, DORA, SemVer/CalVer, Conventional Commits, cinco estrategias de branching, pipeline de 15 stages, supply chain (SLSA, SBOM, SSDF, Sigstore, CRA), GitOps, seis contextos de industria; su §12 se titula «D1–D7» pero desarrolla D1–D5 y D7 (D6 sólo está en el plan) | Librería Motor DSL (4 paquetes NuGet), carpeta `/devs/devops/` de otro repositorio | `Guides/Despliegue/DevOps-Guide/marco-teorico.md#L12-L18`, `Guides/Despliegue/DevOps-Guide/marco-teorico.md#L50-L52`, `Guides/Despliegue/DevOps-Guide/marco-teorico.md#L1396-L1484` |
| `guia-flujo-trabajo-versionado.md` | Onboarding de equipo .NET: ramas `main` + `homologacion`, versión de cuatro partes, ramas `maintenance/`, diccionario de commits | Sin origen declarado; «Abril 2026» | `Guides/Despliegue/DevOps-Guide/guia-flujo-trabajo-versionado.md#L1-L6` |
| `plan-mejoras-devops_v1.0.md` | Registro archivístico de un plan de mejoras ejecutado con subagentes; tabla de decisiones D1–D7 completa; estado congelado «En ejecución (Fase 1 cerrada; Fase 2 en curso; Fase 3 pendiente)» (`Guides/Despliegue/DevOps-Guide/plan-mejoras-devops_v1.0.md#L1-L8`, `Guides/Despliegue/DevOps-Guide/plan-mejoras-devops_v1.0.md#L59-L71`) | `/docs/09_devops` de `Ejemplo_IA_SDD_Template` | `Guides/Despliegue/DevOps-Guide/plan-mejoras-devops_v1.0.md#L14-L14` |
| `publish-nuget.md` | Receta manual de `dotnet pack`/`push` a GitHub Packages y NuGet.org, en orden de dependencias | Sin origen declarado | `Guides/Despliegue/DevOps-Guide/publish-nuget.md#L1-L11` |

## §4 Conceptos y decisiones clave del modelo adoptado

### §4.1 Inventario de ramas y nomenclatura

| Rama | Vida | Nace de | Quién escribe |
|---|---|---|---|
| `main` | permanente | — | sólo merges de PR |
| `feature/*`, `fix/*`, `chore/*` | objetivo ≤ 2 días; > 7 días incumple **[C]** | `main` | el desarrollador asignado |
| `release/x.y` | semanas, después se borra | `main` o un commit anterior | sólo cherry-picks y hotfixes por PR |

El inventario tiene **tres tipos y «no hay un cuarto»**; entre 2 y 7 días la rama está en regla
(`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L855-L876`). Fuera del
inventario hay dos ramas de vía única: `hotfix/NNN-desc`, sólo en emergencia, nace del **tag** de
producción y va por PR a la release (`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L962-L971`),
y `cherry/NNN-desc`, cortada de la propia `release/x.y` para que el cherry-pick entre por PR: no hay
push directo a `release/*` para nadie (`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1044-L1049`).
Prefijos con el número de issue adelante, p. ej. `feature/107-filtro-por-partida`.

### §4.2 Las siete reglas

| # | Regla | Marca | Se suspende en emergencia |
|---|---|---|---|
| 1 | Toda rama nace de `main` actualizado | [C] | sí (nace del tag) |
| 2 | `main` protegida: PR, CI en verde y ≥ 1 aprobación | [C] | no |
| 3 | Un issue → una rama → un PR → un commit en `main` | [C] | sí (dos ramas, dos PR) |
| 4 | El defecto se reproduce y corrige en el tronco, con prueba, y después se cherry-pickea | [F: TBD-1, SRE-2, GL-1] | no |
| 5 | No se corrige en la release esperando llevarlo después al tronco | [F: TBD-2] | sí (retorno el mismo día) |
| 6 | Se construye una vez; se promociona el artefacto | [F: SRE-1] | no |
| 7 | La configuración depende del ambiente por variable, nunca de la rama ni de compilación condicional | [C] | no |

Fuente: `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L904-L922` y
`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L990-L1001`. Las reglas 4
y 5 son «el corazón del modelo»; el documento reconoce que GitFlow propone lo contrario y lo resuelve
por contexto (`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L924-L943`).

La emergencia se activa **sólo** con servicio caído o degradado para usuarios ahora, o con una
vulnerabilidad siendo explotada, a partir de un hecho registrado; un cherry-pick que no aplica limpio
**no** es emergencia (`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L975-L988`).

### §4.3 Cómo se eligió el modelo

| Contexto (GF-GUIA) | Modelo que encaja |
|---|---|
| C-1 sin release abierta, despliegue continuo | GitHub Flow |
| C-2 release abierta, una versión viva | Tronco + release, o GitLab Flow |
| C-3 producción comprometida | El que esté en uso, con su vía de excepción |
| C-4 varias versiones vivas | GitFlow |

Fuente: `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L759-L766`. El umbral
de C-4 es **tres o más versiones soportadas** (dos siguen en C-2), y no se confunde con las releases
vivas, dos como máximo (`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L155-L161`). El
criterio en tres preguntas (versiones simultáneas, frecuencia de liberación, calidad de la regresión)
está en `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L768-L777`, y su
aplicación al caso del equipo (web, una versión viva, liberación con autorización) en
`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L794-L800`.

Sobre la evidencia: DORA asocia mejor desempeño con ≤ 3 ramas activas e integración diaria, pero es
encuesta transversal (correlación, no causalidad)
(`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L779-L792`). La nota de
2020 de Driessen restringe GitFlow a software versionado con varias versiones vivas
(`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L618-L641`).

### §4.4 Objetos, ambientes y versionado

| Concepto | Regla | Cita |
|---|---|---|
| Rama ≠ tag ≠ artefacto ≠ ambiente | «Qué hay en producción» se responde con un tag, nunca con una rama | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1131-L1142` |
| Desplegar ≠ liberar | Desplegar es técnico; liberar es decisión de negocio; los feature flags los separan | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1144-L1149` |
| Ambientes | Integración (punta de `main`), homologación (`-rcN`), producción (último liberado), efímero (`-demo.N`), con responsable y fidelidad según ISO 29119 | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1151-L1170` |
| Versión | SemVer de tres partes; el sufijo baja la precedencia (`v1.4.0-rc2` < `v1.4.0`) | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1172-L1188` |
| Corte de release | Lo más tarde posible; admite corte retroactivo desde un SHA anterior | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1230-L1239` |
| Releases vivas | Dos como máximo: la de producción y la candidata | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1241-L1244` |
| Promoción | Un binario identificado por nombre + SHA-256; se mueve, no se recompila | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1272-L1290` |
| Demostración | Tag `-demo.N` sobre `main`, nunca una rama de demo; sin soporte | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1342-L1356` |

### §4.5 Pull requests, pipeline y protección

| Tema | Decisión | Cita |
|---|---|---|
| Ciclo del PR | Borrador con el primer commit → `Closes #N` → listo → revisión → squash merge y borrado de rama | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1425-L1443` |
| Por qué squash | Un commit por issue en `main` hace el cherry-pick de un solo SHA (sostiene la regla 4) | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1445-L1450` |
| Tamaño | Cambios chicos; quien revisa responde en ≤ 1 día hábil [F: GOOG-1, GOOG-2] | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1452-L1469` |
| Costo de verificación | PR: un navegador; `main`, `release/*`, cola de merge: matriz completa | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1480-L1497` |
| Protección | Sin push directo en `main` y `release/*`; checks obligatorios; Code Owners; 2 aprobaciones en `.github/workflows/**` y `src/**/Persistencia/**` | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1535-L1546` |
| Un solo check | Exigir un job resumen; un job salteado no es aprobado | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1548-L1552` |
| Tags `v*` | Sólo A-OPS crea tags de versión; el commit debe ser alcanzable desde `main` o una `release/*`; la versión final exige registro previo de A-AUT (las `-rc` no). Si no se configura, se escribe como riesgo aceptado [C] | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1553-L1569` |

Dos separaciones de funciones **[C]**: quien escribe no declara verificado (el issue lo cierra A-QA)
y quien construye el artefacto no autoriza su liberación (A-OPS produce, A-AUT autoriza)
(`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L186-L193`).

### §4.6 Conceptos de la guía de Actions que conviene tener a mano

| Concepto | Lo que fija | Cita |
|---|---|---|
| Entrega vs despliegue continuo | En entrega decide una persona; en despliegue, el pipeline. Ningún repo de referencia despliega solo a producción [E: OBS-10] | `Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L127-L146` |
| Regla de reparto fuente/host | Si para cambiarlo hay que conocer el fuente, es del fuente; si hay que conocer el host, del proyecto de contenedor | `Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L408-L416` |
| Runners | Alojado: limpio y por minuto en privados; autoalojado: persiste estado y desaconsejado en repos públicos [F: GHDOC-16] | `Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L2259-L2286` |
| Secretos | Nada de infraestructura en el YAML; validar que exista; enmascarar no es cifrar; uno por destino | `Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L2328-L2345` |
| Protección de rama | «Un pipeline sin protección de rama es una sugerencia»; lista mínima para cerrar el círculo | `Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L2382-L2403` |
| Huecos declarados | Sin firma de artefactos ni atestaciones de procedencia (SLSA se menciona, no se desarrolla) | `Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L2228-L2237` |

## §5 Laboratorios y ejemplos: cómo se usan

### §5.1 Los tres workflows anexos

| Archivo | Disparadores | Qué hace | Cita |
|---|---|---|---|
| `ci.yml` | `push` y `pull_request` a `main` y `release/**`, `merge_group` | Verificación rápida → E2E vía el reutilizable `e2e.yml` (chromium en PR, cuatro configuraciones de navegador en lo integrado) → job resumen `ci-ok` («CI aprobada») | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Anexos/workflows/ci.yml#L11-L21` |
| `release.yml` | `push` de tag `v*` | Verifica la referencia etiquetada con matriz completa, construye una vez y publica; único con `contents: write` | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Anexos/workflows/release.yml#L9-L25` |
| `auditoria-convergencia.yml` | `schedule` diario (06:15 UTC), `push` a `release/**`, `workflow_dispatch` | `git cherry origin/main <release>`: reporta correcciones de release sin equivalente en `main`, salvo las que declaran `Convergencia:` | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Anexos/workflows/auditoria-convergencia.yml#L56-L66` |

El job resumen sólo da verde con `success` explícito de cada job previo; `skipped` falla
(`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Anexos/workflows/ci.yml#L73-L92`).

Contrato que dan por sentado (`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Anexos/workflows/README.md#L29-L46`):
un `e2e.yml` reutilizable con exactamente cuatro entradas (`navegadores`, `url-base`, `referencia`,
`retencion-dias`, sin shards), el proyecto de pruebas .NET de `Lab-E2E.WebBlazor`, un runner
autoalojado con etiqueta propia (en un runner alojado basta cambiar `runs-on:` por `ubuntu-latest`)
y un repositorio de práctica **privado**, porque en un runner persistente un PR ajeno sería
ejecución remota de código. Por qué corren sin `container:`: el runner exigido es él mismo un
contenedor sin acceso a Docker (`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Anexos/workflows/README.md#L58-L64`);
la contradicción con GF-GUIA está en §8.6.

Estado de verificación declarado por la fuente
(`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Anexos/workflows/README.md#L75-L103`):

| Archivo | Estado |
|---|---|
| `ci.yml` | Corrió en GitHub Actions el 2026-08-25, en verde, con la matriz completa |
| `auditoria-convergencia.yml` | Lógica de shell comprobada fuera de Actions (2026-08-23); el disparo en Actions sin verificar |
| `release.yml` | Sin verificar: su disparador (tag `v*`) no se dio todavía |

### §5.2 Cómo se corre una práctica

1. Leer el marco de GF-GUIA (escenarios, contextos, actores) y asignar I1–I3.
2. Escenario 00: sembrar la aplicación, comprobar que las pruebas corren, copiar los workflows del
   anexo, configurar la protección y `CODEOWNERS`
   (`Guides/GitFlow/Git-Flow-Guides/GitFlow-Practice-Guide/Guia-Practica-GitFlow.md#L119-L150`).
3. Seguir el orden ejecutable, no el de lectura: el 03 crea `release/1.0`, que el 02 necesita.
4. Cerrar con el 07: `git cherry -v main release/1.0` sin `+` salvo los marcados `Convergencia:`
   (`Guides/GitFlow/Git-Flow-Guides/GitFlow-Practice-Guide/Guia-Practica-GitFlow.md#L1165-L1174`).

Requisitos: permiso para configurar protección de rama, el runner (o uno alojado) y Docker en cada
máquina (`Guides/GitFlow/Git-Flow-Guides/GitFlow-Practice-Guide/Guia-Practica-GitFlow.md#L97-L102`).
Tiempo: los escenarios 01 a 05 llevan una jornada con esperas reales de revisión
(`Guides/GitFlow/Git-Flow-Guides/GitFlow-Practice-Guide/Guia-Practica-GitFlow.md#L92-L94`).

Trampa documentada: **no anteponer `scripts/publicar.sh`** a `scripts/pruebas.sh`; el fixture publica
solo, y con un binario autocontenido previo las 22 pruebas caen en `OneTimeSetUp` (código 150). Para
probar el autocontenido: `PUBLICAR_ANTES_DE_PROBAR=false scripts/pruebas.sh chromium`
(`Guides/GitFlow/Git-Flow-Guides/GitFlow-Practice-Guide/Guia-Practica-GitFlow.md#L202-L220`).

Las dos prácticas usan el mismo repositorio y dejan estados incompatibles (una crea `release/1.0` y
tags; la otra supone que no hay ramas largas): una por vez, reiniciando entre ambas, o dos
repositorios [C] (`Guides/GitFlow/Git-Flow-Guides/GitHubFlow-Practice-Guide/README.md#L137-L141`).
La guía de GitHub Flow declara sus escenarios **no ejecutados** y sus comandos **no corridos**
(`Guides/GitFlow/Git-Flow-Guides/GitHubFlow-Practice-Guide/Guia-Practica-GitHubFlow.md#L1012-L1020`).

### §5.3 Ejemplos de la guía de Actions

Los diez escenarios de `GHA-00` (§7 de la guía) toman YAML real de otros repositorios del workspace
(laboratorio E2E, librería de impresión térmica, front de Geometría, apps MAUI, bot de moderación);
la guía no inventa YAML y marca como ilustrativo lo que no está implementado
(`Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L24-L26`). Plantillas propias
comentadas para copiar: CI mínima, reutilizable y su invocación, publicación por tag y job resumen
(`Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L2501-L2510`). Las rutas del catálogo
de evidencia no existen dentro de este repositorio: un lector de Lab-Documentos no puede comprobar
las marcas **[E]** (sin verificar desde aquí).

## §6 El material importado (DevOps-Guide) y su choque con el modelo adoptado

### §6.1 Origen

- `marco-teorico.md` y `plan-mejoras-devops_v1.0.md` se declaran de la sección `/devs/devops/`, con
  caso de estudio en la librería Motor DSL; sólo el plan nombra el repositorio de origen
  (`Ejemplo_IA_SDD_Template`) (`Guides/Despliegue/DevOps-Guide/marco-teorico.md#L12-L18`,
  `Guides/Despliegue/DevOps-Guide/marco-teorico.md#L50-L52`,
  `Guides/Despliegue/DevOps-Guide/plan-mejoras-devops_v1.0.md#L14-L14`).
- Remiten a rutas de ese repositorio (`/docs/09_devops/…`, 49 menciones en el marco teórico y 6 en
  el plan, contadas con `grep -c`), que no existen en Lab-Documentos.

### §6.2 Tabla de choques

| Tema | Modelo adoptado (GF-GUIA) | DevOps-Guide | Gravedad |
|---|---|---|---|
| Ramas permanentes | Sólo `main`; **no existe** `homologacion` | `main` + `homologacion`, ramas `42-homologacion-JPC` (`Guides/Despliegue/DevOps-Guide/guia-flujo-trabajo-versionado.md#L22-L45`) | Choque directo |
| Dónde se corrige | En `main`, luego cherry-pick a la release | Ramas `maintenance/vX.Y.x`; el fix se porta a la actual «si es relevante» (`Guides/Despliegue/DevOps-Guide/guia-flujo-trabajo-versionado.md#L291-L301`) | Invierte la regla 4 |
| Formato de versión | SemVer de 3 partes + `-rcN` | `MAJOR.MINOR.PATCH.BUILD` con BUILD global que nunca se resetea (`Guides/Despliegue/DevOps-Guide/guia-flujo-trabajo-versionado.md#L127-L144`) | Incompatible con la precedencia SemVer |
| Promoción | Un artefacto que se mueve entre ambientes | `homologacion → main` por PR y tag tras el merge (`Guides/Despliegue/DevOps-Guide/guia-flujo-trabajo-versionado.md#L46-L50`); el BUILD sube «cada vez que se mergea a `main` y se deploya» (`Guides/Despliegue/DevOps-Guide/guia-flujo-trabajo-versionado.md#L138-L143`) | Construye de nuevo tras el merge a `main` (inferencia: choca con la regla 6) |
| Modelo de referencia | Tronco + release | GitHub Flow estricto (D3) para una librería (`Guides/Despliegue/DevOps-Guide/marco-teorico.md#L1428-L1441`) | Otro contexto, no contradicción |
| Commits | Conventional Commits | Conventional Commits (`Guides/Despliegue/DevOps-Guide/guia-flujo-trabajo-versionado.md#L304-L314`) | Coinciden |

El propio `marco-teorico.md` registra el choque interno: `guia-flujo-trabajo-versionado.md` es
«incompatible con la decisión D3» y su resolución queda como deuda documental
(`Guides/Despliegue/DevOps-Guide/marco-teorico.md#L644-L646`). Dentro de la DevOps-Guide hay
además otra tensión: `publish-nuget.md` sube la versión a mano en `<Version>` del `.csproj`
(`Guides/Despliegue/DevOps-Guide/publish-nuget.md#L47-L52`) y publica también en nuget.org
(`Guides/Despliegue/DevOps-Guide/publish-nuget.md#L74-L102`), mientras el marco y el plan adoptan
versionado automático con MinVer (D5) y GitHub Packages como único feed (D1)
(`Guides/Despliegue/DevOps-Guide/marco-teorico.md#L1400-L1413`,
`Guides/Despliegue/DevOps-Guide/plan-mejoras-devops_v1.0.md#L63-L71`). GHA-00 también sostiene que «la
versión no vive en el `.csproj`» (`Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L1639-L1643`).

**Regla de uso**: entre las guías de ramas de este repositorio manda GF-GUIA (no rige los PR del repo mismo: ver §2.3); la DevOps-Guide sirve como marco teórico
(DORA, SLSA, SBOM, SemVer/CalVer, GitOps) y como caso de una librería NuGet, no como norma.

### §6.3 Qué sí aporta la DevOps-Guide

| Tema | Dónde |
|---|---|
| Cinco estrategias (GitHub Flow, GitFlow, TBD, Release Flow, OneFlow) y árbol de decisión | `Guides/Despliegue/DevOps-Guide/marco-teorico.md#L546-L643` |
| DORA: cuatro métricas, 24 capacidades, anti-patrones de medición | `Guides/Despliegue/DevOps-Guide/marco-teorico.md#L184-L246` |
| SemVer, CalVer, ZeroVer, Keep a Changelog, yanking | `Guides/Despliegue/DevOps-Guide/marco-teorico.md#L247-L424` |
| Supply chain: SLSA, SBOM, NIST SSDF, OWASP SCVS, Scorecards, Sigstore, EU CRA | `Guides/Despliegue/DevOps-Guide/marco-teorico.md#L765-L1088` |
| GitOps y por qué no aplica a una librería | `Guides/Despliegue/DevOps-Guide/marco-teorico.md#L1159-L1207` |
| Seis contextos de industria comparados | `Guides/Despliegue/DevOps-Guide/marco-teorico.md#L1208-L1395` |
| Diccionario de commits para .NET (scopes, ejemplos) | `Guides/Despliegue/DevOps-Guide/guia-flujo-trabajo-versionado.md#L372-L631` |
| Publicar en GitHub Packages con PAT (el campo de contraseña lleva el token) | `Guides/Despliegue/DevOps-Guide/publish-nuget.md#L13-L45` |
| Patrón «plan-then-confirm» con subagentes | `Guides/Despliegue/DevOps-Guide/plan-mejoras-devops_v1.0.md#L95-L129` |

## §7 Relaciones con otros índices

| Tema | Índice |
|---|---|
| Frontmatter, marcas [F]/[C]/[E], `doc_id`, colisión de códigos E-/C-/A- entre guías | ver 14 |
| `Documentacion-Informe-Despliegue/` (informe de solución, topología, entornos) | ver 02 |
| Copias de GF-GUIA, guías prácticas, GHA-00 y workflows en `Guides/Testing/Lab-E2E.WebBlazor-Guides/`; `Lab-E2E.WebBlazor` y su `e2e.yml` | ver 07 |
| Workflows propios del repo (`docs-guard`, `docs-enlaces-semanal`, `mini-demo-movilidad`) | ver 12 |
| Workflows de Framework Concept (`framework-concept-demo`, `framework-concept-ios`) | ver 13 |
| Plantilla de PR del repo (`.github/pull_request_template.md`) | ver 00 |
| SDD, agentes especialistas (incluye `AG-09-ingeniero-devops.md`), metodología del plan de mejoras | ver 10 |
| Entorno de desarrollo, contenedores y herramientas locales | ver 06 |
| Seguridad (segregación de funciones, secretos, supply chain desde lo ágil) | ver 11 |
| Visión general del repositorio y rutas de lectura | ver 00 |

## §8 Hallazgos del dominio

### §8.1 Enlaces relativos rotos: 39 en 7 archivos (comprobado)

Método: script que extrae cada `](ruta)` no externo ni ancla de los 11 `.md` del dominio y comprueba
con `os.path.exists` la ruta resuelta contra la copia de ed622b1 (no valida anclas).

| Archivo | Rotos | Causa |
|---|---:|---|
| `Guides/GitFlow/Git-Flow-Guides/GitFlow-Practice-Guide/Guia-Practica-GitFlow.md` | 12 | Apunta a `../Estandares-Modelo-Ramas-Guide/…`, que ahora está dos niveles arriba; además a un `README.md` que no existe |
| `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md` | 11 | Apunta a `../GitFlow-Practice-Guide/…` (ahora bajo `Git-Flow-Guides/`) |
| `Guides/GitFlow/Git-Flow-Guides/GitHubFlow-Practice-Guide/Guia-Practica-GitHubFlow.md` | 7 | Ídem al estándar |
| `Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md` | 4 | Supone el estándar como carpeta hermana, pero quedó en `Guides/GitFlow/` |
| `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Anexos/workflows/README.md` | 2 | `../../../GitFlow-Practice-Guide/…` |
| `Guides/GitFlow/Git-Flow-Guides/GitHubFlow-Practice-Guide/README.md` | 2 | Ídem al estándar |
| `Guides/GitFlow/Git-Flow-Guides/GitFlow-Practice-Guide/README.md` | 1 | Ídem al estándar |

Ejemplo: `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L986-L986`. El
CHANGELOG del 2026-09-21 describe la mudanza a `Git-Flow-Guides/` como «mudanza pura» en la que
«ningún documento del repositorio citaba las rutas viejas» (`CHANGELOG.md#L515-L515`); es falso: en el
commit anterior a esa mudanza (`b8a6d93`) GF-GUIA ya tenía 11 enlaces a `../GitFlow-Practice-Guide/`
(`git show` de sólo lectura), y la reorganización `82b2fe1` agregó el desfase de la guía de Actions. Otros enlaces apuntan a un `Estandares-Modelo-Ramas-Guide/README.md`
que no existe (`Guides/GitFlow/Git-Flow-Guides/GitFlow-Practice-Guide/Guia-Practica-GitFlow.md#L1176-L1178`).

### §8.2 Copias paralelas en `Guides/Testing/Lab-E2E.WebBlazor-Guides/`

Los cuatro documentos, el README del anexo y los tres YAML (idénticos byte a byte, `cmp`) tienen copia
allí, con los **mismos cinco `doc_id`** (`GF-GUIA`, `GF-09-ESCENARIOS`, `GHF-GUIA`, `GHA-00`,
`GF-AX-WF`). Las copias agregan un blockquote «De qué va / Para quién / Qué deja», aplanan enlaces y
cambian algunos nombres del laboratorio: la ruta sensible de `CODEOWNERS` es `src/**/Persistencia/**`
en el original y `src/**/Persistence/**` en la copia
(`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1439-L1439`); cuál coincide
con la aplicación real no se puede comprobar desde este repositorio (sin verificar). Las copias
también tienen enlaces rotos propios: 19, con el método de §8.1. Tabla de diferencias: ver 07.

### §8.3 Nombres que contradicen el contenido

- La carpeta `Guides/GitFlow/`, el `Guides/README.md` («Control de versiones») y la «Guía práctica
  de GitFlow» presentan como GitFlow lo que el estándar dice que **no** es GitFlow: «Presentar el
  modelo adoptado como "GitFlow" habría sido cómodo y falso»
  (`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L637-L641`). La
  práctica ejercita tronco + release (rama desde `main`, cherry-pick a la release).
- El README de la práctica habla de «los ocho documentos anteriores», que ya están consolidados en
  GF-GUIA (`Guides/GitFlow/Git-Flow-Guides/GitFlow-Practice-Guide/README.md#L16-L16`).

### §8.4 Códigos que colisionan entre GF-GUIA y GHA-00

| Código | GF-GUIA | GHA-00 |
|---|---|---|
| E-08 | Rechazo de un cambio | Corte de versión y release |
| E-04 | Estabilización de la candidata | Publicación de un paquete NuGet |
| C-1 | Sin release abierta | Runner alojado por GitHub |
| C-2 | Con release abierta | Runner autoalojado |
| Actor de plataforma | A-OPS | A-DEVOPS |

Fuentes: `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L129-L138`,
`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L150-L155`,
`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L170-L178`,
`Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L360-L371`,
`Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L379-L387` y
`Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L395-L401`. También chocan los ID de
fuente: `DORA-1` es *Trunk-based development* en GF-GUIA y *Continuous integration* en GHA-00
(`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1968-L1968`,
`Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L2878-L2878`), aunque GHA-00 creó el
prefijo `GHDOC-` justamente para no chocar con `GHA-1`. Citar siempre con el
`doc_id` de la guía.

### §8.5 Vigencia y otros

- Fuentes externas de GF-GUIA comprobadas accesibles el 2026-08-23; varias marcadas «citada por el
  insumo» (`Flujo-De-Trabajo-Ramas.md`, documento del equipo que no está en este repo) y no
  reabiertas (`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1962-L1989`).
- La tabla de disparadores de GF-GUIA incluye `schedule` y `workflow_dispatch`, que `ci.yml` no
  declara; la corrida nocturna vive en `e2e.yml` según `GHA-00` (sin verificar en este repo).
- Los anexos y las prácticas nombran un runner autoalojado concreto y rutas del workspace
  (`../Lab-GitFlow.Documentacion/…`) que no son parte de Lab-Documentos.
- `guia-flujo-trabajo-versionado.md` es incoherente consigo misma en un ejemplo: el cliente legacy
  está en `v1.0.1.3`, versión que no figura en su tabla de progresión
  (`Guides/Despliegue/DevOps-Guide/guia-flujo-trabajo-versionado.md#L146-L158`,
  `Guides/Despliegue/DevOps-Guide/guia-flujo-trabajo-versionado.md#L208-L208`).

### §8.6 Contradicciones internas que un agente podría citar sin ver

| Tema | Una fuente dice | La otra dice |
|---|---|---|
| Contenedor de pruebas | GF-GUIA §8.4: las pruebas corren «dentro del contenedor oficial de Playwright» [F: PW-1] (`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1521-L1533`) | El anexo y GHA-00: sin `container:`, el runner no tiene Docker; comprobado en la corrida del 2026-08-25 (`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Anexos/workflows/README.md#L95-L97`, `Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L2283-L2286`). Manda lo verificado |
| Umbral para migrar a GitFlow | §4.4 y §5.6: «si algún día hay que soportar **dos** versiones» (`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L636-L638`, `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L803-L805`) | §1.2 y §5.4: **tres o más**; «dos versiones soportadas siguen dentro de C-2» (`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L157-L161`) |
| `ci.yml` de la aplicación sembrada | La práctica: se dispara sobre `main` y `develop` (`Guides/GitFlow/Git-Flow-Guides/GitFlow-Practice-Guide/Guia-Practica-GitFlow.md#L232-L236`) | El anexo: «solo se dispara sobre `main`» (`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Anexos/workflows/README.md#L26-L27`). No verificable desde este repositorio |
| Verificación de los anexos | GHA-00 Anexo B: los tres workflows del equipo están «ya verificados en Actions» (`Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L2503-L2508`) | El anexo: sólo `ci.yml` corrió; `release.yml` y la auditoría, sin verificar en Actions (§5.1) |
| Fuentes de GHA-00 | «las veinte entradas `GHDOC-*`» (`Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L2836-L2840`) | La tabla lista 22 (`GHDOC-1` a `GHDOC-23`, sin `GHDOC-20`); además llama «`Anexos/Fuentes.md`» al Anexo E de GF-GUIA (`Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L2843-L2845`) |
| Umbrales DORA del marco | *Lead Time*: Elite «<1 hora», High «1 día - 1 semana» (`Guides/Despliegue/DevOps-Guide/marco-teorico.md#L190-L193`) | El tramo de 1 hora a 1 día queda sin categoría; los umbrales no se contrastaron con DORA (sin verificar) |

Además, los tres YAML del anexo anclan las acciones oficiales por etiqueta mayor (`actions/checkout@v7`,
`actions/github-script@v9`), no por SHA (`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Anexos/workflows/ci.yml#L44-L44`,
`Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Anexos/workflows/release.yml#L58-L58`); GHA-00 lo registra
como deuda conocida (`Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L741-L751`). Que esas
versiones mayores existan no se comprobó (sin verificar).

## §9 Para la pregunta X, leé la fuente Y

| Pregunta | Fuente |
|---|---|
| ¿Qué tipos de rama existen y cuánto viven? | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L855-L876` |
| ¿Cómo nombro una rama? | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L945-L971` |
| ¿Cuándo es emergencia y qué se suspende? | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L973-L1015` |
| ¿Qué guardarraíles y antipatrones hay? | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1036-L1083` |
| ¿Cómo se revierte un pase a producción? | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1211-L1229` |
| ¿Qué entra a una release ya cortada? | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1246-L1271` |
| ¿Qué prueba QA en cada ambiente? | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1306-L1341` |
| ¿Quién autoriza y cómo se cierra una versión? | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1357-L1373` |
| ¿Cómo protejo los tags? | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1553-L1569` |
| Plantillas de issue, PR, commit y registro de release | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1712-L1803` |
| Listas de verificación por actor | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1804-L1882` |
| ¿Qué fuentes respaldan cada [F] y con qué fuerza? | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#L1956-L2029` |
| ¿Cómo hago un cherry-pick a la release en la práctica? | `Guides/GitFlow/Git-Flow-Guides/GitFlow-Practice-Guide/Guia-Practica-GitFlow.md#L467-L605` |
| ¿Cómo hago un hotfix con retorno? | `Guides/GitFlow/Git-Flow-Guides/GitFlow-Practice-Guide/Guia-Practica-GitFlow.md#L848-L982` |
| ¿Cómo trabajo un cambio grande sin rama larga? | `Guides/GitFlow/Git-Flow-Guides/GitHubFlow-Practice-Guide/Guia-Practica-GitHubFlow.md#L646-L744` |
| ¿Cómo revierto en GitHub Flow? | `Guides/GitFlow/Git-Flow-Guides/GitHubFlow-Practice-Guide/Guia-Practica-GitHubFlow.md#L745-L836` |
| ¿Cómo funciona la auditoría de convergencia? | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Anexos/workflows/auditoria-convergencia.yml#L1-L22` |
| ¿Por qué los workflows corren sin `container:`? | `Guides/GitFlow/Estandares-Modelo-Ramas-Guide/Anexos/workflows/README.md#L52-L60` |
| Disparadores `on:` de Actions | `Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L483-L594` |
| Permisos del token y concurrencia | `Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L595-L643` |
| Artefactos, caché y paso de valores entre pasos | `Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L817-L996` |
| Workflows reutilizables y matrices | `Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L1127-L1328` |
| Publicar un NuGet desde Actions | `Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L1562-L1647` |
| Corte de versión y release por tag | `Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L1953-L2045` |
| SCA y SBOM | `Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L2152-L2227` |
| Costo de los runners | `Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L2288-L2327` |
| Diagnóstico de una corrida que falla | `Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L2404-L2437` |
| Revisión de seguridad de un workflow | `Guides/Despliegue/GitHub-Action-Guide/GitHub-Action-Guide.md#L2754-L2765` |

## Fuentes

`Guides/GitFlow/**`, `Guides/Despliegue/DevOps-Guide/**`, `Guides/Despliegue/GitHub-Action-Guide/**`

Otras fuentes consultadas:

- `Guides/README.md` (categorías «Despliegue» y «Control de versiones»).
- `CHANGELOG.md` (entrada del 2026-09-21 sobre la reubicación de las guías prácticas).
- `Guides/Testing/Lab-E2E.WebBlazor-Guides/` (sólo para comparar las copias con `diff` y `cmp`).
- `.github/workflows/` (sólo nombres, para remitir).
- Historia git de sólo lectura de `Guides/Despliegue/DevOps-Guide/` (`f94a981`, `82b2fe1`) y del estándar antes de la mudanza de las prácticas (`b8a6d93`).
