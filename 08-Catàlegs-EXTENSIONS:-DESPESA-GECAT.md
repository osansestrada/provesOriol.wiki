# Introducció

L'extensió de DESPESA gestiona la despesa de la Generalitat cap a tercers. Actualment aquest servei només s'usa a CONVENIA.

Com totes les extensions tenim una configuració a nivell general de Subfamilia i una configuració específica per tipus de tasca tot i que en aquest cas, totes les operacions tenen la mateixa configuració.

<img width="1333" height="524" alt="image" src="https://github.com/user-attachments/assets/0782b419-ac6b-404c-a90d-ce66d0f70c8f" />

# 1 Configuració genèrica

El JSON de configuració genèrica que usa l'activitat és:

```json
{
    "gecatConfig": {
      "origen": "123",
      "numeroDocumentMinR": "5018480000",
      "numeroDocumentMaxR": "5019479999",
      "numeroDocumentMinD": "5604440000",
      "numeroDocumentMaxD": "5605439999",
      "numeroDocumentMinO": "6604440000",
      "numeroDocumentMaxO": "6605439999",
      "societatfi": 1000,
      "capitolDespesa": 1,
      "codiSistemaOrigen": "",
      "documentSubtype": "",
      "esperarExpeComplet": true,
      "codiEntitat": "",
      "codiSocietatFinanciera": "",
      "oSubtypeList": [
        "BESTRETA",
        "ORDINARI"
      ],
      "capitols": [
        2,
        6
      ],
      "periodoDeGraciaIni": "2023-03-01T00:00:00.000Z",
      "periodoDeGraciaFin": "2023-03-31T00:00:00.000Z",
      "textCapcalera": "expedient$titolExpedient",
      "alfrescoDocument": {
        "_id": "21",
        "language": "1",
        "documentCataleg": "TD13-013-015",
        "documentTitle": "Informe fiscal del conveni",
        "documentalType": "TD13-013-Informe",
        "agentId": "3392",
        "groupLevel": "1 – Document",
        "pattern": "<Codi Productor (3 lletres)>_<AAAA>_XXXX<número seqüencial>SLT_2019_SANCNNNNNNNNNN",
        "agencyName": "Departament de Territori",
        "origen": 0,
        "supportOrigen":0
      }
    }
}

```
# 2 Configuració lligada a tasques

L'activity subtype indica el tipus d'operació, el que nosaltres hem indicat com subtype i pot prendre valors de RC (Reserva de Crèdit), LRC (???), SCE (????), D (Despesa), O (Obligació)

```json
{
  "config": {
        "activitySubtype": "RC",
        "societatfi": 1000
      }
}
```




