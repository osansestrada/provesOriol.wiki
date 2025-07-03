# Introducció
L'objectiu d'aquest document no és definir funcionalment l'extensió de Pagaments sinó tan sols proporcionar les capacitats de configuració de que disposaren en el catàleg de configuracions de Pagaments.

L'extensió de Pagaments té una configuració bàsica que aplica a la subfamilia i una configuració a nivell de les diferents tasques que podria ser comú a N subfamilies.

Per tant l'esquema de relació és semblant a l'extensió de Notificacions
![image](https://github.com/user-attachments/assets/5dfd9fc1-6210-4530-a62e-10cc3f2e27a3)


# Configuració lligada a subfamília

Això va dins del DATA de la subfamilia

```json

//ESTO es un TAG dentro del DATA de un objecto catálogo de configuració de SUBFAMILIA 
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
ESTO ES MEJOR DEJARLO CORREGIDO VIA EL CONCEPTO DE CHANNELPATH y la busqueda del channel en BBDD del ARBOL via CHANNEL PATH.
PREGUNTAR POR ORIOL PARA SABER COMO HACERLO.

"gsitConfig": {
    "petitioner": "1DPAG000",
    "procedure": "AGRS05",
    "version": "202201",
    "modality": "SANC"
  }
```

# Configuració lligada a Tasques

## 1.- Pagament No domiciliat Autoliquidació

Això va dins del DATA del objecte de Catàleg de tasques de tipus PAGAMENTS

NOTA: en rojo hemos marcado los atributos del JSON actual de configuración que creemos que hay que eliminar porqué no van aquí, esos datos

```json

//Esto es un nuevo objecto de Catalogo y por lo tanto tendrá su definició de functionalID, familia subfamilia etc. Su DATA sigue esta configuración

{

 "data":
    {
      ~~"name": "pagamentNoDomiciliat",~~
      ~~"title": "Pagament no domiciliat",~~
      ~~"description": "Pagament no domiciliat",~~
      ~~"type": "Activity",~~
      ~~"grade": "required",~~
      "activityType": "pagament",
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
        "relateNotification": true,
        "channelPath":"" //Nuevo atributo para indicar contra qué canal recuperar la carpeta del ciudadano.
      },

      ~~"avisos": [
        ~~{~~
         ~~ "tipus": "Conciliació",~~
         ~~ "descripcio": "La conciliació del pagament ens indica que el seu estat és %s",~~
         ~~ "esdeveniment": "Recepció d'un estat final des de GIDECAT"~~
       ~~ }~~
      ]~~
    }
}
```
## 2.- Pagament No domiciliat LIQUIDACIÓ

Això va dins del DATA del objecte de Catàleg de tasques de tipus PAGAMENTS
Nota, hem deixat les dades essencials, eliminant les actuals dades que no es configuren a nivell de tasca.
El activity Type el mantenim per tal de que si en un futur sorgeixen altres tipus d'operacions relacionades amb els pagaments les puguem tractar pel tipus del activityType.

```json
    {
      "activityType": "pagament",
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
        "relateNotification": true,
        "channelPath":"" //Nuevo atributo para indicar contra qué canal recuperar la carpeta del ciudadano.
      }
    }
```


## 3.- Pagament Domiciliat

Això va dins del DATA del objecte de Catàleg de tasques de tipus PAGAMENTS
Nota, hem deixat les dades essencials, eliminant les actuals dades que no es configuren a nivell de tasca.
El activity Type el mantenim per tal de que si en un futur sorgeixen altres tipus d'operacions relacionades amb els pagaments les puguem tractar pel tipus del activityType.
```json

    {
      "activityType": "pagament",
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
        "relateNotification": true,
        "channelPath":"" //Nuevo atributo para indicar contra qué canal recuperar la carpeta del ciudadano.
      }     
    }

```

## 4. Anulació pagament

Això va dins del DATA del objecte de Catàleg de tasques de tipus PAGAMENTS
Nota, hem deixat les dades essencials, eliminant les actuals dades que no es configuren a nivell de tasca.
El activity Type el mantenim ja que just aquí tenim un nou actityType d'anul.lació del pagament.

```json

{ //revisar perquè la configuració és tan complexa per anul.lar un pagament
     
      "activityType": "anulacioPagament",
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
      "idActivitiesAnular": [
        {
          "$numberLong": "50"
        }
      ]
    }

```
  