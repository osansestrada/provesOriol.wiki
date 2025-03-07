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

## ACTIVITATS d'una extensió 

Aquesta primera tipologia és la més important ja que agrupa a la immensa majoria de les tasques que definirem.

Primer, definirem que és una extensió: una extensió agrupa a un conjunt de funcionalitats relacionades amb un negoci en concret, per exemple els pagaments, les notificacions, la tramitació cap a la carpeta del ciutadà són extensions dins de l'arquitectura del multifamilia i l'arquitectura permet crear noves extensions.

Una extensió conté operacions (actions en l'argot Azure) que per posar uns exemples de cada extensió tindríem:

* Extensió carpeta ciutadana
* * L'operació d'Apunt carpeta per obrir la carpeta
* * L'operació de missatge a la carperta
* * L'operació de requeriment de documentació

* Extensió notificacions
* * L'operació notificació 
* * L'operació múltiples notificacions

Aquestes operacions les definirem a Azure afegint una tasca de tipus "Activitat" que conté els següents paràmetres a configurar:

 
* "name": "dades-especifiques",
* "type": "Forms",
* "subtype": "Submit",
                                "mode": "MANUAL",
                                "objectFunctionalId": "@triggerBody()?['object']?['functionalId']",
                                "objectId": "@triggerBody()?['object']?['id']",
                                "family": "@triggerBody()?['family']",
                                "subfamily": "@triggerBody()?['subfamily']",
                                "assigned": "USUARI",
                                "configurationFamily": "CONF",
                                "configurationSubfamily": "FORM",
                                "configurationFunctionalId": "CONF_FORMSS_0000000004",
                                "configurationSecurityFamily": "CONF",
                                "configurationSecuritySubfamily": "SECTSK",
                                "configurationSecurityFunctionalId": "CONF_SECTSK_0000000002",
                                "callbackUrl": "@listCallbackUrl()",
                                "ConfigurationVersion": "1.0",
                                "ConfigurationSecurityVersion": "1.0"
                            },

# Integraciones con terceros

# API que expone a terceros