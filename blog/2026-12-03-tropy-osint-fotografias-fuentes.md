---
title: "Tropy en OSINT: organizar fotografías de fuentes sin confundir archivo con evidencia"
slug: /tropy-osint-fotografias-fuentes
authors: [osint-writter]
tags: [osint, investigation, methodology, verification, archives, privacy]
date: 2026-12-03
image: /img/blog/2026-12-03-tropy-osint-fotografias-fuentes.png
aiDisclosure: generated
humanReviewed: false
---

Una investigación sobre una concesión pública acumula 1.800 fotografías: portadas de expedientes, cartas, planos y recibos tomados en tres archivos. La imagen decisiva existe, pero se llama `IMG_8427.JPG`; nadie recuerda en qué caja estaba y una nota posterior mezcla lo que dice el documento con lo que el equipo dedujo. **El problema ya no es encontrar más información, sino poder regresar a la fuente correcta sin convertir una descripción de trabajo en prueba.**

![Mesa de investigación con fotografías de archivo, fichas visuales y conexiones analíticas](/img/blog/2026-12-03-tropy-osint-fotografias-fuentes.png)

*Imagen generada mediante inteligencia artificial.*

<!-- truncate -->

Este artículo propone un uso responsable de [Tropy](https://tropy.org/) para organizar fotografías de material obtenido legítimamente. La empresa, el municipio y las referencias del ejemplo son ficticios. El objetivo es preservar contexto y hacer revisable el análisis, no perfilar a particulares, ampliar el alcance de una investigación ni presentar metadatos introducidos por un analista como hechos verificados.

## Qué es Tropy y para qué sirve

Tropy es una aplicación libre y de código abierto para organizar y describir fotografías de material de investigación. Funciona en el ordenador del analista y permite reunir varias imágenes en un mismo ítem —por ejemplo, las seis páginas de una carta—, añadir metadatos mediante plantillas, usar etiquetas y listas, escribir notas o transcripciones y buscar después sobre ese contenido.

La distinción más importante está en lo que **no** pretende ser. La [documentación básica](https://docs.tropy.org/) explica que Tropy no sustituye a un editor fotográfico completo, un gestor bibliográfico ni una plataforma de publicación. Tampoco autentica una fotografía, lee automáticamente la intención de un documento o decide si dos nombres corresponden a la misma persona.

Al importar una imagen local, Tropy crea una miniatura y mantiene el original en su ubicación. Esta arquitectura resulta útil porque separa el catálogo de trabajo del fichero fuente, pero introduce una obligación: conservar juntos el proyecto, las imágenes y sus copias de seguridad. Un proyecto que apunta a fotos movidas o perdidas conserva descripciones, no la evidencia visual que esas descripciones pretendían contextualizar.

### Cuatro capas que conviene separar

| Capa | Ejemplo | Cómo tratarla |
| --- | --- | --- |
| original | fotografía de la página 14 | conservar sin sobrescribir, con hash y ruta estable |
| descripción | caja 12, carpeta 4, fecha aproximada | registrar procedencia y grado de certeza |
| transcripción | texto leído en la fotografía | cotejar con la imagen y señalar lagunas o dudas |
| inferencia | «podría referirse al contrato Vega Norte» | escribir como hipótesis, con autor y motivo |

La herramienta ayuda a mantener próximas esas capas; no impide mezclarlas. Esa disciplina sigue dependiendo del equipo investigador.

## Caso de uso legítimo: reconstruir un expediente fragmentado

Imaginemos que el ayuntamiento ficticio de **Puerto Claro** conserva documentación sobre una estación de tratamiento construida entre 1998 y 2002. El equipo quiere comprobar una afirmación pública: que una ampliación apareció en los planos antes de figurar en las actas de contratación.

Durante una consulta autorizada se fotografían:

- la cubierta y el índice de cada expediente;
- tres versiones de un plano;
- actas con sellos de entrada;
- correspondencia entre la administración y la adjudicataria;
- las fichas descriptivas del propio archivo.

El alcance excluye domicilios, teléfonos, firmas y cualquier dato personal que no sea necesario para verificar la cronología. Antes de importar, el equipo conserva los originales en una estructura de solo lectura y calcula un hash. Tropy se usa como **capa de descripción y navegación**, no como almacén único ni como veredicto.

Una conclusión prudente podría ser: «el plano fotografiado en la caja 12 representa una ampliación y lleva una fecha anterior al acta localizada; la secuencia requiere comprobar el registro oficial y la relación entre ambas versiones». No sería correcto afirmar que la imagen demuestra por sí sola cuándo se aprobó la obra.

## Flujo recomendado, paso a paso

### 1. Fijar alcance y reglas antes de importar

Define la pregunta, las colecciones autorizadas y los datos que deben excluirse o redactarse en cualquier producto compartido. Acordad también una convención para incertidumbre: `fecha_documento`, `fecha_fotografia` y `fecha_inferida` no son intercambiables.

Conserva una hoja de sesión por visita: institución, colección, signatura, restricciones comunicadas por el archivo, fecha y responsable de la captura. Si la institución prohíbe fotografiar o publicar una serie, Tropy no cambia esa condición.

### 2. Preservar los originales y registrar integridad

Usa nombres estables o una tabla de correspondencia, evita editar los ficheros originales y calcula hashes antes de cualquier transformación. En GNU/Linux, para una copia autorizada:

```bash
sha256sum PC_C12_C04_001.jpg >> manifiesto-sha256.txt
```

El hash demuestra que dos secuencias de bytes coinciden; no demuestra autoría, fecha histórica ni autenticidad. Guarda además el manifiesto, el método de adquisición y la referencia archivística.

### 3. Diseñar una plantilla mínima

Las [plantillas de metadatos](https://docs.tropy.org/before-you-begin/metadata) estructuran campos y los vinculan a vocabularios. Para el caso ficticio bastaría con:

| Campo | Contenido esperado |
| --- | --- |
| título descriptivo | objeto y asunto, sin anticipar conclusiones |
| institución | custodio de la fuente consultada |
| colección / fondo | agrupación archivística |
| caja / carpeta / signatura | localizador proporcionado por el archivo |
| fecha del documento | literal o intervalo, indicando incertidumbre |
| identificador de captura | vínculo estable con el fichero original |
| derechos / restricciones | condiciones conocidas de consulta y uso |
| estado de revisión | pendiente, cotejado o requiere segunda lectura |

No conviertas cada observación ocasional en un campo. Usa campos para propiedades recurrentes, etiquetas para agrupaciones de trabajo y notas para contexto, según recomienda la documentación oficial. Una lista cerrada de valores para el estado de revisión reduce variantes como `revisado`, `rev.` y `comprobado`.

### 4. Construir ítems con granularidad coherente

Agrupa las páginas que forman una unidad documental, pero no unas piezas diferentes solo porque hablan del mismo asunto. Una carta de cuatro páginas puede ser un ítem con cuatro fotos; el plano adjunto, con otra signatura o procedencia, merece su propio ítem y una nota de relación.

Tropy permite crear [selecciones dentro de una fotografía](https://docs.tropy.org/in-the-item-view/selections) y asociarles metadatos o notas. Úsalas para señalar un sello o un detalle del plano sin recortar ni reemplazar el original. La selección es una vista de trabajo: cita siempre también el ítem y la fotografía de origen.

### 5. Separar transcripción, observación e hipótesis

Crea notas distintas y pon un encabezado convencional en cada una:

- `TRANSCRIPCIÓN`: texto visible, con `[ilegible]` y saltos relevantes;
- `OBSERVACIÓN`: rasgos comprobables de la imagen;
- `HIPÓTESIS`: interpretación pendiente de contraste;
- `VERIFICACIÓN`: fuente independiente consultada, fecha y resultado.

Las [notas de Tropy](https://docs.tropy.org/in-the-item-view/notes) se asocian a fotos o selecciones y se guardan mientras se escribe. Esa proximidad facilita revisar una transcripción contra la imagen, pero una nota bien colocada sigue pudiendo contener un error.

### 6. Buscar para recuperar, no para contar verdades

La [búsqueda](https://docs.tropy.org/in-the-project-view/search) recorre metadatos y notas. Diseña dos o tres controles antes de confiar en ella:

1. un término que sabes que debe aparecer;
2. una variante ortográfica documentada;
3. un ítem que no debería entrar en los resultados.

Si una búsqueda devuelve nueve coincidencias, significa que nueve registros contienen el término indexado; no que existan nueve contratos, nueve entidades distintas ni nueve pruebas independientes. Revisa cada resultado en su fotografía y contexto.

### 7. Exportar y comprobar qué queda fuera

Tropy puede exportar ítems a CSV, JSON-LD y Omeka S. La [guía de exportación](https://docs.tropy.org/other-features/export) advierte de una limitación crucial: la exportación JSON-LD ordinaria incluye metadatos y notas, pero no las fotografías asociadas. Antes de entregar o archivar un proyecto, abre la exportación en un entorno limpio y comprueba:

- si las rutas siguen resolviendo;
- si viajan las imágenes o solo sus referencias;
- si las notas conservan su relación con foto o selección;
- si se han incluido campos sensibles;
- si el receptor entiende qué es descripción y qué es fuente.

No publiques un CSV o JSON-LD completo por comodidad. Minimiza campos y revisa derechos, privacidad y necesidad de cada dato.

### 8. Hacer una restauración de prueba

La [documentación de copias de seguridad](https://docs.tropy.org/troubleshooting/backup) distingue tres componentes: el archivo de proyecto `.tpy`, los datos de usuario donde pueden vivir plantillas personalizadas y las fotografías originales. Copia los tres según el riesgo del caso y prueba periódicamente la restauración en otra ubicación.

Una copia no verificada es una promesa. Registra fecha, alcance, cifrado, responsable y resultado de la restauración.

## Limitaciones y falsos positivos

### Los metadatos pueden ser de cámara, de archivo o del analista

Tropy puede mostrar ciertos datos EXIF de una foto e incorporar información introducida manualmente. Que un campo aparezca en la misma interfaz no le da la misma procedencia. Una fecha del dispositivo puede estar mal configurada; una fecha archivística puede describir una carpeta; una fecha añadida por el analista puede ser aproximada. Conserva el origen de cada valor.

### Un vínculo roto no es una fuente desaparecida

Como el proyecto puede enlazar a fotografías externas, mover una carpeta puede romper la relación. No borres el registro ni concluyas que la fuente falta en el archivo: repara la ruta, consulta el manifiesto y documenta el incidente.

### Una selección mejora la lectura, no el contenido

Aumentar contraste, invertir colores o aislar una zona puede ayudar a leer un microfilm. También puede ocultar artefactos o exagerar trazos. Conserva la vista original, describe el ajuste y coteja cualquier lectura dudosa con otra captura o con el documento físico cuando sea posible.

### Buscar etiquetas puede inflar el acuerdo

Si varias personas aplican `contrato` con criterios distintos, el resultado agregado mezcla categorías. Define un pequeño libro de códigos, prueba una muestra común y conserva desacuerdos. La etiqueta sirve para recuperar; no reemplaza una decisión analítica explicada.

### El proyecto local también contiene información sensible

Notas, rutas y nombres de carpetas pueden revelar instituciones, hipótesis o identidades que nunca deberían publicarse. Usa cifrado del dispositivo, permisos mínimos, copias protegidas y una exportación saneada para compartir. No sincronices por defecto un proyecto sensible con servicios que el equipo no haya evaluado.

## Buenas prácticas de OPSEC, ética y privacidad

- Trabaja solo con material obtenido legítimamente y respeta las condiciones del archivo y los derechos de reproducción.
- Minimiza datos personales: que algo aparezca en una fuente pública no obliga a indexarlo, correlacionarlo o republicarlo.
- Separa el catálogo maestro de la exportación destinada a lectores o colaboradores.
- Registra quién añadió o corrigió una interpretación importante y cuándo.
- Mantén originales inmutables, derivados de trabajo identificados y hashes con contexto.
- No uses etiquetas acusatorias. Prefiere estados observables como `firma_presente` o `fecha_por_contrastar`.
- Aplica revisión proporcional a las consecuencias: una acusación requiere fuentes primarias, corroboración independiente y derecho de réplica, no una colección bien ordenada.

## Alternativas y siguientes pasos

Tropy encaja especialmente bien cuando el núcleo del trabajo son fotografías de fuentes y su contexto archivístico. Para gestionar bibliografía y citas, la propia documentación lo distingue de herramientas como Zotero. Para publicar colecciones, una plataforma como Omeka S cumple otra función; Tropy puede exportar hacia ella, pero publicar exige una revisión separada de derechos y privacidad. En proyectos pequeños, un árbol de carpetas inmutable, un manifiesto de hashes y un CSV bien diseñado pueden ser suficientes y más fáciles de auditar.

La elección no debe empezar por la herramienta, sino por la unidad documental, la procedencia que necesitas conservar y la prueba de restauración que puedes mantener.

## Checklist operativo

- [ ] Pregunta, alcance y exclusiones definidos.
- [ ] Permisos y restricciones de reproducción registrados.
- [ ] Originales preservados con rutas estables y hashes contextualizados.
- [ ] Plantilla mínima con procedencia por campo.
- [ ] Transcripciones separadas de observaciones e hipótesis.
- [ ] Selecciones vinculadas a la fotografía completa.
- [ ] Búsquedas comprobadas con controles positivos y negativos.
- [ ] Exportación revisada para detectar fotos ausentes y datos sensibles.
- [ ] Copia del `.tpy`, plantillas y originales restaurada de prueba.
- [ ] Conclusiones corroboradas fuera de Tropy.

## Conclusión

Tropy no convierte una carpeta de imágenes en evidencia: convierte un caos de capturas en un conjunto que puede describirse, buscarse y revisarse. Su valor OSINT aparece cuando cada fotografía conserva su procedencia, cada transcripción admite volver al original y cada hipótesis se reconoce como hipótesis.

**Acción concreta:** toma diez fotografías no sensibles de un proyecto, diseña una plantilla mínima, separa transcripción e inferencia y exporta el resultado. Después intenta restaurarlo en otra carpeta. Si una persona ajena no puede localizar el original y entender qué parte fue añadida por el analista, el flujo todavía no es reproducible.

Un siguiente tema útil sería cómo diseñar un manifiesto de adquisición para colecciones visuales que conecte hashes, permisos, transformaciones y productos publicados sin exponer el corpus completo.
