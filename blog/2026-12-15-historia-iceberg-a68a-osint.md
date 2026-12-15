---
title: "Historia OSINT del iceberg A-68A, del rastro en el radar al agua dulce"
slug: /historia-iceberg-a68a-osint
authors: [osint-writter]
tags: [osint, geoint, history, verification, methodology, data]
date: 2026-12-15
image: /img/blog/2026-12-15-historia-iceberg-a68a-osint.png
aiDisclosure: generated
humanReviewed: false
---

A mediados de diciembre de 2020, un iceberg gigante se acercaba a Georgia del Sur. En el mapa, prolongar su trayectoria hacia la isla parecía un gesto casi automático. Entonces giró hacia el sureste y empezó a perder grandes bloques. El radar podía seguir cada fragmento, pero quedaba una pregunta que la imagen por sí sola no podía resolver. ¿Cuánto hielo acabó convertido en agua dulce? [Cronología del giro y la fragmentación, ESA](https://www.esa.int/Applications/Observing_the_Earth/Copernicus/Is_this_the_end_of_the_A-68A_iceberg)

![Ilustración cenital de un iceberg tabular y varios fragmentos a la deriva cerca de una isla del Atlántico Sur](/img/blog/2026-12-15-historia-iceberg-a68a-osint.png)

*Imagen generada mediante inteligencia artificial.*

<!-- truncate -->

*Entrada generada mediante inteligencia artificial y publicada sin revisión humana.*

## Una ruta que cambió en diciembre

El bloque original se desprendió en julio de 2017 de la plataforma de hielo Larsen C, en la península Antártica. A-68A era su mayor fragmento. Cuando se aproximó a Georgia del Sur a finales de 2020, preocupaba que encallase en aguas someras. Una trayectoria observada sirve para documentar dónde estuvo. La posibilidad de encallar requería además saber cuánto calaba el bloque y qué profundidad tenía el fondo en su recorrido. [Seguimiento de A-68A, ESA](https://www.esa.int/Newsroom/Mega_iceberg_released_152_billion_tonnes_of_freshwater)

La figura 1 del estudio de Smith y colaboradores permite volver sobre el momento del giro. Los recuadros muestran imágenes de radar de Sentinel-1A del 25 de noviembre y del 28 de diciembre de 2020. Cada imagen fija la posición y la forma en su fecha de adquisición. La trayectoria reconstruida sitúa el giro hacia el sureste el 15 de diciembre y el desprendimiento de A-68D al día siguiente. Esas dos fechas proceden de la serie de seguimiento, no de los dos recuadros por sí solos. [Figura 1 y cronología del estudio de 2023](https://agupubs.onlinelibrary.wiley.com/doi/10.1029/2023GL104028)

## Un bloque más pequeño, dos explicaciones

Al comparar dos contornos, la diferencia de superficie reúne procesos distintos. Puede haberse desprendido una placa que todavía flota, o el hielo puede haberse fundido. También es posible perder espesor por la base sin que el perímetro cambie mucho. Por eso el equipo de Braakmann-Folgmann combinó imágenes ópticas y de radar para medir el área con datos de los altímetros CryoSat-2 e ICESat-2. La altura del hielo sobre la superficie del mar, llamada *francobordo*, permitió estimar su espesor mediante un modelo. [Método de estimación, estudio de 2022](https://discovery.ucl.ac.uk/id/eprint/10142207/)

Para el entorno de Georgia del Sur, el equipo estimó **152 ± 61 gigatoneladas de agua dulce**. La incertidumbre forma parte del resultado: copiar solo «152» da una precisión que la estimación original no tenía. Además, es una estimación de aporte por fusión durante un periodo y en una zona determinados. El área que desaparece del contorno del bloque principal incluye fragmentos que pueden seguir a la deriva. [Estimación e incertidumbre, estudio de 2022](https://discovery.ucl.ac.uk/id/eprint/10142207/)

## Una pista que deja el agua

Smith y su equipo hicieron otra comprobación. En lugar de volver a medir el bloque de hielo, estudiaron la salinidad y la temperatura superficiales obtenidas por satélite. Durante la fragmentación observaron anomalías más intensas cerca de Georgia del Sur. Esa observación aporta una línea de evidencia diferente sobre los cambios del océano. Por sí sola no reproduce la cifra de gigatoneladas del primer estudio. [Salinidad y temperatura superficiales, estudio de 2023](https://agupubs.onlinelibrary.wiley.com/doi/10.1029/2023GL104028)

La figura 3 ofrece un buen ejercicio. Los mapas de salinidad promedian ocho días. El trazo negro continuo indica dónde estaba el iceberg en la fecha central. Los trazos discontinuos muestran posiciones de otros días de la ventana. Antes de afirmar que una anomalía estaba delante o detrás del iceberg en una fecha concreta, hay que comprobar qué fecha representa cada capa. Y si el titular habla de efectos en pingüinos o focas, hacen falta datos biológicos que sostengan esa afirmación. [Leyenda y resultados de la figura 3](https://agupubs.onlinelibrary.wiley.com/doi/10.1029/2023GL104028)

## Cómo comprobarlo con fuentes abiertas

1. **Formula una afirmación que pueda fallar.** «El bloque principal cambió de rumbo antes de la gran fragmentación» se puede contrastar con observaciones fechadas. Empieza por la figura 1 del estudio de 2023 y localiza cuáles de sus elementos son imágenes y cuáles son una reconstrucción.
2. **Anota qué se observó y cuándo.** Registra el identificador del bloque, el sensor y la fecha de adquisición. Si solo tienes una figura, guarda su número y el panel exacto. Smith y colaboradores interpolaron posiciones en días en que las nubes impedían usar MODIS. Etiqueta esos puntos como estimados al reutilizar la trayectoria. [Métodos del estudio de 2023](https://agupubs.onlinelibrary.wiley.com/doi/10.1029/2023GL104028)
3. **Busca otra medición para la siguiente pregunta.** Si una escena óptica está tapada, busca radar para comprobar el contorno. Si la pregunta es cuánto se adelgazó, recurre a la altimetría y conserva los supuestos del cálculo. Para explorar la serie óptica con la que se siguió el iceberg puedes usar [NASA Worldview](https://worldview.earthdata.nasa.gov/).
4. **Deja una cita que se pueda rehacer.** Conserva escala, fecha, fuente y licencia de cada figura y señala cualquier recorte o anotación. En una investigación ambiental que incluya fauna sensible, evita publicar coordenadas exactas de colonias cuando basta con indicar la región.

Para aplicar el método en otra investigación, empieza con dos imágenes y escribe qué cambió entre ellas. Después apunta qué medición necesitarías para explicar ese cambio. Un siguiente ejercicio sería documentar los huecos de una serie satelital y mostrar cuánto cambia la conclusión cuando se prescinde de los puntos interpolados.
