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

Bàsicamwnr és un enllaç al logicApp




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
### Catàleg agrupació rols
### Catàleg Policy seguretat accés instancies subfamilia

Una Policy de seguretat és la dupla ROL de la subfamilia i el permís que té. Caldrà per tant lligar la taula de ROLS anterior i la taula d'àmbits
![image](https://github.com/user-attachments/assets/05c24374-bb4c-45cf-9c24-cb1ccc33c2dd)

El data del objecte security policies conté una llista de rols i la seva agrupació i permisos i la seva agrupació.

```json
{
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
			]
     }
}
```
### Catàleg Lots
### Catàleg search (cerca avançada)
### Catàleg searchsimple (cerca simple)
### Catàleg Customitzacions
### Catàleg Altres Extensions (dades genèriques no lligades a Tasques)?? 

# Catàleg Família

# Catàleg Workflows (Menú Tramitació)

# Catàleg Menú Informacional

# Catàleg Menú Activitats addicionals

# Catàleg Vistes

# Catàleg Agrupació àmbits

# Catàleg agrupació rols

# Catàleg Policy seguretat accés instancies subfamilia

# Catàleg Lots

#Catàleg Customitzacions
