### Catàleg Família
### Catàleg Workflows (Menú Tramitació)
### Catàleg Menú Informacional

Actualment el flux informacional és com un flux de tramitació format per activitats de gestió de dades.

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
