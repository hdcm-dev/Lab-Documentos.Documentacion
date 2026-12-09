---
title: Integración continua de Lab-Documentos.Documentacion
fecha: 2026-10-27
origen: expediente 0002 (DocAsCode), unidad E1-U0b
---

# Integración continua de Lab-Documentos.Documentacion

## Índice

1. [Definiciones](#definiciones)
2. [Qué corre en cada PR](#qué-corre-en-cada-pr)
3. [Seguridad](#seguridad)
4. [Cómo reproducirlo en local](#cómo-reproducirlo-en-local)
5. [Cambiar la versión de docs-guard](#cambiar-la-versión-de-docs-guard)

## Definiciones

- **Verificar**: el workflow [`workflows/verificar.yml`](workflows/verificar.yml) de este repositorio.
- **docs-guard**: workflow reutilizable (`workflow_call`) de `hdcm-dev/Lab-Documentos`; corre los grupos PR-1 a PR-7
  (enlaces, esquema, anti-inyección, estructura y mermaid, trazas, contrato, fijadas) y su autoprueba sobre una
  carpeta de Markdown.
- **Runner de GitHub**: `ubuntu-latest`. El repositorio es público y no corre en máquinas propias.
- **Fijado por SHA**: la referencia a otro workflow o action se hace por commit completo, no por rama ni etiqueta.

## Qué corre en cada PR

Disparadores: `pull_request`, `push` a `main` (la corrida sobre el commit de merge queda en `main`) y
`workflow_dispatch`.

| Job | Qué verifica | Dónde corre |
| --- | --- | --- |
| `verificar` | Lo que el PR (o el merge, en `push`) agrega: sin claves privadas ni binarios pesados | Runner de GitHub |
| `docs-guard (.github)` | PR-1 a PR-7 y autoprueba sobre esta carpeta | Runner de GitHub (lo declara el workflow llamado) |

```mermaid
flowchart LR
  PR[pull_request o push a main] --> V[verificar]
  PR --> G[docs-guard de Lab-Documentos @SHA, una corrida por ruta]
  G --> H[herramientas] --> P[PR-1 a PR-7] --> A[autoprueba] --> X[agregador]
```

El workflow llamado declara su propio `runs-on`; el registro del job muestra el nombre del runner que lo tomó.

## Seguridad

- `permissions: contents: read` en todo el workflow; ningún secreto.
- Sin `pull_request_target`.
- Un PR desde un fork no corre: guarda
  `if: github.event.pull_request.head.repo.full_name == github.repository`.
- El workflow llamado y las actions se fijan por SHA.

## Cómo reproducirlo en local

Ejemplo, con un clon de Lab-Documentos en el commit fijado:

```bash
git -C ../Lab-Documentos checkout bf866697b0688708eb28cdde2ffdb0a968e7a953
bash ../Lab-Documentos/scripts/ci-local.sh todo .github
```

La carpeta del expediente 0002 no está en la matriz (acta `257`, D06, opción b): sus trazas se miden en local con el
mismo comando sobre esa ruta y se informan en los folios, sin bloquear.

## Cambiar la versión de docs-guard

`verificar.yml` fija dos SHA de Lab-Documentos: el del workflow (`uses:`) y el de sus scripts (`herramientas-ref`).
Pueden ser distintos, pero los pasos de `docs-guard.yml` tienen que ser los mismos en los dos commits. Se comprueba
con `git diff <herramientas-ref> <uses> -- .github/workflows/docs-guard.yml`, que sólo puede mostrar `runs-on` y
comentarios. Subir `herramientas-ref` suma los controles nuevos de los scripts y va en un cambio aparte, con su propia
CI.
