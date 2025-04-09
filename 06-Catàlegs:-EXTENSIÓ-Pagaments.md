# Introducció

L'extensió de Pagaments té una configuració bàsica que aplica a la subfamilia i una configuració a nivell de les diferents tasques que podria ser comú a N subfamilies.

Per tant l'esquema de relació és semblant a l'extensió de Notificacions
![image](https://github.com/user-attachments/assets/5dfd9fc1-6210-4530-a62e-10cc3f2e27a3)


# Configuració lligada a subfamília

```json
  "gidecatConfig": [
    {
      "_id": 0,
      "codeATC": "91X7",
      "incomeConcept": "39003XXX",
      "functionalScope": "47",
      "territorialScope": "CAT",
      "conceptDesc": "Sanció XXXXXX",
      "functionalScopeDesc": "Ramaderia",
      "territorialScopeDesc": "Catalunya",
      "_class": "cat.gencat.ctti.tf.commons.resource.GidecatConfigResource"
    },
    {
      "_id": 1,
      "codeATC": "91X7",
      "incomeConcept": "39003XXX",
      "functionalScope": "47",
      "territorialScope": "CAT",
      "conceptDesc": "Sanció VVVVVV",
      "functionalScopeDesc": "Ramaderia",
      "territorialScopeDesc": "Catalunya",
      "_class": "cat.gencat.ctti.tf.commons.resource.GidecatConfigResource"
    }

```
NOTA: actualment a nivell de SUBFAMILIA també s'agafen les dades per saber contra quin tràmit GSIT s'ha de gestionar el requeriment de pagament però segurament això hauria de ser una configuració de tasca ja que amb els expedients MUlticarpeta, els requeriments de pagament haurien de poder-se fer contra diferents carpetes.

```json
"gsitConfig": {
    "petitioner": "1DPAG000",
    "procedure": "AGRS05",
    "version": "202201",
    "modality": "SANC"
  }
```

# Configuració lligada a Tasques

## Configuració lligada a Tasca tipus Pagament No domiciliat Autoliquidació

```json
    {
      "_id": {
        "$numberLong": "38"
      },
      "name": "pagamentNoDomiciliat",
      "title": "Pagament no domiciliat",
      "description": "Pagament no domiciliat",
      "type": "Activity",
      "config": {
        "phase": "A",
        "amountProposed": [
          "importTotalProposat",
          "importTotalProposatReconeixement",
          "importTotalProposatAvancat",
          "importTotalProposatReconeixementiAvancat"
        ],
        "subject": "",
        "origin": [
          "SANCIO"
        ],
        "subPhase": "AA",
        "description": "",
        "amountRequired": "importTotalRequerit", //o el amopunt Requeired o el proposed estan obsolets.
        "paymentType": "C",
        "fullAutoCommit": true,
        "sendRequeriment": true,
        "notificationSearchPath": "pagament",
        "denominacio": "Pagament autoliquidació no domiciliat",
        "notification": "pagament$notificacioCartaPagamentAutoliquidacio",
        "relateNotificationLocked": false,
        "term": 10,
        "relateNotification": true
      },
      "grade": "required",
      "activityType": "pagament",
      "avisos": [
        {
          "tipus": "Conciliació",
          "descripcio": "La conciliació del pagament ens indica que el seu estat és %s",
          "esdeveniment": "Recepció d'un estat final des de GIDECAT"
        }
      ]
    }

```
## Configuració lligada a Tasca tipus Pagament Domiciliat
```json

    {
      "name": "pagamentDomiciliat",
      "title": "Pagament domiciliat",
      "description": "Activitats per al pagament domiciliat",
      "type": "Activity",
      "config": {
        "phase": "A",
        "amountProposed": [
          "importTotalProposat",
          "importTotalProposatReconeixement",
          "importTotalProposatAvancat",
          "importTotalProposatReconeixementiAvancat"
        ],
        "subject": "",
        "origin": [
          "SANCIO"
        ],
        "subPhase": "AA",
        "description": "",
        "amountRequired": "importTotalRequerit",
        "paymentType": "D",
        "fullAutoCommit": true,
        "sendRequeriment": true,
        "notificationSearchPath": "pagament",
        "denominacio": "Pagament autoliquidació domiciliat",
        "relateNotificationLocked": false,
        "term": 10,
        "relateNotification": true
      },
      "grade": "required",
      "activityType": "pagament",
      "avisos": [
        {
          "tipus": "Conciliació",
          "descripcio": "La conciliació del pagament ens indica que el seu estat és %s",
          "esdeveniment": "Recepció d'un estat final des de GIDECAT"
        }
      ]
    }

```
## Configuració lligada a Tasca tipus Pagament No domiciliat LIQUIDACIÓ
```json
    {
      "name": "pagament",
      "title": "Pagament",
      "description": "Pagament",
      "type": "Activity",
      "config": {
        "phase": "L",
        "amountProposed": [
          "importTotalProposat",
          "importTotalProposatReconeixement",
          "importTotalProposatAvancat",
          "importTotalProposatReconeixementiAvancat"
        ],
        "subject": "",
        "origin": [
          "SANCIO"
        ],
        "subPhase": "LRESOLUCIO",
        "description": "",
        "amountRequired": "sumatorioInfraccionsLectura",
        "infraccions": [ //revisar què fa això ja que sembla molt lligat a SANCIONS.
          "Lleu",
          "Greu",
          "Molt Greu"
        ],
        "paymentType": "C",
        "fullAutoCommit": true,
        "sendRequeriment": true,
        "notificationSearchPath": "pagament",
        "denominacio": "Pagament liquidació resolució",
        "notification": "pagament$notificacioCartaPagamentLiquidacio",
        "relateNotificationLocked": false,
        "term": 10,
        "relateNotification": true
      },
      "grade": "required",
      "activityType": "pagament",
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

{ //revisar perquè la configuració és tan complexa per anul.lar un pagament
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
  