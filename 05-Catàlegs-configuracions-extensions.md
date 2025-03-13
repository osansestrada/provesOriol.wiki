# Introducció

Quan es crea una nova extensió s'ha de crear un nou catàleg per permetre donar d'alta les instancies de configuracions que admet l'extensió per les diferents operacions que posa a disposició l'activitat.

Per tant, caldrà crear el METAMODEL de la subfamila de configuració de les noves extensions que es vagin definint. Aquest catàleg és un contracte que gestiona l'extensió i l'extensió n'és el propietari i per tant qui el pot modificar en tot moment.

El flux que se sol configurar per tot nou catàleg d'extension és el flux Base senzill de configuració que té aquesta definició amb una tasca de dades genèriques i una pantalla de dades específiques que en paral·lel es pot anar modificant mentre es passa a PROVES.

![image](https://github.com/user-attachments/assets/2342c589-4807-467c-a596-a763af9da698)


A continuació mostrem els diferents catàlegs existents i les dades que ens caldrà definir en una o més pantalles del formsIO

# Catàleg extensió Notificacions

El catàleg de Notificacions té les següents operacions:

## Configuració comú

No lligada a tasca concreta i que usen totes les notificacions del tràmit. No tenim capacitat per tal de que dins d'un tràmit s'usi ara mateix diferents configuracions genèriques.

//Cal decidir on posem aquesta config, com part de la configuració de la subfamilia o com un catàleg de configuracions. Per mi, millor dins de la subfamilia.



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
## Configuració lligada a tasca


Actualment tenim informació de Notificacions en diferents punts de la configuració:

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
      19, ----> Transformar a name de l'atribut.
      29,
      73
    ],
    "roles": [
      "Infractor", ----> transformar a name de l'atribut persona i no com ara que és un LABEL.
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

# Catàleg extensió Carpeta

# Catàleg extensió Pagaments

# Catàleg extensió Despesa

# Catàleg extensió Gestió Documents i integració ARESTA

# Catàleg extensió 