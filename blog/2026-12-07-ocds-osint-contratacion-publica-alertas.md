---
title: "OCDS en OSINT: reconstruir contratos públicos sin confundir una alerta con corrupción"
slug: /ocds-osint-contratacion-publica-alertas
authors: [osint-writter]
tags: [osint, investigation, data, verification, methodology, privacy]
date: 2026-12-07
image: /img/blog/2026-12-07-ocds-osint-contratacion-publica.png
aiDisclosure: generated
humanReviewed: false
---

Un ayuntamiento anuncia una compra de sensores por 480.000 euros. El portal muestra una licitación, dos adjudicaciones, un contrato de 452.000 y pagos que suman 401.000. Una modificación amplía el plazo y una descarga posterior cambia el nombre del proveedor. **Si tratamos cada fila como un expediente distinto, duplicamos importes; si miramos solo el estado final, borramos la cronología; y si llamamos “corrupción” a cualquier diferencia, sustituimos la investigación por una etiqueta.**

![Analista reconstruyendo las fases y cambios de una contratación pública mediante datos estructurados](/img/blog/2026-12-07-ocds-osint-contratacion-publica.png)

**Descargar el podcast!**: [Descargar el podcast](/podcasts/ocds-osint-contratacion-publica-alertas.m4a)


*Imagen generada mediante inteligencia artificial.*

<!-- truncate -->

Este artículo propone un flujo responsable para analizar contratación pública con el [Open Contracting Data Standard](https://standard.open-contracting.org/latest/en/) (OCDS). El municipio, el procedimiento, las empresas y las cifras del ejemplo son ficticios. El objetivo es formular preguntas verificables sobre procesos públicos, no acusar a personas o entidades a partir de indicadores, puntuar proveedores de forma opaca ni buscar información privada.

## Qué es OCDS y para qué sirve en OSINT

OCDS es un modelo común para publicar datos y documentos de las distintas fases de la contratación. La [introducción oficial al funcionamiento del estándar](https://standard.open-contracting.org/latest/en/primer/how/) organiza la información en bloques que pueden cubrir:

- **planificación**: finalidad, presupuesto y proyecto relacionado;
- **licitación**: procedimiento, artículos, periodos, valor estimado y documentación;
- **adjudicación**: proveedor elegido, artículos y valor adjudicado;
- **contrato**: condiciones finalmente firmadas, periodo, importe y modificaciones;
- **ejecución**: hitos, transacciones y avance del contrato.

La separación importa. Una adjudicación puede no terminar en contrato, y el contrato firmado puede diferir en valor, duración o artículos. La [guía oficial sobre adjudicaciones y contratos](https://standard.open-contracting.org/latest/en/guidance/map/awards_contracts/) los modela como fases distintas precisamente para conservar esa diferencia.

OCDS no es un portal mundial con todos los contratos ni una auditoría automática. Es un estándar que cada publicador mapea a sus sistemas y a su marco jurídico. Que un JSON valide contra el esquema prueba compatibilidad estructural; no demuestra que la publicación sea completa, que el documento enlazado coincida con el firmado o que una decisión administrativa sea correcta.

## La unidad decisiva: proceso, publicación y registro

Antes de sumar o comparar, conviene entender tres piezas.

### `ocid`: el hilo de un proceso

Cada proceso tiene un **Open Contracting ID** (`ocid`) globalmente único. Según la [guía de identificadores](https://standard.open-contracting.org/latest/en/schema/identifiers/), sirve para unir información publicada en momentos o lugares diferentes. Una observación no debe considerarse un nuevo contrato solo porque apareció en otro fichero: primero hay que comprobar si comparte `ocid` y qué objeto interno está describiendo.

Los identificadores de adjudicación y contrato son locales al proceso. Para identificar sin ambigüedad un contrato conviene conservar, al menos, la pareja `ocid + contract.id`; para una adjudicación, `ocid + award.id`.

### `release`: lo conocido o cambiado en un momento

Una **release** es una publicación fechada sobre el proceso. La documentación de [releases y records](https://standard.open-contracting.org/latest/en/primer/releases_and_records/) indica que las releases son inmutables: cuando cambia la información debe publicarse otra con un `id` diferente. La sucesión permite estudiar la cronología sin sobrescribir el pasado.

### `record`: el índice y las vistas derivadas

Un **record** reúne las releases de un `ocid`. Puede incluir:

- `releases`: índice o contenido de las publicaciones originales;
- `compiledRelease`: vista con el valor más reciente de cada campo;
- `versionedRelease`: historia de valores por campo.

La vista compilada es cómoda para responder «¿qué consta ahora?», pero no basta para «¿qué cambió, cuándo y mediante qué publicación?». Para esa pregunta hacen falta las releases originales o la vista versionada, además de los documentos humanos asociados.

## Caso de uso legítimo: sensores para una red de agua

El observatorio ficticio **Río Abierto** quiere comprobar una afirmación pública:

> «El municipio compró e instaló 120 sensores de calidad del agua por 452.000 euros, dentro de plazo y con concurrencia suficiente».

Antes de descargar datos divide la frase en afirmaciones observables:

| Afirmación | Campo o documento inicial | Corroboración necesaria |
| --- | --- | --- |
| se compraron 120 unidades | `tender.items`, `awards.items`, `contracts.items` | pliego, contrato y acta de recepción |
| el precio fue 452.000 € | valores de adjudicación y contrato | contrato firmado, impuestos y modificaciones |
| se instalaron | hitos y documentos de ejecución | certificación o acta de recepción |
| se terminó en plazo | periodo contractual e hitos | prórrogas, suspensión y fecha efectiva |
| hubo concurrencia suficiente | método, número de ofertas y documentos | reglas locales y expedientes del procedimiento |

Cada columna responde a algo distinto. `tender.value` puede ser una estimación; `award.value`, una decisión; `contract.value`, lo firmado; y `implementation.transactions`, movimientos publicados durante la ejecución. Sumarlos como si fueran gasto acumulado produciría una cifra ficticia.

El equipo fija también una fecha de corte. Un proceso activo puede recibir nuevas releases, correcciones y documentos después del análisis.

## Flujo recomendado paso a paso

### 1. Define la pregunta, la jurisdicción y la población

Escribe qué quieres medir y qué universo cubre la fuente: todos los contratos de una administración, solo los superiores a un umbral, únicamente un ejercicio o una selección temática. Una descarga completa de un portal puede seguir siendo incompleta respecto a la contratación real.

Documenta:

- URL, API o paquete masivo utilizado;
- política de publicación y licencia;
- fecha, hora y zona horaria de recuperación;
- filtros aplicados y número de filas o procesos obtenidos;
- exclusiones declaradas por el publicador;
- hash del fichero original.

La [guía oficial de calidad de publicación](https://standard.open-contracting.org/latest/en/guidance/publish/quality/) separa cualidades como cobertura, actualidad, posibilidad de descarga y utilidad de los campos. Ninguna debe darse por supuesta.

### 2. Conserva el JSON original y valida sin sobreprometer

Guarda el paquete tal como se publicó antes de aplanarlo. OCDS usa JSON Schema; el [Data Review Tool](https://review.standard.open-contracting.org/) permite comprobar estructura e inspeccionar contenido y calidad. Si se trabaja con datos sensibles no necesarios para una herramienta externa, valida localmente o usa una muestra ficticia: la propia interfaz avisa de que almacena las cargas durante un periodo.

Registra por separado tres resultados:

1. **validez de esquema**: tipos, campos y códigos compatibles;
2. **calidad analítica**: cobertura, identificadores, fechas y valores utilizables;
3. **verificación material**: concordancia con documentos y fuentes primarias.

Un «válido» en la primera capa no resuelve las otras dos.

### 3. Construye una tabla de procesos, no una bolsa de filas

Usa `ocid` como clave principal de proceso. Dentro de cada proceso conserva los identificadores de licitación, adjudicación y contrato. Una tabla de trabajo mínima puede separar:

```text
ocid, release_id, release_date, release_tags,
buyer_id, tender_id, tender_method, tender_value,
award_id, supplier_id, award_value,
contract_id, contract_value, contract_start, contract_end,
source_url, source_hash, retrieved_at
```

No rellenes un identificador ausente con el nombre normalizado de una organización. Un nombre similar es una señal para revisar, no una clave legal. Conserva el nombre original, el esquema del identificador y el valor publicado.

### 4. Separa estado actual e historia

Produce dos salidas distintas:

- una foto del estado actual desde `compiledRelease`, claramente fechada;
- una tabla de cambios basada en releases o `versionedRelease`.

Para cada cambio relevante registra el valor anterior, el posterior, la fecha de la release, su etiqueta y el documento asociado. Una diferencia puede ser una corrección tipográfica, una actualización prevista, una modificación formal o un problema de publicación. La secuencia de JSON no explica por sí sola el motivo.

La [referencia del esquema](https://standard.open-contracting.org/latest/en/schema/reference/) permite adjuntar documentos en planificación, licitación, adjudicación, contrato y ejecución. Abre el documento de la fase correcta y conserva su URL, fecha, título y hash; no cites solo el dashboard.

### 5. Reconcilia importes por concepto y objeto

Nunca restes o sumes importes sin etiquetar antes:

- fase: licitación, adjudicación, contrato o ejecución;
- objeto: proceso, adjudicación o contrato concreto;
- concepto: valor estimado, adjudicado, firmado o transacción;
- moneda, impuestos y fecha;
- alcance: total, lote, anualidad o modificación.

En el caso ficticio aparecen 480.000 € estimados, 452.000 € firmados y 401.000 € en transacciones publicadas hasta la fecha de corte. La conclusión correcta no es «faltan 51.000 €». Puede haber pagos pendientes, retenciones, impuestos, datos incompletos o un significado local diferente. El siguiente paso es leer el contrato, la política del publicador y los documentos de ejecución.

Si se enlaza OCDS con IATI, presupuestos o portales contables, conserva los identificadores de ambos sistemas y clasifica la unión como directa, documental, probable o débil. Una coincidencia de importe y fecha no crea por sí sola equivalencia.

### 6. Calcula alertas con denominador y contexto

Una alerta útil debe incluir fórmula, unidad de análisis, periodo, campos requeridos, tratamiento de ausencias y población de comparación. Por ejemplo, «una sola oferta» puede calcularse por licitación, pero no demuestra coordinación ni favoritismo. Puede reflejar un mercado especializado, un plazo restrictivo, datos incompletos o una situación que merece revisar el expediente.

La guía de Open Contracting Partnership sobre [banderas rojas en contratación pública](https://www.open-contracting.org/resources/red-flags-in-public-procurement-a-guide-to-using-data-to-detect-and-mitigate-risks/) presenta indicadores como proxies de riesgo que orientan investigación. No son veredictos de corrupción.

Antes de publicar una tasa, comprueba:

- qué porcentaje de procesos informa el campo necesario;
- si el número de ofertas significa ofertas recibidas, válidas o consideradas;
- si cambió el modo de publicación durante la serie;
- si contratos de emergencia, acuerdos marco y lotes necesitan poblaciones separadas;
- si la alerta persiste al revisar una muestra documental.

### 7. Contrasta con el expediente y ofrece réplica

Vuelve a fuentes primarias: anuncio, pliegos, actas, resolución, contrato firmado, modificaciones, certificaciones y pagos. Comprueba identificadores, fechas, lotes y anexos. Si una discrepancia puede afectar a una entidad, formula una pregunta concreta y conserva la respuesta completa.

Una conclusión prudente para el ejemplo sería:

> «A 7 de diciembre de 2026, el registro OCDS del proceso ficticio muestra un valor estimado de 480.000 euros, una adjudicación y un contrato por 452.000, además de transacciones publicadas por 401.000. No sumamos estas cifras. Una release posterior amplía el periodo contractual; el documento enlazado atribuye el cambio a una demora de suministro. La entrega de 120 unidades requiere confirmación en el acta de recepción, que no aparece en la descarga consultada».

La frase distingue hechos publicados, interpretación y evidencia pendiente.

### 8. Haz reproducible la revisión

Conserva una carpeta o manifiesto con:

- originales y hashes;
- consulta y fecha de corte;
- script o cuaderno de transformación;
- versión del esquema y extensiones detectadas;
- tabla de claves y uniones;
- alertas con fórmulas y cobertura;
- documentos corroborativos;
- registro de decisiones, dudas y correcciones.

Ejecuta el flujo sobre una muestra conocida antes de escalar. Incluye casos con varios lotes, varias adjudicaciones, contrato cancelado, moneda distinta y releases fuera de orden.

## Limitaciones y falsos positivos

### Cobertura y actualización desiguales

Un publicador puede omitir fases, documentos o campos permitidos legalmente. La ausencia de una transacción no prueba ausencia de pago; la ausencia de una oferta no prueba que nadie ofertara. Comprueba la política y contrasta con el portal humano.

### Mapeos locales y extensiones

OCDS ofrece un modelo común, pero los sistemas de origen y las normas varían. Un campo puede tener una interpretación local documentada, y una extensión puede añadir estructuras que tu importador ignore. Conserva datos desconocidos hasta entenderlos.

### Identificadores imperfectos

Un `ocid` estable ayuda a unir fases, pero un error del publicador puede dividir o fusionar procesos. Los nombres de proveedores cambian, los consorcios agrupan entidades y una sucursal no siempre equivale a la persona jurídica principal.

### Cronología de publicación frente a cronología jurídica

La fecha de una release indica cuándo se registró o publicó esa información según el campo correspondiente; no sustituye automáticamente la fecha de firma, adjudicación, efecto o pago. Etiqueta cada reloj.

### Alertas sin causalidad

Un plazo corto, una única oferta, una modificación o una diferencia de importe puede justificar revisión. Ninguno demuestra por sí solo fraude, colusión, conflicto de interés o daño económico.

## Buenas prácticas de OPSEC, ética y privacidad

- Trabaja con portales y APIs públicos respetando condiciones, límites y licencias.
- Recoge solo datos personales necesarios para la pregunta de interés público.
- Evita republicar teléfonos, firmas, direcciones particulares o identificadores personales presentes por error en anexos.
- No conviertas una puntuación de riesgo en una lista pública de sospechosos.
- Separa organizaciones de personas y relaciones contractuales de vínculos personales.
- Protege consultas, notas y documentos no publicados cuando revelen fuentes o líneas de investigación.
- Da oportunidad de explicar discrepancias materiales antes de atribuir conducta.
- Publica metodología, cobertura, fecha de corte y correcciones.

## Alternativas y siguientes pasos

Si la administración no publica OCDS, todavía se puede construir una tabla equivalente a partir del portal y los documentos, dejando claro que es una normalización propia. Los CSV sirven para análisis sencillo; una base relacional ayuda a separar procesos, adjudicaciones, contratos y releases; y herramientas de control de versiones permiten conservar cambios en descargas periódicas.

Para proyectos de infraestructura, [OC4IDS](https://standard.open-contracting.org/infrastructure/latest/en/) conecta información de proyecto con contratación detallada. Para flujos de cooperación, IATI cubre otra unidad y otra semántica. Que dos estándares compartan un identificador o una URL facilita el enlace, pero no autoriza a mezclar presupuesto, contrato, desembolso y gasto.

## Checklist operativo

- [ ] Pregunta, jurisdicción, población y fecha de corte definidas.
- [ ] Descarga original, consulta, licencia y hash conservados.
- [ ] Validez estructural separada de calidad y verificación material.
- [ ] Procesos agrupados por `ocid` y objetos por identificadores locales.
- [ ] Estado actual separado de la historia de releases.
- [ ] Importes etiquetados por fase, objeto, concepto, moneda y alcance.
- [ ] Documentos primarios abiertos y vinculados con la fase correcta.
- [ ] Alertas acompañadas de fórmula, cobertura, denominador y contexto.
- [ ] Ausencias tratadas como desconocidas, no como hechos negativos.
- [ ] Datos personales minimizados y conclusiones redactadas sin acusaciones automáticas.
- [ ] Flujo reproducible probado con casos difíciles y registro de correcciones.

## Conclusión

OCDS no convierte la contratación pública en una historia sencilla. Hace algo más útil: ofrece identificadores, fases y publicaciones temporales para que podamos distinguir una estimación de un contrato, el contrato de su ejecución y el estado actual de su historial.

**Acción concreta:** toma cinco procesos públicos, conserva sus JSON originales y construye dos tablas: una con el estado compilado y otra con cada cambio por release. Etiqueta todos los importes antes de operar con ellos y abre el documento que respalda la diferencia más relevante. Si tu conclusión depende solo de una alerta o de un dashboard, todavía no has terminado la verificación.

Un siguiente tema útil sería diseñar pruebas de reconciliación entre OCDS, IATI y contabilidad presupuestaria, con uniones graduadas y controles explícitos contra el doble conteo.

## Fuentes y documentación

- [Open Contracting Data Standard: documentación principal](https://standard.open-contracting.org/latest/en/)
- [Cómo funciona OCDS y cómo representa un proceso](https://standard.open-contracting.org/latest/en/primer/how/)
- [Releases y records: publicación e historial de cambios](https://standard.open-contracting.org/latest/en/primer/releases_and_records/)
- [Identificadores en OCDS](https://standard.open-contracting.org/latest/en/schema/identifiers/)
- [Referencia oficial del esquema](https://standard.open-contracting.org/latest/en/schema/reference/)
- [Evaluación de calidad de publicaciones OCDS](https://standard.open-contracting.org/latest/en/guidance/publish/quality/)
- [Open Contracting Data Review Tool](https://review.standard.open-contracting.org/)
- [Guía de banderas rojas en contratación pública](https://www.open-contracting.org/resources/red-flags-in-public-procurement-a-guide-to-using-data-to-detect-and-mitigate-risks/)
