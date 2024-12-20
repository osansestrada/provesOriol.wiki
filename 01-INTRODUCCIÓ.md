
Aquest document descriu tot el catàleg de configuracions, incloent les dades que cal definir en format JSON i el significat de cadascuna d'elles indicant també la pantalla que dissenyarem per donar cobertura a la dada de configuració.

# La subfamília com l'epicentre

La subfamília és l'epicentre al voltant del qual s'estructuren els catàlegs. El gràfic següent ens mostra les relacions de la subfamília amb la resta de catàlegs ja que justament la subfamilia és el centre de l'arquitectura i fa ús dels catàlegs per definir-se.
Per gestionar la seva definició cada instancia de subfamilia usarà el METAMODEL de construcció de subfamílies que més s'ajusti a la seva necessitat. De Metamodels de construcció de subfamilies podem tenir de diferents classes:

- Model genèric que ens permetrà definir qualsevol nova família des de zero o aquells tramitadors específics. Sota aquest paradigma podem tenir el tramitador de NESE o el tramitador SIETCAT del SOC.
- Models Base "Família". Aquests estan lligats a un model base de família i ens donen certa capacitat de configurar però ens simplifiquen la seva configuració i ens permeten homogeneïtzar totes les subfamílies sota el seu paraigües permeten millores que afectin a totes aquelles subfamilies definides sota el seu model. Sota aquesta agrupació podem tenir el Tramitador genèric, el tramitador de Sancions o el de Convenis.

![image](https://github.com/user-attachments/assets/e64f02eb-b3d1-4faa-8f4d-022be52954ee)



## Contingut

**Subfamília**

Descriurem la configuració d'una subfamília i com accedim als diferents catàlegs.

**[Catàlegs Base]**

Definirem aquí els catàlegs necessaris per a que existeixi una subfamília

- Catàleg Família
- Catàleg Workflows (Menú Tramitació)
- Catàleg Menú Informacional
- Catàleg Menú Activitats addicionals
- Catàleg Vistes
- Catàleg Agrupació àmbits
- Catàleg agrupació rols
- Catàleg Policy seguretat accés instancies subfamilia
- Catàleg Lots
- Catàleg Customitzacions

**Catàlegs Extensions CORE**

Definirem aquí els catàlegs CORE que sense ells no podem avançar

- Catàleg Logic Apps
- Catàleg Policies seguretat
- Catàleg Forms i Entitats de dades
- Catàleg Extensions

**Catàlegs altres extensions**

La resta d'extensions són opcionals i el seu ús dependrà del negoci de la subfamilia

- Configuracions de Notificacions
- Configuracions de Pagaments
- Configuracions de Gestió d'ingressos
- Configuracions de Documents
- Noves extensions

# Definició d'Objecte
Tots els objectes (Expedients, registres, catàlegs...) que guardarem dins de l'**arbre de dades** es guardaran seguint l'estructura d'objecte que definim a continuació.

**Estructura base**
```json
{
   "_id" : "Es el id únic de la BBDD per aquesta instancia d'objecte",
   "functionalId": "string: Es el ID funcional que segueix un patró de creació definit",
   "externalId": "string: Opcional, És el ID extern únic sobre el que es vol que es comprovi que no existeix un altre igual",
   "name": "descripció curta del objecte",
   "description": " descripció llarga i explicativa del objecte",
   
   "security" : {
              "family":"codi de la familia",
              "subfamily": "codi de la subfamilia",
              "scopes" : ["llista dels codis dels àmbits assignats"],
              "users" : ["llista dels users assignats"]
              },
   "versio" : {
              "major": "número de la versió",
              "minor": "número de la versió",
              "isCurrent": "true/false: per objectes que usen el versionat indicarà si és la versió principal posant true"
              },
    
   "objectPath": "string: És el path del objecte la BBDD i el calcula el arbre de dades"
   "objectPathS3" : "string: És el path del objecte al S3 en cas de que l'acabem guardant al S3"
   "controlData" : {
                    "creationDate" : "date: creació objecte es posa auto per l'arbre",
                    "lastUpdate" : "date: darrera modificació que posa auto l'arbre amb les dades que li arriben",
                    "creationUser": "usuaris creador que posa auto l'arbre amb les dades que li arriben",
                    "updateUser": "usuari darrera modificació que posa l'arbre amb les dades que li arriben informades al API"
                   },
   "originator" : { // añado este campo necesario para saber de que configuración se crea el objeto

                    "family": "codi Familia del objeto creador"
                    "subfamily": "codi subfamilia creadora"
                    "functionalId" : "id únic de la instancia creadora",
                    "version" : "versió major i major exacta en el moment de la creació",
                   },
   "state" : "string catalogat: és l'estat tècnic per saber si l'objecte està actiu o arxivat i no apareix en les cerques ("enCurs, actiu, arxivat"),
   "status": "string catalogat: és l'estat funcional de l'objecte, en el cas dels catàlegs pot estar en curs o publicat o descatalogat",
   "tags": ["string llista lliure de tags que farem cercables"],
   "data" : {"objecte amb totes les dades particulars estructurades segons catàleg per aquella instancia d'aquella Familia/subfamilia"},
   "specificMetadata" : {"objecte amb totes les dades particulars de metadades que es vulguin afegir per donar context al objecte"},
   "search": {segurament a eliminar},
   "searchSimple": {segurament a eliminar}
  
}
```

El "data" és per tant el lloc on aquella instancia d'aquell objecte agafa sentit, per exemple, si la instancia pertany a la Familia Registres i la subfamilia Grups d'Interès, en el data veurem la informació particular del grup d'interès com pot ser el Titula del grup, el nom del grup, els àmbits en que està interessat... etc.

L'atribut specificMetada incorporarà dades de metadada específiques d'aquell objecte, en el cas dels expedients hi solem incloure la metadada relacionada amb gestió documental.


