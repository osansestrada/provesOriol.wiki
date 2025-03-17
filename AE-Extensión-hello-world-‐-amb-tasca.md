L'objectiu d'aquest document és descriure el comportament i components de l'extensió helloworld Azure.

L'extensió genèrica generarà un desplegable BASE a partir del qual el propietari de l'extensió podrà modificar. Aquest comportament base inclou:

* la URL d'accés a l'extensió per ser cridada per l'arquitectura que seguirà el model definit
* la pantalla base receptora de la URL que inclou:
  * Botó guardar.
  * Botó tramitar
  * Botó cancel.ar
  * Botó anul.ar
  * Botó lògica pròpia
* Els fluxes logicApp receptors de:
  * crida Start per recuperar la configuració i les dades en cas de que s'hagi ja instanciat l'activitat prèviament i existeixi l'activitat iniciada.
  * Botó tramitar
  * Botó guardar local
  * Botó guardar local i arbre
  * Botó logica propia
* Les operacions base que incorporem dins dels fluxes
  * getconfigData
  * getObjectDataArbre
  * upadateObjectDataArbre
  * getObjectDataIntern
  * upadateObjectDataIntern
  * publishAvis
  * publishAudit
  * Cambio estaodoOrquestado, USER y contexto
* La base de dades (o colección dentro de la BBDD? o tabla Azure) interna amb l'estructura BASE de extensió

# URL d'accés explicació paràmetres

Com tota extensió haurà de publicar sota una URL comú que admet uns paràmetres comuns.

# Pantalla aplicación Hello World

La pantalla tindrà els botons bàsics de tota extensió i un botó específic.

* Botons bàsics:
  * identificar plantilla. És el botó que permet veure el ID de la configuració i de la tasca del flux
  * desar. És el botó que llença el flux de LogicApp de guardar. És l'extensió qui decideix si el guardar persisteix les dades al arbre o només a l'espai propi de l'extensió. El flux que proposarem al desar l'activitat ja no es pot anul.lar. 
  * Tramitar. És el botó que llença el flux de tramitar en LogicApp. És l'extensió qui s'encarrega de decidir què cal fer en aquest flux però caldria que enviés al orquestrador que l'activitat s'ha tramitat. 
  * Cancel.lar. Actualment cancel.lar tan sols provoca sortir de l'activitat sense guardar les modificacions que hi hagi, no cancel.la l'activitat.
  * Anul.lar. Només s'activa per les activitats addicionals no iniciades. Un cop una activitat està en procés, no s'hauria de poder anul.lar i per tant l'activitat l'hauria de deshabilitar. Si al orquestrador se li envia una anul.lació de l'activitat 
  * Botó lógica específica de l'activitat s'ha creat com exemple de crida a un workflow responsable d'implementar la lògica específica de la mateixa.


![image](https://github.com/user-attachments/assets/7443e477-07c2-44d4-8516-2307c2dc4648)



# Operacions base dins de LogicApp

* Les operacions base que qualsevol extensió tindrà disponible alhora de generar el seu workflow són: 
  * getconfigData: recupera les dades de la configuració rebuda
  * getObjectDataArbre : recuperar dades de l'arbre de dades.
  * upadateObjectDataArbre: actualitza dades a l'abre dedades
  * getObjectDataIntern: recupera dades de la BBDD pròpia de l'extensió.
  * upadateObjectDataIntern: actualitza dades de la BBDD pròpia de l'extensió.
  * publishAvis: envía un avís al servei d'avisos del TMF
  * publishAudit: envia una traça d'auditoria funcional.
  * Cambio estaodoOrquestado, USER y contexto: comunica amb l'orquestrador per l'ID de tasca enviant un canvi d'estat, un canvi de USER o canvis en les dades de context.


# Fluxes disponibles

Pendent Yanet: crear un solo flujo logicAPp que tiene un switch para saber qué operación me está llamando (guardar, tramitar, anular, cancel.lar, lógica propia) o implementar un flujo para cada tipo de operación.


# BBDD interna extensió

Pendent Yanet: proproner la BBDD y la manera de provisionar la BBDD propia de la extensión que sea lo más sencillo de provisionar.

# Creació del catàleg interno de configuració de l'extensió.

Durant el procés de creació de tota extensió ens cal un mecanisme pel qual l'extensió publiqui el seu propi catàleg de configuració (Nova subfamilia META de configuracions d'aquesta extensió). 

Es proporcionarà un META ja creat amb la possibilitat de que puguin customitzar la pantalla de dades específiques del seu propi catàleg. En el nostre cas d'exemple, la pantalla crearà una configuració en que simplement li permetrem configuruar el missatge per defecte que li sortirà en la instanciació de l'activitat i l'atribut sobre el que es guardarà en l'arbre de dades.

# Aspectes fora de l'abast d'aquest projecte

Queda fora de l'abast de l'extensió Base que aquesta pugui tenir una vista. 
Queda fora de l'abast de l'extensió Base que aquesta pugui desplegar una vista de menú d'aplicació.
