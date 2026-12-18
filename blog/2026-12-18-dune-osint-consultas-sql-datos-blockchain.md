---
title: "Dune en OSINT: consultar datos de blockchain sin convertir una gráfica en una conclusión"
slug: /dune-osint-consultas-sql-datos-blockchain
authors: [osint-writter]
tags: [osint, blockchain, data, verification, methodology, tooling]
date: 2026-12-18
image: /img/blog/2026-12-18-dune-osint-consultas-sql-datos-blockchain.jpg
aiDisclosure: generated
humanReviewed: false
---

Una gráfica muestra que una dirección recibió una gran cantidad de tokens durante una semana. ¿Fue una compra, un reembolso, un movimiento entre carteras del mismo servicio o una transferencia cuyo valor en dólares se recalculó después? Dune permite formular la pregunta con SQL sobre datos públicos de varias cadenas; la respuesta depende de qué tabla, periodo y reglas se hayan elegido.

![Ilustración editorial de una investigación de blockchain con una consulta SQL, un grafo de direcciones ficticias y una cronología de transacciones](/img/blog/2026-12-18-dune-osint-consultas-sql-datos-blockchain.jpg)

*Imagen generada mediante inteligencia artificial.*

<!-- truncate -->

*Entrada generada mediante inteligencia artificial y publicada sin revisión humana.*

## Qué es Dune y para qué sirve

Dune es una plataforma para explorar y consultar datos de blockchain. Su catálogo ofrece capas de datos **sin procesar**, **decodificados** y **curados**. Las tablas sin procesar representan bloques, transacciones, registros y trazas ingeridos desde las cadenas. Las decodificadas aplican interfaces de contratos (ABI) para presentar eventos y llamadas con campos legibles. Las curadas normalizan estructuras para análisis repetidos, como transferencias de tokens o intercambios descentralizados. [Catálogo de datos de Dune](https://dune.com/docs/data-catalog/overview) · [Data Explorer](https://dune.com/docs/web-app/query-editor/data-explorer)

La plataforma ejecuta consultas en DuneSQL, un motor basado en Trino, y permite guardar consultas y crear visualizaciones o paneles. Un resultado compartido puede ayudar a otra persona a repetir el análisis, siempre que se publiquen también el SQL, el intervalo temporal, los filtros y las decisiones de interpretación. [Editor de consultas](https://dune.com/docs/web-app/query-editor/query-window) · [Compartir consultas y paneles](https://dune.com/docs/web-app/share)

## Caso legítimo: revisar los flujos de un contrato propio

Imaginemos que un equipo de cumplimiento tiene autorización para revisar un contrato de pruebas propio. Quiere conocer las transferencias observadas durante un intervalo concreto y comprobar si un informe interno cuenta correctamente las salidas. Se puede explorar una tabla curada, como `tokens.transfers`, que incluye campos de cadena, hora, contrato, dirección de origen y destino, importe y hash de transacción. Antes de ejecutar, el Data Explorer permite inspeccionar el esquema real disponible.

El siguiente ejemplo es una plantilla ilustrativa. Usa una dirección ficticia y un periodo explícito; no pretende atribuir una cartera a una persona:

```sql
SELECT
    block_time,
    tx_hash,
    contract_address,
    amount,
    symbol,
    "from",
    "to"
FROM tokens.transfers
WHERE blockchain = 'ethereum'
  AND block_month >= DATE '2026-10-01'
  AND block_time >= TIMESTAMP '2026-10-01 00:00:00'
  AND block_time <  TIMESTAMP '2026-11-01 00:00:00'
  AND ("from" = 0x0000000000000000000000000000000000000001
       OR "to" = 0x0000000000000000000000000000000000000001)
ORDER BY block_time, tx_hash
LIMIT 500;
```

La dirección de ejemplo es solo un marcador. Sustitúyela por una dirección de un sistema bajo tu responsabilidad o dentro de una investigación autorizada. En tablas particionadas, filtrar por cadena y fecha puede reducir el volumen escaneado; Dune recomienda revisar las particiones en el catálogo y acotar las columnas seleccionadas. [Buenas prácticas de consultas](https://dune.com/docs/query-engine/writing-efficient-queries)

## Flujo recomendado

1. **Define una pregunta observable.** Por ejemplo: «¿Qué transferencias registra esta tabla entre dos fechas?». Evita empezar por una afirmación sobre quién controla una dirección.
2. **Identifica la cadena y el tipo de dato.** Un registro de transacción, un evento decodificado y una tabla curada responden preguntas distintas. Anota el nombre completo de la tabla y revisa sus columnas.
3. **Escribe una consulta acotada.** Incluye cadena, intervalo, dirección o contrato pertinente y columnas mínimas. Usa un límite durante la exploración, pero no lo presentes como un recuento completo.
4. **Comprueba ejemplos contra la fuente de la cadena.** Revisa varios hashes en un explorador o nodo independiente. Confirma la hora, el activo, el contrato y el sentido de la transferencia.
5. **Guarda el contexto junto al resultado.** Conserva el SQL, la fecha de ejecución, los parámetros, la tabla, su documentación y cualquier limitación conocida. Si reutilizas un panel, explica sus filtros.
6. **Separa observación de atribución.** Una dirección que interactúa con una dirección etiquetada no queda automáticamente bajo el mismo control. Trata etiquetas y agrupaciones como hipótesis que exigen corroboración independiente.

## Qué no demuestra una consulta

Una consulta demuestra, como máximo, qué filas devolvió una tabla bajo una versión determinada de la consulta y los datos disponibles al ejecutarla. No demuestra por sí sola la identidad de quien controla una dirección, el propósito de una transferencia ni el origen económico de unos fondos.

La **capa de datos importa**. La decodificación transforma bytes siguiendo una ABI; si la interfaz falta, está incompleta o no corresponde al contrato, la lectura puede ser parcial o equivocada. Las tablas curadas incorporan normalizaciones y reglas propias. Dune documenta que la actualización y la frescura varían entre datos sin procesar, decodificados y curados; algunos resultados pueden cambiar cuando llegan precios o se corrigen datos. Guarda una copia de la consulta y anota cuándo se ejecutó. [Frescura de los datos](https://dune.com/docs/data-catalog/data-freshness) · [Calidad y fiabilidad](https://dune.com/docs/data-catalog/data-quality) · [Registro de cambios](https://dune.com/docs/docs/data-changelog)

También hay falsos positivos analíticos: una transferencia entre carteras operativas puede parecer un ingreso externo; un puente puede dividir un movimiento en varias etapas; las tarifas, conversiones y precios estimados alteran agregados. Repite el cálculo con otra tabla o explorador, inspecciona transacciones concretas y documenta qué casos quedan fuera.

## Privacidad y uso responsable

Que una cadena sea pública no convierte toda investigación sobre sus participantes en inocua. En la Unión Europea, el Comité Europeo de Protección de Datos advierte que una clave pública puede constituir dato personal cuando permite identificar a alguien. Limita la consulta a una finalidad legítima, reduce la exposición de direcciones individuales y evita publicar identidades, domicilios u otros datos sensibles sin una base y un interés público claros. [Resumen del CEPD sobre datos personales en cadenas de bloques](https://www.edpb.europa.eu/system/files/2025-05/edpb-summary-022025-blockchains_en.pdf)

## Alternativas y siguiente paso

Para verificar una sola transacción, un explorador de bloques puede bastar y ofrecer un enlace directo al registro. Para análisis propios con nodos, SQL local y modelos controlados, se puede combinar la exportación de datos con DuckDB o una base de datos local; eso aumenta el trabajo de ingesta y mantenimiento. Dune resulta útil cuando la pregunta requiere tablas curadas, consultas compartibles o comparación entre cadenas, pero el catálogo y sus transformaciones deben formar parte de la cita.

**Idea práctica:** guarda junto a cada cifra la consulta exacta, el intervalo y el nombre de la tabla. Una gráfica reproducible facilita el contraste; una etiqueta de entidad no sustituye la evidencia. El siguiente paso natural es comparar cómo documentan procedencia y cobertura Dune, un explorador de bloques y una consulta sobre datos sin procesar.

## Fuentes

- [Catálogo de datos de Dune](https://dune.com/docs/data-catalog/overview)
- [Data Explorer](https://dune.com/docs/web-app/query-editor/data-explorer)
- [Buenas prácticas para consultas eficientes](https://dune.com/docs/query-engine/writing-efficient-queries)
- [Frescura de los datos](https://dune.com/docs/data-catalog/data-freshness)
- [Calidad y fiabilidad de los datos](https://dune.com/docs/data-catalog/data-quality)
- [Resumen del CEPD: datos personales en una cadena de bloques](https://www.edpb.europa.eu/system/files/2025-05/edpb-summary-022025-blockchains_en.pdf)
