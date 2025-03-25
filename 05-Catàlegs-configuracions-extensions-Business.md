# Introducció

Quan es crea una nova extensió s'ha de crear un nou catàleg per permetre donar d'alta les instancies de configuracions que admet l'extensió per les diferents operacions que posa a disposició l'activitat.

Per tant, caldrà crear el METAMODEL de la subfamila de configuració de les noves extensions que es vagin definint. Aquest catàleg és un contracte que gestiona l'extensió i l'extensió n'és el propietari i per tant qui el pot modificar en tot moment.

El flux que se sol configurar per tot nou catàleg d'extension és el flux Base senzill de configuració que té aquesta definició amb una tasca de dades genèriques i una pantalla de dades específiques que en paral·lel es pot anar modificant mentre es passa a PROVES.

![image](https://github.com/user-attachments/assets/2342c589-4807-467c-a596-a763af9da698)


## Cicle de vida d'un catàleg

Els Estat funcionals dels catàlegs tan a nivell de creació com de canvis de versions són :

* En curs ---> El catàleg està en el procés de creació i no volem que es vegi per a ser usat. No existeix a PRODUCCIÓ.
* En proves (Publicat PRE) ---> El catàleg és accessible a PRE per a proves però no s'ha desplegat a PRO. 
* Descartat ----> El catàleg s'ha descartat i no és accessible per ser usat. No ha arribat a PRODUCCIÓ.
* Publicat --> S'ha enviat a Producció per a que sigui usat.
* Descatalogat ---> S'ha enviat a PRODUCCIÓ per a que aparegui descatalogat.

Com els catàlegs treballen amb versions hi ha una dada genèrica que indica si la versió és l'actual o no (isCurrent: true/false).

Recordatori estats tècnics que apliquen a tots els objectes:

* Actiu ---> L'objecte és visible en les cerques.
* Arxivat ---> L'objecte s'arxiva i no és visible en les cerques habituals...hauria d'arrastrar totes les versions si n'hi ha i el procés hauria d'acabar en un ESBORRAT físic de l'objecte.

NOTA IMPORTANT: els fluxes de catàlegs corporatius tenen en compte aquests estats en el flux. És important que si no s'usen els fluxos corporatius qui dissenyi aquests fluxes tingui en compte els estats pels quals el sistema actua sobre uns estats concrets.

A continuació mostrem els diferents catàlegs existents i les dades que ens caldrà definir en una o més pantalles del formsIO

# Catàleg extensió Notificacions

El model de dades associat a les notificions té dades lligades a la subfamilia i dades lligades a la tasca:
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
    "entity": "acordInici$notificacio",
    "daysExpiration": "10",
    "acivitySubtype": "notificacio",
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

```

Notificacions amb configuració DOGC i AUTOMATISMES

```json
{
    "codLoteEnvio": "INTANUNCI",
    "dataLote1": "{infractor$00001$numIdentificacio}",
    "dataLote2": "{acordInici$dataAcordIniciLectura}",
    "dataLote3": "Acord iniciació",
    "dataLote4": "Acuerdo iniciación",
    "entity": "pagament$notificacioCartaPagamentAutoliquidacio",
    "daysExpiration": "10",
    "acivitySubtype": "notificacio",
    "requiredNe": false,
    "pe": false,
    "peExpedient": false,
    "docTypeEvidencia": 53,
    "roles": [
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


# Catàleg extensió Carpeta

# Catàleg extensió Pagaments

## Exemple Configuració lligat a tasca

```json
{
 {
      "config": {
        "phase": "A",
        "amountProposed": [
          "importTotalProposat",
          "importTotalProposatReconeixement",
          "importTotalProposatAvancat",
          "importTotalProposatReconeixementiAvancat"
        ],
        "subject": "Pagament amb reducció",
        "origin": [
          "SANCIO"
        ],
        "subPhase": "AA",
        "description": "",
        "amountRequired": "importTotalRequerit",
        "codIngres": {
          "campoReferencia": "materiaSancionadoraCabecera",
          "valorCalculado": {
            "Incendis": "0"
          }
        },
        "notificationSearchPath": "pagament",
        "paymentType": "C",
        "fullAutoCommit": true,
        "sendRequeriment": true,
        "denominacio": "Pagament autoliquidació no domiciliat",
        "notification": "pagament$notificacioCartaPagamentAutoliquidacio",
        "relateNotificationLocked": false,
        "term": 10,
        "relateNotification": true,
        "entity": "pagament"
      },
      "avisos": [
        {
          "tipus": "Conciliació",
          "descripcio": "La conciliació del pagament ens indica que el seu estat és %s",
          "esdeveniment": "Recepció d'un estat final des de GIDECAT"
        }
      ]  
}


```
## Configuració lligada a Tasca tipus Anulació pagament


```json

{
      "name": "anulacioPagament",
      "title": "Anul-lació del pagament",
      "description": "Anul-lació del pagament",
      "type": "Activity",
      "config": {
        "phase": "L",
        "subject": "S’adjunta el document per a poder realitzar el pagament de la sanció de l’expedient sancionador Interior $codExpedient",
        "origin": [
          "SANCIO"
        ],
        "subPhase": "LRESOLUCIO",
        "description": "",
        "codIngres": {
          "campoReferencia": "materiaSancionadoraCabecera",
          "valorCalculado": {
            "Protecció de la seguretat ciutadana": "0"
          }
        },
        "paymentType": "C",
        "fullAutoCommit": true,
        "denominacio": "Pagament liquidació a l'anul·lació",
        "notification": "pagament$notificacioResolucio",
        "retriesNumber": 3,
        "term": 90,
        "entity": "infraccio"
      },
      "grade": "required",
      "activityType": "anulacioPagament",
      "idActivitiesAnular": [
        {
          "$numberLong": "50"
        }
      ]
    }
  ],

```



## Configuració comú

```json
  "gsitConfig": {
    "petitioner": "1DPAG000",
    "procedure": "AGRS06",
    "version": "202301",
    "modality": "SANC"
  },
  "gidecatConfig": [
    {
      "_id": 0,
      "codeATC": "9117",
      "incomeConcept": "39003680",
      "functionalScope": "050",
      "territorialScope": "CAT",
      "conceptDesc": "Sanció IF/IN Incendis forestals",
      "functionalScopeDesc": "Secretaria general",
      "territorialScopeDesc": "Catalunya",
    }
  

```
# Catàleg extensió Despesa

# Catàleg extensió Gestió Documents i integració ARESTA

# Catàleg extensió 