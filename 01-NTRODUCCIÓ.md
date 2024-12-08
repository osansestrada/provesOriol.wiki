# Benvingut al Catàleg de Configuracions

Aquest document descriu tot el catàleg de configuracions, incloent les dades que cal definir en format JSON i el significat de cadascuna d'elles indicant també la pantalla que dissenyarem per donar cobertura a la dada de configuració.

## La subfamília com l'epicentre

La subfamília és l'epicentre al voltant del qual s'estructuren els catàlegs. El gràfic següent ens mostra les relacions de la subfamília amb la resta de catàlegs ja que justament la subfamilia és el centre de l'arquitectura i fa ús dels catàlegs per definir-se.
Per gestionar la seva definició cada instancia de subfamilia usarà el METAMODEL de construcció de subfamílies que més s'ajusti a la seva necessitat. De Metamodels de construcció de subfamilies podem tenir de diferents classes:

- Model genèric que ens permetrà definir qualsevol nova família des de zero o aquells tramitadors específics. Sota aquest paradigma podem tenir el tramitador de NESE o el tramitador SIETCAT del SOC.
- Models Base "Família". Aquests estan lligats a un model base de família i ens donen certa capacitat de configurar però ens simplifiquen la seva configuració i ens permeten homogeneïtzar totes les subfamílies sota el seu paraigües permeten millores que afectin a totes aquelles subfamilies definides sota el seu model. Sota aquesta agrupació podem tenir el Tramitador genèric, el tramitador de Sancions o el de Convenis.

![image](https://github.com/user-attachments/assets/e64f02eb-b3d1-4faa-8f4d-022be52954ee)



## Contingut

### Subfamília
Descriurem la configuració d'una subfamília i com accedim als diferents catàlegs.

### Catàlegs BASE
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

### Catàlegs Extensions CORE
Definirem aquí els catàlegs CORE que sense ells no podem avançar

- Catàleg Logic Apps
- Catàleg Policies seguretat
- Catàleg Forms i Entitats de dades
- Catàleg Extensions

### Catàlegs altres extensions
La resta d'extensions són opcionals i el seu ús dependrà del negoci de la subfamilia

- Configuracions de Notificacions
- Configuracions de Pagaments
- Configuracions de Gestió d'ingressos
- Configuracions de Documents
- Noves extensions


## Introducció

En aquest document, trobaràs una descripció detallada de les configuracions necessàries per al nostre sistema. Cada configuració es defineix en format JSON, i explicarem el significat de cada camp.

## Estructura de les Configuracions

Les configuracions les estructurarem de la següent manera:

- Breu descripció del objectiu de la configuració
- Un exemple JSON de la configuració que ens permeti entendre la complexitat 

```json
{
   "definition" : "mostrarem exemples de JSON les estructures de les dades a configurar i que cal mantenir aquella dada estruturada dins del DATA del objecte del catàleg que estiguem configurant"
    
}
```

- Descripció dels camps més rellevants de la configuració i d'aquells que poden prendre uns valors predeterminats d'una llista.
- Wireframe exemple de pantalla que es condigurarà per donar cobertura a la configuració