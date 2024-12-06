# Benvingut al Catàleg de Configuracions

Aquest document descriu tot el catàleg de configuracions, incloent les dades que cal definir en format JSON i el significat de cadascuna d'elles indicant també la pantalla que dissenyarem per donar cobertura a la dada de configuració.

## Contingut

- Configuracions d'oquestrador
- Configuracions d'estructures de dades i pantalles
- Configuracions de pantalles sense estructura de dades
- Configuracions de dades de referencia
- Configuracions d'àmbits
- Configuracions de policies de seguretat
- Configuracions de famílies
- Configuracions de Subfamilies
- Configuracions de Notificacions
- Configuracions de Pagaments
- Configuracions de Gestió d'ingressos
- Configuracions de Documents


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
