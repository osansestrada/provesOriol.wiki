# Definición técnica del modelo de schemas

Este documento describe la configuración y uso del nuevo modelo de esquemas de carga, alineado con la definición técnica y el esquema de validación actualizado.

## Índice

- [1. Glosario](#1-glosario)
- [2. Descripción general del esquema de carga](#2-descripción-general-del-esquema-de-carga)
  - [2.1 Tabla de atributos de esquema de carga](#21-tabla-de-atributos-de-esquema-de-carga)
- [3. Definición de datos del fichero, sección `model`](#3-definición-de-datos-del-fichero-sección-model)
  - [3.1. Tabla de atributos de `model`](#31-tabla-de-atributos-de-model)
  - [3.2. Atributos básicos (`name`, `type`, `description`)](#32-atributos-básicos-name-type-description)
    - [3.2.1. Nombre (`name`)](#321-nombre-name)
      - [3.2.1.1 Nombres de dato especiales - (`#system#` y `#clau#`)](#3211-nombres-de-dato-especiales---system-y-clau)
      - [3.2.1.2 Verificaciones sobre datos `#system#`](#3212-verificaciones-sobre-datos-system)
    - [3.2.2. Descripción (`description`)](#322-descripción-description)
    - [3.2.3. Tipo de dato (`type`)](#323-tipo-de-dato-type)
      - [3.2.3.1. Valores esperados según tipo](#3231-valores-esperados-según-tipo)
  - [3.3. Preprocesamiento (`preprocessing`)](#33-preprocesamiento-preprocessing)
    - [3.3.1. Acción rellenar (`fill`)](#331-acción-rellenar-fill)
    - [3.3.2. Acción traducir (`translate`)](#332-acción-traducir-translate)
    - [3.3.3. Acción transformar (`transform`)](#333-acción-transformar-transform)
  - [3.4. Reglas de validación (`rules`)](#34-reglas-de-validación-rules)
    - [3.4.1. Validación de presencia (`presence`)](#341-validación-de-presencia-presence)
    - [3.4.2. Cumplimiento de formato (`format`)](#342-cumplimiento-de-formato-format)
    - [3.4.3. Valor perteneciente a tabla interna (`reference`)](#343-valor-perteneciente-a-tabla-interna-reference)
      - [3.4.3.1. Propagación de atributos adicionales (`master` y `reference`)](#3431-propagación-de-atributos-adicionales-master-y-reference)
      - [3.4.3.2. Datos relacionados (`relation`)](#3432-datos-relacionados-relation)
    - [3.4.4. Submodelo de atributos para listas (`model`)](#344-submodelo-de-atributos-para-listas-model)
      - [3.4.4.1. Reglas `rules` aplicables a datos `list`](#3441-reglas-rules-aplicables-a-datos-list)
      - [3.4.4.2 Condiciones `conditions` aplicables a `list`](#3442-condiciones-conditions-aplicables-a-list)
- [4. Definición de cálculo de datos, sección `values`](#4-definición-de-cálculo-de-datos-sección-values)
  - [4.1. Tabla de atributos de `values`](#41-tabla-de-atributos-de-values)
  - [4.2. Atributos básicos (`name`, `type`, `description`)](#42-atributos-básicos-name-type-description)
    - [4.2.1 Nombre (`name`)](#421-nombre-name)
    - [4.2.2 Descripción (`description`)](#422-descripción-description)
    - [4.2.3 Tipo de dato (`type`)](#423-tipo-de-dato-type)
  - [4.3. Acciones (`actions`)](#43-acciones-actions)
    - [4.3.1. Tipos de acción (`type`)](#431-tipos-de-acción-type)
    - [4.3.2. Acción asignar valor fijo (`value`)](#432-acción-asignar-valor-fijo--action--value--)
      - [4.3.2.1. Palabras reservadas para utilizar en `value` y `valueElse`](#4321-palabras-reservadas-para-utilizar-en-value-y-valueelse)
    - [4.3.3. Acción "copiar" dato recibido (`copyData`)](#433-acción-copiar-dato-recibido--action--copydata--)
    - [4.3.4. Acción "renombrar" dato recibido (`renameData`)](#434-acción-renombrar-dato-recibido--action--renamedata--)
    - [4.3.5. Acción cálculo de valor (`calculation`)](#435-acción-cálculo-de-valor--action--calculation--)
    - [4.3.6. Acción lista de valores (`list`)](#436-acción-lista-de-valores--action--list--)
- [5. Condiciones (`condition`)](#5-condiciones-condition)
  - [5.1. Estructura de un objeto `condition`](#51-estructura-de-un-objeto-condition)
  - [5.2. Palabras reservadas para utilizar en `condition` y `format`](#52-palabras-reservadas-para-utilizar-en-condition-y-format)
  - [5.3. Tabla de operadores permitidos en `condition` y `format`](#53-tabla-de-operadores-permitidos-en-condition-y-format)

---

## Índice de ejemplos

- [Ejemplo 1: Atributos básicos (`name`, `type`, `description`)](#ejemplo-1-atributos-básicos-name-type-description)
- [Ejemplo 2: Configuración de dato especial en lista `#clau#`](#ejemplo-2-configuración-de-dato-especial-en-lista-clau)
- [Ejemplo 3: Configuración dato técnico`#system#transactionId`](#ejemplo-3-configuración-dato-técnicosystemtransactionid)
- [Ejemplo 4: Configuración dato técnico`#system#scopes`](#ejemplo-4-configuración-dato-técnicosystemscopes)
- [Ejemplo 5: Configuración dato técnico`#system#manager`](#ejemplo-5-configuración-dato-técnicosystemmanager)
- [Ejemplo 6: Configuración dato técnico`#system#initialProcessingMode`](#ejemplo-6-configuración-dato-técnicosysteminitialprocessingmode)
- [Ejemplo 7: Valores numéricos soportados (número)](#ejemplo-7-valores-numéricos-soportados-número)
- [Ejemplo 8: Valores numéricos soportados (string)](#ejemplo-8-valores-numéricos-soportados-string)
- [Ejemplo 9: Valores boolean soportados](#ejemplo-9-valores-boolean-soportados)
- [Ejemplo 10: Valores fecha soportados](#ejemplo-10-valores-fecha-soportados)
- [Ejemplo 11: Preprocessing fill](#ejemplo-11-preprocessing-fill)
- [Ejemplo 12: Preprocessing translate](#ejemplo-12-preprocessing-translate)
- [Ejemplo 13: Preprocessing transform](#ejemplo-13-preprocessing-transform)
- [Ejemplo 14: Rules completo](#ejemplo-14-rules-completo)
- [Ejemplo 15: Presencia required](#ejemplo-15-presencia-required)
- [Ejemplo 16: Presencia required con condición](#ejemplo-16-presencia-required-con-condición)
- [Ejemplo 17: Formato pattern](#ejemplo-17-formato-pattern)
- [Ejemplo 18: Formato pattern con condición](#ejemplo-18-formato-pattern-con-condición)
- [Ejemplo 19: Reference a tabla reference codPaises](#ejemplo-19-reference-a-tabla-reference-codpaises)
- [Ejemplo 20: Reference a tabla master barems_v2](#ejemplo-20-reference-a-tabla-master-barems_v2)
- [Ejemplo 21: Reference a tabla security scopes](#ejemplo-21-reference-a-tabla-security-scopes)
- [Ejemplo 22: Reference a tabla security managers](#ejemplo-22-reference-a-tabla-security-managers)
- [Ejemplo 23: Propagación de atributos reference](#ejemplo-23-propagación-de-atributos-reference)
- [Ejemplo 24: Propagación de atributos master](#ejemplo-24-propagación-de-atributos-master)
- [Ejemplo 25: Reference con relation](#ejemplo-25-reference-con-relation)
- [Ejemplo 26: Reference con relation y condition](#ejemplo-26-reference-con-relation-y-condition)
- [Ejemplo 27: Submodelo de lista](#ejemplo-27-submodelo-de-lista)
- [Ejemplo 28: Submodelo de lista con condiciones](#ejemplo-28-submodelo-de-lista-con-condiciones)
- [Ejemplo 29: Atributos básicos values (`name`, `type`, `description`)](#ejemplo-29-atributos-básicos-values-name-type-description)
- [Ejemplo 30: Acción value con condición y valueElse](#ejemplo-30-acción-value-con-condición-y-valueelse)
- [Ejemplo 31: Acción value palabras reservadas](#ejemplo-31-acción-value-palabras-reservadas)
- [Ejemplo 32: Acción copiar con condición y valueElse](#ejemplo-32-acción-copiar-con-condición-y-valueelse)
- [Ejemplo 33: Acción copiar lista con condición](#ejemplo-33-acción-copiar-lista-con-condición)
- [Ejemplo 34: Acción renombrar con condición y valueElse](#ejemplo-34-acción-renombrar-con-condición-y-valueelse)
- [Ejemplo 35: Acción renombrar lista con condición](#ejemplo-35-acción-renombrar-lista-con-condición)
- [Ejemplo 36: Acción cálculo concatenate](#ejemplo-36-acción-cálculo-concatenate)
- [Ejemplo 37: Acción lista](#ejemplo-37-acción-lista)
- [Ejemplo 38: Condiciones](#ejemplo-38-condiciones)
- [Ejemplo 39: Uso de `#data#` en `condition` en model de dato básico](#ejemplo-39-uso-de-data-en-condition-en-model-de-dato-básico)
- [Ejemplo 40: Condition en model de lista con #item#](#ejemplo-40-condition-en-model-de-lista-con-item)
- [Ejemplo 41: Uso de `#count_items#` en `condition` en model de lista](#ejemplo-41-uso-de-count_items-en-condition-en-model-de-lista)
- [Ejemplo 42: Uso de `#item_id#` en `condition` en model de lista](#ejemplo-42-uso-de-item_id-en-condition-en-model-de-lista)
- [Ejemplo 43: Uso de operador `equals` en `condition` y `format`](#ejemplo-43-uso-de-operador-equals-en-condition-y-format)
- [Ejemplo 44: Uso de operador `notEquals` en `condition` y `format`](#ejemplo-44-uso-de-operador-notequals-en-condition-y-format)
- [Ejemplo 45: Uso de operador `in` en `condition` y `format`](#ejemplo-45-uso-de-operador-in-en-condition-y-format)
- [Ejemplo 46: Uso de operador `notIn` en `condition` y `format`](#ejemplo-46-uso-de-operador-notin-en-condition-y-format)
- [Ejemplo 47: Uso de operador `greaterThan` en `condition` y `format`](#ejemplo-47-uso-de-operador-greaterthan-en-condition-y-format)
- [Ejemplo 48: Uso de operador 'greaterThanOrEquals' en `condition` y `format`](#ejemplo-48-uso-de-operador-greaterthanorequals-en-condition-y-format)
- [Ejemplo 49: Uso de operador `lessThan` en `condition` y `format`](#ejemplo-49-uso-de-operador-lessthan-en-condition-y-format)
- [Ejemplo 50: Uso de operador `lessThanOrEquals` en `condition` y `format`](#ejemplo-50-uso-de-operador-lessthanorequals-en-condition-y-format)
- [Ejemplo 51: Uso de operador `isNull` en `condition` y `format`](#ejemplo-51-uso-de-operador-isnull-en-condition-y-format)
- [Ejemplo 52: Uso de operador `isNotNull` en `condition` y `format`](#ejemplo-52-uso-de-operador-isnotnull-en-condition-y-format)
- [Ejemplo 53: Uso de operador `contains` en `condition` y `format`](#ejemplo-53-uso-de-operador-contains-en-condition-y-format)
- [Ejemplo 54: Uso de operador `notContains` en `condition` y `format`](#ejemplo-54-uso-de-operador-notcontains-en-condition-y-format)
- [Ejemplo 55: Uso de operador `startsWith` en `condition` y `format`](#ejemplo-55-uso-de-operador-startswith-en-condition-y-format)
- [Ejemplo 56: Uso de operador `endsWith` en `condition` y `format`](#ejemplo-56-uso-de-operador-endswith-en-condition-y-format)
- [Ejemplo 57: Uso de operador `matches` en `condition` y `format`](#ejemplo-57-uso-de-operador-matches-en-condition-y-format)
- [Ejemplo 58: Uso de operador `minLength` en `condition` y `format`](#ejemplo-58-uso-de-operador-minlength-en-condition-y-format)
- [Ejemplo 59: Uso de operador `maxLength` en `condition` y `format`](#ejemplo-59-uso-de-operador-maxlength-en-condition-y-format)
- [Ejemplo 60: Uso de operador `pattern` en `condition` y `format`](#ejemplo-60-uso-de-operador-pattern-en-condition-y-format)
- [Ejemplo 61: Uso de operador `idEspaidoc` en `condition` y `format`](#ejemplo-61-uso-de-operador-idespaidoc-en-condition-y-format)
- [Ejemplo 62: Uso de operador `document` en `condition` y `format`](#ejemplo-62-uso-de-operador-document-en-condition-y-format)

---

# 1. Glosario

- **TM**: Tramitador de expedientes Multifamília.
- **Esquema de carga**: Fichero JSON que configura el proceso de carga de un fichero de datos.
- **Fichero de carga**: Fichero de datos que crea o modifica expedientes en TM.
- **Ámbito**: Contexto territorial y/o organizativo al que pertenece un expediente.
- **Preprocesamiento**: Modificaciones aplicadas a los datos antes de la validación (`fill`, `translate`, `transform`).
- **Acción**: Operación que se realiza para calcular o transformar un dato (`value`, `calculation`, `copyData`, `renameData`, `list`).
- **Condición**: Reglas que determinan cuándo se aplica una acción o validación.
- **Presencia**: Reglas que definen si un campo es obligatorio o prohibido (`required`, `forbidden`).
- **Formato**: Validaciones sobre la estructura o patrón de un dato (`pattern`, `minLength`, etc.).
- **Referencia**: Validación que comprueba la existencia de un valor en una tabla interna.
- **Propagación**: Acción de añadir atributos adicionales al expediente desde una tabla de referencia.
- **Submodelo**: Definición de los atributos de los elementos de una lista.
- **Palabra reservada**: Términos especiales que tienen un significado concreto en el esquema (`#system#`, `#clau#`, `#item#`, `#count_items#`, `#item_id#`).
- **Tabla de referencia**: Catálogo interno usado para validar y propagar datos.
- **Relación**: Asociación entre campos del fichero y columnas de una tabla de referencia.
- **Dato calculado**: Campo cuyo valor se obtiene a partir de acciones o cálculos.
- **Dato técnico**: Campo reservado para información de control o gestión del sistema.
- **Dato de lista**: Campo que representa una colección de elementos con submodelo propio.
- **Máscara**: Patrón usado para transformar datos (en `transform`).
- **Ámbito**: Contexto territorial/organizativo de un expediente.
- **Operador**: Tipo de comparación en condiciones y formatos (`equals`, `in`, `greaterThan`, etc.)
- **Catálogo maestro**: Tabla de referencia con clave principal y múltiples atributos adicionales.
- **Catálogo de referencia**: Tabla de referencia clave-valor que puede incluir asociaciones con otros catálogos relacionados.
- **Catálogo de seguridad**: Tablas internas que gestionan permisos y accesos (ej. `scopes`, `managers`).
---
# 2. Descripción general del esquema de carga

Un esquema de carga se utiliza para configurar como debe procesar TM los datos de un fichero de carga. Concretamente se puden configurar los siguientes aspectos:
- Definir los datos que se van a recibir en el fichero de carga.
- Definir transformaciones que se deben aplicar a los datos recibidos en el fichero de carga antes de procesarlo.
- Definir el tipo de dato que se espera recibir en el fichero de carga.
- Definir reglas de presencia que deben cumplir los datos recibidos en el fichero de carga antes de realizar la carga.
- Definir reglas de formato que deben cumplir los datos recibidos en el fichero de carga antes de realizar la carga.
- Definir reglas de referencia para datos codificados, estas reglas verifican que un dato informado es la clave primaria de un catálogo de datos internos de TM y además complementa los datos cargados con la información asociada a dicha clave
- Definir las acciones que se deben realizar para asignar valores a los datos recibidos en el fichero de carga.
- Definir las acciones que se deben realizar para calcular datos adicionales a partir de los datos recibidos en el fichero de carga.

Un esquema de carga se compone de 3 secciones principales:
- `defaultScopes` (Opcional): Listado de ámbitos predeterminados para asignar al expediente sin no se informa `#system#scopes`. En caso de no informar `defaultScopes` ni `#system#scopes` el expediente se asignará al ámbito por defecto `senseAmbits`.
- `model`: Definición de los datos que se reciben en el fichero de carga.
- `values`: Definición de datos adicionales a cargar que se calculan a partir de los datos recibidos en el fichero de carga.


## 2.1 Tabla de atributos de esquema de carga

| Path                                         | Descripción                                                            | Tipo de dato esperado |
|----------------------------------------------|------------------------------------------------------------------------|-----------------------|
| defaultScopes[]                             | Ámbitos predeterminados para asignar al expediente                     | Array<String>         |
| model                                        | Array de objetos que definen los campos del fichero y sus validaciones | Array<Object>         |
| model[].name                                 | Nombre del campo                                                       | String                |
| model[].type                                 | Tipo de dato (text, number, boolean, data, list)                       | String (enum)         |
| model[].description                          | Descripción del campo                                                  | String                |
| model[].preprocessing                        | Transformaciones pre validación aplicables al campo                    | Array<Object>         |
| model[].preprocessing[].type                 | Tipo de acción (fill, translate, transform)                            | String (enum)         |
| model[].preprocessing[].condition            | Condiciones para aplicar la acción                                     | Array<Condition>         |
| model[].preprocessing[].condition[].field    | Dato al que aplicar el operador                                        | String                |
| model[].preprocessing[].condition[].operator | Operador que indica la función de condición                            | String                |
| model[].preprocessing[].condition[].param    | Parametro de la condición                                              | Object                |
| model[].preprocessing[].params            | Parámetros para la función de cálculo                                  | Object                        |
| model[].preprocessing[].params.character  | Carácter de relleno (solo fill)                                        | String                        |
| model[].preprocessing[].params.size       | Tamaño de relleno (solo fill)                                          | Number                        |
| model[].preprocessing[].params.direction  | Dirección de relleno (solo fill)                                       | String (l/r)                  |
| model[].preprocessing[].params.table      | Tabla de traducción (solo translate)                                   | String                        |
| model[].preprocessing[].params.type       | Tipo de transformación (solo transform)                                | String (data/number)          |
| model[].preprocessing[].params.mask       | Máscara de transformación (solo transform)                             | String                        |
| model[].rules                             | Validaciones aplicables al campo                                       | Object                        |
| model[].rules.presence                    | Validaciones de presencia (required/forbidden)                         | Array<Object>                 |
| model[].rules.presence[].type             | Tipo de presencia (required, forbidden)                                | String (enum)                 |
| model[].rules.presence[].condition       | Condiciones para la validación de presencia                            | Array<Condition>                 |
| model[].rules.presence[].condition[].field    | Dato al que aplicar el operador                                        | String                |
| model[].rules.presence[].condition[].operator | Operador que indica la función de condición                            | String                |
| model[].rules.presence[].condition[].param    | Parametro de la condición                                              | Object                |
| model[].rules.format                      | Validaciones de formato (pattern, minLength, etc.)                     | Array<Object>                 |
| model[].rules.format[].type               | Tipo de formato (pattern, minLength, etc.)                             | String (enum)                 |
| model[].rules.format[].param              | Parámetro para la validación de formato                                | Variable                      |
| model[].rules.format[].condition        | Condiciones para la validación de formato                              | Array<Condition>                 |
| model[].rules.format[].condition[].field    | Dato al que aplicar el operador                                        | String                |
| model[].rules.format[].condition[].operator | Operador que indica la función de condición                            | String                |
| model[].rules.format[].condition[].param    | Parametro de la condición                                              | Object                |
| model[].rules.reference                   | Validación de referencia a catálogo interno (array de objetos)         | Array<Object>                 |
| model[].rules.reference[].condition      | Condiciones para la validación de referencia                           | Array<Condition>                 |
| model[].rules.reference[].condition[].field    | Dato al que aplicar el operador                                        | String                |
| model[].rules.reference[].condition[].operator | Operador que indica la función de condición                            | String                |
| model[].rules.reference[].condition[].param    | Parametro de la condición                                              | Object                |
| model[].rules.reference[].type            | Tipo de referencia (master, reference, security)                       | String (enum)                 |
| model[].rules.reference[].table           | Tabla de referencia                                                    | String                        |
| model[].rules.reference[].relation        | Relación de campos con la tabla de referencia                          | Array<Object>                 |
| model[].rules.reference[].relation[].field| Campo local relacionado                                                | String                        |
| model[].rules.reference[].relation[].column| Columna en la tabla de referencia                                      | String                        |
| model[].rules.model                       | Submodelo (lista de objetos model), solo permitido si type = list      | Array<Object>                 |
| model[].rules.model[].name                  | Nombre del campo                                                       | String                        |
| model[].rules.model[].type                  | Tipo de dato (text, number, boolean, data, list)                       | String (enum)                 |
| model[].rules.model[].description           | Descripción del campo                                                  | String                        |
| model[].rules.model[].preprocessing         | Transformaciones pre validación aplicables al campo                    | Array<Object>                 |
| model[].rules.model[].preprocessing[].type      | Tipo de acción (fill, translate, transform)                            | String (enum)                 |
| model[].rules.model[].preprocessing[].condition | Condiciones para aplicar la acción                                     | Array<Condition>                 |
| model[].rules.model[].preprocessing[].condition[].field    | Dato al que aplicar el operador                                        | String                |
| model[].rules.model[].preprocessing[].condition[].operator | Operador que indica la función de condición                            | String                |
| model[].rules.model[].preprocessing[].condition[].param    | Parametro de la condición                                              | Object                |
| model[].rules.model[].preprocessing[].params                 | Parámetros para la función de cálculo                                  | Object                        |
| model[].rules.model[].preprocessing[].params.character     | Carácter de relleno (solo fill)                                        | String                        |
| model[].rules.model[].preprocessing[].params.size          | Tamaño de relleno (solo fill)                                          | Number                        |
| model[].rules.model[].preprocessing[].params.direction     | Dirección de relleno (solo fill)                                       | String (l/r)                  |
| model[].rules.model[].preprocessing[].params.table         | Tabla de traducción (solo translate)                                   | String                        |
| model[].rules.model[].preprocessing[].params.type          | Tipo de transformación (solo transform)                                | String (data/number)          |
| model[].rules.model[].preprocessing[].params.mask          | Máscara de transformación (solo transform)                             | String                        |
| model[].rules.model[].rules                            | Validaciones aplicables al campo                                       | Object                        |
| model[].rules.model[].rules.presence                     | Validaciones de presencia (required/forbidden)                         | Array<Object>                 |
| model[].rules.model[].rules.presence[].type                | Tipo de presencia (required, forbidden)                                | String (enum)                 | 
| model[].rules.model[].rules.presence[].condition          | Condiciones para la validación de presencia                            | Array<Condition>                 |
| model[].rules.model[].rules.presence[].condition[].field    | Dato al que aplicar el operador                                        | String                |
| model[].rules.model[].rules.presence[].condition[].operator | Operador que indica la función de condición                            | String                |
| model[].rules.model[].rules.presence[].condition[].param    | Parametro de la condición                                              | Object                |
| model[].rules.model[].rules.format                       | Validaciones de formato (pattern, minLength, etc.)                     | Array<Object>                 |
| model[].rules.model[].rules.format[].type                  | Tipo de formato (pattern, minLength, etc.)                             | String (enum)                 |
| model[].rules.model[].rules.format[].param                 | Parámetro para la validación de formato                                | Variable                      |
| model[].rules.model[].rules.format[].condition            | Condiciones para la validación de formato                              | Array<Condition>                 |
| model[].rules.model[].rules.format[].condition[].field    | Dato al que aplicar el operador                                        | String                |
| model[].rules.model[].rules.format[].condition[].operator | Operador que indica la función de condición                            | String                |
| model[].rules.model[].rules.format[].condition[].param    | Parametro de la condición                                              | Object                |
| model[].rules.model[].rules.reference                    | Validación de referencia a catálogo interno (array de objetos)         | Array<Object>                 |
| model[].rules.model[].rules.reference[].condition        | Condiciones para la validación de referencia                           | Array<Condition>                 |
| model[].rules.model[].rules.reference[].condition[].field    | Dato al que aplicar el operador                                        | String                |
| model[].rules.model[].rules.reference[].condition[].operator | Operador que indica la función de condición                            | String                |
| model[].rules.model[].rules.reference[].condition[].param    | Parametro de la condición                                              | Object                |
| model[].rules.model[].rules.reference[].type             | Tipo de referencia (master, reference, security)                       | String (enum)                 |
| model[].rules.model[].rules.reference[].table            | Tabla de referencia                                                    | String                        |
| model[].rules.model[].rules.reference[].relation         | Relación de campos con la tabla de referencia                          | Array<Object>                 |
| model[].rules.model[].rules.reference[].relation[].field | Campo local relacionado                                                | String                        |
| model[].rules.model[].rules.reference[].relation[].column| Columna en la tabla de referencia                                      | String                        |
| values                                    | Array de objetos que definen cálculos o valores adicionales            | Array<Object>                 |
| values[].name                             | Nombre del dato calculado                                              | String                        |
| values[].type                             | Tipo de dato calculado (text, number, boolean, data, list)             | String (enum)                 |
| values[].description                      | Descripción del dato calculado                                         | String                        |
| values[].actions                          | Acciones para calcular el valor                                        | Array<Object>                 |
| values[].actions[].type                   | Tipo de acción (value, calculation, copyData, renameData, list)        | String (enum)                 |
| values[].actions[].condition              | Condiciones para aplicar la acción                                     | Array<Condition>                 |
| values[].actions[].condition[].field    | Dato al que aplicar el operador                                        | String                |
| values[].actions[].condition[].operator | Operador que indica la función de condición                            | String                |
| values[].actions[].condition[].param    | Parametro de la condición                                              | Object                |
| values[].actions[].value                  | Valor a asignar o campo origen                                         | String/Number/Boolean/Date    |
| values[].actions[].valueElse              | Valor alternativo si no se cumple la condición                         | String/Number/Boolean/Date    |
| values[].actions[].params                 | Parámetros para la función de cálculo                                  | Array<Map<String,Object>>     |
| values[].actions[].values                 | Submodelo (lista de objetos value), solo permitido si type = list      | Array<Object>                 |
| values[].actions[].values[].name            | Nombre del dato calculado                                              | String                        |
| values[].actions[].values[].type            | Tipo de dato calculado (text, number, boolean, data)                     | String (enum)                 |
| values[].actions[].values[].condition    | Condiciones para aplicar el valor                                      | Array<Condition>                 |
| values[].actions[].values[].condition[].field    | Dato al que aplicar el operador                                        | String                |
| values[].actions[].values[].condition[].operator | Operador que indica la función de condición                            | String                |
| values[].actions[].values[].condition[].param    | Parametro de la condición                                              | Object                |
| values[].actions[].values[].value        | Valor a asignar o campo origen                                         | String/Number/Boolean/Date    |
| values[].actions[].values[].valueElse  | Valor alternativo si no se cumple la condición                         | String/Number/Boolean/Date    |

---

# 3. Definición de datos del fichero, sección `model`

En esta sección del esquema se definen los campos que debe tener el fichero de carga, junto con las reglas de validación y transformaciones que se deben aplicar a cada uno.

## 3.1. Tabla de atributos de `model`

| Atributo         | Descripción                                                  | Tipo de dato esperado |
|------------------|--------------------------------------------------------------|-----------------------|
| name             | Nombre del campo                                             | String                |
| type             | Tipo de dato (text, number, boolean, data, list)             | String (enum)         |
| description      | Descripción del campo                                        | String                |
| preprocessing    | Transformaciones previas a la validación                     | Array<Object>         |
| preprocessing[].type                 | Tipo de acción de preprocesamiento (fill, translate, transform) | String (enum)         |
| preprocessing[].condition            | Condiciones para aplicar la acción                           | Array<Condition>      |
|preprocessing[].condition[].field    | Dato al que aplicar el operador                              | String                |
| preprocessing[].condition[].operator | Operador que indica la función de condición                  | String                |
| preprocessing[].condition[].param    | Parametro de la condición                                    | Object                |
| preprocessing[].params               | Parámetros específicos según el tipo de acción               | Object                |
| preprocessing[].params.character     | Carácter de relleno (solo para fill)                         | String                |
| preprocessing[].params.size          | Tamaño de relleno (solo para fill)                           | Number                |
| preprocessing[].params.direction     | Dirección de relleno (solo para fill)                        | String (l/r)          |
| preprocessing[].params.table         | Tabla de traducción (solo para translate)                    | String                |
| preprocessing[].params.type          | Tipo de transformación (solo para transform)                 | String (data/number)  |
| preprocessing[].params.mask          | Máscara de transformación (solo para transform)              | String                |
| rules                                | Validaciones aplicables al campo                             | Object                |
| rules.presence                       | Validaciones de presencia (required/forbidden)               | Array<Object>         |
| rules.presence[].type                | Tipo de presencia (required, forbidden)                      | String (enum)         |
| rules.presence[].condition          | Condiciones para la validación de presencia                  | Array<Condition>      |
| rules.presence[].condition[].field    | Dato al que aplicar el operador                              | String                |
| rules.presence[].condition[].operator | Operador que indica la función de condición                  | String                |
| rules.presence[].condition[].param    | Parametro de la condición                                    | Object                |
| rules.format                         | Validaciones de formato (pattern, minLength, etc.)           | Array<Object>         |
| rules.format[].type                  | Tipo de formato (pattern, minLength, etc.)                   | String (enum)         |
| rules.format[].param                 | Parámetro para la validación de formato                      | Variable              |
| rules.format[].condition            | Condiciones para la validación de formato                    | Array<Condition>      |
| rules.reference                      | Validación de referencia a catálogo interno (array de objetos) | Array<Object>         |
| rules.reference[].condition          | Condiciones para la validación de referencia                 | Array<Condition>      |
| rules.reference[].condition[].field    | Dato al que aplicar el operador                              | String                |
| rules.reference[].condition[].operator | Operador que indica la función de condición                  | String                |
| rules.reference[].condition[].param    | Parametro de la condición                                    | Object                |
| rules.reference[].type                 | Tipo de referencia (master, reference, security)             | String (enum)         |
| rules.reference[].table                | Tabla de referencia                                          | String                |
| rules.reference[].relation             | Relación de campos con la tabla de referencia                | Array<Object>         |
| rules.reference[].relation[].field     | Campo local relacionado                                      | String                |
| rules.reference[].relation[].column    | Columna en la tabla de referencia                            | String                |
| rules.model                          | Submodelo, solo si type = list                               | Array<Model>          |
| rules.model[].name                   | Nombre del campo del submodelo                               | String                |
| rules.model[].type                   | Tipo de dato del submodelo (text, number, boolean, dat)      | String (enum)         |
| rules.model[].description            || Descripción del campo del submodelo                           | String                |
| rules.model[].preprocessing            | Transformaciones previas a la validación del submodelo       | Array<Object>         |
| rules.model[].preprocessing[].type                 | Tipo de acción de preprocesamiento (fill, translate, transform) | String (enum)         |
| rules.model[].preprocessing[].condition            | Condiciones para aplicar la acción                           | Array<Condition>      |
|rules.model[].preprocessing[].condition[].field    | Dato al que aplicar el operador                              | String                |
| rules.model[].preprocessing[].condition[].operator | Operador que indica la función de condición                  | String                |
| rules.model[].preprocessing[].condition[].param    | Parametro de la condición                                    | Object                |
| rules.model[].preprocessing[].params               | Parámetros específicos según el tipo de acción               | Object                |
| rules.model[].preprocessing[].params.character     | Carácter de relleno (solo para fill)                         | String                |
| rules.model[].preprocessing[].params.size          | Tamaño de relleno (solo para fill)                           | Number                |
| rules.model[].preprocessing[].params.direction     | Dirección de relleno (solo para fill)                        | String (l/r)          |   
  |rules.model[].preprocessing[].params.table         | Tabla de traducción (solo para translate)                    | String                |
| rules.model[].preprocessing[].params.type          | Tipo de transformación (solo para transform)                 | String (data/number)  |
| rules.model[].preprocessing[].params.mask          | Máscara de transformación (solo para transform)              | String                |
| rules.model[].rules.presence                       | Validaciones de presencia (required/forbidden)               | Array<Object>         |
| rules.model[].rules.presence[].type                | Tipo de presencia (required, forbidden)                      | String (enum)         |
| rules.model[].rules.presence[].condition          |  | Condiciones para la validación de presencia                  | Array<Condition>      |
| rules.model[].rules.presence[].condition[].field    | Dato al que aplicar el operador                              | String                |
| rules.model[].rules.presence[].condition[].operator | Operador que indica la función de condición                  | String                |
| rules.model[].rules.presence[].condition[].param    | Parametro de la condición                                    | Object                |
| rules.model[].rules.format                         | Validaciones de formato (pattern, minLength, etc.)           | Array<Object>         |
| rules.model[].rules.format[].type                  | Tipo de formato (pattern, minLength, etc.)                   | String (enum)         |
| rules.model[].rules.format[].param                 | Parámetro para la validación de formato                      | Variable              |
| rules.model[].rules.format[].condition            | Condiciones para la validación de formato                    | Array<Condition>      |
| rules.model[].rules.format[].condition[].field    | Dato al que aplicar el operador                              | String                |
| rules.model[].rules.format[].condition[].operator | Operador que indica la función de condición                  | String                |
| rules.model[].rules.format[].condition[].param    | Parametro de la condición                                    | Object                |
| rules.model[].rules.reference                      | Validación de referencia a catálogo interno (array de objetos) | Array<Object>         |
| rules.model[].rules.reference[].condition          | Condiciones para la validación de referencia                 | Array<Condition>      |
| rules.model[].rules.reference[].condition[].field    | Dato al que aplicar el operador                              | String                |
| rules.model[].rules.reference[].condition[].operator | Operador que indica la función de condición                  | String                |
| rules.model[].rules.reference[].condition[].param    | Parametro de la condición                                    | Object                |
| rules.model[].rules.reference[].type                 | Tipo de referencia (master, reference, security)             | String (enum)         |
| rules.model[].rules.reference[].table                | Tabla de referencia                                          | String                |
| rules.model[].rules.reference[].relation             | Relación de campos con la tabla de referencia                | Array<Object>         |
| rules.model[].rules.reference[].relation[].field     | Campo local relacionado                                      | String                |
| rules.model[].rules.reference[].relation[].column    | Columna en la tabla de referencia                            | String                |


## 3.2. Atributos básicos (`name`, `type`, `description`)

Atribútos mínimos necesarios para definir un dato a recibir en el fichero de carga

- **name**: Identificador único del campo. _Tipo:_ String.
- **type**: Tipo de dato esperado. _Valores posibles:_ `text`, `number`, `boolean`, `data`, `list`. _Tipo:_ String (enum).
- **description**: Descripción del campo. _Tipo:_ String.

### Ejemplo 1: Atributos básicos (`name`, `type`, `description`)
```json
{
  "name": "codigoPostal",
  "type": "text",
  "description": "Codigo postal del domicilio"
}
```
### 3.2.1. Nombre (`name`)

El nombre con el que se recibe el dato y se almacena en el expediente. Debe ser único dentro del modelo.

Los nombres de dato que comiencen por  `#system#` se reservan para informár datos técnicos necesarios para la correcta gestión de los expedientes y no se propagan en los datos de negocio del expediente.

#### 3.2.1.1 Nombres de dato especiales - (`#system#` y `#clau#`)

Existen una serie de nombres de dato reservados o especiales que tienen un significado concreto en el sistema:

- Los nombres `codExpedient` y `codUnicExpedient` son nombres reservados a los datos de código de expediente y código único de expediente en sistema externo respectivamente y se utilizan para identificar los expedientes a cargar o modificar.
- Los nombres que comienzan por `#system#` son datos técnicos del sistema y no se propagan en los datos de negocio del expediente.
- El nombre que termine en `#clau#` indica que el dato es la clave única de una tabla de referencia, en este caso es obligatorio que el dato tenga configurada una regla de validación de tipo `reference` a la tabla correspondiente. Normalmente se utilizan en datos de tipo lista

Este es el listado de nombres de dato técnicos. Estos nombres son:

| Nombre del dato    | Descripción                                                                                                                                                          |
|--------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `#system#transactionId` | Id único de transacción, identifica unívocamente cada registro del fichero de carga.                                                                                 |
| `#system#scopes`   | Ámbitos para asignar al expediente.                                                                                                                                  |
| `#system#manager`  | Usuario tramitador asignado al expediente                                                                                                                            |
| `#system#initialProcessingMode` | Solo aplica al alta de expedientes. Modo de procesamiento predeterminado del expediente (`manual` o `auto`). El modo de procesamiento real depende de la subfamilia. |

#### 3.2.1.2 Verificaciones sobre datos `#system#`:

- Los datos con nombre `#system#scopes` se verificará que el valor informado corresponde con el codigo de alguno de los ámbitos de la familia y subfamilia del proceso de cargas. Estas validaciones son equivalentes a las aplicadas para elementos `rules.reference.type = security` y `rules.reference.table = scopes` definidas en la [sección 3.4.3 Valor perteneciente a tabla interna (`reference`)](#343-valor-perteneciente-a-tabla-interna-reference).
- Los datos con nombre `#system#manager`se verificará que el valor informado corresponde con el identificador de alguno de los operadores con permisos sobre la familia y subfamilia del proceso de carga. Estas validaciones son equivalentes a las aplicadas para elementos `rules.reference.type = security` y `rules.reference.table = manager` definidas en la [sección 3.4.3 Valor perteneciente a tabla interna (`reference`)](#343-valor-perteneciente-a-tabla-interna-reference).
- Los datos con nombre `#system#initialProcessingMode` se verificará que el valor informado es `manual` o `auto`.'
- Los datos con nombre `#system#transactionId` se verificará que el valor informado no ha sido utilizado con exito para en un fichero de carga procesado anteriormente  


##### Ejemplo 2: Configuración de dato especial en lista `#clau#`
```json
{
  "name": "listInfraccions",
  "type": "list",
  "description": "infractiones associades",
  "rules": {
    "presence": [
      {
        "type": "required"
      }
    ],
    "model": [
      {
        "name": "#clau#",
        "type": "text",
        "description": "Clave del ámbito de interés",
        "rules": {
          "presence": [
            {
              "type": "required"
            }
          ],
          "reference": [
            {
              "type": "master",
              "table": "barems_v2"
            }
          ]
        }
      }
    ]
  }
}
```



##### Ejemplo 3: Configuración dato técnico`#system#transactionId`
```json
{
  "name": "#system#transactionId",
  "type": "text",
  "description": "Id único de transacción"
}
```
##### Ejemplo 4: Configuración dato técnico`#system#scopes`
```json
{
  "name": "#system#scopes",
  "type": "text",
  "description": "Ámbitos para asignar al expediente",
  "rules": {
    "presence": [ { "type": "required" } ],
    "reference": [
      {
        "type": "security",
        "table": "scopes"
      }
    ]
  }
}
```
##### Ejemplo 5: Configuración dato técnico`#system#manager`
```json
{
  "name": "#system#manager",
  "type": "text",
  "description": "Usuario tramitador asignado al expediente",
  "rules": {
    "presence": [ { "type": "required" } ],
    "reference": [
      {
        "type": "security",
        "table": "managers"
        }
    ]
    }
}
```
##### Ejemplo 6: Configuración dato técnico`#system#initialProcessingMode`
```json
{
  "name": "#system#initialProcessingMode",
  "type": "text",
  "description": "Modo de procesamiento predeterminado del expediente",
  "rules": {
    "presence": [ { "type": "required" } ],
    "format": [ { "type": "pattern", "param": "^(manual|auto)$" } ]
  }
}
```

### 3.2.2. Descripción (`description`)

Descripción del dato que se recibe en el fichero. Se utiliza para generar la descripción de la columna de la plantilla de carga xlsx
No es obligatorio, pero es recomendable para facilitar la comprensión del esquema.

### 3.2.3. Tipo de dato (`type`)

Los siguientes valores define el tipo de dato que se recibe/consolida en el modelo:

- `text`: el dato se consolida en el modelo como una cadena de texto.
- `number`: el dato se consolida en el modelo como número (enteros o decimales).
- `boolean`: el dato se consolida en el modelo como booleano (true/false).
- `data`: el dato se consolida en el modelo como una fecha en formato timestamp UNIX.

El tipo `list` permite definir una lista de elementos, cada uno con sus propios atributos y reglas de validación. En este caso, es obligatorio definir el submodelo de los elementos de la lista en el atributo `rules.model`.

#### 3.2.3.1. Valores esperados según tipo


   ##### **text**

   - Cualquier cadena de texto.

   ##### **number**

   - Objetos número (enteros o decimales) o cadenas de texto que cumplan el patron númerico
    
   **Formato numérico estándar**:
   - El valor no lleva entrecomillado.
   - El separador de decimales es el punto \(`.`\).

   ##### Ejemplo 7: Valores numéricos soportados (número)
   ```json
   {
     "preu": 19.99,
     "temperatura": -3.5,
     "total": 0.25
   }
   ```

   **Formato string**:
   - El valor va entre comillas.
   - El separador decimal es la coma \(`,`\).
   - El separador de miles es el punto \(`.`\) y es opcional.
   - El signo positivo no se indica.
   - El signo negativo es el guion \(`-`\), colocado a la izquierda y sin espacios.

     ##### Ejemplo 8: Valores numéricos soportados (string)
      ```json
      {
        "preu": "19,99",
        "temperatura": "-3,5",
        "total": "0,25"
      }
      ```
   #### **boolean**

   - Objetos boolean o cadenas de texto `true` o `false`.

     ##### Ejemplo 9: Valores boolean soportados
     ```json
      {
        "activo": true,
        "verificado": false,
        "suscrito": "true",
        "premium": "false"
     }
     ```
  #### **data** 

   - Objetos fecha, Objetos número con el timestamp UNIX u Cadenas de texto en formato (`DD/MM/YYYY`)

     ##### Ejemplo 10: Valores fecha soportados
     ```json
        {
          "fechaNacimiento": "25/12/1980",
          "fechaRegistro": 1672531199,
          "fechaEvento": "1672531199000",
          "fechaActualizacion": "01/01/2024"
        }
     ```

## 3.3. Preprocesamiento (`preprocessing`)

Permite aplicar modificaciones sobre un dato antes de la validación. Se trata de "adecuar" el valor recibido antes de aplicar las reglas de validación y carga.

*No es aplicable a datos de tipo `list`*.

**Atributos**

- **type**: Tipo de acción (`fill`, `translate`, `transform`).
  - **fill**: Rellena con un carácter `character` hasta que el dato cumple con la longitud determinada `size`, a la izquierda o a la derecha `direction`.
  - **translate**: Traduce el valor según una tabla de traducción de la aplicación `table` (por ejemplo, códigos de municipios).
  - **transform**: Convierte de texto al tipo de dato indicado `type` el dato aplicando la máscara `mask`.
- **condition**: Condiciones para aplicar la acción. _Tipo:_ Array<Condition>.
- **params**: Parámetros específicos según el tipo:
  - Para `fill`: `{ character: String, size: Number, direction: String (l/r) }`
  - Para `translate`: `{ table: String }`
  - Para `transform`: `{ type: String (data/number), mask: String }`

### 3.3.1. Acción rellenar (`fill`)

Rellena con un carácter `character` hasta que el dato cumple con la longitud determinada `size`, a la izquierda o a la derecha `direction`.

**Atributos**

- **character**: (String) Carácter de relleno.
- **size**: (Integer) Tamaño total del campo tras el relleno.
- **direction**: (enum) Dirección del relleno (`l` para izquierda, `r` para derecha).


##### Ejemplo 11: Preprocessing fill
```json
{
  "name": "codigoPostal",
  "type": "text",
  "description": "Código postal",
  "preprocessing": [
    {
      "type": "fill",
      "params": {
        "character": "0",
        "size": 5,
        "direction": "l"
      }
    }
  ]
}
```
### 3.3.2. Acción traducir (`translate`)

Traduce el valor según una tabla de traducción de la aplicación `table` (por ejemplo, códigos de municipios). Las tablas de traducción son tablas cargadas únicamente con esta finalidad.

**Atributos**

Tiene los siguientes parametros:
- **table**: (String) Tabla de traducción en la aplicación.

##### Ejemplo 12: Preprocessing translate
```json
{
  "name": "municipio",
  "type": "text",
  "description": "Código de municipio",
  "preprocessing": [
    {
      "type": "translate",
      "params": {
        "table": "codMunicipisInterior"
      }
    }
  ]
}
```
### 3.3.3. Acción transformar (`transform`)

Convierte un dato de tipo texto al tipo de dato indicado `type` el dato aplicando la máscara `mask`.

Tiene los siguientes parametros:
- **type**: (enum) Tipo de dato al que transformar (`data`, `number`).
- **mask**: (String) Máscara de transformación.

##### Ejemplo 13: Preprocessing transform
```json
{
  "name": "fechaNacimiento",
  "type": "data",
  "description": "Fecha de nacimiento",
  "preprocessing": [
    {
      "type": "transform",
      "params": {
        "type": "data",
        "mask": "yyyy/MM/dd"
      }
    }
  ]
}
```

---

## 3.4. Reglas de validación (`rules`)

Define las reglas de validación que aplican al campo, más allá del tipo de dato. Cada regla puede tener condiciones para su aplicación, de tal manera que la regla solo aplica si se cumplen las condiciones.

**Atributos**

- **presence**: Reglas de presencias/obligatoriedad (`required`, `forbidden`)
- **format**: Reglas de formato del dato (`pattern`, `minLength`, etc.)
- **reference**: Existencia del dato como clave en un catálogo de datos de la aplicación (`master`, `reference`, `security`), también propaga los atributos complementarios de la tabla de referencia al model del expediente.

##### Ejemplo 14: Rules completo
```json
{
  "name": "codigoPostal",
  "type": "text",
  "description": "Código postal",
  "rules": {
    "presence": [ { "type": "required" } ],
    "format": [ { "type": "pattern", "param": "^[0-9]{5}$" } ],
    "reference": [
      {
        "type": "master",
        "table": "codigos_postales",
        "relation": [
          { "field": "codigoPostal", "column": "codigo" }
        ]
      }
    ]
  }
}
```

### 3.4.1. Validación de presencia (`presence`)

Sirve para establecer si es obligatorio o está prohibido informar el dato. La prohibición puede ser útil en casos en los que sean incompatibles entre sí uno o varios datos.

**Atributos**

- **type**: tipo de validación (`required`, `forbidden`)
- **condition**: condiciones para aplicar la validación

| Tipo de validación | Descripción                      |
|-------------------|----------------------------------|
| required          | El campo debe estar informado     |
| forbidden         | El campo no debe estar informado  |

##### Ejemplo 15: Presencia required
```json
{
  "name": "telefono",
  "type": "text",
  "description": "Teléfono de contacto",
  "rules": {
    "presence" : [
      { "type" : "required" }
    ]
  }
}
```

##### Ejemplo 16: Presencia required con condición
```json
{
  "name": "razonSocial",
  "type": "text",
  "description": "Razón social",
  "rules": {
    "presence": [
      {
        "type": "required",
        "condition": [
          {
            "field": "tipoPersona",
            "operator": "equals",
            "value": "2"
          }
        ]
      }
    ]
  }
}
```

---

### 3.4.2 Cumplimiento de formato (`format`)

Sirven para asegurar que el dato recibido tiene el formato correcto. Aplica la función de validación/comparación indicada in `type` al dato recibido. Si la función necesita parámetros se indican en con el atributo `param`.

*No es aplicable a datos de tipo `list`*.


- **type**: tipo de validación (`pattern`, `minLength`, `maxLength`, `idEspaidoc`, `document`, etc.)
- **param**: parámetro específico según el tipo de validación, no todos los tipos lo requieren
- **condition**: condiciones para aplicar la validación


Las funciones de validación aplicables están indicados en el [punto 5.3 Tabla de operadores permitidos en `condition` y `format`](#53-tabla-de-operadores-permitidos-en-condition-y-format).


##### Ejemplo 17: Formato pattern
```json
{
  "name": "telefono",
  "type": "text",
  "description": "Teléfono de contacto",
  "rules": {
    "format": [
      {
        "type": "pattern",
        "param": "^[0-9]{9}$"
      }
    ]
  }
}
```

##### Ejemplo 18: Formato pattern con condición
```json
{
  "name": "telefono",
  "type": "text",
  "description": "Teléfono de contacto",
  "rules": {
    "presence": [
      {
        "type": "required",
        "condition": [
          { "field": "email", "operator": "isNull" }
        ]
      }
    ],
    "format": [
      {
        "type": "pattern",
        "param": "^[0-9]{9}$",
        "condition": [
          { "field": "country", "operator": "equals", "value": "ES" }
        ]
      }
    ]
  }
}
```

---

### 3.4.3 Valor perteneciente a tabla interna (`reference`)

Su función principal es para comprobar que el valor informado es igual a la clave primaria de uno de los registros de una tabla de datos internos (por ejemplo, códigos postales válidos).
También propaga los datos del registro de la tabla interna asociados a la clave a primaria al expediente.

*No es aplicable a datos de tipo `list`*.


**Atributos**

- **type**: tipo de referencia (`master`, `reference`, `security`)
- **table**: tabla de referencia en la aplicación, nombre de la tabla interna con la que validar
- **condition**: condiciones para aplicar la validación
- **relation**: (opcional) relación entre el campo del fichero y la columna de la tabla de referencia, solo para tablas `reference`
  - **field**: dato del fichero de entrada que se valida
  - **column**: columna de la tabla de referencia con la que se compara el valor de `field`


- Para los tipos `master` y `reference`, se comprueba que el valor informado en el dato corresponde con el valor de la columna `key` de la tabla indicada en `table`.
  - Las tablas `reference` incluyen principalmente un código y una descripción.
  - Las tablas `master` incluyen además otros atributos adicionales que se propagan al model del expediente.
  - Cuando se aplica esta configuración es posible utilizar el nombre de dato '#clau#' para indicar que el dato es la clave primaria de la tabla de referencia. Ver detalle en [3.2.1.1 Nombres de dato especiales -  (`#system#` y `#clau#`)](#3211-nombres-de-dato-especiales---system-y-clau). 
- Para el tipo `security`, solo se permiten los valores de table `scopes` y `managers`.
  - Para `scopes`, se comprueba que el valor informado corresponde con uno de los ámbitos disponibles para la subfamilia del expediente.
  - Para `managers`, se comprueba que el valor informado corresponde con el identificador de uno de los usuarios tramitador de la subfamilia del expediente.
  - Para los datos con `name` = `#system#scopes` o `#system#manager`, se aplica por defecto la validación de seguridad, aunque no este configurada.



##### Ejemplo 19: Reference a tabla reference codPaises
```json
{
  "name": "pais",
  "type": "text",
  "description": "Código de país",
  "rules": {
    "reference": [
      {
        "type": "reference",
        "table": "codPaises"
      }
    ]
  }
}
```

##### Ejemplo 20: Reference a tabla master barems_v2

```json
{
  "name": "codInfraccio",
  "type": "text",
  "description": "Código de infracción",
  "rules": {
    "reference": [
      {
        "type": "master",
        "table": "barems_v2"
      }
    ]
  }
}
```

##### Ejemplo 21: Reference a tabla security scopes
```json
{
  "name": "#system#scope",
  "type": "text",
  "description": "Ámbito del expediente",
  "rules": {
    "reference": [
      {
        "type": "security",
        "table": "scopes"
      }
    ]
  }
}
```

##### Ejemplo 22: Reference a tabla security managers
```json
{
  "name": "#system#manager",
  "type": "text",
  "description": "Usuario tramitador del expediente",
  "rules": {
    "reference": [
      {
        "type": "security",
        "table": "managers"
        }
    ]
    }
}
```

#### 3.4.3.1. Propagación de atributos adicionales (`master` y `reference`)

Cuando se utiliza una tabla de tipo `master` o `reference`, además de validar que el valor informado existe en la tabla, se propagan los atributos adicionales del registro de la tabla al model del expediente.
Por ejemplo:
- Sí se utiliza la tabla 'codPaises' de tipo `refrefence` para validar el campo 'pais', al expediente se probaga también el dato paisLabel con la descripción del país.
- Si se utiliza la tabla 'barems_v2' de tipo `master` para validar el campo 'codInfraccio', al expediente se propagan los datos adicionales de la infracción, como la descripción de la conducta, gravedad, importes de sanción, tipo de sanción, submateria, criterios de reincidencia, daños y perjuicios, plazos de prescripción etc.... Esto permite que el expediente disponga de toda la información asociada a la infracción validada.


##### Ejemplo 23: Propagación de atributos reference

```json
{
  "name": "pais",
  "type": "text",
  "description": "Código de país",
  "rules": {
    "reference": [
      {
        "type": "reference",
        "table": "codPaises"
      }
    ]
  }
}
```
- Dato informado en el fichero: `pais = "ES"`
- Datos generados en el model del expediente:
  - `pais = "ES"`
  - `paisLabel = "España"`

##### Ejemplo 24: Propagación de atributos master

```json
{
  "name": "codInfraccio",
  "type": "text",
  "description": "Código de infracción",
  "rules": {
    "reference": [
      {
        "type": "master",
        "table": "barems_v2"
      }
    ]
  }
}
```

- Dato informado en el fichero: `codInfraccio = "A123"`
- Datos generados en el model del expediente:
  - `codInfraccio = "A123"`
  - `infraccioDescripcio = "Descripción de la infracción A123"`,
  - `infraccioGravetat = "Leve"`,
  - `infraccioImportMin = 100`,
  - `infraccioImportMax = 500`,
  - `infraccioTipus = "Multa"`,
  - `infraccioSubmateria = "Tráfico"`,
  - `infraccioCriterisReincidencia = "..."`,
  - `infraccioDanysPerjudicis = "..."`,
  - `infraccioTerminiPrescripcio = "6 meses"`,
  - etc...



#### 3.4.3.2. Datos relacionados (`relation`)

Solo permitido para las tablas `reference` que esten relacionadas internamente.
Si se indica el atributo `relation`, además se comprueba que los valores de los campos indicados en `field` coinciden con los valores de las columnas indicadas en `column` en la tabla de referencia. Sirve para asegurar el alineamiento de datos relacionados. Por ejemplo, que el código postal informado corresponde con el municipio y provincia informados.

##### Ejemplo 25: Reference con relation
```json
{
  "name": "codPostal",
  "type": "text",
  "description": "Código postal",
  "rules": {
    "reference": [
      {
        "type": "master",
        "table": "codPostal",
        "relation": [
          { "field": "municipio", "column": "municipio" },
          { "field": "provincia", "column": "provincia" }
        ]
      }
    ]
  }
}
```

##### Ejemplo 26: Reference con relation y condition
```json
{
  "name": "codPostal",
  "type": "text",
  "description": "Código postal",
  "rules": {
    "reference": [
      {
        "type": "master",
        "table": "codPostal",
        "relation": [
          { "field": "municipio", "column": "municipio" },
          { "field": "provincia", "column": "provincia" }
        ],
        "condition": [
          { "field": "country", "operator": "equals", "value": "ES" }
        ]
      }
    ]
  }
}
```

---

### 3.4.4 Submodelo de atributos para listas (`model`)

Si el dato es de tipo `list`:
  - se debe definir el submodelo de los atributos de cada elemento de la lista en el atributo `model` que cuelga de `rules`,
  - opcionalmente se puede informar el atributo `presence` para establecer condiciones de obligatoriedad o prohibición de informar la lista
  - no se pueden informar reglas de formato (`format`) ni de referencia (`reference`) a nivel del campo de tipo `list`.

Cada objeto de `model` en este caso puede tener los mismos atributos que un objeto de `model` en el nivel superior de tipo básico `text`, `number`, `boolean` o `data`, incluyendo `preprocessing` y `rules`, pero no puede ser de tipo `list`, es decir **no se permiten listas anidadas**.

En nombre de cada dato del submodelo en el fichero de carga se genera concatenando el nombre del campo de tipo `list` con el identificador del elemento de la lista (número de 5 dígitos) con el nombre del dato del submodelo, separados por `$`.
Por ejemplo, si el campo de tipo `list` se llama `contactos` y el subcampo se llama `email`, en el fichero de carga el nombre del dato serán `contactos$00001$email`, `contactos$00002$email`, `contactos$00003$email`, etc...

##### Ejemplo 27: Submodelo de lista
```json
{
  "name": "contactos",
  "type": "list",
  "description": "Lista de contactos",
  "rules": {
    "model": [
      {
        "name": "nombre",
        "type": "text",
        "rules": {
          "presence": [ { "type": "required" } ]
        }
      },
      {
        "name": "email",
        "type": "text",
        "rules": {
          "format": [ { "type": "pattern", "param": "^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$" } ]
        }
      },
      {
        "name": "telefono",
        "type": "text",
        "rules": {
          "format": [ { "type": "pattern", "param": "^[0-9]{9}$" } ]
        }
      }
    ]
  }
}
```
#### 3.4.4.1. Reglas `rules` aplicables a datos `list`

El propio dato de tipo `list` puede tener los siguientes tipos de reglas:

- **model**: Array de objetos que definen los campos del elemento de la lista y sus validaciones. La estructura de cada objeto es idéntica a la del nivel superior.
- **presence**: (opcional) reglas de presencia para la lista (`required`, `forbidden`)

Por el contrario, NO puede tener los siguientes tipos de reglas:

- *format*: (no permitido) reglas de formato
- *reference*: (no permitido) reglas de referencia, si desea generarse una lista a partir de la clave primaria de una tabla de referencia, debe definirse el campo con la clave primaria en el submodelo.


#### 3.4.4.2. Condiciones `conditions` aplicables a `list`

Además de las validaciones generales, para el caso de un campo de tipo `list` se pueden aplicar validaciones utilizando el nº de registros informados de la lista o el id del registro que se esta tratando.

Para los atributos del submodelo, se pueden aplicar las mismas condiciones que para los campos de tipo básico.
Para facilitar las verificaciones entre datos del mismo elemento de la lista, es decir con el mismo identificador (número de 5 dígitos), consultar el punto [5.2. Palabras reservadas para utilizar en `condition` y `format`](#52-palabras-reservadas-para-utilizar-en-condition-y-format)


Por ejemplo podemos establecer un nº máximo o mínimo de elementos a informar en la lista utilizando las siguientes condiciones:

##### Ejemplo 28: Submodelo de lista con condiciones
```json
{
  "name": "contactos",
  "type": "list",
  "description": "Lista de contactos",
  "rules": {
    "presence": [
      {
        "type": "required",
        "condition": [
          { "field": "#count_items#", "operator": "minLength", "param": 2 }
        ]
      },
      {
        "type": "forbidden",
        "condition": [
          { "field": "#count_items#", "operator": "maxLength", "param": 10 }
        ]
      }
    ],
    "model": [
      {
        "name": "nombre",
        "type": "text",
        "rules": {
          "presence": [
            {
              "type": "required",
              "condition": [
                { "field": "#item_id#", "operator": "equals", "value": "00001" }
              ]
            }
          ]
        }
      },
      {
        "name": "email",
        "type": "text",
        "rules": {
          "format": [ { "type": "pattern", "param": "^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$" } ]
        }
      },
      {
        "name": "telefono",
        "type": "text",
        "rules": {
          "format": [ { "type": "pattern", "param": "^[0-9]{9}$" } ]
        }
      }
    ]
  }
}
```

# 4. Definición de cálculo de datos, sección `values`

En esta sección del esquema se definen como calcular campos no incluidos en el fichero de carga y que se calculan a partir de los recibidos.

## 4.1. Tabla de atributos de `values`

| Atributo    | Descripción                                                     | Tipo de dato esperado |
|-------------|-----------------------------------------------------------------|-----------------------|
| name        | Nombre del campo                                                | String                |
| type        | Tipo de dato (text, number, boolean, data, list)                | String (enum)         |
| description | Descripción del campo                                           | String                |
| actions[]   | Lista de acciones para calcular el valor del campo              | Array<Object>         |
| actions[].type | Tipo de acción (value, calculation, copyData, renameData, list) | String (enum)         |
| actions[].condition | Condiciones para aplicar la acción                     | Array<Condition>      |
| actions[].value | Valor a asignar                                          | String/Number/Boolean/Date |
| actions[].valueElse | Valor alternativo si no se cumple la condición       | String/Number/Boolean/Date |
| actions[].params | Parámetros para la función de cálculo                    | | Array<Map<String,Object>> |
| actions[].values | Submodelo, solo si `type = list`                        | Array<Object>         |
| actions[].values[].name | Nombre del campo de la lista                         | String                |
| actions[].values[].type | Tipo de dato (text, number, boolean, data)               | String (enum)         |
| actions[].values[].description | Descripción del campo de la lista                | String                |
| actions[].values[].actions[] | Lista de acciones para calcular el valor del campo de la lista | Array<Object>         |
| actions[].values[].actions[].type | Tipo de acción (value, calculation, copyData, renameData) | String (enum)         |
| actions[].values[].actions[].condition | Condiciones para aplicar la acción            | Array<Condition>      |
| actions[].values[].actions[].value | Valor a asignar                             | String/Number/Boolean/Date |
| actions[].values[].actions[].valueElse | Valor alternativo si no se cumple la condición | String/Number/Boolean/Date |
| actions[].values[].actions[].params | Parámetros para la función de cálculo         | Array<Map<String,Object>> |


## 4.2. Atributos básicos (`name`, `type`, `description`)

Atribútos mínimos necesarios para definir un dato a recibir en el fichero de carga

- **name**: Identificador único del campo. _Tipo:_ String.
- **type**: Tipo de dato esperado. _Valores posibles:_ `text`, `number`, `boolean`, `data`, `list`. _Tipo:_ String (enum).
- **description**: Descripción del campo. _Tipo:_ String.


##### Ejemplo 29: Atributos básicos values (`name`, `type`, `description`)
```json
{
  "name": "codigoPostal",
  "type": "text",
  "description": "Codigo postal del domicilio"
}
```
### 4.2.1 Nombre (`name`)

El nombre con el que se genera el dato. Debe ser único dentro del modelo.

### 4.2.2 Descripción (`description`)

Descripción del dato que se genera en el fichero.
No es obligatorio, pero es recomendable para facilitar la comprensión del esquema.

### 4.2.3 Tipo de dato (`type`)

Los siguientes valores define el tipo de dato que se genera en el modelo:

- `text`: el dato se consolida en el modelo como una cadena de texto.
- `number`: el dato se consolida en el modelo como número (enteros o decimales).
- `boolean`: el dato se consolida en el modelo como booleano (true/false).
- `data`: el dato se consolida en el modelo como una fecha en formato timestamp UNIX.

El tipo `list` permite definir una lista de elementos, cada uno con sus propios atributos y acciones de generación. En este caso, es obligatorio definir el submodelo de los elementos de la lista en el atributo `actions.values`.'


## 4.3. Acciones (`actions`)

Lista de acciones que se deben realizar para calcular el valor del dato.

Cada acción puede tener:
- **type**: Tipo de acción (`value`, `calculation`, `copyData`, `renameData`, `list`)
- **condition**: Condiciones para aplicar la acción. _Tipo:_ Array<Condition>
- **value**: Valor a asignar. _Tipo:_ String/Number/Boolean/Date
- **valueElse**: Valor alternativo si no se cumple la condición. _Tipo:_ String/Number/Boolean/Date
- **params**: Parámetros para la función de cálculo. _Tipo:_ Array<Map<String,Object>>
- **values**: Submodelo, solo si `type = list`. _Tipo:_ Array<Object>

### 4.3.1. Tipos de acción (`type`)

Se implementan los siguientes tipos de acción:

- **value**: Asigna un valor fijo al dato. ( No aplica para datos de tipo `list`).
- **copyData**: Copia el valor de un dato del fichero al dato calculado.
- **renameData**: Copia el valor de un dato del fichero al dato calculado y elimina el dato original.
- **calculation**: Calcula el valor del dato aplicando una o varias funciones de cálculo. ( No aplica para datos de tipo `list`).
- **list**: Genera una lista de elementos, cada uno con sus propios atributos y acciones de generación.

En el caso de que se definan varias acciones, se ejecutan en el siguiente orden:
1. `value`
2. `calculation`
3. `list`
4. `copyData`
5. `renameData`

Los datos de tipo `list` deben tener acciones de tipo `list` y adicionalmente pueden tener acciones de tipo copyData y renameDate.

### 4.3.2. Acción asignar valor fijo  (`{ "action" : "value"  }`)

No aplicable para datos de tipo `list`.

Si se cumple la condición, se asigna un valor fijo al dato indicado en el atributo `value`.
Si NO se cumple la condición y se ha indicado el atributo `valueElse`, se asigna el valor del atributo `valueElse`.

Atributos de la acción:
- **value**: Valor a asignar. _Tipo:_ String/Number/Boolean/
- **valueElse** _Opcional_: Valor alternativo si no se cumple la condición. _Tipo:_ String/Number/Boolean/
- **condition** _Opcional_ : Condiciones para aplicar la acción. _Tipo:_ Array<Condition>


##### Ejemplo 30: Acción value con condición y valueElse
```json
{
  "name": "tipoPersona",
  "type": "text",
  "description": "Tipo de persona",
  "actions": [
    {
      "type": "value",
      "condition": [
        {
          "field": "tipoDocument",
          "operator": "equals",
          "value": 1
        }
      ],
      "value": "Persona Física",
      "valueElse": "Persona Jurídica"
    }
  ]
}
```
#### 4.3.2.1. Palabras reservadas para utilizar en `value` y `valueElse`

Se pueden utilizar una serie de palabras reservadas en el campo `value` y `valueElse` para asignar valores especiales, utilizando el prefijo #system#:
- **#system#loadFileName** -> Nombre del fichero de carga
- **#system#loadFileDate** -> Fecha de carga del fichero
- **#system#today** -> Fecha actual

##### Ejemplo 31: Acción value palabras reservadas
```json
{
  "name": "fechaCarga",
  "type": "data",
  "description": "Fecha de carga del fichero",
  "actions": [
    {
      "type": "value",
      "value": "#system#today"
    }
  ]
}
```
### 4.3.3. Acción "copiar" dato recibido  (`{ "action" : "copyData"  }`)

Crea un nuevo dato copiando el valor de un dato del fichero de carga.

Si se cumple la condición, se copia el valor de un dato del fichero al dato calculado, cuyo nombre de dato esta indicado en el atributo `value`.
Si NO se cumple la condición y se ha indicado el atributo `valueElse`,  se copia el valor de un dato del fichero al dato calculado, cuyo nombre de dato está indicado en el atributo  `valueElse`.

En el caso de aplicar a una dato de tipo `list`, se aplica a todos los elementos de la lista y sus atributos

Atributos de la acción:
- **value**: Nombre del dato del fichero a copiar. _Tipo:_ String
- **valueElse** _Opcional_: Nombre del dato del fichero a copiar si no se cumple la condición. _Tipo:_ String
- **condition** _Opcional_ : Condiciones para aplicar la acción. _Tipo:_ Array<Condition>

Cuando se aplica la acción a los datos de tipo `list`,  se evaluarán las condiciones `condition` para cada elemento de las listas origen (`value` y `valueElse`), esto permite utilizar `#item_id#` en para realizar copias parciales

##### Ejemplo 32: Acción copiar con condición y valueElse
```json
{
  "name": "titulo",
  "type": "text",
  "description": "Título generado",
  "actions": [
    {
      "type": "copyData",
      "condition": [
        { "field": "tipoPersona", "operator": "equals", "value": 1 }
      ],
      "value": "nombreCompleto",
      "valueElse": "razonSocial"
    }
  ]
}
```

##### Ejemplo 33: Acción copiar lista con condición
```json
{
  "name": "altresInteresats",
  "type": "list",
  "description": "Lista de otros interesados",
  "actions": [
    {
        "type": "copyData",
        "condition": [
            { "field": "#item_id#", "operator": "notEquals", "param": "00001" }
        ],
        "value": "infractors"
    }
  ]
}
```

### 4.3.4. Acción "renombrar" dato recibido  (`{ "action" : "renameData"  }`)

Tiene el mismo funcionamiento que la acción `copyData`, pero además elimina el dato original del fichero de carga.

Si se cumple la condición, se copia el valor de un dato del fichero al dato calculado, cuyo nombre de dato esta indicado en el atributo `value`, y se elimina el dato original del fichero.
Si NO se cumple la condición y se ha indicado el atributo `valueElse`,  se copia el valor de un dato del fichero al dato calculado, cuyo nombre de dato está indicado en el atributo `valueElse`, y se elimina el dato original del fichero.

En el caso de aplicar a una dato de tipo `list`, se aplica a todos los elementos de la lista y sus atributos

Atributos de la acción:
- **value**: Nombre del dato del fichero a copiar. _Tipo:_ String
- **valueElse** _Opcional_: Nombre del dato del fichero a copiar si no se cumple la condición. _Tipo:_ String
- **condition** _Opcional_ : Condiciones para aplicar la acción. _Tipo:_ Array<Condition>

Cuando se aplica la acción a los datos de tipo `list`,  se evaluarán las condiciones `condition` para cada elemento de las listas origen (`value` y `valueElse`), esto permite utilizar `#item_id#` en para realizar copias y borrados parciales

##### Ejemplo 34: Acción renombrar con condición y valueElse
```json
{
  "name": "numIdentificacion",
  "type": "text",
  "description": "Número de identificación",
  "actions": [
    {
      "type": "renameData",
      "condition": [
        { "field": "tipoPersona", "operator": "equals", "value": 1 }
      ],
      "value": "documento",
      "valueElse": "cif"
    }
  ]
}
```
##### Ejemplo 35: Acción renombrar lista con condición
```json
{
  "name": "altresInteresats",
  "type": "list",
  "description": "Lista de otros interesados",
  "actions": [
    {
        "type": "renameData",
        "condition": [
            { "field": "#item_id#", "operator": "notEquals", "param": "00001" }
        ],
        "value": "infractors"
    }
  ]
}
```

### 4.3.5. Acción cálculo de valor (`{ "action" : "calculation"  }`)

Crea un nuevo dato calculado aplicando una o varias funciones de cálculo.

No aplicable a datos de tipo `list`.

Si se cumple la condición, se calcula el valor del dato aplicando una o varias funciones de cálculo indicadas en el atributo `params`.

Atributos de la acción:
- **value**: Nombre de la función de cálculo a aplicar. _Tipo:_ String
- **params**: Parámetros para la función de cálculo. _Tipo:_ Map<String,Object>
- **condition** _Opcional_ : Condiciones para aplicar la acción. _Tipo:_ Array<Condition>

Por el momento solo se implementa la función de cálculo `concatenate` para concatenar varios campos de texto.

Los parámetros necesarios son:

- **fields**: Array de nombres de los campos a concatenar. _Tipo:_ Array<String>
- **separator** : Carácter o cadena de texto que se utiliza como separador entre los campos concatenados. _Tipo:_ String. _Opcional_ (por defecto es una cadena vacía).

##### Ejemplo 36: Acción cálculo concatenate
```json
{
  "name": "nombreCompleto",
  "type": "text",
  "description": "Nombre completo generado",
  "actions": [
    {
      "type": "calculation",
      "value": "concatenate",
      "params": {
        "fields": ["nombre", "apellido"],
        "separator": " "
      }
    }
  ]
}
```

### 4.3.6. Acción lista de valores (`{ "action" : "list"  }`)

Este tipo de acción permite definir calculos sobre elementos de una lista ya existente y cada uno con sus propios atributos y acciones de generación, debe usarse en combinación con el tipo de dato `list`.

Si la acción es de lista `list`:
- el tipo del dato `type` debe ser `list`.
- es obligatorio definir el submodelo de los atributos de cada elemento de la lista en el atributo `values` que cuelga de `actions`.
- de forma opcional  se puede informar el atributo `conditons` para establecer condiciones de obligatoriedad o prohibición de informar la lista
- no se pueden informar el resto de atributos de `actions` (`value`, `valueElse`, `params`).

Cada objeto de `values` en este caso puede tener los mismos atributos que un objeto de `value` en el nivel superior de tipo básico `text`, `number`, `boolean` o `data`, incluyendo `preprocessing` y `rules`, pero no puede ser de tipo `list`, es decir **no se permiten listas anidadas**.

En nombre de cada dato del submodelo en el fichero de carga se genera concatenando el nombre del campo de tipo `list` con el identificador del elemento de la lista (número de 5 dígitos) con el nombre del dato del submodelo, separados por `$`.
Por ejemplo, si el campo de tipo `list` se llama `contactos` y el subcampo se llama `email`, en el fichero de carga el nombre del dato serán `contactos$00001$email`, `contactos$00002$email`, `contactos$00003$email`, etc...

**Atributos de la acción:**
- **values**: Submodelo, solo si `type = list`. _Tipo:_ Array
- **condition** _Opcional_ : Condiciones para aplicar la acción. _Tipo:_ Array<Condition>

##### Ejemplo 37: Acción lista
```json
{
  "name": "telefonos",
  "type": "list",
  "description": "Lista de teléfonos generados",
  "actions": [
    {
      "type": "list",
      "values": [
        {
          "name": "telefonoCompleto",
          "type": "text",
          "description": "Teléfono completo generado",
          "actions": [
            {
              "type": "calculation",
              "value": "concatenate",
              "params": {
                "fields": ["prefijopais", "numTelefono"],
                "separator": " "
              }
            }
          ]
        }
      ]
    }
  ]
}
```

Las condiciones del submodelo para las acciones soportan las mismas palabras reservadas y prefijos definidos en [3.4.4.2 Condiciones `conditions` aplicables a `list`](#3442-condiciones-conditions-aplicables-a-list)

# 5. Condiciones (`condition`)

Las condiciones (`condition`) permiten definir reglas de negocio simples que deben cumplirse para aplicar la operación asociada a la condición.
Se pueden definir condiciones en varios puntos del esquema, en concreto en:
- Modelo (`model`):
  - Preprocesamiento (`preprocessing`)
  - Reglas de validación (`rules`)
    - Presencia (`presence`)
    - Formato (`format`)
    - Referencia (`reference`)
- Datos calculados (`values`)
  - Acciones (`actions`)

El comportamiento de las condiciones es el mismo en todos los casos:
- Deben cumplirse **todas** las condiciones definidas en el array para que la acción se aplique.
- Las acciones sin condiciones se aplican siempre.

## 5.1. Estructura de un objeto `condition`

- **field**: Dato recibido al que realizar la operación de comparación. Puede usar prefijos o palabras reservadas como `#item#` o `#count_items#`.
- **operator**: Tipo de operación de comparación para aplicar la acción.
- **value**: Valor con el que comparar.

##### Ejemplo 38: Condiciones
```json
{
  "name": "identificacioNIF",
  "type": "text",
  "rules": {
    "presence": [
      {
        "type": "required",
        "condition": [
          { "field": "tipoPersona", "operator": "equals", "value": 1 },
          { "field": "tipoDocumento", "operator": "equals", "value": 2 }
        ]
      }
    ],
    "format": [
      {
        "type": "document",
        "param": "NIF",
        "condition": [
          { "field": "tipoPersona", "operator": "equals", "value": 1 },
          { "field": "tipoDocumento", "operator": "equals", "value": 2 }
        ]
      }
    ]
  }
}
```

---

## 5.2. Palabras reservadas para utilizar en `condition` y `format`

Existe un grupo de palabras reservadas y prefijos que se pueden utilizar en los parámetros que se refieren a datos y valores en `condition` y `format`:

Para los campos `param`  en las condiciones (`condition`) y en las validaciones de formato (`format`) y el campo `field` en las condiciones (`condition`):
- `#data#` (prefijo): Indica que el valor del parámetro es la ruta de un dato informado en el fichero, para el campo `field`en `condition` por defecto todos los elementos se consideran datos informados en el fichero y no es necesario informarlo. Por ejemplo, `#data#tipoPersona` se refiere al valor del campo `tipoPersona` en el fichero.
- `#item#` (prefijo): Indica que el valor del parámetro es la ruta de un dato informado en el fichero incluido en el mismo elemento de lista que el dato al que aplicaría la acción. Por ejemplo, `#item#numero` se refiere al valor del campo `numero` en el mismo elemento de la lista que el dato al que se aplica la acción.
- `#count_items#` (literal):  Indica que el valor del parámetro, es número de elementos de la lista donde se encuentra el dato (`type = list`). Permite aplicar condiciones basadas en la cantidad de elementos presentes en la lista.
- `#item_id#` (literal): Indica que el valor del parámetro, es el identificador único del elemento actual en una lista, si existe. Útil para validar o condicionar basándose en el ID del elemento.

##### Ejemplo 39: Uso de `#data#` en `condition` en model de dato básico

Cálculo del flag que determina si el código postal de la dirección postal y la dirección fiscal son los mismos
```json
{
  "name": "esMismoCodigoPostal",
  "type": "boolean",
  "description": "Indica si los códigos postal y fiscal son iguales",
  "actions": [
    {
      "type": "value",
      "condition": [
        {
          "field": "direccion$codigoPostal",
          "operator": "equals",
          "param": "#data#direccionFiscal$codigoPostal"
        }
      ],
      "value": true,
      "valueElse": false
    }
  ]
}
 ```
### Ejemplo 40: Condition en model de lista con #item#

Validación del formato del número de teléfono en función del tipo de teléfono (fijo, movil, trabajo)

```json
{
  "name": "telefonos",
  "type": "list",
  "description": "Lista de teléfonos",
  "rules": {
    "model": [
      {
        "name": "numero",
        "type": "text",
        "rules": {
          "format": [
            {
              "type": "pattern",
              "param": "^(6-7)[0-9]{8}$",
              "condition": [
                { "field": "#item#tipo", "operator": "equals", "value": "movil" }
              ]
            },
            {
              "type": "pattern",
              "param": "^(8-9)[0-9]{8}$",
              "condition": [
                { "field": "#item#tipo", "operator": "equals", "value": "fijo" }
              ]
            }
          ]
        }
      },
      {
        "name": "tipo",
        "type": "text"
      }
    ]
  }
}
```

### Ejemplo 41: Uso de `#count_items#` en `condition` en model de lista

La lista de teléfonos debe tener al menos 1 elemento y como máximo 5 elemento
```json
{
  "name": "telefonos",
  "type": "list",
  "description": "Lista de teléfonos",
  "rules": {
    "presence": [
      {
        "type": "required",
        "condition": [
          {
            "field": "#count_items#",
            "operator": "minLength",
            "param": 1
          }
        ]
      },
      {
        "type": "forbidden",
        "condition": [
          {
            "field": "#count_items#",
            "operator": "greaterThan",
            "value": 5
          }
        ]
      }
    ],
    "model": [
      {
        "name": "numero",
        "type": "text",
        "rules": {
          "format": [
            {
              "type": "pattern",
              "param": "^[0-9]{9}$"
            }
          ]
        }
      }
    ]
  }
}
```
##### Ejemplo 42: Uso de `#item_id#` en `condition` en model de lista

** El primer contacto tenga obligatoriamente un número de teléfono movil **

```json
{
  "name": "contactos",
  "type": "list",
  "description": "Lista de contactos",
  "rules": {
    "model": [
      {
        "name": "nombre",
        "type": "text",
        "rules": {
          "presence": [
            {
              "type": "required"
            }
          ]
        }
      },
      {
        "name": "telefono",
        "type": "text",
        "rules": {
          "format": [
            {
              "type": "pattern",
              "param": "^[0-9]{9}$"
            }
          ],
          "presence": [
            {
              "type": "required"
            }
          ]
        }
      },
      {
        "name": "tipo",
        "type": "text",
        "rules": {
          "presence": [
            {
              "type": "required"
            }
          ],
          "format": [
            {
              "type": "in",
              "param": ["fijo", "movil", "trabajo"]
            },
            {
              "type": "in",
              "param": ["movil"],
              "condition": [
                { "field": "#item_id#", "operator": "equals", "value": "00001" }
              ]
            }
          ]
        }
      }
    ]
  }
}
```


## 5.3. Tabla de operadores permitidos en `condition` y `format`

A continuación se muestra el listado de operadores disponibles para utilizar como valor en `condition.operator` y `format.type`.

| type/operator       | Descripción                                 | Tipos de dato soportados              | value/param esperado            | Ejemplo de uso (format)                      | Ejemplo de uso (condition)                |
|---------------------|---------------------------------------------|---------------------------------------|-------------------------------|----------------------------------------------|-------------------------------------------|
| `equals`              | Igualdad                                    | String, Number, Boolean, Date         | "valor"                       | ```{"type": "pattern", "param": 1 }```       | ```{"field": "campo", "operator": "equals", "value": 1 }``` |
| `notEquals`           | Distinto                                    | String, Number, Boolean, Date         | "valor"                       | ```{"type": "pattern", "param": "A" }```     | ```{"field": "campo", "operator": "notEquals", "value": "A" }``` |
| `in`                  | En lista                                    | Lista de: String, Number, Boolean, Date | [valores]                   | ```{"type": "pattern", "param": [1,2] }```   | ```{"field": "campo", "operator": "in", "value": [1,2] }``` |
| `notIn`               | No en lista                                 | Lista de: String, Number, Boolean, Date | [valores]                   | ```{"type": "pattern", "param": ["A","B"] }``` | ```{"field": "campo", "operator": "notIn", "value": ["A","B"] }``` |
| `greaterThan`         | Mayor que                                   | Number, Date                         | número/fecha                  | ```{"type": "minLength", "param": 10 }```    | ```{"field": "campo", "operator": "greaterThan", "value": 10 }``` |
| `greaterThanOrEquals` | Mayor o igual que                           | Number, Date                         | número/fecha                  | ```{"type": "minLength", "param": 5 }```     | ```{"field": "campo", "operator": "greaterThanOrEquals", "value": 5 }``` |
| `lessThan`            | Menor que                                   | Number, Date                         | número/fecha                  | ```{"type": "maxLength", "param": 100 }```   | ```{"field": "campo", "operator": "lessThan", "value": 100 }``` |
| `lessThanOrEquals`    | Menor o igual que                           | Number, Date                         | número/fecha                  | ```{"type": "maxLength", "param": 50 }```    | ```{"field": "campo", "operator": "lessThanOrEquals", "value": 50 }``` |
| `isNull`              | Es nulo o vacío                             | ninguno                              | -                             | ```{"type": "pattern", "param": null }```    | ```{"field": "campo", "operator": "isNull" }```            |
| `isNotNull`           | No es nulo o vacío                          | ninguno                              | -                             | ```{"type": "pattern", "param": "valor" }``` | ```{"field": "campo", "operator": "isNotNull" }```          |
| `contains`            | Contiene texto                              | String                               | texto                         | ```{"type": "pattern", "param": "abc" }```   | ```{"field": "campo", "operator": "contains", "value": "abc" }``` |
| `notContains`         | No contiene texto                           | String                               | texto                         | ```{"type": "pattern", "param": "xyz" }```   | ```{"field": "campo", "operator": "notContains", "value": "xyz" }``` |
| `startsWith`          | Empieza por                                 | String                               | texto                         | ```{"type": "pattern", "param": "^pre" }```  | ```{"field": "campo", "operator": "startsWith", "value": "pre" }``` |
| `endsWith`            | Termina por                                 | String                               | texto                         | ```{"type": "pattern", "param": "suf$" }```  | ```{"field": "campo", "operator": "endsWith", "value": "suf" }``` |
| `matches`           | Cumple expresión regular                    | String                               | regex                         | ```{"type": "pattern", "param": "^[0-9]+$" }``` | ```{"field": "campo", "operator": "matches", "value": "^[0-9]+$" }``` |
| `minLength`         | Longitud mínima                             | String                               | número                        | ```{ "type": "minLength", "param": 3 }```    | ```{"field": "campo", "operator": "minLength", "value": 3 }``` |
| `maxLength`         | Longitud máxima                             | String                               | número                        | ```{"type": "maxLength", "param": 10 }```    | ```{"field": "campo", "operator": "maxLength", "value": 10 }``` |
| `pattern`         | Expresión regular                           | String                               | regex                         | ```{"type": "pattern", "param": "^[A-Z]+$" }``` | ```{"field": "campo", "operator": "pattern", "value": "^[A-Z]+$" }``` |
| `idEspaidoc`      | Formato idEspaidoc (4 dígitos + UUID v4)    | String                               | -                             | ```{"type": "idEspaidoc" }```                | ```{"field": "campo", "operator": "idEspaidoc" }```         |
| `document`        | Formato de documento (NIF, CIF, NIE)        | String                               | "NIF"/"CIF"/"NIE"             | ```{"type": "document", "param": "NIF" }```  | ```{"field": "campo", "operator": "document", "value": "NIF" }``` |


##### Ejemplo 43: Uso de operador `equals` en `condition` y `format`
```json
{
  "name": "descripcionDocumento",
  "type": "text",
  "rules": {
    "format": [
      {
        "type": "equals",
        "param": "NIF",
        "condition": [
          { "field": "tipoPersona", "operator": "equals", "value": 1 },
          { "field": "tipoDocumento", "operator": "equals", "value": 2 }
        ]
      }
    ]
  }
}
```
##### Ejemplo 44: Uso de operador `notEquals` en `condition` y `format`
```json
{
  "name": "descripcionDocumento",
  "type": "text",
  "rules": {
    "format": [
      {
        "type": "notEquals",
        "param": "CIF",
        "condition": [
          { "field": "tipoPersona", "operator": "notEquals", "value": 1 }
        ]
      }
    ]
  }
}
```
##### Ejemplo 45: Uso de operador `in` en `condition` y `format`
```json
{
  "name": "estadoCivil",
  "type": "text",
  "rules": {
    "format": [
      {
        "type": "in",
        "param": ["soltero", "casado", "divorciado", "viudo"],
        "condition": [
          { "field": "tipoPersona", "operator": "in", "value": [1, 2] }
        ]
      }
    ]
  }
}
```
##### Ejemplo 46: Uso de operador `notIn` en `condition` y `format`
```json
{
  "name": "estadoCivil",
  "type": "text",
  "rules": {
    "format": [
      {
        "type": "notIn",
        "param": ["soltero", "casado"],
        "condition": [
          { "field": "tipoPersona", "operator": "notIn", "value": [1, 2] }
        ]
      }
    ]
  }
}
```
##### Ejemplo 47: Uso de operador `greaterThan` en `condition` y `format`
```json
{
  "name": "porcentajeDescuento",
  "type": "number",
  "description": "Importe total de la operación",
  "rules": {
    "format": [
      {
        "type": "greaterThan",
        "param": 10,
        "condition": [
          { "field": "importe", "operator": "greaterThan", "value": 1000 }
        ]
      }
    ]
  }
}
```
##### Ejemplo 48: Uso de operador 'greaterThanOrEquals' en `condition` y `format`
```json
{
  "name": "porcentajeDescuento",
  "type": "number",
  "description": "Importe total de la operación",
  "rules": {
    "format": [
      {
        "type": "greaterThanOrEquals",
        "param": 10,
        "condition": [
          { "field": "importe", "operator": "greaterThanOrEquals", "value": 1000 }
        ]
      }
    ]
  }
}
```


##### Ejemplo 49: Uso de operador `lessThan` en `condition` y `format`
```json
{
  "name": "porcentajeDescuento",
  "type": "number",
  "description": "Importe total de la operación",
  "rules": {
    "format": [
      {
        "type": "lessThan",
        "param": 10,
        "condition": [
          { "field": "importe", "operator": "lessThan", "value": 1000 }
        ]
      }
    ]
  }
}
```
##### Ejemplo 50: Uso de operador `lessThanOrEquals` en `condition` y `format`
```json
{
  "name": "porcentajeDescuento",
  "type": "number",
  "description": "Importe total de la operación",
  "rules": {
    "format": [
      {
        "type": "lessThanOrEquals",
        "param": 10,
        "condition": [
          { "field": "importe", "operator": "lessThanOrEquals", "value": 1000 }
        ]
      }
    ]
  }
}
```


##### Ejemplo 51: Uso de operador `isNull` en `condition` y `format`
```json
{
  "name": "numeroHijos",
  "type": "number",
  "description": "Número de hijos",
  "rules": {
    "presence": [
      {
        "type": "required",
        "condition": [
          { "field": "estadoCivil", "operator": "isNull" }
        ]
      }
    ],
    "format": [
      {
        "type": "isNull",
        "condition": [
          { "field": "estadoCivil", "operator": "equals", "value": "soltero" }
        ]
      }
    ]
  }
}
```
##### Ejemplo 52: Uso de operador `isNotNull` en `condition` y `format`
```json
{
  "name": "numeroHijos",
  "type": "number",
  "description": "Número de hijos",
  "rules": {
    "presence": [
      {
        "type": "required",
        "condition": [
          { "field": "estadoCivil", "operator": "isNotNull" }
        ]
      }
    ],
    "format": [
      {
        "type": "isNotNull",
        "condition": [
          { "field": "estadoCivil", "operator": "notEquals", "value": "soltero" }
        ]
      }
    ]
  }
}
```
##### Ejemplo 53: Uso de operador `contains` en `condition` y `format`
```json
{
  "name": "emailCorporativo",
  "type": "text",
  "description": "Email corporativo",
  "rules": {
    "format": [
      {
        "type": "contains",
        "param": "@empresa.com",
        "condition": [
          { "field": "razonSocial", "operator": "contains", "value": "SA" }
        ]
      }
    ]
  }
}
```
##### Ejemplo 54: Uso de operador `notContains` en `condition` y `format`
```json
{
  "name": "emailPersonal",
  "type": "text",
  "description": "Email personal",
  "rules": {
    "format": [
      {
        "type": "notContains",
        "param": "@empresa.com",
        "condition": [
          { "field": "razonSocial", "operator": "notContains", "value": "SA" }
        ]
      }
    ]
  }
}
```
##### Ejemplo 55: Uso de operador `startsWith` en `condition` y `format`
```json
{
  "name": "codigoProducto",
  "type": "text",
  "description": "Código de producto",
  "rules": {
    "format": [
      {
        "type": "startsWith",
        "param": "PROD-",
        "condition": [
          { "field": "categoria", "operator": "startsWith", "value": "ELEC" }
        ]
      }
    ]
  }
}
```
##### Ejemplo 56: Uso de operador `endsWith` en `condition` y `format`
```json
{
  "name": "codigoProducto",
  "type": "text",
  "description": "Código de producto",
  "rules": {
    "format": [
      {
        "type": "endsWith",
        "param": "-ELEC-2024",
        "condition": [
          { "field": "anioLanzamiento", "operator": "equals", "value": 2024 },
          { "field": "categoria", "operator": "endsWith", "value": "ELEC" }
        ]
      }
    ]
  }
}
```
##### Ejemplo 57: Uso de operador `matches` en `condition` y `format`
```json
{
  "name": "codigoPostal",
  "type": "text",
  "description": "Código postal",
  "rules": {
    "format": [
      {
        "type": "matches",
        "param": "^[0-9]{5}$",
        "condition": [
          { "field": "pais", "operator": "matches", "value": "^(?i)españa$" }
        ]
      }
    ]
  }
}
```
##### Ejemplo 58: Uso de operador `minLength` en `condition` y `format`
```json
{
  "name": "nombreCompleto",
  "type": "text",
  "description": "Nombre de usuario",
  "rules": {
    "format": [
      {
        "type": "minLength",
        "param": 5,
        "condition": [
          { "field": "nombre", "operator": "minLength", "value": 1 },
          { "field": "apellido", "operator": "minLength", "value": 1 },
          { "field": "apellido", "operator": "minLength", "value": 1 }
        ]
      }
    ]
  }
}
```
##### Ejemplo 59: Uso de operador `maxLength` en `condition` y `format`
```json
{
  "name": "titulo",
  "type": "text",
  "description": "Nombre de usuario",
  "rules": {
    "format": [
      {
        "type": "maxLength",
        "param": 50,
        "condition": [
          { "field": "nombre", "operator": "maxLength", "value": "50" }
        ]
      }
    ]
  }
  }
  ```
##### Ejemplo 60: Uso de operador `pattern` en `condition` y `format`
```json
{
  "name": "codigoAlfanumerico",
  "type": "text",
  "description": "Código alfanumérico",
  "rules": {
    "format": [
      {
        "type": "pattern",
        "param": "^[A-Z0-9]{8}$",
        "condition": [
          { "field": "tipoCodigo", "operator": "pattern", "value": "ALFA-[0-9]{4}" }
        ]
      }
    ]
  }
}
```
##### Ejemplo 61: Uso de operador `idEspaidoc` en `condition` y `format`
```json
{
  "name": "documentoRelacionado",
  "type": "text",
  "description": "Documento de referencia en formato idEspaidoc",
  "rules": {
    "format": [
      {
        "type": "idEspaidoc",
        "condition": [
          { "field": "tipoDocumento", "operator": "equals", "value": "referencia" },
          { "field": "documentoPrincipal", "operator": "idEspaidoc" }
        ]
      }
    ]
  }
}
```
##### Ejemplo 62: Uso de operador `document` en `condition` y `format`
```json
{
  "name": "identificacionFiscal",
  "type": "text",
  "description": "Identificación fiscal",
  "rules": {
    "format": [
      {
        "type": "document",
        "param": "CIF",
        "condition": [
          {
            "field": "tipoPersona",
            "operator": "equals",
            "value": 2
          }
        ]
      },
      {
        "type": "document",
        "param": "NIF",
        "condition": [
          {
            "field": "tipoPersona",
            "operator": "equals",
            "value": 1
          }
        ]
      },
      {
        "type": "document",
        "param": "NIE",
        "condition": [
          {
            "field": "tipoPersona",
            "operator": "equals",
            "value": 3
          }
        ]
      }
    ]
  }
}
```
