L'extensió carpeta té moltes operacions:

![image](https://github.com/user-attachments/assets/2870d399-ebbf-4e46-9632-e4e84f22107c)

# Catàleg FORMULARIS GSIT

Els formularis GSIT permeten configurar la manera en la que s'ha de tractar un formulari amb dades i documents que ens arribi del ciutadà volcant als expedientes les dades i documents rellevants dels mateixos. 

En aquesta configuració s'especifica com es transformen les dades dels formularis dels ciutadans en dades que entenen els expedients del tramidor mltifamilia.

Al ser un catàleg tindrem un objecte complex com qualsevol objecte amb les seves dades comuns com són el functionalID i els estats i les dades no comuns incloses dins del DATA. En aquest apartat ens fixarem sobretot en el DATA Però també en el functionalID ja que necessitarem crear-lo d'una manera específica.

Enllaç amb el detall : 

~~~json

{  "_id": "",
  "functionalID" : ///idealmente formado por el código del trámite/modalidad sobre la que se genera la configuración. 

Por lo tanto no usaran el FORMs normal de alta de catálogo sinó que deberan incluir ese codigo de trámit + 
la modalidad para que creemos ese functionalID y así evitar duplicados de configuraciones de formularios GSIT.

  "data" : {

             
            "messages": {
                          "ABRE" : "",
                          "CADUCAT" : "",
                          "ACCEPTA" : "",
                          "REBUTJAT" : ""
                      },
             "petitioner" : "INFEST", //
             "modality" : "SOLC", //
             "activityId" : 10000, // a ver como lo ligamos con la tarea de SAFATA de entrada del workflow logicApp asociada...
             
             "documentType" : "1",
             "documentTypeAcusamentRebuda" : "1",
             "forCreation" : true,
             "autoConsolidate" : true,
             "scopes" : {
             "jsonPath" : null
             },
          "mapFields" : [
            {
              "name": "sollicitant$00001$padro$municipiCodINE10",
              "xpath": "/PICA_GRO_BO_SOLLICITUD/Cos/Contingut/DadesParticulars/AdrecaEmpadronament/Adreca/codiINE10",
              "label": "Codi INE10",
              "mandatory": true,
              "type": "text",
              "position": 1,
              "component": "input",
              "size": "m"
           },
           {
             "name": "reagrupacio",
             "xpath": "/PICA_GRO_BO_SOLLICITUD/Cos/Contingut/DadesParticulars/BlocPersonesAgrupacio",
             "label": "Taula Persones a reagrupar",
             "mandatory": false,
             "type": "table",
             "position": 5,
             "component": "table",
             "size": "l",
             "mapColumns": [
                       {
                         "source": "NombrePersonesAgrupar",
                         "target": "nom"
                         },
                      {
                        "source": "TramEdatPersonesAgrupar",
                        "target": "naixement$dataLectura"
                      }
                    ]
           }
        ],
    "mapPeople" : [
                    {"source":"requeridor", "target":"sollicitant"},
                    {"source":"contacte", "target":"personadeContacte"}
                ],
   "mapDocuments" : [
                     {"source":"default", "target":1}
                  ]
}

}


~~~~
