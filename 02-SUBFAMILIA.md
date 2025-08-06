Una subfamilia es defineix a través de totes aquestes configuracions:
![image](https://github.com/user-attachments/assets/d6ebd41d-b483-45b8-9ce3-cee4d9dcd881)


Definirem l'estructura de DADES d'una Subfamília i les relacions amb la resta de catàlegs.

# Objecte de dades complert
L'objecte complert de dades el descriurem aquí i indicarem per a què s'usa cadascuna de les dades en les seccions posteriors.
Ens centrarem en la part del objecte dins del DATA, les dades d'objecte fora del DATA el revisarem en una altra secció en que descriurem l'estructura de dades del objecte genèric.

```json
{
"data:"
  {
   "configSubfamily" : 
   {
   "objectData" : {},
   "title" : "és el títol que apareix en l'aplicació en cas de que el usuari que es connecta només veu aquesta subfamilia",
   "fileMode": "Toma 3 possibles valores, Manual| Auto con alta Auto | Auto con alta Manual",
   "status" : "pendiente definir que significa, si son los posibles estados que puede tomar debe ser un catálogo a parte, no una lista aquí."
   "functionalIdPattern": "",
   "processingMenu" : {},
   "roleGrouping" : {},
   "scopeGrouping" : {},
   "infoMenu" : ["lo pongo como una lista de infoMenús para que uno pueda tener definidos una lista genèrica y otra personalizada"],
   "viewMenu": {},
   "additionalMenu" : {},
   "securityPolicy": {},
   "customitzacions": {},
   "search": {},
   "searchSimple": {},
   "header": {},

//Fins aquí les dades comuns a tota subfamilia. A sota només aplica a Expedients i registres que usen altres extensions
   "peopleRole": {},
   "gestioDocumental": {},
   "notificacions" : {},
   "carpetaCiutadana" : {},
   "formularisCiutada" : {},
   "ingressos" : {},
   "despesa" : {}
  }
 }
}
```
## Propietats de l'Objecte -->  "objectData"

Són les dades que tal qual es guarden a la BBDD al crear-se la instancia d'objecte. Tot el que hi hagi dins de objectData s'enviarà a l'arbre de dades tal qual estigui definit. Les principals dades que conformen objectData són aquestes però podem afegir les que vulguem per exemple he posat un exemple d'afegir unes dades del DATA:

![image](https://github.com/user-attachments/assets/02cc2506-f3bb-4f7b-b5b1-393069329854)


```json
{
  
   "family" : "és el functionaId del catàleg de families associat a la familia que es vol generar",
   "subfamily" : "és el funcionalId del catàleg de subfamilies associat a la subfamilia que es vol generar",
   "scopes" : [""], "opcional, vindrà informada només si es vol inicialitzar uns àmbits sempre que es creï"
   "users" : [""]   "opcional, si es vol que es creï l'objecte amb un usuari assignat concret sempre"
 
   "tags" : [""],   "opcional, Tags inicials amb que es vulgui inicialitzar l'objecte en la seva creació"
   "status": "",    "Estat tècnic que només serveix per saber si la instancia està operativa o arxivada i per tant no cercable [enProces/actiu/arxivat]"
   "state": "",   "opcional -> Estat Funcional cercable que dependrà del workflow i per tant depenent de cada Familia",
   "data": {"dato1":"value1", "dato2":"value2"}

}
```
## "functionalIdPattern"
És la definició de como es calcula el FunctionalID. 

Per exemple: "<Codi_Productor >_<AAAA>_EXP_<ID_específic (màxim de 30 caràcters alfanumèrics)>"

Semàntica pel càlcul del functionalID: 

* que entre {} pugui incloure una dada del objecte que estigui creant per exemple el codi productor, o la familia, o la subfamília. Per tant entre {} si poso una dada del JSON de dades de l’objecte o de la configuració de la subfamilia. Caldria definir d'on puc treure la info, d'un lloc o de l'altre o dels dos llocs.
* que SEQ10 signifiqui seqüencial de 10 xifres, SEQ8 de vuit xifres....
* que [] signifiqui info de DATES per exemple [ANY], [DIA], [MES]
* que [HASH10] signifiqui un número aleatori de 10dígits per exemple.

Exemples actuals:

* Exemple Sancions: EMT_2025_EXP_SANC_PCOMER000020

  {{codiproductor/departament, no sé com es diu}_ANY_{family(seria el EXP_SANC}{subfamily}SEQ


* Convenia té 2 tipus:

1. El principal {productor}_[ANY]_CONV_{SEQ10}

2. Addendes sobre el principal: {FUNCTIONALID_DEL_CONVENI_PRINCIPAL}_{TIPUS_ADENDA}_{SEQ}

* Nosaltres a CONFIG tenim de moment aquests dos:

1. {FAMILIA}_{SUBFAMILIA}_{SEQ10}
1. Null (en els casos que no es calcula)





## Pestanya tramitació --> Definim el Workflow 

Aquest atribut és una Referencia a un workflow. Tot el que es pugui reutilitzar tindrà el seu propi catàleg i els workflows són elements que poden ser usats per múltiples subfamilies. Per exemple, existeix un workflow de convenis que usen totes les subfamilies dins de la Familia de convenis.
Es proposa aquest objecte que apunta al objecte de catàleg que conté el workflow de LogicApps

![image](https://github.com/user-attachments/assets/cc30db08-a972-48b7-b61b-3db7b1d5107c)


```json
{
 "family": "CONF",
 "subfamily": "WORKF",
 "functionalId": "CONF_WORKFL_00024",
 "version": 5.x
}

```
## "rolsProcediment"

És una referencia a l'agrupació de rols de procediment que usa l'aplicació.
Bàsicament podrà usar una agrupació que sigui la de la Familia o un dels Base de la Familia o bé es creïn el seu propi perquè sigui una subfamilia que té la seva pròpia seguretat a nivell de tasques.

poso la versió 1.0 ja que crec que aquest element no caldria que tingui versionat i que el puguin modificar més lleugerament ja que no té tan impacte ja que el sistema tirarà sempre del que en el seu moment s'hagués creat.

```json
{
 "family": "CONF",
 "subfamily": "ROLEWF",
 "configID": "CONF_ROLEWF_00001",
 "vMajor": 5,
 "VMinor": "X"
}

```

## "agrupacioAmbits"

És una referencia a l'agrupació d'àmbits de la subfamilia

```json
{
 "family": "CONF",
 "subfamily": "AMBITS",
 "configID": "CONF_AMBITS_XXXXXX",
 "vMajor": 5,
 "VMinor": "X"
}

```
## "infoMenu"

A nivell d'objecte el menú informacional serà una referencia als objectes de catàleg de tipus Menú de pantalles o formularis. Al igual que l'anterior podem tenir múltiples subfamilies que usin el mateix menú de pantalles i per tant el fem reutilitzable.
Lo hago múltiple para el caso del TG que pueda definir unas pantallas corporativas que todos tenga visibilidad y puedan añadir esas a todo el mundo y una vista específica con las pantallas específicas de mi caso de uso.

```json

[
 {
  "family": "CONF",
  "subfamily": "INFORM",
  "functionalId": "CONF_INFORM_00024",
  "version": 5.x
 },

 {
  "family": "CONF",
  "subfamily": "INFORM",
  "functionalId": "CONF_INFORM_00025",
  "version": 5.x
 }

```

## viewMenu

Defineix l'objecte vistes, normalment la família hauria de tenir definir un objecte i per tant aquest es podria configurar associat al codi de la Familia o al codi de la subfamilia si es que es vol definir per la subfamilia en concret. Una subfamilia només pot tenir una configuració. Podriem establir un patró que sigui o bé tinc configurada una referencia a la Familia o bé la tinc a la subfamilia.

```json

{
 "family": "CONF",
 "subfamily": "SECPOL",
 "functionalId": "CONF_SECPOL_CODFAM",
 "version": 5.x
}

```

## "additionalMenu" : {}

Objecto pendiente de definir....proposo una referencia a un menú de tasques o fases adicionals que bàsicament haurà de contenir la info per llençar un flux de LogicApp que no generi expedient. Caldrà saber quina info necessitem tenir per fer aquesta crida a nivell de LogicApp entenc que seria un ID de Wrkflow potser de fases i necessitem un catàleg de FAses de logicApp a banda del catàled de workflows.

```json

{
 "family": "CONF",
 "subfamily": "ADICION",
 "configID": "CONF_ADICION_xxxxx",
 "version": 5.x
}

```


## securityPolicy
Objecto pendiente de definir. Idealment és una Referencia a una securityPolicy que defineix qui pot accedir a cada permís a nivell d'aplicació i a nivell de permisos de plataforma i per tant tindrà aquesta pinta.

```json

{
 "family": "CONF",
 "subfamily": "SECOBJ",
 "configID": "CONF_SECOBJ_XXXXXX",
 "vMajor": 5,
 "VMinor": "X"
}

```

Actualment el contingut d'una security policy en el multifamilia té aquesta pinta on per CADA ROL es defineixen els permisos d'aplicacions i d'expedient associats. Els permisos d'aplicació i d'expedient són fixos, una llista fixa de permisos que només Plataforma pot anar afegint. Podria ser simplement una taula de referencia de Permisos d'aplicació que mantingui Plataforma.

```json
	
"security": {
		"scopeGroups": [
			"senseAmbits"
		],
		"permisPerRol": {
			"instructor": [
				"edicio",
				"avisos",
				"tramitacio",
				"consulta"
			],
			"GECATSanc": [
				"consulta"
			],
			"tecnic": [
				"consulta"
			],
			"tramitadorSancions": [
				"edicio",
				"avisos",
				"tramitacio",
				"consulta"
			],
			"assessorJuridicRecursos": [
				"edicio",
				"avisos",
				"tramitacio",
				"consulta"
			],
			"consulta": [
				"edicio",
				"avisos",
				"consulta"
			],
			"REXtotalS": [
				"crearExpedient",
				"auditoria",
				"assignacioAmbitsExpedient",
				"assignacioUsuarisExpedient",
				"canviarModeTramitacioExpedient",
				"vistaTramitacio",
				"vistaInformacional",
				"edicioInformacional",
				"activitatsRellanzar",
				"activitatsReiniciar",
				"menuTramitacio"
			],
			"REXcreacioS": [
				"crearExpedient"
			],
			"auditoriaS": [
				"auditoria"
			],
			"REXaccionsS": [
				"assignacioAmbitsExpedient",
				"assignacioUsuarisExpedient",
				"canviarModeTramitacioExpedient"
			],
			"REXtramitacioS": [
				"vistaTramitacio"
			],
			"REXinformacionalS": [
				"vistaInformacional"
			],
			"REXedicionInformacionalS": [
				"edicioInformacional"
			],
			"REXreintentarS": [
				"activitatsRellanzar",
				"activitatsReiniciar"
			],
			"REXmenutramitacioS": [
				"menuTramitacio"
			],
			"GECATSans": [
				"vistaTramitacio",
				"vistaInformacional"
			]
		},
		"rolsPerPermis": {
			"consulta": [
				"GECATSanc",
				"instructor",
				"tramitadorSancions",
				"assessorJuridicRecursos",
				"consulta"
			],
			"tramitacio": [
				"instructor",
				"tramitadorSancions",
				"assessorJuridicRecursos"
			],
			"edicio": [
				"instructor",
				"tramitadorSancions",
				"assessorJuridicRecursos",
				"consulta"
			],
			"avisos": [
				"instructor",
				"tramitadorSancions",
				"assessorJuridicRecursos",
				"consulta"
			],
			"crearExpedient": [
				"REXtotalS",
				"REXcreacioS"
			],
			"auditoria": [
				"REXtotalS",
				"auditoriaS"
			],
			"assignacioAmbitsExpedient": [
				"REXtotalS",
				"REXaccionsS"
			],
			"assignacioUsuarisExpedient": [
				"REXtotalS",
				"REXaccionsS"
			],
			"canviarModeTramitacioExpedient": [
				"REXtotalS",
				"REXaccionsS"
			],
			"vistaTramitacio": [
				"REXtotalS",
				"REXtramitacioS",
				"GECATSans"
			],
			"vistaInformacional": [
				"REXtotalS",
				"REXinformacionalS",
				"GECATSans"
			],
			"edicioInformacional": [
				"REXtotalS",
				"REXedicionInformacionalS"
			],
			"activitatsRellanzar": [
				"REXtotalS",
				"REXreintentarS"
			],
			"activitatsReiniciar": [
				"REXtotalS",
				"REXreintentarS"
			],
			"menuTramitacio": [
				"REXtotalS",
				"REXmenutramitacioS"
			]
		}
	},


```

## "customitzacions" : {}
Aquestes són les customitzacions lligades a Workflow. Es podrà identificar la TASCA sobre la que es farà la customització podent modificar la CONFIGURACIÓ o la seguretat lligada a aquella tasca concreta. Idealment no hi hauria d'haver moltes customitzacions i caldria que si es detecten moltes customitzacions el millor seria fer una còpia del flux i gestionar-ne un fluxe nou. 

Proposta, les customitzacions no són un catàleg sinó que directament estan lligades a la subfamilia ja que veiem difícil tenir un catàleg de customitzacions base aprofitable per N subfamilies ja que si customitzes és que vols alguna cosa específica per la teva subfamilia.

En la pantalla, la majoria de camps excepte el taskName són opcionals. Caldrà veure si validem el taskName o és un string que l'hauran de posar bé i provar que funcioni. 


```json
{
  [
   "taskName" : "name únic de la tasca en el flux sobre el que s'aplica la customització",
   "newLabel" : "Informat en cas de que es vulgui posar un nou label a la tasca",
   "type" : "element de la llista de types d'extensions --> Carpeta",
   "subtype" : "element de la llista de subtypes d'extensions ---> Requeriment doc"
   "auto" : "AUTO/MANUAL - informat si es vol modificar l'automatisme",
   "multiple": true/false - Indica si la tasca es o no multiple si l'extensió ho permet,
   "opcional" : true/false - Indica si la tasca es obligatoria o opcional,
   "revisar si hi ha més atributs susceptibles de customitzar":"",
  
   "customTaskPoliciee" : {
                         "family": "CONF", --> fix
                         "subfamily": "SECTSK", --> fix
                         "configID": "CONF_SECTSK_XXXXXX",
                         "vMajor": 5,
                         "VMinor": "X"
                    },

  "customConfig" : {
                         "family": "CONF", --> fix
                         "subfamily": "FORMSS, o carpeta, o el que sigui l'activitat a configurar", 
                         "configID": "CONF_?????_XXXXXX",
                         "vMajor": 5,
                         "VMinor": "X"
                    },
   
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

##   Capçalera llista expedients

Són els atributs que apareixen aquí en la capçalera de la llista d'expedients i que són configurable per cada subfamilia.

![image](https://github.com/user-attachments/assets/469ebe06-4aa8-42d4-af31-036e6a754e33)

Crearem un catàleg per definir aquestes capçaleres per tal de que puguin ser comuns a un subconjunt de subfamilies.

```json

{
  "family": "CONF",
  "subfamily": "TBLSCH",
  "functionalId": "CONF_TBLSCH_00024",
  "version": 5.x
 }

```

##   Capçalera expedient - "header" {}

Són els atributs que apareixen aquí en la capçalera i que cada subfamília pot configurar.

![image](https://github.com/user-attachments/assets/861f66e7-a344-4994-ba9e-87be56fdac67)

```json

"commonData" : [
				{
					"label": null,
					"name": "functionalId",
					"type": "list",
                                        "referenceData" : "en cas de tipus llista ens cal saber la llista de referencia per treure el value i no la key
					"format": null
				},
				{
					"label": null,
					"name": "name",
					"type": "text",
					"format": null
				},
				{
					"label": "Estat",
					"name": "status",
					"type": "text",
					"format": null
				},
				{
					"label": "Data de creació",
					"name": "createdAt",
					"type": "date",
					"format": "dd/MM/yyyy"
				}
			]
		}

```  
## Gestió de parts interessades 

<img width="978" height="584" alt="image" src="https://github.com/user-attachments/assets/1e686455-7f2b-4b5a-80b7-802eb8182f71" />



## Gestió documental (dins de config
Conjunt d'atributs que aplica només en el cas dels objectes de tipus expedient.
Tenim tres taules de referencia, la de productors, la de òrgans i la dels codis de classificació.
Codi Productor: https://[analisi.transparenciacatalunya.cat/resource/abb9-zcju.json](https://analisi.transparenciacatalunya.cat/resource/abb9-zcju.json)

Codi organ (agencyID): ??

```json
{   
    "gestioDocumental": {

        "producerId": "PRE",
        "agencyId": "6",
        "classificationCode": "Codi de la serie documental",
        "numDiesArxivat": 30,
        "codiDirCorp": "1DPED000 codi del departament que s'usa per les crides a PICA de diferents serveis",
        "anysEspaiDoc": 10
  }

----> Afegir el temps de caducitat espaiDOC i el codiOrganismePICA per consums PICA a aplicar a tot els serveis.
}

```
## Exemple de JSON

Aquí tens un exemple de JSON estructurat per saber com funciona aquesta part:

