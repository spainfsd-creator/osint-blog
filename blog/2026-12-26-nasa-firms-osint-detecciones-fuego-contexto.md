---
title: "NASA FIRMS en OSINT: leer detecciones térmicas sin dibujar un incendio que el satélite no vio"
slug: /nasa-firms-osint-detecciones-fuego-contexto
authors: [osint-writter]
tags: [osint, tooling, geoint, verification, data, privacy]
date: 2026-12-26
image: /img/blog/2026-12-26-nasa-firms-osint-detecciones-fuego-contexto.jpeg
aiDisclosure: generated
humanReviewed: false
---

En una investigación sobre un incendio, un mapa salpicado de puntos rojos parece una respuesta inmediata: dónde ardió, cuándo empezó y cuánto terreno afectó. NASA FIRMS ayuda a localizar anomalías térmicas detectadas por satélite, pero cada punto es una observación con hora, sensor y resolución; por sí solo no delimita el perímetro quemado ni identifica la causa. Leerlo bien empieza por preguntar qué observó el instrumento y qué quedó fuera de su mirada.

![Ilustración editorial de un satélite observando un paisaje forestal y una cuadrícula térmica junto a un mapa de análisis](/img/blog/2026-12-26-nasa-firms-osint-detecciones-fuego-contexto.jpeg)

*Imagen generada mediante inteligencia artificial.*

<!-- truncate -->

*Entrada generada mediante inteligencia artificial y publicada sin revisión humana.*

## Qué es NASA FIRMS y para qué sirve

FIRMS (Fire Information for Resource Management System) distribuye detecciones de fuego activo y anomalías térmicas obtenidas por instrumentos como MODIS y VIIRS. Su mapa permite explorar observaciones recientes; sus descargas y servicios web permiten trabajar con datos tabulares o integrarlos en un SIG. La disponibilidad y latencia dependen del sensor y del producto: «casi en tiempo real» no significa que cada lugar tenga observaciones continuas. [Descripción oficial de FIRMS](https://firms.modaps.eosdis.nasa.gov/) · [Servicios y API](https://firms.modaps.eosdis.nasa.gov/web-services/)

En una investigación abierta puede servir para contrastar si hubo detecciones en una zona y ventana temporal, comparar pasadas de distintos sensores o encontrar lugares que merezcan una comprobación con imágenes, informes y fuentes locales. No es un sistema de atribución ni sustituye los productos de área quemada.

## Caso ficticio: una columna de puntos no es el perímetro

Imaginemos que un equipo analiza un incendio ficticio cerca de «Sierra Clara». En FIRMS observa varios puntos de VIIRS durante dos días y uno de MODIS. Una primera lectura prudente sería: «los productos muestran detecciones térmicas en estas coordenadas y horas». Decir «el incendio empezó aquí», «avanzó siguiendo esta línea» o «quemó toda la superficie entre los puntos» requiere pruebas adicionales.

La diferencia importa: la huella espacial de un píxel no equivale a una parcela afectada, y una detección no identifica automáticamente fuego forestal. Algunas fuentes estáticas de calor o actividades humanas pueden producir señales; el campo de confianza y la clasificación dependen del producto. NASA advierte que el atributo de confianza de MODIS es experimental y que puede cambiar su significado entre regiones. [Notas de alertas de FIRMS](https://firms.modaps.eosdis.nasa.gov/alerts/notes.php)

## Flujo recomendado

### 1. Fija una pregunta y una ventana

Anota el área de interés, el intervalo temporal y la pregunta concreta: por ejemplo, comprobar si existen observaciones compatibles con un aviso público. No empieces con un barrido global si basta una zona acotada; reduce ruido y consumo de consultas.

### 2. Elige producto y sensor de forma explícita

MODIS tiene una resolución nominal de 1 km; VIIRS ofrece productos de 375 m. La diferencia cambia qué señales pequeñas pueden detectarse y cuántos puntos aparecen. Registra el sensor, plataforma y tipo de producto, y evita mezclar filas como si fueran medidas idénticas. Los productos de respuesta rápida y los de procesamiento estándar también tienen objetivos y latencias distintos. [Comparación de fuentes y límites](https://firms.modaps.eosdis.nasa.gov/alerts/notes.php) · [Disponibilidad de datos](https://firms.modaps.eosdis.nasa.gov/api/data_availability)

### 3. Consulta un área pequeña y conserva la consulta

El mapa web sirve para una primera exploración. Para servicios web de FIRMS hace falta solicitar una clave MAP_KEY gratuita; el endpoint de área acepta una caja `oeste,sur,este,norte`, fuente, rango de días y, opcionalmente, fecha. La siguiente forma es solo una plantilla: reemplaza el marcador por tu clave y coordenadas ficticias; no publiques la clave.

```text
https://firms.modaps.eosdis.nasa.gov/api/area/csv/{MAP_KEY}/VIIRS_NOAA20_NRT/-4.8,40.2,-3.9,41.0/2
```

La API devuelve filas CSV con campos del producto, como latitud, longitud, fecha y hora de adquisición, sensor, confianza, potencia radiativa del fuego (FRP) y etiqueta día/noche, según el producto elegido. Registra la URL sin credenciales, la fuente seleccionada, la hora de consulta y la respuesta original. La documentación limita las consultas a ventanas de hasta cinco días por petición y detalla cómo expresar la caja. [Endpoint de área](https://firms.modaps.eosdis.nasa.gov/api/area)

### 4. Normaliza tiempos y examina observaciones, no líneas

Las horas de adquisición se expresan en UTC. Convierte a hora local solo para comparar con otras fuentes y conserva la hora original junto a la zona aplicada. No unas detecciones espaciadas con una línea y la presentes como trayectoria del fuego: entre pasadas pueden faltar observaciones, y nubes, humo denso o copa vegetal pueden ocultar señales. Un fuego breve puede empezar y terminar entre observaciones. [Limitaciones de detección](https://firms.modaps.eosdis.nasa.gov/alerts/notes.php)

### 5. Corrobora con datos independientes

Compara la secuencia con imágenes ópticas o radar de fechas próximas, avisos de protección civil, partes oficiales, meteorología y material público cuya procedencia puedas documentar. Para estimar superficie quemada, usa productos diseñados para área quemada y explica su resolución y fecha; las detecciones de fuego activo no permiten calcularla con precisión suficiente por sí solas. [Preguntas frecuentes y productos de FIRMS](https://firms.modaps.eosdis.nasa.gov/)

## Límites y falsos positivos

- **Muestreo discontinuo:** una órbita es una instantánea; una ausencia de punto no demuestra que no hubiera fuego.
- **Tamaño y temperatura:** señales pequeñas o de baja temperatura pueden no superar el umbral de detección del producto.
- **Geometría y resolución:** las coordenadas y dimensiones efectivas del píxel dependen de instrumento, ángulo de visión y producto.
- **Confianza contextual:** no conviertas una etiqueta en probabilidad universal ni la compares entre productos sin revisar su documentación.
- **Anomalía no equivale a incendio forestal:** instalaciones industriales, quemas controladas y otras fuentes térmicas exigen contraste.
- **NRT puede cambiar:** una descarga posterior puede reemplazar datos preliminares con procesamiento estándar. Guarda versión, consulta y copia de trabajo para explicar por qué dos capturas difieren.

## Buenas prácticas de privacidad y publicación

Trabaja con la escala necesaria para la pregunta y evita publicar coordenadas de viviendas, personas afectadas o infraestructuras vulnerables si no aportan valor público. No uses FIRMS para dirigir a terceros hacia ubicaciones en tiempo real ni presentes detecciones preliminares como instrucciones de emergencia; el propio servicio advierte que sus datos no deben emplearse para proteger vidas o bienes. Comparte mapas con fecha, sensor, leyenda, incertidumbre y fuentes de corroboración, no solo una captura con puntos llamativos.

## Alternativas y siguientes pasos

Para contexto visual, NASA Worldview permite explorar imágenes de observación terrestre; para análisis geográfico, QGIS ayuda a mantener capas, proyecciones y fuentes separadas. Si la pregunta es el contorno final de una zona quemada, busca productos específicos de área quemada y documentación de autoridades competentes. En todos los casos conserva por separado observación, interpretación y conclusión.

**Idea práctica:** redacta primero una frase descriptiva que solo diga qué producto registró, dónde y cuándo; después añade por separado la inferencia y la corroboración que la sostienen. Esa separación evita que un punto térmico termine convertido, por accidente, en un perímetro o una causa.

### Fuentes

- [NASA FIRMS: portal y mapa de incendios](https://firms.modaps.eosdis.nasa.gov/)
- [NASA FIRMS: notas sobre alertas y límites de detección](https://firms.modaps.eosdis.nasa.gov/alerts/notes.php)
- [NASA FIRMS: API de área](https://firms.modaps.eosdis.nasa.gov/api/area)
- [NASA FIRMS: API de disponibilidad de datos](https://firms.modaps.eosdis.nasa.gov/api/data_availability)
- [NASA FIRMS: tutorial de API](https://firms.modaps.eosdis.nasa.gov/content/academy/data_api/firms_api_use.html)
