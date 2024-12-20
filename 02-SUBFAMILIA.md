Definirem l'estructura de DADES d'una Subfamília i les relacions amb la resta de catàlegs.

# Objecte de dades complert
L'objecte complert de dades el descriurem aquí i indicarem per a què s'usa cadascuna de les dades en les seccions posteriors.
Ens centrarem en la part del objecte dins del DATA, les dades d'objecte fora del DATA el revisarem en una altra secció en que descriurem l'estructura de dades del objecte genèric.

```json
{
"data:"
  {
   "objectData" : {},
   "patternFunctionalId": "",
   "menuTramitacio" : {},
   "menuInformacional" : {},
   "menuVistes": {},
   "menuAddicionals" : {},
   "securityPolicy": {},
   "customitzacions": {},
   "search": {},
   "searchSimple": {}
  }
}

```
## "objectData"
Són les dades que tal qual es graben al crear-se la instancia d'objecte. Tot el que hi hagi dins de objectData es s'enviarà a l'arbre de dades tal qual estigui definit. Les principals dades que conformen objectData són:

```json
{
  "security": {
               "family" : "",
               "subfamily" : "",
               "scopes" : [""], "opcional, vindrà informada només si es vol inicialitzar uns àmbits sempre que es creï"
               "users" : [""]   "opcional si es vol que es creï l'objecte amb un usuari assignat concret sempre"
              },
   "tags" : [""],   "Tags inicials opcional"
   "state": "",    "Estat tècnic que només serveix per saber si la instancia està operativa o arxivada i per tant no cercable [actiu/arxivat]"
   "status": "",   "opcional -> Estat Funcional cercable que dependrà del workflow i per tant depenent de cada Familia"

}
```
## "patternFunctionalId"
És la definició de como se calcular el FunctionalID. pendiente definir la nomenclatura y esa tiene que basarse en datos que tenga el expediente en el momento de la creació o de su cálculo.

Por ejemplo: "<Codi_Productor >_<AAAA>_EXP_<ID_específic (màxim de 30 caràcters alfanumèrics)>"


## "menuTramitacio" --> Workflow

Es proposa aquest objecte que apunta al objecte de catàleg que conté el workflow de LogicApps

```json
{
 "family": "CONF",
 "subfamily": "WORKF",
 "configID": "CONF_WORKFL_00024",
 "Vmajor": 5,
 "Vminor": "X"
}



}
```

## views

Les extensions poden definir de les accions/operacions que s'han fet sobre un objecte (expedient/registre/configuració) per donar la visió de totes les opracions per exemple de totes les notificacions enviades per un expedient, o la vista de tots els pagaments dins un expedient.

Actualment views és així. Actualment és una llista de vistes que entenem que l'extensió se la sap invocar. Caldrà definir un estàndard per la seva invocació que inclogui el nom de l'extensió i la vista de l'extensió donat que una extensió podria tenir diverses vistes.

```json
{
"views": [
		{
			"id": 2001,
			"name": "activitatsALaCarpeta",
			"title": "Activitats a la Carpeta",
			"description": "Activitats a la Carpeta",
			"type": "View",
			"activityType": "activitatCarpeta",
			"orderMenu": 101
		},
		{
			"id": 2002,
			"name": "ingrés",
			"title": "Ingrès",
			"description": "Ingrès",
			"type": "View",
			"activityType": "paymentsVistaIngres",
			"orderMenu": 102
		}
      ]
}
```
## search

És la definició dels camps cercables des de la cerca avançada. La cerca avançada permet definir agrupacions d'atributs (forms) a cercar des de la cerca avançada sobre les que es generaran els índexs per fer la cerca més eficient.

El search actual es així: 

```json
{

"search": { 
           "forms": [
			{
				"name": "dadesGenerals",
				"title": "Dades generals",
				"description": "Dades generals",
				"position": 1,
				"typeComponent": "section",
				"size": "sm",
				"multiple": true,
				"attributes": [
					{
						"label": "Subfamilia",
						"typeComponent": "select",
						"name": "subfamilia",
						"referenceData": "subFamilia",
						"referenceType": "endpoint",
						"nameClass": "l",
						"position": 1,
						"disabled": false,
						"subfamily": false
					},
					{
						"label": "Subprocés",
						"typeComponent": "select",
						"name": "materiaSancionadora",
						"referenceData": "subProces",
						"referenceType": "endpoint",
						"nameClass": "l",
						"position": 2,
						"disabled": false,
						"subfamily": false
					},
					{
						"label": "Codi expedient",
						"typeComponent": "input",
						"name": "codExpedient",
						"nameClass": "l",
						"position": 3,
						"disabled": false,
						"subfamily": false
					}
          }              }
     ]

```

## searchSimple
És la definició dels camps cercables del cercador simple. Cada subfamilia hauria de poder escollir el conjunt de dades que vol que siguin cercables des d'aquell cercador.

El search simple actual és així, bàsicament la llista dels atributs sobre els que es farà la cerca: 

```json

"searchSimple": [
		"codExpedient",
		"titolExpedient",
		"infractor$00001$numIdentificacio",
		"infractor$00001$numIdentificacioNIF",
		"infractor$00001$numIdentificacioCIF",
		"infractor$00001$numIdentificacioJuridico"
	],
```

### Catàleg Família
### Catàleg Workflows (Menú Tramitació)
### Catàleg Menú Informacional
### Catàleg Menú Activitats addicionals
### Catàleg Vistes
### Catàleg Agrupació àmbits
### Catàleg agrupació rols
### Catàleg Policy seguretat accés instancies subfamilia
### Catàleg Lots
### Catàleg search (cerca avançada)
### Catàleg searchsimple (cerca simple)
### Catàleg Customitzacions
### Catàleg Altres Extensions (dades genèriques no lligades a Tasques)?? 



## Exemple de JSON

Aquí tens un exemple de JSON estructurat per saber com funciona aquesta part:

