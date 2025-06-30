
Definirem aquí els catàlegs relacionats amb l'orquestador actual.

# NOVA ARQUITECTURA
Definim primer l'arquitectura actual i l'arquitectura futura:

## ARQUITECTURA ACTUAL
![image](https://github.com/user-attachments/assets/25c8e153-5bf7-4a88-a8dd-6f4508d492d0)

## NOVA ARQUITECTURA TREBALLANT amb l'antiga
La part de la lògica de workflow que ara ofereix el Micro d'orquestrador passa a fer-se amb LogicApps

![image](https://github.com/user-attachments/assets/76162baa-7d06-4d5f-bce1-e0292cd27472)

## Arquitectura de dades Orquestrador
Lògica de dades entre Orquestrador, Arbre de dades i Extensions (tasques)
![image](https://github.com/user-attachments/assets/8a343447-5228-4ae4-b36e-1c5eb192b7ed)

# Catàleg Workflows (Logic Apps) -- CONF_WRFL
El catàleg de workflows usa el producte d'Azure Logic Apps per definir els workflows dels procediments amb les seves Fases i Tasques.
Exemple de workflow a LogiApps
![image](https://github.com/user-attachments/assets/f20ba17e-3f64-4a8d-b701-f8b14d0a7a04)

Usa també pantalles de formIO per definir la configuració de cadascuna de les tasques que són d'un tipus o extensió.


Pendent visualitzar el contingut del JSON que es guardarà dins d'aquests objectes de catàleg.


# Catàleg de configuracions d'orquestració
Aquest document descriu tot el catàleg de configuracions de l'orquestrador per les seves diferents funcionalitats dins del catàleg de configuracions

## Terminis i avisos

Dins d'una activitat tenim la capacitat de configurar uns terminis i uns avisos lligats als terminis. En l'exemple del Sancionador veiem configurats dos terminis i dos avisos associats a cadascun dels terminis. Un primer avís indicant que el termini està a punt de vèncer i un altre en que indica que el termini està vençut.

L'orquestrador generarà un avís al mòdul d'avisos sempre que es compleixi el termini i no s'hagi assolit l'indicador de que s'ha assolit la fita.

```json

"avisos": [
                {
                    "tipus": "Termini pròxim",
                    "descripcio": "El termini %s està a punt de complir a data %s",
                    "esdeveniment": "Queden pocs dies perqué el termini quedi exhaurit",
                    "destinatari": null
                },
                {
                    "tipus": "Termini exhaurit",
                    "descripcio": "El termini %s s’ha complert a data %s",
                    "esdeveniment": "S'ha exhaurit un termini",
                    "destinatari": null
                }
            ],
"terminis": [
                {
                    "label": "PRESCRIPCIÓ INFRACCIÓ",
                    "inici": "dataInfraccio",
                    "dataFi": "dataPrescripcioInfraccio",
                    "assoliment": "acordInici$notificacio$dataPractica",
                    "tipus": "multiactivitat",
                    "advertencia": {
                        "tipusCalculAdvertencia": "calculat",
                        "diasAdvertencia": 0,
                        "calculAdvertencia": {
                            "origen": "gravetatInfraccioCalculadaLectura",
                            "valors": {
                                "Molt greu": 90,
                                "Greu": 60,
                                "Lleu": 60
                            }
                        }
                    },
                    "calculateDateEnd": {
                        "terminiCalculateEnd": 0,
                        "terminiPeriodicity": "YEARS",
                        "calculateEnd": {
                            "origen": "gravetatInfraccioCalculadaLectura",
                            "valors": {
                                "Molt greu": 3,
                                "Greu": 2,
                                "Lleu": 1
                            }
                        }
                    }
                },
                {
                    "label": "PRESCRIPCIÓ SANCIÓ",
                    "inici": "pagament$notificacioCartaPagamentLiquidacio$dataPractica",
                    "dataFi": "dataPrescripcioSancio",
                    "assoliment": "pagament$dataPagament",
                    "tipus": "multiactivitat",
                    "advertencia": {
                        "tipusCalculAdvertencia": "directe",
                        "diasAdvertencia": 180
                    },
                    "calculateDateEnd": {
                        "terminiCalculateEnd": 0,
                        "terminiPeriodicity": "YEARS",
                        "calculateEnd": {
                            "origen": "gravetatInfraccioCalculadaLectura",
                            "valors": {
                                "Molt greu": 3,
                                "Greu": 2,
                                "Lleu": 1
                            }
                        }
                    }
                }



```

Estructuralment un avís conté uns camps que són sempre els mateixos i de tipus String però pel cas dels avisos lligats a terminis s'ha afegit aquest "%s" dins de la descripció que permet particular l'avís al termini concret.

```json
{
    "tipus": "Termini pròxim",
    "descripcio": "El termini %s està a punt de complir a data %s",
    "esdeveniment": "Queden pocs dies perqué el termini quedi exhaurit",
    "destinatari": null
}
```
//Revisar amb l'equip de configuració per a que redactin tots els camps amb el seu significat.


## Conditional

Els condicionals ens serveixen per decidir un cop es completa una activitat per quin camí seguir. Hi ha condicions que són manuals i el usuaris és a qui se li mostren els dos camins i ha d'escollir un mentre que hi ha condicions que són automàtiques en base a unes dades de negoci.
Actualment els conditionals conformen el seu propi Type: "Conditional" i no tenen un activitytype

### Conditional Manual

Actualment el condicional manual està lligat directament a la tasca i caldria reconduir-ho per tal de que algunes condicions es puguin customitzar.

```json
{
      "id": 32,
      "type": "Conditional",
      "parentId": [
        26
      ],
      "options": [
        34,
        33
      ],
      "grade": "required"
    },

```

Com veiem en l'exemple de tasca tipus condicional, el que caldria incloure en el config és simplement l'atribut "options" que indica el ID de les tasques sobre les que caldria realitzar escollir. Aquest ID li permet saber al sistema quin es el NOM de la tasca que se li mostrarà al usuari per tal de que pugui escollir una o una altra.

### Conditional AUTO

La configuració de les tasques AUTO admeten la següent configuració:


```json
{ 
      "id": 511,
      "type": "Conditional",
      "parentId": [
        75
      ],
      "grade": "required",
      "options": [
        74,
        40
      ],
      "forceFindParent": true,
      "config": {
        "name": "alegacions$#$documents",
        "condition": "size_major_equals",
        "valueToCompare": 1,
        "chosen": 74
      }
    }


```

En aquest cas, l'estructura que caldria incloure en la configuració és la següent:

```json
{     
     "options": [74,40 **/indica la llista tasques possible**],
      "forceFindParent": true, **/Preguntar minsait el significat pero pot valdre true o false**
      "forceNoCloseParent": true, **/Preguntar minsait el significat pero pot valdre true o false**
      "config": {
        "name": "pagament$infraccio$ingresAutoliquidacio$estat", **/Atribut de la base de dades sobre el que es fa el càlcul**
        "condition": "equals", /pot prendre valors de "equals", "major", "minor" o "size_major_equals" que s'usa per comparar amb una llista quants elements té.
        "valueToCompare": "PAID_OUT", /valor amb el que comparar
        "chosen": 57                  /Tasca escollida en cas de que la condició sigui TRUE.
      }
}
```

## Temps d'espera

La tasca de temps d'espera és del Type: "Activity" amb l'ActivitySubtype = "termini". És una tasca que permet que el fluxe s'aturi fins que passin aquells dies autotramitant-se en cas de que aquells dies hagin finalitzat. //Revisar si en alguns casos la configuració és que els apareix la tasca pendent d'ells i l'han de tramitar.
Dins del config de la tasca trobem aquests camps de configuració

```json
{
  "fieldName": "propostaResolucio$notificacio$dataPractica", /Nom de camps de tipus data que s'usarà per calcular els dies a esperar a partir d'aquella data
  "fieldTitle": "Pràctica de la notificació de la proposta de resolució", /Missatge que volem que aparegui a la pantalla
  "waitingDays": 25, /Numèric amb el nombre de dies a esperar i per tant que la tasca no es posarà pendent d'usuari fins llavors.
  "allowIgnore": true /Booleà que indica si es pot tramitar abans de complir el termini o no.
  "autoProcess": true, /Indica si la tasca s'ha d'autoprocessar al expirar el termini. //Actualment el camp està a nivell de tasca i no dins de la config i per tant si usem el codi actual no trobarà la dada.
}
```

Un temps d'espera pot incloure una pantalla:

```json
"config": {
      "fieldName": "resolucio$notificacio$dataPractica",
      "fieldTitle": "Pràctica de la notificació de la resolució",
      "waitingDays": 2,
      "allowIgnore": true,
      "activitySubtype": "gestioDades",
      "forms": [
        {
          "name": "Termini per presentar reclamacions prèvies",
          "title": "Termini per presentar reclamacions prèvies",
          "multiple": true,
          "description": "Termini per presentar reclamacions prèvies",
          "position": 1,
          "typeComponent": "panel",
          "attributes": [
            {
              "attributeId": 9000,
              "name": "campDeProves",
              "label": "Camp de proves",
              "component": "boolean",
              "size": "s",
              "position": 1,
              "disabled": false
            }
          ]
        }
      ]
}
```
## Tasques Multifples



# Catàleg Policies seguretat

# Catàleg Forms i Entitats de dades

# Catàleg Extensions