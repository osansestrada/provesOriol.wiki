# Introducció
L'objectiu d'aquest document no és definir funcionalment l'extensió de Notificacions sinó tan sols proporcionar les capacitats de configuració de que disposaren en el catàleg de configuracions de notificacions.

El model de dades de la configuració de les notificions té dades lligades a la subfamilia i dades lligades a la tasca:
![image](https://github.com/user-attachments/assets/a72242aa-a0ff-451f-a2b0-55c4a08acbd7)


## 1 Configuració genèrica

No lligada a tasca concreta i que usen totes les notificacions del tràmit. No tenim capacitat per tal de que dins d'un tràmit s'usi ara mateix diferents configuracions genèriques.

//Cal decidir on posem aquesta config, com part de la configuració de la subfamilia o com un catàleg de configuracions. Per mi, millor dins de la subfamilia ja que actualment és així. En un futur, potser serà necessari que un tasca de Notificació es pugui lligar a una configuració base diferents (SAIPs).


```json
{
   "gsConfig": {
		"electronicNotification": false,
		"titol": "Procediment sancionador en matèria de qualitat agroalimentària",
		"assumpte": "Sortida de documents tràmit AGRS01",
		"codiOrgan": "AGR",
		"codiBo": "TDS",
		"centreProcedencia": "79435",
		"oficinaSortida": "9015",
		"oficinaRegistre": "9042",
		"senderDelegationName": "Departament d'Acció Climàtica, Alimentació i Agenda Rural",
		"senderDelegationAddress": "Gran Via de les Corts Catalanes, 612-614 08007 Barcelona",
		"daysLayout": 30,
		"senderName": "Oficina Central",
		"returnAddress": "Passeig de la Zona Franca, 46",
		"sendingCountryCode": "ES"
	}

}
```
## 2 Catàleg Configuració lligada a tasca

Aquesta configuració no és depenent de tràmit en qüestió i és normal que una mateixa configuració pugui ser aprofitada de manera comú per diferents subfamilies que solen estar acoblades a procediment i a nivell de dades de negoci tot i que els documents a escollir podrien ser diferents.

```json
{

 "data":
  "subtype": "notificacio",
  "config":
   {
    "entity": "acordInici$notificacio",
    "daysExpiration": "10",
    "requiredNe": false,
    "pe": false,
    "peExpedient": false,
    "docTypeEvidencia": 53, ---> Transformar a codi de catàleg TDxx-xxx-xxx
    "documents": [
      19, ----> Transformar a name de l'atribut tipus per exemple resolucio@doc
      29,
      73
    ],
    "roles": [
      "Infractor", ----> transformar a name de l'atribut persona i no com ara que és un LABEL i ens cal una taula de transformació.
      "Denunciant"
    ],
    "notificationPath": "denunciant$notificacio",
    "multiple": true,
    "title": [
      {
        "language": 0,
        "text": "Notificació de l'Acord d'Inici d'un procediment sancionador (qualitat agroalimentària/vinícola)"
      },
      {
        "language": 1,
        "text": "Notificació de l'Acord d'Inici d'un procediment sancionador (qualitat agroalimentària/vinícola)"
      },
      {
        "language": 2,
        "text": "Notificación Acuerdo de Inicio de un procedimiento sancionador (calidad agroalimentaria/vinícola)"
      },
      {
        "language": 3,
        "text": "Notification en électronique de l'accord d'initiation"
      },
      {
        "language": 4,
        "text": "Notification at electronics of the chord of initiation"
      }
    ],
    "message": [
      {
        "language": 0,
        "text": "Us comuniquem que teniu a la vostra disposició una notificació electrònica d'un procediment sancionador en matèria de qualitat agroalimentària/vinícola. Disposeu de 10 dies per accedir al seu contingut. Transcorregut aquest termini sense haver accedit a la notificació, aquesta s’entendrà com a rebutjada."
      },
      {
        "language": 1,
        "text": "Us comuniquem que teniu a la vostra disposició una notificació electrònica d'un procediment sancionador en matèria de qualitat agroalimentària/vinícola. Disposeu de 10 dies per accedir al seu contingut. Transcorregut aquest termini sense haver accedit a la notificació, aquesta s’entendrà com a rebutjada."
      },
      {
        "language": 2,
        "text": "Le comunicamos que tiene a su disposición una notificación electrónica de un expediente sancionador en materia de calidad agroalimenaria/vinícola. Dispone de 10 días para acceder a su contenido. Transcurrido este plazo sin haber accedido a la notificación, ésta se entenderá como rechazada."
      },
      {
        "language": 3,
        "text": "Vous communiquons qu'il s'est initié la procédure répressive..."
      },
      {
        "language": 4,
        "text": "We communicate you that it has inducted the penalising procedure.."
      }
    ],
    "fullAutoCommit": true
  }

}
```

Notificacions amb configuració DOGC i AUTOMATISMES

```json
{
 "data" 
 {

  "subtype": "notificacio",
  "config":
   {
    "codLoteEnvio": "INTANUNCI",
    "dataLote1": "{infractor$00001$numIdentificacio}",
    "dataLote2": "{acordInici$dataAcordIniciLectura}",
    "dataLote3": "Acord iniciació",
    "dataLote4": "Acuerdo iniciación",
    "entity": "pagament$notificacioCartaPagamentAutoliquidacio",
    "daysExpiration": "10",
    "acivitySubtype": "notificacio", //Se quita de aquí y se mete como subtype fuera del config.
    "requiredNe": false, //obsolet
    "pe": false,         //obsolet
    "peExpedient": false, //obsolet
    "docTypeEvidencia": 53, //Passa a string tipus TDXX-XXX-XXX, saber quin serà.
    "roles": [              //Revisar con ORIOL cuando se implemente la lógica de ir a buscar los datos
      "Infractor",
      "Denunciant"
    ],
    "notificationPath": "denunciant$notificacio",
    "multiple": true,
    "sendTo": "infractor$00001",
    "autoDocuments": [
      {
        "mandatory": true,
        "docField": "documentOficiNotiAcordInici",
        "waitDoc": true,
        "main": true,
        "numRetries": 3,
        "secondsWaiting": 43200
      },
      {
        "mandatory": true,
        "docField": "acordInici$documentAdjuntAcordInici",
        "waitDoc": true,
        "main": false,
        "numRetries": 3,
        "secondsWaiting": 43200
      },
      {
        "mandatory": true,
        "docField": "pagament$infraccio$ingresAutoliquidacio$cartaPagament",
        "waitDoc": true,
        "main": false,
        "numRetries": 3,
        "secondsWaiting": 180
      },
      {
        "mandatory": "({sumatorioDanys} [>] n/0)?'true':'false'",
        "docField": "pagament$danys$ingresAutoliquidacio$cartaPagament",
        "waitDoc": "({sumatorioDanys} [>] n/0)?'true':'false'",
        "main": false,
        "numRetries": 3,
        "secondsWaiting": 180
      }
    ],
    "retriesNumber": 3,
    "title": [
      {
        "language": 0,
        "text": "Notificació d'Acord d'Inici d'un procediment sancionador de protecció de la seguretat ciutadana"
      },
      {
        "language": 1,
        "text": "Notificació d'Acord d'Inici d'un procediment sancionador de protecció de la seguretat ciutadana"
      },
      {
        "language": 2,
        "text": "Notificación Acuerdo Inicio de proc. sancionador de protección de la seguridad ciudadana"
      },
      {
        "language": 3,
        "text": "Notification en électronique de l'accord d'initiation"
      },
      {
        "language": 4,
        "text": "Notification at electronics of the chord of initiation"
      }
    ],
    "message": [
      {
        "language": 0,
        "text": "Us comuniquem que teniu a la vostra disposició una notificació electrònica d'un procediment sancionador en matèria de protecció de la seguretat ciutadana. Disposeu de 10 dies per accedir al seu contingut. Transcorregut aquest termini sense haver accedit a la notificació, aquesta s’entendrà com a rebutjada."
      },
      {
        "language": 1,
        "text": "Us comuniquem que teniu a la vostra disposició una notificació electrònica d'un procediment sancionador en matèria de protecció de la seguretat ciutadana. Disposeu de 10 dies per accedir al seu contingut. Transcorregut aquest termini sense haver accedit a la notificació, aquesta s’entendrà com a rebutjada."
      },
      {
        "language": 2,
        "text": "Le comunicamos que tiene a su disposición una notificación electrónica de un expediente sancionador en materia de protección de la seguridad ciudadana. Dispone de 10 días para acceder a su contenido. Transcurrido este plazo sin haber accedido a la notificación, ésta se entenderá como rechazada."
      },
      {
        "language": 3,
        "text": "Vous communiquons qu'il s'est initié la procédure répressive..."
      },
      {
        "language": 4,
        "text": "We communicate you that it has inducted the penalising procedure.."
      }
    ],
    "fullAutoCommit": true
  },

```
## 3 Configuració Lots publicació BOE o DOGC

Finalment, cal definir els LOTS. Aquests actualment estan lligats a la subfamilia: 

```json

{
	"lote": [
		{
			"title": "Lote Notificaciones Interior",
			"codigo": "INTANUNCI",
			"periodicity": "WEEKLY",
			"numMaxObjects": 1000,
			"templateId": 5,
			"statusNotifications": [],
			"mapFieldToData": [
				{
					"data0": "$notificació$id"
				},
				{
					"data1": "$notificació$codExpedient"
				},
				{
					"data2": "$config$dataLote1"
				},
				{
					"data3": "$config$dataLote2"
				},
				{
					"data4": "$config$dataLote3"
				},
				{
					"data5": "$config$dataLote4"
				},
				{
					"data6": "$notificació$validitat"
				}
			],
			"labelData": [
				{
					"data0": "Identificador"
				},
				{
					"data1": "Código expediente"
				},
				{
					"data2": "Nº Identificación"
				},
				{
					"data3": "Fecha"
				},
				{
					"data4": "Actividad (ca)"
				},
				{
					"data5": " Actividad (es)"
				},
				{
					"data6": "Indicador de Lliurament Correcte"
				}
			]
		}
	]
}
```
## A revisar

A la base de dades de configuracions de Notidicacions apareix dades de GSIT...esbrinar si són necessàries...en tot cas les hauria d'anar a buscar en algun altre punt.

![image](https://github.com/user-attachments/assets/097e4edc-863f-40a6-ae82-5b721cd89902)



