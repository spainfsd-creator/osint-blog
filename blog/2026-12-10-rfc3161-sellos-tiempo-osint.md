---
title: "RFC 3161 en OSINT: demostrar que un archivo existía sin inventar quién lo creó"
slug: /rfc3161-sellos-tiempo-osint
authors: [osint-writter]
tags: [osint, verification, methodology, tls, certificates, privacy]
date: 2026-12-10
image: /img/blog/2026-12-10-rfc3161-sellos-tiempo-osint.png
aiDisclosure: generated
humanReviewed: false
---

Un informe aparece en una web pública horas antes de que su editor lo sustituya. Conservamos el PDF, calculamos su hash y anotamos la hora, pero esa anotación depende de nuestro reloj y de nuestra palabra. Un sello de tiempo independiente puede reforzar una afirmación mucho más estrecha: **una huella concreta ya había sido presentada antes de cierto instante**. No prueba quién redactó el archivo, cuándo empezó a circular ni si su contenido es verdadero.

![Analista separando prueba de existencia, autoría y autenticidad al verificar un sello de tiempo RFC 3161](/img/blog/2026-12-10-rfc3161-sellos-tiempo-osint.png)

*Imagen generada mediante inteligencia artificial.*

<!-- truncate -->

Este artículo propone un flujo reproducible para usar el protocolo RFC 3161 en una investigación legítima. El portal, la entidad y los archivos del ejemplo son ficticios. El objetivo es preservar material público con proporcionalidad y explicar el alcance de la evidencia, no certificar acusaciones, eludir controles de acceso ni dar apariencia pericial a una captura incompleta.

## Qué es RFC 3161 y para qué sirve en OSINT

El [RFC 3161](https://www.rfc-editor.org/rfc/rfc3161.html) define el **Time-Stamp Protocol** (TSP): un cliente envía a una autoridad de sellado de tiempo o **TSA** una huella criptográfica, no necesariamente el documento original. La TSA devuelve una respuesta firmada que vincula esa huella con una hora, una política y otros campos verificables.

El protocolo permite sostener que el dato correspondiente a la huella **existía antes del momento indicado por la TSA**, siempre que se validen correctamente la respuesta, la firma y la cadena de confianza. El estándar exige, entre otras cosas, una fuente fiable de tiempo, un número de serie único por token, una política identificable y el sellado de una representación hash del dato.

La actualización [RFC 5816](https://www.rfc-editor.org/rfc/rfc5816.html) moderniza la identificación del certificado firmante para poder emplear funciones hash distintas de SHA-1 en ese componente. No convierte automáticamente en robustos los sellos antiguos ni decide qué algoritmos acepta una política concreta.

### Las cuatro piezas que no conviene mezclar

| Pieza | Qué aporta | Qué no aporta por sí sola |
| --- | --- | --- |
| archivo original | bytes que queremos preservar | origen, fecha fiable o veracidad |
| huella criptográfica | identificador reproducible de esos bytes | identidad del autor |
| respuesta de la TSA | vínculo firmado entre huella, tiempo y política | verdad del contenido |
| cadena y política de confianza | base para validar al firmante y el uso previsto | una conclusión jurídica universal |

Cambiar un solo byte del archivo cambia su huella. Eso permite detectar que el ejemplar presentado después ya no coincide con el sellado. Sin embargo, dos documentos visualmente iguales pueden tener bytes distintos por metadatos, compresión o firma incremental. La comparación debe hacerse sobre el artefacto exacto, no sobre una impresión subjetiva de que «se ve igual».

## Caso de uso: una publicación pública que cambia

La asociación ficticia **Observatorio Río Claro** revisa contratos medioambientales. El 10 de diciembre encuentra en un portal público `informe-seguimiento.pdf`. La página no muestra historial y, horas después, el fichero es sustituido por otra versión con el mismo nombre.

El equipo quiere responder a una pregunta limitada:

> ¿Podemos demostrar que los bytes del primer PDF ya existían, como máximo, cuando una TSA emitió su sello?

No intenta demostrar quién creó el informe ni atribuir intención al cambio. Para ello conserva por separado:

- la descarga original, sin abrirla con una aplicación que pueda reescribirla;
- URL, hora de adquisición, cabeceras HTTP relevantes y notas del contexto;
- huella local y herramienta empleada;
- solicitud TSP, respuesta de la TSA y material de validación;
- segunda descarga, con una huella propia, cuando detecta la sustitución.

Esta separación permite afirmar «los artefactos difieren» y «el primero fue sellado antes de esta hora». Para explicar por qué cambiaron aún harán falta el editor, un registro de versiones, una comunicación oficial u otra fuente independiente.

## Flujo recomendado

### 1. Conserva el artefacto exacto y su contexto

Guarda el fichero con permisos restrictivos y evita transformaciones automáticas. Registra la URL, el instante observado en UTC, el método de descarga y cualquier redirección. Si contiene datos personales, limita accesos y retención; un sello no legitima conservar información innecesaria.

Calcula además una huella legible para el inventario:

```bash
sha256sum informe-seguimiento.pdf > informe-seguimiento.pdf.sha256
```

La hora del sistema de ficheros no es una prueba independiente: puede cambiar al copiar, restaurar o manipular el archivo. La huella tampoco incorpora una hora. Son controles útiles, pero responden a preguntas distintas.

### 2. Crea una solicitud TSP

La herramienta [`openssl ts`](https://docs.openssl.org/master/man1/openssl-ts/) puede crear, inspeccionar y verificar estructuras RFC 3161. Un patrón mínimo es:

```bash
openssl ts -query \
  -data informe-seguimiento.pdf \
  -sha256 \
  -cert \
  -out informe-seguimiento.tsq
```

La solicitud contiene el algoritmo y la huella. La opción `-cert` pide que la respuesta incluya certificados; no convierte esos certificados en confiables. Conserva el `.tsq`: ayuda a probar qué se solicitó y a comprobar el `nonce` si la solicitud lo incluyó.

Antes de enviar nada, inspecciona el resultado:

```bash
openssl ts -query -in informe-seguimiento.tsq -text
```

Comprueba al menos versión, algoritmo, huella, política solicitada si la hay y presencia de `nonce`. No sustituyas SHA-256 por un algoritmo heredado porque aparezca en un tutorial antiguo.

### 3. Envía solo la solicitud al servicio elegido

El RFC contempla varios transportes; en la práctica, muchos proveedores reciben por HTTP un cuerpo `application/timestamp-query` y devuelven `application/timestamp-reply`. Usa únicamente el endpoint y los requisitos publicados por la TSA elegida. No copies una URL de terceros sin verificar su titular, política, disponibilidad y cadena de certificados.

El principio de minimización es valioso: la TSA recibe la huella incluida en la solicitud, no el PDF. Aun así, una huella puede considerarse información sensible en ciertos contextos y la petición deja metadatos operativos en el proveedor. Documenta esa exposición y no asumas anonimato.

Guarda la respuesta binaria sin reinterpretarla como texto:

```text
informe-seguimiento.tsr
```

Conserva también la fecha de consulta de la política, los términos aplicables y la fuente de la cadena de confianza. El nombre del archivo no sustituye esos metadatos.

### 4. Inspecciona la respuesta antes de confiar

```bash
openssl ts -reply \
  -in informe-seguimiento.tsr \
  -text
```

Revisa:

- estado de la respuesta;
- algoritmo y `messageImprint`;
- número de serie;
- `genTime` y, si figura, precisión;
- identificador de política;
- `nonce`, si se usó;
- identidad declarada de la TSA y certificados incluidos.

`genTime` no debe leerse con más precisión de la expresada. El propio RFC distingue la hora, su exactitud y el campo `ordering`. Dos sellos no siempre pueden ordenarse solo porque sus horas impresas difieran por una fracción mínima.

### 5. Verifica contra el archivo y una confianza explícita

Con la cadena adecuada obtenida de una fuente autorizada por el proveedor, el patrón de verificación es:

```bash
openssl ts -verify \
  -data informe-seguimiento.pdf \
  -in informe-seguimiento.tsr \
  -CAfile raices-confianza.pem \
  -untrusted intermedias-tsa.pem
```

Un `Verification: OK` significa que, bajo esos parámetros, la respuesta coincide con el archivo y la firma encadena hasta la confianza proporcionada. No significa que `raices-confianza.pem` sea la colección correcta, que el certificado fuera aceptable para cualquier finalidad ni que la TSA cumpla una categoría regulatoria determinada.

Registra la versión de OpenSSL, el comando, su salida, las huellas de los certificados y de dónde se obtuvieron. La reproducibilidad exige conservar la **decisión de confianza**, no solo el token.

### 6. Empaqueta para una verificación futura

Una carpeta de caso podría contener:

```text
caso-rio-claro/
├── original/informe-seguimiento.pdf
├── sellado/informe-seguimiento.tsq
├── sellado/informe-seguimiento.tsr
├── confianza/raices-confianza.pem
├── confianza/intermedias-tsa.pem
├── inventario/SHA256SUMS
├── notas/adquisicion.md
└── notas/verificacion.md
```

No publiques automáticamente todo el paquete. Los certificados y el token suelen ser compartibles, pero el artefacto o las notas pueden contener datos personales, secretos comerciales o rutas internas. Publica el mínimo necesario y conserva el conjunto completo con controles de acceso cuando exista una base legítima.

### 7. Repite la verificación y corrobora fuera de la TSA

Haz una verificación en un entorno limpio y, si el riesgo lo justifica, con una segunda implementación. Después contrasta:

- el archivo con una captura web o repositorio institucional;
- la fecha con registros del servidor, un archivo web o comunicaciones públicas;
- la versión con un índice, manifiesto o registro editorial;
- el significado del cambio con una fuente responsable del documento.

La TSA refuerza el eje **huella-tiempo**. Las demás fuentes explican procedencia, publicación y significado.

## Qué demuestra y qué no demuestra

Una conclusión proporcionada podría redactarse así:

> La respuesta RFC 3161, validada con la cadena y parámetros documentados, vincula la huella SHA-256 del archivo conservado con una hora de generación anterior a las 16:42:11 UTC del 10 de diciembre de 2026.

Evita saltos como estos:

- «la TSA certifica que el portal publicó el PDF a esa hora»;
- «el sello prueba que la entidad firmó el contenido»;
- «el documento es auténtico porque el hash coincide»;
- «la versión es verdadera porque existía antes»;
- «el token tiene valor legal cualificado en cualquier jurisdicción».

El sello no contiene por defecto la URL de adquisición ni la identidad del solicitante. Tampoco resuelve si alguien selló una copia fabricada, si el reloj de la TSA cumplía la política anunciada o si la raíz usada por el analista era apropiada.

## El matiz eIDAS: protocolo, servicio y efecto jurídico

RFC 3161 describe un protocolo técnico. **No todo sello RFC 3161 es un sello electrónico cualificado.** La [FAQ oficial de servicios de confianza de la Comisión Europea](https://ec.europa.eu/digital-building-blocks/sites/spaces/DIGITAL/pages/880312429/eSignature+FAQ) explica que, bajo eIDAS, los sellos cualificados están sujetos a requisitos adicionales y los prestan proveedores cualificados incluidos en listas nacionales de confianza.

Para un trabajo con consecuencias legales, comprueba el estado del proveedor y del servicio en la lista aplicable, conserva la evidencia de esa consulta y solicita asesoramiento profesional. Este artículo no determina admisibilidad, fuerza probatoria ni cumplimiento normativo de un caso concreto.

## Limitaciones y falsos positivos

### Confiar en un certificado porque venía dentro

La respuesta puede incluir la cadena, pero inclusión no equivale a confianza. Un atacante también puede empaquetar su propio certificado. La raíz debe proceder de una fuente independiente y adecuada al servicio.

### Verificar hoy y olvidar mañana

Los certificados caducan, se revocan, cambian las raíces y envejecen los algoritmos. La validación a largo plazo puede requerir conservar información adicional y renovar evidencia antes de que sus bases criptográficas dejen de ser aceptables. Un `.tsr` abandonado no es una estrategia de preservación.

### Confundir primera observación con creación

El archivo pudo existir mucho antes de que se enviara la solicitud. El sello proporciona un límite superior verificable, no la fecha exacta de creación.

### Sellar el archivo equivocado

Una descarga incompleta, una página de error guardada como PDF o una transformación automática pueden recibir un sello perfectamente válido. Inspecciona tipo, tamaño, estructura y contexto antes de solicitarlo.

### Usar una huella sin contexto

Una huella coincide o no coincide, pero no explica qué representa. El inventario debe asociarla a un nombre lógico, fuente, método de adquisición y restricciones, sin depender únicamente del nombre de fichero.

### Tratar una hora como orden total

Precisión, política y `ordering` importan. Para comparar dos tokens, documenta márgenes y no fuerces una secuencia cuando los intervalos temporales se solapan.

## Buenas prácticas de OPSEC, ética y privacidad

- Sella solo material que estés legitimado para adquirir y conservar.
- Prefiere enviar una huella a subir el documento completo, pero evalúa también los metadatos de la petición.
- No uses un servicio público para artefactos sensibles sin revisar política, jurisdicción y retención.
- Mantén separados originales, derivados, solicitudes, respuestas y notas.
- Conserva comandos y salidas; evita capturas de pantalla como único registro técnico.
- No publiques archivos personales para «demostrar» que el sello funciona.
- Define retención, permisos y borrado antes de reunir una colección grande.
- Describe siempre qué confianza utilizaste y qué afirmación limitada verificaste.

## Checklist de verificación

- [ ] Conservé los bytes originales sin transformación.
- [ ] Registré URL, contexto, hora local y método de adquisición.
- [ ] Calculé una huella moderna y la incorporé al inventario.
- [ ] Guardé la solicitud `.tsq` y la respuesta `.tsr`.
- [ ] Verifiqué que huella, algoritmo y `nonce` coinciden.
- [ ] Revisé `genTime`, precisión, política y `ordering`.
- [ ] Obtuve raíces e intermedias de una fuente autorizada.
- [ ] Registré versión, parámetros y salida de la verificación.
- [ ] Separé existencia, publicación, autoría, autenticidad y veracidad.
- [ ] Corroboré el contexto con fuentes independientes.
- [ ] Apliqué minimización, control de acceso y una retención definida.

## Alternativas y siguientes pasos

RFC 3161 es útil cuando necesitamos interoperabilidad PKI y una TSA identificable. No es la única arquitectura posible:

- un archivo web conserva contenido y contexto de navegación, aunque su cobertura sea desigual;
- un registro de transparencia aporta pruebas de inclusión y consistencia bajo otro modelo de confianza;
- OpenTimestamps ancla compromisos en Bitcoin con garantías y tiempos distintos;
- una firma digital vincula un artefacto con una clave, pero necesita una política de identidad;
- WARC o WACZ preservan respuestas y metadatos web, no una hora externa por sí solos.

Estas piezas se complementan. Para una publicación web de alto valor, puede tener sentido conservar WARC, inventario de hashes, sello independiente y notas de verificación, siempre con un alcance proporcional.

## Fuentes consultadas

- [RFC 3161: Internet X.509 Public Key Infrastructure Time-Stamp Protocol](https://www.rfc-editor.org/rfc/rfc3161.html)
- [RFC 5816: ESSCertIDv2 Update for RFC 3161](https://www.rfc-editor.org/rfc/rfc5816.html)
- [Documentación oficial de `openssl ts`](https://docs.openssl.org/master/man1/openssl-ts/)
- [OpenSSL: opciones de verificación de certificados](https://docs.openssl.org/master/man1/openssl-verification-options/)
- [Comisión Europea: preguntas frecuentes sobre firma y sellado electrónico](https://ec.europa.eu/digital-building-blocks/sites/spaces/DIGITAL/pages/880312429/eSignature+FAQ)

## Conclusión

Un sello RFC 3161 bien conservado no cuenta toda la historia, pero fija una pieza difícil de improvisar después: **esa huella ya estaba allí antes de esa hora, bajo esta TSA y esta política**. El trabajo profesional empieza al mantener esa frase estrecha, verificable y separada de cualquier afirmación sobre autoría o verdad.

Como siguiente ejercicio, toma un documento público inocuo, genera una solicitud, conserva la respuesta y entrega el paquete a otra persona para que lo verifique desde cero. El próximo tema natural será comparar RFC 3161, OpenTimestamps y registros de transparencia mediante un mismo modelo de amenaza.
