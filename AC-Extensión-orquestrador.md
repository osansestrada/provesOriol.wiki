# Introducció

L'extensió orquestrador permet definir fluxos de negoci a través de LogicApps d'Azure. 
Dins de logicApps s'han implementat les següents accions que permeten definir un workflow.

Exemple de workflow en que es poden diferenciar els següents nodes bàsics:
* **Inici**. És el node inicial que espera una trucada i a qui se li han de passar el Objecte (un expedient o un registre) sobre el que es realitzarà tota l'acció.
* **Scope o Fase**. És l'agrupador de tasques que ens serveix per visualitzar les tasques agrupades en fases dins del menú tramitació.
* **Tasca**. Tindrem diferents tipologies de tasques o activitats que són les que executa el flux en cada passa.
* **Fi**. És la darrera tasca del flux que dóna per acabada l'execució del mateix.
![image](https://github.com/user-attachments/assets/fd7ef94d-dd21-4137-9398-ee5a2d63516d)

![image](https://github.com/user-attachments/assets/70eab2b6-5e34-457e-b577-60a4284393e7)

IMPORTANT:
* Els workflows en la mesura del possible haurien de ser curts ja que un cop es llança un workflow ja no es pot modificar el seu flux i pertant tots els expedients en curs en un flux quedaran lligats a la definició d'aquell flux. Una estratègia és dividir un flux llarg en subfluxes que es van cridant a mesura que es necessiten i si es modifica el subflux doncs es 

# Tipologies de tasques

A banda del que hem definit sobre l'inici, el fi i les fases (scopes) tenim un conjunt de tipoligies de tasques que definirem a continuació

## Operacions d'una extensió - o activitat

Una extensió agrupa a un conjunt de funcionalitats relacionades amb un negoci en concret, per exemple els pagaments, les notificacions, la tramitació cap a la carpeta del ciutadà són extensions dins de l'arquitectura del multifamilia i l'arquitectura permet crear noves extensions.

Una extensió conté 'Actions, per exemple l'extensió tramitació conté l'operació notificació i l'operació 


# Integraciones con terceros

# API que expone a terceros