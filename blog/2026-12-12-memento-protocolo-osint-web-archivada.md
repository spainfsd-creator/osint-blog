---
title: "Memento en OSINT: viajar por la web archivada sin confundir captura con prueba"
slug: /memento-protocolo-osint-web-archivada
authors: [osint-writter]
tags: [osint, investigation, archives, verification, methodology, privacy]
date: 2026-12-12
image: /img/blog/2026-12-12-memento-protocolo-osint-web-archivada.png
aiDisclosure: generated
humanReviewed: false
---

![Ilustración editorial de un analista OSINT reconstruyendo la evolución de una web mediante una línea temporal de capturas archivadas](/img/blog/2026-12-12-memento-protocolo-osint-web-archivada.png)

**Descargar el podcast!**: [Descargar el podcast](/podcasts/memento-protocolo-osint-web-archivada.m4a)


*Imagen generada mediante inteligencia artificial.*

Una página pública cambia justo después de que un equipo investigador anote una afirmación relevante. El buscador conserva el resultado antiguo, el sitio muestra una versión nueva y varios archivos web ofrecen capturas próximas, pero no idénticas. La pregunta útil ya no es «¿qué dice esta URL?», sino **«qué representación devolvía, según qué archivo y en qué momento de captura?»**. Memento aporta un vocabulario HTTP para formular esa pregunta; no convierte una captura en prueba automática de publicación, autoría o veracidad.

<!-- truncate -->

El [RFC 7089](https://www.rfc-editor.org/rfc/rfc7089.html), publicado en diciembre de 2013 como RFC informativo, define un marco para acceder a estados anteriores de recursos web mediante negociación temporal y mapas de capturas. Consultado el **12 de diciembre de 2026**, el registro de campos HTTP de [IANA](https://www.iana.org/assignments/http-fields/) mantiene `Accept-Datetime` como campo permanente con referencia al RFC 7089. Esto permite describir un flujo interoperable, pero no garantiza que toda web, todo archivo o toda captura lo implemente por completo.

## Qué es Memento y para qué sirve

Memento extiende el modelo habitual de la web con una dimensión temporal. Se apoya en cuatro piezas que conviene registrar por separado:

| Pieza | Notación del RFC | Qué representa | Qué no demuestra |
| --- | --- | --- | --- |
| recurso original | `URI-R` | la URL cuya historia queremos estudiar | que su contenido actual sea el original |
| puerta temporal | `URI-G` | un recurso que negocia por fecha | que exista una captura exacta para la hora pedida |
| memento | `URI-M` | una representación archivada asociada al original | cuándo se publicó por primera vez el contenido |
| mapa temporal | `URI-T` | la lista de capturas conocidas por un servidor | que enumere todos los archivos o toda la historia posible |

Un cliente expresa la fecha preferida mediante la cabecera `Accept-Datetime`. La puerta temporal selecciona una captura que considera adecuada y puede redirigir hacia ella. La respuesta histórica informa de su fecha de archivo con `Memento-Datetime` y enlaza las piezas mediante la cabecera `Link`.

La diferencia entre **fecha solicitada** y **fecha devuelta** es esencial. El RFC deja al servidor el algoritmo de selección: una petición para las 10:00 puede devolver la captura más cercana de las 08:42 o de las 13:15. El resultado debe documentarse como una observación con su hora real, no como una fotografía exacta del instante solicitado.

### Un protocolo, no un archivo universal

Memento no es sinónimo de Wayback Machine ni de un proveedor concreto. El diseño es distribuido: distintos archivos pueden conservar versiones diferentes del mismo recurso y cada uno conoce principalmente su propia colección. Un `TimeMap` ofrece los mementos que ese servidor conoce; no constituye por sí solo un censo global.

El protocolo también distingue el recurso histórico de los elementos añadidos por el archivo. Una barra de navegación, un aviso, JavaScript o imágenes de interfaz pueden proceder del momento de reproducción, no del momento archivado. Además, una página depende de hojas de estilo, scripts, fuentes, imágenes y llamadas a API que quizá se capturaron en otras fechas o no se capturaron nunca.

## Caso de uso: una nota pública que cambia

La asociación ficticia **Observatorio Ribera Abierta** sigue las ayudas públicas destinadas a restaurar un humedal. El 4 de noviembre anota que una página institucional atribuye 2,4 millones de euros a una actuación. El 12 de diciembre, la misma URL muestra 1,8 millones y no ofrece historial visible.

El equipo necesita responder a una cuestión acotada: **¿qué versiones archivadas de esa URL conoce cada archivo y qué cifra aparece en sus representaciones?** No intenta identificar a la persona que hizo el cambio ni atribuir una intención.

La ficha mínima podría ser esta:

| Campo | Valor ficticio |
| --- | --- |
| URL original | `https://www.example.org/proyectos/humedal` |
| fecha preferida | `Mon, 04 Nov 2026 12:00:00 GMT` |
| archivo consultado | nombre y URL del servicio |
| memento devuelto | URL completa de la captura |
| `Memento-Datetime` | fecha real declarada por la respuesta |
| estado HTTP | `200`, redirección, error u otro |
| huella local | SHA-256 de la respuesta conservada |
| observación | cifra visible, recursos ausentes y límites |

Si un archivo devuelve una captura del 3 de noviembre con 2,4 millones y otro una del 6 de noviembre con 1,8 millones, podemos sostener que **las capturas muestran estados distintos en esas fechas de archivo**. No podemos afirmar, sin más fuentes, que el cambio ocurrió exactamente entre ambos instantes, que no hubo estados intermedios o que una cifra sea la correcta.

## Flujo recomendado

### 1. Fija la pregunta y la URL original

Escribe antes de buscar qué afirmación quieres contrastar: un importe, una fecha, una redacción o la presencia de un documento. Conserva la URL tal como se observó, incluidos esquema, ruta y parámetros significativos. `http` y `https`, una barra final, una variante con `www` o una redirección pueden conducir a historias distintas.

Limita el alcance a recursos públicos y pertinentes. No conviertas una investigación documental en seguimiento de personas ni conserves parámetros con identificadores o tokens privados.

### 2. Descubre relaciones Memento

Empieza con una petición `HEAD` o `GET` al recurso y examina `Link`. El modelo de [Web Linking del RFC 8288](https://www.rfc-editor.org/rfc/rfc8288.html) trata cada enlace como una relación tipada entre un contexto y un destino. En Memento interesan, entre otras, las relaciones `original`, `timegate`, `timemap`, `memento`, `first`, `last`, `prev` y `next`; su presencia debe interpretarse en el contexto de la respuesta concreta.

Si ya conoces una puerta temporal, una consulta didáctica con dominio ficticio tendría esta forma:

```bash
curl --silent --show-error --head \
  -H 'Accept-Datetime: Mon, 04 Nov 2026 12:00:00 GMT' \
  'https://archivo.example/timegate/https://www.example.org/proyectos/humedal'
```

No copies una plantilla de URL de un proveedor a otro sin consultar su documentación. Algunos servicios exponen el protocolo en rutas diferentes, otros ofrecen solo una parte y otros no lo implementan.

### 3. Registra la negociación, no solo el HTML final

Guarda, al menos:

1. fecha y zona horaria de la consulta;
2. URL solicitada y `Accept-Datetime` enviado;
3. cadena de redirecciones, sin ocultar saltos;
4. estado y cabeceras de cada respuesta;
5. URL final y `Memento-Datetime`;
6. relaciones `original`, `timegate` y `timemap` observadas;
7. copia de la respuesta pertinente y su huella;
8. herramienta y opciones utilizadas.

Una captura de pantalla es útil para comunicar, pero pierde cabeceras, estados HTTP, destinos de redirección y parte de la estructura. Consérvala como derivado, no como único registro.

### 4. Obtén el TimeMap y construye una cronología

El `TimeMap` permite enumerar capturas conocidas por el servidor. El RFC especifica una serialización en `application/link-format`; la guía de Memento documenta además un formato [JSON TimeMap](https://mementoweb.org/guide/timemap-json/) que incluye, para cada memento, su URI y fecha de archivo.

Normaliza todas las fechas a UTC, pero conserva también el literal original. Ordena por `Memento-Datetime` y marca duplicados, redirecciones, códigos de error y cambios de URL. No elimines silenciosamente capturas repetidas: pueden revelar recapturas, diferencias de respuesta o decisiones del archivo.

### 5. Compara contenido y dependencias

Compara primero elementos estables: título, encabezados, párrafos, enlaces, identificadores y documentos descargables. Después revisa dependencias:

- ¿las imágenes cargan desde la captura o desde la web actual?;
- ¿el CSS o JavaScript procede de otra fecha?
- ¿la cifra estaba en el HTML o llegó desde una API no archivada?;
- ¿la página archivada contiene un aviso del reproductor?
- ¿hubo redirecciones de dominio o ruta?

Las comparaciones de texto deben conservar el original y la regla de extracción. Eliminar navegación, espacios o etiquetas puede ser razonable, pero una transformación no documentada puede crear o esconder diferencias.

### 6. Corrobora fuera del archivo

Busca documentos oficiales fechados, boletines, repositorios, notas de prensa, registros administrativos o copias de terceros. Una captura puede apoyar que un archivo observó una representación; otra fuente debe sostener, cuando sea necesario, el significado material de la afirmación.

Separa en el informe tres capas:

- **observación:** qué devolvió el archivo y cuándo lo fechó;
- **inferencia:** qué cambio parece compatible con las capturas;
- **corroboración:** qué fuente independiente confirma o contradice esa lectura.

## Limitaciones y falsos positivos

### Fecha de captura no equivale a fecha de publicación

`Memento-Datetime` describe la fecha asociada al estado archivado. No demuestra cuándo se redactó, aprobó, publicó por primera vez o leyó el contenido. Un servidor también puede entregar contenido generado, cacheado o personalizado.

### La captura puede estar incompleta

Los rastreadores pueden omitir recursos bloqueados, contenido cargado por JavaScript, formularios, vídeos, peticiones autenticadas o respuestas dependientes de cookies. Una página visualmente rota no prueba que el original estuviera roto; una página visualmente completa tampoco prueba que todas sus dependencias sean coetáneas.

### El TimeMap tiene fronteras

Un mapa enumera las capturas conocidas por ese servicio. Otros archivos, colecciones privadas o sistemas institucionales pueden conservar más versiones. La ausencia de una captura no demuestra que la página no existiera.

### La selección temporal puede sesgar la lectura

Pedir una fecha y aceptar la primera respuesta sin mirar `Memento-Datetime` crea falsa precisión. Compara la distancia temporal, examina capturas anteriores y posteriores y deja explícito si existe un hueco de horas, días o meses.

### Una redirección también es un estado

Los archivos pueden conservar respuestas `3xx`. Saltarlas sin registrarlas puede mezclar dominios, campañas o rutas distintas. Conserva la cadena y distingue la URL original de la URL final observada.

## Buenas prácticas de OPSEC, ética y privacidad

- Trabaja con URLs públicas y una finalidad legítima; no uses archivos web para perfilar rutinas o reconstruir datos personales irrelevantes.
- Evita enviar URLs sensibles a agregadores de terceros: una consulta puede revelar el objeto de la investigación y provocar una nueva captura.
- Usa un entorno separado, sin cookies personales, para abrir contenido archivado; no ejecutes descargas activas por confianza implícita en el archivo.
- Minimiza consultas automatizadas y respeta límites, condiciones y políticas del proveedor.
- Conserva hashes y metadatos de adquisición, pero no publiques colecciones completas si basta un extracto verificable.
- Redacta tokens, correos, identificadores y parámetros que no sean necesarios para sostener la conclusión.
- Etiqueta con claridad las imágenes del reproductor, los recursos vivos y cualquier reconstrucción local.

La seguridad también afecta a los enlaces. El RFC 8288 advierte de riesgos al seguir o confiar automáticamente en relaciones aportadas por terceros. Trata una cabecera `Link` como una afirmación del servidor, valida destinos y no envíes credenciales ni cookies a hosts inesperados.

## Checklist de validación

- [ ] He definido una afirmación concreta y una URL original.
- [ ] He conservado la fecha solicitada y la fecha realmente devuelta.
- [ ] He registrado estados, cabeceras y redirecciones.
- [ ] He distinguido `URI-R`, `URI-G`, `URI-M` y `URI-T`.
- [ ] He comparado capturas anteriores y posteriores.
- [ ] He revisado recursos ausentes, vivos o capturados en otra fecha.
- [ ] He conservado originales, transformaciones y hashes.
- [ ] He consultado más de un archivo o una fuente independiente cuando la conclusión lo exige.
- [ ] He separado observación, inferencia y corroboración.
- [ ] He minimizado datos personales y exposición de la investigación.

## Alternativas y siguientes pasos

Cuando solo necesitas localizar una captura manualmente, la interfaz de un archivo web puede ser suficiente. Para preservar una adquisición propia con respuestas HTTP, WARC o WACZ encajan mejor; para citar una captura institucional, Perma.cc resuelve otra parte del problema; para demostrar que unos bytes existían antes de cierto momento, un sello RFC 3161 responde a una pregunta criptográfica distinta. Ninguna de estas opciones, por sí sola, certifica la verdad del contenido.

El takeaway accionable es sencillo: elige una URL pública no sensible, solicita dos fechas mediante una implementación Memento y crea una tabla con **fecha preferida, `Memento-Datetime`, URI del memento, estado, relaciones, hash y limitaciones**. Si no puedes explicar por qué la fecha pedida y la devuelta difieren, todavía no tienes una cronología defendible.

Como siguiente tema, convendría estudiar cómo comparar capturas WARC/WACZ de forma reproducible sin confundir diferencias del reproductor con cambios del sitio original.

## Fuentes

- [RFC 7089: HTTP Framework for Time-Based Access to Resource States — Memento](https://www.rfc-editor.org/rfc/rfc7089.html)
- [IANA: registro de campos HTTP](https://www.iana.org/assignments/http-fields/)
- [IANA: registro de relaciones de enlace](https://www.iana.org/assignments/link-relations/)
- [RFC 8288: Web Linking](https://www.rfc-editor.org/rfc/rfc8288.html)
- [Memento Guide: Resource Versioning and the Memento Protocol](https://mementoweb.org/guide/howto/)
- [Memento Guide: JSON TimeMaps](https://mementoweb.org/guide/timemap-json/)
