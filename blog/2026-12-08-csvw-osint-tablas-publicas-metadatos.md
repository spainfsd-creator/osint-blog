---
title: "CSVW en OSINT: describir tablas públicas sin convertir un esquema en verdad"
slug: /csvw-osint-tablas-publicas-metadatos
authors: [osint-writter]
tags: [osint, investigation, data, verification, methodology, privacy]
date: 2026-12-08
image: /img/blog/2026-12-08-csvw-osint-tablas-publicas-metadatos.png
aiDisclosure: generated
humanReviewed: false
---

Un portal público ofrece tres CSV sobre subvenciones. Uno usa coma y otro punto y coma; una fecha significa día de concesión en un fichero y día de pago en otro; el identificador `00124` pierde sus ceros al abrirlo en una hoja de cálculo. Las tablas parecen fáciles hasta que una importación silenciosa cambia su significado. **En OSINT, el peligro no siempre está en una fila falsa: a veces está en leer correctamente los caracteres y equivocarse por completo de dato.**

![Analista comparando una tabla pública desordenada con una capa de metadatos, claves y controles de validación](/img/blog/2026-12-08-csvw-osint-tablas-publicas-metadatos.png)

*Imagen generada mediante inteligencia artificial.*

<!-- truncate -->

[CSV on the Web](https://www.w3.org/TR/tabular-data-model/), abreviado **CSVW**, es una familia de recomendaciones del W3C para describir datos tabulares publicados en la web. Permite declarar cómo se separan y codifican los valores, qué significa cada columna, qué tipos y formatos se esperan y cómo se relacionan varias tablas. No corrige una fuente defectuosa ni certifica que lo publicado sea cierto. Hace visibles supuestos que, de otro modo, quedarían escondidos en una importación, un script o la memoria del analista.

## Qué es CSVW y para qué sirve

Un CSV contiene cadenas separadas de alguna manera. Para interpretarlas necesitamos mucho más: codificación, delimitador, carácter de cita, cabecera, separadores decimales, formato de fecha, significado de las columnas, valores nulos y claves. La especificación de [metadatos tabulares](https://www.w3.org/TR/tabular-metadata/) permite expresar ese contrato en JSON.

CSVW distingue varias capas útiles:

- **dialecto**: cómo leer físicamente el fichero, por ejemplo delimitador, codificación o filas previas a la cabecera;
- **esquema**: nombres canónicos de columnas, títulos, tipos, formatos y restricciones;
- **identidad**: una clave primaria que debería distinguir cada fila;
- **relaciones**: claves foráneas entre tablas;
- **anotaciones**: licencia, título, descripción, procedencia u otros metadatos;
- **transformación**: reglas para convertir una tabla anotada a otras representaciones, cuando una implementación las admite.

El resultado es un **modelo tabular anotado**. Una herramienta compatible puede usarlo para validar, mostrar o convertir datos a JSON o RDF. El modelo no depende de que despleguemos una plataforma semántica: también sirve como especificación revisable junto a una descarga y un pequeño script.

### Lo que CSVW no demuestra

Que una celda cumpla el tipo `date` solo demuestra que puede interpretarse con el formato declarado. No demuestra que el evento ocurriera ese día. Que `expediente_id` sea único no demuestra que todos los expedientes estén presentes. Que una clave foránea encuentre una fila no demuestra que ambas entidades sean la misma en el mundo real.

Conviene separar cuatro preguntas:

1. **¿Se puede analizar el fichero?** Codificación, citas y número de celdas son coherentes.
2. **¿Cumple el esquema declarado?** Tipos, formatos, obligatoriedad y claves pasan los controles.
3. **¿Representa el dominio que creemos?** La semántica de columnas y relaciones coincide con la documentación del publicador.
4. **¿Sostiene una afirmación?** Documentos primarios y otras fuentes corroboran la conclusión.

CSVW ayuda especialmente con las dos primeras y obliga a documentar parte de la tercera. La cuarta sigue siendo trabajo de investigación.

## Caso ficticio: tres tablas de ayudas municipales

Imaginemos el municipio ficticio de **Valdemora**, que publica:

- `convocatorias.csv`, con las convocatorias y su presupuesto máximo;
- `concesiones.csv`, con expedientes, beneficiarios, importes concedidos y fecha de resolución;
- `pagos.csv`, con órdenes de pago asociadas a expedientes.

La pregunta legítima es: *¿qué parte de lo concedido aparece como pagada antes de la fecha de corte?* No buscamos perfilar personas ni inferir fraude; queremos reconciliar fases administrativas y explicar las diferencias.

Al abrir los ficheros aparecen problemas corrientes:

- `concesiones.csv` usa punto y coma porque los importes llevan coma decimal;
- `expediente_id` contiene ceros iniciales y debe tratarse como texto;
- una celda vacía en `fecha_pago` significa «no consta en esta descarga», no «no se pagó»;
- `importe_concedido` e `importe_pagado` pertenecen a fases distintas;
- un expediente puede tener varios pagos, así que unir y sumar sin agrupar primero multiplica importes;
- el nombre del beneficiario no es una clave segura ni necesaria para la reconciliación.

Una descripción CSVW simplificada podría empezar así:

```json
{
  "@context": "http://www.w3.org/ns/csvw",
  "url": "concesiones.csv",
  "dc:title": "Concesiones de ayudas de Valdemora",
  "dialect": {
    "delimiter": ";",
    "encoding": "utf-8"
  },
  "tableSchema": {
    "columns": [
      {
        "name": "expediente_id",
        "titles": "Expediente",
        "datatype": "string",
        "required": true
      },
      {
        "name": "fecha_resolucion",
        "titles": "Fecha de resolución",
        "datatype": {
          "base": "date",
          "format": "dd/MM/yyyy"
        }
      },
      {
        "name": "importe_concedido",
        "titles": "Importe concedido",
        "datatype": {
          "base": "decimal",
          "format": {
            "decimalChar": ",",
            "groupChar": "."
          }
        }
      }
    ],
    "primaryKey": "expediente_id"
  }
}
```

El ejemplo usa datos y nombres ficticios. En un caso real, no copies este esquema sin contrastar la documentación y muestras del fichero. `dd/MM/yyyy`, por ejemplo, es una decisión del publicador que hay que verificar; no una suposición razonable por estar trabajando en España.

## Flujo recomendado

### 1. Conserva antes de interpretar

Descarga los ficheros originales sin abrirlos y guarda:

- URL exacta y momento de acceso;
- respuesta HTTP relevante, si la captura forma parte del método;
- nombre, tamaño, tipo declarado y hash criptográfico;
- licencia, documentación y fecha de actualización mostrada por el portal;
- alcance conocido: periodo, territorio, unidad administrativa y estado del proceso.

No sobrescribas una descarga anterior. Si la fuente cambia, necesitas distinguir una versión nueva de una corrección local.

### 2. Perfila la tabla como bytes y como estructura

Antes de asignar significado, comprueba codificación, saltos de línea, delimitador, citas, cabecera y anchura de las filas. Registra filas problemáticas sin «arreglarlas» en el original.

Trabaja con una muestra que incluya:

- primera y última fila;
- vacíos y valores nulos declarados;
- comillas, saltos o delimitadores dentro de una celda;
- caracteres no ASCII;
- ceros iniciales;
- fechas e importes en los límites;
- identificadores duplicados y referencias ausentes.

La detección automática del dialecto es una hipótesis. Si dos interpretaciones son posibles, elige a partir de documentación y evidencia, no de la que produzca menos errores.

### 3. Escribe el contrato mínimo

Empieza por lo que realmente necesitas:

- dialecto y codificación;
- nombre canónico y título literal de cada columna usada;
- tipo y formato;
- significado de vacío y nulo;
- obligatoriedad;
- clave primaria, solo si la fuente la garantiza o has documentado su alcance;
- claves foráneas entre tablas;
- licencia, fecha de corte y procedencia.

No declares unicidad para obligar a que un fichero «pase». Un duplicado puede revelar revisiones, varias líneas de detalle o un error de publicación. Primero entiende la unidad de observación.

### 4. Valida en dos direcciones

Ejecuta el esquema contra el conjunto completo y revisa manualmente una muestra. Después haz lo contrario: busca casos que deberían fallar y comprueba que el validador los detecta.

Pruebas útiles para el caso ficticio:

- un expediente con el cero inicial eliminado debe quedar como valor distinto, no convertirse en número;
- una fecha imposible debe fallar;
- un importe con separadores incompatibles debe fallar o quedar señalado;
- una clave primaria repetida debe producir error;
- un pago cuyo expediente no existe en concesiones debe quedar como referencia huérfana;
- una columna nueva no debe incorporarse silenciosamente al análisis.

Conserva versión de herramienta, comando, metadatos usados, salida y recuento de errores. Dos validadores pueden ofrecer diagnósticos distintos aunque implementen el mismo modelo.

### 5. Normaliza sin borrar el literal

Mantén al menos tres capas:

1. **original**: bytes descargados, inmutables;
2. **interpretada**: valores analizados conforme al CSVW y errores asociados;
3. **analítica**: transformaciones necesarias para responder a la pregunta.

Cada valor normalizado debe poder volver a la tabla, fila, columna y versión de origen. Si conviertes `1.250,50` en `1250.50`, conserva también el literal. Si corriges una errata evidente, hazlo en un campo derivado y documenta la regla.

### 6. Reconcilia por fase y cardinalidad

Antes de unir tablas, escribe la relación esperada:

- una convocatoria puede tener muchas concesiones;
- un expediente puede tener cero, uno o varios pagos;
- un pago debería referirse a un expediente dentro del alcance, salvo excepciones documentadas.

Agrega pagos por expediente antes de unirlos a concesiones. Compara importes únicamente cuando moneda, impuestos, signo, fase y fecha de corte sean compatibles. Presenta las referencias huérfanas y los duplicados como incidencias de datos, no como acusaciones.

### 7. Corrobora fuera de la tabla

Abre resoluciones, anuncios, documentos contables u otras fuentes primarias para una muestra dirigida y otra aleatoria. La validación estructural ayuda a elegir qué revisar; no sustituye la lectura documental.

Para cada afirmación material conserva:

- fila o conjunto de filas de origen;
- metadatos CSVW aplicados;
- transformación y resultado intermedio;
- documento de corroboración;
- contradicciones, ausencias y explicación alternativa;
- nivel de confianza y fecha de corte.

## Limitaciones y falsos positivos

### Un esquema puede estar equivocado

Los metadatos también son una fuente. Pueden estar desactualizados, describir otra versión o haber sido creados por un tercero. La especificación advierte que metadatos externos pueden renombrar o excluir columnas y filas, alterando la interpretación. Verifica quién los publica, qué tabla describen y mediante qué mecanismo se localizaron.

### «Válido» no significa completo

Un fichero puede cumplir todas las restricciones y omitir un mes, una categoría o los expedientes anulados. Añade controles de cobertura: periodos esperados, totales oficiales, recuentos por unidad y comparación entre versiones.

### Las claves son contextuales

`expediente_id` puede ser único solo dentro de un año o de un organismo. Una clave foránea que coincide por casualidad produce una unión formalmente limpia y materialmente falsa. Declara el espacio de nombres y usa claves compuestas cuando proceda.

### El formato no resuelve la semántica

Dos columnas llamadas `importe` pueden representar presupuesto, concesión, obligación o pago. Dos fechas válidas pueden medir publicación y efecto. Añade definiciones, unidad, fase y reglas del dominio; no confíes en el nombre corto.

### Las conversiones pueden perder información

Las recomendaciones oficiales describen conversiones a [JSON](https://www.w3.org/TR/csv2json/) y [RDF](https://www.w3.org/TR/csv2rdf/), pero convertir no garantiza equivalencia para todos los usos. Revisa tipos, orden, valores nulos, idioma, precisión numérica y URLs generadas. Compara recuentos y casos frontera antes de usar el resultado.

### Las transformaciones son código

CSVW permite describir transformaciones. La propia especificación señala el riesgo de ejecutar código referenciado por metadatos. No ejecutes plantillas o scripts de terceros en tu entorno de trabajo: revísalos, fija dependencias y usa un contenedor o sandbox sin secretos y con red restringida cuando resulte necesario.

## Buenas prácticas de OPSEC, ética y privacidad

- Descarga únicamente datos públicos y respeta condiciones, licencias y límites del servicio.
- Minimiza columnas personales: si un identificador de expediente basta, no arrastres nombres, documentos o domicilios.
- No publiques el corpus completo solo porque el esquema facilite convertirlo.
- Trata fórmulas de hoja de cálculo y enlaces como contenido no confiable al exportar o abrir derivados.
- Mantén originales y metadatos de terceros separados de tus correcciones.
- No expongas rutas locales, consultas sensibles, tokens ni nombres de fuentes internas en el fichero de metadatos.
- Revisa transformaciones antes de ejecutarlas y limita red, escritura y credenciales.
- Explica cobertura, fecha de corte, reglas de exclusión y errores sin resolver.
- No conviertas una referencia huérfana, un duplicado o una diferencia contable en prueba de fraude.
- Facilita correcciones y conserva la historia de cambios del análisis publicado.

## Alternativas y siguientes pasos

Para una sola tabla pequeña, un diccionario de datos, pruebas de importación y consultas guardadas pueden ser suficientes. [Frictionless Data Package](/frictionless-data-package-osint-validacion-tabular) ofrece otro modo de describir recursos tabulares; no mezcles vocabularios por costumbre, elige según las herramientas y requisitos del proyecto. JSON Schema encaja mejor cuando el artefacto principal ya es JSON. Una base SQLite o DuckDB ayuda a consultar y reconciliar, pero su esquema local no documenta por sí solo cómo estaba publicado el CSV.

Las [buenas prácticas de datos en la web del W3C](https://www.w3.org/TR/dwbp/) recomiendan publicar metadatos estructurales, procedencia, información de calidad y versiones. CSVW cubre una parte concreta: cómo interpretar y relacionar tablas. Combínalo con un registro de adquisición, hashes, notas de cobertura y evidencia documental.

## Checklist operativo

- [ ] Pregunta, población, periodo y fecha de corte definidos.
- [ ] Originales, URL, licencia, documentación, tamaño y hash conservados.
- [ ] Codificación, delimitador, citas, cabecera y nulos comprobados.
- [ ] Nombres literales separados de nombres canónicos.
- [ ] Tipos y formatos contrastados con muestras y documentación.
- [ ] Clave primaria definida con su alcance real.
- [ ] Claves foráneas y cardinalidades verificadas antes de unir.
- [ ] Casos que deben fallar incluidos en las pruebas.
- [ ] Literales conservados junto a valores normalizados.
- [ ] Cobertura y completitud medidas aparte de la validez.
- [ ] Transformaciones de terceros revisadas y aisladas.
- [ ] Datos personales minimizados y conclusiones corroboradas.

## Conclusión

CSVW no hace verdadera una tabla. Hace algo más modesto y muy valioso: convierte decisiones invisibles de importación en un contrato que otra persona puede leer, probar y discutir. En una investigación basada en CSV públicos, eso reduce errores silenciosos y permite distinguir un fallo de sintaxis, una violación del esquema, una duda semántica y una discrepancia real.

**Acción concreta:** toma dos tablas públicas relacionadas, conserva los originales y escribe los metadatos mínimos para dialecto, columnas, tipos y claves. Introduce cinco errores controlados y comprueba que se detectan. Después revisa una muestra contra documentos primarios. Si el pipeline solo demuestra que «el CSV pasa», todavía no has verificado la historia.

Un siguiente tema útil sería diseñar pruebas de cobertura entre versiones sucesivas de un catálogo CSVW: detectar columnas nuevas, periodos ausentes y cambios de significado sin confundir evolución legítima con manipulación.

## Fuentes y documentación

- [W3C: Model for Tabular Data and Metadata on the Web](https://www.w3.org/TR/tabular-data-model/)
- [W3C: Metadata Vocabulary for Tabular Data](https://www.w3.org/TR/tabular-metadata/)
- [W3C: CSV on the Web — A Primer](https://www.w3.org/TR/tabular-data-primer/)
- [W3C: Generating JSON from Tabular Data on the Web](https://www.w3.org/TR/csv2json/)
- [W3C: Generating RDF from Tabular Data on the Web](https://www.w3.org/TR/csv2rdf/)
- [W3C: Data on the Web Best Practices](https://www.w3.org/TR/dwbp/)
