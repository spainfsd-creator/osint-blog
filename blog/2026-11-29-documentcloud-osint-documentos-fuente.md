---
title: "DocumentCloud en OSINT: publicar documentos fuente sin convertir OCR en evidencia"
slug: /documentcloud-osint-documentos-fuente
authors: [osint-writter]
tags: [osint, investigation, verification, methodology, tooling, privacy]
date: 2026-11-29
image: /img/blog/2026-11-29-documentcloud-osint-documentos-fuente.png
aiDisclosure: generated
humanReviewed: false
---

Una redacción recibe trescientos PDF sobre una obra pública. El buscador encuentra el nombre del contratista en 47 páginas y una anotación destaca una cifra que parece cerrar la historia. Sin embargo, el OCR ha unido dos columnas, una copia carece de anexos y otra conserva en sus propiedades el correo de una persona ajena al expediente. **Poner documentos en un visor no los vuelve auténticos, completos ni seguros para publicar: solo hace más fácil cometer el mismo error a mayor escala.**

![Analista comparando documentos públicos, capas OCR, anotaciones, procedencia y controles de privacidad](/img/blog/2026-11-29-documentcloud-osint-documentos-fuente.png)

**Descargar el podcast!**: [Descargar el podcast](/podcasts/documentcloud-osint-documentos-fuente.m4a)


*Imagen generada mediante inteligencia artificial.*

<!-- truncate -->

Este artículo propone un uso responsable de [DocumentCloud](https://www.documentcloud.org/) para buscar, organizar, revisar y publicar documentos fuente. La administración, la empresa y los expedientes del ejemplo son ficticios. El objetivo es fiscalizar una contratación pública con material obtenido legítimamente, no exponer datos personales, ampliar el alcance hacia particulares ni presentar una extracción automática como prueba.

## Qué es DocumentCloud y para qué sirve en OSINT

DocumentCloud es una plataforma web de la MuckRock Foundation para organizar, investigar, anotar, analizar y publicar documentos fuente. Su utilidad no reside en una única función espectacular, sino en reunir varias tareas que suelen quedar separadas:

- buscar texto y metadatos en un catálogo documental;
- agrupar documentos relacionados en proyectos;
- revisar páginas y añadir notas;
- publicar o incrustar fuentes junto a una investigación;
- automatizar tareas mediante API y add-ons;
- conservar un vínculo visible entre una afirmación y el documento que permite comprobarla.

La [guía oficial de acceso](https://help.muckrock.com/Who-can-use-DocumentCloud-19ef8892696381e3a415ed636c0c1579?pvs=21) indica que cualquiera puede buscar documentos públicos y organizarlos en proyectos. Subir y publicar documentos requiere una cuenta verificada y está orientado a redacciones, periodistas independientes y, en determinados casos, archivos o proyectos académicos. Por tanto, no conviene diseñar un flujo de publicación suponiendo que cualquier cuenta recién creada tendrá las mismas capacidades.

DocumentCloud tampoco es un registro oficial, una autoridad de autenticidad ni una caja fuerte privada. Su [FAQ](https://help.muckrock.com/Frequently-Asked-Questions-19ef889269638193975edda45199e14e?pvs=21) presenta la herramienta como una plataforma de trabajo y publicación, y recuerda que la visibilidad se configura al cargar el documento y puede cambiarse después. La decisión sobre qué material se puede almacenar, compartir o hacer público sigue siendo del equipo investigador.

### Seis objetos que no conviene mezclar

| Objeto | Pregunta | Qué registrar | Error frecuente |
| --- | --- | --- | --- |
| original recibido | ¿qué fichero llegó y por qué canal? | URL o entrega, fecha, tamaño y hash | sobrescribirlo con una copia procesada |
| documento publicado | ¿qué versión verá el lector? | identificador, páginas, estado de privacidad y fecha | asumir que coincide con el original |
| texto extraído | ¿qué leyó el OCR o la capa de texto? | motor, idioma, páginas fallidas y muestra revisada | citar el OCR sin mirar la página |
| metadatos | ¿qué describe o clasifica el objeto? | título, fuente, fechas, etiquetas y responsable | confundir una etiqueta editorial con un dato del documento |
| anotación | ¿qué interpretación añade el equipo? | autor, momento, página y motivo | presentar una nota como contenido original |
| afirmación | ¿qué conclusión se publicará? | cita localizada, contexto y corroboración | saltar de coincidencia a acusación |

Esta separación permite rectificar una transcripción o una nota sin alterar silenciosamente la fuente. También deja claro qué parte puede revisar un lector por sí mismo.

## Caso de uso legítimo: auditar un contrato municipal

El municipio ficticio de **Puerto Claro** anuncia que la rehabilitación de un mercado terminó dentro del presupuesto. Una asociación local dispone de pliegos, adjudicación, certificaciones mensuales, modificados y actas de recepción obtenidos en el portal de contratación y mediante una solicitud de acceso.

La pregunta no es «¿qué irregularidades hay?», sino una mucho más verificable:

> ¿Qué importe, alcance y calendario constan en cada versión pública del expediente, y qué documentos explican cualquier diferencia respecto al anuncio final?

Antes de subir nada, el equipo crea un inventario local. Cada fila contiene un identificador propio, URL de origen, momento de descarga, hash SHA-256, tipo documental, rango de páginas y estado de revisión de privacidad. Los ficheros originales quedan en solo lectura; las copias preparadas para publicar se guardan como derivados distintos.

La colección contiene dos problemas deliberadamente poco cinematográficos. Una certificación escaneada ha reconocido `8.000` donde la imagen muestra `3.000`. Además, un anexo incluye teléfonos directos y firmas manuscritas que no son necesarios para explicar el gasto. El primer problema exige verificación visual; el segundo, una decisión editorial y jurídica antes de cualquier publicación.

## Flujo recomendado

### 1. Define la pregunta, el alcance y la base de publicación

Escribe qué afirmación quieres comprobar, qué documentos son pertinentes y qué datos deben quedar fuera. Distingue entre tener acceso legítimo a un expediente y tener una razón proporcional para republicar cada página. Un documento público en origen puede contener datos que no aportan nada a tu historia o cuya redistribución aumenta el riesgo para terceros.

Documenta también la jurisdicción, las condiciones de la fuente y la política de retención. Si hay duda sobre protección de datos, secreto, derechos de autor o una orden de restricción, detén la publicación y consulta a una persona cualificada.

### 2. Conserva originales y crea un manifiesto

No uses la descarga de DocumentCloud como única copia. Conserva el fichero recibido y calcula su hash antes de convertir, dividir, redimensionar, aplicar OCR o redactar. Un manifiesto mínimo puede tener este aspecto:

| id | origen | observado | sha256 | páginas | estado |
| --- | --- | --- | --- | ---: | --- |
| PC-001 | `https://contratos.example/exp/184/pliego.pdf` | 2026-11-27T10:15+01:00 | `a17c…9f02` | 84 | original |
| PC-001-PUB | derivado de `PC-001` | 2026-11-28T16:40+01:00 | `5bd2…7a61` | 84 | privacidad revisada |

El dominio `.example`, los identificadores y los hashes abreviados son ficticios. En un caso real, conserva el hash completo y registra la herramienta utilizada para cada transformación.

### 3. Prepara copias de trabajo y revisa privacidad

Haz la revisión antes de subir, no después de descubrir que una copia ya era pública. Comprueba contenido visible, adjuntos, comentarios, capas ocultas, propiedades del fichero, nombres de archivo y texto extraído. No basta con dibujar un rectángulo negro encima de una cadena: verifica el PDF resultante intentando seleccionar, copiar, buscar y extraer el texto que debía desaparecer.

Mantén una tabla de decisiones: página, elemento, motivo, acción, revisor y resultado de la comprobación. La minimización debe ser específica; tampoco conviene tachar información necesaria para entender la actuación pública.

### 4. Carga con privacidad restrictiva y organiza el proyecto

Empieza con el estado menos expuesto compatible con el trabajo del equipo. La [documentación de proyectos](https://help.muckrock.com/DocumentCloud-Projects-406f889269638124bf44ee96ffa0f65a?pvs=21) explica que un proyecto agrupa documentos y facilita colaboración, búsqueda, publicación e incrustación como colección. Úsalo como contenedor editorial, no como sustituto del manifiesto de procedencia.

En Puerto Claro se crean etiquetas controladas como `pliego`, `modificado`, `certificacion` y `recepcion`. Otra propiedad enlaza cada copia con el identificador local. Evita etiquetas ambiguas como `fraude` o `culpable`: codifican una conclusión antes de haber completado la verificación.

### 5. Busca por capas y conserva la consulta

La [búsqueda de DocumentCloud](https://help.muckrock.com/Search-19ef8892696381b7a95ccfbb4693d92b?pvs=21) se apoya en Solr y admite términos, frases, comodines, búsqueda difusa y proximidad. Eso permite recuperar variantes y OCR imperfecto, pero también ensancha el conjunto de falsos positivos.

Trabaja con una secuencia reproducible:

1. prueba una frase exacta conocida en una página de control;
2. busca el identificador del expediente y sus variantes;
3. añade proximidad solo si la relación entre términos tiene sentido;
4. usa coincidencia difusa para descubrir candidatos, nunca para afirmar identidad;
5. guarda consulta, filtros, fecha, número de resultados y una muestra de exclusiones.

Si `Puerto Claro` aparece cerca de `ampliación`, abre la página y lee el párrafo completo. La cercanía textual no demuestra que el municipio aprobara una ampliación, ni siquiera que ambos términos pertenezcan a la misma unidad lógica de una tabla.

### 6. Verifica el OCR contra la imagen

Selecciona una muestra que incluya páginas fáciles y difíciles: texto nativo, escaneos inclinados, tablas, sellos, manuscritos, columnas y cifras. Para cada campo crítico, conserva página y fragmento visual. En el ejemplo, los importes y fechas se revisan dos veces; una suma independiente comprueba que el total publicado coincide con las líneas verificadas.

El OCR sirve para **descubrir dónde leer**. No sustituye la lectura del original, y mucho menos la corroboración con una segunda fuente cuando una cifra sustenta una acusación.

### 7. Separa notas privadas, anotaciones públicas y evidencia

Una anotación puede explicar un término, dirigir a una página o señalar una discrepancia. Debe indicar quién interpreta, qué parte del documento respalda la nota y qué incertidumbre queda. Antes de hacerla pública, comprueba que no revele hipótesis sensibles, datos de contacto, rutas internas o información obtenida fuera del alcance declarado.

La nota «posible sobrecoste» no demuestra un sobrecoste. Una formulación defendible sería: «La certificación 04 muestra 128.400 euros; el resumen municipal muestra 123.400. Pendiente de comprobar si la diferencia corresponde a impuestos o a una versión posterior».

### 8. Publica con contexto y prueba la experiencia del lector

Explica de dónde procede la colección, qué falta, qué transformaciones se hicieron y qué documentos sostienen cada afirmación. Abre el enlace en una sesión sin privilegios y comprueba el visor, la descarga, las notas, el orden de páginas y la versión móvil. Repite la prueba sobre el fichero descargado: lo que el lector recibe importa tanto como lo que muestra la interfaz.

Para automatizaciones de volumen, la [API oficial](https://help.muckrock.com/API-19ef889269638147bbb7d8cc8af8e0fc?pvs=21) expone recursos y operaciones REST, incluida paginación y algunas acciones masivas. Los [add-ons](https://help.muckrock.com/Add-Ons-19ef88926963810c9df9e46762194322?pvs=21) ejecutan scripts que pueden usar la API y servicios de terceros. Trata ambos como código de producción: fija alcance, registra parámetros, prueba en una colección pequeña y revisa qué datos salen hacia terceros. Que una función automatice OCR, traducción o detección no vuelve correcto su resultado.

## Limitaciones y falsos positivos

### El catálogo refleja decisiones de publicación

No encontrar un documento no demuestra que no exista. Puede no haberse subido, permanecer privado, tener metadatos pobres, estar en otro proyecto o usar una grafía distinta. Tampoco presupongas que dos copias con el mismo título son idénticas: compara páginas, tamaño, hash y contenido.

### El OCR introduce errores sistemáticos

Las cifras, columnas, guiones, caracteres similares y orden de lectura son puntos de fallo conocidos en cualquier flujo OCR. La búsqueda difusa aumenta recuperación, pero puede mezclar entidades. Registra falsos negativos y falsos positivos sobre una muestra; no informes solo de las coincidencias que apoyan tu hipótesis.

### Las anotaciones tienen autor y momento

Una nota puede quedar obsoleta cuando aparece una versión nueva. No la trates como parte inmutable del documento. Conserva autoría, fecha y estado —hipótesis, verificada, refutada o pendiente— y enlaza la corrección sin borrar silenciosamente el historial relevante.

### Un visor no preserva por sí solo toda la cadena

La disponibilidad futura de una plataforma, una URL o un embed no está bajo control del investigador. Mantén originales, derivados, manifiesto y exportaciones necesarias conforme a tu política de retención. Si el valor probatorio importa, define además cómo se registran accesos, transformaciones y entregas.

### Publicar puede amplificar daño

La facilidad para incrustar o descargar no resuelve privacidad, proporcionalidad ni seguridad. Un dato ya visible en un expediente remoto puede volverse mucho más localizable al entrar en un catálogo indexado. Evalúa necesidad, audiencia, permanencia y riesgo de combinación con otras fuentes.

## Buenas prácticas de OPSEC, ética y privacidad

- Trabaja solo con material obtenido legítimamente y dentro de un propósito explícito.
- Mantén originales separados de derivados y calcula hashes antes y después de transformar.
- Usa identidades y dominios ficticios en formación, capturas y pruebas.
- Revisa contenido visible, texto extraíble, propiedades y nombres de archivo antes de subir.
- Empieza con privacidad restrictiva y prueba la publicación desde una sesión no autenticada.
- Minimiza datos de terceros que no sean necesarios para la rendición de cuentas.
- No uses búsquedas masivas para perfilar personas ni reconstruir rutinas privadas.
- Documenta consultas, filtros, herramientas, fechas, exclusiones y errores conocidos.
- Exige corroboración independiente para cualquier afirmación de alto impacto.
- Define un procedimiento de corrección, retirada y respuesta a avisos legítimos.

## Checklist antes de publicar

- [ ] La pregunta y el alcance están escritos.
- [ ] Cada fichero tiene origen, fecha, hash e identificador estable.
- [ ] Originales y derivados están separados.
- [ ] Las páginas faltantes y versiones se han comprobado.
- [ ] El OCR crítico se ha cotejado visualmente.
- [ ] La revisión de privacidad incluye capas y metadatos.
- [ ] Las anotaciones distinguen hechos, inferencias y pendientes.
- [ ] Las consultas y filtros son reproducibles.
- [ ] La URL y la descarga funcionan sin privilegios.
- [ ] Existe un canal para corregir o retirar material.

## Alternativas y siguientes pasos

Para una colección pequeña, un directorio en solo lectura, un manifiesto CSV, hashes y un visor PDF pueden ser más transparentes. OCRmyPDF y Tesseract permiten procesar localmente; Zotero ayuda con referencias; DuckDB facilita consultar metadatos; BagIt u OCFL aportan estructuras de transferencia y preservación. Google Pinpoint puede ayudar a explorar colecciones, mientras que DocumentCloud destaca cuando la publicación del documento fuente y su relación con la historia forman parte central del resultado.

La elección depende de la sensibilidad, el volumen, la necesidad de colaboración, el control sobre la infraestructura y el tipo de salida. Ninguna herramienta elimina la tarea editorial de decidir qué publicar y cómo demostrar que la versión ofrecida corresponde a la fuente revisada.

El takeaway accionable es este: **antes de subir un solo PDF, crea un manifiesto con origen, hash, versión y estado de privacidad; después usa DocumentCloud para descubrir y mostrar, no para delegar autenticidad ni criterio.** Como siguiente tema, convendría diseñar una auditoría de redacciones en PDF que pruebe contenido visible, texto extraíble y metadatos sin exponer los datos que pretende proteger.

## Fuentes consultadas

- [DocumentCloud: preguntas frecuentes](https://help.muckrock.com/Frequently-Asked-Questions-19ef889269638193975edda45199e14e?pvs=21).
- [Quién puede usar DocumentCloud](https://help.muckrock.com/Who-can-use-DocumentCloud-19ef8892696381e3a415ed636c0c1579?pvs=21).
- [Sintaxis y funcionamiento de la búsqueda](https://help.muckrock.com/Search-19ef8892696381b7a95ccfbb4693d92b?pvs=21).
- [Proyectos de DocumentCloud](https://help.muckrock.com/DocumentCloud-Projects-406f889269638124bf44ee96ffa0f65a?pvs=21).
- [Add-ons de DocumentCloud](https://help.muckrock.com/Add-Ons-19ef88926963810c9df9e46762194322?pvs=21).
- [API de DocumentCloud](https://help.muckrock.com/API-19ef889269638147bbb7d8cc8af8e0fc?pvs=21).

