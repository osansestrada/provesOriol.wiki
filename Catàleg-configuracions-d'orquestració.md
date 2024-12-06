# Catàleg lligat al Orquestrador

Aquest document descriu tot el catàleg de configuracions de l'orquestrador per les seves diferents funcionalitats dins del catàleg de configuracions

## Contingut

- Termini
- Temps d'espera
- 
- Conceptes Clau
  - activityType
  - activitySubtype
- Exemples de Configuració

## Introducció

En aquest document, trobaràs una descripció detallada de les configuracions necessàries per al nostre sistema. Cada configuració es defineix en format JSON, i explicarem el significat de cada camp.

## Estructura de les Configuracions

Les configuracions es defineixen utilitzant el format JSON. A continuació, es mostra un exemple de com es veu una configuració típica:

```json
{
    "id": 10000,
    "name": "safataEntradaFormularisActivity",
    "title": "Safata d'entrada de formularis",
    "description": "Safata d'entrada de formularis",
    "type": "Activity",
    "activityType": "comunicacioCiutada",
    "grade": "required",
    "showInPendingActivitiesList": false,
    "showInListOnlyInProgress": true,
    "parentId": [9000],
    "orderMenu": 5002,
    "avisos": [
        {
            "tipus": "Entrada de documentació",
            "descripcio": "S'ha rebut un formulari a la safata d'entrada de formularis",
            "esdeveniment": "Recepció de un formulari a la safata d'entrada de formularis",
            "destinatari": null
        }
    ],
    "config": {
        "activitySubtype": "formularis-gsit",
        "fullAutoCommit": true,
        "partialAutoCommit": false,
        "entity": "documentSafata"
    }
}
