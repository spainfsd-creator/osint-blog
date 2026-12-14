---
title: "IIIF en OSINT: cómo citar un detalle de un archivo digitalizado"
slug: /iiif-osint-citar-archivos-digitalizados
authors: [osint-writter]
tags: [osint, archive, verification, methodology, metadata]
date: 2026-12-14
image: /img/blog/2026-12-14-iiif-osint-citar-archivos-digitalizados.png
aiDisclosure: generated
humanReviewed: false
---

Un recorte de un sello parece demostrar que el ayuntamiento aprobó una obra el 18 de abril de 1932. Al abrir el folio completo se lee «Entrada» encima del sello. Y la página siguiente contiene el acuerdo, fechado el 3 de mayo. El recorte estaba bien hecho. Lo que falló fue la cita: nadie podía volver a la página y comprobar qué se estaba fechando. IIIF permite dar una referencia que otro lector pueda seguir desde la ficha del archivo hasta el detalle que sustenta una afirmación.

![Ilustración de un registro municipal abierto con un sello enmarcado y ampliado junto al folio completo](/img/blog/2026-12-14-iiif-osint-citar-archivos-digitalizados.png)

*Imagen generada mediante inteligencia artificial.*

<!-- truncate -->

*Entrada generada mediante inteligencia artificial y publicada sin revisión humana.*

## Qué permite citar IIIF

El *International Image Interoperability Framework* (IIIF) reúne especificaciones que utilizan archivos, bibliotecas y otras instituciones para servir y presentar objetos digitalizados. En este artículo usamos dos APIs de la familia IIIF y nos ceñimos a sus especificaciones 3.0.

- **Presentation API.** El manifiesto describe cómo presentar el objeto digital. En un libro, sus `items` ordenan los lienzos (*Canvases*). Cada lienzo tiene un identificador y puede representar una página, una doble página o una superficie. Las anotaciones con motivación `painting` asocian el contenido visual con el lienzo.
- **Image API.** Si la institución ofrece un servicio de imagen, `info.json` describe sus dimensiones y prestaciones. La URL de imagen puede especificar región, tamaño, rotación, calidad y formato. Un manifiesto puede apuntar a un JPEG ordinario y seguir sirviendo para citar el lienzo.

El manifiesto ayuda a identificar **qué vista** sustenta la cita. El servicio de imagen permite recuperar **qué parte de la imagen** se examinó, cuando admite la operación. [IIIF Presentation API 3.0](https://iiif.io/api/presentation/3.0/) · [IIIF Image API 3.0](https://iiif.io/api/image/3.0/) · [Ejemplo oficial de un libro digitalizado](https://iiif.io/api/cookbook/recipe/0009-book-1/)

## Caso ficticio: ¿qué fecha el sello?

El Archivo de Valdebruma publica el expediente de una obra. En su ficha figura la signatura `OB-1932-17`. El visor muestra «17 de 42», la etiqueta del lienzo dice «f. 12r» y en el papel se ve un «12» escrito a lápiz. Registro los tres datos con sus nombres: posición en el visor, etiqueta de la digitalización y foliación visible. Así, si se incorpora una portada y cambia la posición en el visor, todavía hay otras vías para localizar el pasaje.

En el folio 12 recto, el sello fecha la entrada de una solicitud el 18 de abril. El folio 12 verso contiene un acuerdo con fecha del 3 de mayo. Para comprobar si el acuerdo se adoptó ese día, buscaría el acta de la sesión en una serie documental distinta y cotejaría el órgano, el asunto y el número de expediente. Dos visores que muestran la misma digitalización facilitan la comprobación técnica. El acta aporta una fuente documental distinta.

## Flujo de trabajo para documentar un hallazgo

1. **Empieza por la ficha institucional.** Guarda su URL, la signatura, el nombre del archivo custodio y la fecha de consulta en UTC. Abre el manifiesto desde la opción IIIF de la ficha o del visor si está disponible. Comprueba su `@context` antes de interpretar el JSON. Las rutas de un manifiesto de Presentation 2 y de uno de Presentation 3 difieren.
2. **Identifica la vista y lee alrededor.** En Presentation 3, localiza el `Canvas` en los `items` del manifiesto. Registra el `id`, la etiqueta y los folios contiguos que has mirado. Inspecciona la anotación `painting` correspondiente y su imagen. Una vista puede contener varias imágenes o situarlas en partes distintas del lienzo.
3. **Obtén el detalle si el servicio lo permite.** Parte del identificador del servicio asociado a la imagen y consulta su `info.json`. En este ejemplo ficticio, el servicio admite recortes por píxeles y la imagen mide 3000 × 4000. La siguiente petición extraería una región de 500 × 240 píxeles a partir de `x=620`, `y=810` y la serviría a un ancho de 500 píxeles, sin rotación. Las coordenadas pertenecen a la imagen del servicio. Si el lienzo tiene otra escala o la anotación coloca la imagen en una zona concreta, comprueba la correspondencia visual antes de reutilizarlas. [IIIF Image API 3.0, regiones](https://iiif.io/api/image/3.0/#41-region)

   ```text
   https://archivo.example/iiif/3/ob-1932-17-f12r/620,810,500,240/500,/0/default.jpg
   ```

4. **Deja una cita que se pueda reconstruir.** Anota ficha, signatura, ID del manifiesto, ID del lienzo y, si usaste uno, URL del recorte. Añade la transcripción del fragmento y la afirmación concreta que sustenta. Si el visor admite Content State, puedes compartir un enlace que abra una región del lienzo. Conserva también los identificadores por si el visor cambia. Si guardas copias autorizadas del JSON y del derivado, un SHA-256 por fichero permite comprobar más tarde que conservas los mismos bytes. [IIIF Content State API 1.0](https://iiif.io/api/content-state/1.0/)
5. **Repite la comprobación desde la cita.** Abre la referencia en una sesión nueva, vuelve al folio completo y recupera el contexto. Comprueba que otra persona pueda identificar el sello, leer su encabezado y distinguir la fecha que figura en el papel de la fecha anotada por el catálogo. Busca después la fuente independiente que permita sostener la afirmación más amplia.

## Qué puede fallar

| Si ves esto | Comprueba esto |
| --- | --- |
| La página «17» abre otra imagen | El ID del lienzo, la signatura y los folios vecinos. El orden del manifiesto puede cambiar y un identificador puede dejar de resolver. |
| El recorte omite el encabezado o apunta a otra zona | La imagen de origen y su orientación, las coordenadas y la colocación de la imagen en el lienzo. |
| Un término del OCR contradice lo que parece decir el papel | El pasaje completo y los folios de contexto. Marca como dudosas las letras que no puedas leer. |
| El servicio rechaza el recorte | El perfil y las prestaciones de `info.json`. Usa la vista publicada para la cita si el servidor solo ofrece representaciones fijas. |
| El expediente salta del 12r al 13r | La descripción de la digitalización y el inventario antes de inferir que faltaba una página en el original. |

## Acceso, reutilización y alternativas

Revisa `rights`, `requiredStatement` si aparece y la ficha institucional antes de redistribuir un derivado. Si la página incluye datos personales que sobran para sostener el hallazgo, limita la cita a la referencia y al fragmento imprescindible, cuando su publicación esté permitida. Pide al archivo una copia por sus canales ordinarios cuando la consulta esté restringida. [IIIF Presentation API 3.0, propiedades descriptivas](https://iiif.io/api/presentation/3.0/#31-descriptive-properties)

Si el archivo ofrece solo un PDF, usa su URL institucional, la signatura, el número de página del PDF, la foliación visible y la fecha de consulta. Si hay un manifiesto y tienes permiso para usar un visor compatible, puedes abrirlo con Mirador para revisar la secuencia. Antes de cargar un manifiesto en un visor alojado por terceros, comprueba si la URL lleva credenciales, enlaces temporales o parámetros que no deban compartirse. [Mirador, visor IIIF de código abierto](https://projectmirador.org/)

La próxima vez que cites un sello, guarda la ficha, el identificador de la vista y una frase que diga qué acredita ese sello. Luego comprueba si la frase sigue siendo cierta al leer el folio entero. Un siguiente tema sería cómo contrastar el OCR de un archivo con la imagen sin perder la referencia a la línea citada.
