---
title: "IATI en OSINT: seguir financiación de cooperación sin contar dos veces el mismo dinero"
slug: /iati-osint-financiacion-cooperacion-doble-conteo
authors: [osint-writter]
tags: [osint, investigation, data, verification, privacy]
date: 2026-12-06
image: /img/blog/2026-12-06-iati-osint-financiacion-cooperacion.png
aiDisclosure: generated
humanReviewed: false
---

Un donante anuncia 12 millones de euros para agua potable. Una agencia publica un desembolso, una ONG registra la recepción y su socio local declara el gasto. Una suma apresurada convierte el mismo dinero en 30 millones y una búsqueda por palabras mezcla proyectos que solo comparten vocabulario. **El problema no es encontrar cifras: es reconstruir qué flujo representa cada una, quién lo publicó y en qué punto de la cadena se observó.**

![Analista siguiendo flujos públicos de cooperación entre actividades, organizaciones, presupuestos y transacciones](/img/blog/2026-12-06-iati-osint-financiacion-cooperacion.png)

**Descargar el podcast!**: [Descargar el podcast](/podcasts/iati-osint-financiacion-cooperacion-doble-conteo.m4a)


*Imagen generada mediante inteligencia artificial.*

<!-- truncate -->

Este artículo propone un método responsable para investigar financiación de cooperación y ayuda humanitaria con datos de la [International Aid Transparency Initiative](https://iatistandard.org/en/about/what-is-iati/) (IATI). El programa, las entidades y los importes del ejemplo son ficticios. El objetivo es auditar afirmaciones públicas y orientar la búsqueda de documentos, no perfilar a beneficiarios, atribuir irregularidades a partir de una coincidencia ni presentar datos autodeclarados como una contabilidad consolidada.

## Qué es IATI y para qué sirve en OSINT

IATI es un estándar abierto para publicar información estructurada sobre cooperación al desarrollo y acción humanitaria. Cada organización que publica describe su trabajo mediante dos grandes clases de datos:

- **organización**: identidad, presupuestos agregados, gasto total y documentos institucionales;
- **actividad**: una unidad de trabajo definida por el propio publicador, con título, descripción, fechas, organizaciones participantes, países o regiones, sectores, presupuestos, transacciones, resultados y documentos relacionados.

La [referencia oficial del estándar](https://reference.iatistandard.org/en/iati-standard/) define las reglas y vocabularios comunes. El [IATI Datastore](https://docs.datastore.iatistandard.org/en/latest/) reúne datos de actividades publicados por las organizaciones y permite buscarlos o descargarlos como XML, JSON o CSV. Su API exige una clave y devuelve colecciones distintas para actividades, presupuestos y transacciones.

Eso abre preguntas OSINT legítimas:

- ¿qué actividades públicas mencionan un programa, un territorio o un sector?
- ¿qué organización declara aportar, recibir o ejecutar fondos?
- ¿una cifra es un presupuesto, un compromiso, un desembolso o un gasto?
- ¿qué documentos respaldan la descripción y los resultados comunicados?
- ¿cómo cambió una actividad entre dos observaciones?

IATI no es un registro bancario ni una auditoría. Los datos los publican las propias organizaciones. Que un XML cumpla el esquema significa que tiene una estructura válida; no demuestra que sea completo, actual, materialmente correcto ni comparable sin ajustes.

## Caso de uso legítimo: seguir un programa ficticio de agua

La redacción imaginaria **Cuenca Abierta** quiere comprobar esta afirmación institucional:

> «El programa Agua Norte movilizó 12 millones de euros entre 2025 y 2026 para cinco municipios».

La pregunta se divide antes de buscar:

1. ¿«movilizó» significa presupuesto, compromiso, dinero transferido o gasto ejecutado?
2. ¿los 12 millones pertenecen a una sola actividad o a un programa con actividades hijas?
3. ¿la cifra se expresa en euros nominales, en otra moneda convertida o en precios constantes?
4. ¿los cinco municipios aparecen en datos estructurados, en documentos enlazados o solo en una nota de prensa?
5. ¿varias entidades están informando sobre distintos tramos del mismo flujo?

La búsqueda inicial localiza tres actividades plausibles. Los nombres se parecen, pero los identificadores, publicadores y periodos no son iguales. Por eso el equipo no une registros por título. Crea una tabla de candidatos y conserva, para cada observación, el identificador IATI, la organización informante, la URL o consulta, la fecha de recuperación y el fichero original.

| Registro ficticio | Publicador | Papel declarado | Señal que requiere comprobación |
| --- | --- | --- | --- |
| `XA-DON-AGUANORTE` | Agencia Delta | financiador | compromiso y desembolso a una agencia multilateral |
| `XM-MUL-AGUANORTE-01` | Fondo Río | responsable de actividad | recepción, presupuesto y desembolso a un socio |
| `XI-NGO-AN-2026` | Fundación Ribera | implementador | recepción y gasto en bienes y servicios |

Los tres registros pueden describir una misma cadena desde perspectivas diferentes. Sumarlos sin modelar las relaciones inflaría el total.

## Presupuesto, compromiso, desembolso y gasto no son sinónimos

La [lista oficial de tipos de transacción](https://reference.iatistandard.org/en/iati-standard/203/codelists/transactiontype/) distingue, entre otros, fondos entrantes, compromisos salientes, desembolsos y gastos. También contempla promesas no vinculantes, reembolsos, intereses y devoluciones de principal.

Una tabla de trabajo debe conservar esa semántica:

| Tipo | Pregunta que responde | Error frecuente |
| --- | --- | --- |
| presupuesto | ¿qué se prevé asignar durante un periodo? | tratarlo como dinero ya transferido |
| compromiso | ¿qué obligación firme declara el proveedor? | sumarlo al desembolso posterior |
| desembolso | ¿qué fondos se ponen a disposición de otra entidad o actividad? | sumarlo en cada eslabón de la cadena |
| gasto | ¿qué fondos se declaran gastados en bienes o servicios? | equipararlo automáticamente con impacto |
| fondos entrantes | ¿qué importe declara recibir una actividad? | añadirlo al flujo saliente que originó la recepción |

La [guía de transacciones financieras](https://reference.iatistandard.org/en/guidance/standard-guidance/financial-transactions/) indica que cada transacción describe algo que ya ocurrió y debe incluir fecha, valor y tipo. Recomienda identificar proveedor y receptor. Aun así, esos campos pueden faltar, usar texto libre o no enlazar de forma consistente con la actividad de la otra entidad.

## Flujo recomendado de investigación

### 1. Define la afirmación y la unidad de análisis

Escribe qué quieres verificar y qué vas a contar. Una unidad puede ser:

- una actividad IATI concreta;
- una transacción única;
- el desembolso que cruza un límite institucional definido;
- el gasto declarado por el último implementador observable;
- un resultado o indicador durante un periodo.

No cambies de unidad a mitad del análisis. «Financiación anunciada», «dinero transferido» y «gasto ejecutado» producen cifras distintas aunque todas sean legítimas dentro de su definición.

### 2. Busca candidatos, no conclusiones

Empieza en IATI Datastore con términos distintivos, organizaciones, país, sector y fechas. Registra los filtros exactos. La búsqueda textual sirve para descubrir actividades, pero no para probar que dos registros describen el mismo programa.

Para cada candidato, anota:

- `iati-identifier` y organización informante;
- fecha de última actualización declarada;
- estado y fechas de la actividad;
- organizaciones participantes y sus roles;
- país, región, sector y vocabulario utilizado;
- actividades relacionadas;
- enlaces a documentos;
- presupuestos y transacciones por separado.

### 3. Conserva el dato estructurado original

Descarga el XML o JSON además del CSV de análisis. El CSV facilita revisar y agrupar, pero puede aplanar relaciones repetidas. La [documentación de la API](https://docs.datastore.iatistandard.org/en/latest/api/) advierte, por ejemplo, que listas paralelas de códigos, vocabularios y porcentajes en una respuesta aplanada no permiten saber con certeza qué valor corresponde a cuál; el XML o JSON estructurado sí conserva esa asociación.

Guarda junto al fichero:

- URL, consulta y filtros;
- fecha y zona horaria de recuperación;
- formato y colección consultada;
- hash SHA-256;
- versión o fecha del vocabulario usado;
- notas sobre campos ausentes y transformaciones.

El hash prueba que tu copia no cambió desde que lo calculaste. No autentica el contenido publicado.

### 4. Normaliza sin borrar el original

Crea una fila por transacción, no una fila por actividad con importes concatenados. Un esquema mínimo puede contener:

```text
activity_id, reporting_org_id, transaction_ref, transaction_type,
transaction_date, value, currency, value_date,
provider_org_id, provider_activity_id,
receiver_org_id, receiver_activity_id, source_hash
```

Conserva por separado el valor original y cualquier conversión. No reemplaces una moneda por otra dentro de la columna de origen. Si comparas divisas, documenta fuente del tipo de cambio, fecha aplicable, regla de redondeo y tratamiento de valores negativos.

### 5. Reconstruye relaciones con grados de certeza

La [guía de trazabilidad de IATI](https://reference.iatistandard.org/en/guidance/standard-guidance/traceability/) recomienda identificar proveedores, receptores y actividades relacionadas. Usa esos identificadores como enlaces fuertes cuando existan, pero registra también su procedencia: siguen siendo declaraciones del publicador.

Clasifica las uniones:

- **directa**: un campo referencia el identificador exacto de la otra actividad u organización;
- **documental**: un contrato, informe o ficha oficial conecta ambos registros;
- **probable**: coinciden importe, fecha, entidades y propósito, pero falta un identificador común;
- **débil**: solo coinciden título, país o palabras genéricas.

No conviertas una unión probable en directa para completar un grafo. Las discrepancias son resultados útiles.

### 6. Elige un límite que evite el doble conteo

Imagina esta cadena:

```text
Donante --8 M€ desembolsados--> Fondo --7,6 M€ desembolsados--> ONG
ONG --7,1 M€ gastados--> bienes y servicios
```

Sumar `8 + 7,6 + 7,1` no produce 22,7 millones de financiación nueva. Son observaciones de distintos tramos y conceptos. Decide de antemano qué frontera responde a tu pregunta:

- flujo que sale del donante;
- flujo que llega al implementador;
- gasto final declarado;
- diferencia entre tramos, solo después de comprobar periodos, monedas, devoluciones y alcance.

La documentación de IATI sobre uso de datos reconoce el doble conteo como un reto cuando varias organizaciones publican pasos de la misma cadena. La deduplicación puede exigir revisión manual porque los enlaces entre actividades y financiadores no se informan de forma uniforme.

### 7. Contrasta fuera de IATI

Abre los documentos enlazados y busca fuentes primarias independientes del mismo publicador cuando sea posible:

- resolución o convenio de concesión;
- presupuesto aprobado y sus modificaciones;
- portal de contratación o registro oficial;
- informe financiero o de auditoría;
- memoria de resultados con metodología;
- respuesta de la organización a una pregunta concreta.

Compara identificadores, fechas, moneda, periodo, alcance y versión. Una nota de prensa puede redondear o mezclar compromiso y gasto; un documento posterior puede corregir la cifra. Conserva ambos y explica el cambio.

### 8. Publica una conclusión acotada

Una formulación prudente sería:

> «A 6 de diciembre de 2026, la Agencia Delta declara un compromiso de 12 millones de euros y desembolsos por 8 millones para la actividad identificada. El Fondo Río publica una recepción compatible y un desembolso posterior de 7,6 millones. No sumamos ambos tramos. La relación se apoya en identificadores declarados y en el convenio enlazado; el gasto final y la cobertura municipal requieren documentación adicional».

La fecha de corte es esencial: los publicadores pueden corregir y volver a publicar sus archivos.

## Limitaciones y falsos positivos

### Cobertura desigual

No todas las organizaciones publican en IATI ni todas aportan el mismo detalle. Ausencia de un registro no equivale a ausencia de financiación. La propia guía de calidad pide mejorar puntualidad, completitud y cobertura.

### Actividades con granularidad diferente

Una organización puede publicar un programa nacional como una actividad y otra dividir su tramo en proyectos locales. El número de actividades no mide por sí mismo volumen, impacto ni fragmentación.

### Validación técnica sin auditoría material

El esquema y el IATI Validator detectan problemas estructurales. No verifican que un importe coincida con la contabilidad, que un resultado sea atribuible al programa o que un documento enlazado esté actualizado.

### Fechas y monedas que cambian la comparación

Fecha de transacción, fecha de valor y periodo presupuestario responden a conceptos distintos. Comparar importes convertidos con tipos de cambio diferentes puede crear discrepancias artificiales.

### Nombres y relaciones incompletas

Una entidad puede aparecer con variantes, sin identificador o con funciones diferentes en varias actividades. No unas organizaciones solo por similitud de nombre. Tampoco interpretes una transferencia como control societario, adjudicación o respaldo político.

### Resultados autodeclarados

Un indicador publicado ayuda a localizar la metodología y formular preguntas. No prueba causalidad. Comprueba línea de base, objetivo, valor observado, periodo, unidad, fuente y quién realizó la medición.

## Buenas prácticas de OPSEC, ética y privacidad

- Investiga programas y flujos institucionales, no la vida de beneficiarios individuales.
- Evita descargar o republicar datos personales incidentales que no sostengan la conclusión.
- No geolocalices instalaciones sensibles ni grupos vulnerables con más precisión de la necesaria.
- Respeta límites de la API y conserva resultados para no repetir consultas innecesarias.
- Separa el fichero bruto, la tabla normalizada, las uniones analíticas y las conclusiones.
- Etiqueta las relaciones como declaradas, corroboradas, probables o no resueltas.
- Pide aclaraciones con preguntas acotadas; no presentes una diferencia contable como fraude.
- Publica el método de deduplicación y también los registros excluidos.
- Revisa la licencia indicada por el publicador antes de redistribuir un conjunto derivado.
- Define una fecha de corte y un procedimiento de corrección.

## Alternativas y siguientes pasos

IATI resulta especialmente útil para descubrir y relacionar actividades de cooperación. Para contrastar cifras agregadas de ayuda oficial pueden ser pertinentes las estadísticas del Comité de Ayuda al Desarrollo de la OCDE. Los portales nacionales de presupuestos, contratación y subvenciones aportan el contexto jurídico y contable local. Los documentos del financiador y del implementador permiten comprobar si dos registros describen el mismo tramo.

No elijas una fuente única para todas las preguntas. Usa IATI como mapa estructurado de declaraciones públicas y baja después al documento que responde la afirmación concreta.

## Checklist operativo

- [ ] Pregunta, periodo, moneda y unidad de análisis definidos.
- [ ] Identificadores de actividad y organización conservados.
- [ ] Consulta, fecha de recuperación y ficheros originales registrados.
- [ ] Presupuestos, compromisos, desembolsos, fondos entrantes y gastos separados.
- [ ] Una fila por transacción en la tabla de análisis.
- [ ] Conversiones de moneda reproducibles y valores originales intactos.
- [ ] Relaciones clasificadas por fuerza y procedencia.
- [ ] Límite de agregación explícito para evitar doble conteo.
- [ ] Documentos primarios y fuentes externas contrastados.
- [ ] Datos personales minimizados y conclusiones redactadas con alcance prudente.

## Conclusión

IATI convierte miles de declaraciones dispersas en datos buscables y comparables. Su valor OSINT no está en sumar todas las columnas, sino en conservar identificadores, separar tipos de flujo y seguir cada cifra hasta quien la publicó y el documento que la contextualiza.

**Acción concreta:** toma una actividad pública, exporta sus transacciones y dibuja una cadena con publicador, proveedor, receptor, tipo, fecha, moneda e identificadores relacionados. Elige una sola frontera de agregación. Si no puedes explicar por qué dos filas representan dinero distinto, no las sumes.

Un siguiente tema útil sería diseñar pruebas de reconciliación entre IATI, portales de contratación y documentos presupuestarios sin forzar equivalencias entre identificadores incompatibles.

## Fuentes y documentación

- [IATI: qué es y qué información publica](https://iatistandard.org/en/about/what-is-iati/)
- [Referencia oficial del IATI Standard](https://reference.iatistandard.org/en/iati-standard/)
- [Tipos de información disponibles en IATI](https://reference.iatistandard.org/en/using-data/types-of-data/)
- [IATI Datastore: documentación](https://docs.datastore.iatistandard.org/en/latest/)
- [IATI Datastore API](https://docs.datastore.iatistandard.org/en/latest/api/)
- [Lista de tipos de transacción](https://reference.iatistandard.org/en/iati-standard/203/codelists/transactiontype/)
- [Guía de transacciones financieras](https://reference.iatistandard.org/en/guidance/standard-guidance/financial-transactions/)
- [Guía de trazabilidad de flujos](https://reference.iatistandard.org/en/guidance/standard-guidance/traceability/)
- [Calidad y utilidad de los datos publicados](https://reference.iatistandard.org/en/guidance/publishing-data/data-quality-and-visualisation/)
