# Devolución Crear-IA-Layer-Guide

> **Borrador** que armó Mi-Claudia el sábado 19/12/2026, a pedido del PO, para que él lo corrija y lo complete.
> Por cada pendiente: qué es, en qué estado está y qué propone Mi-Claudia. Al final de cada uno queda una línea **Decisión del PO** para que la completes vos.
> El estado de cada fila se verificó en la base de tareas y en las fases de INFRA el 19/12/2026.

## Lo que falta de tu parte

De las 20 filas, a vos te faltan **diez cosas**: ocho son un sí o un no, y dos las tenés que hacer vos. Las otras diez no necesitan nada tuyo.

Si estás de acuerdo con lo que propongo, alcanza con escribir «de acuerdo con todo» y hacer las dos de la parte B.

**A. Contestar sí o no**

| # | Pregunta | Propongo | ¿Frena algo? |
| --- | --- | --- | --- |
| 664 | ¿Aprobás las condiciones para usar algún día un proveedor externo de IA? No contrata ni enciende nada. | Sí | No. Sin aprobar, el panel sigue sin aceptar externos. |
| 577 | ¿La pantalla «Titulares» pasa a llamarse «Usuarios del panel»? Cambian sólo los textos. | Sí | No |
| 510 | ¿Se borran del repo público de Lab-Geometria los dos secretos del administrador de pruebas, que nada usa? (La publicación por FTP queda, como dijiste.) | Sí | No |
| 499 | ¿Se suben a una rama aparte, sin fusionar, los ocho archivos tuyos que quedaron sin subir en Container.Ng.BDs? | Sí | Sí: cuatro documentos que Crear IA Layer Guide no toca hasta que contestes. |
| 232 | ¿La guía de Lab-Documentos nombra a IA.Knowledge.Base por su nombre? | Sí | No |
| 229 | Para el informe en Google Docs, ¿se usa la API común de Google en vez de su programa de prueba? | La API común | No |
| 233 | ¿El benchmark de implementación con BOT2 sigue en pausa hasta enero? | Sí | Una pieza del plan de Crear IA Layer Guide, que también espera a enero. |
| 473 | ¿El historial guardado de la consola y tu revisión de las pistas de IA de Geometría quedan para enero? | Sí | No |

**B. Hacer vos**

1. **#576 · Un minuto en GitHub.** Sumar BD.Core.Validar.APP al grupo de runners del Mac: Notions-Group-SA → Settings → Actions → Runner groups → el grupo del Mac → Selected repositories → agregar BD.Core.Validar.APP. Hasta que lo hagas, GDA-Core-APP no puede compilar iOS de BD.Validar en el Mac.
2. **#572 · Decir quién y cuándo.** Quién actualiza .NET en el servidor de producción de PushDispatch (a la versión 10.0.16 o posterior, por una vulnerabilidad alta), y en qué momento. INFRA no administra ese servidor.

**C. Nada de tu parte**

- **Ya están hechas, y las cierro:** #31, #518, #545, #547, #558 y #516. La #516 la confirmo antes con INFRA. Si alguna no la querés cerrar, decilo.
- **Esperan sin vos:** #30 y #227 (para enero, o después de que exista el servidor MCP de sólo lectura), #528 (en pausa por lo que decidiste el 15/12: la casa sigue con my-ai) y #490 (para una versión futura).

El detalle de cada una, por si lo querés, está en las secciones que siguen.

## Índice

1. [De qué se trata](#1-de-qué-se-trata)
2. [Palabras que se usan](#2-palabras-que-se-usan)
3. [Resumen](#3-resumen)
4. [Ya están hechas: propongo cerrarlas](#4-ya-están-hechas-propongo-cerrarlas)
5. [Decisiones rápidas](#5-decisiones-rápidas)
6. [Alcance y prioridad: pueden esperar a enero](#6-alcance-y-prioridad-pueden-esperar-a-enero)
7. [Plata, credenciales y servidores de terceros](#7-plata-credenciales-y-servidores-de-terceros)
8. [Para una versión futura](#8-para-una-versión-futura)

## 1. De qué se trata

**Crear IA Layer Guide** es la sesión que lleva la capa de IA de tres productos:
- **PushDispatch**, el servicio de notificaciones de Notions, con su consola de IA y su panel de administración;
- **Lab-Geometria**, el laboratorio de geometría;
- **Lab-Documentos**, que tiene la guía .NET de la capa de IA y se apoya en **IA.Knowledge.Base**, el repositorio de conocimientos de la casa.

La agenda tiene 20 filas abiertas a su nombre. Al revisarlas, seis ya están hechas o casi; las otras catorce esperan una decisión tuya o pueden esperar a enero.

## 2. Palabras que se usan

| Palabra | Qué quiere decir |
| --- | --- |
| **Fila (#n)** | Un pendiente en la base de tareas de Mi-Claudia. |
| **Fase** | Un tramo de trabajo que INFRA planifica y fecha para una sesión. |
| **Raíz** | El primer usuario del sitio, el administrador de todo. |
| **Panel de IA** | La pantalla donde el raíz elige el proveedor y el modelo de IA, los verifica y los enciende o apaga, sin reiniciar. |
| **my-ai** | El servidor de modelos de IA propio de la casa, en i9dev. |
| **Proveedor externo** | Un servicio de IA pago de afuera: Gemini (Google), Claude (Anthropic), OpenAI o Grok (xAI). |
| **ACT-SEC** | Un documento de seguridad que fija qué datos pueden salir de la casa y en qué condiciones. |
| **MCP** | Un protocolo para que herramientas de IA (Claude, Cursor, VS Code) se conecten a un sistema. «Servidor MCP» es PushDispatch abriéndose a esas herramientas; «cliente MCP» es la consola de PushDispatch usando otras, como Google Docs. |
| **Mesa 141** | La mesa de PushDispatch que diseñó los proveedores externos, el consumo y el MCP, en rebanadas (M1, M2, C1…). |
| **Runner** | La máquina que compila y prueba un repositorio cada vez que se sube un cambio. |
| **Repo público / privado** | Un repositorio que cualquiera puede ver, o uno que sólo ve la organización. |

## 3. Resumen

| # | Pendiente | Propuesta de Mi-Claudia | Necesita |
| --- | --- | --- | --- |
| 31 | Índice y buscador de la Ayuda de PushDispatch | Cerrar: está hecho y desplegado | nada |
| 518 | Panel del proveedor de IA de PushDispatch | Cerrar: está hecho | nada |
| 545 | Mesa de diseño de los paneles (PushDispatch y Geometría) | Cerrar: los dos paneles están hechos | nada |
| 547 | Panorama de búsqueda por significado en las guías | Cerrar: las dos guías lo tienen | nada |
| 558 | Seguimiento de tu devolución 0001 | Cerrar: lo único que queda va con la #664 | nada |
| 516 | El sitio de PushDispatch para mostrar la primera cuenta | Confirmar con INFRA y cerrar | nada |
| 664 | Condiciones para un proveedor externo (ACT-SEC) | Aprobar | tu sí |
| 577 | «Titulares» pasa a «Usuarios del panel» | Sí | tu sí |
| 510 | Limpiar el repo público de Lab-Geometria | La publicación por FTP queda como ejemplo (ya decidido); borrar los dos secretos sin uso | tu sí a lo de los secretos |
| 576 | Runner del Mac para BD.Core.Validar.APP | Sumarlo al grupo | un minuto tuyo en GitHub |
| 499 | Cambios sin subir en Container.Ng.BDs | Subirlos a una rama aparte, sin fusionar | tu sí |
| 232 | Cómo nombra Lab-Documentos a IA.Knowledge.Base | Por su nombre, con su explicación | tu sí |
| 233 | Benchmark con BOT2 | Sigue en pausa hasta enero | tu sí |
| 473 | Historial de la consola y pistas de IA de Geometría | Para enero | tu sí |
| 30 | Alta de una aplicación por chat | Para enero | nada |
| 227 | Qué puede hacer una herramienta de IA conectada por MCP | Decidir después de M1 | nada por ahora |
| 229 | Google: programa de prueba o API común | La API común | tu sí |
| 528 | Claves de los proveedores externos | En pausa, como decidiste el 15/12 | nada por ahora |
| 572 | Actualizar .NET en el servidor de producción | Con el próximo despliegue a producción | quién lo hace |
| 490 | Verificación de identidad del dispositivo | Queda para una versión futura | nada |

## 4. Ya están hechas: propongo cerrarlas

### #31 · Índice y buscador de la Ayuda de PushDispatch

**Qué es.** El 17/11 dijiste que la documentación de PushDispatch estaba lista, pero le faltaban un índice lateral y un buscador.

**Estado.** Hecho. La sesión diseñó, construyó y verificó la Ayuda con índice y buscador (fases 1341, 1342 y 1343, del 10 al 14/12), la probó por rol (1782) y la desplegó en la escena de i9dev el 16/12 (1509).

**Propuesta.** Cerrarla.

**Decisión del PO:**

### #518 · Panel del proveedor de IA de PushDispatch

**Qué es.** El 10/12 pediste que el administrador tuviera un panel para configurar el proveedor de IA. Hasta entonces se configuraba sólo con variables de entorno.

**Estado.** Hecho, dentro de tu devolución 0001 (#558): datos, API, pantallas, verificación y despliegue (fases 1625 a 1632, del 11 al 16/12), y los adaptadores para proveedores externos (1633 y 1634). Lo único que falta es habilitar los externos, que espera la #664.

**Propuesta.** Cerrarla.

**Decisión del PO:**

### #545 · Mesa de diseño de los paneles de IA (PushDispatch y Geometría)

**Qué es.** El 11/12 pediste una mesa de experiencia de usuario, flujo y diseño web para el panel de configuración del modelo, en PushDispatch y en Geometría, con botones de verificar, valores recomendados y sin reiniciar.

**Estado.** Hecho en los dos:
- PushDispatch: la mesa (1624, 11/12) y las pantallas (1631, 13/12).
- Geometría: la mesa (1583), la decisión de arquitectura (1584), el servicio (1586), la pantalla con valores recomendados (1587) y la verificación con despliegue (1588, 17/12).

**Propuesta.** Cerrarla.

**Decisión del PO:**

### #547 · Panorama de búsqueda por significado en las guías

**Qué es.** El 11/12 pediste que la explicación de cómo se busca por significado en .NET (los «embeddings» y la búsqueda vectorial) entrara en la guía de Lab-Documentos y en la guía 6 de Activos-Viales, con un póster.

**Estado.** Hecho:
- la guía de Lab-Documentos tiene la sección nueva (fase 1569, 12/12);
- la guía 6 de Activos-Viales salió hoy, en la versión 0.2.0 de las guías, con la búsqueda híbrida y su póster LG-06E.

También preguntaste si Geometría convenía tener búsqueda por significado. El estudio (1590, 12/12) concluyó que hoy no tiene un caso que lo justifique, y el experimento se descartó.

**Propuesta.** Cerrarla. Guardar los vectores en una base de datos (SQL Server 2025) queda como idea para cuando un producto lo necesite.

**Decisión del PO:**

### #558 · Seguimiento de tu devolución 0001 (panel de IA de PushDispatch)

**Qué es.** El seguimiento de la devolución que aprobaste el 11/12.

**Estado.** Todas sus fases están hechas, menos una: habilitar los proveedores externos (1863), que espera tu respuesta a la #664.

**Propuesta.** Cerrarla. Lo que queda se sigue en la #664.

**Decisión del PO:**

### #516 · El sitio de PushDispatch para mostrar la primera cuenta

**Qué es.** El 10/12 pediste que INFRA levantara PushDispatch en pushdispatch.aplicada.stream y te dejara crear vos la primera cuenta. A las 20:39 pediste vaciar la base para que un desarrollador viera cómo se crea el primer usuario.

**Estado.** No encontré registrado si ese último vaciado se hizo. Desde el 16/12 la escena tiene la versión principal con la Ayuda nueva (fase 1509).

**Propuesta.** Confirmarlo con INFRA y cerrarla. Si querés volver a mostrar la primera cuenta, se le pide a INFRA que vacíe la base.

**Decisión del PO:**

## 5. Decisiones rápidas

### #664 · Condiciones para usar un proveedor externo de IA (ACT-SEC)

**Qué es.** Un documento que fija qué datos saldrían de la casa el día que el raíz cargue un proveedor externo:
- viajarían la pregunta, fragmentos de la Ayuda y cifras agregadas;
- nunca datos personales, identificadores ni tokens, porque el código los borra antes de salir;
- el raíz confirma qué viaja antes de habilitar, y queda registrado;
- si lo propio falla, la consola contesta con la Ayuda y no pasa sola a un externo.

**Estado.** Espera tu respuesta.

**Propuesta: aprobar.** Aprobar no contrata ni enciende nada: la casa sigue con my-ai, como decidiste el 15/12, y la opción paga queda en el panel sin contratar. Lo que hace es dejar fijadas las reglas por si algún día se usa un externo. Si la rechazás, todo queda como hoy: el panel no acepta externos y nada sale de la casa.

**Documento:** `docs/expedientes/0053-Panel-Del-Proveedor-De-IA/actuaciones/007-act-sec-externos.md`, en el repo Ng-PushDispatch.

**Decisión del PO:**

### #577 · ¿La pantalla «Titulares» pasa a llamarse «Usuarios del panel»?

**Qué es.** Una propuesta de la mesa de diseño de PushDispatch. La lista trae al raíz y a las solicitudes, que no son titulares. «Usuarios» a secas ya nombra a los usuarios de cada aplicación.

**Por qué te lo preguntan.** Un trabajo anterior (el expediente 0045) había sacado el nombre «Usuarios del panel». Volver a ponerlo deshace esa decisión.

**Propuesta: sí.** Cambian sólo los textos (menú, título, portada y Ayuda). La API, el rol «titular» y las direcciones no cambian. No frena nada.

**Decisión del PO:**

### #510 · Limpiar el repo público de Lab-Geometria

**Qué es.** Lab-Geometria es un proyecto académico, y por eso su repositorio es público. Había dos preguntas sobre ese repositorio:
1. ¿Se borran dos secretos que quedaron cargados en GitHub, el correo y la clave del administrador de pruebas?
2. ¿Se retira la publicación por FTP al hosting somee, que se lanza a mano y usa otras dos variables (la dirección pública y la de la API)?

**Estado.**
- La segunda ya la contestaste (sábado 19/12): «lo del deploy por ftp no lo dejamos, es un ejemplo - el proyecto es academico, por eso es publico». La publicación por FTP y sus dos variables quedan, como ejemplo para quien estudie el proyecto.
- La primera sigue abierta. Nada del repo público usa esos dos secretos: las pruebas de punta a punta corren en el repo privado (Lab-Geometria.Private).

**Propuesta: borrar los dos secretos.** Un secreto sin uso en un repo público es riesgo sin beneficio, y no se pierde nada del ejemplo.

**Decisión del PO** (sobre los dos secretos):

### #576 · Runner del Mac para BD.Core.Validar.APP

**Qué es.** Los repos privados compilan en máquinas propias. El Mac de la casa tiene un grupo de repos que puede atender, y sumar un repo a ese grupo sólo lo puede hacer quien administra la organización Notions-Group-SA en GitHub, o sea vos.

**Estado.** INFRA pidió sumar Ng-PushDispatch el 11/12 y BD.Core.Validar.APP el 15/12. Ng-PushDispatch ya parece estar: el 12/12 el Mac tomó sus trabajos (fase 1667). Queda BD.Core.Validar.APP, para compilar iOS en el Mac. Lo confirmo con INFRA.

**Propuesta: sumarlo.** Es un minuto: GitHub → Notions-Group-SA → Settings → Actions → Runner groups → el grupo del Mac → Selected repositories → agregar BD.Core.Validar.APP.

**Decisión del PO:**

### #499 · Cambios sin subir en Container.Ng.BDs

**Qué es.** El clon local de Container.Ng.BDs tiene ocho archivos cambiados y sin subir desde el 3/9 (el alta de la base BD_GATEWAY). Parecen tuyos. Mientras no se decida, Crear IA Layer Guide no toca cuatro documentos de ese repo, para no pisarte el trabajo.

**Propuesta: subirlos a una rama aparte, con un PR sin fusionar.** Es lo que decidiste el 16/12 para todos los repos: que nada quede sólo en el disco. Antes, INFRA revisa que el repo sea privado y que esos archivos no tengan claves. Si las tienen, las claves van al lugar privado de secretos y no al repo. Después vos mirás el PR y decidís si se fusiona.

**Decisión del PO:**

### #232 · ¿Cómo nombra Lab-Documentos a IA.Knowledge.Base?

**Qué es.** La guía de Lab-Documentos habla de «la base de conocimientos» sin decir cuál. La pregunta es si la nombra por su nombre, IA.Knowledge.Base.

**Propuesta: por su nombre,** la primera vez con una explicación corta («IA.Knowledge.Base, el repositorio de conocimientos que usan los agentes de la casa») y después como «la base de conocimientos». No frena nada.

**Decisión del PO:**

## 6. Alcance y prioridad: pueden esperar a enero

### #233 · ¿Se retoma el benchmark de implementación con BOT2?

**Qué es.** Una medición comparada de cómo implementan los agentes, que se hacía con BOT2. Se pausó el 20/11 «por esta semana» y nadie la retomó. Frena una pieza del plan de Crear IA Layer Guide (la E7) y la versión 2 del método.

**Propuesta: sigue en pausa hasta enero.** BOT2 está ocupado con la mesa 011 del escultor y con la investigación del modelo. En enero se ve con su carga.

**Decisión del PO:**

### #473 · Historial de la consola y pistas de IA de Geometría

**Qué es.** Cuatro preguntas del plan de PushDispatch:
- P-1: ¿el índice y el buscador van sólo en la Ayuda o también en el portal? Se aplicó lo recomendado: sólo en la Ayuda.
- P-2: ¿qué trae precargado el alta de una aplicación por chat? Se aplicó lo recomendado: nombre, cuenta y plataformas, nunca credenciales ni claves.
- P-3: ¿se hace en enero el historial guardado de la consola, para que las conversaciones no se pierdan al cerrarla?
- P-4: ¿volvés a mirar las pistas de IA de Geometría?

**Propuesta.** P-1 y P-2 ya están aplicadas. P-3, en enero. P-4, en una revisión de Geometría en enero.

**Decisión del PO:**

### #30 · Alta de una aplicación por chat

**Qué es.** Pedirle a la consola de PushDispatch «dame de alta una aplicación nueva» y que abra el formulario precargado para revisar y confirmar. No empezó: hoy la consola abre el formulario vacío.

**Propuesta.** Planificarlo en enero. Lo que se precarga ya está decidido (P-2 de la #473).

**Decisión del PO:**

### #227 · ¿Qué puede hacer una herramienta de IA conectada por MCP?

**Qué es.** La mesa 141 planeó que PushDispatch se pueda conectar a herramientas como Claude o Cursor. Primero, en sólo lectura (rebanada M1): ver tus aplicaciones y envíos. Después se decidiría si también puede armar borradores de notificaciones o enviarlas, con una confirmación extra (rebanada M3).

**Estado.** M1 no está construida todavía.

**Propuesta: decidirlo después de M1,** con M1 funcionando. Para cuando llegue: borradores sí, envío no. Enviar se confirma siempre en el panel, por una persona.

**Decisión del PO:**

### #229 · Google: ¿programa de prueba o API común?

**Qué es.** La mesa 141 planeó que la consola pueda armar un informe de envíos en un Google Doc. Hay dos caminos:
- los servidores MCP oficiales de Google Workspace, que están en un programa de prueba («Developer Preview») y piden anotar un proyecto de Google Cloud;
- la API común de Google Docs y Drive, que hace lo mismo sin depender del programa de prueba.

**Propuesta: la API común.** Es estable y no depende de que Google acepte el proyecto. De todos modos, cuando se planifique este informe, vas a tener que crear la credencial de Google desde tu cuenta, porque es una cuenta de terceros. Hoy no frena nada.

**Decisión del PO:**

## 7. Plata, credenciales y servidores de terceros

### #528 · Claves de los proveedores externos (Gemini, Claude, OpenAI, Grok)

**Qué es.** Para probar el panel con proveedores pagos hacen falta claves creadas con tu cuenta en cada proveedor, con facturación y un tope mensual.

**Estado.** El 15/12 decidiste que la casa sigue con my-ai y que la opción paga queda en el panel sin contratar. La fase de INFRA que lo prepara (1470) está en pausa.

**Propuesta.** Dejarla en pausa hasta que decidas contratar un proveedor. Cuando llegue ese momento, INFRA te pasa la guía por proveedor y se fija un tope bajo.

**Decisión del PO:**

### #572 · Actualizar .NET en el servidor de producción de PushDispatch

**Qué es.** Hay una vulnerabilidad de severidad alta en una pieza de .NET que se corrige con la versión 10.0.16 o posterior. El código ya está corregido (PR #509) y la escena de i9dev ya se actualizó. Falta el servidor de producción, que INFRA no administra.

**Propuesta.** Actualizarlo en el próximo despliegue a producción. Lo hace quien administre ese servidor, y INFRA prepara el paso a paso. No hay nada expuesto que se sepa, pero si producción está abierta a Internet, conviene no esperar a enero.

**Decisión del PO** (quién lo hace y cuándo):

## 8. Para una versión futura

### #490 · Verificación de identidad del dispositivo

**Qué es.** Comprobar que un teléfono que se registra en PushDispatch es quien dice ser. OneSignal lo resolvía pero no lo exigía. El 9/12 dijiste que quedara para una versión futura.

**Propuesta.** Queda en cartera, sin fecha. No frena nada. La lleva GDA-Core-APP, no Crear IA Layer Guide.

**Decisión del PO:**
