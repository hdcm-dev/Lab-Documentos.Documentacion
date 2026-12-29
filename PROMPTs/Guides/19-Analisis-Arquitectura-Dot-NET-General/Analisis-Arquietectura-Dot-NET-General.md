Ayudame a escribir aquí `/LAB/Lab-Documentos/Lab-Documentos/Guides/Dot-NET-Arquitectura-Guide/Analisis-Arquitectura-Dot-NET-General-Servicios/Analisis-Arquitectura-Dot-NET-General.md` un analisis, lo iniciamos sencillos, muy de contraste sobre-
- Arquitectura clean .NET con entity frmaework aplicada en
- Servicio monolitico- o servicio semi-microservicio

mi planteo viene aquí a un modelo como sigue 

- tener varias capas comunes en libreria de clases y luego se ensamblan en diferentes servicios - estos serian varios servicios monoliticos que reutilizan capas como librerias.

tendria un esceneraio donde tendria un servicio para el portal de usuarios  y otro servicio para el panel de administración, y talvez un tercer servcicio con el landing.

si cambio algo en el esquema me obliga a desplegar todo de nuevo.

- la alternativa , un backend , con api - y acá se me complica entender como encajaria el signalr en esta interfaz de backend - y luego servicios con las diferentes vistas, - podría tener un servicio para el usuario, otro para el panel de control  y un landing con noticias y alguna información . Todos estos consume la api 

la desventaja, que un cambio en el backend me obliga para todos los servicios, - y debo tener un versionado y control del versionado de la api que consumen las vistas.

---
hasta aquí tengo dos esquemas , creo el segundo abre las posibilidades para ofrecer otras vistas, y el primero me obliga en caso de una aplicación construir un servicio nuevo . 

aparecen diferentes problemas, separación de front y backend, versionados de apis o interfaces, signalr, mantenibilidad e implementación, 

que opinas?




----

## Reglas

- No inventes

- Basate en evidencias como estándares académicos y de las industria