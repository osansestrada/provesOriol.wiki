# Benvingut al Catàleg de Configuracions

Aquest document descriu tot el catàleg de configuracions, incloent les dades que cal definir en format JSON i el significat de cadascuna d'elles indicant també la pantalla que dissenyarem per donar cobertura a la dada de configuració.

## La subfamília com l'epicentre

La subfamília és l'epicentre al voltant del qual s'estructuren els catàlegs. El gràfic següent ens mostra les relacions de la subfamília amb la resta de catàlegs ja que justament la subfamilia és el centre de l'arquitectura i fa ús dels catàlegs per definir-se.
Per gestionar la seva definició cada instancia de subfamilia usarà el METAMODEL de construcció de subfamílies que més s'ajusti a la seva necessitat. De Metamodels de construcció de subfamilies podem tenir de diferents classes:

- Model genèric que ens permetrà definir qualsevol nova família des de zero o aquells tramitadors específics. Sota aquest paradigma podem tenir el tramitador de NESE o el tramitador SIETCAT del SOC.
- Models Base "Família". Aquests estan lligats a un model base de família i ens donen certa capacitat de configurar però ens simplifiquen la seva configuració i ens permeten homogeneïtzar totes les subfamílies sota el seu paraigües permeten millores que afectin a totes aquelles subfamilies definides sota el seu model. Sota aquesta agrupació podem tenir el Tramitador genèric, el tramitador de Sancions o el de Convenis.

![image](https://github.com/user-attachments/assets/e64f02eb-b3d1-4faa-8f4d-022be52954ee)



## Contingut

### Subfamília
Descriurem la configuració d'una subfamília i com accedim als diferents catàlegs.

### [Catàlegs Base](https://github.com/osansestrada/provesOriol/wiki/03-CAT%C3%80LEGS-BASE#cat%C3%A0leg-fam%C3%ADlia)
Definirem aquí els catàlegs necessaris per a que existeixi una subfamília

- Catàleg Família
- Catàleg Workflows (Menú Tramitació)
- Catàleg Menú Informacional
- Catàleg Menú Activitats addicionals
- Catàleg Vistes
- Catàleg Agrupació àmbits
- Catàleg agrupació rols
- Catàleg Policy seguretat accés instancies subfamilia
- Catàleg Lots
- Catàleg Customitzacions

### Catàlegs Extensions CORE
Definirem aquí els catàlegs CORE que sense ells no podem avançar

- Catàleg Logic Apps
- Catàleg Policies seguretat
- Catàleg Forms i Entitats de dades
- Catàleg Extensions

### Catàlegs altres extensions
La resta d'extensions són opcionals i el seu ús dependrà del negoci de la subfamilia

- Configuracions de Notificacions
- Configuracions de Pagaments
- Configuracions de Gestió d'ingressos
- Configuracions de Documents
- Noves extensions

## Estructura objecte (Expedients, registres i catàlegs)
Tots els objectes que guardarem dins de l'**arbre de dades** es guardaran seguint l'estructura d'objecte que definim a continuació

### Estructura base
```json
{
   "_id" : "Es el id únic de la BBDD per aquesta instancia d'objecte",
   "functionalId": "string: Es el ID funcional que segueix un patró de creació definit",
   "externalId": "string: És el ID extern únic sobre el que es vol que es comprovi que no existeix un altre igual"
   "objectPath": "string: És el path del objecte la BBDD i el calcula el arbre de dades"
   "objectPathS3" : "string: És el path del objecte al S3 en cas de que l'acabem guardant al S3"
   "controlData" : {
                    "creationDate" : "date: creació objecte es posa auto per l'arbre",
                    "lastUpdate" : "date: darrera modificació que posa auto l'arbre amb les dades que li arriben",
                    "creationUser": "usuaris creador que posa auto l'arbre amb les dades que li arriben",
                    "updateUser": "usuari darrera modificació que posa l'arbre amb les dades que li arriben informades al API"
                   }
   "state" : "string catalogat: és l'estat tècnic per saber si l'objecte està actiu o arxivat i no apareix en les cerques",
   "status": "string catalogat: és l'estat funcional de l'objecte, en el cas dels catàlegs pot estar en curs o publicat o descatalogat",
   "version" : {},
   "security" : {},
   "workflow" : {},
   "informational" : {},
   "views" : {},
   "tags": ["string llista lliure de tags que farem cercables"],
   "search": {},
   "searchSimple": {}
  
}
```
### version
pendent decidir.
```json
 "version" : {},

```

### security

```json
{
"security" : {
              "family":"codi de la familia",
              "subfamily": "codi de la subfamilia",
              "scopes" : ["llista dels codis dels àmbits assignats"],
              "users" : ["llista dels users assignats"]
              },

}
```
### Workflow

Actualment es diu "nodes" i conté tota la descripció del workflow. 
Caldrà substituir-ho per un objecte que inclogui l'apuntador al Workflow de LogiApps

```json
{
 

}
```

### views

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
### search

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

### searchSimple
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



