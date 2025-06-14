# ATRIBUTO DOCUMENTO

El documento es un tipo de ATRIBUTO en la estructura del TMF. Al igual que el atributo de tipo string o el de tipo lista, el atributo documento presenta un conjunto de datos que lo definen en las pantallas. Dicha definición y funcionalidad actualmente está dividida en diferentes catálogos:

* En las pantallas definidas en los FORMS tenemos una primera definición del atributo DOCUMENT3
* Este pivota mediante el attributeId con la configuración que reside en el attributeCatalog donde tenemos los datos de si el atributo es obligatorio o opcional o si requiere firma o copia auténtica.
* Este ìvota a través del documentID con la tabla de catakogos que contiene los datos de Metadata de serie documental pero también la relación con otras dos configuraciones, la de las plantillas PSGD y la de los flujos de firmas.

![image](https://github.com/user-attachments/assets/3ca7257d-8b89-420a-9cd1-191e580d6f71)


Queremos simplificar y migrar dicha definición de la siguiente manera:

### Eliminar la tabla de attribute_Catalog


![image](https://github.com/user-attachments/assets/130a0589-2d2d-4fa6-a590-08d49a2a5e08)












![image](https://github.com/user-attachments/assets/7c5e5194-47b1-45b7-891b-52f6e1e93076)





# ANEXO: Situación Actual dentro de los Micros

Actualmente la gestión de los documentos es una LIBRERIA que se instala en cada MICRO que necesita documentos. És una libreria porque los documentos no sólo los usa GESTIó de DADES sino que los usan el resto de MICROS tanto para consultar como para dar de alta nuevos documentos que necesita el negocio de los Micros. Por ejemplo en las notificaciones, el Micro de Notis recibe la evidencias de las notificaciones que son documentos que debe guardar a espaiDOC y quedarse su referencia en la BBDD del Micro en cuestion y a la vez persistir en el modelo de datos del ARBOL de datos el documento.

Dicha libreria viene acompañada por su COLECION DE DOCUMENTOS. Así, veremos que cada MICRO tiene una colección de documentos con una estructura similar:

![image](https://github.com/user-attachments/assets/0cf72f10-7444-4357-a86a-f9b21dcfebcd)


# PERSISTENCIA EN EL ARBOL DE DATOS

Los ficheros (files) se guardan en el arbol de datos siguiendo una "estructura de documento" consistente en el siguiente esquema. Un DOCUMENTO consiste en:  

* N ficheros en modo borrador
* 1 fichero final o principal que suele estar firmado
* N ficheros cópia auténtica del principal

ARBOL DE DATOS: Dentro del MODEL encontramos un atributo DOCUMENTS que contiene esta estructura dentro del VALUE
```json

{    "documents": {
            "id": null,
            "name": "documents",
            "value": [
                {
                    "id": "67fe7c9065e9e755897e4159",
                    "codExpedient": "ACC_2025_EXP_SANC_ESTMAN000134",
                    "activityId": 1021,
                    **"docType": 6,**
                    "entity": null,
                    "createdOn": 1744731280346,
                    "version": "V3",
                    "type": null,
                    "signatureStatus": null,
                    "status": null,
                    "annexed": false,
                    "idExternal": null,
                    "files": [
                        {
                            "id": "67fe7c9065e9e755897e415a",
                            "file": null,
                            "base64": null,
                            "templateId": null,
                            "catalogId": null,
                            "mimeType": null,
                           ** "type": "definitiu",**
                            "signatureMode": null,
                            "signatureStatus": null,
                            "creationDate": 1744731241384,
                            "token": null,
                            "urlvalid": null,
                            "tmpPath": null,
                           ** "metadata": {**
                                "template": null,
                                "autoTemplate": null,
                                "comuns": {
                                   ** "documentCataleg": "TD01-016-006",**
                                    "tipusDocumental": "TD01-016-Resolució",
                                    "documentTitle": "Resolució recurs",
                                    "status": 1,
                                    "agencyId": "4163",
                                    "agencyName": "Departament d'Empresa i Treball",
                                    "origin": 1,
                                    "language": 0,
                                    "startDate": 1744731222022,
                                    "endDate": null,
                                    "supportOrigin": null,
                                    "scanDate": null,
                                    "operator": null,
                                    "relatedDocId": null,
                                    "docUnitDesc": null,
                                    "groupLevel": "1 – Document",
                                    "pattern": "<Codi Productor (3 lletres)>_<AAAA>_XXXX<número seqüencial>SLT_2019_SANCNNNNNNNNNN",
                                    "documentId": "ACC_2025_SANC",
                                    "producerId": "ACC",
                                    "producerName": "Direccció General de Comerç",
                                    "docTypeCode": "TD01-016",
                                    "docTypeDesc": "Resolució",
                                    "documentIdIntero": "ES_ACC_2025_SANC",
                                    "typeDocIdNTI": "TD01",
                                    "clasificacioDocument": "Document de tramitació",
                                    "id": 6,
                                    "descripcioCataleg": "Resolució recurs",
                                    "codiCataleg": "TD01-016-006",
                                    "fileStatus": null,
                                    "signed": false,
                                    "certCopy": false,
                                    "digitization": false,
                                    "initialVersionType": null,
                                    "signatureMode": null,
                                    "orgSealManualSignature": false,
                                    "automaticCertCopySubmit": false,
                                    "automaticSignatureSubmit": false,
                                    "psdConfig": null,
                                    "generatePdf": false,
                                    "docTypeExt": 1
                                },
                                "registre": {
                                    "numEntrada": null,
                                    "dataEntrada": null,
                                    "numSortida": null,
                                    "dataSortida": null,
                                    "presentador": null,
                                    "presentadorCompleteName": null,
                                    "presentacio": null,
                                    "canalDEntrada": null
                                },
                                "signatura": {
                                    "tipusSignatura": null,
                                    "formatSignatura": null,
                                    "identificadorSignatura": null,
                                    "dataSignatura": null,
                                    "dataCaducitatSignatura": null,
                                    "identificadorSignatari": null,
                                    "nomSignatari": null,
                                    "organitzacioSignatari": null,
                                    "unitatOrganica": null,
                                    "petitioner": null,
                                    "requestDate": null,
                                    "auto": false,
                                    "fitxerSignat": false
                                },
                                "copiaAutentica": {
                                    "copiaAutentica": 1,
                                    "dataCaducitat": null,
                                    "certCopyType": null,
                                    "certCopyAccessibility": null,
                                    "certCopyValidity": null,
                                    "petitioner": null,
                                    "requestDate": null,
                                    "auto": false,
                                    "csv": null
                                },
                                "generals": {
                                    "nomFitxer": "Resolució recurs - proves.pdf",
                                    "versioFitxer": "definitiu",
                                    "certCopyFileStatus": null,
                                    "signatureFileStatus": null,
                                    "returnChannel": null,
                                    "manuallyAttached": true,
                                    "validateMergeValues": null,
                                    "idEvidence": null
                                },
                                "digitalitzacio": {
                                    "source": null,
                                    "originSupport": null,
                                    "digitizationDate": null,
                                    "operator": null
                                },
                                "espaidoc": {
                                    "id": "cpd4-ffeff01e-6791-4d15-9918-d17d6e17492d",
                                    "title": "Resolució recurs",
                                    "url": "https://preproduccio.espaidoc.intranet.gencat.cat/download/cpd4-ffeff01e-6791-4d15-9918-d17d6e17492d",
                                    "mimeType": "application/pdf",
                                    "hash": "41bb1529421968be6e77bbca0863677be568d90478b32044b924239b2cea2d7f",
                                    "expiration": "15/04/2035",
                                    "checksum": "797088898"
                                }
                            },
                            "refExternalDoc": null,
                            "eCopiaStatus": null
                        }
                    ],
                    "eCopiaStatus": null
                }

}

```


La idea és tenir:

1. Les pantalles tenen atributs de tipus DOCUMENT amb un catalogID = TD11-100-001_01
2. Aquest codi de Catàleg afecta a tres taules tal i com mostra en la imatge i que tenen en compte tan la subfamilia sobre la que s'està tramitant la pantalla, com l'àmbit de l'expedient sobre la que s'està tramitant la pantall.



