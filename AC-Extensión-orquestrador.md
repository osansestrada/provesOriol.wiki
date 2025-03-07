# Introducció

L'extensió orquestrador permet definir fluxos de negoci a través de LogicApps d'Azure. 
Dins de logicApps s'han implementat les següents accions que permeten definir un workflow.

Exemple de workflow en que es poden diferenciar els següents nodes bàsics:
* **Inici**. És el node inicial que espera una trucada i a qui se li han de passar el Objecte (un expedient o un registre) sobre el que es realitzarà tota l'acció.
* **Scope**. És l'agrupador de tasques que ens serveix per visualitzar les tasques agrupades dins del menú tramitació.
* **Tasca**. Tindrem diferents tipologies de tasques o activitats que són les que executa el flux en cada passa.
* **Fi**. És la darrera tasca del flux que dóna per acabada l'execució del mateix.

![image](https://github.com/user-attachments/assets/70eab2b6-5e34-457e-b577-60a4284393e7)

IMPORTANT:
* Els workflows en la mesura del possible haurien de ser curts ja que un cop es llança un workflow ja no es pot modificar el seu flux i pertant tots els expedients en curs en un flux quedaran lligats a la definició d'aquell flux. Una estratègia és dividir un flux llarg en subfluxes que es van cridant a mesura que es necessiten i si es modifica el subflux doncs es 

# Tipologies de tasques


## Tasca tipus: Operació d'una extensió

Una extensió agrupa a un conjunt de funcionalitats relacionades amb un negoci en concret, per exemple els pagaments, les notificacions, la tramitació cap a la carpeta del ciutadà...
Una extensió conté operacions, per exemple l'extensió notificacions conté l'operació notificació i l'operació 


# Integraciones con terceros

# API que expone a terceros