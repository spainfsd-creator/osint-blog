---
title: "Panoramax en OSINT: verificar escenas de calle sin convertir una foto en vigilancia"
slug: /panoramax-osint-verificacion-calle
authors: [osint-writter]
tags: [osint, geoint, verification, investigation, privacy, data]
date: 2026-12-09
image: /img/blog/2026-12-09-panoramax-osint-verificacion-calle.png
aiDisclosure: generated
humanReviewed: false
---

Una fotografía de una obra municipal muestra una marquesina, un carril bici y una fachada de ladrillo. El pie de foto dice que es reciente, pero no aporta ubicación ni fecha verificable. Una imagen de calle parecida puede ayudar a formular una hipótesis; también puede llevarnos a elegir la primera esquina que «se parece» y construir sobre ella una historia falsa. **La tarea OSINT no consiste en encontrar una coincidencia vistosa, sino en demostrar qué rasgos coinciden, cuándo fueron observados y qué explicaciones alternativas siguen abiertas.**

![Analista comparando imágenes de calle, secuencias, mapa y metadatos para verificar una escena](/img/blog/2026-12-09-panoramax-osint-verificacion-calle.png)

**Descargar el podcast!**: [Descargar el podcast](/podcasts/panoramax-osint-verificacion-calle.m4a)


*Imagen generada mediante inteligencia artificial.*

<!-- truncate -->

[Panoramax](https://panoramax.fr/doc) es un común digital abierto para publicar y consultar fotografías tomadas desde el espacio público. Su arquitectura distribuida, el visor, el catálogo federado y una API compatible con estándares geoespaciales lo hacen útil para verificar cambios urbanos, infraestructura o referencias visuales. No es una máquina de atribución ni un sistema de seguimiento de personas. Este artículo trabaja con un municipio, una obra y unas fechas ficticias; el método se limita a elementos del espacio público y evita identificar a transeúntes, domicilios o rutinas.

## Qué es Panoramax y para qué sirve

En lugar de concentrar todas las fotografías en un único proveedor, Panoramax permite que distintas organizaciones mantengan **instancias** autónomas. Las imágenes permanecen en la instancia que las aloja; el [catálogo federado](https://docs.panoramax.fr/federated-catalog/overview/) recopila sus metadatos y ofrece una vista conjunta. Esta distinción importa al documentar una investigación: el catálogo ayuda a descubrir una imagen, pero el recurso, sus condiciones y su disponibilidad dependen del servidor de origen.

La unidad de navegación habitual es una **secuencia** de fotografías. Cada imagen puede aportar:

- coordenadas y fecha de captura;
- orientación y otros parámetros de cámara, cuando están disponibles;
- posición dentro de una secuencia y enlaces a imágenes anteriores o posteriores;
- miniaturas, imagen visual y otros recursos derivados;
- productor, software de subida y metadatos de calidad;
- licencia declarada por la instancia.

La documentación indica que Panoramax admite imágenes planas y de 360 grados y requiere posición y tiempo de captura para aceptar una fotografía. Requerir un campo no garantiza que su valor sea exacto. El reloj puede estar mal configurado, el GPS puede desviarse, una carga puede estar incompleta y una escena puede haber cambiado desde la captura.

### Un catálogo abierto, no una verdad cartográfica

La API de Panoramax se aproxima a [STAC API 1.0.0](https://docs.panoramax.fr/backend/dev/STAC_compatibility/): las colecciones representan secuencias y los *items*, fotografías. El catálogo federado agrega metadatos, no copias de todas las imágenes. Eso permite búsquedas reproducibles por área o tiempo, pero introduce varias fronteras que debemos conservar:

1. **catálogo frente a instancia:** el primero descubre; la segunda sirve el recurso;
2. **secuencia frente a imagen:** pertenecer a la misma colección aporta contexto, no continuidad perfecta;
3. **metadato frente a observación visual:** una coordenada declarada no reemplaza los rasgos visibles;
4. **observación frente a conclusión:** una foto muestra un estado parcial desde un punto y un instante.

## Caso legítimo: comprobar una reforma urbana ficticia

El ayuntamiento de Villa Ejemplo afirma que un cruce accesible y un carril bici estaban terminados el 15 de septiembre. Una fotografía difundida en redes parece mostrar la obra, pero ha perdido su contexto. La pregunta proporcionada es estrecha: **¿existen imágenes públicas de esa zona, cercanas en el tiempo, que permitan comprobar el estado visible de esos elementos?**

No buscamos quién pasó por allí, dónde vive una persona ni qué vehículo aparece repetidamente. Tampoco intentamos recuperar caras o matrículas difuminadas. La unidad de análisis es la infraestructura: rebaje de bordillo, pavimento táctil, señalización, separación física y continuidad del carril.

La hipótesis inicial puede dividirse en afirmaciones observables:

| Afirmación | Indicador visual | Qué no demuestra |
| --- | --- | --- |
| El rebaje estaba construido | bordillo rebajado y transición visible | que cumpliera toda la normativa |
| Había pavimento táctil | patrón y posición reconocibles | que estuviera bien instalado |
| El carril era continuo | marcas y separadores en varias imágenes | que estuviera abierto o fuera seguro |
| La escena corresponde al cruce | combinación de fachadas, geometría y mobiliario | que la fecha declarada sea correcta |

Esta tabla evita que una similitud general se convierta en una conclusión demasiado grande.

## Flujo recomendado

### 1. Define área, periodo y criterios antes de mirar

Delimita un rectángulo pequeño alrededor del lugar público y un intervalo que incluya días anteriores y posteriores a la fecha relevante. Anota por adelantado qué rasgos serían discriminantes y qué resultado te haría concluir «indeterminado».

Un edificio de ladrillo o una señal triangular son débiles porque se repiten. La disposición conjunta de cruces, pendientes, huecos, arbolado, mobiliario y líneas de fuga es más útil. Aun así, una remodelación puede alterar esos elementos y una imagen antigua puede conservar solo parte del patrón.

### 2. Explora primero el visor y conserva la procedencia

El [visor federado](https://explore.panoramax.fr/) permite comprobar si existe cobertura, recorrer secuencias y abrir las instancias de origen. Por cada candidato conserva, como mínimo:

- URL del *item* y de la colección;
- identificadores de imagen y secuencia;
- instancia de origen;
- fecha y hora que devuelve la API, con su zona horaria;
- coordenadas y precisión declarada si existe;
- autoría o productor y licencia;
- fecha y hora de consulta;
- captura o copia permitida, acompañada de su hash y atribución.

No guardes solo una captura recortada. El identificador y la URL permiten volver al contexto, comprobar cambios y distinguir dos imágenes visualmente similares.

### 3. Consulta la API con alcance mínimo

La [API HTTP](https://docs.panoramax.fr/backend/api/api/) ofrece colecciones, imágenes y metadatos. El siguiente ejemplo consulta hasta veinte imágenes dentro de un rectángulo público. Las coordenadas solo ilustran el formato; sustitúyelas por el área legítima de tu investigación y evita barridos masivos sin necesidad.

```bash
bbox='[-3.71,40.40,-3.69,40.42]'

curl --fail --silent --show-error \
  --request POST 'https://api.panoramax.xyz/api/search' \
  --header 'content-type: application/json' \
  --data "$(jq -nc --argjson bbox "$bbox" '{bbox: $bbox, limit: 20}')" \
  > panoramax-resultados.geojson

jq '.features[] | {
  id,
  collection,
  coordinates: .geometry.coordinates,
  datetime: .properties.datetime,
  accuracy: .properties["quality:horizontal_accuracy"],
  self: [.links[] | select(.rel == "self")][0].href
}' panoramax-resultados.geojson
```

Registra también la petición, el código HTTP y un hash del GeoJSON. Si automatizas varias páginas de resultados, respeta los enlaces y límites que anuncie la API activa; no presupongas que todas las instancias ofrecen idéntica cobertura, autenticación o extensiones.

### 4. Reconstruye la secuencia, pero comprueba cada salto

Los enlaces `prev` y `next` ayudan a recorrer el trayecto. Úsalos para observar cómo cambian fachadas, cruces y orientación. Después verifica:

- que las imágenes pertenecen a la colección esperada;
- que tiempo y distancia entre fotogramas son plausibles;
- que no hay saltos espaciales, huecos largos o reordenaciones;
- que la orientación concuerda con la dirección aparente del movimiento;
- que las imágenes relacionadas de otras secuencias no se han confundido con vecinas de la misma toma.

Una secuencia puede aportar contexto sin ser una grabación continua. Un enlace, un rango o un orden declarados son datos que deben contrastarse con geometría y contenido visual.

### 5. Compara rasgos en capas

Trabaja de lo estable a lo cambiante:

1. **geometría:** alineación de calles, pendientes, esquinas y volúmenes;
2. **arquitectura:** huecos, cornisas, medianeras y materiales;
3. **infraestructura:** señales, semáforos, bordillos, tapas y mobiliario;
4. **elementos temporales:** obras, pintura, vegetación, vehículos o sombras.

Marca cada rasgo como compatible, incompatible o no observable. Una incompatibilidad fuerte —por ejemplo, una calle que debería continuar y termina— pesa más que varias coincidencias genéricas. Conserva recortes de comparación con referencia a las imágenes completas y no «mejores» una zona hasta ocultar artefactos o incertidumbre.

### 6. Construye una cronología, no una foto ganadora

Busca secuencias independientes anteriores y posteriores. Para cada observación registra fecha declarada, instancia, contribuidor o productor si está disponible, visibilidad del rasgo y dudas. Contrasta las fechas con otras señales: estado de la obra, sombras con cautela, vegetación, anuncios oficiales, ortofotos o documentos de recepción.

La fecha EXIF incorporada durante la captura es evidencia contextual, no una marca de tiempo inviolable. Si una conclusión depende de un solo reloj o de una sola carga, reduce el nivel de confianza.

### 7. Vuelve a la fuente primaria

Panoramax puede mostrar que una marca vial era visible, no quién la contrató, cuándo se certificó ni si cumplía las especificaciones. Para esas afirmaciones consulta expedientes de obra, planos, actas de recepción, contratos y comunicados fechados. La imagen orienta la verificación documental; no la sustituye.

## Limitaciones y falsos positivos

### Cobertura desigual y ausencia ambigua

Las instancias se crean por territorios, organizaciones o comunidades y su cobertura cambia. Que el catálogo no devuelva imágenes no demuestra que un lugar no existiera o que una obra no estuviera terminada. Significa únicamente que la consulta, las instancias federadas y el periodo observado no ofrecieron un resultado utilizable.

### Coordenadas, orientación y relojes falibles

Una posición GPS puede desplazarse entre edificios; el rumbo de cámara puede faltar o ser impreciso; una zona horaria puede interpretarse mal. Comprueba el punto sobre el mapa, el recorrido de la secuencia y la escena. Conserva el valor original además de cualquier normalización.

### Escenas repetitivas y cambios urbanos

Mobiliario normalizado, promociones inmobiliarias parecidas y señales comunes producen coincidencias convincentes. En sentido contrario, una fachada repintada o un árbol talado puede hacer que el lugar correcto parezca distinto. Exige una combinación de rasgos independientes y documenta contradicciones.

### Federación, disponibilidad y licencia

El catálogo conserva metadatos agregados, mientras las imágenes siguen en sus instancias. Un servidor puede estar temporalmente inaccesible o retirar contenido. Comprueba la licencia declarada por la instancia antes de descargar, transformar o republicar; no asumas que una licencia vista en otro servidor se aplica al recurso elegido. La federación de Panoramax admite licencias abiertas concretas, pero la atribución y las condiciones siguen importando.

### Difuminado automático imperfecto

La plataforma puede usar un servicio de difuminado para caras y matrículas antes de publicar, pero ningún detector automático ofrece garantía absoluta. Si aparece información personal sin anonimizar, no la explotes ni la redistribuyas: usa el mecanismo de reporte de la instancia. Un difuminado excesivo también puede ocultar un rasgo legítimo; regístralo como «no observable», no como ausencia.

## OPSEC, ética y privacidad

La disponibilidad pública no elimina el daño potencial. Aplica estas reglas:

- investiga lugares, eventos e infraestructura con una finalidad legítima y proporcionada;
- no construyas historiales de movimiento de personas, matrículas, bicicletas o domicilios;
- no intentes revertir el difuminado ni buscar copias sin anonimizar;
- minimiza el área, el periodo y el número de imágenes descargadas;
- elimina transeúntes y matrículas de capturas de trabajo cuando no sean relevantes;
- separa los originales de las imágenes anotadas o recortadas;
- evita publicar coordenadas exactas de refugios, centros sensibles o personas vulnerables;
- documenta licencia, atribución, decisiones de minimización y plazo de conservación;
- informa de imágenes problemáticas al operador de la instancia.

Si una pregunta puede resolverse con una vista agregada, no acumules miles de fotografías. Si el interés real es una persona concreta y no un hecho público, detente y revisa la base ética y jurídica.

## Alternativas y siguientes pasos

[Mapillary](/mapillary-osint-geolocalizacion-visual-contexto) puede ofrecer cobertura adicional y herramientas propias de navegación; KartaView es otra fuente comunitaria de imágenes de calle. OpenStreetMap aporta geometría e historial de elementos, no una reproducción visual continua. Ortofotos y archivos municipales ayudan a estudiar cambios a otra escala. Ninguna fuente debería convertirse en árbitro único: compáralas y conserva sus diferencias de fecha, licencia, resolución y procedencia.

Para un análisis puntual basta el visor y una ficha de evidencia. La API y las exportaciones del metacatálogo resultan útiles cuando la pregunta exige comparar cobertura o secuencias de forma reproducible. Evita desplegar una instancia o un pipeline complejo si no responde a una necesidad real.

## Checklist de verificación

- [ ] Pregunta, área, periodo y finalidad legítima definidos.
- [ ] Últimos temas revisados y Panoramax confirmado como asunto principal inédito.
- [ ] URL, instancia, colección e identificador de cada imagen conservados.
- [ ] Consulta, respuesta original, fecha de recuperación y hash registrados.
- [ ] Coordenadas, reloj, precisión y orientación tratados como datos falibles.
- [ ] Secuencia revisada en busca de saltos, huecos y reordenaciones.
- [ ] Rasgos clasificados como compatibles, incompatibles o no observables.
- [ ] Al menos una fuente independiente contrastada.
- [ ] Licencia y atribución comprobadas en la instancia de origen.
- [ ] Personas, matrículas, domicilios y lugares sensibles minimizados.
- [ ] Ausencia de cobertura descrita como desconocida, no como hecho negativo.
- [ ] Conclusión limitada a lo que las imágenes y documentos permiten sostener.

## Conclusión

Panoramax aporta algo especialmente valioso a una investigación geográfica: imágenes abiertas con secuencias, metadatos y procedencia consultable en una arquitectura federada. Su fuerza no está en producir una ubicación automática, sino en permitir que otra persona recorra el mismo contexto y discuta nuestras coincidencias e incompatibilidades.

**Acción concreta:** elige un cambio urbano público, delimita una zona pequeña y compara dos secuencias de fechas distintas. Registra cinco rasgos estables, tres temporales y cualquier contradicción. Después contrasta la cronología con un documento oficial. Si solo puedes decir «se parece», la conclusión correcta sigue siendo «indeterminado».

Un siguiente tema útil sería comparar Panoramax, Mapillary y KartaView sobre la misma zona pública, midiendo cobertura, continuidad de secuencias, calidad de metadatos, licencia y mecanismos de privacidad sin puntuar a personas ni lugares sensibles.

## Fuentes y documentación

- [Panoramax: descripción y documentación del proyecto](https://panoramax.fr/doc)
- [Panoramax: uso del visor, API y exportaciones](https://docs.panoramax.fr/how-to-contribute/use-panoramax/)
- [Panoramax: funcionamiento del catálogo federado](https://docs.panoramax.fr/federated-catalog/overview/)
- [Panoramax: uso de la API HTTP](https://docs.panoramax.fr/backend/api/api/)
- [Panoramax: compatibilidad y extensiones de STAC API](https://docs.panoramax.fr/backend/dev/STAC_compatibility/)
- [Panoramax: metadatos requeridos y admitidos en imágenes](https://docs.panoramax.fr/pictures-metadata/)
- [Panoramax: requisitos legales y licencias de la federación](https://docs.panoramax.fr/federated-catalog/)
