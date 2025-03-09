
# Anàlisi de Fórmules i Manipulacions d'Atributs en Definició JSON de "Ferroviari Sancions"

_Nota: aquest document ha estat generat amb IA i pot contenir errors_

Aquest document analitza les fórmules i manipulacions d'atributs definides en el fitxer JSON d'atribut catalog actual per a la família "Sancions", subfamília "Ferroviari". L'objectiu és comprendre la lògica de negoci actual i les dependències entre els atributs, així com el funcionament de càlculs i transformacions aplicades a les dades.

Finalment la IA ha generat un possible camí per aplicar aquest tipus de manipulacions fent servir FormsIO

## 1.  Tipus de Manipulacions Detectades

En el fitxer JSON s'han identificat els següents tipus principals de manipulacions i lògica:

*   **Concatenació de camps de text (`concatenate`)**:  Combina el contingut de diversos camps de text en un sol camp, usant un separador opcional.
*   **Càlculs aritmètics (`calculation`)**:  Realitza operacions aritmètiques entre camps numèrics, definint el resultat en un altre camp.
*   **Avaluació condicional (`evaluation`)**:  Assigna un valor a un camp en funció d'una condició basada en altres camps.
*   **Priorització en llistes (`listPriority`)**: Determina el valor d'un camp a partir de la prioritat dels valors presents en una llista d'altres camps
*   **Enllaç amb dades de referència (`referenceDataBinding`, `binding`)**: Controlen valors depenent de la selecció en un altre camp de dades de referència.
*   **Visibilitat condicional (`visibility`)**: Mostra o oculta camps en funció del valor d'altres camps.
*   **Format de data (`dateFormat`)**: Formateja un camp de data segons un patró específic.
*   **Dependències de requisit (`required`)**: Fer obligatori un camp basat en els valors d'altres camps.
*   **Consolidació (`consolidable`)**: Copia valors d'un camp a un altre camp.
*   **Master-Detail Binding v2 (`masterData-v2` / `master`):**  Enllaça atributs a valors d'una taula mestra.

## 2.  Exemples i Semàntica

### 2.1. Concatenació de Camps de Text (`concatenate`)

Aquesta manipulació s'utilitza per construir un camp de text complet a partir de fragments de dades.

**Exemple:**

```json
{
    "id": 1,
    "type": "text",
    "name": "titolExpedient",
    "validations": [
        "required"
    ],
    "dependencies": {
        "concatenate": {
            "list": [
                "infractor$00001$raoSocial",
                "infractor$00001$primerCognom",
                "infractor$00001$segonCognom",
                "infractor$00001$nom"
            ],
            "separator": " "
        }
    }
}
```

**Semàntica:**

El camp `titolExpedient` es genera concatenant els camps `raoSocial`, `primerCognom`, `segonCognom` i `nom` de l'infractor. El separador entre els camps és un espai en blanc. Aquesta lògica s'utilitza per generar un títol descriptiu per a l'expedient.

**\_Semàntica en FormsIO:\_**

FormsIO no té una funció de concatenació directa predefinida. S'ha d'implementar mitjançant una expressió condicional en el camp objectiu.

**Configuració FormsIO:**

1.  **Camp Objectiu**: Crea un camp de text on es mostrarà el resultat concatenat.
2.  **Expressió Condicional (Calculated Value):** En la pestanya "Calculated Value" del camp objectiu, utilitza JavaScript per concatenar els camps d'origen. L'expressió JavaScript dependrà de la sintaxi acceptada per FormsIO.

**Identificació de Camps:**

*   Els camps d'origen es troben en la secció `"dependencies"` -> `"concatenate"` -> `"list"` de la definició JSON.
*   El camp objectiu és el camp que conté la secció `"dependencies"` -> `"concatenate"`.

**Exemple:**

Per al camp `titolExpedient` de l'exemple anterior, la configuració en FormsIO seria:

* Camp titolExpedient, tipus text

*   **Calculated Value:**
    ```javascript
    data.infractor['00001'].raoSocial + " " + data.infractor['00001'].primerCognom + " " + data.infractor['00001'].segonCognom + " " + data.infractor['00001'].nom;
    ```



### 2.2. Càlculs Aritmètics (`calculation`)

Aquesta manipulació s'utilitza per realitzar càlculs bàsics (suma, resta, multiplicació, divisió) entre camps numèrics.

**Exemple:**

```json
{
    "id": 504100,
    "type": "numeric",
    "name": "importReduccioReconeixement",
    "validations": [],
    "currency": "€",
    "dependencies": {
        "calculation": {
            "fields": [
                "sumatorioInfraccions",
                "percBonificiacioReconeixement"
            ],
            "formula": "sumatorioInfraccions * percBonificiacioReconeixement"
        }
    }
}
```

**Semàntica:**

El camp `importReduccioReconeixement` es calcula multiplicant el `sumatorioInfraccions` pel `percBonificiacioReconeixement`. Aquest càlcul determina l'import de la reducció per reconeixement de la infracció.

**\_Semàntica en FormsIO:\_*

S'implementa amb una expressió en JavaScript al Value component

**Configuració FormsIO:**

1. **Components**: Component de Text, per assignar el valor.
2. **Value**: Incloure una funció Javascript a l'objecte que faci el cálcul

**Identificació de Camps:**

*  Els camps que intervenen a l'operació es troben a `dependencies` -> `calculation` -> `fields`.
*  L'operació aritmètica a realitzar a `dependencies` -> `calculation` -> `formula`.

**Exemple:**

Per al camp `importReduccioReconeixement` de l'exemple anterior, la configuració en FormsIO seria:

*  importReduccioReconeixement: Value (Javascript): `data.sumatorioInfraccions* data.percBonificiacioReconeixement`

### 2.3. Avaluació Condicional (`evaluation`)

Aquesta manipulació assigna un valor a un camp basant-se en una condició.

**Exemple:**

```json
{
    "id": 586,
    "type": "boolean",
    "name": "tipusDocument",
    "referenceData": "tipusDocument",
    "validations": [],
    "dependencies": {
        "required": [
            "tipusPersona=1"
        ],
        "visibility": [
            "tipusPersona=1"
        ]
    },
    "decorator": {
        "rule": "evaluation",
        "target": "identificacioInfractor",
        "valueSourceCondition": "Desconegut",
        "valueOtherCondition": "Identificat",
        "extend": "gestioDades",
        "source": [
            "infractor$00001$tipusDocument=3|5|6|7|8"
        ]
    }
}
```

**Semàntica:**

En aquest exemple es decideix si l'identificació de l'infractor és desconeguda o identificada en base si els valors del tipus de document de l'infractor són 3,5,6,7 o 8.

**\_Semàntica en FormsIO:\_**

S'implementa amb una expressió condicional (Calculated Value) javascript al Value component

**Configuració FormsIO:**

1. **Components**: Component de Text, per assignar el valor.
2. **Value**: Incloure una expressió Javascript que avalui la condició i assigni el valor corresponent.

**Identificació de Camps:**

*  El pattern es troba a`dependencies` -> `evaluation` -> `source`.
*   El camp objectiu és el camp que conté la secció `"decorator"` -> `"evaluation"`.

**Exemple:**

Per al camp `tipusDocument` de l'exemple anterior, la configuració en FormsIO seria:

*  tipusDocument
*   **Calculated Value:**
    ```javascript
    data.infractor['00001'].tipusDocument === '3' || data.infractor['00001'].tipusDocument === '5' || data.infractor['00001'].tipusDocument === '6' || data.infractor['00001'].tipusDocument === '7' || data.infractor['00001'].tipusDocument === '8' ? "Desconegut" : "Identificat"
    ```


### 2.4 Priorització en llistes (`listPriority`)

Aquesta manipulació assigna un valor a un camp depenent de la prioritat dels valors en la llista d'altres camps.

**Exemple:**
```json
		{
			"id": 505,
			"type": "text",
			"name": "gravetatInfraccioCalculada",
			"validations": [
				"required"
			],
			"decorator": {
				"rule": "concat",
				"target": "gravetatInfraccio",
				"source": [
					"gravetatInfraccioCalculada"
				]
			},
			"dependencies": {
				"listPriority": {
					"priority": [
						"Lleu",
						"Greu",
						"Molt greu"
					],
					"list": "infraccionsList=gravetatInfraccio"
				}
			}
		},
```

**Semàntica:**
Aquest exemple indica que el valor "gravetatInfraccioCalculada" vindrà donat pels valors de la llista d'infraccions `infraccionsList=gravetatInfraccio` agafant com a valor per defecte el que tingui la prioritat més alta de la llista `"priority": ["Lleu","Greu","Molt greu"]`


**\_Semàntica en FormsIO:\_**

Aquesta dependència es pot implementar amb una lògica personalitzada de JavaScript a FormsIO.

**Configuració FormsIO:**

1.  **Camp Objectiu**: Crea un camp on es mostrarà el resultat de la priorització.
2.  **Expressió Condicional (Calculated Value):** Utilitza una expressió JavaScript complexa per avaluar els valors de la llista i assignar el valor amb la prioritat més alta.

**Identificació de Camps:**

*   La llista de camps a prioritzar es troba a `"dependencies"` -> `"listPriority"` -> `"list"`.
*   L'ordre de prioritat es troba a `"dependencies"` -> `"listPriority"` -> `"priority"`.
*   El camp objectiu és el camp que conté la secció `"dependencies"` -> `"listPriority"`.

**Exemple:**

Per al camp `gravetatInfraccioCalculada` de l'exemple anterior, la configuració en FormsIO seria:

* Camp gravetatInfraccioCalculada, tipus text

*   **Calculated Value:**
    ```javascript
    let gravetats = data.infraccionsList.map(function(infraccio) { return infraccio.gravetatInfraccio; });
    if (gravetats.includes("Molt greu")) {
        return "Molt greu";
    } else if (gravetats.includes("Greu")) {
        return "Greu";
    } else {
        return "Lleu";
    }
    ```

### 2.5 Enllaç amb dades de referència (`referenceDataBinding`, `binding`)

Aquestes dependències s'utilitzen per enllaçar atributs a dades de referència, com ara llistes de valors predefinits.

**Exemple:**

```json
{
    "id": 26,
    "type": "text",
    "name": "adrecaFets$codiPostal",
    "decorator": {
        "rule": "concat",
        "target": "adrecaFets$adrecaCompleta",
        "source": [
            "adrecaFets$tipusViaLabel",
            "adrecaFets$nomVia",
            "adrecaFets$numeroVia",
            "adrecaFets$bloc",
            "adrecaFets$escala",
            "adrecaFets$pis",
            "adrecaFets$porta",
            "adrecaFets$codiPostal",
            "adrecaFets$municipiLabel",
            "adrecaFets$provinciaLabel"
        ]
    },
    "referenceData": "codisPostals",
    "validations": [],
    "dependencies": {
        "binding": [
            "adrecaFets$municipi"
        ],
        "required": [
            "adrecaFets$pais=108"
        ],
        "disabled": [
            "adrecaFets$municipi"
        ]
    }
}
```

**Semàntica:**

*   `referenceData`: Indica que el valor del camp `codiPostal` prové de la llista de codis postals (`codisPostals`).
*   `binding`: Enllaça el camp `codiPostal` al camp `municipi`.  Quan es selecciona un municipi, es filtra la llista de codis postals per mostrar només els corresponents a aquell municipi.
*   `required`: El camp `codiPostal` és obligatori si el camp `pais` és igual a "108" (Espanya).
*   `disabled`: El camp `municipi` queda deshabilitat.

**\_Semàntica en FormsIO:\_**

FormsIO proporciona components per carregar dades de referència externament, i implementar dependències entre selectors.

**Configuració FormsIO:**

1.  **Component de Selecció Principal (p.ex., Municipi)**: Utilitza un component de selecció (Dropdown, Select) i configura'l per carregar les dades de referència (llista de municipis) des d'una font externa (API, fitxer JSON).
2.  **Component de Selecció Dependent (p.ex., Codi Postal)**: Utilitza un altre component de selecció per al codi postal.
3.  **Expressió Condicional (Data Source):** En la configuració del component de selecció dependent, utilitza una expressió JavaScript per filtrar les dades de referència basant-se en el valor seleccionat al component principal.

**Identificació de Camps:**

*   El camp principal es troba a `"dependencies"` -> `"binding"`.
*   El camp dependent és el camp que conté la secció `"dependencies"` -> `"binding"`.
*   El recurs de dades de referència es troba a `"referenceData"`.

**Exemple:**

Per als camps `codiPostal` i `municipi` de l'exemple anterior, la configuració en FormsIO seria:

*   Municipi:
    *   Type: select
    *   Data Source Type: URL
    *   Data Source URL: /api/municipis
*   Codi Postal:
    *   Type: select
    *   Data Source Type: URL
    *   Data Source URL: `/api/codis_postals?municipi={{data.municipi}}`

### 2.6. Visibilitat Condicional (`visibility`)

Aquesta dependència controla la visibilitat d'un camp en funció del valor d'altres camps.

**Exemple:**

```json
{
    "id": 7001,
    "type": "data",
    "name": "prescripcioExpedientSancionadorGreu",
    "validations": [
        "required"
    ],
    "dependencies": {
        "visibility": [
            "gravetatInfraccioCalculada=Greu"
        ]
    }
}
```

**Semàntica:**

El camp `prescripcioExpedientSancionadorGreu` només es mostrarà si el valor del camp `gravetatInfraccioCalculada` és igual a "Greu".

**\_Semàntica en FormsIO:\_**

FormsIO proporciona la funcionalitat de "Conditional" per mostrar o ocultar components basant-se en expressions.

**Configuració FormsIO:**

1.  **Component**: Selecciona el component que vols mostrar/ocultar.
2.  **Conditional**: A la pestanya "Conditional" del component, defineix una expressió JavaScript que determini si el component ha de ser visible.

**Identificació de Camps:**

*   La condició de visibilitat es troba a `"dependencies"` -> `"visibility"`.
*   El camp afectat és el camp que conté la secció `"dependencies"` -> `"visibility"`.

**Exemple:**

Per al camp `prescripcioExpedientSancionadorGreu` de l'exemple anterior, la configuració en FormsIO seria:

*   prescripcioExpedientSancionadorGreu:
    *   Type: Date
    *   Conditional: `data.gravetatInfraccioCalculada === 'Greu'`

### 2.7. Format de Data (`dateFormat`)

Aquesta dependència formata la data en el format especificat.

**Exemple:**

```json
{
    "id": 2,
    "type": "data",
    "name": "dataAltaExpedientSancionador",
    "validations": [
        "required"
    ],
	"decorator": {
		"rule": "dateFormat",
		"target": "dd/MM/yyyy"
	}
}
```

**Semàntica:**

La dependència decorator aplica el format `dd/MM/yyyy` a la `dataAltaExpedientSancionador`

**\_Semàntica en FormsIO:\_**

FormsIO permet formatar les dates mitjançant la configuració del component "Date".

**Configuració FormsIO:**

1.  **Component**: Selecciona el component Date
2.  **Format de visualització (Display Format)**: Selecciona o introdueix el format desitjat.
3.  **Format d'emmagatzematge (Storage Format)**: Selecciona o introdueix el format en el qual s'emmagatzemarà la data.

**Identificació de Camps:**

*   El format es troba a  `"decorator"` -> `"target"`.
*   El camp objectiu és el camp que conté la secció `"decorator"` -> `"rule":"dateFormat"`.

**Exemple:**

Per al camp `dataAltaExpedientSancionador` de l'exemple anterior, la configuració en FormsIO seria:

*  dataAltaExpedientSancionador
* Format de visualització: `dd/MM/yyyy`

### 2.8. Dependències de Requisit (`required`)

Aquesta dependència fa que un camp sigui obligatori basant-se en les condicions definides en altres camps.

**Exemple:**

```json
{
			"id": 355,
			"type": "text",
			"name": "numIdentificacioSolicitantPracticaProves",
			"validations": [],
			"dependencies": {
				"required": [
					"tipusDocumentSolicitantPracticaProves=2|3"
				],
				"visibility": [
					"tipusDocumentSolicitantPracticaProves=2|3|4"
				]
			}
		},
```

**Semàntica:**

El camp `numIdentificacioSolicitantPracticaProves` serà obligatori quan el camp `tipusDocumentSolicitantPracticaProves` sigui 2 o 3.

**\_Semàntica en FormsIO:\_**

FormsIO permet fer que un camp sigui obligatori condicionalment mitjançant la configuració "Required".

**Configuració FormsIO:**

1.  **Component**: Selecciona el component que vols fer obligatori condicionalment.
2.  **Required**: Utilitza una expressió javascript per que sigui True en el cas que sigui obligatori i False en cas contrari.

**Identificació de Camps:**

*   La condició per fer obligatori el camp es troba a `"dependencies"` -> `"required"`.
*   El camp objectiu és el camp que conté la secció `"dependencies"` -> `"required"`.

**Exemple:**

Per al camp `numIdentificacioSolicitantPracticaProves` de l'exemple anterior, la configuració en FormsIO seria:

*   numIdentificacioSolicitantPracticaProves
    *   Required: `data.tipusDocumentSolicitantPracticaProves === '2' || data.tipusDocumentSolicitantPracticaProves === '3'`

### 2.9. Consolidació (`consolidable`)

Permet consolidar camps en diferents zones (renfe, etc.) i que el valor es vegi reflexat al camp d'aplicació principal.
**Exemple:**

```json
		{
			"id": 593100,
			"type": "boolean",
			"name": "tipusViaRenfe",
			"decoratorArray": [
				{
					"rule": "consolidable",
					"target": "infractor$00001$adreca$tipusVia",
					"source": [
						"tipusViaRenfe"
					]
				},
				{
					"rule": "consolidable",
					"target": "infractor$00001$adreca$tipusViaLabel",
					"source": [
						"tipusViaRenfeLabel"
					]
				},
```
**Semàntica:**

El camp `tipusViaRenfe` ha d'impactar sobre els camps `infractor$00001$adreca$tipusVia` i `infractor$00001$adreca$tipusViaLabel`

**\_Semàntica en FormsIO:\_**

Permet copiar el valor d'un camp a un altre. Això es fa amb una regla al Value component

**Configuració FormsIO:**

1. **Components**: Es necessari tindre els dos components
2. **Value**: S'ha d'escriure una regla javascript al camp objectiu que es compleixi amb el valor del camp a consolidar, d'aquesta manera, al modificar un camp, s'aplicarà a l'altre automàticament

**Identificació de Camps:**

*  El camp origen i desti es troba a `decorator` -> `target`

**Exemple:**

Per al camp `codiConducteInfractora` de l'exemple anterior, la configuració en FormsIO seria:

*   CodiConducteInfractora:
    *   Value (Javascript): `data.codiConducteInfractoraCapcalera`

### 2.10. Master-Detail Binding v2 (`masterData-v2` / `master`)

Permet enllaçar a taules mestres les dades a mostrar

**Exemple:**
```json
{
			"id": 5005,
			"type": "masterData-v2",
			"name": "infraccio",
			"validations": [
				"required"
			],
			"attributes": [
				5010,
				5011,
...
			],
			"dependencies": {
				"binding": [
					"gravetatInfraccio"
				],
				"disabled": [
					"gravetatInfraccio"
				]
			},
			"master": {
				"column": "conductaInfractora",
				"table": "barems_v2",
				"involvedFields": [
					"gravetatInfraccio",
					"tipusInfractor",
					"agrupacioConductesInfractores",
					"submateria"
				]
			}
		},
```
**Semàntica:**

Aquest exemple enllaça les dades depenent de l'opció triada en `gravetatInfraccio` a la taula mestra `barems_v2` en la columna `conductaInfractora` tenint en compte els camps involucrats `involvedFields`.

**\_Semàntica en FormsIO:\_**

Aquesta dependència es pot implementar amb una lògica personalitzada de JavaScript a FormsIO, connectant el selector amb una taula de dades i poblant valors depenent de la selecció.

**Configuració FormsIO:**

1.  **Component de Selecció Principal (p.ex., Categoria)**: Utilitza un component de selecció (Dropdown, Select) i configura'l per carregar les dades de referència (llista de categories) des d'una font externa (API, fitxer JSON).
2.  **Camps dependents**: Utilitza una expressió Javascript per popular els camps depenent de la fila seleccionada

**Identificació de Camps:**

*   El camp que dispara la dependencia es troba a `"dependencies"` -> `"binding"`
*   Els camps que es popularan es troben a `attributes`

**Exemple:**

Per al camp `infraccio` de l'exemple anterior, la configuració en FormsIO seria:

*  Categoria: Llista de Categories a una Taula Mestra
*  Als camps que s'han de popular (Javascript): `data.llistaCategories[data.categoria].preu`

2.9. Validació de Patró (pattern)
Permet definir un patró que el camp de text ha de complir.

Exemple:

```json
{
			"id": 121,
			"type": "text",
			"name": "ampliacioDeDades$numeroRegistreEntradaInformacioRequerida",
			"validations": [],
			"pattern": "^[0-9]+[\/][0-9]+[\/][0-9]+$"
		}
```
Semàntica:

Aquest exemple indica que el camp ampliacioDeDades$numeroRegistreEntradaInformacioRequerida ha de complir el pattern ^[0-9]+[\/][0-9]+[\/][0-9]+$

**\_Semàntica en FormsIO:\_**

FormsIO permet fer validacions per pattern

**Configuració FormsIO:**

1.  **Component**: Selecciona el component on vols incloure la validació
2.  **Regex**: Incloure la regular expression al camp

**Identificació de Camps:**

*   El pattern es troba a`pattern`.
*   El camp objectiu és el camp que conté l'atribut pattern

**Exemple:**

Per al camp `ampliacioDeDades$numeroRegistreEntradaInformacioRequerida` de l'exemple anterior, la configuració en FormsIO seria:

*   ampliacioDeDades$numeroRegistreEntradaInformacioRequerida
    *   Regex:  `^[0-9]+[\/][0-9]+[\/][0-9]+$`

## 3.  Conclusions

Aquest fitxer JSON utilitza una varietat de fórmules i dependències per definir la lògica de negoci i les interrelacions entre els atributs del sistema de gestió de sancions ferroviàries. Aquesta estructura permet:

*   **Validació de dades**:  Assegurar que les dades introduïdes siguin consistents i correctes.
*   **Automatització de càlculs**: Derivar automàticament valors a partir de dades introduïdes.
*   **Interfície d'usuari dinàmica**: Adaptar la interfície en funció de les dades introduïdes, mostrant o ocultant camps rellevants.
*   **Manteniment de dades centralitzat**: Modificar les regles de negoci en un únic lloc (el fitxer JSON) en lloc de dispersar-les pel codi de l'aplicació.

Una comprensió profunda d'aquestes fórmules i dependències és essencial per al desenvolupament, manteniment i evolució del sistema de gestió de sancions.
```

Simplement copia aquest text i guarda'l en un fitxer amb extensió `.md`. Després, puja'l al Wiki del teu repositori de GitHub.
