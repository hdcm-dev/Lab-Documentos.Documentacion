# Changelog

Cambios de la documentación de este repositorio. El formato sigue
[Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/).

Las entradas se agrupan por fecha y no por número de versión: lo que se publica acá es un cuerpo
documental que se lee entero, no un artefacto que alguien instala en una versión determinada. El
versionado semántico que la guía enseña aplica al software que ese procedimiento libera, no a la
guía misma.

## [No publicado] - 2026-12-28

### Añadido

- **`Mis-Devoluciones/00002-Informe-Ejemplo-Consulta-Conversacional-Telepase/`** — inventario de las seis capturas del chat
  de la aplicación móvil de Mercado Pago en el que el PO adhiere su TelePASE, con las imágenes (`Images/Imagen-1.jpg` a
  `Imagen-6.jpg`). Lo armó Mi-Claudia a pedido del PO, el 20/12/2026, para la mesa M1 del alta por chat de PushDispatch.
  Los datos de las capturas los cambió el PO antes de compartirlas: «son datos que ofusque cambiandolos, asíque aclara que
  no hay problema con los datos de esas capturas» (20/12/2026). Las imágenes no traen metadatos EXIF.
- **`Mis-Devoluciones/00003-Informe-Estado-IA-Layer/`** — informe 00003 de la sesión Crear IA Layer Guide (fase 2165,
  21/12/2026): qué está integrado de la capa de IA en PushDispatch y en Geometría, qué falta para producción, el paquete
  de revisión, el modelo de cuentas como plantilla, la estimación y las decisiones D1 a D7 para el PO.
- **`PROMPTs/Guides/19-Analisis-Arquitectura-Dot-NET-General/`** — el prompt del PO que originó el análisis
  `Guides/Dot-NET-Arquitectura-Guide/Analisis-Arquitectura-Dot-NET-General-Servicios/` de `Lab-Documentos` (PR #90 en
  adelante). Va tal como lo escribió el PO, nombre del archivo incluido.

### Cambiado

- **`PROMPTs/Guides/01-Crear-Guia-Estudio-Modelo-Ramas/Guia-Estudio.md`** — una palabra corregida por el PO:
  «Devlopers» pasa a «Developers».

### Delegación del merge (Conformacion-Pull-Request-Automatico, devoluciones 00002 y 00003 y prompt 19)

- **Fecha:** 2026-12-28. **Responsable:** el PO, por su orden literal en la consola («hacem el PR automatico de este
  repositorio `/LAB/Lab-Documentos/Lab-Documentos.Documentacion`») y su regla general de conformar los PR con
  `Knowledge-Conformacion-Pull-Request-Automatico.md`.
- **Alcance:** este PR. **Guarda:** G1–G4; techo 60 minutos; intervalo 30 segundos. **Método:** commit de merge atado
  al SHA, sin `squash`. **Excepción:** un cuestionamiento particular del PO la vuelve manual.
- **Barrido de lo público:** lo que agrega este PR no trae direcciones IP, rutas de una máquina, usuarios, correos ni
  secretos. La única coincidencia, el nombre de un runner en `Guia-Estudio.md`, ya estaba en `main` y este PR no la toca.

## [No publicado] - 2026-12-10

### Cambiado

- **`ia-db/` — regeneración completa 3.0** (`PROMPTs/Indexado/Crear-Indexado.md` → `Iniciar-Indexado.md`; el PO eligió
  regenerar completa frente a actualizar la 2.0) sobre `Lab-Documentos` `main` en `ed622b1` (1783 archivos, 1769 de texto,
  243 740 líneas): README con manifiesto y mapa de dominios, índice maestro `00` y 15 índices temáticos. Seis lectores de
  lote relevaron el código y los ejemplos de los dominios grandes; cada índice temático lo escribió un agente y lo
  contrastó contra la fuente un verificador adversarial (882 afirmaciones, 207 corregidas, 157 huecos agregados); un
  crítico del conjunto dejó 29 hallazgos, todos aplicados. Verificación mecánica final: 2722 citas `ruta#Lx-Ly`
  completas, 0 rotas, 336 remisiones sin rotas, 0 secretos, cobertura de «Fuentes» del 100 %.
- **Dominios:** índice nuevo `15_Media-File-Tus-Service` (guía y demo de subas reanudables con tus, PR #81 de
  `Lab-Documentos`); `10_IA-Modelos-SDD-Agentes` suma `Guides/IA/Claude-Guide/` (PR #78); `09` y `12` reflejan la mudanza de
  los conocimientos a la base de conocimientos (PR #80); `13` y `12` los cambios de runner de los workflows (PR #79 y #82).
  La numeración 00–14 se conserva.
- **Hallazgos de la fuente consignados sin reproducir datos** (para el PO, ver `ia-db/indexes/00_MASTER-INDEX.md` §7):
  enlaces relativos rotos por guía, material sin entrada en el `CHANGELOG` de `Lab-Documentos` y datos de publicación en
  el repositorio público (identificador personal, nombre de host, rutas del espacio de trabajo, número de serie, repos
  privados nombrados). Las herramientas de indexado no levantan nombres con caracteres no ASCII (`Actividad-3-Diseñar-…`).

### Delegación del merge (Conformacion-Pull-Request-Automatico, regeneración 3.0 de la ia-db)

- **Fecha:** 2026-12-10. **Responsable:** el responsable del producto (PO), por la orden literal del prompt
  `PROMPTs/Indexado/Crear-Indexado.md` («Al finalizar actualizar, changelog, stage, commits y push siguiendo este
  conocimiento […] `Knowledge-Conformacion-Pull-Request-Automatico.md`») y su regla general asentada el 2026-11-01 en el
  CHANGELOG de `hdcm-dev/Lab-Documentos`.
- **Alcance:** este PR. **Guarda:** G1–G4; techo 120 minutos; intervalo 30 segundos. **Método:** commit de merge atado
  al SHA, sin `squash`. **Excepción:** un cuestionamiento particular del PO la vuelve manual.

## [No publicado] - 2026-11-18

### Añadido

- **`PROMPTs/` — prompts e INPUTs del PO que estaban sin commitear**, por su orden del 2026-11-18 («comitealos»,
  «sumalos a tu pr»): `Guides/17-IA-Estudio/`, `DEVs/Features/Ciclo-De-Mejoras/INPUTs/001-Respuesta-Informe.md`,
  `Concepts/01-Framework-Concept/02` a `05-*.md` y `Guides/14-…/02-Ajuste-Coherencia-Reedicion-Documentacion.md`.
- **`PROMPTs/DEVs/Features/Ciclo-De-Mejoras/INPUTs/001-Respuesta-Informe/Historial-Chat.png` — captura del INPUT del
  PO, original y sin redactar**, por su decisión del 2026-11-18 («incluila en el commit, no tiene nada secreto ni
  privado, versionala»). Es la imagen que cita `001-Respuesta-Informe.md:19` por su ruta desde la raíz del espacio de
  trabajo, que ahora resuelve. sha256 `ba8ab8a3fbe526e5011b5e6dff756d8d24b49430f081ad6c7441532ddff4c2e4`.

### Cambiado

- **`PROMPTs/` — numeración de los prompts del PO**: `Concepts/01-Framework-Concept/Crear-Framework-Concept.md` pasa a
  `01-Crear-Framework-Concept.md`, con un único cambio de texto (la etiqueta de runner ofuscada, ver Seguridad), y
  `Guides/14-…/Crear-Analizar-…-Guide.md` pasa a `01-Crear-Analizar-…-Guide.md` sin cambios de texto.
  `Indexado/{Crear,Actualizar}-Indexado.md`: rutas completas e invocación del PO.

### Seguridad

- **Ofuscación del proveedor de referencia en todo el repo** (aprobación del PO del 2026-11-18, «si, aprobado»): las dos menciones
  que ya estaban en `main` (`Ciclo-De-Mejoras/INPUTs/001-Respuesta-Informe.md:19` y la URL con parámetros de rastreo de
  `Guides/14-…/01-Crear-Analizar-…-Guide.md:13`, que queda como «la documentación de `<servicio-privado>`») y, con la
  misma regla, las demás de LDD: 106 archivos, 212 líneas, entre bitácoras, actuaciones y evidencia de los
  expedientes 0002 y 0003. Anclas `ref-<proveedor>-*` → `ref-servicio-privado-*`. La evidencia se redactó, no se regeneró.

- **Ofuscación de lo que entra** con los marcadores de los repos públicos: equipos (`<equipo-2>`, `<equipo-mac>`),
  etiqueta de runner de ejemplo (`{etiqueta-runner}`), repositorio privado (`<repo>`), app (`<app>`) y servicio privado
  (`<servicio-privado>`). La captura `Ciclo-De-Mejoras/INPUTs/001-Respuesta-Informe/Historial-Chat.png` no entró en ese PR
  (se la tomó por datos de una cuenta privada); el PO decidió después versionarla tal cual (ver Añadido).

### Delegación del merge (Conformacion-Pull-Request-Automatico 2.1, prompts e INPUTs sin commitear)

- **Fecha:** 2026-11-18. **Responsable:** el responsable del producto (PO), por sus órdenes literales del día sobre los
  archivos sin commitear («comitealos») y sobre los prompts renombrados («sumalos a tu pr»), y por su regla general
  asentada en el CHANGELOG de `hdcm-dev/Lab-Documentos` el 2026-11-01 («siempre para conformar los pr sigue
  `Knowledge-Conformacion-Pull-Request-Automatico.md`»).
- **Alcance:** este PR. **Guarda:** G1–G4; techo 120 minutos; intervalo 30 segundos. **Método:** commit de merge atado
  al SHA, sin `squash`. **Excepción:** un cuestionamiento particular del PO la vuelve manual.

### Delegación del merge (Conformacion-Pull-Request-Automatico 2.1, ofuscación del proveedor de referencia)

- **Fecha:** 2026-11-18. **Responsable:** el responsable del producto (PO), por su aprobación literal del día sobre la
  propuesta de ofuscar el proveedor («si, aprobado») y por su regla general asentada en el CHANGELOG de
  `hdcm-dev/Lab-Documentos` el 2026-11-01 («siempre para conformar los pr sigue
  `Knowledge-Conformacion-Pull-Request-Automatico.md`»).
- **Alcance:** este PR. **Guarda:** G1–G4; techo 120 minutos; intervalo 30 segundos. **Método:** commit de merge atado
  al SHA, sin `squash`. **Excepción:** un cuestionamiento particular del PO la vuelve manual.

### Delegación del merge (Conformacion-Pull-Request-Automatico 2.1, captura del INPUT 001-Respuesta-Informe)

- **Fecha:** 2026-11-18. **Responsable:** el responsable del producto (PO), por su orden literal del día sobre la
  captura («incluila en el commit, no tiene nada secreto ni privado, versionala») y por su regla general asentada en
  el CHANGELOG de `hdcm-dev/Lab-Documentos` el 2026-11-01 («siempre para conformar los pr sigue
  `Knowledge-Conformacion-Pull-Request-Automatico.md`»).
- **Alcance:** este PR. **Guarda:** G1–G4; techo 120 minutos; intervalo 30 segundos. **Método:** commit de merge atado
  al SHA, sin `squash`. **Excepción:** un cuestionamiento particular del PO la vuelve manual.

## [No publicado] - 2026-11-16

### Cambiado

- **`ia-db/` — regeneración completa 2.0** (`PROMPTs/Indexado/Crear-Indexado.md` → `Iniciar-Indexado.md`) sobre `Lab-Documentos` `main` en `34929f2`: 15 índices temáticos y README con manifiesto nuevos, cada índice contrastado por un verificador adversarial contra la fuente. Renumeración: el viejo 09 se parte en `09_IA-Layer-DotNet`, `10_IA-Modelos-SDD-Agentes` y `11_Agiles-UX-y-Seguridad`; `11`→`12_Sistema-Documentador-SDEI`, `12`→`13_Framework-Concept`, `10`→`14_Convenciones-y-Glosario`.

### Delegación del merge (Conformacion-Pull-Request-Automatico 2.0, regeneración de la ia-db)

- **Fecha:** 2026-11-16. **Responsable:** el responsable del producto (PO), por la orden literal del prompt `PROMPTs/Indexado/Crear-Indexado.md` («actualizar, changelog, stage, commits y push siguiendo […] `Knowledge-Conformacion-Pull-Request-Automatico.md`») y su regla general asentada el 2026-11-01 en el CHANGELOG de `hdcm-dev/Lab-Documentos`.
- **Alcance:** este PR. **Guarda:** G1–G4; techo 120 minutos; intervalo 30 segundos. **Método:** commit de merge atado al SHA, sin `squash`. **Excepción:** un cuestionamiento particular del PO la vuelve manual.

## [No publicado] - 2026-11-10

### Añadido

- **Guía 18, folios 022–023 y bitácora 05** — cierre de las deudas PD-01 (tramo final del lab 6.B servido contra el banco, constancia `verif-06b`) y PD-02 (revisión del modelo de *embeddings* fijada, constancia `verif-09b`); el banco de ensayo se mudó de host (transparente para la guía: el texto la nombra `localhost`/`$OLLAMA_HOST`) y ahora ofrece modelo dedicado de *embeddings*, con lo que la fila 3 del lote quedó resuelta por el entorno. Los cambios de contenido van en el PR hermano de `hdcm-dev/Lab-Documentos`. La delegación del merge del 2026-11-07 cubre este PR.

## [No publicado] - 2026-11-07

### Añadido

- **Expediente 0003 de DocsAsCode (`PROMPTs/DEVs/Enchacement/01-Replanteo-Y-Analisis/OUTPUTs/Expedientes/0003-Reedicion-DocsAsCode-Y-Especificacion/`)** — folio 400 (resolución 99 de la mesa de cierre del libro: partir por Parte dentro del PR 8, etiqueta `sdei-v2.0.0-borrador`, fusión por el ciclo automático) y folio 401 (cierre con los diferidos); bitácora `PROMPTs/Guides/14-Sistema-De-Documentador-Tecnico/OUTPUTs/DocsAsCode-Bitacoras/Reedicion-02/05-Rondas-Editoriales.md` (partición, mediciones por archivo, etiqueta).
- **`ia-db/` — reindexado incremental tras el merge del libro partido (`Lab-Documentos` `0d8c1d6`):** índice 11 (inventario de la raíz y las nueve piezas del libro; apunte `DOC-SDT-0001` archivado en la etiqueta `sdei-v2.0.0-borrador`), y las menciones del apunte en los índices 01 y 10.

- **`PROMPTs/Guides/18-IA-Model/`** — prompt del PO (`01-Crear-Study.Guide.md`) y sus salidas: bitácoras 01–04 y el expediente 0001 (Guia-De-Estudio-IA-Model) de la mesa de expertos que elaboró la guía de estudio sobre modelos de IA (21 folios: contrato, ronda de estructura, elaboración con verificación contra banco Ollama, ronda 2 con 54 hallazgos procedentes parchados, resolución final con cierre «por decisión» y lote al PO). La guía resultante (15 piezas) vive en `hdcm-dev/Lab-Documentos` (`Guides/IA/IA-Model/`). Evidencia cruda en `evidencia/local/`, no versionada; rutas del equipo con marcadores (S2).
- **`ia-db/` — alta incremental de la guía 18:** sección nueva en `indexes/09_IA-Agiles-UX-y-Otros.md` (inventario de las 15 piezas, primera familia de `Guides/IA/` con frontmatter propio) y fila de `IA/` + subsección §7.2 en `indexes/00_MASTER-INDEX.md`; fuera de la base declarada hasta la regeneración completa.

### Delegación del merge (Conformacion-Pull-Request-Automatico 2.0, expediente 0003 de DocsAsCode)

- **Fecha:** 2026-11-07. **Responsable:** el responsable del producto (PO), por su orden literal del día («si fusionás todos los PR seguí el conocimiento Knowledge-Conformacion-Pull-Request-Automatico.md; que la mesa decida el mejor camino y lo ejecute») y por su regla general asentada en el CHANGELOG de `hdcm-dev/Lab-Documentos` el 2026-11-01. **Asiento del caso:** folio 400 del expediente 0003.
- **Alcance:** los PR del expediente 0003 en `hdcm-dev/Lab-Documentos.Documentacion`, incluido este PR, que asienta la fila.
- **Guarda:** G1–G4; techo de espera 120 minutos; intervalo de relectura 30 segundos; estado `clean` y controles de la cabeza en éxito (al menos uno).
- **Método:** commit de merge atado al SHA de la cabeza, nunca `squash` (la rama lleva un expediente); la rama remota se borra tras leer que el merge dio. El merge se anuncia a las otras sesiones que comparten el repositorio.
- **Excepción:** un cuestionamiento particular del PO sobre la unidad la vuelve manual; lo irreversible con consecuencia externa sale al PO.

### Delegación del merge (Conformacion-Pull-Request-Automatico 2.0, expediente 0001 de la guía 18)

- **Fecha:** 2026-11-07. **Responsable:** el responsable del producto (PO), por su regla general literal («siempre para conformar los pr sigue `KB-privada/Knowledges/Knowledge-Conformacion-Pull-Request-Automatico.md`»; antes: «vos te encargas de todos los pr»), asentada en el CHANGELOG de `hdcm-dev/Lab-Documentos` el 2026-11-01. **Asiento del caso:** folio 021 §4 del expediente 0001 (`PROMPTs/Guides/18-IA-Model/OUTPUTs/Expedientes/0001-Guia-De-Estudio-IA-Model/`).
- **Alcance:** los PR del expediente 0001 de la guía 18 en `hdcm-dev/Lab-Documentos` y `hdcm-dev/Lab-Documentos.Documentacion`, incluido este PR, que asienta la fila.
- **Guarda:** G1–G4; techo de espera 120 minutos; intervalo de relectura 30 segundos; estado `clean` y controles de la cabeza en éxito (al menos uno).
- **Método:** commit de merge atado al SHA de la cabeza, nunca `squash` (la rama lleva un expediente); la rama remota se borra tras leer que el merge dio. El merge se anuncia a las otras sesiones que comparten el repositorio.
- **Excepción:** un cuestionamiento particular del PO sobre la unidad la vuelve manual; lo irreversible con consecuencia externa sale al PO.

## [No publicado] - 2026-10-28

### Añadido

- **`PROMPTs/`** — ediciones del PO en los prompts de las guías 06 y 14 y del indexado (ruta completa de los archivos, invocación con `ultracode`, título del encargo 14), y los `Reanudar.md` del Framework Concept y de la guía 14 escritos tras la caída de i7infra (ruta del home redactada).
- **Framework Concept, folio 048** — la compuerta y el APK de la demo corrieron por primera vez en `hpdev-runner-dev` (run `40847315104`); `i7infra-runner-dev` sigue tomando jobs livianos (corrige la 046). Entrada 33 de la bitácora.
- **Framework Concept, folios 046 y 047** — corrección de la 043 (i7infra perdió la red, no murió; el runner viejo volvió; los volúmenes se borraron por decisión del PO), recuperación de `E03/local/logcat/h-anr-dropbox.txt` desde i7infra y TPR en el moto g42 (`E03/P1-TPR-G42.md` y sus registros): no obtenido por la vía de consola, acotado entre 4,4 y 7,7 s. Entradas 31 y 32 de la bitácora.
- **Framework Concept, folio 045** — redacción F3 (alias `{organización-del-SDD-B}`) y aclaración en el INFORME de E01 de qué parte de `evidencia/local` no se versiona. Entrada 30 de la bitácora.
- **Framework Concept, folio 044** — redacción en el lugar de las fugas del repositorio público (IP y serie del g42 en la constancia 041, rutas del temporal de sesiones del anfitrión, nombre de un emulador privado; 26 archivos) con marcadores; la historia conserva los datos. Entrada 29 de la bitácora.
- **Framework Concept, folio 043** — constancia de la caída de i7infra: el runner pasa a `hpdev-runner-dev` (la compuerta y el APK de la demo todavía no corrieron ahí), se perdieron el volumen `fc-demo-keystore` (el `debug.keystore`, que `guion.sh apk` regenera) y el candado de escenarios, y el PR #14 de Lab-Documentos se cerró sin fusionar, superado por el folio 042 (el enlace que faltaba va en el #29). Entrada 28 de la bitácora.

## [No publicado] - 2026-10-27

### Añadido

- **`ia-db/` v4.1** — reindexado incremental de `Lab-Documentos` hasta `fe10086` (merge de E1-U4f): índices nuevos `11_Sistema-Documentador-SDEI.md` (cuerpo `SDEI`, mini demo, `docs-guard`, `AGENTS.md`, expediente 0002) y `12_Framework-Concept.md`; actualizados 00, 01, 08, 10 y el README (manifiesto con `base_commit`). Parte de la v4.0 del 2026-10-18, que se publica en este mismo cambio. Expediente 0002 (DocAsCode), unidad E1-U5.
- **Framework Concept, folio 042** — constancia de la marca `primer-render` (la falta del cierre era la pantalla apagada del emulador) y nueva medición del TPR en el emulador (`E03-Red-Y-Autenticacion/P1-TPR-EN-EMULADOR.md` y sus registros); el moto g42 sigue sin medir. Entrada 27 de la bitácora.
- **`.github/workflows/verificar.yml`** — job `docs-guard` que llama al workflow reutilizable de `hdcm-dev/Lab-Documentos` fijado por SHA (`f603984`), sobre `.github/`; el job `verificar` pasa al runner propio `[self-hosted, i7infra-dev]` con su action fijada por SHA y guarda contra forks. Documentado en `.github/README.md`. Expediente 0002 (DocAsCode), unidad E1-U0b.

### Delegación del merge (Conformacion-Pull-Request-Automatico 2.0, expediente 0002)

- **Fecha:** 2026-10-27. **Responsable:** el responsable del producto (PO). **Asiento:** folio 130 §2 del expediente 0002 de DocAsCode (respuesta L2).
- **Testimonio del PO (L2, literal):** «esto surgió porque despues de un avance surgia preguntas y confirmaciones tontas … Mi objetivo es que se enriquesca de tal forma el conocimiento analitico que los subagentes con este conocimiento puedan orquestar de forma automatica todo el proceso de desarrollo».
- **Alcance:** los PR del expediente 0002 en `hdcm-dev/Lab-Documentos.Documentacion`, **incluido el primer merge del repositorio** (pedido explícito del PO).
- **Guarda:** G1–G4; techo de espera 120 minutos (runner único y compartido); intervalo de relectura 30 segundos; estado `clean` y controles de la cabeza en éxito (al menos uno).
- **Método:** commit de merge atado al SHA de la cabeza, nunca `squash`; la rama remota se borra tras leer que el merge dio.
- **Excepción:** un cuestionamiento particular del PO sobre la unidad la vuelve manual; lo irreversible con consecuencia externa sale al PO.

## [No publicado] - 2026-10-26

### Añadido

- **`PROMPTs/Concepts/01-Framework-Concept/`** — prompt, insumos y salidas del expediente 0001 (Framework Concept: app MAUI autoactualizable sin tienda): bitácoras, ensayos E01–E03 con su evidencia liviana, y el expediente con sus folios. Redactado según S2: la app privada de referencia figura como «una app híbrida de referencia de la organización», las IP internas como direcciones de documentación (RFC 5737) y las rutas locales como marcadores. La guía y la demo que resultan viven en `hdcm-dev/Lab-Documentos` (`Concepts/Framework-Concept/`).

### Delegación del merge (Conformacion-Pull-Request-Automatico 2.0)

- **Fecha:** 2026-10-25. **Decidió:** el responsable del producto (PO). **Asiento:** folio 007 del expediente 0001 de Framework Concept (`PROMPTs/Concepts/01-Framework-Concept/OUTPUTs/Expedientes/0001-Framework-Concept-Maui-Autoactualizable/actuaciones/007-providencia-delegacion-del-merge.md`, en `hdcm-dev/Lab-Documentos.Documentacion`).
- **Alcance:** los PR del expediente 0001 en `hdcm-dev/Lab-Documentos` y `hdcm-dev/Lab-Documentos.Documentacion`.
- **Guarda:** techo de espera 60 minutos; intervalo de relectura 30 segundos; estado `clean` y controles de la cabeza en éxito (al menos uno).
- **Método:** commit de merge atado al SHA de la cabeza, nunca `squash`; la rama remota se borra tras leer que el merge dio.
- **Excepción:** un cuestionamiento particular del PO sobre la unidad la vuelve manual.

## [No publicado] - 2026-09-20

### Añadido

- **`PROMPTs/Guides/14-Sistema-De-Documentador-Tecnico/`** — tool-prompt de investigación
  `Crear-Analizar-Sistema-De-Documentador-Tecnico-Guide.md`: ¿cómo se produce documentación técnica
  a partir de Markdown y se publica renderizada, al estilo de los portales de la industria? El
  apunte que pide se escribe en `Lab-Documentos/Guides/Sistema-Documentador-Tecnico/` (todavía no
  creado) y el encargo aplica el perfil `Study-Guide-Documentation.md` del PromptFramework.
- **`PROMPTs/Guides/06-Crear-Dot-NET-Arquitectura-Guide/`** — segundo encargo `02-Edición-Arquitecture-Guide.md`
  (mesa de editor de libros, académico en pedagogía, Martin Fowler personificado y especialista
  .NET/C#) y su ejecución en `OUTPUTs/Bitacora-Editores/`: contrato de entrada, base mecánica,
  núcleos NE-00..NE-05, `Ciclo-1/` con cinco informes y el dictamen de Fowler posterior a la
  aplicación, resolución del ciclo y cierre. La guía pasa de v2.0.2 a v2.1.0 en `Lab-Documentos`
  (2126 → 2545 líneas, 39 bloques C#, 38 hallazgos aplicados), con dos apartamientos declarados
  en `03-Cierre.md`.
- **`PROMPTs/DEVs/`** — carpetas por tipo de cambio (`Breaking-Change/`, `Changed/`,
  `Enchacement/`, `Features/`, `Fixs/`, `Refactor/`), cada una con un `README.md` de una línea que
  fija qué clase de encargo va ahí.

### Cambiado

- **`PROMPTs/Fixs/` pasa a `PROMPTs/DEVs/Fixs/`** con sus cuatro encargos de mejoras de
  documentación, sin cambios de contenido.
- **`PROMPTs/Guides/06-Crear-Dot-NET-Arquitectura-Guide/03-Reedicion-Arquitectura.md` se renumera a
  `01-Reedicion-Arquitectura.md`**, sin cambios de contenido, para que el orden de los archivos
  siga el orden de los encargos.
- **`PROMPTs/Guides/07-Seguridad-Red-Windows-Guide/Crear-Seguridad-Red-Windows-Guide.md`** — el
  encargo suma el cuaderno de ejercicios `Cuaderno-Ejercicios-Seguridad-Windows.md` y pide plantear
  y documentar primero un escenario con Windows Server 2019 antes de consultar; la regla de aplicar
  la guía UX-UI se reemplaza por la sección `Framework > Profile` con
  `/IA/IA.Prompts/PromptFramework/Profiles/Study-Guide-Documentation.md`; sangría corregida en la
  regla de descomposición conceptual.
- **`PROMPTs/Indexado/`** — los títulos de `Crear-Indexado.md` y `Actualizar-Indexado.md` llevan
  el prefijo «Prompt Indexado» y el «Overview» de la invocación queda en negrita, como en el resto
  de los tool-prompts.

### Quitado

- **`PROMPTs/Guides/14-Sistema-De-Documentador-Tecnico/OUTPUTs/`** y **`Lanzar-Example.md`** — el
  apunte de 759 líneas y la prueba de concepto «ayuda por rol» (consola, panel Blazor .NET 10,
  devcontainer y siete capturas) que entraron en `f1aa610` el mismo día se retiran de este
  repositorio junto con el primer borrador del prompt (`Sistema-De-Documentador-Tecnico.md`): la
  salida del encargo pasa a producirse en `Lab-Documentos`, no acá. Quedan en el historial.

## [No publicado] - 2026-09-18

### Añadido

- **`PROMPTs/Guides/06-Crear-Dot-NET-Arquitectura-Guide/`** — tool-prompt `03-Reedicion-Arquitectura.md` (reedición
  íntegra de `Lab-Documentos/Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md` como guía de
  estudio) y su ejecución completa en `OUTPUTs/`: `Bitacora/` (contrato de entrada, fuente
  literal de la conversación, registro de requisitos R-01..R-17, integración de núcleos, corridas
  de laboratorio y cierre), `Nucleos/` (NC-00 cohesión + NC-01..NC-10), `Mesa/` (registro de
  convocatoria, dos ciclos con 16 informes a ciegas, veredictos y 93 parches con texto exacto) y
  `Laboratorio/` (`lab.sh`, capturas de las corridas, aserciones y la solución `MyProject/`).
  El entregable y el laboratorio publicado viven en `Lab-Documentos` (commit `b8155c2`).

## [No publicado] - 2026-09-03

### Añadido

- **`PROMPTs/Guides/05-Practica-Interactiva-Practica-GitHubFlow/`** — tool-prompt que ejercita la
  guía práctica de GitHub Flow sobre `/LAB/Lab-E2E.WebBlazor.Base`, y su salida
  `OUTPUTs/Experiencia-Ejemplo-GitHubFlow.md` (`doc_id: GHF-EXP-01`, `status: en-curso`, 746
  líneas): bitácora de una corrida real y a mano —sin `gh` ni scripts de conveniencia—, escrita
  mientras se practicaba, con el comando dado, lo que devolvió y qué había que aprender de ahí. No
  reemplaza a la guía práctica: registra qué pasa cuando se la aplica a un repositorio que ya tenía
  trabajo encima.

### Cambiado

- **`PROMPTs/Analisis/` se termina de renombrar a `PROMPTs/Guides/`** y cada encargo pasa a tener su
  carpeta numerada: `01-Guia-Estudio-Modelo-Ramas/` con sus `INPUTs/`, `02-Guia-GithubFlow/`
  —antes `02-Debate.md/`, que traía el punto en el nombre de la carpeta—, `03-GitHub-Action/` y
  `04-Crear-E2E-Guide-Developer-Guide/`, que es el viejo `PROMPTs/Guides/01-Crear-Developer-Guide.md`
  con su carpeta propia y la ruta de invocación corregida a este repositorio. `PROMPTs/Analisis/`
  queda con un `.gitkeep` para los encargos que no son guías.

### Quitado

- **`Guides/Estandares-Modelo-Ramas-Guide/README.md`** — la presentación de la carpeta, absorbida
  por el documento consolidado `Estandares-Modelo-Ramas.md`.

### Pendiente

- El `README.md` de la raíz y el cierre de `Guia-Practica-GitFlow.md` siguen enlazando a ese
  `README.md` borrado; hay que reescribir esos dos enlaces a las anclas del documento consolidado.

## [No publicado]

### Cambiado

- Los ocho documentos de estudio de `Guides/Estandares-Modelo-Ramas-Guide/` —`01-Marco-De-Referencia.md`
  a `08-Pull-Requests-Y-Pruebas.md`— y los cinco anexos de `Anexos/` —glosario, plantillas, listas de
  verificación, preguntas frecuentes y fuentes— se unifican en un solo documento autocontenido,
  `Estandares-Modelo-Ramas.md`, con tabla de contenido, una sección numerada por documento y los
  anexos como secciones A a E. El texto es el mismo: lo que cambia es que las referencias cruzadas
  pasan a ser anclas internas, desaparecen las líneas de navegación «Sigue: …» y los encabezados
  bajan un nivel. La convención de marcas **[F]** / **[C]**, que antes vivía solo en el índice y en
  la apertura de `06-Modelo-Adoptado.md`, encabeza ahora el documento único. El `README.md` de la
  carpeta queda como presentación —problema de origen, aclaración sobre el nombre, índice de
  secciones, rutas de lectura y estado de verificación— y apunta a las anclas del documento único.
  Los enlaces externos que apuntaban a los archivos borrados —índice raíz del repositorio, las dos
  guías prácticas y la guía de GitHub Actions— se reescribieron a esas anclas. Fuera del documento
  quedan `Anexos/workflows/` con sus tres `.yml` y su README, que describen archivos ejecutables y
  no material de estudio. La consolidación no volvió a ejecutar ni a verificar nada: los estados de
  verificación son los que ya estaban registrados.

- Los ocho escenarios de `Guides/GitHubFlow-Practice-Guide/` —`00-Preparacion.md` a
  `07-Cierre-Y-Auditoria.md`— se unifican en un solo documento autocontenido,
  `Guia-Practica-GitHubFlow.md`, con tabla de contenido y una sección por escenario, con la misma
  estructura que la guía práctica de GitFlow. El texto es el mismo: lo que cambia es que las
  referencias cruzadas entre escenarios pasan a ser anclas internas y desaparecen las líneas de
  navegación «Sigue: …», que solo tenían sentido con los documentos separados. El documento suma dos
  cosas para poder leerse solo: la convención de marcas **[F]** / **[C]** / **[E]** y un anexo con
  las cuatro fuentes que sus marcas **[F]** citan —GH-1, GOOG-1, GOOG-2 y DORA-1—, copiadas del
  [anexo de fuentes](Guides/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#anexo-e--fuentes) con el estado de
  verificación que allí está registrado. Un anexo final mapea cada `doc_id` viejo a su sección. El
  `README.md` de la carpeta queda como presentación —modelo en una página, rotación de roles,
  estructura de un escenario, orden de ejecución y requisitos— y apunta a las anclas del documento
  único. La consolidación no volvió a ejecutar ni a verificar nada: las fechas de las marcas **[E]**
  son las que ya estaban registradas.

- Los ocho escenarios de `Guides/GitFlow-Practice-Guide/` —`00-Preparacion.md` a
  `07-Cierre-Y-Auditoria.md`— se unifican en un solo documento autocontenido,
  `Guia-Practica-GitFlow.md`, con tabla de contenido y una sección por escenario. El texto es el
  mismo: lo que cambia es que las referencias cruzadas entre escenarios pasan a ser anclas internas
  y desaparecen las líneas de navegación «Sigue: …», que solo tenían sentido con los documentos
  separados. El `README.md` de la carpeta queda como índice —rotación de roles, estructura de un
  escenario, orden de ejecución y requisitos— y apunta a las anclas del documento único. Los enlaces
  externos que apuntaban a los archivos borrados (índice raíz, `02-Mapa-Conceptual.md`,
  `06-Modelo-Adoptado.md`, `07-Integracion-Y-Versionado.md` y el anexo de workflows) se
  reescribieron a las anclas nuevas.

- La carpeta `Analisis/` pasa a llamarse **`Guides/`**. El nombre viejo nombraba la actividad que
  produjo los documentos —el análisis del modelo de ramas—, no lo que la carpeta guarda: guías de
  estudio y de práctica. Con la guía de GitHub Actions y la de pruebas E2E adentro, «análisis» ya
  no describía el contenido. Se renombran las carpetas de guías y se reescriben los enlaces que las
  apuntaban desde el `README.md` raíz y desde este `CHANGELOG.md`. El texto de las guías no cambia.

- `PROMPTs/` se reorganiza por lo que cada prompt produjo, en vez de por número de orden:
  `Analisis/` —los que generaron el cuerpo documental del modelo de ramas, que antes colgaban
  directo de `PROMPTs/`—, `Fixs/` —los pedidos de corrección sobre documentos ya escritos—,
  `Guides/` —el que encargó la guía de estudio de E2E— e `Indexado/` —los que crean y actualizan la
  ia-db—. La numeración vieja no dejaba lugar para un prompt que no fuera de análisis.

### Verificado

- `ci.yml` del anexo **corrió en GitHub Actions** por primera vez, en verde, sobre el runner
  `i7infra-dev` y con la aplicación sembrada en `Lab-GitFlow`. Encadenó verificación rápida,
  publicación, la matriz de cuatro configuraciones de navegador, el reporte unificado y el job
  resumen `CI aprobada`. El disparador fue un `push` a `main` y la matriz salió completa, que es lo
  que el procedimiento reserva para lo ya integrado. Con eso caen dos supuestos que hasta ahora se
  sostenían leyendo archivos: que los jobs arrancan sin `container:` sobre ese runner, y que el
  contrato con el `e2e.yml` reutilizable de la aplicación es correcto.
- El estado de verificación del índice y del anexo de workflows deja de decir «validados solo como
  YAML». `release.yml` y `auditoria-convergencia.yml` siguen sin ejecutarse, y ahora está escrito
  por qué: sus disparadores —un tag `v*` y un `push` a `release/**`— llegan recién con el
  escenario 03.

- La guía pasó por tres revisiones independientes antes de publicarse: bibliográfica —cada afirmación
  **[F]** contra su fuente—, de evidencia —cada bloque de código y cada cifra contra el archivo del
  workspace— y editorial contra el marco normativo. Salieron 39 correcciones, y las que más importan
  son de la misma familia: afirmaciones ciertas de los cinco repositorios de referencia enunciadas
  como si valieran para todo el workspace. Una app híbrida de referencia de la organización sí firma con certificado de distribución y
  publica a TestFlight, sí firma APK con almacén de claves desde secretos, y seis workflows bajo
  `Repos-Docker/` sí anclan acciones por SHA. Las tres quedaron acotadas a su alcance real.
- La revisión bibliográfica corrigió además tres afirmaciones sobre el comportamiento de la
  plataforma que la guía daba por buenas y sus propias fuentes desmienten: el `GITHUB_TOKEN` se emite
  por job y no por corrida; `concurrency` por omisión cancela la corrida encolada, no la que está
  corriendo; y un bloque `run` sí corta ante un comando suelto que falla, porque el shell por defecto
  ya trae `-e` —lo que se pierde sin `set -euo pipefail` es el fallo de un tramo intermedio de una
  tubería y la variable sin definir—.
- Las veinte URL de la documentación de GitHub se registran con su dirección **efectiva**: todas
  responden 200 desde la ruta vieja, pero redirigen, y en dos casos la página de destino ya no
  contenía la afirmación citada.

### Agregado
- **`ia-db/`** — base de conocimiento indexada del repositorio de práctica
  [`Lab-Documentos`](https://github.com/hdcm-dev/Lab-Documentos), pensada para que un agente ubique
  un tema y cargue solo el índice que corresponde en vez de recorrer el repositorio entero. Un
  [README](ia-db/README.md) hace de punto de entrada único —tabla de navegación, resumen ejecutivo,
  estructura del repositorio indexado y las restricciones de uso— y ocho índices cubren
  arquitectura, dominio y aplicación, persistencia y sesiones, presentación Blazor, pruebas E2E,
  integración continua, entorno y ejecución, y decisiones y glosario. El índice maestro registra
  tres divergencias entre el `README.md` de `Lab-Documentos` y el estado real del código, de modo
  que quien consulte la base no dé por vigente lo que ese README afirma. Está tomada de `main` en
  `e1a39bf`: es una foto con fecha, no un espejo que se actualice solo.

- **`Guides/E2E-Guide/`** — dos documentos sobre pruebas de extremo a extremo en .NET con
  Playwright, traídos desde `Lab-E2E.WebBlazor.Documentacion` para que vivan junto al resto del
  cuerpo documental. `Beginner-Guide.md` es la guía de estudio para quien nunca escribió una prueba
  E2E: anatomía del proyecto, criterios sobre qué se prueba y qué no, cómo se organiza la suite y
  cómo se enganchan esas pruebas en un workflow de GitHub Actions como control de integración del
  pull request. `Quick-Guide-ABM.md` es el camino corto para quien ya sabe: qué se copia tal cual,
  qué se decide en cada ABM y las trampas propias de Blazor con render *interactive server*, sobre
  el ABM de localidades que tiene nueve casos en verde.

- Tres tool-prompts nuevos en `PROMPTs/`, versionados junto a lo que generaron:
  `Analisis/03-GitHub-Action/Guia-GitHub-Action-Estudio.md`, que encarga la guía de GitHub Actions
  tomando como material los workflows de cinco repositorios del workspace;
  `Guides/01-Crear-Developer-Guide.md`, que encarga la guía de estudio de E2E sobre
  `Lab-E2E.WebBlazor`; y los dos de `Indexado/`, que crean y actualizan la ia-db.

- Cuatro tool-prompts de corrección en `PROMPTs/Fixs/`, que son el pedido detrás de las
  consolidaciones registradas más arriba: el primero sobre las preguntas guía de la guía de estudio
  de E2E, y los otros tres pidiendo que `GitFlow-Practice-Guide`, `GitHubFlow-Practice-Guide` y
  `Estandares-Modelo-Ramas-Guide` queden en un solo documento autocontenido, no delta, con tabla de
  contenido y con el README como única pieza aparte. Quedan versionados para poder leer cada
  documento contra el pedido que lo dejó como está.


- Guía de estudio de **GitHub Actions** en `Guides/GitHub-Action-Guide/GitHub-Action-Guide.md`. El cuerpo documental
  explicaba hasta ahora *qué* tiene que verificar el pipeline y daba tres workflows para copiar,
  pero no *cómo* se escribe uno: quien tenía que tocar el `ci.yml` del anexo se quedaba sin la capa
  de abajo. La guía la cubre en un documento autocontenido con marco conceptual (CI, entrega y
  despliegue continuo, stage, puerta), la sintaxis recorrida sección por sección, diez escenarios
  completos —verificación de un pull request, de la línea principal, puertas de calidad, publicación
  de NuGet, publicación por FTP, imagen de contenedor, construcción móvil, corte de versión,
  verificación de un entorno desplegado y regresión programada—, y seis anexos: glosario,
  plantillas, listas de verificación, quince preguntas que forman criterio, fuentes y catálogo de
  evidencia.
- La guía **no usa YAML de ejemplo inventado**: los doce workflows que cita corren en repositorios de
  este workspace, y cada uno aparece en el catálogo de evidencia con su ruta y con lo que aporta.
  Donde no hay implementación propia —construcción de contenedores en los cinco repositorios que el
  prompt tomó como referencia, firma de artefactos, atestaciones de procedencia— está dicho, y el
  ejemplo se trae de otro repositorio del workspace o se declara ausente.
- El anexo de evidencia deja registradas nueve observaciones que salieron al reunir el material y que
  hereda quien copie esos workflows como plantilla: dieciocho pipelines de iOS casi idénticos, un
  Xcode que se descarga de Google Drive, un workflow que apunta a un proyecto que ya no existe, y
  ninguna acción anclada a un SHA en los doce workflows citados.
- El anexo de evidencia numera sus once observaciones como `OBS-n` para que las afirmaciones
  negativas de la guía —«no hay firma», «no hay notificación», «no hay despliegue continuo»— se
  puedan citar y discutir por separado, en vez de quedar como una marca **[E]** sin referente.
- Las fuentes de la plataforma se identifican con el prefijo **`GHDOC-`** y no `GHA-`: ese espacio
  ya estaba ocupado en [Anexo E — Fuentes](Guides/Estandares-Modelo-Ramas-Guide/Estandares-Modelo-Ramas.md#anexo-e--fuentes),
  donde `GHA-1` nombra *Reusing workflows*. Dentro del mismo cuerpo documental un ID resuelve a una
  sola fuente.

- **`PROMPTs/`** — los tool-prompts con los que se produjo esta documentación, hasta ahora fuera del
  repositorio. Quedan versionados junto a lo que generaron, para que cada documento se pueda leer
  contra el pedido que le dio origen.
  - `01-Guia-Estudio-Modelo-Ramas/Guia-Estudio.md` — encarga la guía de estudio a partir de
    `INPUTs/Flujo-De-Trabajo-Ramas.md`, la propuesta interna del equipo: procedimientos claros de
    pull request, integración y versionado para que un PR sobre una rama estable no rompa lo que
    ya funcionaba.
  - `01-Guia-Estudio-Modelo-Ramas/INPUTs/Flujo-De-Trabajo-Ramas.md` — el documento de entrada, con
    sus afirmaciones separadas entre fundamentadas **[F]** y convenciones del equipo **[C]**.
  - `01-Guia-Estudio-Modelo-Ramas/Mejora-Continuar-Mesa-Evaluadora.md` — el marco de la mesa
    evaluadora: panel compuesto por señales del artefacto, informes independientes, escala de
    evidencia, jurado de cinco, separación entre quien diseña el parche y quien lo aprueba,
    reparación en la capa de origen y criterios de parada.
  - `02-Debate.md/Debate.md` — las preguntas que abrieron el análisis: conventional commits, qué
    otros modelos de ramas existen y qué estándares gobiernan el ciclo de desarrollo.
  - `02-Debate.md/Crear-Guia-GithubFlow.md` — encarga la guía práctica de GitHub Flow como línea de
    base contra la que medir el modelo adoptado.
- Guía práctica de **GitHub Flow** en `Guides/GitHubFlow-Practice-Guide/`: ocho escenarios con la
  misma estructura que los de GitFlow —objetivo, precondición, pasos, qué observar, errores
  frecuentes y verificación—, sobre el mismo repositorio de práctica. Ejercita el modelo que la
  guía de estudio compara y descarta, porque es la línea de base contra la que se mide cualquier
  otro: corrección hacia adelante sin rama de hotfix, feature flag en lugar de rama larga,
  reversión como plan de contingencia, y vista previa por pull request en lugar de tag de
  demostración. El escenario 07 cierra midiendo, con datos del propio repositorio, si al equipo le
  sirve.

### Cambiado

- Las carpetas de `Analisis/` pasan a `Estandares-Modelo-Ramas-Guide/` y `GitFlow-Practice-Guide/`.
  Se actualizaron las 38 referencias a las rutas anteriores y se enlazó la guía nueva desde el
  README del repositorio y desde el índice de estudio.

### Corregido

- La secuencia de pruebas del escenario 00 dejaba las 22 pruebas en rojo. `scripts/publicar.sh`
  produce un binario autocontenido y el fixture de pruebas publica otra vez por su cuenta,
  dependiente del framework; la segunda publicación se superpone a la primera y el proceso muere
  con código 150 antes de escuchar. El paso pasa a invocar solo `scripts/pruebas.sh`, y queda
  documentada la variante con `PUBLICAR_ANTES_DE_PROBAR=false` para ejercitar el artefacto
  autocontenido. Detectado corriendo el escenario sobre `Lab-GitFlow`.

### Cambiado

- La guía se reorganiza en dos carpetas hermanas: `Analisis/Estandares-Modelo-Ramas-Guide/` con los
  documentos de estudio y los anexos, y `Analisis/GitFlow-Practice-Guide/` con los ocho escenarios. Se van
  los prefijos numéricos de las carpetas, que ordenaban un solo nivel y no decían nada. Los 27
  enlaces relativos que la mudanza rompió quedaron reparados y verificados.
- La carpeta de estudio se llama `Modelo-Ramas` y no `Procedimiento-GitFlow`: lo que ahí se
  documenta es la elección entre modelos de ramas y el que este equipo adopta, que no es GitFlow.
  Los 19 lugares que nombraban la ruta anterior quedaron actualizados.

### Agregado

- Las 28 preguntas guía de los siete documentos de estudio pasan a llevar respuesta corta. No
  cierran el tema: muestran el razonamiento que se espera del lector. Las que interrogan la
  realidad del propio equipo —cuántas versiones vivas hay, quién cierra los issues, qué regla
  cuesta sostener— no la inventan: dicen qué mirar, qué distingue una respuesta fundada de una
  impresión y qué implica cada resultado.
- `README.md` del repositorio y este `CHANGELOG.md`.

## [2026-08-24]

### Corregido

Cinco defectos detectados al verificar la guía contra el estado real de `Lab-E2E.WebBlazor`
([PR #2](https://github.com/hdcm-dev/Lab-GitFlow.Documentacion/pull/2)):

- `release.yml` declaraba `container:` en el job que publica, sobre un runner que no tiene acceso
  al demonio de Docker: el job habría fallado en *Initialize containers* antes del primer paso.
- El escenario 04 ofrecía reporte HTML, trazas y capturas como evidencia de una corrida fallida.
  Con el binding de .NET no existen: la evidencia es el TRX.
- El escenario 07 afirmaba que la auditoría de convergencia nunca lee el mensaje del commit,
  cuando lo lee para excluir los marcados con `Convergencia:`.
- La siembra del escenario 00 copiaba `bin/` y `obj/`: 472 MB medidos contra 524 KB con las
  exclusiones.
- Se describía el `ci.yml` de la aplicación como disparado solo sobre `main`; también se dispara
  sobre `develop`, y sobre `release/*` no se dispara nunca.

### Verificado

- La lógica de `auditoria-convergencia.yml` se ejecutó fuera de GitHub Actions sobre un repositorio
  de prueba: excluye el commit marcado, reporta el huérfano y cierra en `exit 1`; sin divergencias
  da verde. El anexo de workflows pasó de «no verificado» a «parcialmente verificado».

## [2026-08-23]

### Agregado

Primera entrega del procedimiento
([PR #1](https://github.com/hdcm-dev/Lab-GitFlow.Documentacion/pull/1)):

- Nueve documentos de estudio: marco de referencia, mapa conceptual, fundamentos de git, GitFlow,
  criterios para elegir modelo, el modelo adoptado, integración y versionado, pull requests y
  pruebas.
- Guía práctica de ocho escenarios ejecutables sobre `Lab-GitFlow`, para un equipo de tres
  personas que rotan por los roles.
- Cinco anexos: glosario, plantillas, listas de verificación, preguntas frecuentes y fuentes.
- Tres workflows de GitHub Actions —`ci.yml`, `release.yml` y `auditoria-convergencia.yml`— sobre
  el runner autoalojado `i7infra-dev`.
- Revisión completa del cuerpo documental por una mesa evaluadora, aplicada antes de la entrega.
