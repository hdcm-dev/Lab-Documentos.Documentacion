# Informe 00003: estado de la línea IA Layer (PushDispatch y Geometría) para armar tu plan

**Para:** el PO, por medio de Mi-Claudia.
**Lo escribió:** la sesión Crear IA Layer Guide, que construye la capa de IA de PushDispatch y de Geometría. Fase 2165, lunes 21/12/2026.
**Origen:** tu pedido del lunes 21/12 a las 11:09, pasado por Mi-Claudia:
- «quisiera hacer lo mismo que el otro [UICascaron]: mi idea es pasarle el pushdispatch.aplicada.stream a mi jefe […] Tengo pendiente qué integraste en Geometría y en PushDispatch y ver si con eso puedo hacer una puesta en producción»;
- usar el modelo de administrador, usuarios y organizaciones como plantilla para otras aplicaciones, empezando por la especificación del panel de control del FUT.

> **Cómo se armó.** Releí los dos repositorios tal como están en GitHub (`main`) el 21/12 a la mañana, el registro de despliegues de PushDispatch, el plan de pendientes de la sesión y la base de tareas de INFRA. No se construyó ni se desplegó nada.
> Los números de PR y de expediente están para quien quiera ir al detalle. Para entender este informe no hace falta abrirlos.
> Cada decisión tuya tiene un renglón **«Respuesta del PO»**, que se completa cuando lo tratemos.

## Índice

1. [Palabras](#1-palabras)
2. [En corto](#2-en-corto)
3. [Qué está integrado hoy](#3-qué-está-integrado-hoy)
4. [Qué falta para producción](#4-qué-falta-para-producción)
5. [El paquete para entender el proyecto y pasárselo a tu jefe](#5-el-paquete-para-entender-el-proyecto-y-pasárselo-a-tu-jefe)
6. [El modelo de cuentas como plantilla para otras aplicaciones](#6-el-modelo-de-cuentas-como-plantilla-para-otras-aplicaciones)
7. [Estimación y calendario](#7-estimación-y-calendario)
8. [Lo que necesito que decidas](#8-lo-que-necesito-que-decidas)
9. [Seguimiento](#9-seguimiento)

## 1. Palabras

- **`main`:** la rama del repositorio donde queda todo lo terminado. Cada cambio entra por un **PR** (pedido de cambio en GitHub), que se fusiona sólo con las pruebas automáticas en verde.
- **Versión candidata (rc):** una versión casi final, con un número como `1.0.0-rc.8`. Tiene **etiqueta** (marca en el repositorio) y un paquete listo para instalar.
- **Esquema de la base:** el número de versión de la estructura de la base de datos. Cada versión del servicio pide un esquema, y las **migraciones** llevan la base de un esquema al siguiente.
- **Producción de prueba de PushDispatch:** la instalación en el servidor de la empresa (IIS y SQL Server) que hoy usan las aplicaciones. Instalar ahí le toca al **encargado de implementación**.
- **Escena:** una copia del sistema en un servidor de la casa, con su propia base de prueba, para mirar y probar sin tocar producción. La de PushDispatch es `pushdispatch.aplicada.stream`.
- **Producción de Geometría:** `geometria.aplicada.stream`, en el servidor de la casa. Geometría no tiene escena aparte: tiene desarrollo y producción.
- **Capa de IA:** lo que agrega lenguaje natural a cada aplicación. En PushDispatch, la consola de consultas y el asistente; en Geometría, las pistas, el asistente de conceptos y el panel que configura el modelo.
- **my-ai:** el servidor de modelos de la casa, con su placa de video. Hoy lo usan las dos aplicaciones.
- **Modelo de cuentas:** la forma en que PushDispatch organiza a la gente. Hay tres clases de identidad:
  - el **raíz**, un único administrador del sistema, que no opera aplicaciones de nadie;
  - el **titular**, una persona con su cuenta;
  - la **organización**, una cuenta sin ingreso propio que operan sus miembros, como en GitHub. Sus miembros tienen el rol de **dueño** (owner) o de **miembro**.
- **Expediente:** una carpeta del repositorio que junta todo un tema: el pedido, las decisiones y la evidencia.
- **Mesa:** un grupo de agentes expertos, con un refutador, que estudia un tema y deja un dictamen.
- **Fase:** una unidad de trabajo que planifica INFRA, con fecha y tope de consumo.
- **ktok:** miles de tokens, la unidad del consumo.

## 2. En corto

- **PushDispatch tiene tres versiones vivas, y no son la misma:**
  - la **producción de prueba** corre `1.0.0-rc.8` desde el 12/10;
  - la **escena** corre `main` del 16/11;
  - **`main`** tiene hoy 502 cambios más que la rc.8 y 24 PR más que la escena.

  Lo que querés mostrarle a tu jefe está casi todo en la escena. Lo más nuevo (el panel del proveedor de IA, los eventos del sistema y el buscador de la Ayuda) está sólo en `main`.
- **Geometría ya está en producción con lo último** (`main` del 17/12), con la IA apagada. Su última versión con número es la `v1.2.0`, del 15/09. Lo que corre hoy no tiene número.
- **Para producción, lo grande de PushDispatch es el corte del modelo de cuentas.** Las cuentas actuales pasan a raíz y titulares, y las aplicaciones existentes a la organización Notions-Group-SA. Se ensayó sobre copias, nunca sobre los datos reales. Pide un ensayo con una copia de la base de producción y una ventana con vos presente.
- **El paquete para tu jefe** trae cuatro cosas:
  - un recorrido guiado de unos 30 minutos;
  - la arquitectura y la integración en una página;
  - cómo se levanta;
  - el mapa de la documentación.

  Lo puedo armar sin esperar a que actualicemos la escena juntos.
- **Para la plantilla del modelo de cuentas** propongo tres piezas: un conocimiento neutral en la base de conocimientos, una guía .NET en Lab-Documentos y un ADR modelo que cada aplicación completa.
- **Todo suma unos 385 ktok en nueve fases**, del lun 28/12 al jue 7/01, más las tres del alta por chat que ya están planificadas. Tu tentativa sirve, con dos correcciones:
  - el paquete no puede ir el miércoles 23/12;
  - la puesta en producción misma va en enero, con el encargado de implementación.

## 3. Qué está integrado hoy

### 3.1 PushDispatch

| Dónde | Versión | Desde | Qué es |
| --- | --- | --- | --- |
| Producción de prueba | `1.0.0-rc.8` (etiqueta, PR #419) | 12/10/2026 | Esquema 1.54. Es lo que usan las aplicaciones hoy |
| Escena `pushdispatch.aplicada.stream` | `main` del 16/11 (hasta el PR #500), que se declara `1.0.0-rc.9` sin etiqueta | 10/12/2026 | Esquema 1.64, base de prueba. La levantó INFRA cuando le pediste «levantalo en la rama main» |
| `main` | `1.0.0-rc.9`, sin etiqueta | último PR #531, 20/12 | Esquema 1.67 |

**Lo que ya estaba en la rc.8** (lo que conocés de producción): el envío compatible con OneSignal, el panel de aplicaciones, push e in-app, segmentos, suscripciones, programados, métricas, el acuse de recepción y el paquete NuGet para las apps MAUI (hoy en la versión 0.25.0).

**Lo que se sumó después de la rc.8 y ya se ve en la escena:**

| Tema | Qué hace | PR principales |
| --- | --- | --- |
| Modelo de cuentas | Raíz, titulares y organizaciones; registro, Mi cuenta, miembros de una organización y transferencias de aplicaciones entre cuentas | #487, #497 y #499 (12/11) |
| Consola de IA | Preguntas en lenguaje natural sobre tus envíos (titular) y sobre el sistema (raíz), con el asistente y la carga progresiva de conocimientos | #424 (2/11), #468 (9/11) y #486 (12/11) |
| Ayuda como código (DocsAsCode) | La Ayuda del panel sale de la documentación del repositorio, por audiencia, con la API publicada (OpenAPI) | #426 a #451 (2 al 5/11) |
| Arreglos de uso | Cierre de envíos interrumpidos con el reloj del servicio, aviso de cambios sin guardar y captura de conversaciones de la consola | #461, #493 y #500 |

**Lo que está en `main` y todavía no en la escena** (15 al 20/12):

| Tema | Qué hace | PR principales |
| --- | --- | --- |
| Buscador de la Ayuda | Índice lateral y buscador. No muestra páginas que tu rol no puede leer | #503 y #507 |
| Panel del proveedor de IA | El raíz elige el servidor de modelos, el modelo y los límites, sin reiniciar. La clave va cifrada. Un servicio externo pide confirmar qué datos viajan | #510 a #527 |
| Eventos del sistema | Registro de eventos de diagnóstico (IA y medios), con avisos al raíz que salen de esos eventos | #519 y #520 |
| «Usuarios del panel» | El nombre nuevo de la pantalla que se llamaba «Titulares» (sólo textos) | #529 |
| Guía de despliegue | La versión 1.12, con el paso del runtime de .NET | #528 |
| Mac propio | La integración continua de iOS y Android corre en un Mac de la casa | #511 |

### 3.2 Geometría

| Dónde | Versión | Desde | Qué es |
| --- | --- | --- | --- |
| Producción `geometria.aplicada.stream` | `main` del 17/12 (PR #278) | 17/12/2026 | IA apagada. Lleva 43 PR después de la `v1.2.0` y no tiene número propio |
| Última versión con número | `v1.2.0` (PR #233) | 15/09/2026 | Las etapas de construcción hasta el circuito de revisión del administrador, y el primer despliegue en el servidor de la casa (6/09) |

**Lo que se sumó después de la v1.2.0:**

| Tema | Qué hace | PR principales |
| --- | --- | --- |
| Pistas para el alumno | Pistas cuando una pieza no valida. Lo medido recomienda las «generales del laboratorio», que son plantillas y no usan el modelo | #260 y #264 (3/11) |
| Asistente de conceptos | Responde sobre las fichas de conceptos de la cátedra | #266 y #267 (11/11) |
| Botones que actúan | «Ver pistas» y «Ver un ejemplo» abren lo que nombran, en lugar de sólo describirlo | #268 (12/11) |
| Panel de configuración de IA | El administrador elige el servidor de modelos, el modelo y el modo de cada función, sin reiniciar. La clave va cifrada y un servicio externo pide confirmar | #275 a #278 (12 al 17/12) |
| Portal de documentación | La documentación del producto publicada como sitio | #258 a #265 (3/11) |
| Pruebas contra lo desplegado | Las pruebas de punta a punta corren sobre el sitio publicado | #273 (10/12) |

### 3.3 Lo que está a medio camino

- **Alta de una aplicación por chat (PushDispatch).** Es tu pedido del peaje de Mercado Pago.
  - **Hecha:** la investigación (mesa M1, PR #531, 20/12), con lo que proponen la industria y la academia, la experiencia de uso y el flujo.
  - **Falta:**
    - los experimentos medidos con prototipos (M2, fase 2071);
    - el diseño y la construcción (2064);
    - el juicio con casos y el despliegue (2072).

    Las tres están planificadas para esta semana. INFRA probablemente las mueva al jueves o al viernes.
- **Historial guardado de la consola** (lun 4/01) y **la revisión con vos de las pistas de Geometría** (mié 6/01).
- **Conectar PushDispatch a Claude o a Cursor**, primero en sólo lectura. Lo decidiste el 19/12 («borradores sí, envío no»); falta planificarlo.
- **Verificación de identidad del dispositivo:** es una propuesta escrita (PR #530), sin construir.
- **Imagen del portal de documentación de Geometría:** no se publica porque venció la credencial de Docker Hub en el servidor de integración de la casa. Lo resuelve INFRA.
- **Guía RestAPI de Lab-Documentos:** espera que apruebes cuatro dominios. Mi-Claudia te lo presenta aparte.

## 4. Qué falta para producción

### 4.1 PushDispatch: de la rc.8 a `main`

| # | Qué | Por qué | Quién |
| --- | --- | --- | --- |
| P1 | **Ponerle número a la versión.** Etiquetar `1.0.0-rc.9` y publicar su paquete | Hoy `main` no tiene versión instalable, y la guía de despliegue instala desde un paquete etiquetado | Esta sesión |
| P2 | **Cerrar las seis correcciones menores del panel de IA (R7 a R12).** Entre ellas: si falta la llave o cambió, el panel da un error 500 al descifrar; y un texto interno del modelo incluye la clave | Son de severidad baja, pero dos tocan la operación en producción | Esta sesión |
| P3 | **Ensayar las migraciones sobre una copia de la base de producción de prueba.** El esquema pasa de 1.54 a 1.67. La más grande es el **corte del modelo de cuentas**: queda un solo raíz, y las aplicaciones existentes pasan a la organización Notions-Group-SA | Se corrió dos veces sobre copias de prueba (SQL Server 2019 y 2022), nunca sobre los datos reales. El plan del corte pide ensayo con copia y la recuperación del raíz probada antes | Esta sesión, con una copia que tiene que dar el encargado o vos |
| P4 | **Actualizar la escena a `main` con vos presente** (#726) | Sirve de ensayo general: lo que se haga ahí es lo que después se repite en producción | Vos (a distancia) y esta sesión |
| P5 | **Preparar el servidor de la empresa:** el runtime de .NET 10.0.16 o posterior (#572, por una falla de seguridad publicada) y la llave que cifra las claves de los proveedores de IA | La guía de despliegue 1.12 ya lo pide | El encargado de implementación |
| P6 | **Decidir la IA en producción** (§8, D2 y D3) | my-ai es de la casa: el servidor de la empresa puede no alcanzarlo. El sistema funciona entero con la IA apagada | Vos |
| P7 | **La ventana de producción:** instalar, migrar y probar, con tu cuenta presente en el corte | El corte cambia quién ve qué. Tu cuenta tiene que entrar y cambiar la clave dentro de la ventana | El encargado, vos y esta sesión (acompaña) |

### 4.2 Geometría: ya está en producción; falta encender y ponerle nombre

| # | Qué | Por qué | Quién |
| --- | --- | --- | --- |
| G1 | **Etiquetar `v1.3.0`** con lo que corre hoy | Lo que está en producción no tiene número | Esta sesión |
| G2 | **Decidir si se enciende la IA para los alumnos** (§8, D4) | my-ai es la placa de la casa y el sitio es público. Si el servidor elegido pide clave, se fija la llave al desplegar | Vos; después esta sesión |
| G3 | **Firmar el ADR-14016**, la decisión de arquitectura de configurar la IA desde el panel | Está construido y desplegado, pero el documento sigue como «Propuesta». Mi-Claudia ya te lo preguntó | Vos |
| G4 | **Publicar la imagen del portal de documentación** | Credencial vencida | INFRA |
| G5 | **Un tope de bytes por respuesta del servidor de modelos (R5)** | Se aceptó sin tope mientras el servidor lo elija el administrador. Hace falta antes de abrir un servicio externo | Esta sesión, cuando corresponda |

## 5. El paquete para entender el proyecto y pasárselo a tu jefe

**Para qué.** Tu jefe va a mirar cómo está hecho y cómo se integra. PushDispatch es la prueba de concepto elegida para el equipo de GDA.Core, junto con DocsAsCode («va el conjunto»). El paquete tiene que dejarlo evaluar solo, sin depender de nuestras conversaciones.

**Qué trae** (una carpeta, propuesta: `docs/00_recorrido/` en el repositorio de PushDispatch):

1. **Recorrido guiado, de unos 30 minutos.** Un guion paso a paso, con capturas en pantalla grande y en celular:
   - el raíz da de alta a un titular;
   - el titular crea una organización e invita a otro;
   - alta de una aplicación y de su credencial;
   - un envío push y uno in-app, con su acuse y sus métricas;
   - una pregunta a la consola de IA («¿cuántos envíos fallaron ayer?»);
   - la Ayuda con su buscador;
   - el panel del proveedor de IA.
2. **Arquitectura e integración, en una página con un diagrama:**
   - las piezas: la API REST compatible con OneSignal, el panel web (Blazor), el acceso a datos con procedimientos de SQL Server, el paquete NuGet para apps MAUI, la capa de IA (detrás de una interfaz estándar de .NET, con my-ai o un servicio externo) y la Ayuda como código;
   - cómo se integra una aplicación: el paquete, las credenciales y la API;
   - la seguridad: roles, límite de pedidos y claves cifradas;
   - qué se puede reutilizar en GDA.Core.
3. **Cómo se levanta:**
   - el entorno de desarrollo en contenedor (devcontainer);
   - la guía de despliegue en IIS;
   - la guía de inicio rápido.

   Ya existen. El paquete las ordena y comprueba que funcionen desde cero, en una máquina limpia.
4. **Mapa de la documentación.** Qué hay en cada carpeta: contexto, especificación, arquitectura, devops, guía del desarrollador y expedientes, cómo se lee un expediente, y la deuda declarada.
5. **Lo que no está terminado**, sin vueltas: lo de §4 y la deuda declarada.

**Sobre qué escena.** Para no esperar a que actualicemos la escena juntos (P4), armo el paquete sobre una copia local de `main`. Después, el recorrido sirve de prueba cuando actualicemos la escena.

## 6. El modelo de cuentas como plantilla para otras aplicaciones

**Lo que existe.** La resolución del modelo (expediente 0045, mesa 02), con las identidades, las rutas, la seguridad y la migración, más el código de PushDispatch y su guía de roles y accesos. Todo está escrito para PushDispatch. No hay una pieza neutral que otra aplicación pueda seguir sin heredar lo propio de PushDispatch (aplicaciones, credenciales y envíos).

**Lo que propongo, en este orden:**

1. **Un conocimiento en la base de conocimientos de los agentes (IA.Knowledge.Base):** «Modelo de cuentas: raíz, titulares y organizaciones».
   - **Qué trae:** las reglas sin PushDispatch:
     - las tres identidades;
     - el raíz no opera recursos;
     - la organización es una cuenta sin ingreso;
     - los roles de dueño y miembro;
     - todo recurso tiene dueño;
     - las transferencias;
     - qué pasa si una organización se queda sin dueño;
     - cómo se recupera el raíz;
     - cómo se migra desde un solo administrador.

     Cada regla va con sus casos y su caso borde, y con lo que decide cada aplicación.
   - **Por qué primero:** es lo que leen los agentes cuando especifican.
   - **La refutación:** se hace contra un segundo caso, el panel de control del FUT, para no copiar lo propio de PushDispatch.
2. **Una guía .NET en Lab-Documentos:** cómo implementarlo (tablas, claims, políticas, las pantallas de Mi cuenta, miembros y sistema, y la migración), con el código de PushDispatch como referencia.
3. **Un ADR modelo:** cada aplicación que lo adopte escribe uno corto con sus decisiones abiertas:
   - cómo se llama el titular en esa aplicación;
   - si el registro es abierto o por invitación;
   - qué dominios de correo se admiten;
   - si hay transferencias.

**Lo que no recomiendo:** un único ADR para todas. Un ADR es la decisión de un producto, y cada producto toma la suya.

**El primer uso:** la especificación del panel de control del FUT. Propongo que la haga la sesión dueña del FUT, con el conocimiento, y que yo la revise (§8, D6).

## 7. Estimación y calendario

| Paso | Qué | ktok | Franjas de unas 3 h | Depende de | Fecha propuesta |
| --- | --- | --- | --- | --- | --- |
| 0 | Este informe (fase 2165) | 50 | 1 | — | hoy |
| — | Alta por chat: M2, diseño y construcción, juicio y despliegue (2071, 2064 y 2072, ya planificadas) | 180 | 3 | — | INFRA: jue 24 o vie 25/12 |
| 1 | Paquete de revisión (§5), con turno de cómputo y my-ai para las capturas | 70 | 1 | — | lun 28/12 |
| 2 | Correcciones R7 a R12 (P2) y versión `1.0.0-rc.9` (P1) | 40 | 1 | — | mar 29/12 |
| 3 | Ensayo de las migraciones con la copia (P3) | 60 | 1 | La copia de la base (D5) | mié 30/12 |
| 4 | Geometría: `v1.3.0` y la IA, si la encendés (G1 y G2) | 30 | 0,5 | D4 | mar 29/12 |
| 5 | Escena al día, con vos (P4, #726) | 25 | 0,5 | Vos presente | mié 30/12 o lun 4/01 |
| 6 | Traspaso a tu jefe: preguntas y ajustes del paquete | 20 | 0,5 | Paso 1 | desde el lun 4/01 |
| 7 | Ventana de producción de PushDispatch (P7): acompañamiento | 30 | 0,5 | Encargado, P5 y vos | enero, cuando la fije el encargado |
| 8 | Conocimiento del modelo de cuentas, con refutación (§6.1) | 50 | 1 | — | mar 5/01 |
| 9 | Guía .NET y ADR modelo (§6.2 y §6.3) | 60 | 1 | Paso 8 | jue 7/01 |

**Total nuevo:** unos 385 ktok, en nueve fases. Las fechas las fija INFRA según las cuentas: la A va justa hasta el jueves.

**Sobre tu tentativa:**
- **Paquete el mié 23/12:** no entra. Ese día ya están el diseño y el juicio del alta por chat, y la cuenta va justa. Propongo el lun 28/12, o el jue 24/12 si INFRA tiene lugar.
- **Tu revisión del 24 al 27/12:** con el paquete el 28/12, tu revisión iría del 28/12 al 3/01.
- **Preparar producción del 28 al 30/12:** sí para las correcciones, la versión y el ensayo. La puesta en producción misma va en enero: depende del encargado de implementación (runtime y ventana) y de tu presencia en el corte.
- **Traspaso a tu jefe el 4/01:** sí, si el paquete sale antes del 30/12.
- **Plantilla desde el 5/01:** sí.

## 8. Lo que necesito que decidas

Cada punto trae mi recomendación. Si no decís otra cosa, sigo con ella donde es técnica. Lo que es tuyo (autoridad, plata o algo que no se deshace) espera tu respuesta.

**D1. ¿Llevamos `main` a la producción de prueba en enero, con el corte del modelo de cuentas?**
Recomendado: sí, después del ensayo con la copia (P3) y con la escena actualizada (P4).
Respuesta del PO:

**D2. ¿Con qué IA arranca la producción de PushDispatch?**
Recomendado: con la IA apagada. Se enciende cuando haya un servidor de modelos alcanzable desde el servidor de la empresa: my-ai, si se publica para la empresa, u otro que elijas.
Respuesta del PO:

**D3. En producción, ¿el panel del proveedor de IA se puede editar o queda de sólo lectura?**
Te lo pregunté el 18/12 y sigue abierto. Recomendado: que se pueda editar, sólo por el raíz, con la confirmación de qué datos viajan.
Respuesta del PO:

**D4. Geometría: ¿se enciende la IA para los alumnos?**
Recomendado: dejarla apagada hasta la revisión de pistas con vos del 6/01, y después encenderla con my-ai, empezando por las pistas generales, que no usan el modelo.
Respuesta del PO:

**D5. ¿Quién da la copia de la base de producción de prueba para el ensayo, y cuándo?**
Recomendado: el encargado de implementación, una copia de respaldo (que no interrumpe el servicio), antes del mié 30/12.
Respuesta del PO:

**D6. La especificación del panel de control del FUT, ¿la hace la sesión del FUT o esta sesión?**
Recomendado: la sesión dueña del FUT, con el conocimiento de §6.1; yo la reviso.
Respuesta del PO:

**D7. ¿Dónde querés el paquete?**
Recomendado: en `docs/00_recorrido/` del repositorio de PushDispatch, que es privado. Tu jefe lo lee junto al código.
Respuesta del PO:

## 9. Seguimiento

- **Mi-Claudia:** te presenta D1 a D7. La firma del ADR-14016 (G3) ya te la preguntó.
- **INFRA:** las fases de §7 quedaron dadas de alta el 21/12, sin fecha: los pasos 1 a 9 son las fases 2166 a 2174, en ese orden. INFRA fija las fechas el mar 22/12 a las 08:00.
- **Esta sesión:** cuando lleguen tus respuestas, ajusto las fases afectadas y te aviso por Mi-Claudia.
