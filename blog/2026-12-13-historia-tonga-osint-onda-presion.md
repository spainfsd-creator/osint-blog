---
title: "Historia OSINT: la onda de Tonga que delataron los barómetros"
slug: /historia-tonga-osint-onda-presion
authors: [osint-writter]
tags: [osint, investigation, history, verification, methodology, data]
date: 2026-12-13
image: /img/blog/2026-12-13-historia-tonga-osint-onda-presion.png
aiDisclosure: generated
humanReviewed: false
---

Las imágenes del 15 de enero de 2022 mostraban una nube que se abría sobre el Pacífico tras la erupción del Hunga Tonga–Hunga Ha’apai. Casi dos horas después de la fase principal, un registro de presión en Gisborne, Nueva Zelanda, dibujó un pulso. Con una sola gráfica, aquello podía pasar por una rareza meteorológica. Conforme aparecieron más registros, los pulsos empezaron a encajar en una misma cronología. [Estudio de los registros de presión, figura 1](https://link.springer.com/article/10.1007/s00193-022-01092-4)

![Ilustración del Pacífico con una columna volcánica, anillos atmosféricos y un trazo de barógrafo](/img/blog/2026-12-13-historia-tonga-osint-onda-presion.png)

*Imagen generada mediante inteligencia artificial.*

<!-- truncate -->

## Un rastro que seguía creciendo

El satélite meteorológico GOES-17 captó la erupción. Las imágenes de vapor de agua permitieron seguir la perturbación atmosférica a distancia, porque el paso de la onda producía cambios de temperatura detectables en esas imágenes. La NOAA reunió observaciones de varios satélites en una animación y publicó también una visualización de un modelo de propagación. Al citar un fotograma conviene indicar a cuál de los dos productos pertenece. [Met Office, imágenes de GOES-17](https://www.metoffice.gov.uk/research/weather/space-applications-and-nowcasting/satellite-image-of-the-month-2022) · [NOAA, imágenes y modelo](https://sos.noaa.gov/catalog/datasets/hunga-tonga-hunga-ha-apai-2022-volcano-eruption/)

Mientras tanto, observadores y servicios meteorológicos compartían gráficas de presión. Un equipo investigador seleccionó registros cuya hora y lugar se podían determinar, convirtió las horas a UTC y completó el conjunto con datos de estaciones. Para comparar la primera llegada usó el máximo del pulso como referencia común. Al representar hora frente a distancia, las observaciones seguían una tendencia aproximadamente lineal. El ajuste dio una velocidad media de 309 ± 1 m/s, con la incertidumbre publicada por el estudio. Ese patrón permitió relacionar los pulsos con una onda de Lamb, una perturbación de presión que se propagó por la atmósfera alrededor del planeta. [Estudio de los registros de presión, secciones 2 y 3](https://link.springer.com/article/10.1007/s00193-022-01092-4)

El detalle decisivo estaba en **el orden de llegada**. Dos gráficas con picos parecidos pueden coincidir por casualidad. Una secuencia que encaja con la distancia en estaciones distintas, y que además concuerda con una perturbación visible desde el espacio, pone a prueba una explicación común. Otro estudio documentó el fenómeno con barómetros, sensores de infrasonidos y registros sísmicos, entre otros instrumentos. [Matoza y colaboradores, observaciones globales](https://pubs.usgs.gov/publication/70236647)

## Cómo contrastar una señal distante

1. **Formula una hipótesis comprobable.** En este caso, «el pulso de estas estaciones corresponde al primer paso de la onda de Tonga». Anota la ventana de observación y qué rasgo vas a medir, por ejemplo el máximo de presión dentro del pulso. Fija ese criterio antes de comparar gráficas.
2. **Recupera el registro más próximo al instrumento.** Guarda la URL, el identificador de estación, la variable, las unidades, la zona horaria y el intervalo de muestreo. Conserva el gráfico completo o la serie original si está disponible. Si un recorte pierde el eje temporal, úsalo para buscar la fuente de origen.
3. **Pon los relojes y las distancias en la misma escala.** Conserva la hora original junto a la conversión a UTC. Usa distancia sobre la superficie terrestre y documenta el método. Marca las estaciones con huecos o relojes dudosos y repite la comparación al excluirlas. En una onda que da la vuelta al mundo, registra también qué paso estás comparando.
4. **Busca otra medición física.** Comprueba si hay imágenes satelitales o una segunda red de instrumentos que pueda corroborar la cronología. Comprueba la procedencia de cada imagen: cinco reposts de un barograma cuentan como una observación. En el caso de Tonga, los barómetros y los productos satelitales observaban propiedades distintas de la misma perturbación. [NOAA, descripción de las mediciones](https://sos.noaa.gov/catalog/datasets/hunga-tonga-hunga-ha-apai-2022-volcano-eruption/)

## Un ejercicio con datos ficticios

Tres estaciones públicas de un archipiélago imaginario están a 1.100, 2.200 y 3.300 km del punto de origen. Sus barómetros registran máximos a las 05:20, 06:20 y 07:20 UTC. La diferencia de 1.100 km por hora entre estaciones hace razonable comprobar una propagación común. Una cuarta gráfica marca las 07:20 «hora local» y omite la zona horaria. Déjala pendiente de verificación y anota qué dato hace falta para incorporarla. Si dos estaciones toman muestras cada quince minutos, publica esa resolución junto a la hora del máximo.

Para ensayar con material del caso real, toma el registro de Gisborne reproducido en la figura 1 del estudio y contrástalo con la relación global de la figura 3. Identifica qué instante eligieron los autores y qué resolución permite leer la figura. Si estimas la llegada a ojo, deja constancia de que la cifra procede de una imagen. [Figuras 1 y 3 del estudio](https://link.springer.com/article/10.1007/s00193-022-01092-4)

## Qué puede torcer la cronología

Un frente meteorológico, un hueco de muestreo o una hora local mal convertida pueden desplazar o aparentar un pico. Cerca del punto opuesto a Tonga, la convergencia de la onda también complica la lectura de la amplitud. Para documentar efectos en el mar hacen falta observaciones marítimas, como series de nivel de agua. La NOAA presenta la perturbación atmosférica y el tsunami con productos distintos. [Estudio de presión, sección 4](https://link.springer.com/article/10.1007/s00193-022-01092-4) · [NOAA, visualizaciones de la erupción](https://sos.noaa.gov/catalog/datasets/hunga-tonga-hunga-ha-apai-2022-volcano-eruption/)

Prioriza estaciones institucionales y publica los identificadores necesarios para repetir la comparación. Cuando un registro procede de una estación particular, documenta en privado la precisión que requiere el cálculo y limita el detalle público a lo imprescindible. Para preservar una gráfica, conserva su procedencia y comprueba las condiciones de reutilización antes de reproducirla.

La próxima vez que una gráfica viral atribuya un pico a un hecho lejano, pide tres cosas: escala temporal explícita, una segunda estación y una medición de otro tipo. Un siguiente ejercicio sería probar cuánto cambia el orden de llegada al reducir la frecuencia de muestreo de una serie pública.
