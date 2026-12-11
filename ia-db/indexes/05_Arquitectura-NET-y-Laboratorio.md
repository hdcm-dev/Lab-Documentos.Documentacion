# 05 · Arquitectura .NET y laboratorio

> **Propósito:** destilar la guía de arquitectura .NET por capas, su laboratorio reproducible (`lab.sh`, variantes, solución final), el taller interactivo de La Estancia y las dos guías hermanas (microservicios, manejo de archivos), para que un agente pueda responder qué estructura conviene a un problema .NET, cómo se comprobó cada afirmación y qué archivo abrir para el detalle.
> **Fuente primaria:** `Guides/Dot-NET-Arquitectura-Guide/` (164 archivos de texto, 13 348 líneas, contando `Actividad-3`, que el inventario automático no levantó; ver §7.1).
> **Vigencia:** ia-db 3.0 · Lab-Documentos main ed622b1 (2026-12-09) · generado 2026-12-10.
> **Cómo citar:** rutas relativas a la raíz del repo; `#Lx-Ly` son líneas de ed622b1.

Abreviaturas usadas sólo en tablas y árboles: **B** = `Guides/Dot-NET-Arquitectura-Guide`; **L** = `B/Examples/Dot-NET-Arquitectura-Lab`. En las citas entre comillas invertidas la ruta va siempre completa.

---

## §1 En una pantalla

- **Qué es.** Una guía de estudio y de criterios (v2.5.0, `status: vigente`) que construye capa por capa una solución .NET 10 según la regla de dependencia de Clean Architecture, comprueba cada concepto con comandos reales y termina en criterios para elegir cuánta estructura necesita un problema (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L1-L20`).
- **Rasgo distintivo.** Cada bloque lleva una **marca de procedencia**: salida registrada (captura `Lnn`/`Vnn`), compilado, compilado sin captura, fragmento ilustrativo, criterio de esta guía o cita bibliográfica (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L81-L95`).
- **Problema conductor.** Una tienda con una sola *Business Rule* inicial (el precio no puede ser cero ni negativo) y cuatro escenarios E-A…E-D (§0.4); el mapa del §9.1 suma E-E (aplicación local sin servidor) y la API con clientes no .NET (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L66-L79`, `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2462-L2472`).
- **Tesis en una línea.** «Cada capa y cada clase se agrega cuando aparece la señal que la justifica, y el compilador —no la convención— hace cumplir las que se agregaron» (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2634-L2638`).
- **Laboratorio.** `lab.sh` corre 25 pasos (L00–L24) en `mcr.microsoft.com/dotnet/sdk:10.0`, guarda 33 capturas y regenera `MyProject/`; `variantes.sh` corre V01–V09 sobre tres programas aparte (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2640-L2691`).
- **Banco de pruebas.** La guía interactiva (v0.4.0, `en construcción`) y el taller `Interactive-Activities/` llevan la guía a un caso real de cátedra (la estancia «La Ana») y le devuelven hallazgos (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquiectura-Interactive-Guide.md#L1-L22`).
- **Guías hermanas sin frontmatter.** `Microservicios-Guide.md` (plataforma multi-tenant con microservicios, gateway, auth y frontends) y `Manejo-Archivos-Guide.md` (archivos, multimedia, video, firma) son de otro registro: catálogo de patrones y tablas de selección, sin laboratorio ni marcas de procedencia (`Guides/Dot-NET-Arquitectura-Guide/Microservicios-Guide.md#L1-L57`, `Guides/Dot-NET-Arquitectura-Guide/Manejo-Archivos-Guide.md#L1-L58`).
- **Exercices/.** Carpeta de práctica del usuario: dos archivos (ver §5.6).

---

## §2 Inventario

### §2.1 Árbol con cantidades

| Ruta | Archivos | Líneas | Qué es |
| --- | ---: | ---: | --- |
| `B/Dot-NET-Arquitectura-Guide.md` | 1 | 2 944 | Guía principal v2.5.0 |
| `B/Dot-NET-Arquiectura-Interactive-Guide.md` | 1 | 814 | Guía interactiva La Estancia v0.4.0 (nombre con «Arquiectura») |
| `B/Microservicios-Guide.md` | 1 | 717 | Microservicios y estrategias de frontend |
| `B/Manejo-Archivos-Guide.md` | 1 | 913 | Archivos, multimedia, video, compresión y firma |
| `L/lab.sh` | 1 | 842 | Guion del laboratorio L00–L24 |
| `L/capturas/` | 33 | 1 006 | Salidas literales L00–L24 |
| `L/Conceptos-DI/` (Paso0–Paso2) | 6 | 108 | Tres consolas sobre inyección de dependencias |
| `L/MyProject/` | 37 | 586 | Solución final (8 proyectos) |
| `L/Variantes/ProductoSinPrecio/` | 6 | 96 | V01 |
| `L/Variantes/Pedidos/` | 19 | 438 | V02–V03 |
| `L/Variantes/FabricaYResultado/` | 14 | 829 | V04–V09 |
| `L/Variantes/capturas/` | 11 | 298 | Salidas V01–V09 |
| `L/Variantes/variantes.sh` + `global.json` | 2 | 49 | Guion de variantes |
| `B/Interactive-Activities/README.md` | 1 | 262 | Taller «del requerimiento a la arquitectura» |
| `B/Interactive-Activities/Actividades/` | 4 (+1) | 1 257 (+190) | Actividades 1, 2, 4 y README; la 3 va aparte (ver §7.1) |
| `B/Interactive-Activities/Contextos/` | 3 | 444 | Cómo retomar la sesión |
| `B/Interactive-Activities/LaEstancia/` | 19 | 207 | Esqueleto Web API del taller |
| `B/Interactive-Activities/Mis-Apuntes-Borradores/` | 1 | 1 337 | Notas de trabajo |
| `B/Exercices/` | 2 | 11 | Práctica del usuario |
| **Total** | **164** | **13 348** | 163 / 13 158 según el inventario, + Actividad-3 |

### §2.2 Historia

| Commit | Fecha | Qué hizo |
| --- | --- | --- |
| `203ebd7` | 2026-09-20 | Renombra `Guides/Arquitectura` → `Guides/Dot-NET-Arquitectura-Guide` |
| `49ab895` | 2026-09-20 | v2.2.0: fábricas, guards y values; rechazo por excepción o por resultado, con medición |
| `2dac64a` | 2026-09-21 | v2.3.0: procedencia, *Invariant* con tres condiciones, cuatro materializadores |
| `66fadfe` | 2026-09-21 | v2.4.0: citas explicadas, deuda de V06 saldada |
| `374afe9` | 2026-09-26 | v2.5.0: jerarquías de tipos y taller de La Estancia |
| `34ecbef` | 2026-09-28 | Estructura del taller y consignas de las cuatro actividades |
| `68902e4` | 2026-10-11 | Último commit que toca el dominio (mensaje «.») |

Las entradas del CHANGELOG del repo para la guía llegan hasta v2.4.0 (`CHANGELOG.md#L528-L554`); el traslado del laboratorio a `Examples/` está en `CHANGELOG.md#L627-L654`.

---

## §3 Mapa de la estructura interna

### §3.1 Guía principal: qué responde cada capítulo

| § | Tema | Pregunta que responde | Líneas |
| --- | --- | --- | --- |
| 0 | Cómo usarla | Alcance, dos lecturas (recorrido §1→§9 o consulta desde §9.1), problema conductor, marcas, entorno L00 | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L45-L118` |
| 1 | Solución, proyecto, referencia, paquete | ¿Por qué una referencia es una flecha? ¿Alcanza un `using`? ¿Qué pasa con un ciclo? (L01–L05) | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L120-L246` |
| 2 | Regla de dependencia | Clean Architecture, inversión, DI, *composition root*; capas (L06–L08) | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L247-L534` |
| 3 | Domain | *Entity*, *Value Object*, *Business Rule*, *Invariant*, *Precondition*; lanzar o devolver; jerarquías (L09–L10, V01, V04–V08) | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L535-L1024` |
| 4 | Application | *Use Case* → Command + Handler, *Repository*, pruebas sin base, CQRS, MediatR, dos *Entities* (L11–L12, V02) | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L1025-L1596` |
| 5 | Infrastructure y WebAPI | API en memoria, cambio a EF Core, mapeo, `SaveChanges`, errores a HTTP (L13–L21, V03, V05, V07, V09) | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L1597-L1959` |
| 6 | Clientes | Servicio de API, DTOs compartidos, Blazor en servidor (L22) | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L1960-L2106` |
| 7 | Cada objeto responde una pregunta | Entity, VO, Command/Query, Response DTO, ViewModel, Form model, Persistence model; vocabulario | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2107-L2364` |
| 8 | Estructura física y nombres | Árbol (L23), carpetas, referencias permitidas, idioma y sufijos, `Contracts` | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2365-L2457` |
| 9 | Del problema a la estructura | Mapa de entrada, escalera, sobreingeniería, adoptar paquetes (L24), ejercicios | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2458-L2639` |
| A–E | Anexos | Hoja de ruta del laboratorio, lista de verificación, versiones y licencias, glosario, referencias | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2640-L2944` |

Cada capítulo de las Partes I y II sigue un orden fijo: prerrequisitos, definiciones, decisiones como pregunta con la respuesta primero en negrita, ejemplos ✅/❌ y pregunta de cierre (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L57-L64`). Los pasos con ⚠ en el Anexo A son para **predecir antes de ejecutar**.

**Marcas de procedencia: cómo leer un bloque de la guía** (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L81-L95`):

| Marca | Qué garantiza |
| --- | --- |
| *Salida registrada: `capturas/Lnn-….txt`* | Extracto literal de una corrida real (las variantes, en `Variantes/capturas/Vnn-…`) |
| **[Compilado: `MyProject/…`]** | Extracto textual de un archivo que compiló con 0 advertencias |
| **[Compilado sin captura: `Conceptos-DI/…`]** | Compiló y corrió, pero ningún guion lo ejecuta ni hay salida versionada |
| **[Fragmento ilustrativo: motivo]** | No está en el código final (no se compiló, o se compiló para provocar un error y se borró) |
| **Criterio de esta guía** | Recomendación propia, no norma ni dato externo |
| [Autor, año] | Respaldada en el Anexo E; un mecanismo citado trae texto, implicancia y código |

Un agente que reutilice una afirmación debe conservar su marca: «criterio de esta guía» no es un dato medido.

### §3.2 Guía interactiva (La Estancia)

| § | Contenido | Líneas |
| --- | --- | --- |
| 0 | Qué es (banco de pruebas, no segunda guía), dos ejes, marcas | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquiectura-Interactive-Guide.md#L37-L101` |
| 1 | El problema: estancia «La Ana», modelo de dominio | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquiectura-Interactive-Guide.md#L102-L196` |
| 2 | Línea de base: la versión de escritorio y dónde vive cada una de las 18 reglas | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquiectura-Interactive-Guide.md#L197-L362` |
| 3 | Punto de partida: la solución `LaEstancia`, SQLite, cómo se corre | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquiectura-Interactive-Guide.md#L363-L528` |
| 4 | Hitos A0–A9 con el § de la guía que cada uno pone a prueba | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquiectura-Interactive-Guide.md#L529-L577` |
| 5 | Lo que la actividad le encontró a la guía (F-A…F-J) y preguntas abiertas (P-01…P-04) | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquiectura-Interactive-Guide.md#L578-L626` |
| 6 | Bitácora D-1…D-6 (agregados, raíz, crítica del método, literalismo) | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquiectura-Interactive-Guide.md#L627-L806` |
| 7 | Registro de cambios 0.1.0–0.4.0 | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquiectura-Interactive-Guide.md#L807-L814` |

### §3.3 Taller `Interactive-Activities/`

| Documento | Responde | Cita |
| --- | --- | --- |
| `README.md` | Qué es (un recorrido que se hace, cuatro actividades con entregable), organización, encuadre, hilo de las actividades, qué queda fuera | `Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/README.md#L1-L262` |
| Hilo de las actividades | 1 Reglas ↔ 2 Casos de uso → 3 Modelo de dominio → 4 Arquitectura; cada entregable audita al anterior | `Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/README.md#L115-L135` |
| `Actividades/Actividad-1-…` | Deducir reglas del enunciado en tres pasadas (términos, actos, reglas), con tablas | `Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/Actividades/Actividad-1-Deduciendo-Reglas-Negocios.md#L1-L921` |
| `Actividades/Actividad-2-…` | Deducir los casos de uso | `Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/Actividades/Actividad-2-Deducir-Los-Casos-De-Uso.md#L1-L175` |
| `Actividades/Actividad-3-Diseñar-…` | Diseñar el modelo de dominio (190 líneas): Entity o VO, dónde vive cada regla, agregado y raíz, jerarquías, fábricas; consigna en seis pasos y tabla de ubicación (nombre con «ñ», ver §7.1) | `Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/Actividades/Actividad-3-Diseñar-Modelo-De-Dominio.md`, l. 25–190 (sin ancla: ver §7.1); resumen en `Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/README.md#L178-L198` |
| `Actividades/Actividad-4-…` | Implementar la arquitectura | `Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/Actividades/Actividad-4-Implementar-La-Arquitectura.md#L1-L154` |
| `Actividades/README.md` | Metodología: persona que pregunta, agentes IA y mesa que revisan | `Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/Actividades/README.md#L1-L7` |
| `Contextos/Contexto.md` | Reconstrucción larga de la sesión (corte 2026-09-26) | `Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/Contextos/Contexto.md#L1-L335` |
| `Contextos/ParaRetomar.md` | Refresco corto: dónde quedó la Actividad 1 | `Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/Contextos/ParaRetomar.md#L1-L101` |
| `Mis-Apuntes-Borradores/Mis-Notas.md` | Notas de trabajo sin pulir (criterios de lectura del enunciado) | `Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/Mis-Apuntes-Borradores/Mis-Notas.md#L1-L1337` |

### §3.4 Guías hermanas

| Guía | Secciones | Para qué sirve |
| --- | --- | --- |
| Microservicios | 1 Glosario y principios · 2 Microservicios (scaffolding de 4 capas, comunicación, base por servicio) · 3 Auth (IdP, OAuth2 por cliente, multi-tenancy en JWT) · 4 API Gateway (YARP vs Ocelot) · 5 Configuración · 6 Patrones de frontend 1–5 · 7 Admin Portal · 8 Multi-cliente · 9 Despliegue · 10 Tablas de decisión · 11 Guía para agentes IA · 12 Casos de la industria · Apéndice monorepo | `Guides/Dot-NET-Arquitectura-Guide/Microservicios-Guide.md#L3-L57` |
| Manejo de archivos | 1 Archivos (patrón proveedor, Drive, FTP, S3, local, File Service, validación) · 2 Imágenes · 3 Video (codecs, HLS/WebRTC, FFmpeg) · 4 Compresión · 5 Firma, watermark, cadena de custodia, DRM · 6 Arquitectura integrada · 7 Glosario · 8 Tablas G1–G6 para agentes IA | `Guides/Dot-NET-Arquitectura-Guide/Manejo-Archivos-Guide.md#L5-L58` |

---

## §4 Conceptos y decisiones clave

### §4.1 Regla de dependencia y los cuatro círculos

| Círculo (Martin) | Proyecto | Contiene |
| --- | --- | --- |
| Entities | `MyProject.Domain` | Entities, Value Objects, reglas, interfaces de Repository |
| Use Cases | `MyProject.Application` | Use Cases, mensajes, modelos de lectura |
| Interface Adapters | `MyProject.Infrastructure`, controllers | Repositories, EF Core, controllers |
| Frameworks & Drivers | ASP.NET Core, EF Core, SQLite | Lo que se usa, no se escribe |

- El anidamiento expresa **dependencia, no ubicación**: los proyectos son hermanos en disco (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L251-L270`).
- **Apartamiento declarado:** la guía pone las interfaces de Repository en `Domain`, aunque Martin las ubica en *Use Cases*; lo hace a sabiendas (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L269-L269`).
- Inyectar no es invertir: registrar una clase concreta en el contenedor sigue nombrando el detalle; regla, inversión e inyección responden preguntas distintas y cada una puede estar sin las otras (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L403-L409`; el recorrido en tres pasos, `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L297-L402`).
- Las referencias de proyecto son **transitivas**: la WebAPI ve `Domain` a través de `Application`, y en el laboratorio es deseado; `DisableTransitiveProjectReferences` lo corta, pero no se ejercitó (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2407-L2407`).
- Partir en proyectos convierte la regla en **error de compilación**; una carpeta no restringe nada (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L411-L424`, `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2403-L2408`).
- Qué se gana y qué se paga: pruebas sin base, almacenamiento intercambiable y errores de diseño detectados, contra más proyectos y más traducciones (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L469-L480`).

### §4.2 Referencias permitidas entre proyectos

Es la **única fuente** de la regla dentro de la guía (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2409-L2425`):

| Proyecto | Puede referenciar | No puede |
| --- | --- | --- |
| `Domain` | nada | todo |
| `Application` | `Domain` | `Infrastructure`, `WebAPI`, `Contracts` (salvo apartamiento ¹), clientes |
| `Infrastructure` | `Domain`, `Application` | `WebAPI`, `Contracts`, clientes |
| `WebAPI` | `Application`, `Infrastructure` (sólo el contenedor), `Contracts` | clientes |
| `Contracts` | nada | todo |
| Cliente remoto | `Contracts` | todo el backend |
| Cliente en el mismo proceso, único (Blazor en servidor) | `Application` | `Infrastructure` |

¹ Si la API es la única puerta, los Use Cases pueden devolver tipos de `Contracts`. **Ningún cliente referencia `Infrastructure`.**

### §4.3 Domain: reglas, invariantes y rechazo

| Decisión | Respuesta de la guía | Cita |
| --- | --- | --- |
| ¿Cómo se reconoce una *Business Rule*? | Prueba del papel y preguntas del §3.2 | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L556-L583` |
| ¿Por qué el precio no tiene setter público? | Setter privado: CS0200 protege la *Invariant* (L10) | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L680-L708` |
| ¿Dónde vive una regla? | *Invariant*, *Precondition* o restricción sobre varias instancias, cada una en su objeto | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L715-L780` |
| ¿Vale siempre o sólo antes de una acción? | Producto sin precio que se registra pero no se vende (V01) | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L781-L855` |
| ¿Lanzar o devolver? | Esperable por la entrada → resultado; defecto del llamador → excepción; cuatro preguntas (V04, V06). Criterio propio sobre Fowler | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L856-L909` |
| ¿Jerarquía de tipos? | Sólo si los subtipos difieren en comportamiento que el negocio nombra y se cumple la sustitución (Liskov); si el objeto cambia de variante, composición | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L910-L990` |
| ¿Conjunto cerrado? | `enum` admite valores no declarados; *Value Object* con fábrica no (V08) | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L991-L1018` |

Medida registrada en V06 (Release, un millón de rechazos): 4 559,2 ms en total y 296,0 B por rechazo lanzando, contra 30,8 ms y 0,0 B devolviendo (factor 148x); un millón de altas válidas cuesta del mismo orden por los dos caminos (764,2 ms contra 848,1 ms). La propia guía acota: con un rechazo por petición (≈4,6 µs) el número no decide y la elección es de diseño; del otro lado, descartar un `DomainResult` compila sin aviso (V04: `CA1806/IDE0058 = 0`) (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L904-L904`, `Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/Variantes/capturas/V06-rechazos.txt#L19-L22`). La cifra vale para esa variante y ese equipo; no se traslada.

### §4.4 Application e Infrastructure

| Decisión | Respuesta | Cita |
| --- | --- | --- |
| Use Case → Command + Handler | Un Handler por intención; nombres Command/Query | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L1042-L1106` |
| ¿Es CQRS? | Separación de mensajes, no de modelos ni bases | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L1355-L1366` |
| ¿Hace falta MediatR? | No: el contenedor inyecta el Handler; lo común se resuelve con un *Decorator* | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L1367-L1372` |
| Un Use Case con dos Entities | `RegistrarPedido` con `AppDbContext` como *Unit of Work* (V02) | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L1373-L1527` |
| ¿Cuándo `SaveChanges` sube al Handler? | Cuando un Use Case modifica más de un *Aggregate*, o más de una instancia, que deben guardarse juntos; con una sola escritura puede confirmar el Repository (criterio de la guía) | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L1528-L1581` |
| ¿Se cambia el almacenamiento sin tocar Domain? | Sí: el SHA-256 de `Domain.dll` no cambia al pasar a EF Core (L16) | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L1713-L1728` |
| ¿La Entity mapea la base? | Constructor privado + setters privados alcanzan a EF Core; jerarquías se declaran dos veces (TPH) | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L1729-L1796` |
| ¿Dónde se confirma la escritura? | Sin `SaveChangesAsync`, 201 y lista vacía (L18); con `AsNoTracking`, 0 filas (V03) | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L1797-L1881` |
| ¿Qué devuelve la API ante una regla rota? | JSON mal formado: 400 automático; regla sin traducir: 500; con `DomainExceptionHandler`: 400 *ProblemDetails* (L19–L21) | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L1882-L1953` |

### §4.5 Objetos y la pregunta que responde cada uno

| Objeto | Pregunta | Dónde vive | Existe sólo si… |
| --- | --- | --- | --- |
| Entity (`Producto`) | ¿Qué es verdad en el negocio? | Domain | hay reglas que proteger |
| Value Object (`Dinero`) | ¿Qué valor tiene sentido por sí mismo? | Domain | el valor tiene reglas propias |
| Command / Query | ¿Qué quiere hacer el usuario? | Application | hay un Use Case que orquestar |
| Response DTO | ¿Qué se le promete al consumidor? | Contracts | hay una API consumida por otro proceso |
| ViewModel | ¿Qué muestra esta pantalla? | Cliente | la pantalla muestra algo distinto de lo que recibe |
| Form model | ¿Qué edita el usuario? | Cliente | hay un formulario con enlace de datos |
| Persistence model | ¿Qué forma tiene la tabla? | Infrastructure | el esquema no se adapta a la Entity (E-C) |
| Jerarquía de tipos | ¿Qué varía según el tipo? | Domain | forma de una Entity o VO, no un objeto más |

Fuente: `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2113-L2127`. La traducción del vocabulario habitual (DTO, modelo, entidad) al de la guía está en `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2268-L2341`.

### §4.6 Nombres: patrón en inglés, negocio en español

`CrearProductoCommand`, `IProductoRepository.AddAsync`, `ObtenerProductosQuery` cumplen; `ProductRepository` (negocio traducido) e `IProductoRepositorio.Agregar` (patrón traducido) no (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2426-L2445`). El idioma por planos y el nombrado de tipos en la guía de organización de código están en el 03 (ver 03); la guía de nomenclatura de Lab-E2E, en el 07 (ver 07).

### §4.7 Del problema a la estructura

| Escenario | Estructura de partida | Señal para subir |
| --- | --- | --- |
| E-A Blazor en servidor, CRUD con pocas reglas | Un proyecto: página → servicio → EF Core | Segundo cliente, o una regla que se repite |
| E-B API con clientes .NET remotos | 4 proyectos de backend + `Contracts` + clientes | — |
| API con clientes no .NET | E-B sin `Contracts`: el contrato es el OpenAPI | Aparece el primer cliente .NET |
| E-C base heredada de esquema fijo | E-A o E-B + persistence model | — |
| E-D reglas ricas y repetidas | Domain + Application aunque haya un solo cliente | — |
| E-E app de escritorio o móvil sin servidor | Un proyecto: pantalla → modelo; almacenamiento en archivo o base local | Aparece un segundo consumidor de las mismas reglas (otra máquina, un proceso por lotes…) |

Fuente: `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2462-L2472`.

**Escalera** (criterio propio sobre Fowler 2002 y Martin 2012): 1 un proyecto → (una regla se repite o hay que probarla) → 2 término medio (Entity + form model) → (reglas ricas, E-D) → 3 Domain + Application → (segundo cliente, E-B) → 4 + WebAPI + Contracts; cada flecha es una señal observable, no una fecha; los peldaños cuentan piezas, no tecnología (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2473-L2485`).

**Sobreingeniería** cuando una capa sólo reenvía, un mapeo copia campos entre clases que cambian juntas o se agrega un Repository sobre EF Core «por las dudas» (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2486-L2499`). La escalera en código, con un ABM de personas sobre SQLite, está en `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2531-L2611`; tres ejercicios de transferencia (turnos de consultorio y otros) en `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2612-L2633`.

### §4.8 Adoptar una versión o un paquete

Cinco preguntas antes de la primera línea que dependa del paquete: soporte, licencia, vulnerabilidades, alternativa nativa y costo de salida. Se elige la LTS vigente. La guía **no adopta** AutoMapper ni MediatR (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2500-L2526`).

| Componente | Dato registrado (consultado el 2026-09-18) |
| --- | --- |
| .NET 10 | LTS, soporte hasta 2028-11-14 |
| .NET 9 / .NET 8 | STS / LTS, soporte hasta 2026-11-10 |
| AutoMapper | 14.0.0 última MIT; desde 15.0.0 RPL-1.5 o comercial; GHSA-rvv3-g6hj-g44x (alta) en < 15.1.1 y 16.0.0–16.1.0 |
| MediatR | 12.5.0 Apache-2.0; desde 13.0.0 RPL-1.5 o comercial |
| Licencia comunitaria Lucky Penny (v2.0) | Gratis para personas y organizaciones con < USD 5 M de ingresos anuales y < USD 10 M de capital externo; no para gobierno ni software institucional de universidades; sí para uso educativo (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2724-L2724`) |
| Dapper | 2.1.86, Apache-2.0; único paquete de terceros del laboratorio (V09) |
| Refit | MIT; < 7.2.22 con vulnerabilidad crítica |

Fuente: `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2711-L2729`. Son datos volátiles que la propia guía pide volver a verificar; este índice no los contrastó con Microsoft, NuGet ni GitHub (sin verificar; ver §7.5).

### §4.9 Lista de verificación para una solución nueva

Doce preguntas (más de una aplicación con los mismos datos, reglas ricas, base heredada, consumidores .NET, capas que sólo reenvían, LTS en `global.json`, paquetes evaluados, clientes que referencian `Infrastructure`, prueba vista fallar, lanzar o devolver, catálogo de códigos de rechazo, camino de materialización) en `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2692-L2710`.

### §4.10 Microservicios: decisiones propias de esa guía

| Tema | Posición | Cita |
| --- | --- | --- |
| Principios | Autonomía de equipo, base por servicio, *smart endpoints, dumb pipes*, *design for failure*, arquitectura evolutiva | `Guides/Dot-NET-Arquitectura-Guide/Microservicios-Guide.md#L91-L106` |
| Cuándo no usarla | Producto chico con 1–3 personas, MVP, dominio cohesivo | `Guides/Dot-NET-Arquitectura-Guide/Microservicios-Guide.md#L109-L136` |
| Scaffolding por servicio | 4 capas con `Validators/` (FluentValidation), `Mappings/` (AutoMapper), `Behaviors/` (MediatR) | `Guides/Dot-NET-Arquitectura-Guide/Microservicios-Guide.md#L137-L189` |
| Comunicación | REST vía gateway, gRPC interno, eventos (RabbitMQ + MassTransit), *outbox* | `Guides/Dot-NET-Arquitectura-Guide/Microservicios-Guide.md#L209-L217` |
| Gateway | YARP recomendado para .NET; Ocelot no para proyectos nuevos | `Guides/Dot-NET-Arquitectura-Guide/Microservicios-Guide.md#L286-L299` |
| Frontend | Monolito modular con RCL como punto de partida; micro-frontends cuando los equipos lo pidan | `Guides/Dot-NET-Arquitectura-Guide/Microservicios-Guide.md#L533-L543` |
| Madurez | MVP → Producto → Escala → Plataforma, por tamaño de equipo | `Guides/Dot-NET-Arquitectura-Guide/Microservicios-Guide.md#L557-L569` |

La autenticación (OAuth2 por tipo de cliente, multi-tenancy en el JWT) está en `Guides/Dot-NET-Arquitectura-Guide/Microservicios-Guide.md#L228-L270`; la seguridad general del repo va en el 11 (ver 11).

### §4.11 Manejo de archivos: decisiones propias

| Tema | Posición | Cita |
| --- | --- | --- |
| Principios | Abstracción de proveedor (`IFileStorage`), File Service centralizado, archivo con ID y hash SHA-256, URLs firmadas de 5–60 min, aislamiento por tenant en el prefijo | `Guides/Dot-NET-Arquitectura-Guide/Manejo-Archivos-Guide.md#L61-L73` |
| Proveedor por escenario | S3/Azure Blob en nube, MinIO en desarrollo, disco + NAS en IIS, FTP/SFTP para legado, Glacier para archivo | `Guides/Dot-NET-Arquitectura-Guide/Manejo-Archivos-Guide.md#L850-L861` |
| Video por escenario | HLS para VOD, MP4 directo en chat, WebRTC en vivo, RTSP → HLS para cámaras IP | `Guides/Dot-NET-Arquitectura-Guide/Manejo-Archivos-Guide.md#L862-L872` |
| Upload resumible | Protocolo tus para videos grandes; `tusdotnet` en el backend aparece en las tablas para agentes | `Guides/Dot-NET-Arquitectura-Guide/Manejo-Archivos-Guide.md#L437-L439`, `Guides/Dot-NET-Arquitectura-Guide/Manejo-Archivos-Guide.md#L842-L848` |
| Firma e integridad | Firma de documentos, firma de video, watermarking, cadena de custodia, DRM | `Guides/Dot-NET-Arquitectura-Guide/Manejo-Archivos-Guide.md#L592-L686` |

La implementación de tus en el repo está en el 15 (ver 15).

---

## §5 Laboratorios y ejemplos: cómo se usan

### §5.1 `lab.sh` (L00–L24)

- **Ejecución** (encabezado del guion), desde `Examples/Dot-NET-Arquitectura-Lab/`: `docker run --rm --user "$(id -u):$(id -g)" -e IMAGEN=... -e DIGEST=... -v "$PWD":/lab -w /lab mcr.microsoft.com/dotnet/sdk:10.0 bash lab.sh`. Produce `capturas/Lnn-*.txt`, `aserciones.log` y `MyProject/` sin `bin/obj` (`Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/lab.sh#L1-L16`). La solución se arma en `/tmp/work` dentro del contenedor y la API de prueba escucha en `http://127.0.0.1:5180`.
- **Fuente de verdad:** `lab.sh` borra `capturas/` y `MyProject/` al empezar y copia la solución al cerrar (`Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/lab.sh#L836-L842`); el árbol versionado es su resultado. `aserciones.log` no se versiona: el `*.log` del `.gitignore` raíz lo excluye (`.gitignore#L123-L123`).
- **Entorno registrado:** SDK 10.0.400, imagen por etiqueta con digest anotado, fecha 2026-09-18 (`Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/capturas/L00-entorno.txt#L1-L7`); runtime 10.0.11 (`Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/capturas/L00-entorno.txt#L27-L28`).
- **SDK más viejo:** `MyProject/global.json` fija 10.0.400 con `latestFeature`; con un SDK 10.0.1xx–3xx hay que editar `version` antes de compilar (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L116-L116`).
- **Qué cambia entre equipos:** rutas, `Guid`, fechas, duraciones, huella de L16 y parche del SDK; lo que no cambia (códigos de error, HTTP y de salida) es lo que verifica `aserciones.log`, que incluye **una aserción que falla a propósito** para demostrar que el mecanismo detecta (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2674-L2674`).
- **No construido a propósito:** un segundo ABM compilado para §9.6 y un cliente con `IProductoApiService` y modelos de pantalla (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2672-L2672`).
- **Red:** L24 instala AutoMapper 14.0.0, corre `dotnet list package --vulnerable` y baja los `.nuspec` de AutoMapper 14/15 y MediatR 12.5/13 desde nuget.org (`Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/lab.sh#L826-L835`).

| Paso | Confirma | Paso | Confirma |
| --- | --- | --- | --- |
| L00 | SDK disponible | L13 | *Composition root* en marcha |
| L01 | La solución se crea como `.slnx` | L14 | POST → 201 con `Location` |
| L02 | La referencia es una flecha | L15 | El contrato filtra `Activo`; 404 si no existe |
| L03 ⚠ | `using` sin referencia: CS0234/CS0246 | L16 | `Domain.dll` idéntico tras agregar EF Core |
| L04 ⚠ | Ciclo: se agrega con código 0, MSB4006 al compilar | L17 | Mismo contrato; `Infrastructure` sólo en `Program.cs` |
| L05 | Quitar con carpeta avisa y devuelve 0; con `.csproj`, quita | L18 ⚠ | Sin `SaveChanges`: 201 y lista vacía |
| L06 | Nada impide mezclar en un proyecto | L19 ⚠ | JSON mal formado: 400 automático |
| L07 ⚠ | Separar hace cumplir la regla | L20 ⚠ | Regla sin traducir: 500 |
| L08 | `Domain` sin referencias | L21 | 400 con *ProblemDetails* |
| L09 | `Domain` compila solo | L22 | Cliente remoto con `Contracts` |
| L10 ⚠ | CS0200: setter privado | L23 | Estructura física |
| L11 | Regla probada sin base ni HTTP | L24 | Evaluar una dependencia |
| L12 ⚠ | Las pruebas detectan la regresión | | |

Tabla completa con comandos: `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2644-L2671`.

### §5.2 `MyProject/`: la solución final

| Proyecto | Archivos clave | Cita |
| --- | --- | --- |
| Domain | `Producto` (fábrica + setter privado), `Dinero`, `DomainException`, `IProductoRepository` | `Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/MyProject/src/Backend/MyProject.Domain/Productos/Producto.cs#L1-L26` |
| Application | Handlers de crear, listar y obtener por id | `Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/MyProject/src/Backend/MyProject.Application/Productos/Commands/CrearProducto/CrearProductoHandler.cs#L1-L17` |
| Infrastructure | `AppDbContext`, configuración EF Core, repositorio, `AddInfrastructure` | `Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/MyProject/src/Backend/MyProject.Infrastructure/DependencyInjection.cs#L1-L24` |
| WebAPI | *Composition root* con SQLite por defecto | `Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/MyProject/src/Backend/MyProject.WebAPI/Program.cs#L1-L32` |
| WebAPI | `DomainExceptionHandler` → 400 | `Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/MyProject/src/Backend/MyProject.WebAPI/ExceptionHandlers/DomainExceptionHandler.cs#L1-L31` |
| Contracts | `CrearProductoRequest`, `ProductoResponse` | `Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/MyProject/src/Contracts/MyProject.Contracts/ProductoResponse.cs#L1-L3` |
| ConsoleClient | Recibe la URL por argumento | `Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/MyProject/src/Clients/MyProject.ConsoleClient/Program.cs#L1-L13` |
| Tests | xUnit con repositorio falso, sin base | `Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/MyProject/tests/Backend/MyProject.Application.Tests/CrearProductoHandlerTests.cs#L1-L29` |

- Solución `.slnx` con 8 proyectos `net10.0`; `global.json` fija SDK 10.0.400 con `rollForward: latestFeature` (`Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/MyProject/global.json#L1-L6`).
- Paquetes: EF Core Sqlite 10.0.12, AspNetCore.OpenApi 10.0.11; pruebas con xunit 2.9.3, xunit.runner.visualstudio 3.1.4, Microsoft.NET.Test.Sdk 17.14.1, coverlet 6.0.4 (`Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/MyProject/tests/Backend/MyProject.Application.Tests/MyProject.Application.Tests.csproj#L11-L14`).
- Sin README propio: los comandos viven en `lab.sh` y en el Anexo A.

### §5.3 `Conceptos-DI/` (Paso0–Paso2)

Tres consolas que llevan de una clase que crea su dependencia (Paso0) a la inversión (Paso1) y al contenedor `ServiceCollection` (Paso2, con `Microsoft.Extensions.DependencyInjection` 10.0.12). Se corren con `dotnet run` en cada carpeta; ningún guion las ejecuta y no tienen captura (marca «Compilado sin captura») (`Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/Conceptos-DI/Paso2/Program.cs#L1-L33`, `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L87-L87`, `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L299-L299`).

### §5.4 `Variantes/` (V01–V09)

| Variante | Pasos | Muestra | Cita |
| --- | --- | --- | --- |
| `ProductoSinPrecio` | V01 | *Precondition* «para vender» sin romper la *Invariant* | `Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/Variantes/ProductoSinPrecio/Domain/Productos/Producto.cs#L1-L40` |
| `Pedidos` | V02, V03 | Agregado `Pedido` + `ItemPedido`, `IUnitOfWork`, seguimiento vs `AsNoTracking` | `Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/Variantes/Pedidos/Demo/Program.cs#L1-L113` |
| `FabricaYResultado` | V04–V09 | Lanzar vs devolver, ciclo EF Core, sin constructor, `enum` vs VO, cuatro materializadores (EF, Dapper, serializador) | `Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/Variantes/FabricaYResultado/Demo/Program.cs#L15-L21` |

- Se corren con `variantes.sh` en el mismo contenedor, montadas en `/variantes`; el guion borra `capturas/` al empezar y `bin/obj` al terminar (`Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/Variantes/variantes.sh#L1-L12`).
- El escenario de `FabricaYResultado/Demo` se elige por argumento; por defecto, `ciclo`.
- `Pedidos/Domain` referencia `ProductoSinPrecio/Domain`: las dos variantes no se mueven por separado (`Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/Variantes/Pedidos/Domain/Pedidos.Domain.csproj#L12-L12`).
- Hoja de ruta V01–V09: `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2676-L2689`.

### §5.5 `Interactive-Activities/LaEstancia/`

Esqueleto de Web API `net10.0` con OpenAPI y Scalar: sólo existe `LaEstancia.WebAPI`, con 11 archivos de dominio en `Domain/{Actividades,Campos,Estancias}` (`Actividad` abstracta, `Agricola`, `Ganadera`, `Cria`, `ReCria`, `Invernada`, `Estancia`, `Casco`, `Puesto`, `Campo`, `Parcela`). **En el código no hay herencia declarada:** las seis clases de actividades están vacías y sin `:` base; la jerarquía `ActividadProductiva` → `Agricola`/`Ganadera` → `Cria`/`Recria`/`Invernada` es la del modelo de la guía interactiva (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquiectura-Interactive-Guide.md#L116-L181`), todavía no escrita; ver §7.6. `Program.cs` deja comentados `AddApplication`, `AddInfrastructure` y los endpoints (`Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/LaEstancia/src/LaEstancia.WebAPI/Program.cs#L1-L34`). Puertos 5250/7111 en `launchSettings.json`; pruebas en `Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/LaEstancia/src/LaEstancia.WebAPI/LaEstancia.WebAPI.http#L1-L8`. Paquetes: OpenApi 10.0.11, Scalar.AspNetCore 2.17.9, EF Core Sqlite y Design 10.0.12 (`Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/LaEstancia/src/LaEstancia.WebAPI/LaEstancia.WebAPI.csproj#L10-L13`).

Hitos que la actividad propone sobre ese esqueleto (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquiectura-Interactive-Guide.md#L553-L569`):

| Hito | Qué se hace | Verificación |
| --- | --- | --- |
| A0 | Medir la línea de base (dónde vive cada regla) | `grep` sobre el escritorio |
| A1 | Exponer el modelo dado tal cual por HTTP | Mismos números que el escritorio |
| A2 | Del índice al identificador | Dos peticiones con un alta en el medio |
| A3 | Nace `Application` con RN-09, RN-10, RN-14 | `dotnet test` sin HTTP ni base |
| A4 | `Domain` aparte | CS0234 con `using` sin referencia |
| A5 | Cierre polimórfico y contrato con subtipos | `grep ' is Agricola'` vacío |
| A6 | `double` → VO de dinero | Los totales difieren |
| A7 | Persistir la jerarquía con EF Core | SHA-256 de `Domain.dll` idéntico |
| A8 | `Contracts` + cliente | El cliente sólo referencia `Contracts` |
| A9 | La Tarea 2 en los dos mundos | `git diff --stat` de las dos ramas |

Línea de base medida: de 18 reglas, 11 viven en el dominio, 3 duplicadas, 3 sólo en la vista y 1 sin implementar (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquiectura-Interactive-Guide.md#L284-L302`).

### §5.6 `Exercices/` (práctica del usuario)

| Archivo | Líneas | Contenido |
| --- | ---: | --- |
| `B/Exercices/README.md` | 3 | Consigna «1- Crear un proyecto» |
| `B/Exercices/Exercice1/Geometria/Domain/Entity/Rectangulo.cs` | 8 | Clase `Rectangulo` vacía (sin miembros) en el espacio `Geometria.Domain.Entity` |

Citas: `Guides/Dot-NET-Arquitectura-Guide/Exercices/README.md#L1-L3`, `Guides/Dot-NET-Arquitectura-Guide/Exercices/Exercice1/Geometria/Domain/Entity/Rectangulo.cs#L1-L8`. Sin `.csproj` ni `global.json`.

### §5.7 Configuración y CI del laboratorio

- Sin CI, Dockerfile ni docker-compose en el dominio: la verificación son los guiones y sus aserciones. Para la CI del repo, ver 00 §3.4.
- `global.json` iguales (10.0.400, `latestFeature`) en `MyProject`, `Variantes` y `LaEstancia`; `Conceptos-DI` y `Exercices` no tienen.
- `appsettings*.json` sin cadenas de conexión ni secretos; la cadena SQLite por defecto está en código (`Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/MyProject/src/Backend/MyProject.WebAPI/Program.cs#L15-L15`).

---

## §6 Relaciones con otros índices

| Índice | Relación |
| --- | --- |
| ver 03 | Organización y estilo de código .NET (`Guides/Arquitectura/Organizacion-Estilo-Patrones-Codigo/`): mismo tema desde la organización de soluciones; contrastar con §8.2 de esta guía (carpetas vs proyectos). Su `10-Arquitectura-de-Servicios/Microservicios.md` se solapa con `Microservicios-Guide.md`; ninguna de las dos enlaza a la otra |
| ver 04 | Diseño REST API: la WebAPI del laboratorio (201 con `Location`, 404, 400 *ProblemDetails*) aplica lo que allí se normaliza |
| ver 06 | La guía de metodología de entorno declara a esta guía en `related` (`Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md#L16-L16`) |
| ver 07 | `Nomenclatura-Convensiones-Arquitecture-Dot-Net.md` remite a esta guía con una ruta vieja (ver §7.3) |
| ver 08 | CI y DevOps: el laboratorio no tiene CI; corre en contenedor del SDK |
| ver 09 | La guía de IA Layer .NET declara a esta guía en `related` (`Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md#L19-L19`) |
| ver 10 | El taller se trabaja con agentes IA y mesa revisora (`Actividades/README.md`) |
| ver 11 | Seguridad: autenticación de la guía de microservicios; validación de archivos |
| ver 14 | Frontmatter: los valores fuera de vocabulario de estas guías (`origin: ai-assisted`, `status: en construcción`, `confidence` en texto libre). Las marcas de procedencia y el glosario (Anexo D) son propios de esta guía y se leen acá |
| ver 15 | Media-File y Tus: implementación del upload resumible que `Manejo-Archivos-Guide.md` recomienda |

---

## §7 Hallazgos del dominio

### §7.1 Archivo con «ñ» en el nombre: invisible para herramientas que leen git sin `-z`

`Actividades/Actividad-3-Diseñar-Modelo-De-Dominio.md` (190 líneas) lleva una «ñ» **precompuesta** (U+00F1, bytes `\303\261`; no es la forma descompuesta). Con la configuración por defecto (`core.quotepath`), `git ls-tree`/`git ls-files` imprimen esa ruta entre comillas y escapada (`"…/Actividad-3-Dise\303\261ar-Modelo-De-Dominio.md"`), y una herramienta que tome cada línea como ruta no la encuentra: por eso el inventario automático no la contó y el verificador de la ia-db no puede resolver una cita con ancla a ese archivo (comprobado el 2026-12-10). Para leerla, `git -c core.quotepath=false` o `-z`. Es el único nombre no ASCII del dominio.

### §7.2 La guía interactiva quedó atrás de la v2.5.0

- §5.1 de la interactiva mide 0 apariciones de «jerarqu», «herencia», «polimorf» y «Liskov» en 2 817 líneas de la guía (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquiectura-Interactive-Guide.md#L582-L603`). Medido hoy con `grep -ci`: 22, 1, 3 y 3 en 2 944 líneas; la v2.5.0 agregó §3.9 sobre jerarquías y el mapeo TPH (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L910-L990`, `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L1793-L1795`).
- Los hitos A5 y A7 siguen marcados «bloqueados a la espera de la mesa» por ese hueco, y F-A…F-J siguen «en mesa» (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquiectura-Interactive-Guide.md#L604-L615`). No hay registro de cambios posterior al 2026-09-25.
- §3.1 y §3.7 de la interactiva describen `src/Backend/LaEstancia.WebAPI` y un `LaEstancia.Infrastructure` vacío (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquiectura-Interactive-Guide.md#L365-L380`, `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquiectura-Interactive-Guide.md#L455-L528`), pero el árbol real es `Interactive-Activities/LaEstancia/src/LaEstancia.WebAPI` y la solución tiene un solo proyecto (`Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/LaEstancia/LaEstancia.slnx#L1-L5`). El comando de §3.7 (`cd Interactive-Activities` y `--project src/Backend/…`) no apunta al proyecto que existe (comprobado por ruta, sin ejecutar).
- §3.1 de la interactiva anuncia «dos paquetes, y nada más» (OpenApi y Scalar) en la WebAPI (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquiectura-Interactive-Guide.md#L388-L395`), pero el `.csproj` real trae cuatro: también EF Core Sqlite y Design 10.0.12 (`Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/LaEstancia/src/LaEstancia.WebAPI/LaEstancia.WebAPI.csproj#L10-L13`).
- Otros hallazgos «en mesa» parecen saldados por la v2.5.0 sin que la interactiva lo registre (lectura de este índice, no decisión de la mesa): F-D pedía un escalón para escritorio y el §9.1 ya tiene E-E; F-G pedía declarar el apartamiento de Martin y el §2.1 ya lo hace (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquiectura-Interactive-Guide.md#L608-L611`, `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2471-L2471`, `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L269-L269`).
- La guía principal no enlaza a la interactiva: la relación es de un solo sentido. En la guía, «Interactive» aparece 0 veces y «estancia» 1, en el ejercicio 3 de transferencia, sin remisión (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2624-L2624`).

### §7.3 Enlaces y rutas rotas

| Origen | Enlace | Problema |
| --- | --- | --- |
| `Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/Contextos/ParaRetomar.md#L14-L14` | `Actividad-1-Deduciendo-Reglas-Negocios.md` | El archivo está en `../Actividades/` |
| `Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/Contextos/ParaRetomar.md#L101-L101` | `Temas.md` | No existe en ningún lugar del repo |
| `Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/README.md#L25-L37` | `Apuntes-Borradores/` (árbol) | La carpeta real es `Mis-Apuntes-Borradores/` |
| `Guides/Testing/Lab-E2E.WebBlazor-Guides/Nomenclatura-Convensiones-Arquitecture-Dot-Net.md#L205-L205` | `Guides/Arquitectura/Dot-NET-Arquitectura-Guide.md` (con prefijo del espacio de trabajo) | Ruta anterior al renombre `203ebd7`; el archivo no existe ahí |
| `Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/Contextos/README.md#L1-L8` | Rutas absolutas del espacio de trabajo del autor | No resuelven dentro del repo |
| `Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/Contextos/Contexto.md#L78-L89` | `Interactive-Activities/docs/…` (cuaderno, notas, `Temas.md`) | `docs/` no existe: hoy son `Actividades/` y `Mis-Apuntes-Borradores/`; el temario quedó en el `README.md` del taller |
| `Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/Contextos/Contexto.md#L319-L324` | `dotnet build LaEstancia.slnx` desde `Interactive-Activities/` | El `.slnx` está en `Interactive-Activities/LaEstancia/` |
| `Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/LaEstancia/src/LaEstancia.WebAPI/Program.cs#L3-L6` | Capas «bajo src/Backend/» | La solución no tiene `src/Backend/` |

Las anclas internas (`#…`) de las cuatro guías (267 enlaces) resuelven todas contra sus encabezados y `<a id>` (script de este índice, 2026-12-10).

### §7.4 Choques entre la guía principal y la de microservicios

| Tema | Guía principal | Microservicios |
| --- | --- | --- |
| MediatR / AutoMapper | No los adopta: licencia dual desde 13.0/15.0 y vulnerabilidad alta en AutoMapper (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2500-L2526`) | Los pone en el scaffolding estándar de cada servicio (`Guides/Dot-NET-Arquitectura-Guide/Microservicios-Guide.md#L151-L158`) y en el flujo de ejemplo (`Guides/Dot-NET-Arquitectura-Guide/Microservicios-Guide.md#L190-L208`) |
| Separar por carpetas | Una carpeta no restringe nada (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2403-L2408`) | MVP como monolito modular «separación por carpetas» (`Guides/Dot-NET-Arquitectura-Guide/Microservicios-Guide.md#L557-L563`) |
| Nombres | Negocio en español, patrón en inglés | Ejemplos íntegros en inglés (`ChatRoom`, `SendMessageCommand`) |
| Procedencia | Frontmatter, versión, marcas y capturas | Sin frontmatter, sin versión ni fechas; cifras sin fuente (p. ej., equipos por etapa) |

La guía principal sí reconoce a la de microservicios como el lugar de ese tema (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L47-L51`), pero no advierte las diferencias de criterio.

### §7.5 Vigencia y consistencia menores

- **Datos volátiles vencidos según la propia guía:** el Anexo C (consultado el 2026-09-18) da fin de soporte de .NET 8 y .NET 9 el 2026-11-10, fecha ya pasada al generar este índice (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2711-L2719`).
- **CHANGELOG sin v2.5.0:** el frontmatter declara 2.5.0 (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L5-L10`), pero el último registro de la guía en el CHANGELOG es v2.4.0 (`CHANGELOG.md#L528-L554`; `grep -c '2\.5\.0' CHANGELOG.md` = 0); tampoco registra la guía interactiva ni el taller. Además, `last_review: 2026-09-24` es anterior al commit que trajo la v2.5.0 (`374afe9`, 2026-09-26).
- **Puertos:** el cliente de consola usa `http://127.0.0.1:5180` por defecto, el puerto de `lab.sh`; la WebAPI con su perfil escucha en 5073 (`Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/MyProject/src/Clients/MyProject.ConsoleClient/Program.cs#L5-L5`, `Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/MyProject/src/Backend/MyProject.WebAPI/Properties/launchSettings.json#L8-L8`). Con `dotnet run` directo hay que pasar la URL.
- **«Único paquete de terceros del árbol»:** el comentario de Dapper (`Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/Variantes/FabricaYResultado/Demo/FabricaYResultado.Demo.csproj#L10-L13`) choca con Scalar en LaEstancia y xunit/coverlet en las pruebas; el Anexo C lo acota a «del laboratorio».
- **Versiones de la misma familia desparejas:** OpenApi 10.0.11 frente a EF Core y DI 10.0.12.
- **Duplicados** (md5 iguales): `Paso0.csproj` = `Paso1.csproj`; `MyProject.Domain.csproj` = `MyProject.Contracts.csproj`; `FabricaYResultado.Domain.csproj` = `ProductoSinPrecio.Domain.csproj`. Hay **tres** `DomainException.cs` (MyProject 7 líneas, ProductoSinPrecio 6, FabricaYResultado 8), parecidos y no idénticos. Los csproj de las variantes fijan `RootNamespace` `MyProject.*` (`Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/Variantes/Pedidos/Domain/Pedidos.Domain.csproj#L7-L7`): comparten espacios de nombres con `MyProject`.
- **Nombre con falta:** `Dot-NET-Arquiectura-Interactive-Guide.md`; el resto del árbol dice «Arquitectura».

### §7.6 LaEstancia no compilaría tal como está, y lo dicen compilable

- Los archivos de dominio entraron en `34ecbef` (2026-09-28), después del corte de los contextos. Leídos (sin compilar; no se ejecutó nada): `Campo.cs` declara un constructor `static` con parámetros (`Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/LaEstancia/src/LaEstancia.WebAPI/Domain/Campos/Campo.cs#L13-L17`) y `Estancia.cs` un método `public static Create(...)` sin tipo de retorno que llama a un `AgregarCampo` inexistente (`Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/LaEstancia/src/LaEstancia.WebAPI/Domain/Estancias/Estancia.cs#L11-L16`); C# rechaza las dos formas. `Invernada.cs` declara la clase `Ivernada` (`Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/LaEstancia/src/LaEstancia.WebAPI/Domain/Actividades/Invernada.cs#L1-L5`).
- La interactiva («compila sin errores», 2026-09-24) y `Contexto.md` («compila», corte 2026-09-26) describen el esqueleto anterior (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquiectura-Interactive-Guide.md#L427-L433`, `Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/Contextos/Contexto.md#L286-L286`). Es trabajo en curso del autor del taller, no un defecto del laboratorio: no corregir (ver §7.7).

### §7.7 Qué es del autor y qué no se reescribe

- Del autor, según el propio taller: el cuaderno de la Actividad 1 y `Mis-Notas.md` (`Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/Contextos/Contexto.md#L74-L80`, `Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/Contextos/Contexto.md#L298-L299`); en la Actividad 1 sólo lo marcado **⟨M⟩** lo escribió la mesa de cierre (2026-10-03) (`Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/Actividades/Actividad-1-Deduciendo-Reglas-Negocios.md#L19-L30`). El dominio de `LaEstancia` lo escribe quien hace la actividad (`Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquiectura-Interactive-Guide.md#L445-L454`). `Exercices/` es práctica del usuario.
- `Contexto.md` y `ParaRetomar.md` quedaron en el corte del 2026-09-26, antes del cierre de la Actividad 1 del 2026-10-03: no describen el estado actual (`Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/Contextos/Contexto.md#L7-L7`, `Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/Contextos/ParaRetomar.md#L1-L1`).

---

## §8 Para la pregunta X, leé la fuente Y

| Pregunta | Fuente |
| --- | --- |
| ¿Qué garantiza cada bloque de la guía (marca de procedencia)? | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L81-L95` |
| ¿Necesito capas para mi caso? | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2462-L2499` |
| ¿Qué proyecto puede referenciar a cuál? | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2409-L2425` |
| ¿Qué es la regla de dependencia y el *composition root*? | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L251-L296` |
| ¿DI paso a paso, sin framework? | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L297-L410` |
| ¿Cómo distingo *Invariant* de *Precondition*? | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L715-L855` |
| ¿Excepción o resultado tipado? | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L856-L909` |
| ¿Herencia o composición? | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L910-L1018` |
| ¿Cómo pruebo una regla sin base de datos? | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L1260-L1331` |
| ¿MediatR sí o no? | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L1367-L1372` |
| ¿Repository sobre EF Core? ¿Quién llama a `SaveChanges`? | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L1797-L1881` |
| ¿Cómo mapea EF Core una Entity cerrada o una jerarquía? | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L1729-L1796` |
| ¿Cómo traduzco una regla rota a HTTP 400? | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L1882-L1953` |
| ¿DTO, ViewModel, Form model o Persistence model? | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2107-L2364` |
| ¿Cuándo nace `Contracts`? | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2446-L2451` |
| ¿Blazor en servidor puede llamar a Application? | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2058-L2069` |
| ¿Cómo evalúo un paquete o una versión de .NET? | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2500-L2526` |
| ¿Qué comando y qué captura corresponde a cada paso? | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2640-L2691` |
| ¿Qué controla antes de diseñar una solución nueva? | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquitectura-Guide.md#L2692-L2710` |
| ¿Cómo reproduzco el laboratorio? | `Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/lab.sh#L1-L16` |
| ¿Cómo se ve la solución terminada? | `Guides/Dot-NET-Arquitectura-Guide/Examples/Dot-NET-Arquitectura-Lab/MyProject/MyProject.slnx#L1-L20` |
| ¿Cómo se lleva la guía a un caso real con jerarquías? | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquiectura-Interactive-Guide.md#L529-L626` |
| ¿Cómo se deducen reglas de un enunciado? | `Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/Actividades/Actividad-1-Deduciendo-Reglas-Negocios.md#L1-L921` |
| ¿Qué estado tiene el código de `LaEstancia` y quién lo escribe? | `Guides/Dot-NET-Arquitectura-Guide/Dot-NET-Arquiectura-Interactive-Guide.md#L445-L454` (y §7.6 de este índice) |
| ¿Cómo se retoma la sesión del taller? | `Guides/Dot-NET-Arquitectura-Guide/Interactive-Activities/Contextos/ParaRetomar.md#L1-L101` |
| ¿Microservicios o monolito modular? | `Guides/Dot-NET-Arquitectura-Guide/Microservicios-Guide.md#L519-L569` |
| ¿YARP u Ocelot? | `Guides/Dot-NET-Arquitectura-Guide/Microservicios-Guide.md#L286-L299` |
| ¿Qué flujo OAuth2 por tipo de cliente? | `Guides/Dot-NET-Arquitectura-Guide/Microservicios-Guide.md#L240-L250` |
| ¿Qué patrón de frontend (mini-fronts, RCL, micro-frontends, BFF)? | `Guides/Dot-NET-Arquitectura-Guide/Microservicios-Guide.md#L324-L445` |
| ¿Qué proveedor de storage? | `Guides/Dot-NET-Arquitectura-Guide/Manejo-Archivos-Guide.md#L850-L861` |
| ¿HLS, WebRTC o MP4 para video? | `Guides/Dot-NET-Arquitectura-Guide/Manejo-Archivos-Guide.md#L862-L872` |
| ¿Cómo se valida un archivo subido? | `Guides/Dot-NET-Arquitectura-Guide/Manejo-Archivos-Guide.md#L206-L223` |
| ¿Firma digital, watermark o cadena de custodia? | `Guides/Dot-NET-Arquitectura-Guide/Manejo-Archivos-Guide.md#L592-L686` |
| ¿Estructura de carpetas de un microservicio de archivos? | `Guides/Dot-NET-Arquitectura-Guide/Manejo-Archivos-Guide.md#L700-L756` |

---

## Fuentes

`Guides/Dot-NET-Arquitectura-Guide/**`

- `CHANGELOG.md` (historia de versiones de la guía y traslado del laboratorio).
- `Guides/Metodologia-Entorno-Desarrollo/Metodologia-Entorno-Desarrollo-Guide.md` y `Guides/IA/Dot-Net-Integration-AI-Layer-Guide/Dot-Net-Integration-AI-Layer-Guide.md` (frontmatter `related`).
- `Guides/Testing/Lab-E2E.WebBlazor-Guides/Nomenclatura-Convensiones-Arquitecture-Dot-Net.md` (remisión con ruta vieja).
- `Guides/README.md` (catálogo de guías).
- `.gitignore` (exclusión de `*.log`, que deja fuera `aserciones.log`).
