# 15 · Media-File y Tus

> **Propósito**: destilar la guía de desarrollo de un servicio de subas reanudables con el protocolo tus en .NET 10 y su demo ejecutable (servicio ASP.NET Core con tusdotnet, API con controllers, página Blazor Interactive Server, cliente de consola, contenedor y prueba automática), para que un agente responda las preguntas del dominio sin abrir los 33 archivos y sepa cuál abrir para el detalle.
>
> **Fuente primaria**: `Guides/Media-File/Tus-Service/` (1 guía Markdown de 2050 líneas y 32 archivos de la demo en `Demos/`; 3337 líneas en total). Dominio nuevo desde la ia-db 2.0; entró al repo el 2026-11-27 (commits `28d3b24` y `95a96df`).
>
> **Vigencia**: ia-db 3.0 · Lab-Documentos main ed622b1 (2026-12-09) · generado 2026-12-10

## §1 En una pantalla

| Pregunta | Respuesta corta | Dónde |
|---|---|---|
| ¿Qué es? | Una guía de estudio autocontenida, para quien programa en C# y nunca armó un servicio de archivos, más la demo de la que sale cada bloque de código | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L3-L14` |
| ¿Qué problema resuelve? | Subir archivos grandes por una red que se corta: con un único pedido HTTP un corte pierde todo; una **suba reanudable** retoma desde el byte que el servidor confirma | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L62-L70` |
| ¿Qué es tus? | Un protocolo abierto (no una biblioteca) para subas reanudables sobre HTTP, versión estable 1.0.0; en .NET el servidor se arma con **tusdotnet 2.12.0** | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L72-L80` |
| ¿Qué pedidos usa? | `OPTIONS` (descubrir), `POST` (crear, extensión `creation`), `PATCH` (enviar trozo), `HEAD` (cuánto llegó) | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L149-L163` |
| ¿Qué arma la demo? | Un solo proceso ASP.NET Core .NET 10: endpoint tus en `/archivos`, API en `/api/archivos` y `/descargas/<id>`, página Blazor en `/`; más un cliente de consola | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L223-L235` |
| ¿La decisión central? | Primero la suba completa, **después** la fila de archivo; el registro es idempotente | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L780-L814` |
| ¿Cómo se verificó? | Compilada el 2026-11-27 en un contenedor efímero (0 advertencias, 0 errores); `probar.sh` dio 35 comprobaciones correctas y 0 fallas; tres contrapruebas | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1690-L1706` |
| ¿Qué NO hace? | No usa base de datos, no sirve a otro origen (CORS), no pasa por proxy, no limpia vencidas ni huérfanas, no fija imágenes por digest, no se probó con cliente móvil ni con `tus-js-client`; autenticación sólo didáctica | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1919-L1923` |
| ¿Dónde está en el catálogo? | Fila «Archivos y multimedia» de `Guides/README.md` | `Guides/README.md#L28` |

## §2 Inventario

### §2.1 Árbol con cantidades

Cantidades medidas en el inventario de la etapa 0 (33 archivos de texto, 3337 líneas).

```text
Guides/Media-File/                                  (sin README propio)
└── Tus-Service/
    ├── Tus-Net-Service-Devel-Guide.md               2050  la guía (9 secciones + índice)
    └── Demos/                                       32 archivos, 1287 líneas
        ├── README.md                                  26  cómo correr y probar
        ├── TusDemo.slnx                                6  solución (2 proyectos)
        ├── Dockerfile                                 18  imagen en dos etapas
        ├── compose.yaml                               15  servicio + volumen nombrado
        ├── .dockerignore / .gitignore                5 / 3
        ├── scripts/probar.sh                         125  prueba automática
        └── src/
            ├── TusDemo.Web/                          (22 archivos, 949 líneas)
            │   ├── Program.cs                         59  servicios y pipeline
            │   ├── appsettings.json                   18  sección "Archivos"
            │   ├── Properties/launchSettings.json     12  puerto 5080, Development
            │   ├── TusDemo.Web.csproj                 20  versiones fijas, XML doc
            │   ├── Archivos/  (7 clases)             278  opciones, tus, estado, servicio, registro, fila, aviso
            │   ├── Seguridad/ClaveDemoHandler.cs      39  autenticación por cabecera
            │   ├── Controllers/  (2)                  88  ArchivosController, DescargasController
            │   ├── Components/  (6 .razor)           265  App, Routes, _Imports, MainLayout, Home, Error
            │   └── wwwroot/  app.css + js/tus-cliente.js   14 + 156
            └── TusDemo.ClienteConsola/  (3 archivos)  140  ClienteTus.cs, Program.cs, .csproj
```

### §2.2 Archivos de la demo por función

| Grupo | Archivos | Líneas | Qué responde |
|---|---|---:|---|
| Arranque y configuración | `Program.cs`, `appsettings.json`, `launchSettings.json`, `OpcionesArchivos.cs` | 120 | Qué servicios existen, orden del pipeline, valores por entorno |
| Protocolo tus | `ConfiguracionTus.cs` | 75 | Tope, vencimiento, extensiones de tus, eventos |
| Estado y registro | `EstadoDeSuba.cs`, `ServicioDeArchivos.cs`, `RegistroDeArchivos.cs`, `ArchivoRegistrado.cs`, `AvisoDeArchivos.cs` | 172 | ¿Existe? ¿Está completa? Fila después de la suba, idempotencia, aviso a las páginas |
| Seguridad | `ClaveDemoHandler.cs` | 39 | Esquema de autenticación mínimo (cabecera `X-Clave-Demo`) |
| API | `ArchivosController.cs`, `DescargasController.cs` | 88 | Registrar, listar, bajar |
| Interfaz | `Home.razor`, `MainLayout.razor`, `App.razor`, `Routes.razor`, `_Imports.razor`, `Error.razor`, `app.css` | 279 | Subir, pausar, retomar, descargar; lista que se actualiza sola |
| Clientes | `tus-cliente.js`, `ClienteTus.cs`, `Program.cs` (consola) | 285 | Cliente tus del navegador y cliente .NET con corte simulado |
| Contenedor y prueba | `Dockerfile`, `compose.yaml`, `.dockerignore`, `probar.sh` | 163 | Imagen, volumen, prueba automática |

### §2.3 Historia

| Commit | Fecha | Qué |
|---|---|---|
| `28d3b24` | 2026-11-27 | Guía y demo: servicio de subas reanudables con tus en .NET 10 |
| `95a96df` | 2026-11-27 | Correcciones de la revisión independiente |

Los dos commits entraron por el PR #81 (commit de merge `19fa5b9`, 2026-11-27, según `git log` de `ed622b1`). La entrada del `CHANGELOG.md` resume el alta, dice que antes del merge pasó por una revisión independiente con verificación adversarial y registra la delegación del merge a la conformación automática (`CHANGELOG.md#L17-L36`).

## §3 Mapa de la estructura interna

### §3.1 La guía, sección por sección

| § de la guía | Líneas | Qué responde | Cita |
|---|---:|---|---|
| Cabecera | 1-15 | Para quién es, qué se aprende, cómo leer los bloques (copia literal de la demo; `bash` y `text` son comandos o salidas) | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1-L15` |
| Índice | 17-57 | Índice enlazado: 9 secciones y 29 subsecciones (38 enlaces) | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L17-L57` |
| 1.1-1.2 | 62-80 | El problema y qué es tus | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L62-L80` |
| 1.3 Glosario | 82-147 | 60 términos, de «Suba» y «Offset» a «Digest» y «Contraprueba»; separa tres sentidos de «extensión» | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L82-L147` |
| 1.4 Protocolo | 149-209 | Tabla de pedidos, errores que importan, `Upload-Metadata` en Base64, diagrama de secuencia con corte | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L149-L209` |
| 1.5 | 211-219 | Lo que tus no hace: descarga y autenticación | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L211-L219` |
| 2 La demo | 221-350 | Qué hace, árbol comentado, cómo correrla (SDK o Docker), recorrido manual, argumentos del cliente, versiones fijas | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L221-L350` |
| 3.1 Arranque | 354-433 | Registro de servicios y pipeline; diferencia entre `Use…` (middleware) y `Map…` (endpoints) | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L354-L433` |
| 3.2 Configuración | 435-485 | Sección `Archivos`, reemplazo por variables con `__`, trampa de los valores por omisión | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L435-L485` |
| 3.3 Almacén | 487-517 | `TusDiskStore`: id GUID «N» como nombre en disco; valida ids y tira excepción | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L487-L517` |
| 3.4 Endpoint y eventos | 519-661 | `OnAuthorizeAsync`, `OnBeforeCreateAsync`, `OnFileCompleteAsync`; `termination` apagada; `OPTIONS` libre; preflight | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L519-L661` |
| 3.5 Autenticación | 663-697 | `ClaveDemoHandler`: `NoResult`/`Fail`/`Success`, comparación en tiempo fijo | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L663-L697` |
| 3.6 Estado de una suba | 699-753 | `ConsultarAsync`: validar el id primero; completa = recibido == largo | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L699-L753` |
| 3.7 Fila y orden | 755-879 | Fila con ruta relativa, cuatro resultados, candado, escritura atómica | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L755-L879` |
| 3.8 API y Scalar | 881-996 | Controllers, tabla resultado→código, descarga en otra ruta, doble analizador del tipo, OpenAPI/Scalar sólo en `Development` | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L881-L996` |
| 4.1 Cliente de navegador | 1002-1209 | `tus-cliente.js` escrito a mano: `localStorage`, Base64 con acentos, `HEAD`, `409` con tope, pausa, descarga con `blob` | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1002-L1209` |
| 4.2 Página Blazor | 1211-1404 | Por qué no `InputFile`; arrancar y volver; `[JSInvokable]`; lista que se actualiza sola | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1211-L1404` |
| 4.3 Fallas en la página | 1406-1524 | Cuatro defensas del circuito: `try`/`catch` de interop, descarga que vuelve, guarda de doble clic, `blazor-error-ui` | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1406-L1524` |
| 4.4 Cliente .NET | 1526-1615 | `HttpClient`, corte simulado con `CancellationTokenSource`, huellas SHA-256 | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1526-L1615` |
| 5 Contenedor | 1619-1684 | `Dockerfile` en dos etapas, uid 1654, puerto 8080; `compose.yaml` con volumen nombrado | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1619-L1684` |
| 6 Verificación | 1688-1882 | Compilación, 35 casos, corte a mitad de trozo, contrapruebas A-C, cliente .NET, lo medido aparte y lo no medido | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1688-L1882` |
| 7 Errores comunes | 1886-1913 | 24 filas error → qué pasa → cómo se evita | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1886-L1913` |
| 8 A producción | 1917-1962 | Lo que la demo no hace y 11 cambios para un producto (incluye CORS completo) | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1917-L1962` |
| 9 Referencias | 1966-2050 | Fuentes abiertas el 2026-11-27, con citas literales: protocolo, tusdotnet (código de la etiqueta 2.12), Microsoft Learn, Docker, curl | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1966-L2050` |

### §3.2 Cómo lee el lector cada bloque de código

La guía declara que los bloques en C#, JavaScript, Razor, JSON, XML, CSS, YAML, `Dockerfile` y los de `probar.sh` son copia literal de la demo (`Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L11-L14`). Para el detalle de una pieza conviene abrir el archivo de la demo; la guía explica el porqué.

## §4 Conceptos y decisiones clave

### §4.1 El protocolo en una tabla

| Pedido | Origen | Cliente manda | Respuesta correcta |
|---|---|---|---|
| `OPTIONS /archivos` | Núcleo | — (sin `Tus-Resumable`) | `204`/`200` con `Tus-Version`, `Tus-Extension`, `Tus-Max-Size` |
| `POST /archivos` | Extensión `creation` | `Upload-Length`, `Upload-Metadata` | `201` con `Location: /archivos/<id>` |
| `PATCH /archivos/<id>` | Núcleo | `Upload-Offset`, `Content-Type: application/offset+octet-stream` | `204` con el nuevo `Upload-Offset` |
| `HEAD /archivos/<id>` | Núcleo | — | `200`/`204` con `Upload-Offset` |

Errores: `409` (offset distinto: preguntar con `HEAD`), `413` (pasa el tope), `404`/`410`/`403` en `HEAD` (los únicos que autorizan a olvidar la suba) (`Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L165-L172`). Regla de oro: el cliente sigue siempre desde el offset que informa el servidor, porque un corte puede caer en medio de un `PATCH` (`Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L204-L209`).

### §4.2 Decisiones del servidor

| Decisión | Por qué | Código | Guía |
|---|---|---|---|
| Un solo `TusDiskStore` (singleton) para tus y descargas | Dos instancias sobre la misma carpeta podrían pisarse | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/Program.cs#L14-L19` | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L375-L376` |
| Nombre en disco = id del almacén (GUID «N») | Evita choques y rutas con `../` | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/Archivos/EstadoDeSuba.cs#L22` | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L494-L498` |
| Validar el id con `Guid.TryParseExact(id, "N", …)` antes del almacén | Sin eso el almacén tira excepción y la respuesta es `500`; con eso, `404` | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/Archivos/EstadoDeSuba.cs#L22-L35` | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L737-L750` |
| Apagar la extensión `termination` | Un `DELETE` dejaría una fila sin archivo | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/Archivos/ConfiguracionTus.cs#L28` | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L559-L563` |
| `OPTIONS` sin credenciales | Es descubrimiento; sin esa línea recibió `401` (medido aparte) | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/Archivos/ConfiguracionTus.cs#L31-L38` | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L590-L595` |
| Vencimiento deslizante (`SlidingExpiration`, 72 h) | Cada trozo renueva el plazo | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/Archivos/ConfiguracionTus.cs#L25-L26` | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L551-L554` |
| Validar metadatos al crear: `filename`, `filetype`, extensión en lista y tipo de contenido válido | `filetype` vuelve como `Content-Type` de la descarga | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/Archivos/ConfiguracionTus.cs#L43-L60` | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L634-L647` |
| Nada lento en `OnFileCompleteAsync` | El cliente espera la respuesta de su último trozo: encolar | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/Archivos/ConfiguracionTus.cs#L65` | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L649-L661` |
| Suba completa **antes** que la fila; registro idempotente | Fila nunca apunta a un archivo a medias; el reintento no duplica | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/Archivos/ServicioDeArchivos.cs#L5-L30` | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L780-L814` |
| `Documento` = ruta relativa `descargas/<id>` | Mudar el servidor no invalida las filas | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/Archivos/ArchivoRegistrado.cs#L7-L18` | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L776-L778` |
| Candado + escritura atómica (`.tmp` y `File.Move`) | Un corte deja entero `registro.json`; la memoria cambia sólo si el disco quedó bien | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/Archivos/RegistroDeArchivos.cs#L39-L64` | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L864-L876` |
| Descarga en `/descargas`, no en `/archivos/<id>` | Esa ruta es de tus (`HEAD`, `PATCH`) | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/Controllers/DescargasController.cs#L13-L18` | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L918-L919` |
| El tipo se revisa otra vez al servir, con dos analizadores; si falla, `application/octet-stream` | Una suba que eludió la validación al crear no debe dar `500` | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/Controllers/DescargasController.cs#L30-L33` | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L940-L953` |
| OpenAPI y Scalar sólo en `Development` | En producción muestran cómo atacar el servicio | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/Program.cs#L47-L51` | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L973-L981` |

### §4.2.1 Rutas de la API propia (todas con `[Authorize]`)

| Ruta | Qué hace | Códigos | Cita |
|---|---|---|---|
| `GET /api/archivos` | Lista las filas registradas | `200` | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/Controllers/ArchivosController.cs#L16-L19` |
| `GET /api/archivos/{id:long}` | Una fila por su id numérico | `200`, `404` | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/Controllers/ArchivosController.cs#L21-L26` |
| `POST /api/archivos` con `{ "idSuba", "descripcion" }` | Registra una suba terminada; idempotente | `201` (con `Location`), `200`, `404`, `409` | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/Controllers/ArchivosController.cs#L28-L48`, `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/Archivos/ArchivoRegistrado.cs#L17-L18` |
| `GET /descargas/{id}` | Bytes de una suba completa, con nombre original | `200`, `404`, `409` | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/Controllers/DescargasController.cs#L12-L38` |

El usuario de la fila sale de `User.Identity.Name` (`demo` con la clave buena). Tabla resultado→código: `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L911-L916`.

### §4.3 Autenticación didáctica

| Pieza | Qué hace | Cita |
|---|---|---|
| Esquema `ClaveDemo`, cabecera `X-Clave-Demo` | Clave compartida; sirve para aprender dónde se engancha la autenticación, no para producción | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/Seguridad/ClaveDemoHandler.cs#L12-L23` |
| `NoResult` / `Fail` / `Success` | Sin credenciales no es error; credencial mala es `Fail`; buena deja el usuario `demo` | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/Seguridad/ClaveDemoHandler.cs#L28-L36` |
| `CryptographicOperations.FixedTimeEquals` | Compara en tiempo fijo para no filtrar la clave por tiempos | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L692-L694` |
| Misma pregunta en tus y controllers | `OnAuthorizeAsync` y `[Authorize]` miran `User.Identity.IsAuthenticated` | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L696-L697` |

La clave vive en `Archivos:ClaveDemo` (`appsettings.json`) y la variable `Archivos__ClaveDemo` la reemplaza (en `compose.yaml` y en la prueba). En producción se cambia por JWT o cookies y la clave nunca viaja a la página, cosa que la demo sí hace (`Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1927-L1928`).

### §4.4 Configuración (sección `Archivos`)

| Valor | Por omisión en `appsettings.json` | Efecto |
|---|---|---|
| `Raiz` | `datos/tus` | Carpeta del almacén |
| `Registro` | `datos/registro.json` | La «tabla» de archivos |
| `TopeBytes` | 524.288.000 (500 MiB) | Más grande recibe `413` |
| `Extensiones` | 10 extensiones (`.jpg` … `.txt`) | Otra recibe `400`; sin `appsettings.json` queda vacía y todo da `400` |
| `HorasDeVencimiento` | 72 | Vencimiento sin actividad |
| `TrozoBytes` | 5.242.880 (5 MiB) | Trozo del navegador |
| `ClaveDemo` | (valor de demostración; no se transcribe) | Clave compartida |

Fuente: `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/appsettings.json#L9-L17` y `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L451-L485`. Toda clave se reemplaza por variable de entorno con doble guion bajo (`Archivos__Raiz`).

### §4.5 Decisiones de los clientes

| Cliente | Decisión | Cita |
|---|---|---|
| Navegador | Huella nombre+tamaño+fecha como llave en `localStorage`; la URL se guarda **antes** del primer trozo | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/wwwroot/js/tus-cliente.js#L19-L21`, `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/wwwroot/js/tus-cliente.js#L47-L71` |
| Navegador | Olvidar la suba sólo con `404`/`410`/`403`; otro error tira excepción y conserva la URL | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/wwwroot/js/tus-cliente.js#L32-L37` |
| Navegador | `409` con espera creciente (500 ms × intento, `HEAD` y seguir) y tope `MAX_CONFLICTOS = 5` | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/wwwroot/js/tus-cliente.js#L6`, `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/wwwroot/js/tus-cliente.js#L85-L92` |
| Navegador | Pausar = `abort()` del `AbortController`; para el cliente es lo mismo que un corte | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1161-L1162` |
| Navegador | Descarga con `fetch` + `blob`, porque un `<a href>` no manda la cabecera de clave | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1170-L1172` |
| Blazor | `<input type="file">` común, no `InputFile`: los bytes no viajan por el circuito | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1217-L1220` |
| Blazor | «Arrancar y volver» + `[JSInvokable]`: la interop tiene un minuto de tiempo máximo por defecto | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1269-L1272` |
| Blazor | Lista que se actualiza sola con un evento en proceso (`AvisoDeArchivos`); sin hub propio | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1385-L1391` |
| Blazor | Cuatro defensas del circuito (interop, descarga, doble clic, `blazor-error-ui`) | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1406-L1524` |
| .NET | `EnviarAsync` empieza siempre con `HEAD`: sirve para la primera vez y para retomar | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.ClienteConsola/ClienteTus.cs#L42-L59` |
| .NET | Corte simulado después de N trozos aceptados: cae siempre entre trozos | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1609-L1611` |

### §4.6 Contenedor

| Rasgo | Detalle | Cita |
|---|---|---|
| Dos etapas | `sdk:10.0.404` compila; `aspnet:10.0.15` corre; primero el `.csproj` para reutilizar el `restore` | `Guides/Media-File/Tus-Service/Demos/Dockerfile#L1-L11` |
| Sin root | `/data` se le da a `$APP_UID` (uid 1654) y el proceso corre con `USER $APP_UID` | `Guides/Media-File/Tus-Service/Demos/Dockerfile#L12-L16` |
| Puerto | Escucha en 8080; `compose.yaml` lo publica en 8090 | `Guides/Media-File/Tus-Service/Demos/compose.yaml#L1-L15` |
| Datos | El `Dockerfile` apunta `Archivos__Raiz` y `Archivos__Registro` a `/data`; `compose.yaml` monta ahí el volumen nombrado `tus-datos`, que sobrevive a borrar el contenedor (medido aparte) | `Guides/Media-File/Tus-Service/Demos/Dockerfile#L15-L16`, `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1675-L1679` |
| Entorno | `compose.yaml` fija `Development` para mostrar Scalar; nunca en producción | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1682-L1684` |

### §4.7 Versiones fijas

| Pieza | Versión | Cita |
|---|---|---|
| `tusdotnet` | 2.12.0 | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/TusDemo.Web.csproj#L15` |
| `Microsoft.AspNetCore.OpenApi` | 10.0.15 | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/TusDemo.Web.csproj#L16` |
| `Scalar.AspNetCore` | 3.3.0 | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/TusDemo.Web.csproj#L17` |
| Imagen de compilación | `mcr.microsoft.com/dotnet/sdk:10.0.404` | `Guides/Media-File/Tus-Service/Demos/Dockerfile#L2` |
| Imagen de ejecución | `mcr.microsoft.com/dotnet/aspnet:10.0.15` | `Guides/Media-File/Tus-Service/Demos/Dockerfile#L9` |
| Marco | `net10.0` en los dos proyectos | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.ClienteConsola/TusDemo.ClienteConsola.csproj#L5` |

Razón declarada: una etiqueta como `10.0` cambia con cada parche (`Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L345-L348`). En producción, además, fijar por digest (`Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1961-L1962`).

## §5 La demo: cómo se usa y cómo se verificó

### §5.1 Tres maneras de correrla

| Modo | Comando (desde `Demos/`) | Dirección | Requisito |
|---|---|---|---|
| SDK | `cd src/TusDemo.Web && dotnet run` | `http://localhost:5080` | SDK de .NET 10 |
| Docker | `docker compose up --build` | `http://localhost:8090` | Docker, sin SDK |
| Consola | `dotnet run -- <url-base> <clave> <archivo> [trozos-antes-del-corte]` desde `src/TusDemo.ClienteConsola` | — | SDK aunque el servicio corra en Docker |

Fuentes: `Guides/Media-File/Tus-Service/Demos/README.md#L11-L21` y `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L265-L343`. El cliente de consola necesita un archivo con extensión permitida y de más de 2 MiB (manda trozos de 1 MiB, corta tras dos y declara siempre `text/plain`) (`Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L337-L343`); si no hay nada que retomar o las huellas difieren sale con código 1, y con argumentos de menos, con 2 (`Guides/Media-File/Tus-Service/Demos/src/TusDemo.ClienteConsola/Program.cs#L5-L11`, `Guides/Media-File/Tus-Service/Demos/src/TusDemo.ClienteConsola/Program.cs#L66`).

### §5.2 Recorrido manual en el navegador

Siete pasos: archivo de más de 5 MiB → Subir o retomar → Pausar → recargar → mismo archivo → la barra salta al porcentaje guardado → segunda pestaña ve la fila nueva sin recargar → Descargar (`Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L293-L313`). Es la única cobertura de la interacción de la página: la prueba automática no la cubre (`Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1873-L1875`).

### §5.3 `scripts/probar.sh`

| Paso | Qué hace | Cita |
|---|---|---|
| Contexto | Pensado para correr dentro de `sdk:10.0.404`, desde `Demos/`; cubre los casos de la sección 6 que se miden sin Docker | `Guides/Media-File/Tus-Service/Demos/scripts/probar.sh#L1-L4` |
| Compilar y levantar | `dotnet build` de la solución; servicio con datos temporales, clave propia y tope de 20.000.000 bytes por variables | `Guides/Media-File/Tus-Service/Demos/scripts/probar.sh#L17-L22` |
| Corte a mitad de trozo | Un `PATCH` de 6.000.000 bytes frenado con `--limit-rate 300k` y cortado con `--max-time 4` | `Guides/Media-File/Tus-Service/Demos/scripts/probar.sh#L66-L73` |
| Id no GUID con blanco real | Copia en disco una suba completa a `x-<id>` y pide `x-<id>`, `zzz` y un GUID inexistente (`404` los tres) | `Guides/Media-File/Tus-Service/Demos/scripts/probar.sh#L98-L104` |
| Cliente .NET | Corre la consola con 2 trozos antes del corte | `Guides/Media-File/Tus-Service/Demos/scripts/probar.sh#L118` |
| Veredicto | Imprime `== FALLAS: n` y sale con ese número | `Guides/Media-File/Tus-Service/Demos/scripts/probar.sh#L124-L125` |

### §5.4 Lo medido el 2026-11-27 (según la guía)

| Grupo de casos (números de la tabla de la guía) | Resultado | Cita |
|---|---|---|
| Descubrimiento y autenticación (1-3, 14) | `OPTIONS` sin clave `204` con `Tus-Version: 1.0.0`; `POST` y descarga sin clave `401` | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1710-L1723` |
| Validaciones al crear (4-7, 30) | `400` sin metadatos, sin `filetype`, con `.exe` o con tipo inválido; `413` sobre el tope | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1713-L1739` |
| Protocolo (8-11, 24-26) | `409` con offset equivocado; offset tras corte a mitad de trozo `1245184` (no múltiplo de 1 MiB); retoma `204` | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1717-L1735` |
| Registro y descarga (12-13, 15-20, 27-29, 31-34) | Incompleta `409`; registrar `201` y luego `200`; ids malos `404`; `DELETE` `404`; huellas iguales; una sola fila con registros en paralelo | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1721-L1744` |
| OpenAPI, Scalar, Blazor (21-23) | `200`, `200`, la página contiene «Subas reanudables» | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1730-L1732` |
| Cliente .NET (35) | Misma huella tras corte y retoma; offset de corte 2.097.152 = 2 × 1 MiB | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1838-L1855` |

Total: 35 comprobaciones, 0 fallas; el script imprime 36 `OK` porque una línea es preparación (`Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1705-L1706`).

### §5.5 Qué casos discriminan (contrapruebas)

| Contraprueba | Qué se quitó | Sin la protección | Con ella | Cita |
|---|---|---|---|---|
| A | Validación del id en `EstadoDeSuba.cs` | `x-<id>`, `zzz`, `..%2Fregistro` → `500` | `404` | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1797-L1824` |
| B | Validación de `filetype` al crear | `POST` aceptado; descarga `200` con `application/octet-stream` | `400` | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1826-L1829` |
| C | B más la revisión del tipo al descargar | descarga `500` | `200` | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1831-L1836` |

La guía separa lo que discrimina de lo que no: el caso 33 (GUID válido inexistente) da `404` con y sin validación; los casos 28 (`DELETE`) y 34 (candado) no tienen contraprueba (`Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1747-L1759`).

### §5.6 Lo que la propia guía declara no medido

| Punto | Cita |
|---|---|
| Interacción en el navegador (subir, pausar, retomar, doble clic, fallas de interop, `blazor-error-ui`) | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1873-L1875` |
| Preflight de CORS | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1876-L1878` |
| `Development` dentro de Docker (Scalar en la imagen) | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1879-L1880` |
| Candado y `termination` sin contraprueba; cuál de los dos analizadores hace falta | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1881-L1882` |
| Dueño del volumen nombrado y carpeta montada del uid 1654 (*sin verificar* en la guía) | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1676-L1681` |
| Que `File(contenido, tipo, nombre)` analice el tipo con `Microsoft.Net.Http.Headers` (*sin verificar* en la guía) | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L940-L946` |
| Causa de no encontrar `appsettings.json` al correr el `.dll` desde otra carpeta (*sin verificar* en la guía) | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1892` |

## §6 Del ejemplo a producción

| # | Cambio | Resumen |
|---:|---|---|
| 1 | Autenticación real | JWT o cookies en lugar de `ClaveDemoHandler`; la clave no viaja a la página |
| 2 | Base de datos | Tabla con índice único sobre `Documento` en lugar del JSON |
| 3 | Dirección por configuración | Clientes de otro origen leen la URL de su instalación |
| 4 | Varias instancias | Todas ven el mismo almacén |
| 5 | Limpieza | Tarea periódica para vencidas (`ITusExpirationStore`) y otra para huérfanos sin fila |
| 6 | Biblioteca de cliente | `tus-js-client` con `retryDelays`, `findPreviousUploads`, `resumeFromPreviousUpload`; fijar `chunkSize` detrás de proxy |
| 7 | CORS | `AddCors` + `UseCors` antes de `UseAuthentication` y de `MapTus`, con `CorsHelper` de tusdotnet más la cabecera de autenticación |
| 8 | Verificación de contenido | Antivirus y tipo real, encolados desde `OnFileCompleteAsync` |
| 9 | OpenAPI y Scalar | Fuera de producción o detrás de autorización |
| 10 | Entorno | `Production` (o sin fijar) |
| 11 | Imágenes | Fijadas por digest |

Fuente: `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1925-L1962`. Límite a tener presente: Kestrel acepta por defecto hasta 30.000.000 bytes por pedido y los proxys tienen el suyo, así que el trozo tiene que quedar por debajo (`Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1905`).

### §6.1 Errores comunes, agrupados

La tabla de la guía tiene 24 filas (`Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1888-L1913`). Agrupadas:

| Grupo | Errores |
|---|---|
| Protocolo y servidor | Credenciales en `OPTIONS`; `UseCors` después de `MapTus`; `termination` habilitada; trabajo lento en `OnFileCompleteAsync`; trozos sin tope detrás de proxy |
| Validación | Id sin validar (`500`); `filetype` sin validar; confiar en `filetype` como tipo real; servir una suba incompleta; ruta en disco con el nombre del usuario |
| Registro | Fila al empezar la suba; URL completa en `Documento`; JSON escrito encima del viejo |
| Clientes | Olvidar la suba ante cualquier error del `HEAD`; `409` sin tope; esperar en la interop; interop sin `try`/`catch`; sólo `disabled` contra el doble clic; sin `blazor-error-ui`; no desuscribirse |
| Despliegue y prueba | `.dll` desde otra carpeta; OpenAPI/Scalar en producción; carpeta montada sin el dueño; probar una validación sin contraprueba |

## §7 Relaciones con otros índices

| Índice | Relación | Sostén en la fuente |
|---|---|---|
| ver 05 (Arquitectura .NET y laboratorio) | `Manejo-Archivos-Guide.md` (en `Dot-NET-Arquitectura-Guide/`) es el marco general de archivos, multimedia y video en microservicios; **recomienda tus y tusdotnet** para subas grandes desde móvil y para video, sin código. La guía de este dominio es la implementación concreta. Ninguna de las dos enlaza a la otra | `Guides/Dot-NET-Arquitectura-Guide/Manejo-Archivos-Guide.md#L305-L314`, `Guides/Dot-NET-Arquitectura-Guide/Manejo-Archivos-Guide.md#L437-L439` |
| ver 05 | Validación de archivos: la guía general pide extensión y MIME en lista blanca, magic bytes, antivirus y SHA-256; la de tus valida extensión y formato del tipo al crear y deja el tipo real y el antivirus para un proceso encolado | `Guides/Dot-NET-Arquitectura-Guide/Manejo-Archivos-Guide.md#L206-L224`, `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1956` |
| ver 05 | Escenarios de la guía general que este dominio implementa en parte: «Grabar video desde webcam» y «Upload desde app mobile con conexión inestable» (tusdotnet en el backend) | `Guides/Dot-NET-Arquitectura-Guide/Manejo-Archivos-Guide.md#L842-L848` |
| ver 02 (Informe de solución) | La guía de informe de despliegue toma tus como ejemplo de decisión de migración: reemplazar FTP por un servidor tus que retoma con `HEAD` y `PATCH` (`F-01`); esta guía es una implementación posible. Ninguna enlaza a la otra | `Guides/Despliegue/Documentacion-Informe-Despliegue/20-Arquitectura/Decisiones-de-Arquitectura.md#L144-L150`, `Guides/Despliegue/Documentacion-Informe-Despliegue/99-Anexos/Referencias.md#L159-L162` |
| ver 04 (Diseño REST API) | Códigos HTTP por resultado (`201`/`200`/`404`/`409`), controllers y OpenAPI/Scalar; la guía tus no remite a la guía REST (relación temática, no declarada) | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L881-L916` |
| ver 00 §3.4 (workflows del repo) | Ningún workflow de `.github/workflows` compila ni corre esta demo; `probar.sh` se corrió a mano en un contenedor efímero | §8 de este índice |
| ver 14 (Convenciones y glosario) | La guía no tiene frontmatter; su glosario propio (60 términos) es del dominio | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L82-L147` |
| ver 00 (maestro) | Catálogo: fila «Archivos y multimedia» de `Guides/README.md` | `Guides/README.md#L28` |

## §8 Hallazgos del dominio

| # | Hallazgo | Cómo se comprobó | Cita |
|---:|---|---|---|
| H1 | **Los bloques de código «literales» coinciden con la demo**: en los 62 bloques etiquetados `csharp` (35), `javascript` (15), `razor` (6), `json` (2), `xml`, `css`, `yaml` y `dockerfile` (1 cada uno) no hay ninguna línea no vacía que falte en `Demos/`; los bloques `bash` copiados de `probar.sh` (por ejemplo L466, L1777 y L1804) también coinciden. El único `bash` con líneas ajenas es el ejemplo de uso del cliente de consola (L331), que la guía no declara literal | Script de lectura que comparó cada línea de cada bloque contra el conjunto de líneas de la demo (presencia, no orden); repetido en la verificación de la 3.0 | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L11-L14` |
| H2 | **Enlaces sanos**: 38 anclas del índice interno y 3 enlaces relativos (`Demos/`, `Demos/scripts/probar.sh` y el de vuelta desde `Demos/README.md`) resuelven | Script que generó los slugs de los encabezados y comprobó la existencia de cada ruta en la copia de `ed622b1`. Los enlaces externos de §9 de la guía no se abrieron | `Guides/Media-File/Tus-Service/Demos/README.md#L3` |
| H3 | **Las dos guías de archivos no se conocen**: `Manejo-Archivos-Guide.md` recomienda tus/tusdotnet sin enlazar esta guía, y esta no la cita. Además, la fila «Archivos y multimedia» del catálogo lista sólo la guía tus; la general queda bajo «Arquitectura» | `grep` de `Tus-Service`/`Media-File` en `Guides/Dot-NET-Arquitectura-Guide/` y de `Manejo`/`microservicio` en la guía tus: sin resultados pertinentes | `Guides/README.md#L23-L28` |
| H4 | **Matiz entre guías**: la general promete con tus «upload en chunks paralelos»; la demo deja habilitada la extensión `concatenation` pero sus clientes no la usan, y nada de eso se midió | Lectura de las dos fuentes | `Guides/Dot-NET-Arquitectura-Guide/Manejo-Archivos-Guide.md#L439`, `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L583-L587` |
| H5 | **Sin integración continua de la demo**: ningún workflow compila la demo ni corre `probar.sh`; la verificación es la corrida del 2026-11-27 documentada en la guía. Si cambian las imágenes o los paquetes, nada avisa. La guía sí entra en el carril semanal de enlaces `docs-enlaces-semanal` (ruta `Guides` por omisión; detalle en ver 12) | `grep` de `tus`, `probar.sh`, `TusDemo` y `Media-File` en `.github/workflows/` (único acierto, falso: «bootstatus» en un workflow de iOS) | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1690-L1695`, `.github/workflows/docs-enlaces-semanal.yml#L17-L25` |
| H6 | **Sin frontmatter**: la guía y `Demos/README.md` empiezan en el título (lo mismo `Manejo-Archivos-Guide.md`); la vigencia sólo se deduce del `CHANGELOG.md` y de las fechas de consulta de la sección 9 de la guía. El recuento por carpeta y la convención, ver 14 | `head -1` de los tres archivos | `CHANGELOG.md#L17-L24` |
| H7 | **Clave de demostración escrita en claro** en `appsettings.json`, `compose.yaml` y la guía (repo público). Es un valor didáctico que pide ser cambiado, y la guía advierte que la clave llega a la página; no es un secreto, pero un agente no debe copiarlo a un producto | Lectura de los tres archivos (el valor no se transcribe acá) | `Guides/Media-File/Tus-Service/Demos/compose.yaml#L9-L10` |
| H8 | **Honestidad metodológica explícita**: la guía marca *sin verificar* tres supuestos, separa lo medido en la corrida principal de lo medido aparte y declara qué casos no discriminan | Lectura de 6.2, 6.6 y 6.7 | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1747-L1882` |
| H9 | **Nota de referencias inconsistente**: la sección 9 dice que todas las páginas se abrieron el 2026-11-27 «salvo la única que se marca como «no se pudo abrir»», pero ninguna entrada lleva esa marca. O la marca se perdió en una edición o la salvedad sobra; un agente no debe dar por abiertas todas las fuentes sin mirar | `grep` de «pudo abrir» en la guía: un solo acierto, la propia salvedad | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1968-L1969` |

## §9 Para la pregunta X, leé la fuente Y

| Pregunta | Fuente |
|---|---|
| ¿Qué es una suba reanudable y por qué hace falta? | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L62-L70` |
| ¿Qué significa offset, trozo, almacén, preflight, digest…? | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L82-L147` |
| ¿Qué pedidos y cabeceras define tus y qué códigos devuelve? | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L149-L209` |
| ¿Cómo corro la demo y la pruebo a mano? | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L265-L343` |
| ¿En qué orden va el pipeline y por qué? | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/Program.cs#L38-L54` |
| ¿Qué valores de configuración hay y cómo se reemplazan? | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L435-L485` |
| ¿Cómo valida tusdotnet los ids y por qué da `500`? | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L500-L517` |
| ¿Qué eventos de tus usa la demo y qué decide en cada uno? | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/Archivos/ConfiguracionTus.cs#L25-L75` |
| ¿Por qué `OPTIONS` va sin clave y cómo se distingue del preflight? | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L590-L604` |
| ¿Cómo se sabe si una suba está completa? | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/Archivos/EstadoDeSuba.cs#L8-L35` |
| ¿Cuándo se crea la fila y qué pasa si se registra dos veces? | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L780-L879` |
| ¿Qué rutas tiene la API propia y con qué cuerpo se registra? | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/Controllers/ArchivosController.cs#L11-L48` |
| ¿Qué código HTTP devuelve el registro en cada caso? | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L911-L916` |
| ¿Cómo se sirve la descarga y con qué `Content-Type`? | `Guides/Media-File/Tus-Service/Demos/src/TusDemo.Web/Controllers/DescargasController.cs#L13-L39` |
| ¿Por qué OpenAPI y Scalar sólo en `Development`? | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L973-L996` |
| ¿Cómo retoma el navegador tras recargar la página? | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1016-L1157` |
| ¿Por qué la página Blazor no usa `InputFile`? | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1217-L1220` |
| ¿Cómo evito que una falla de interop mate el circuito? | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1406-L1524` |
| ¿Cómo sería el cliente para una app móvil (.NET MAUI)? (esqueleto; no se probó en un teléfono) | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1526-L1615` |
| ¿Cómo se arma la imagen y dónde quedan los datos? | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1619-L1684` |
| ¿Qué se midió y qué no? | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1688-L1882` |
| ¿Cómo corro la prueba automática completa? | `Guides/Media-File/Tus-Service/Demos/scripts/probar.sh#L1-L125` |
| ¿Cómo pruebo un corte a mitad de trozo? | `Guides/Media-File/Tus-Service/Demos/scripts/probar.sh#L66-L73` |
| ¿Qué errores típicos evitar? | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1886-L1913` |
| ¿Qué falta para producción (CORS, base de datos, limpieza)? | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1917-L1962` |
| ¿De dónde sale cada afirmación técnica (spec, Microsoft Learn)? | `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md#L1966-L2050` |
| ¿Dónde está el marco general de archivos, imágenes y video? | `Guides/Dot-NET-Arquitectura-Guide/Manejo-Archivos-Guide.md#L1-L57` (ver 05) |

## Fuentes

`Guides/Media-File/**`

- Leídos por extractos: `Guides/Media-File/Tus-Service/Tus-Net-Service-Devel-Guide.md` (encabezados, índice y prosa de §1-§9; los bloques de código se contrastaron por script), `Guides/Media-File/Tus-Service/Demos/README.md`, `Dockerfile`, `compose.yaml`, `.dockerignore`, `.gitignore`, `TusDemo.slnx`, los dos `.csproj`, `appsettings.json`, `launchSettings.json` y las líneas clave (`grep -n`) de `Program.cs`, `Archivos/*.cs`, `Seguridad/ClaveDemoHandler.cs`, `Controllers/*.cs`, `Home.razor`, `MainLayout.razor`, `app.css`, `tus-cliente.js`, `ClienteTus.cs`, `Program.cs` de la consola y `scripts/probar.sh`.
- Fuera del dominio: `Guides/README.md` (fila del catálogo), `Guides/Dot-NET-Arquitectura-Guide/Manejo-Archivos-Guide.md` (índice y secciones 1.9, 2.6, 3.5 y escenarios), `CHANGELOG.md` (entrada del 2026-11-27), `.github/workflows/` (búsqueda de la demo; cabecera de `docs-enlaces-semanal.yml`), `Guides/Despliegue/Documentacion-Informe-Despliegue/20-Arquitectura/Decisiones-de-Arquitectura.md` y `99-Anexos/Referencias.md` (decisión de migración a tus, `F-01`), `tools/docs-guard/` (búsqueda del dominio).
- Inventario de la etapa 0 (cantidades e historia git de las rutas del dominio).
