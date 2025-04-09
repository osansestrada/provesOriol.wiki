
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
    // Camps relacionats amb la identificació de l'objecte//
   "_id" : "Es el id únic de la BBDD per aquesta instancia d'objecte",
   "functionalId": "string: Es el ID funcional que segueix un patró de creació definit",
   "externalId": "string: Opcional, És el ID extern únic sobre el que es vol que es comprovi que no existeix un altre igual",
   "name": "descripció curta del objecte",
   "description": " descripció llarga i explicativa del objecte",

   // Camps relacionats amb la segmentació de l'objecte//
   "family":"codi de la familia",
   "subfamily": "codi de la subfamilia",
   "scopes" : ["llista dels codis dels àmbits assignats"],
   "users" : ["llista dels users assignats"],
   
   // Camps relacionats amb la versió de l'objecte (pendents de definir)//
   "versio" : {
              "major": "número de la versió",
              "minor": "número de la versió",
              "isCurrent": "true/false: per objectes que usen el versionat indicarà si és la versió principal posant true"
              },
    
   // Camps relacionats amb l'ubicació de l'objecte en un altre repositori (arxivat)//
   "objectPath": "string: És el path del objecte la BBDD i el calcula el arbre de dades"
   "objectPathS3" : "string: És el path del objecte al S3 en cas de que l'acabem guardant al S3"

   // Camps relacionats amb el CRUD de l'objecte//
   "controlData" : {
                    "creationDate" : "date: creació objecte es posa auto per l'arbre",
                    "lastUpdate" : "date: darrera modificació que posa auto l'arbre amb les dades que li arriben",
                    "creationUser": "usuaris creador que posa auto l'arbre amb les dades que li arriben",
                    "updateUser": "usuari darrera modificació que posa l'arbre amb les dades que li arriben informades al API"
                   },

   // Camp amb la informació de la subfamilia i versió que va originar l'objecte (pendent implementar)//
   "originator" : { // añado este campo necesario para saber de que configuración se crea el objeto

                    "family": "codi Familia del objeto creador"
                    "subfamily": "codi subfamilia creadora"
                    "functionalId" : "id únic de la instancia creadora",
                    "version" : "versió major i major exacta en el moment de la creació",
                   },

   // Campos comunes varias funcionalidades//
   "status" : "string catalogat: és l'estat tècnic per saber si l'objecte està actiu o arxivat i no apareix en les cerques ("enCurs, actiu, arxivat"),
   "state": "string catalogat: és l'estat funcional de l'objecte, en el cas dels catàlegs pot estar en curs o publicat o descatalogat",
   "tags": ["string llista lliure de tags que farem cercables"],
   "processingMode": "Auto/Manual",
   "relationshipExpedients": "creo que lo usa la funcionalidad de expedientes relacionados",
   "exportDate": "creo que lo usa la funcionalidad de exportar expedientes para saber cuando se exportó por última vez",
   "exportDateSocrata": "creo que lo usa la funcionalidad de exportar expedientes a Socrata para saber cuando lo exportó",   

   //Conté com DATA les dades particulars de l'objecte i com specificMetada un espai per dades més de definició de l'objecte en el cas dels expedients les dades de Aresta//
   "data" : {"objecte amb totes les dades particulars estructurades segons catàleg per aquella instancia d'aquella Familia/subfamilia"},
   "specificMetadata" : {"objecte amb totes les dades particulars de metadades que es vulguin afegir per donar context al objecte"},

   //Valorar si els search i searchSimple s'eliminen amb el nou sistema de cerca//
   "search": {segurament a eliminar},
   "searchSimple": {segurament a eliminar}
  

   //INFO que hem vist que existeix actualment d'altres processos COMUNS i que entenem que caldria mantenir//
   "identificador": "suele llevar el ID principal, un NIF o algo representativo de ese objecto, en Sanciones el ID del infractor",
   "procedure": "????? Preguntar a Minsait si se usa para algo",
   "versionHistory": "????? Preguntar a Minsait si se usa para algo",
   "security": {atributo complejo con permisos por ROLES asociados al objeto en cuestión. Revisar, creo que esto debe estar en tareas pero no aquí},
   "date": "????? Preguntar a Minsait",
   "dateFinalized": "????? Preguntar a Minsait",
   "dateUpdated": "????? Preguntar a Minsait",
   "documents": "????? Preguntar a Minsait. Creo que siempre está a nulo, no es el documents de dentro del MODEL"

}
```

**Respuesta de MINSAIT:**

"exportDate": se utiliza a instancia de MS-gestio-masiva para que la descarga de muchos expedientes se haga paginada
"exportDateSocrata":  se utiliza a instancia de MS-gestio-masiva para que la descarga para dadesOebertes de muchos expedientes se haga paginada
"dateUpdated": se utiliza a instancia de MS-gestio-masiva para filtrar en las descargas incrementales y no se actualiza cuando la propia descarga modifica el expediente, por esto no se utiliza la fecha de processInfo
"versionHistory": no se explota ni consultan otros servicios, lo actualiza el MS-configurador
el resto de datos, no se explotan no hay ningun micro que los consulte o solicite su actualización per sé
"identificador":  no se explota ni consultan otros servicios, lo actualiza MS-gestio-dades
"procedure":  no se explota ni consultan otros servicios, se carga al crear el expediente a instancias de MS-Orquestrador
"versionHistory": no se explota ni acceden otros servicios, se actualiza instancias de MS-configurador
"date":  dato técnico, actualmente ningun micro explota el dato, se carga al crear el expediente a instancias de MS-Orquestrador
"dateFinalized":  dato técnico, actualmente ningun micro mantiene o explota el dato,
"documents": NO SE USA


El "data" és per tant el lloc on aquella instancia d'aquell objecte agafa sentit, per exemple, si la instancia pertany a la Familia Registres i la subfamilia Grups d'Interès, en el data veurem la informació particular del grup d'interès com pot ser el Titula del grup, el nom del grup, els àmbits en que està interessat... etc.

L'atribut specificMetada incorporarà dades de metadada específiques d'aquell objecte, en el cas dels expedients hi solem incloure la metadada relacionada amb gestió documental.

# Definició d'un nou tipus d'objecte de catàleg

Quan es crea una nova extensió o en les pròpies definicions dels objectes bàsics o core de catàlegs, s'ha de crear el METAMODEL de tipus subfamila de configuració que ens vagi definint com seran les instancies d'aquest nou objecte de catàleg. Aquest METAMODEL de subfamilia és una definició que controla el propietari del catàleg i que com diem defineix tan el workflow de creació del mateix com l'estructura de dades que el defineixen. 

El flux que se sol configurar per tot nou catàleg d'extensions serà el flux Base senzill de configuració que té aquesta definició amb una tasca de dades genèriques i una pantalla de dades específiques que en paral·lel es pot anar modificant mentre es passa a PROVES.

![image](https://github.com/user-attachments/assets/2342c589-4807-467c-a596-a763af9da698)


## Cicle de vida d'un catàleg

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
