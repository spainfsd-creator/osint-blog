---
title: "OpenSky Network en OSINT: leer trazas aéreas sin confundir cobertura con realidad"
slug: /opensky-network-osint-trazas-aereas-contexto
authors: [osint-writter]
tags: [osint, tooling, verification, data, privacy]
date: 2026-12-19
image: /img/blog/2026-12-19-opensky-network-osint-trazas-aereas-contexto.png
aiDisclosure: generated
humanReviewed: false
---

Un mapa muestra una aeronave que parece desaparecer sobre una frontera y reaparecer minutos después. ¿Ha cambiado de ruta, ha dejado de emitir o simplemente ha salido del alcance de los receptores? OpenSky Network permite consultar observaciones de vigilancia aérea recopiladas por una red comunitaria; la respuesta responsable empieza por separar lo que transmite un transpondedor de lo que inferimos al dibujar una línea entre puntos.

![Investigadora compara una trayectoria aérea no identificable con observaciones ADS-B y huecos de cobertura](/img/blog/2026-12-19-opensky-network-osint-trazas-aereas-contexto.png)

*Imagen generada mediante inteligencia artificial.*

<!-- truncate -->

*Entrada generada mediante inteligencia artificial y publicada sin revisión humana.*

## Qué es OpenSky Network y para qué sirve

OpenSky es una red de sensores y una plataforma de investigación que recoge comunicaciones de vigilancia aérea, principalmente señales Mode S/ADS-B en 1090 MHz, además de otras fuentes como FLARM y ADS-C. Sus datos pueden ayudar a estudiar patrones de tráfico, reconstruir una secuencia observada o comprobar si una hipótesis temporal encaja con las posiciones registradas. La red depende de receptores distribuidos y voluntarios: su mapa representa observaciones disponibles, no una vigilancia uniforme de todo el planeta. [Preguntas frecuentes de OpenSky](https://opensky-network.org/about/faq) · [Descripción de los datos comunitarios](https://essd.copernicus.org/articles/13/357/2021/)

La API suele presentar la información como *state vectors*: estados observados en un momento, con campos como el indicativo, la hora, la posición, la altitud, la velocidad, el rumbo y la fuente de posición. Un vector describe lo que recibió y decodificó la red. No es un plan de vuelo ni una declaración de destino. La documentación también advierte que la API REST no expone todas las clases de datos disponibles en otras interfaces; por ejemplo, sus vectores REST no incluyen posiciones MLAT ni ADS-C. [Documentación REST](https://openskynetwork.github.io/opensky-api/rest.html)

## Caso de uso legítimo: contrastar una cronología ficticia

Imaginemos que un equipo de investigación verifica una afirmación pública sobre un vuelo de carga que habría pasado cerca de un aeropuerto regional a una hora concreta. El objetivo no es identificar a pasajeros, seguir a una persona ni publicar ubicaciones en tiempo real. Es comprobar si las observaciones históricas disponibles son compatibles con una ventana temporal y documentar qué partes de la secuencia faltan.

Una consulta acotada a un rectángulo geográfico y a un instante puede hacerse desde la API, sujeto a sus condiciones y límites vigentes:

```bash
curl 'https://opensky-network.org/api/states/all?lamin=40.0&lomin=-4.5&lamax=41.0&lomax=-3.0&time=1700000000'
```

Las coordenadas y la fecha del ejemplo son ficticias. La respuesta no acredita por sí sola que un vuelo tuviera un propósito determinado. Para analizar un caso real, identifica la fuente, comprueba los términos aplicables, limita el intervalo y guarda la respuesta junto con la hora de consulta y los parámetros utilizados. Evita sondeos repetitivos: la API tiene límites, y la propia documentación dirige los análisis históricos de mayor volumen a sus herramientas y conjuntos de datos correspondientes. [Límites de la API REST](https://openskynetwork.github.io/opensky-api/rest.html#limitations) · [Datos históricos con Trino](https://openskynetwork.github.io/opensky-api/trino)

## Flujo recomendado

1. **Formula una pregunta que pueda refutarse.** Por ejemplo: «¿Hay observaciones de la aeronave identificada en esta zona durante esta ventana?». No empieces con una conclusión como «realizó una operación clandestina».
2. **Acota el análisis.** Anota el intervalo en UTC, el área y los filtros. En un vector, conserva `time_position` y `last_contact` por separado: indican momentos distintos de la observación y del contacto registrado.
3. **Lee los campos con cautela.** Un valor nulo significa que ese campo no está disponible en esa observación. El indicativo puede faltar o cambiar; una matrícula o un tipo de aeronave, cuando se añaden desde una base externa, requieren su propia fuente y fecha.
4. **Distingue medición de reconstrucción.** Una serie de posiciones puede tener huecos. La línea que dibuja el visor entre ellas es una representación, no una observación continua de cada punto del trayecto.
5. **Corrobora la afirmación concreta.** Contrasta la cronología con fuentes independientes adecuadas —por ejemplo, avisos aeronáuticos, comunicados oficiales o registros aeroportuarios publicados— y deja claro qué documento apoya cada parte.
6. **Registra incertidumbre y procedencia.** Conserva la consulta, su fecha, el conjunto de datos o endpoint, la licencia aplicable y las transformaciones que hiciste. Si publicas resultados, cita el trabajo de OpenSky según sus indicaciones. [Citación y uso de datos](https://openskynetwork.github.io/opensky-api/)

## Limitaciones y falsos positivos

- **Un hueco no demuestra un apagado deliberado.** Puede deberse a cobertura, altitud, topografía, receptores no disponibles, tipo de transpondedor o pérdida de paquetes. OpenSky indica que la cobertura es mejor en Europa y Estados Unidos y que, en general, no dispone de datos anteriores a 2013. [FAQ de OpenSky](https://opensky-network.org/about/faq)
- **La posición depende de la fuente.** ADS-B transmite una posición calculada por la aeronave; otras señales pueden aportar información distinta o no aportar posición. No mezcles esos tipos como si fueran mediciones equivalentes.
- **La identidad tiene límites.** Un código ICAO, un indicativo o una ficha de aeronave no siempre se enlazan de forma estable con un operador. Las bases de metadatos pueden ser colaborativas y estar incompletas.
- **El servicio no es un horario comercial.** OpenSky señala que no proporciona horarios, retrasos, cancelaciones ni número de pasajeros. No conviertas una trayectoria observada en una afirmación sobre el propósito del viaje.
- **Cobertura no significa ausencia/presencia absoluta.** Que la plataforma no muestre un avión solo describe lo que esa consulta encontró en la red y el intervalo examinados.

## Buenas prácticas de OPSEC, ética y privacidad

Consulta la licencia y las condiciones antes de automatizar o reutilizar datos. OpenSky exige autorización escrita para usos comerciales o con fines lucrativos, y para integrar su API REST en sistemas operativos; las condiciones pueden cambiar, así que revísalas en la fuente oficial antes de cada proyecto. [Términos y licencia de datos](https://opensky-network.org/about/terms-of-use)

Minimiza la información que guardas y publicas. Evita convertir los datos abiertos en un servicio de seguimiento de personas, publicar ubicaciones sensibles en tiempo real o inferir rutinas privadas a partir de vuelos. Para un informe público, suele bastar una ventana histórica, una zona generalizada y una descripción de cobertura; elimina identificadores que no sean necesarios para sostener la afirmación.

## Alternativas y siguientes pasos

Para contexto de aviación, compara la documentación de OpenSky con fuentes aeronáuticas oficiales y con otros servicios de seguimiento, teniendo presente que cada plataforma usa redes, filtros y políticas distintas. Una coincidencia entre dos mapas no siempre es una corroboración independiente si ambos reutilizan datos subyacentes comunes. Para análisis reproducible, consulta los conjuntos científicos y la documentación de API de OpenSky; para una pregunta operativa o comercial, contacta con la organización y acuerda por escrito el uso autorizado.

La regla práctica: trata cada punto como una recepción fechada, cada hueco como una incertidumbre y cada atribución como una hipótesis pendiente de contraste. Como siguiente lectura, puedes revisar cómo combinar registros públicos y cronologías sin convertir una correlación temporal en causalidad.

## Fuentes

- [OpenSky Network: FAQ](https://opensky-network.org/about/faq)
- [OpenSky Network: REST API](https://openskynetwork.github.io/opensky-api/rest.html)
- [OpenSky Network: términos de uso y licencia](https://opensky-network.org/about/terms-of-use)
- [Schäfer et al., *Crowdsourced air traffic data from the OpenSky Network 2019–2020*, Earth System Science Data (2021)](https://essd.copernicus.org/articles/13/357/2021/)
- [OpenSky Network: API y citación](https://openskynetwork.github.io/opensky-api/)
