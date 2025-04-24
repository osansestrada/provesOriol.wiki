### Catàleg Família

Dins del catàleg de Familia necessitem definir bàsicament:

* El títol que volem que apareguin l'aplicació de la família
* Opcionalment podríem decidir si volem que aparegui o no els diferents menús de les extensions (menú càrrega/descàrrega, menú reinjeccions, menú lots...)
* Opcionalment podríem definir per defecte els Workflows que volem que apareguin a les subfamilies que es creïn sota aquesta família. o fins i tot restringir-ho.
* Opcionalment podem definir un menú informacional per defecte, un cercador per defecte, unes vistes per defecte, unes activitats addicionals per defecte, una policy de seguretat per defecte....es a dir una configuració de subfamilia per defecte que pugui simplificar la creació d'una subfamilia nova basada en aquesta.

dins del DATA hem de posar el configFamili ja que si tenim un únic catàleg general d'objectes els necessitem agrupar en entitats 

```json
{
  "data": {

          "configFamili" : {
                  "titol" : "El títol de la Familia que apareixerà a la capçalera",
                  "color" : "Color corporatiu de la familia amb la llista de colors possibles" 
                  "menuPrincipal" : [{ "extensio" : "codi de l'extensió",
                                       "titol" : "es el label que ha d'aparèixer",
                                       "path":  "es el path de la URL"
                                       },
                                     {}]

            }

}
```

### Catàleg Workflows (Menú Tramitació)

A nivell de dades és bàsicament un enllaç al logicApp. Aquesta tasca però no és de formIO ja que automàticament en la creació d'un catàleg de Workflows hi ha una tasca que crearà el workflow nou i generarà el endpoint automàticament i un cop acabat de disenyar i publicat guardarà el JSON de configuració a logicApp del flux.

```json
{
 "data" : {
            "endpoint":"https://logic-tmf-dev-002.azurewebsites.net:443/api/CONF_WORKFL_000000…",
            "logiAppFlux" : "esquema json del flux de la logicAPP"
          }
}
```



### Catàleg Menú Informacional

Actualment el menú informacional és com un flux de tramitació (veure sota) format per activitats de gestió de dades.
Caldrà definir el nou format d'Informacional que tindrà cada subfamilia.

Una idea seria que tinguessim agrupacions d'activitats de gestió de dades dins d'aquest workflow per tal de que es pugui crear un workflow d'aquestes agrupacions com les actuales Fases i activitats de tramitació. D'aquesta manera es podrien aprofitar la manera de pintar i configurar els workflows.

```json
{
  "informacional": [
		{
			"id": 1000,
			"name": "fluxeInitInformacional",
			"title": "FaseInitInformacional",
			"description": "fase inicial Informacional",
			"type": "Fluxe",
			"grade": "required",
			"children": [
				1001
			]
		},
		{
			"id": 1001,
			"name": "nodeGroupInicialInformacional",
			"title": "NodeGroupInicialInformacional",
			"description": "NodeGroupInicialInformacional",
			"type": "NodeGroup",
			"grade": "required",
			"parentId": [
				1000
			],
			"children": [
				1002,
				1003,
				1026
			]
		},
		{
			"id": 1002,
			"name": "partsInteressades",
			"title": "Gestió de parts interessades",
			"description": "Gestió de parts interessades",
			"type": "Activity",
			"activityType": "gestioDades",
			"grade": "required",
			"parentId": [
				12
			],
			"orderMenu": 101,
			"config": {
				"activitySubtype": "partsInteressades",
				"fullAutoCommit": true,
				"forms": [
					{
						"name": "dadesInfractor",
						"title": "Dades de la part interessada",
						"multiple": false,
						"description": "Dades de la part interessada",
						"position": 1,
						"typeComponent": "panel",
						"attributes": [
							
							{
								"attributeId": 905,
								"name": "adreca$observacionsCaratula",
								"label": "Dades complementàries caràtula impressió",
								"component": "input",
								"size": "l",
								"position": 52,
								"disabled": false
							}
						]
					}
				]
			},
			"security": {
				"activitySecurity": {
					"permisPerRol": {},
					"rolsPerPermis": {}
}
				
		}
}

```


### Catàleg Menú Activitats addicionals

Pendent definir.

### Catàleg Vistes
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


### Catàleg Agrupació àmbits

El catàleg d'àmbits ens serveix per definir una agrupació d'àmbits que usarà una o varies subfamilies. Treballarem amb agrupacions territorials comuns (Barcelona, lleida, tarragona, girona) així com agrupacions sectorials (oficines SOC, comissaries....). > 
IMPORTANT: el DATA definit és el mateix que usarem per definir les dades de referencia i així tenim una pantalla que reutilitzarem en diferents contextos.

FORMio ens imposa que per sota el DATA hi hem d'indicar un nom d'entitat. Com ens pot convenir que sigui comú a la resta d'entitats que usen l'estructura li direm "taulaValors"

La "validityStartDate" i la validityEndDate ens indiquen si l'àmbit està actiu o inactiu. El comportament a nivell de codi hauria de ser:

Pel cas de les pantalles en que escollim un valor, hauríem de poder escollir només aquells àmbits actius a dia d'avui mentre que en les cerques hauríem de poder cercar per qualsevol àmbit però visualment hauríem de saber que aquell àmbit està ja inactiu. Al igual que amb les dades que tinguin aquest àmbit escollit ens caldrà saber si es troba o no actiu visualment. Això aplicarà a totes les dades que usin aquesta estructura de dades. 

```json
"data" : { 

      "taulaValors" :

        [
         {
         "id": "Id tècnic seqüencial", 
         "key": "codiDescriptiu",
         "value": "descripció",
         "validityStartDate" : 1900-12-31T00:00:00.000+00:00,
         "validityEndDate" : 2100-12-31T00:00:00.000+00:00
         }
        ]
}
```

Per exemple: 

```json

"data" :

      "taulaValors" :

          [{"key": "tarragona",
         "value": "Tarragona",
         "validityStartDate" : 1900-12-31T00:00:00.000+00:00,
         "validityEndDateDate" : 2100-12-31T00:00:00.000+00:00},
         {"key": "lleida",
          "value": "Lleida",
          "validityStartDate" : 1900-12-31T00:00:00.000+00:00,
          "validityEndDateDate" : 2100-12-31T00:00:00.000+00:00}

}
```

**Punts en els que caldrà modificar codi**
Indicar que els àmbits s'usen a Seguretat i en d'altres punts de l'aplicació, aquests punts caldrà que vagin a buscar els àmbits associats a l'agrupació.

* A la gestió d'usuaris i grups s'usa els àmbits un cop escollida la subfamilia:

![image](https://github.com/user-attachments/assets/b2dafabf-81f6-4388-bdf0-07f4dc63d1db)

![image](https://github.com/user-attachments/assets/0902fd96-eb44-46ed-9897-b708aa9b2025)


* Accés a canviar àmbits dins d'un expedient:
![image](https://github.com/user-attachments/assets/7abde577-60c6-446b-831d-e6d2337cbf8d)


* Com es guarden els àmbits als expedients:
Actualment els àmbits es guarden així a nivell de l'expedient i es guarda també una dada que es diu: 
"ambitsRolConsultaFlat": "TG proves Base01·_senseAmbits_#arxiuGenerica#consultaGenerica#tramitadorGenerica#",


```json
{ "grupsAmbitsAssignats": [
        {
            "actiu": true,
            "name": "senseAmbits",
            "description": "Sense àmbit",
            "ambits": [
                {
                    "name": "senseAmbits",
                    "description": "Sense àmbit",
                    "type": "Territorial"
                }
            ],
            "created": "08/07/2024",
            "propagated": "08/07/2024"
        }
    ],

```

Això s'haurà de desfer per passar a guardar simplement:

```json
{ "scopes": [  
              {"key": "scope1",
               "value": "Scope numero 1"
              },
              {"key": "scope2",
               "value": "Scope numero 2"
              }
}

```


### Catàleg agrupació rols de procediment

El catàleg de l'agrupació dels ROLS de procediment ens serveix per definir els ROLS de procediment que usarà una o varies subfamilies. El fet que varies subfamilies puguin treballar amb la mateixa agrupació de ROLS ens permetrà centralitzar la gestió de permisos per exemple per families molt centralitzades com pot ser TG o Convenia.

IMPORTANT: el DATA definit és el mateix que usarem per definir les dades de referencia bàsiques i així tenim una pantalla que reutilitzarem en diferents contextos.

```json

"data" : { 

      "taulaValors" :

        [
         {"key": "tramitador",
         "value": "Tramitador",
         "validityStartDate" : 1900-12-31T00:00:00.000+00:00,
         "validityEndDate" : 2100-12-31T00:00:00.000+00:00
         }
        ]
}
```
**Punts en els que caldrà modificar codi**
Indicar que els rols s'usen a Seguretat i en d'altres punts de l'aplicació, aquests punts caldrà que vagin a buscar els àmbits associats a l'agrupació.

Hi ha una part dels rols d'aquesta llista que els traurem dels rols de procediment. L'altra part, els que comencen per REX són ROLS que hem creat per tothom i que no usem a nivell de procediment sinó dins dels expedients per accions com: "permís per assignar àmbits o usuaris", permís per passar a AUTO o Manual, permís per gestió massiva, etc

![image](https://github.com/user-attachments/assets/0ea93550-ba4b-4baa-8701-4591e1a199f2)

### Taula de Referencia simple

La taula de referencia simple és una taula que guarda l'estructura key/value

```json

"data" : { 

      "taulaValors" :

        [
         {"key": "dada1",
         "value": "Label dada 1",
         "validityStartDate" : 1900-12-31T00:00:00.000+00:00,
         "validityEndDate" : 2100-12-31T00:00:00.000+00:00
         }
        ]
}
```

### Taula de Referencia json

La taula de referencia json és una taula que guarda l'estructura key/value on value és un JSON amb dades
Parlar amb desenvolupament per si cal o no saber si és o no un JSON el VALUE.

```json

"data" : { 

      "taulaValors" :

        [
         {"key": "dada1",
         "value": {"dada" : "valor",
                   "l'estructura no la definim sinó que vindrà precarregada"},
         "validityStartDate" : 1900-12-31T00:00:00.000+00:00,
         "validityEndDate" : 2100-12-31T00:00:00.000+00:00
         }
        ]
}
```

### Taula de Referencia anidada (json o básica)

La taula de referencia anidada és una estructura key/Value però amb filtres. Serveix per casos com per exemple la llista de municipis es poden filtrar per provincies, comarques, etc.

Proposo una estructura amb fins a 10 nivells d'anidament. 

```json

"data" : { 

      "taulaValorsFiltre" :

        [
         {"key": "tarragona",
         "value": "Ciutat de Tarragona",
         "filter1": "tarragones",
         "filter2" : "catalunya",
         "filter3" : "espanya"
         "filter4": "",
         "filter4": "",
         "....." :"",
         "filter9!: "", 
         "validityStartDate" : 1900-12-31T00:00:00.000+00:00,
         "validityEndDate" : 2100-12-31T00:00:00.000+00:00
         }
        ]
}
```

### Permisos

Permisos serà una taula de referencia anidada
N'hi

```json

"data" : { 

      "taulaValors" :

        [
         {"key": "consulta",
         "value": "Consulta",
         "tipusPermis" : "Aplicació, objecte, extensió"
         "extensió" : "codi del catàleg de la configuració d'extensions" .....??? A revisar con Yanet.
         "validityStartDate" : 1900-12-31T00:00:00.000+00:00,
         "validityEndDate" : 2100-12-31T00:00:00.000+00:00
         }
        ]
}
```


### Catàleg Política seguretat d'Objecte
(permisos d'aplicació lligats al objecte)

IMPORTANTE: SOLO hay una única CONFIGURACIÓN FIJA: el CONF_SECOBJ_0000000 que aplica a TODOS LAS SUBFAMILIAS

LOS ROLES LIGADOS A OBJECTOS DE CATÁLOGO se han definido de manera centralizada y FIJA por lo que todos OBJECTO tendrá siempre la misma asociación a los roles ligados a OBJECTOS que son los que hemos prefijado como los ROLES "REX_"

Actualmente el sistema mezcla ambos roles pero esto no tiene sentido y hemos decido que el CONF_SECOBJ_000000 será CORPORATIVO quien lo defina en base a los ROLES de aplicación predefinidos 


```json
data: {
        "permisPerRol": {
			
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
			]
		},
		"rolsPerPermis": {
			
			"crearExpedient": [
				"REXtotalS",
				"REXcreacioS"
			],
			"auditoria": [
				"REXtotalS",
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
	}
}
```
NOTA: nota, revisar si falta algun permiso como CONSULTA i TRAMITACIÓN a este nivel.

### Catàleg Policy seguretat de tasques
(permisos d'extensions lligats a tasques)(CONF_SECTSK_XXXXXX)

El catàleg de policies de seguretat permet associar ROLS a permisos d'extensions que associarem a les tasques del workflow. L'usuari haurà d'escollir sobre una agrupació de ROLS que li aplica a la seva subfamilia, quins permisos tindran i que els lligarà a una tasca. Les policies poden ser compartides, per exemple en Tramitador genèric tindrà definit una única llista de rols i a tots ells els concedirà un conjunt de permisos d'extensions fix. Cada tràmit que faci servir la configuració del Tramitador genèric tindrà associada per defecte el mateix workflow  i la mateixa policy de seguretat.

![image](https://github.com/user-attachments/assets/d6af02c5-25ba-4695-8eec-56072c3821c3)


La pantalla de formIO que gestioni aquestes dades caldrà que acabi guardant dades d'aquest estil de sota. És important que aparegui primer el tipus de tasca associada (Forms, notificació, pagament....) ja que en funció del tipus de tasca podrà tenir uns permisos o uns altres. Al ser aquesta l'única pantalla per gestionar permisos d'aplicació en la pròpia configuració de la pantalla en FormIO podriem gestionar els enum de cada tipologia de dades. També es podria gestionar via una taula de referencia (Extensió/Acció/permís).

```json
data: {
        "rolsPerPermis": {
			"consulta": [
				"ROL1",
				"ROL2",
				"ROL3"
			],
			"tramitacio": [
				"ROL1",
				"ROL2"
			],
			"crearExpedient": [
				"ROL2"
			]
     },

     "permisperRol": {
			"ROL1": [
				"consulta",
				"tramitacio"
			],
                        "ROL2": [
				"consulta",
				"tramitacio",
                                "crearExpedient"
			],
                        "ROL3": [
				"consulta"
			],
}
```
NOTA: com els permisos d'aplicació són fixos no caldria una taula sinó simplement cada cop que calgui afegir un permís, afegir-ho al FORMIO de gestió d'aquests permisos amb els ROLS de la subfamilia.

### Catàleg Lots
### Catàleg search (cerca avançada)
### Catàleg searchsimple (cerca simple)
### Catàleg Customitzacions
### Catàleg Altres Extensions (dades genèriques no lligades a Tasques)?? 

