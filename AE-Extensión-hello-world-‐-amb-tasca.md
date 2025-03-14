L'objectiu d'aquest document és descriure el comportament i components de l'extensió helloworld Azure.

L'extensió genèrica generarà un desplegable BASE a partir del qual el propietari de l'extensió podrà modificar. Aquest comportament base inclou:

* la URL d'accés a l'extensió per ser cridada per l'arquitectura que seguirà el model definit
* la pantalla base receptora de la URL que inclou:
  * Botó guardar.
  * Botó tramitar
  * Botó canelar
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

Lo que esperaba:









**Estructura base**
```json