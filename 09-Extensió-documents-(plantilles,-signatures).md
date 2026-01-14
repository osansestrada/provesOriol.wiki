# CONFIGURACIÓ a nivell de SUBFAMILIA

Dins del catàleg de Subfamilia afegirem una FASE nova amb 4 tasques:

<img width="387" height="594" alt="image" src="https://github.com/user-attachments/assets/28d06f5f-6985-4f9b-8d93-fb4ed45cca81" />


Totes les dades de les 4 pantalles formaran aquest atribut dins del DATA de la subfamilia:
```json
{   
    "documentsConfig": {

        "gestioDocumental" : {"objeto complejo que ahora veremos punto 1"}
        "myDocuments": {"objeto complejo que ahora veremos punto 2"},
        "plantillesCatalog": {"objeto complejo que ahora veremos punto 3"},
        "signaDoc": {"objeto complejo que ahora veremos punto 4"}
        "signaCatalog": {"objeto complejo que ahora veremos punto 4"}
        "signaEtiquetes": {"objeto complejo que ahora veremos punto 4"}

  }

```


## 1.- Pantalla gestió documental {documentsConfig.gestioDocumental]

És una pantalla de FORMIO. L'objecte que hem de transformar amb una pantalla és aquest:

```json
{   
    "documentsConfig": {

      "gestioDocumental" : {

        "flagSincronitzacioDoc": true/false, indica si es sincronitzaa amb ARESTA o no
        "classificationCode": "Codi de la serie documental",
        "producerId": "PRE",
        "agencyId": "6",
        "numDiesArxivat": 30,
        "codiDirCorp": "1DPED000 codi del departament que s'usa per les crides a PICA de diferents serveis",
        "anysEspaiDoc": 10,
        "signatureConfig":  "13095130383031313735"
  }
}

```
Marcarem les dades obligatories amb "*" : 

* Codi classificació - sèrie documental (documentsConfig.gestioDocumental.classificationCode) * : Tipus String

Les següents dades es faran servir per defecte per tots els documents a no ser que en el catàleg de tràmits es faci una configuració específica per un document específic o durant la tramitació dels expedients es modifiquin les dades per documents concrets.

* Productor (documentsConfig.gestioDocumental.producerId)*: --> és un llistat que el traurem d'aquí: https://analisi.transparenciacatalunya.cat/Sector-P-blic/Control-de-codis-dels-departaments-ens-i-organisme/abb9-zcju
* Organisme (documentsConfig.gestioDocumental.agencyId)*: --> és un string,  sota, posarem aquest enllaç d'ajuda: https://espai.administraciodigital.gencat.cat/Eines-A-Z/Aresta/Documents/CodiSAC.pdf
* Número de dies entre tancament i arxivat (documentsConfig.gestioDocumental.numDiesArxivat)* : tipus numèric
* Codi Organisme consums PICA* (documentsConfig.gestioDocumental.codiDirCorp): posarem aquest exemple 1DPPR000 per a que sàgiguen de que parlem.
* Caducitat documents espaiDOC en anys (documentsConfig.gestioDocumental.anysEspaiDoc): és un enter.
* Codi de segell d'organ en signatura automàtica: (documentsConfig.gestioDocumental.signatureConfig): string amnb el codi de signatura
 
## 2.- Pantalla assignació catàleg documents {documentsConfig.myDocuments}

No és un FORMIO sinó que és el component nou de l'arbre de dades que caldrà configurar contra el catàleg de documents que expliquem a sota en el punt 2.1 :

```json
{   
    "documentsConfig": {

       "myDocuments" :

             {
                "family": "CONF",
                "subfamily": "DOCCAT",
                "functionalId": "CONF_DOCCAT_00024",
                "version": 5.x
            }

        }
}

```

### 2.1- Catàleg de documents (CONF_DOCCAT)

NOTA: et poso aquí la definició aquí per tal de que tot estigui condensat en aquesta explicació però és un catàleg nou que va a banda del catàleg de subfamilia i per tant té el seu workflow d'alta i una pantalla de dades específiques d'aquest catàleg que agafa la forma d'una taula amb els seguents camps dins del DATA:

Com és una taula l'haurem de poder carregar via un Excel que contingui totes aquestes columnnes


```json
{ "data" : {
    "catalog" : [  // taula
      
          {
          "documentCataleg": "TD16-010-009",   
          "tipusDocumental": "TD16-010",
          "documentTitle": "Al·legacions al tràmit de vista",
          "agencyId": "3587",
          "producerId": "TER",
          "origin":  "1",
          "language": "0",
          "supportOrigin": "0",
          "versioFitxer": "definitiu"
        }
       ]
  } 
}
```

* Codi Tipus documental (documentCataleg) ha de ser únic a la taula. Pren els valors d'una taula de referencia que tindrem previament carregada:  https://analisi.transparenciacatalunya.cat/Sector-P-blic/Quadre-de-tipus-i-documents/a2i6-3832/explore/query/SELECT%0A%20%20%60modalitat%60%2C%0A%20%20%60codi_document%60%2C%0A%20%20%60nom_document%60%2C%0A%20%20%60codi_generalitat%60%2C%0A%20%20%60tipus%60%2C%0A%20%20%60categoria_nti%60%2C%0A%20%20%60codi_nti%60%2C%0A%20%20%60tipus_nti%60%2C%0A%20%20%60definici%60%2C%0A%20%20%60fonts%60%2C%0A%20%20%60versi%60%2C%0A%20%20%60data_actualitzaci%60/page/filter 

* Tipus documental (tipusDocumental)*: no editable, es carrega al carregar el codi Tipus documental de la taula anterior.
* Títol de document (documentTitle)* :  editable però es carrega també de la taula anterior al escollir un nou codi tipus documental amb el nom d'aquell tipus documental. 

La resta de camps son opcionals i s'ha d'indicar que si no es configuren el sistema prendrà per defecte la configuració que s'hagi definit en la gestií Documental de la subfamilia:

* Productor (producerId): --> és un llistat que el traurem d'aquí: https://analisi.transparenciacatalunya.cat/Sector-P-blic/Control-de-codis-dels-departaments-ens-i-organisme/abb9-zcju

* Organisme (agencyId): --> és un string,  sota, posarem aquest enllaç d'ajuda: https://espai.administraciodigital.gencat.cat/Eines-A-Z/Aresta/Documents/CodiSAC.pdf

Valor por defecto que el sistema cargará para cada Tipo documental:

* origen predefinit (origin): --> És un llista que pren valors de 1 .- Administració o zero ciutadania. És un enter. 
* LLengua predefinida (language): --> És un llista que pren valors de 0 .- Català o 2 .- Castellà. És un enter
* Suport predefinit (supportOrigin): --> És un llista que pren valors de 0 .- Català o 2 .- Castellà. És un enter
* Suport predefinit (supportOrigin): --> És un llista que pren valors de 0.- Analogic o 1.- Paper . És un enter.
* Versió del fitxer (versioFitxer): --> És un llista que pren valors de: copia.- Còpia Autèntica), definitiu.- Document Definitiu), treball.- (Document de Treball). És un tipus string.


## 3.- Pantalla PLantilles {documentsConfig.plantillesCatalog]

Tornem a la subfamilia dins de la Fase de Gestiió Documental tenim la tasca de Plantilles.

És una pantalla de FORMIO. L'objecte que hem de transformar amb una pantalla és aquest que com es comprova és una taula dins d'una taula.
La key ha de tenir el format de un tipus documental seguit d'un número i no es pot repetir.

```json
{   
    "documentsConfig": {

      "plantillesCatalog" [
        {
        "documentIdConfig": "TDXX-XXX-XXX", en el cas de les plantilles hauria de ser únic juntament amb la versió {TDXX-XXX-XXX-y això hauria de ser únic}
        "versio": y
        "name": "Acord d'inici",
        "description": "Acord d'inici",
        "templates": [
          {
            "_id": 1,
            "language": "ca",
            "psdgId": "TSANC_FER_ACORD_INICI_CAT",
            "label": "Acord d'iniciació Ferroviari Català",
            "languageId": 0
          },
          {
            "_id": 2,
            "language": "es",
            "psdgId": "TSANC_FER_ACORD_INICI_CAS",
            "label": "Acord d'iniciació Ferroviari Castellà",
            "languageId": 2
          }
        ]
      },
  ]
}

```


## 4.- Pantalla Signatures {documentsConfig.signaCatalog]

És una pantalla de FORMIO. L'objecte que hem de transformar amb una pantalla és aquest:
Aquest catàleg és millor implememntar-lo quan es facin les adaptacions de documents per veure què fa el codi però les dades que juguen són aquestes

```json
{   
    "documentsConfig": {

       "signaDoc": [ //Pestanya Relació signatures amb documents
       {        
        "documentIdConfig": "TDXX-XXX-XXX",  // Se debe garantizar que no se repite un documentIdConfig con la misma version
        "versio": y,
        "signaAuto" :true/false,
        "name" : "descripció curta",
        "ambitGroups": ["Tarragona", "Girona" ], //Surt dels àmbits de la subfamilia
        "signaCatalogId" : 1,  // llista que surt del definit a sota
        "signaEtiquetesId" : 1 //llista que surt del definit a sota
      }
     ],

      "signaCatalog": [ //Pestanya CONFIGURA la SIGNATURA
      {        
        "id" : 1,
        "codiPSD": "PJSMNBUPDC",
        "signatureConfig": "\"Oriol Sans Estrada\" [oriol.sans@gencat.cat] [CTTI]", ---> L'he afegit, no està a la Pantalla.
        "name" : "Signatura Oriol Sans",
        "description" : "Signatura oriol Sans amb validació interna de Joan, Montse i Pere."

      }
   ],

     "signaEtiquetes" : [ //Pestanya Configura les etiquetes
     {        
        
        "id" : 1,
        "vigencia": 10,
        "assumpte": "Signatura per processos Sancionadors",
        "missatge" : "Signatura dirigida a Oriol Sans per processos sancionadors",
        "etiquetes" : ["Sancions","Interior"]

      }
   ]     
 
}
```
NOTA: validar on posar aquestes dades que ara estan al catàleg de documents però haurien d'estar lligades d'alguna manera a la configuració de la signatura del document. Potser ampliar els camps de signaCatalog.
<img width="804" height="188" alt="image" src="https://github.com/user-attachments/assets/ef325a74-15e9-442a-b5ee-c7e7c4f5c6cd" />


----------------------HASTA AQUÍ. LO DE ABAJO es INFO DE CONTEXTO SITUACIÓN ACTUAL-------------------------------------------

# ANEXO EXPLICATIVO DEL USO DEL ATRIBUTO DOCUMENTO en PANTALLAS FORM_IO

El documento es un tipo de ATRIBUTO en la estructura del TMF. Al igual que el atributo de tipo string o el de tipo lista, el atributo documento presenta un conjunto de datos que lo definen en las pantallas. Dicha definición y funcionalidad actualmente está dividida en diferentes catálogos:

* En las pantallas definidas en los FORMS tenemos una primera definición del atributo DOCUMENT3
* Este pivota mediante el attributeId con la configuración que reside en el attributeCatalog donde tenemos los datos de si el atributo es obligatorio o opcional o si requiere firma o copia auténtica.
* Este ìvota a través del documentID con la tabla de catakogos que contiene los datos de Metadata de serie documental pero también la relación con otras dos configuraciones, la de las plantillas PSGD y la de los flujos de firmas.

![image](https://github.com/user-attachments/assets/3ca7257d-8b89-420a-9cd1-191e580d6f71)


Queremos simplificar y migrar dicha definición de la siguiente manera:

<img width="1856" height="1178" alt="image" src="https://github.com/user-attachments/assets/6f707644-673d-4092-8b83-799b995fc15b" />


### 1.- Eliminar la tabla de attribute_Catalog

* Migramos las validations como parte de la configuración del DOCUMENT en el FORMS_IO.
* Nace el "documentId" que sigue la forma de los Tipos documentales de ARESTA: TD_XXX_XXX y el documentIDConfig al que añadimos dos dígitos más que nos serviran para definir plantillas y firmas como veremos más adelante.
* Important, el "documentId" puede ser NULO ya que a veces no está predefinido sinó que es el usuario final quien decide sobre qué document_ID le aplica en el momento de la tramitación cosa que farà que es presenti l'alta del document sense el document de catàleg.

<img width="1121" height="634" alt="image" src="https://github.com/user-attachments/assets/f5c4fd75-fd9d-4f2f-9400-605ede91885c" />



### 2.- Redefinim la taula DOCUMENT CATALOG

Aquesta taula passa a ser la definició dels codis TD de CULTURA que podem extreure d'aquí i ens serveix per saber tots els TD possibles i la seva definició. 

Com veiem és una taula molt simple i per tant haurem de reubicar un conjunt d'atributs necessaris per la tramitació ja sigui ampliant aquesta taula o creant una de nova (pendent negoci).

Per exemple, no hauríem de perdre l'atribut actual d'aquesta taula que són el ORIGEN, el tipus (de treball o final...) el llenguatge per defecte....

https://[analisi.transparenciacatalunya.cat/resource/a2i6-3832.json](https://analisi.transparenciacatalunya.cat/resource/a2i6-3832.json)

<img width="1150" height="643" alt="image" src="https://github.com/user-attachments/assets/04e835e4-0b00-4a4f-9b91-fdcd219d80b6" />




### 3.- NOVA RELACIó amb PLANTILLES

L'actual configuració de PLANTILLES l'haurem de transformar de tal manera que els "_id" actuals passin a ser els documentIDConfig.
Cal definir on volem mantenir aquesta configuració però potser es pot mantenir directament com un atribut dins de l'objecte SUBFAMILIA dins de la configuració de PLANTILLES.
IMPRTANT: el CAMPS és "VERSIO" --> y = 1,2,3,.... No es veu en el 

![image](https://github.com/user-attachments/assets/afb43a76-4991-4336-b308-e113361f72ba)

_NOTA: revisar si en un futur podem afegir configuració per àmbits per tal de que en funció de l'àmbit i no ara mateix només de la llengua, puguem atacar a plantilles diferents._

### 4.- NOVA RELACIó SIGNATURA

Al igual que l'anterior, afegim dins del catàleg de signatura els documents de catàleg sobre els que els associem una signatura. D'aquesta manera quan filtrem per un document concret del catàleg sense estar en una pantalla concreta del catàleg, podem veure les plantilles i signatures que té associades.
Certament, ens fa crear tantes signatures com documents a signar però ens dona aquesta informació de tots els documents tipus de documemnts que tenen configurada signatura des d'un punt comú sense haver d'anar a revisar les pantalles on tenim definits els documents. Lo normal és que un Tipus documental només tingui una definició de signatura en una pantalla...TD_XXX_XXX_00 per tant la majoria de casos tan sols tindrem la signatura del document _00 però per si de cas, hem afegit la capacitat de definir sobre el mateix document, TD_XXX_XXX altres configuracions de signatura _01, _02. 
IMPRTANT: el CAMPS és "VERSIO" --> y = 1,2,3,....

![image](https://github.com/user-attachments/assets/12436fe7-9f09-4685-a3de-7460f93ad4e1)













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



