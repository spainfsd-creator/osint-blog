---
title: "Manifiestos de adquisición en OSINT: conservar procedencia sin exponer la colección"
slug: /manifiesto-adquisicion-osint-colecciones-visuales
authors: [osint-writter]
tags: [osint, investigation, methodology, verification, archives, privacy]
date: 2026-12-04
image: /img/blog/2026-12-04-manifiesto-adquisicion-osint-colecciones-visuales.png
aiDisclosure: generated
humanReviewed: false
---

Una investigación termina con 1.800 fotografías bien ordenadas, pero nadie puede responder tres preguntas sencillas: ¿qué fichero salió realmente de la cámara?, ¿qué permiso cubría su captura? y ¿qué transformaciones separan esa copia del recorte publicado? **Un hash aislado no reconstruye esa historia; hace falta un manifiesto que conecte objetos, decisiones y productos sin convertir el archivo de trabajo en un escaparate de datos sensibles.**

![Analista registrando fotografías, hashes, permisos y transformaciones en un manifiesto de adquisición](/img/blog/2026-12-04-manifiesto-adquisicion-osint-colecciones-visuales.png)

*Imagen generada mediante inteligencia artificial.*

<!-- truncate -->

Este artículo propone un método mínimo para colecciones visuales obtenidas legítimamente. El archivo, la institución y los identificadores del ejemplo son ficticios. El objetivo es poder revisar la procedencia y la integridad de cada objeto, no facilitar la identificación de personas, recopilar más datos de los necesarios ni presentar una cadena documental como prueba automática de autenticidad.

## Qué es un manifiesto de adquisición y para qué sirve

Un manifiesto de adquisición es un inventario estructurado que acompaña a un lote desde que entra en el flujo de trabajo. Registra qué se recibió o capturó, cuándo y bajo qué condiciones; asigna identificadores estables; conserva hashes, tamaños y formatos; y enlaza cada derivado con su objeto padre y con la operación que lo produjo.

No es una lista de nombres de archivo. Tampoco es un informe final. Su función es mantener separadas cuatro preguntas que suelen mezclarse:

| Pregunta | Registro mínimo | Lo que no demuestra |
| --- | --- | --- |
| ¿qué bits se incorporaron? | identificador, nombre original, tamaño, hash y algoritmo | que la escena sea auténtica |
| ¿de dónde proceden? | institución, signatura o canal, sesión y responsable | que quien los entregó tuviera razón |
| ¿qué se hizo después? | evento, fecha, herramienta, parámetros, entrada y salida | que la transformación sea neutral |
| ¿qué puede compartirse? | base de acceso, restricciones, revisión y alcance | que publicar sea siempre proporcionado |

La distinción es importante. [PREMIS 3.0](https://www.loc.gov/standards/premis/v3/premis-3-0-final.pdf) define la fijación como la propiedad que permite comprobar que un objeto no ha cambiado entre dos momentos y modela objetos, eventos, agentes y derechos. Un hash recalculado puede apoyar esa comprobación; no certifica por sí solo quién creó una fotografía, qué representa ni si fue manipulada antes de entrar en la colección.

### Un patrón útil, no un estándar inventado

Para un proyecto pequeño no hace falta implementar todo PREMIS. Sí conviene adoptar su separación conceptual:

- **objeto**: el fichero concreto que se conserva;
- **evento**: captura, copia, verificación, conversión, recorte o redacción;
- **agente**: persona, equipo o aplicación responsable del evento;
- **derechos y restricciones**: condiciones que gobiernan acceso, reproducción y publicación;
- **relación**: vínculo entre original, derivados y producto divulgado.

El [RFC 8493 de BagIt](https://www.rfc-editor.org/rfc/rfc8493.html) ofrece otra pieza reutilizable: un paquete con directorio de datos, manifiestos que asocian rutas y checksums, y metadatos de acompañamiento. BagIt está pensado para almacenamiento y transferencia fiables. No sustituye una política de acceso, no interpreta el contenido y advierte que los manifests de hashes no protegen por sí solos frente a un atacante activo.

## Caso de uso legítimo: fotografías de un archivo municipal

El equipo ficticio **Ribera Abierta** estudia la evolución de una obra hidráulica a partir de expedientes consultados con autorización. Durante dos visitas fotografía cubiertas, índices, planos y actas. El propósito es comprobar una cronología institucional, no identificar domicilios, firmas ni teléfonos de particulares.

Antes de la primera captura acuerda tres límites:

1. cada fotografía debe poder regresar a una signatura y a una sesión de consulta;
2. los originales se conservarán sin sobrescribir y los ajustes producirán ficheros nuevos;
3. el paquete destinado a publicación incluirá solo imágenes y campos necesarios para sostener las afirmaciones del artículo.

En la segunda visita aparece `IMG_8427.JPG`, una página con un sello de entrada. El manifiesto no la describe como «prueba del retraso». La registra como un objeto adquirido, vincula su contexto archivístico, anota que contiene datos personales y deja la interpretación en una nota analítica separada. Más tarde, una copia corregida de perspectiva y otra redactada quedan enlazadas al hash del original mediante eventos distintos.

El resultado revisable no es «el fichero nunca cambió», sino algo más preciso: **el original conservado coincide con el hash calculado al incorporarlo; el recorte publicado procede de ese objeto mediante operaciones registradas; y la fecha visible todavía debe contrastarse con el registro oficial y otras fuentes**.

## Flujo recomendado paso a paso

### 1. Define finalidad, alcance y exclusiones

Escribe qué afirmación pretendes comprobar, qué colección puedes consultar y qué datos quedan fuera. Registra las restricciones comunicadas por la institución: permiso de fotografía, límites de reproducción, embargo, atribución exigida y condiciones de acceso.

No conviertas el campo `permiso` en un simple sí/no. Distingue al menos entre **consultar**, **capturar**, **compartir con el equipo** y **publicar**. Si una condición es ambigua, el manifiesto debe conservar la duda y quién debe resolverla.

### 2. Asigna identificadores que no dependan del nombre de cámara

El nombre original es contexto, no una clave fiable. Dos dispositivos pueden producir `IMG_0001.JPG`; una exportación puede renombrar; y una ruta puede revelar el nombre de una fuente. Asigna un identificador interno estable, por ejemplo `RA-20261204-S02-0047`, y conserva por separado:

- nombre original;
- identificador de sesión;
- institución, fondo, serie, caja, carpeta y página cuando existan;
- secuencia anterior y posterior;
- zona horaria y precisión de las fechas.

Una fecha EXIF, la hora del sistema y la fecha escrita en un documento son propiedades distintas. Etiqueta el origen y la incertidumbre de cada una.

### 3. Conserva el original y calcula fijación con contexto

Copia los originales a una zona de solo lectura para el flujo ordinario y calcula un hash moderno, como SHA-256 o SHA-512. Guarda **algoritmo, valor, fecha, herramienta y objeto exacto**. El RFC 8493 exige soporte para ambos algoritmos en herramientas BagIt 1.0 y recomienda SHA-512 por defecto al crear paquetes nuevos.

Un ejemplo local, sobre material propio o autorizado, sería:

```bash
sha256sum RA-20261204-S02-0047.jpg >> manifest-sha256.txt
```

No confundas integridad con autenticidad. Si alguien alteró la imagen antes de la adquisición, el hash conservará fielmente esa versión alterada. La [Library of Congress](https://www.loc.gov/programs/digital-collections-management/digital-formats/bit-level-preservation-and-long-term-usability/) también separa la preservación a nivel de bits de la capacidad futura para interpretar o representar un formato.

### 4. Registra metadatos mínimos, legibles y validables

Un CSV puede ser suficiente si cada fila representa un objeto y los eventos viven en otra tabla. JSON o YAML facilitan estructuras anidadas, pero requieren esquema y validación. Este fragmento es un diseño de proyecto, no una representación PREMIS normativa:

```yaml
object_id: RA-20261204-S02-0047
role: original
original_name: IMG_8427.JPG
fixity:
  algorithm: sha256
  value: "<64 caracteres hexadecimales>"
  calculated_at: 2026-12-04T10:42:18+01:00
acquisition:
  session_id: RA-20261204-S02
  locator: "Fondo Obras / caja 18 / carpeta 3 / p. 27"
rights:
  capture: permitted
  publication: review_required
privacy:
  contains_personal_data: true
  access: restricted
```

Define campos obligatorios, valores permitidos y reglas: hashes con longitud correcta, fechas ISO 8601 con zona horaria, identificadores únicos y relaciones que apunten a objetos existentes. La matriz [Levels of Digital Preservation de NDSA](https://www.ndsa.org/publications/levels-of-digital-preservation/) sirve para evaluar de forma gradual almacenamiento, integridad, control, metadatos y otras capacidades; no obliga a fingir una madurez que el proyecto no tiene.

### 5. Trata cada transformación como un evento nuevo

Nunca sobrescribas el original para «mejorarlo». Una rotación, conversión, corrección de perspectiva, OCR, transcripción, recorte o redacción crea un derivado con:

- identificador y hash propios;
- hash o identificador de la entrada;
- tipo de evento y finalidad;
- fecha y agente;
- herramienta y versión cuando sea relevante;
- parámetros suficientes para comprender o repetir la operación;
- resultado de control de calidad.

La cadena debe admitir bifurcaciones. Una copia de acceso y una versión redactada pueden proceder del mismo original sin que una sustituya a la otra. Si una operación fue manual y no es exactamente reproducible, descríbela como tal; no inventes una precisión automática.

### 6. Combina controles automáticos e inspección visual

Los scripts pueden detectar nombres fuera de patrón, hashes que no coinciden, secuencias incompletas, dimensiones inesperadas o relaciones rotas. No pueden decidir por sí solos si una página es legible, si el encuadre omite una nota marginal o si una redacción todavía permite reidentificar a alguien.

La [guía de gestión de calidad de digitalización de NARA](https://www.archives.gov/files/records-mgmt/policy/digitization-quality-mgmt-guide.pdf) diferencia precisamente esos dos pases: controles automatizados para propiedades cuantificables e inspección humana para calidad visual, exactitud de metadatos y legibilidad. En OSINT conviene registrar ambos resultados y la muestra revisada.

### 7. Empaqueta, valida y prueba la restauración

Para transferir o archivar un lote, una estructura inspirada en BagIt puede separar:

```text
coleccion/
├── bagit.txt
├── bag-info.txt
├── manifest-sha256.txt
├── tagmanifest-sha256.txt
├── metadata/
│   ├── objects.csv
│   └── events.csv
└── data/
    ├── originals/
    └── derivatives/
```

Validar checksums es necesario, pero insuficiente. Restaura una copia en otra ubicación, abre una muestra, comprueba relaciones, revisa permisos y confirma que otra persona puede localizar el original desde un producto derivado. Una copia que nunca se ha restaurado es una promesa, no una prueba operativa.

### 8. Crea un manifiesto de publicación minimizado

El manifiesto maestro puede revelar rutas internas, identidad de capturadores, instituciones visitadas, hipótesis descartadas y datos personales. No lo publiques por defecto. Genera un paquete de divulgación que contenga solo:

- identificadores públicos no reversibles;
- hashes de los objetos realmente publicados;
- procedencia necesaria para evaluar la afirmación;
- transformaciones relevantes;
- licencia o condiciones de reutilización;
- omisiones explicadas por categorías, sin revelar el dato protegido.

La transparencia no exige entregar todo el corpus. Exige que las afirmaciones publicadas puedan evaluarse sin exponer material irrelevante o restringido.

## Limitaciones y falsos positivos

### Mismo hash no significa misma historia

Dos copias con el mismo hash contienen los mismos bytes bajo el algoritmo usado. Pueden haber llegado por canales distintos o tener derechos diferentes. Conserva la procedencia de cada adquisición aunque dedupliques el almacenamiento.

### Hash distinto no significa manipulación maliciosa

Cambiar metadatos, recomprimir un JPEG o rotar una imagen puede alterar todos sus bytes sin cambiar la escena perceptible. Investiga el evento y compara visualmente; no conviertas una discrepancia técnica en acusación.

### Metadatos completos también pueden ser erróneos

Una plantilla obliga a rellenar campos, no a decir la verdad. Usa vocabularios controlados, estados como `desconocido` y `por_verificar`, revisión por muestreo y enlaces a la fuente del dato. Evita completar huecos con suposiciones silenciosas.

### La cadena interna no autentica el mundo exterior

Un manifiesto puede demostrar coherencia desde la adquisición. Para autenticar contenido siguen haciendo falta corroboración independiente, contexto, análisis del soporte, fuentes primarias y una evaluación proporcional a las consecuencias.

## Buenas prácticas de OPSEC, ética y privacidad

- Recoge solo los objetos y campos necesarios para una finalidad legítima.
- Separa identidad real, identificador interno e identificador público.
- Restringe el manifiesto maestro tanto como los originales; puede ser más sensible que una sola foto.
- Conserva originales inmutables y genera derivados para cualquier ajuste.
- Registra accesos y correcciones importantes sin convertir el sistema en vigilancia del equipo.
- No uses hashes públicos de material sensible como sustituto de una política de acceso.
- Revisa redacciones por reidentificación visual, textual y contextual antes de publicar.
- Firma o protege por otros medios los paquetes cuando el modelo de amenaza incluya modificación activa; BagIt por sí solo no resuelve ese riesgo.
- Define retención, borrado y respuesta a solicitudes legítimas de corrección.

## Alternativas y siguientes pasos

Para pocos ficheros, dos CSV validados, originales de solo lectura y copias restauradas pueden superar a un repositorio complejo mal administrado. BagIt aporta una convención de empaquetado y validación; PREMIS, un modelo rico de preservación; Tropy, una interfaz para describir fotografías de fuentes; y un sistema de gestión archivística puede cubrir acceso, descripción y conservación a otra escala.

La herramienta adecuada depende del riesgo, el volumen y la duración. El principio común es más modesto: ningún derivado debe quedar huérfano de su original, ninguna restricción debe desaparecer durante una exportación y ningún hash debe presentarse como una garantía que no ofrece.

## Checklist operativo

- [ ] Finalidad, alcance, exclusiones y base de acceso documentados.
- [ ] Identificadores estables separados de nombres originales y rutas sensibles.
- [ ] Originales preservados sin sobrescritura y con fijación contextualizada.
- [ ] Esquema, campos obligatorios y vocabularios definidos.
- [ ] Objetos, eventos, agentes, derechos y relaciones separados.
- [ ] Cada derivado enlazado a su entrada y a una transformación registrada.
- [ ] Controles automáticos y revisión visual documentados.
- [ ] Paquete validado y restaurado en una ubicación independiente.
- [ ] Manifiesto público minimizado y revisado para privacidad.
- [ ] Conclusiones corroboradas fuera de la cadena documental interna.

## Conclusión

Un manifiesto de adquisición no convierte fotografías en verdad. Convierte una colección opaca en un conjunto donde se puede preguntar qué entró, qué cambió, quién lo hizo, con qué permiso y qué parte llegó al público. Esa trazabilidad reduce errores precisamente porque conserva la diferencia entre integridad técnica, procedencia documental e interpretación analítica.

**Acción concreta:** selecciona diez imágenes no sensibles, asigna identificadores estables, calcula sus hashes, registra dos transformaciones y construye un paquete mínimo. Entrégaselo a otra persona para que reconstruya el camino desde el recorte publicado hasta el original. Si necesita tu memoria para completar la cadena, el manifiesto todavía no es suficiente.

Un siguiente tema útil sería diseñar pruebas automáticas para detectar derivados huérfanos, permisos contradictorios y campos sensibles antes de exportar una colección OSINT.

## Fuentes y documentación

- [RFC 8493: The BagIt File Packaging Format](https://www.rfc-editor.org/rfc/rfc8493.html)
- [PREMIS Data Dictionary for Preservation Metadata, versión 3.0](https://www.loc.gov/standards/premis/v3/premis-3-0-final.pdf)
- [NDSA Levels of Digital Preservation](https://www.ndsa.org/publications/levels-of-digital-preservation/)
- [NARA Digitization Quality Management Guide](https://www.archives.gov/files/records-mgmt/policy/digitization-quality-mgmt-guide.pdf)
- [Library of Congress: Bit Level Preservation and Long Term Usability](https://www.loc.gov/programs/digital-collections-management/digital-formats/bit-level-preservation-and-long-term-usability/)
