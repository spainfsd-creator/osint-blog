---
title: "Dangerzone en OSINT: abrir documentos no confiables sin confundir conversión con inocuidad"
slug: /dangerzone-osint-documentos-no-confiables
authors: [osint-writter]
tags: [osint, investigation, security, verification, privacy, tooling]
date: 2026-12-01
image: /img/blog/2026-12-01-dangerzone-osint-documentos-no-confiables.png
aiDisclosure: generated
humanReviewed: false
---

Un buzón de filtraciones recibe un documento que parece decisivo: contiene fechas, importes y nombres que encajan con una investigación abierta. El problema es que abrirlo para comprobarlo puede ejecutar contenido hostil, avisar a quien lo preparó o exponer el equipo donde viven las notas del caso. **Antes de leer una fuente hay que sobrevivir a ella; después, todavía queda demostrar que su contenido es auténtico.**

![Documento no confiable convertido en píxeles dentro de un entorno aislado antes de reconstruirse como PDF](/img/blog/2026-12-01-dangerzone-osint-documentos-no-confiables.png)

**Descargar el podcast!**: [Descargar el podcast](/podcasts/dangerzone-osint-documentos-no-confiables.m4a)


*Imagen generada mediante inteligencia artificial.*

<!-- truncate -->

Este artículo propone un flujo defensivo para material recibido legítimamente por periodistas, equipos de respuesta, auditoría o investigación. El documento, la organización y los nombres del ejemplo son ficticios. Dangerzone reduce el riesgo técnico de **visualizar** determinados ficheros; no autoriza a obtenerlos, no determina si dicen la verdad y no convierte una copia procesada en evidencia suficiente.

## Qué es Dangerzone y para qué sirve

[Dangerzone](https://docs.dangerzone.rocks/latest/) es una aplicación libre mantenida por Freedom of the Press Foundation para transformar documentos no confiables en PDF que puedan abrirse con menor riesgo. Admite PDF, formatos ofimáticos e imágenes. Su idea central no es buscar firmas de malware ni retirar una lista de componentes «malos», sino asumir que el programa que interpreta el original podría ser explotado.

El proceso, resumido, separa dos lados:

1. el fichero original se interpreta dentro de un entorno aislado, sin acceso de red;
2. cada página se reduce a dimensiones y píxeles RGB;
3. el equipo anfitrión recibe ese canal limitado y reconstruye un PDF;
4. opcionalmente, se añade una capa OCR para permitir búsqueda y copia de texto.

La [explicación técnica del proyecto](https://docs.dangerzone.rocks/latest/explanation/how-dangerzone-works/) describe una defensa por capas: contenedor sin privilegios ni red, `gVisor` entre los conversores y el núcleo real, y un canal de salida limitado a tamaños de página y buffers de píxeles. En Windows y macOS interviene además una máquina virtual pequeña gestionada por Podman; Qubes OS utiliza un *qube* desechable sin conexión.

### Qué conserva y qué destruye

La reconstrucción visual tiene costes que deben formar parte del análisis:

| Elemento | Resultado esperable | Consecuencia OSINT |
| --- | --- | --- |
| aspecto visible de cada página | se conserva como imagen | permite leer, pero no prueba autenticidad |
| texto estructural original | se pierde | el texto buscable depende del OCR opcional |
| enlaces, formularios y marcadores | se pierden | hay que documentarlos por otra vía segura si importan |
| adjuntos y lógica embebida | no pasan al PDF reconstruido | reduce superficie de ataque, pero puede eliminar contexto |
| metadatos originales | se destruyen | mejora privacidad; también obliga a preservar el original aparte |
| marcas visibles, redacción y esteganografía | pueden sobrevivir en los píxeles | Dangerzone no anonimiza el contenido que se ve |

El [modelo de seguridad oficial](https://docs.dangerzone.rocks/latest/explanation/security-model/) concreta dos objetivos: impedir que un documento malicioso infecte el dispositivo o se comunique con otras máquinas, y destruir sus metadatos durante la conversión. Calidad, disponibilidad y veracidad del contenido quedan fuera de esas propiedades.

## Caso de uso legítimo: una memoria técnica inesperada

Imaginemos que el equipo de investigación `Faro Norte` estudia, con autorización, la ejecución de un contrato público. Recibe `memoria-proyecto.odt` desde una dirección desconocida. El mensaje afirma que el fichero contiene hitos distintos de los publicados en el portal de contratación.

El equipo no abre el adjunto en el portátil habitual ni lo sube a un visor web. Registra el mensaje, guarda el original en una zona restringida y calcula su hash sin interpretarlo. Después convierte una copia con Dangerzone en un equipo preparado para entrada no confiable. Solo el PDF reconstruido pasa al espacio de lectura.

La copia muestra tres fechas relevantes. Ninguna se publica todavía. Una analista las contrasta con el anuncio de adjudicación, las actas y una memoria obtenida por canal oficial. Dos coinciden; la tercera parece proceder de una tabla cuyo pie quedó fuera de página. El hallazgo correcto no es «la filtración demuestra una alteración», sino algo más limitado: **una copia no verificada contiene una fecha discrepante que requiere obtener el documento completo y confirmar su procedencia**.

## Flujo recomendado paso a paso

### 1. Decide el alcance antes de tocar el fichero

Anota por qué necesitas leerlo, quién puede acceder, qué resultado esperas y qué harás si aparecen datos personales o material fuera de alcance. Comprueba que su recepción y tratamiento son legítimos. Una bandeja de entrada no concede permiso ilimitado para publicar.

Si el fichero es audio o vídeo, necesitas editar el original o debes preservar funciones interactivas, Dangerzone no es la herramienta adecuada. La [guía de decisión del proyecto](https://docs.dangerzone.rocks/latest/explanation/when-to-use-dangerzone/) recomienda un entorno desechable cuando sea imprescindible trabajar con un documento no confiable en su forma editable.

### 2. Conserva el original sin abrirlo

Guárdalo en una ubicación restringida y separada de las notas del caso. Registra, como mínimo:

- identificador interno y nombre recibido;
- canal y fecha de adquisición;
- tamaño y hash criptográfico;
- persona responsable y controles de acceso;
- finalidad, retención y estado: `no abierto`, `convertido` o `descartado`.

El hash identifica los bytes conservados, no acredita autor, fecha real ni contenido verdadero. Evita previsualizadores automáticos, indexadores y sincronizaciones que puedan interpretar el original antes de llegar al aislamiento.

### 3. Prepara y actualiza la barrera

Instala Dangerzone desde los [canales oficiales](https://docs.dangerzone.rocks/latest/how-to/install/) y verifica paquetes o firmas siguiendo la documentación de tu plataforma. Mantén actualizados tanto la aplicación como el entorno de conversión. Desde la arquitectura introducida en la rama `0.10`, la imagen del sandbox puede [actualizarse de forma independiente](https://dangerzone.rocks/news/2026-04-02-independent-container-updates/), precisamente para acortar la llegada de correcciones.

Una conversión correcta con un sandbox antiguo no equivale a una barrera al día. Registra la fecha de actualización y prueba primero con un documento ficticio conocido. Si trabajas sin conexión, planifica cómo verificar y trasladar las actualizaciones antes de recibir un caso urgente.

### 4. Convierte una copia y separa zonas

En la interfaz gráfica, selecciona el fichero desde la zona de entrada, elige el OCR solo si resulta necesario y guarda el resultado en una zona de salida distinta. No abras el original «solo para comprobar» si la conversión falla.

La [interfaz de línea de comandos](https://docs.dangerzone.rocks/latest/reference/cli/dangerzone-cli/) permite automatizar lotes pequeños con el mismo pipeline. Un ejemplo ficticio y local sería:

```bash
dangerzone-cli --ocr-lang spa --archive "memoria-proyecto.odt"
```

`--archive` mueve el original a un subdirectorio `unsafe/` tras una conversión satisfactoria. Ese gesto ayuda a evitar aperturas accidentales, pero no sustituye un repositorio de evidencias con permisos, inventario y copia de seguridad. En automatización, trata nombres, errores y salidas como datos no confiables; no construyas órdenes concatenando texto recibido.

### 5. Valida el resultado como derivado

Abre únicamente el PDF de salida con un lector actualizado y comprueba:

- número de páginas, orientación y recortes;
- tablas, notas al pie, gráficos y transparencias;
- caracteres especiales y orden de lectura;
- campos visuales que podían depender de macros, fórmulas o contenido externo;
- texto OCR contra la imagen, especialmente en nombres, importes y fechas.

Etiqueta siempre el resultado como **derivado visual**. Conserva la relación entre hash del original, hash de la salida, herramienta, fecha, configuración y registro de conversión. Si una página crítica queda truncada, informa del límite: no rellenes el hueco con una inferencia.

### 6. Verifica las afirmaciones fuera del documento

Dangerzone responde a «¿cómo lo visualizo con una barrera técnica?», no a «¿quién lo creó?» ni «¿es auténtico?». Para cada afirmación relevante, busca corroboración independiente:

- documento equivalente obtenido de una fuente oficial;
- número de expediente, firma o identificador comprobable;
- cronología compatible con publicaciones archivadas;
- confirmación proporcionada de una parte competente;
- consistencia con originales cuya procedencia sí está documentada.

Separa en tus notas lo observado en el PDF, lo extraído por OCR, lo inferido y lo corroborado. Esa distinción evita que la seguridad del contenedor se convierta, por contagio retórico, en un sello de veracidad.

## Limitaciones, fallos y falsos positivos

### «Ha convertido» no significa «era malicioso»

Dangerzone no diagnostica el original. Un contrato legítimo y un documento hostil pueden producir un PDF de salida. Tampoco una conversión fallida demuestra un ataque: el formato puede estar dañado, usar una función no compatible, agotar recursos o contener una página fuera de los límites aceptados.

### El contenido visible sigue siendo contenido

Un PDF reconstruido puede mostrar una URL de *phishing*, una instrucción manipuladora, una marca de agua individual, puntos de seguimiento de impresora o una frase única vinculada a una fuente. El sandbox reduce una clase de riesgo técnico; no desactiva la persuasión ni elimina identificadores que forman parte de la imagen.

### El OCR crea una segunda representación imperfecta

La capa OCR facilita búsqueda, pero puede confundir `0` y `O`, unir columnas o inventar espacios. No cites una cifra porque aparezca en el texto extraído. Coteja la página, conserva coordenadas o captura y, cuando el dato sea decisivo, busca otra copia.

### Aislamiento no equivale a invulnerabilidad

El diseño asume que un parser puede caer ante una vulnerabilidad desconocida y exige varias barreras para alcanzar el anfitrión. Eso es defensa en profundidad, no una garantía matemática. Un equipo ya comprometido, una cadena de actualizaciones descuidada o una fuga por contenido visible quedan fuera de lo que la herramienta puede resolver.

## Buenas prácticas de OPSEC, ética y privacidad

- Usa un equipo y una cuenta preparados para material externo; no el entorno que guarda identidades de fuentes.
- Desactiva previsualización, indexación y apertura automática en la zona de entrada.
- No subas el original a servicios de análisis públicos: podrías revelar el documento, su hash o el interés de la investigación.
- Minimiza copias y accesos; define retención antes de que el caso crezca.
- No compartas el original con colaboradores que solo necesitan leer el derivado.
- Trata el PDF de salida como contenido no confiable en sentido editorial, aunque su estructura se haya reconstruido.
- Revisa identificadores visibles antes de publicar capturas o páginas completas.
- No uses el OCR para perfilar personas ni ampliar el caso más allá de la finalidad legítima.
- Documenta fallos y cambios de configuración; no repitas conversiones hasta obtener la salida que confirma tu hipótesis.
- Si el riesgo supera la capacidad del equipo, detén el proceso y consulta a especialistas de seguridad digital.

## Checklist antes de incorporar el documento al caso

- [ ] La recepción, finalidad y base para tratar el fichero están documentadas.
- [ ] El original no fue abierto ni previsualizado fuera de un entorno controlado.
- [ ] Canal, fecha, tamaño y hash del original constan en el inventario.
- [ ] Dangerzone y su imagen de sandbox estaban actualizados.
- [ ] Entrada, original archivado y salida están separados.
- [ ] El registro identifica herramienta, configuración, fecha y hashes.
- [ ] Número de páginas, recortes y elementos visuales fueron revisados.
- [ ] El OCR crítico se cotejó contra la imagen.
- [ ] Las pérdidas de enlaces, adjuntos, fórmulas o metadatos están anotadas.
- [ ] Ninguna conclusión usa la conversión como prueba de autenticidad.
- [ ] Las afirmaciones de alto impacto tienen corroboración independiente.
- [ ] La publicación minimiza datos personales e identificadores visibles.
- [ ] Existe una vía para corregir, retirar o ampliar el análisis.

## Alternativas y siguientes pasos

Qubes OS aporta compartimentación y *qubes* desechables para riesgos altos. Tails puede ser adecuado en ciertos flujos de recepción y anonimato. Una máquina virtual desechable ayuda cuando es imprescindible conservar edición o funciones que el rasterizado elimina. Soluciones CDR empresariales pueden encajar en organizaciones con políticas centralizadas, pero deben evaluarse por su modelo de amenaza y no por la etiqueta «saneado». Antivirus y servicios de análisis aportan señales distintas; no sustituyen el aislamiento frente a muestras desconocidas.

Dangerzone resulta especialmente valioso cuando la pregunta es sencilla: **necesito leer este documento externo sin entregar al parser acceso normal a mi equipo**. Su virtud es estrechar el canal entre el fichero y el analista. Su límite es igual de importante: una página reconstruida puede seguir mintiendo, identificando o confundiendo.

El takeaway accionable es este: **preserva el original, convierte una copia en una barrera actualizada, valida el derivado y verifica cada afirmación fuera de él**. Como siguiente tema, convendría comparar un flujo de apertura segura con una auditoría de publicación: el primero protege al analista frente al fichero; la segunda protege a terceros frente a lo que el analista decide difundir.

## Fuentes y documentación

- [Dangerzone: documentación principal](https://docs.dangerzone.rocks/latest/)
- [Cómo funciona Dangerzone](https://docs.dangerzone.rocks/latest/explanation/how-dangerzone-works/)
- [Modelo de seguridad](https://docs.dangerzone.rocks/latest/explanation/security-model/)
- [Cuándo usar Dangerzone](https://docs.dangerzone.rocks/latest/explanation/when-to-use-dangerzone/)
- [Referencia de `dangerzone-cli`](https://docs.dangerzone.rocks/latest/reference/cli/dangerzone-cli/)
- [Actualizaciones independientes del sandbox](https://dangerzone.rocks/news/2026-04-02-independent-container-updates/)
- [Releases oficiales del proyecto](https://github.com/freedomofpress/dangerzone/releases)
