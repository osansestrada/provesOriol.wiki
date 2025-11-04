# Introducció

L'extensió orquestrador permet definir fluxos de negoci a través de LogicApps d'Azure. 
Dins de logicApps s'han implementat les següents accions que permeten definir un workflow.

Exemple de workflow en que es poden diferenciar els següents nodes bàsics:
* **Inici**. És el node inicial que espera una trucada i a qui se li han de passar el Objecte (un expedient o un registre) sobre el que es realitzarà tota l'acció.
* **Scope o Fase**. És l'agrupador de tasques que ens serveix per visualitzar les tasques agrupades en fases dins del menú tramitació.
* **Tasca**. Tindrem diferents tipologies de tasques o activitats que són les que executa el flux en cada passa.
* **Fi**. És la darrera tasca del flux que dóna per acabada l'execució del mateix.
![image](https://github.com/user-attachments/assets/fd7ef94d-dd21-4137-9398-ee5a2d63516d)


IMPORTANT:
* Els workflows en la mesura del possible haurien de ser curts ja que un cop es llança un workflow ja no es pot modificar el seu flux i pertant tots els expedients en curs en un flux quedaran lligats a la definició d'aquell flux. Una estratègia és dividir un flux llarg en subfluxes que es van cridant a mesura que es necessiten i si es modifica el subflux doncs es 

# Tipologies de tasques o activitats
_Nota: Ens referim a tasques o activitats indistintament. Pel sistema és el mateix. _

A banda del que hem definit sobre l'inici, el fi i les fases (scopes) tenim un conjunt de tipologies de tasques que definirem a continuació

## Tasca tipus: ACTIVITATS d'una extensió 

Aquesta primera tipologia és la més important ja que agrupa a la immensa majoria de les tasques que definirem.

Primer, definirem que és una extensió: una extensió agrupa a un conjunt de funcionalitats relacionades amb un negoci en concret, per exemple els pagaments, les notificacions, la tramitació cap a la carpeta del ciutadà són extensions dins de l'arquitectura del multifamilia i l'arquitectura permet crear noves extensions.

Una extensió conté operacions (actions en l'argot Azure) que per posar uns exemples de cada extensió tindríem:

* Extensió carpeta ciutadana
> * L'operació d'Apunt carpeta per obrir la carpeta
> * L'operació de missatge a la carperta
> * L'operació de requeriment de documentació

* Extensió notificacions
> * L'operació notificació 
> * L'operació múltiples notificacions

Aquestes operacions les definirem a Azure afegint una tasca de tipus "Activitat" que conté els següents paràmetres a configurar:

 
![image](https://github.com/user-attachments/assets/f1daa8af-8dc5-4526-b622-0ce684110ec7)

## Tasca tipus: Subflux

L'objectiu d'aquesta tasca és instanciar un subflux de LogicApps. Tot i que podríem veure aquesta tasca com una activitat de l'extensió orquestrador i de fet veurem que la definició és completament simètrica, preferim que l'usuari vegi l'objecte com un tipus d'objecte diferent a arrastrar ja que a partir d'aquell punt s'instancia un nou flux de LogicApp.

Tindrà els següents paràmetres de configuració:

* name: identifica unívocament la tasca dins del flux
* type: workfl
* subtype: subflux
* ConfigurationFamily: CONF
* Configuration Subfamily: workfl (pendent decidir si és una configuració dins de workfl de tipus subflux o un catàleg nou)
* Configuration functionalID: ID únic del objecte de catàleg que defineix la configuració que instanciarem.
* Configuration Version: versió de la configuració que volem usar.
* Security Policy: El mateix però per la Policy de seguretat de la tasca tipus fase per saber qui pot veure la fase en cas de Mode Manual.

* Mode: Manual / Auto. En mode Auto significa que la logicApp directament cridarà la nova LogicApp a instanciar mentre que Manual el que farà és crear una tasca de Tipus Subflux a la BBDD de tasques amb les dades de la configuració per tal de ser invocada via el botó de nova Fase (ex Nova Alegació) tal i com es pot veure sota. Si s'inicia en AUTO significa que es començarà a generar instancies de tasques segons el workflow definit en el subflux mentre que si es deixa en AUTO, la creació de les tasques associades quedarà pendent del botó iniciar fase. Dins de la configuració del catàleg de subfases tindrem d'altres atributs com si el subflux és múltiple i el nombre màxim de repeticions i si permet o no repeticions concurrents mentre existeixi tasques d'un subflux actiu.

![image](https://github.com/user-attachments/assets/05e0eab8-e31e-41c7-84d7-8cdda9e390e0)

* Object FunctionalID: Al igual que en la tasca anterior tindrem identificats tots els atributs del objecte sobre els que es faràn els canvis.
* Object ID: ID tècnic de seguretat que cal passar a tot objecte per a que pugui fer canvis sobre un objecte de la BBDD.
* Object Family: és la familia a la que pertany el objecte sobre el que es fan els canvis
* Object Subfamily: és la subfamilia a la que pertany el objecte sobre el que es fan els canvis

## Tasca tipus: Flux

La gran diferencia entre un FLUX i un Subflux és que el FLUX crea un nou objecte (FunctionalID) mentre que un Subflux és una flux de LogiApp a qui se li passa ja el ObjectID sobre el que ha d'interactuar. Pertant, la tasca de FLUX permet iniciar un nou FLUX independent que crearà un nou Object FunctionalID sota la configuració pròpia de la seva subfamilia. Caldrà indicar les següents dades:

* Object Familia: La familia de l'objecte a instanciar
* Object subfamilia: la subfamilia de l'objecte a instanciar
* data: és un JSON que contindrà atributs de dades a crear en el moment de la instanciació.
* ambits: opcional, és la llista d'àmbits a assignar l'objecte en la creació
* manager: opcional, és la llista de NIFs a assignar l'objecte en el moment de la creació
* functionalID_Output: opcional, és la ubicació dins del nostre DATA del objectID sobre el que guardarem l'output d'aquesta tasca que ens retornarà el functionalID i el ID tècnic del nou objecte acabat de crear conjuntament amb la seva familia/subfamilia.
* Indicar si es vol que es generi una traça d'objecte relacionat entre el ObjectID acabat de crear i el ObjectID del flux que l'ha instanciat.


## Tasca tipus: getObjectData

L'objectiu d'aquesta tasca és obtenir dades d'un objecte del catàleg d'objectes amb l'objectiu d'usar les dades obtingudes per condicionals, operacions/transformacions i actualitzacions dels objectes directament des del propi flux sense haver de cridar a cap extensió. Tinguem en compte que aquestes operacions es realitzaran de manera automàtica en el moment que s'instancia aquest tipus de tasca i que no hi haurà cap manualitat.

Les dades d'entrada serà:

* Object FunctionalID: sobre el que es volen fer les consultes
* Object Family: és la familia a la que pertany el objecte sobre el que es fan els canvis
* Object Subfamily: és la subfamilia a la que pertany el objecte sobre el que es fan els canvis
* llista d'atributs que es volen recuperar partint de l'arrel del objecte i per tant caldrà que ens indiquin si l'atribut a recuperar és data.xxxx

Com a resultat l'objecte retorna un JSON amb el contingut de cadascun dels atributs que s'hagin indicat dins de la llista d'atributs anterior.

## Tasca tipus: updateObjectData

## Tasca tipus: changeState

## Tasca tipus: changeStatus

## Tasca tipus: updateObject

## Tasca tipus: temps d'espera

## Tasca tipus: temps d'espera

L'objectiu d'aquesta tasca és presentar una pantalla de temps d'espera al usuari. Per la simplicitat de la configuració estaria bé que el usuaru pugui escollir entre configurar les dues dades que es demanen (Data inici + temps d'espera) enlloc de pivotar contra una configuració dels catàleg de configuracions però en alguns casos en que es reutilitza bona part de la configuració sí que s'hauria de poder lligar-ho a una instancia del catàleg de configuracions per tal de que un usuari pugui canviar aquesta configuració d'aquesta tasca en concret via una customització.

## Correo EMILIO funcionamiento atributos CORE orquestador:

<img width="1495" height="677" alt="image" src="https://github.com/user-attachments/assets/3ead5dfc-807d-422a-9eb3-36f093e232ce" />
<img width="1493" height="762" alt="image" src="https://github.com/user-attachments/assets/eaeef2d5-9f54-43f9-8cbb-c9317a0be4b9" />
<img width="1493" height="714" alt="image" src="https://github.com/user-attachments/assets/a0a474c6-7505-4ff4-8313-281e9bc7aeab" />
<img width="1005" height="647" alt="image" src="https://github.com/user-attachments/assets/3f982561-f0d7-4c02-9b10-48cdcdcf0f35" />
<img width="620" height="523" alt="image" src="https://github.com/user-attachments/assets/ac022e19-7a54-4d1b-9ead-7e9a93d610a6" />
<img width="934" height="556" alt="image" src="https://github.com/user-attachments/assets/ac89e27a-014c-45a5-9a93-fc4a2bf46ac9" />
<img width="1492" height="639" alt="image" src="https://github.com/user-attachments/assets/e5b3b70e-8e04-4246-8559-22674d6de4ba" />
<img width="782" height="474" alt="image" src="https://github.com/user-attachments/assets/e1113643-d818-4db7-820a-64f25eb95c90" />
<img width="1306" height="665" alt="image" src="https://github.com/user-attachments/assets/7d61b634-df77-4593-9f6e-acf915416fae" />
<img width="1488" height="723" alt="image" src="https://github.com/user-attachments/assets/05c40145-5315-4669-b88d-4b530b22d59b" />
<img width="721" height="288" alt="image" src="https://github.com/user-attachments/assets/f14013ca-4efe-4a7c-84a1-83a21ae9b38a" />

