### Catàleg Família
### Catàleg Workflows (Menú Tramitació)
### Catàleg Menú Informacional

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
				1004,
				1005,
				1014,
				1006,
				1007,
				1008,
				1100,
				1101,
				1102,
				1103,
				1104,
				1105,
				1106,
				1015,
				1011,
				1012,
				1013,
				1016,
				1017,
				1018,
				1019,
				1020,
				1021,
				1022,
				1023,
				1024,
				1025,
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
								"attributeId": 607,
								"name": "infractor",
								"position": 99,
								"size": "s"
							},
							{
								"attributeId": 608,
								"name": "denunciant",
								"position": 100,
								"size": "s"
							},
							{
								"attributeId": 6007,
								"name": "inspector",
								"position": 101,
								"size": "s"
							},
							{
								"attributeId": 6008,
								"name": "altresinteressats",
								"position": 102,
								"size": "s"
							},
							{
								"attributeId": 577,
								"name": "rol",
								"label": "Rol",
								"component": "select",
								"size": "s",
								"position": 1,
								"disabled": false
							},
							{
								"attributeId": 579,
								"name": "esReincident",
								"label": "Reincident",
								"component": "boolean",
								"size": "s",
								"position": 2,
								"disabled": false
							},
							{
								"attributeId": 5790,
								"name": "esTambePersonaDenunciant",
								"label": "Es també persona denunciant",
								"component": "boolean",
								"size": "s",
								"position": 3,
								"disabled": false
							},
							{
								"attributeId": 580,
								"name": "tipusPersona",
								"label": "Tipus persona",
								"component": "select",
								"size": "s",
								"position": 4,
								"disabled": false
							},
							{
								"attributeId": 581,
								"name": "raoSocial",
								"label": "Raó social",
								"component": "input",
								"size": "m",
								"position": 5,
								"disabled": false
							},
							{
								"attributeId": 5810,
								"name": "establiment",
								"label": "Establiment",
								"component": "input",
								"size": "m",
								"position": 6,
								"disabled": false
							},
							{
								"attributeId": 582,
								"name": "nom",
								"label": "Nom",
								"component": "input",
								"size": "m",
								"position": 7,
								"disabled": false
							},
							{
								"attributeId": 583,
								"name": "primerCognom",
								"label": "Primer cognom",
								"component": "input",
								"size": "m",
								"position": 8,
								"disabled": false
							},
							{
								"attributeId": 584,
								"name": "segonCognom",
								"label": "Segon cognom",
								"component": "input",
								"size": "m",
								"position": 9,
								"disabled": false
							},
							{
								"attributeId": 585,
								"name": "paisDocument",
								"label": "País document",
								"component": "select",
								"size": "s",
								"position": 14,
								"saveObject": true,
								"disabled": false
							},
							{
								"attributeId": 586,
								"name": "tipusDocument",
								"label": "Tipus document",
								"component": "select",
								"size": "m",
								"position": 10,
								"saveObject": true,
								"disabled": false
							},
							{
								"attributeId": 587,
								"name": "tipusDocumentJuridic",
								"label": "Tipus document",
								"component": "select",
								"size": "m",
								"position": 11,
								"disabled": false
							},
							{
								"attributeId": 588,
								"name": "numIdentificacioNIF",
								"label": "Núm. identificació",
								"component": "identityDocument",
								"size": "m",
								"position": 12,
								"disabled": false
							},
							{
								"attributeId": 589,
								"name": "numIdentificacio",
								"label": "Núm. identificació",
								"component": "input",
								"size": "m",
								"position": 13,
								"disabled": false
							},
							{
								"attributeId": 619,
								"name": "numIdentificacioCIF",
								"label": "Núm. Identificació",
								"component": "input",
								"size": "m",
								"position": 13,
								"disabled": false
							},
							{
								"attributeId": 620,
								"name": "numIdentificacioJuridico",
								"label": "Núm. Identificació",
								"component": "input",
								"size": "m",
								"position": 13,
								"disabled": false
							},
							{
								"attributeId": 622,
								"name": "genere",
								"label": "Gènere",
								"component": "select",
								"size": "s",
								"position": 15,
								"saveObject": true,
								"disabled": false
							},
							{
								"attributeId": 591,
								"name": "preferenciaElectronica",
								"label": "Obligació electrònica del procés",
								"component": "boolean",
								"size": "s",
								"position": 16,
								"disabled": true
							},
							{
								"attributeId": 5910,
								"name": "preferenciaElectronicaExpedient",
								"label": "Preferència/obligació electrònica de la persona",
								"component": "boolean",
								"size": "s",
								"position": 17,
								"disabled": false
							},
							{
								"attributeId": 590,
								"name": "email",
								"label": "E-mail",
								"component": "mask",
								"size": "m",
								"position": 18,
								"disabled": false
							},
							{
								"attributeId": 5900,
								"name": "emailJuridic",
								"label": "E-mail",
								"component": "mask",
								"size": "m",
								"position": 18,
								"disabled": false
							},
							{
								"attributeId": 624,
								"name": "volRebreMail",
								"label": "Vol rebre E-mail",
								"component": "boolean",
								"size": "s",
								"position": 19,
								"disabled": false
							},
							{
								"attributeId": 625,
								"name": "telefon1",
								"label": "Telèfon",
								"component": "input",
								"size": "s",
								"position": 20,
								"disabled": false
							},
							{
								"attributeId": 626,
								"name": "volRebreSMS",
								"label": "Vol rebre SMS",
								"component": "boolean",
								"size": "s",
								"position": 21,
								"disabled": false
							},
							{
								"attributeId": 623,
								"name": "idioma",
								"label": "Idioma",
								"component": "select",
								"size": "s",
								"position": 22,
								"disabled": false
							},
							{
								"attributeId": 609,
								"name": "isRepresentant",
								"label": "Disposa de Representat jurídic",
								"component": "boolean",
								"size": "s",
								"position": 23,
								"disabled": false
							},
							{
								"attributeId": 621,
								"name": "tip",
								"label": "TIP",
								"component": "input",
								"size": "m",
								"position": 24,
								"disabled": false
							},
							{
								"attributeId": 610,
								"name": "representant",
								"label": "Representant",
								"description": "Dades del representant",
								"component": "section",
								"size": "l",
								"position": 27,
								"disabled": false
							},
							{
								"attributeId": 611,
								"name": "representant$nom",
								"label": "Nom",
								"component": "input",
								"size": "m",
								"position": 28,
								"disabled": false
							},
							{
								"attributeId": 612,
								"name": "representant$primerCognom",
								"label": "Primer cognom",
								"component": "input",
								"size": "m",
								"position": 29,
								"disabled": false
							},
							{
								"attributeId": 613,
								"name": "representant$segonCognom",
								"label": "Segon cognom",
								"component": "input",
								"size": "m",
								"position": 30,
								"disabled": false
							},
							{
								"attributeId": 614,
								"name": "representant$tipusDocument",
								"label": "Tipus document",
								"component": "select",
								"size": "m",
								"position": 31,
								"disabled": false
							},
							{
								"attributeId": 615,
								"name": "representant$numIdentificacioNIF",
								"label": "Núm. identificació",
								"component": "identityDocument",
								"size": "m",
								"position": 32,
								"disabled": false
							},
							{
								"attributeId": 616,
								"name": "representant$numIdentificacio",
								"label": "Núm. identificació",
								"size": "m",
								"component": "input",
								"position": 33,
								"disabled": false
							},
							{
								"attributeId": 6160,
								"name": "representant$genere",
								"label": "Gènere",
								"component": "select",
								"size": "s",
								"position": 34,
								"disabled": false
							},
							{
								"attributeId": 617,
								"name": "representant$email",
								"label": "E-mail",
								"size": "m",
								"component": "mask",
								"position": 35,
								"disabled": false
							},
							{
								"attributeId": 618,
								"name": "representant$telefon",
								"label": "Telèfon",
								"size": "s",
								"component": "input",
								"position": 36,
								"disabled": false
							},
							{
								"attributeId": 628,
								"name": "representant$rolAcreditacio",
								"label": "Rol acreditació",
								"component": "select",
								"size": "s",
								"position": 37,
								"disabled": false
							},
							{
								"attributeId": 592,
								"name": "adreca",
								"label": "Adreça",
								"component": "section",
								"description": "Adreça part interessada",
								"size": "l",
								"position": 26,
								"disabled": false
							},
							{
								"attributeId": 593,
								"name": "adreca$tipusVia",
								"label": "Tipus de via",
								"component": "select",
								"size": "s",
								"position": 38,
								"saveObject": true,
								"disabled": false
							},
							{
								"attributeId": 594,
								"name": "adreca$nomVia",
								"label": "Nom de via",
								"component": "input",
								"size": "l",
								"position": 39,
								"disabled": false
							},
							{
								"attributeId": 595,
								"name": "adreca$numeroVia",
								"label": "Número via / PK",
								"component": "input",
								"size": "s",
								"position": 40,
								"disabled": false
							},
							{
								"attributeId": 600,
								"name": "adreca$poligonIndustrial",
								"label": "Polígon industrial",
								"component": "input",
								"size": "m",
								"position": 41,
								"disabled": false
							},
							{
								"attributeId": 601,
								"name": "adreca$nau",
								"label": "Nau",
								"component": "input",
								"size": "s",
								"position": 42,
								"disabled": false
							},
							{
								"attributeId": 596,
								"name": "adreca$bloc",
								"label": "Bloc",
								"component": "input",
								"size": "m",
								"position": 43,
								"disabled": false
							},
							{
								"attributeId": 597,
								"name": "adreca$escala",
								"label": "Escala",
								"component": "input",
								"size": "s",
								"position": 44,
								"disabled": false
							},
							{
								"attributeId": 598,
								"name": "adreca$pis",
								"label": "Pis",
								"component": "input",
								"size": "s",
								"position": 45,
								"disabled": false
							},
							{
								"attributeId": 599,
								"name": "adreca$porta",
								"label": "Porta",
								"component": "input",
								"size": "s",
								"position": 46,
								"disabled": false
							},
							{
								"attributeId": 602,
								"name": "adreca$codiPostal",
								"label": "Codi Postal",
								"component": "input",
								"size": "s",
								"position": 47,
								"disabled": false
							},
							{
								"attributeId": 603,
								"name": "adreca$provincia",
								"label": "Província",
								"component": "select",
								"size": "m",
								"position": 48,
								"saveObject": true,
								"disabled": false
							},
							{
								"attributeId": 604,
								"name": "adreca$municipi",
								"label": "Municipi",
								"component": "select",
								"size": "m",
								"position": 49,
								"saveObject": true,
								"disabled": false
							},
							{
								"attributeId": 605,
								"name": "adreca$pais",
								"label": "País",
								"component": "select",
								"size": "m",
								"position": 50,
								"saveObject": true,
								"disabled": false
							},
							{
								"attributeId": 606,
								"name": "adreca$observacions",
								"label": "Dades complementàries adreça",
								"component": "input",
								"size": "l",
								"position": 51,
								"disabled": false
							},
							{
								"attributeId": 905,
								"name": "adreca$observacionsCaratula",
								"label": "Dades complementàries caràtula impressió",
								"component": "input",
								"size": "l",
								"position": 52,
								"disabled": false
							},
							{
								"attributeId": 627,
								"name": "observacionsAdreca",
								"label": "Observacions",
								"component": "textarea",
								"size": "l",
								"position": 53,
								"disabled": false
							}
						]
					}
				]
			},
			"security": {
				"activitySecurity": {
					"permisPerRol": {
						"interiorOficina": [
							"auditoria",
							"consulta"
						],
						"instructorSSTT": [
							"edicio",
							"tramitacio",
							"consulta"
						],
						"GECATSans": [
							"consulta"
						],
						"instructor": [
							"edicio",
							"tramitacio",
							"auditoria",
							"consulta"
						],
						"tramitadorSancions": [
							"edicio",
							"tramitacio",
							"auditoria",
							"consulta"
						],
						"assessorJuridicRecursos": [
							"edicio",
							"tramitacio",
							"consulta"
						],
						"supervisor": [
							"auditoria",
							"consulta"
						]
					},
					"rolsPerPermis": {
						"edicio": [
							"instructorSSTT",
							"instructor",
							"tramitadorSancions",
							"assessorJuridicRecursos"
						],
						"tramitacio": [
							"instructorSSTT",
							"instructor",
							"tramitadorSancions",
							"assessorJuridicRecursos"
						],
						"auditoria": [
							"interiorOficina",
							"instructor",
							"tramitadorSancions",
							"supervisor"
						],
						"consulta": [
							"interiorOficina",
							"instructorSSTT",
							"GECATSans",
							"instructor",
							"tramitadorSancions",
							"assessorJuridicRecursos",
							"supervisor"
						]
					}
				},
				"permisPerRol": {
					"instructorSSTT": [
						"edicio",
						"tramitacio",
						"consulta"
					],
					"interiorOficina": [
						"auditoria",
						"consulta"
					],
					"instructor": [
						"edicio",
						"tramitacio",
						"auditoria",
						"consulta"
					],
					"GECATSans": [
						"consulta"
					],
					"assessorJuridicRecursos": [
						"edicio",
						"tramitacio",
						"consulta"
					],
					"tramitadorSancions": [
						"edicio",
						"tramitacio",
						"auditoria",
						"consulta"
					],
					"supervisor": [
						"auditoria",
						"consulta"
					]
				},
				"rolsPerPermis": {
					"edicio": [
						"instructorSSTT",
						"instructor",
						"assessorJuridicRecursos",
						"tramitadorSancions"
					],
					"tramitacio": [
						"instructorSSTT",
						"instructor",
						"assessorJuridicRecursos",
						"tramitadorSancions"
					],
					"auditoria": [
						"interiorOficina",
						"instructor",
						"tramitadorSancions",
						"supervisor"
					],
					"consulta": [
						"instructorSSTT",
						"interiorOficina",
						"instructor",
						"GECATSans",
						"assessorJuridicRecursos",
						"tramitadorSancions",
						"supervisor"
					]
				}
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
