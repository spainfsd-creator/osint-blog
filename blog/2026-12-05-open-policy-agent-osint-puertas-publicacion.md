---
title: "Open Policy Agent en OSINT: puertas de publicación sin automatizar el criterio"
slug: /open-policy-agent-osint-puertas-publicacion
authors: [osint-writter]
tags: [osint, methodology, automation, privacy, verification, opsec]
date: 2026-12-05
image: /img/blog/2026-12-05-open-policy-agent-osint-puertas-publicacion.png
aiDisclosure: generated
humanReviewed: false
---

Un equipo termina una investigación sobre contratación pública y prepara un paquete con veinte documentos, una tabla de resultados y varias capturas. Los hashes cuadran y el informe está listo, pero un derivado no apunta a ningún original, dos ficheros conservan un permiso incompatible con publicación y una columna auxiliar contiene correos que no sostienen ninguna conclusión. **El riesgo no está en calcular mal una suma: está en exportar una colección coherente por fuera y peligrosa por dentro.**

![Analista aplicando controles de relaciones, permisos y privacidad antes de publicar un paquete OSINT](/img/blog/2026-12-05-open-policy-agent-osint-puertas-publicacion.png)

*Imagen generada mediante inteligencia artificial.*

<!-- truncate -->

Este artículo propone una puerta de publicación defensiva con [Open Policy Agent](https://www.openpolicyagent.org/docs) (OPA). El caso, los nombres y los identificadores son ficticios. El objetivo es impedir errores previsibles antes de divulgar material obtenido legítimamente, no legitimar una publicación, clasificar personas ni convertir reglas técnicas en asesoramiento jurídico.

## Qué es OPA y para qué sirve en un flujo OSINT

OPA es un motor general de políticas. Recibe datos estructurados —por ejemplo, JSON— y los evalúa con reglas escritas en **Rego**, su lenguaje declarativo. La decisión puede ser un booleano, pero también una colección de infracciones con mensajes y contexto. La [documentación oficial de Rego](https://www.openpolicyagent.org/docs/policy-language) explica que las reglas razonan sobre documentos jerárquicos y producen documentos virtuales.

En una investigación, OPA no necesita ver el corpus ni acceder a Internet. Puede trabajar sobre un **manifiesto minimizado** que describa cada objeto y sus relaciones:

```json
{
  "package_id": "PA-20261205-01",
  "objects": [
    {
      "id": "OBJ-001",
      "kind": "original",
      "sha256": "valor-ficticio",
      "publication": "allowed",
      "sensitive_fields": []
    },
    {
      "id": "OBJ-002",
      "kind": "derivative",
      "parent_id": "OBJ-001",
      "publication": "allowed",
      "sensitive_fields": []
    }
  ]
}
```

Una política puede contestar preguntas concretas:

- ¿todo derivado declara un padre que existe?
- ¿algún objeto marcado para publicación conserva una restricción incompatible?
- ¿faltan hashes o identificadores obligatorios?
- ¿el paquete público incluye campos catalogados como sensibles?
- ¿se ha registrado una revisión humana para las excepciones?

La respuesta útil no es «OPA certifica el paquete». Es: «el manifiesto cumple las reglas versionadas que ejecutamos en esta revisión». La autenticidad de las fuentes, la legalidad, el interés público y la proporcionalidad siguen necesitando juicio y, cuando corresponda, revisión especializada.

## Caso de uso legítimo: una exportación documental

El observatorio ficticio **Ribera Clara** estudia la ejecución de una obra municipal. Ha descargado resoluciones públicas, creado copias redactadas y producido una tabla que enlaza cada afirmación del informe con su documento fuente.

Antes de publicar quiere imponer cuatro barreras:

1. ningún derivado puede quedar huérfano;
2. un objeto con `publication: denied` nunca puede entrar en el paquete público;
3. los campos `email_personal`, `telefono` y `firma` deben estar ausentes de los recursos exportados;
4. toda excepción necesita motivo, responsable y caducidad.

Las reglas no inspeccionan mágicamente un PDF para descubrir todo dato personal. El proceso de preparación debe extraer o declarar metadatos fiables y producir un inventario de campos. La política comprueba esa representación; si el inventario omite algo, OPA también lo omitirá.

## Flujo recomendado paso a paso

### 1. Define la decisión y su límite

Empieza por una decisión estrecha: `publishable`, `review_required` o `blocked`. Evita una puntuación opaca que mezcle integridad, privacidad y relevancia. Cada bloqueo debe poder vincularse con una regla comprensible y un objeto concreto.

Separa tres capas:

| Capa | Pregunta | Herramienta apropiada |
| --- | --- | --- |
| estructura | ¿el manifiesto tiene campos y tipos esperados? | JSON Schema |
| política | ¿las relaciones y estados permiten publicar? | OPA/Rego |
| valoración | ¿es legal, ética y editorialmente proporcionado? | revisión humana |

La versión vigente que identifica el sitio oficial de [JSON Schema](https://json-schema.org/draft/2020-12) es Draft 2020-12. Un esquema puede exigir propiedades, tipos y patrones; una política expresa relaciones y decisiones que dependen de varios objetos. Ninguna de las dos capas decide si una afirmación es verdadera.

### 2. Modela un manifiesto, no todo el archivo

Entrega al motor solo lo necesario para decidir. Un registro mínimo podría incluir:

- identificador estable y tipo de objeto;
- hash y algoritmo cuando proceda;
- padre o fuente de la que deriva;
- estado de publicación y base de esa decisión;
- categorías de sensibilidad, no el dato sensible;
- transformaciones aplicadas;
- excepción, aprobador y fecha de caducidad;
- versión del esquema y de la política.

El [NIST Privacy Framework 1.0 Core](https://www.nist.gov/system/files/documents/2021/05/05/NIST-Privacy-Framework-V1.0-Core-PDF.pdf) incluye la minimización dentro de la gestión del procesamiento de datos. En este contexto, una aplicación práctica es evaluar categorías y estados sin copiar nombres, correos o contenido documental al registro de decisiones.

### 3. Valida la forma antes de evaluar la política

Usa JSON Schema para rechazar manifiestos ambiguos: IDs vacíos, tipos desconocidos, estados fuera del vocabulario o derivados sin `parent_id`. Declara explícitamente el borrador del esquema y conserva el informe del validador.

OPA puede utilizar esquemas para mejorar su comprobación estática mediante `--schema`, según la [referencia de su CLI](https://www.openpolicyagent.org/docs/cli). Eso ayuda a detectar referencias incorrectas al escribir la política, pero no sustituye la validación completa de la instancia con una implementación de JSON Schema elegida y probada.

### 4. Escribe reglas pequeñas y explicables

Este ejemplo didáctico, pensado para la sintaxis actual documentada de Rego, localiza derivados cuyo padre no aparece en el manifiesto:

```rego
package publication

object_ids := {obj.id | some obj in input.objects}

deny contains finding if {
  some obj in input.objects
  obj.kind == "derivative"
  not obj.parent_id in object_ids
  finding := {
    "rule": "orphan_derivative",
    "object_id": obj.id,
    "message": "El derivado no referencia un objeto presente"
  }
}
```

Otra regla puede bloquear objetos expresamente denegados:

```rego
deny contains finding if {
  some obj in input.objects
  obj.publication == "denied"
  finding := {
    "rule": "publication_denied",
    "object_id": obj.id,
    "message": "El objeto conserva una restricción incompatible"
  }
}
```

Devuelve identificadores y categorías, no el contenido sensible que intentas proteger. El resultado debe permitir corregir el paquete sin convertirse en una segunda filtración.

### 5. Falla de forma cerrada y visible

Un campo ausente no debería transformarse silenciosamente en permiso. Define valores por defecto conservadores y distingue:

- **bloqueo**: incumplimiento claro, como una restricción `denied`;
- **revisión**: información insuficiente o excepción pendiente;
- **aviso**: mejora recomendable que no altera por sí sola la decisión.

La documentación de OPA advierte de que algunos errores de funciones integradas producen valores indefinidos salvo que el consumidor active el tratamiento estricto. En automatización conviene usar opciones como `--strict-builtin-errors` y diseñar el comando para que una decisión de bloqueo termine con código distinto de cero. La [guía de OPA para CI/CD](https://www.openpolicyagent.org/docs/cicd) documenta el uso de `opa eval` y sus modos de fallo en canalizaciones.

### 6. Prueba también la política

Una regla sin pruebas es otra fuente de confianza injustificada. Crea fixtures sintéticos para, al menos:

- paquete válido mínimo;
- derivado con padre inexistente;
- objeto denegado incluido en la exportación;
- categoría sensible no redactada;
- excepción caducada;
- manifiesto vacío o incompleto.

La [documentación de pruebas de OPA](https://www.openpolicyagent.org/docs/policy-testing) indica que `opa test` descubre reglas prefijadas con `test_`. En una canalización, `--fail-on-empty` evita que un error de nombre produzca una ejecución verde sin pruebas y `--strict-builtin-errors` hace visibles ciertos errores de evaluación.

```bash
opa test --fail-on-empty --strict-builtin-errors policies/
```

Incluye al menos una prueba que demuestre que cada regla **bloquea** y otra que demuestre que no bloquea un caso legítimo cercano. Así reduces tanto falsos negativos como prohibiciones excesivas.

### 7. Conserva la decisión como evidencia operativa

Archiva juntos:

- hash del manifiesto evaluado;
- revisión de la política y del esquema;
- versión fijada de OPA;
- comando y momento de ejecución;
- resultado estructurado;
- persona que revisó las excepciones;
- identificador del paquete realmente publicado.

Fija una versión explícita del ejecutable o contenedor en producción. La [documentación de despliegue en Docker](https://www.openpolicyagent.org/docs/deploy/docker) recomienda etiquetas de versión explícitas frente a `latest` para usos de producción. Reevalúa cuando cambien el paquete o la política; un resultado anterior no cubre automáticamente una exportación nueva.

### 8. Revisa una muestra y prueba el paquete final

Ejecuta la puerta sobre el artefacto que va a salir, no sobre una carpeta intermedia. Abre una muestra de los ficheros, sigue varios derivados hasta sus originales, comprueba redacciones visualmente y confirma que el índice público no revela rutas internas ni categorías innecesarias.

Si el control falla, no sobrescribas el último paquete válido. Conserva el informe, corrige el origen y genera una exportación nueva. Las excepciones deben ser pequeñas, explícitas y temporales; nunca un interruptor permanente llamado `skip_checks`.

## Limitaciones y falsos positivos

### El motor solo ve el modelo

Si un PDF contiene un teléfono y el manifiesto afirma `sensitive_fields: []`, la política puede aprobarlo. La extracción, clasificación y revisión visual son controles anteriores e independientes.

### Una relación válida puede ser incorrecta

Que `OBJ-002` apunte a `OBJ-001` no demuestra que sea realmente su derivado. La procedencia exige registrar la transformación y comprobar una muestra desde el original hasta el producto.

### Una regla puede congelar una mala interpretación

Los permisos no siempre caben en `allowed/denied`: pueden depender de finalidad, jurisdicción, licencia, consentimiento, embargo o contexto. Modela `unknown` y `review_required`; no fuerces una autorización cuando falta información.

### Automatizar puede ampliar la exposición

Centralizar manifiestos, resultados y excepciones crea un nuevo activo sensible. Minimiza entradas y salidas, limita accesos, evita servicios externos para material reservado y define retención y borrado.

### Un pase verde no valida la investigación

OPA comprueba reglas declaradas. No autentica documentos, no verifica cálculos que no se modelaron, no detecta sesgos editoriales y no demuestra proporcionalidad. Una puerta técnica reduce errores repetibles; no sustituye la corroboración ni la responsabilidad de publicar.

## Buenas prácticas de OPSEC, ética y privacidad

- Ejecuta la evaluación localmente cuando el manifiesto sea sensible.
- Pasa categorías e identificadores, no valores personales ni fragmentos de documentos.
- Mantén separadas las políticas públicas, los datos de referencia y las excepciones restringidas.
- Registra quién aprobó una excepción sin exponer más identidad de la necesaria.
- Prueba reglas con fixtures ficticios; no uses expedientes reales en repositorios públicos.
- Revisa los mensajes de error para que no impriman datos sensibles.
- Exige caducidad y nueva revisión para toda excepción.
- Haz que la ausencia de estado produzca revisión, no permiso implícito.
- Conserva una ruta manual de parada y corrección.
- Publica las categorías de control cuando aporte transparencia, no el manifiesto maestro si revela la colección.

## Alternativas y siguientes pasos

Para un paquete pequeño, un script corto y revisado puede ser más claro que incorporar otro motor. JSON Schema encaja cuando el problema principal es la forma de un documento. Frictionless Data Package sirve para describir y validar recursos tabulares. BagIt aporta manifiestos de integridad para transferencias. OPA resulta útil cuando muchas colecciones deben compartir decisiones relacionales versionadas y explicables.

No acumules capas por prestigio. Elige la herramienta después de escribir tres fallos que deben bloquear la publicación y tres casos legítimos que deben pasar.

## Checklist operativo

- [ ] Decisión y límites de la automatización documentados.
- [ ] Manifiesto minimizado y validado contra un esquema versionado.
- [ ] Derivados enlazados con padres existentes.
- [ ] Restricciones y estados desconocidos tratados de forma conservadora.
- [ ] Categorías sensibles excluidas del paquete y de los logs.
- [ ] Excepciones con motivo, responsable y caducidad.
- [ ] Políticas probadas con casos positivos y negativos ficticios.
- [ ] Ejecución estricta y fallo visible en la canalización.
- [ ] Resultado vinculado por hash al paquete realmente publicado.
- [ ] Muestra final revisada visualmente por una persona.

## Conclusión

Una puerta de publicación no decide qué merece salir a la luz. Hace algo más modesto y valioso: obliga a expresar las condiciones mínimas, detectar relaciones rotas y detener una exportación cuando sus propios metadatos contradicen la decisión de publicarla.

**Acción concreta:** construye un manifiesto ficticio con un original, un derivado correcto, otro huérfano y un objeto denegado. Escribe dos reglas y sus pruebas. Si el resultado no explica qué objeto falló y por qué, mejora el contrato antes de conectarlo a una publicación real.

Un siguiente tema útil sería diseñar un registro de excepciones que permita caducar permisos y demostrar que una dispensa retirada ya no abre ninguna ruta de publicación.

## Fuentes y documentación

- [Open Policy Agent: documentación principal](https://www.openpolicyagent.org/docs)
- [OPA: lenguaje de políticas Rego](https://www.openpolicyagent.org/docs/policy-language)
- [OPA: pruebas de políticas](https://www.openpolicyagent.org/docs/policy-testing)
- [OPA: uso en canalizaciones CI/CD](https://www.openpolicyagent.org/docs/cicd)
- [JSON Schema Draft 2020-12](https://json-schema.org/draft/2020-12)
- [NIST Privacy Framework 1.0 Core](https://www.nist.gov/system/files/documents/2021/05/05/NIST-Privacy-Framework-V1.0-Core-PDF.pdf)
