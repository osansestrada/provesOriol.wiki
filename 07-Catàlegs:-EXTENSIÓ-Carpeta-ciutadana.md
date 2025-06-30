L'extensió carpeta té moltes operacions:

![image](https://github.com/user-attachments/assets/2870d399-ebbf-4e46-9632-e4e84f22107c)


**IMPORTANT: pendent decidir si tindrem 1 únic catàleg amb Operacions o 6 catàlegs independents un per cada operació. Amb un únic es compliquen les parts informacionals ja que aquests no entenen de lògica i per tant no pot ser que en un catàleg de alta carpeta pugui per informacional modificar dades de canvis d'estat o de documents. Jo m'inclino més per un catàleg per cada operació ja que segueix el patró establert**

# 1 Catàleg FORMULARIS GSIT

Els formularis GSIT permeten configurar la manera en la que s'ha de tractar un formulari amb dades i documents que ens arribi del ciutadà volcant als expedientes les dades i documents rellevants dels mateixos. No està lligada a una tasca directament tot i que en el workflow haurem de disposar d'una tasca d'alta carpeta per gestionar les possibles altes manuals i per crear el channel associat a l'entrada d'aquest formulari.

En aquesta configuració s'especifica com es transformen les dades dels formularis dels ciutadans en dades que entenen els expedients del tramidor mltifamilia.

Al ser un catàleg tindrem un objecte complex com qualsevol objecte amb les seves dades comuns com són el functionalID i els estats i les dades no comuns incloses dins del DATA. En aquest apartat ens fixarem sobretot en el DATA Però també en el functionalID ja que necessitarem crear-lo d'una manera específica.

Enllaç amb el detall : 

~~~json

{  "_id": "",
  "functionalID" : ///idealmente formado por el código del trámite/modalidad sobre la que se genera la configuración. 

Por lo tanto no usaran el FORMs normal de alta de catálogo sinó que deberan incluir ese codigo de trámit + 
la modalidad para que creemos ese functionalID y así evitar duplicados de configuraciones de formularios GSIT.

  "data" : {

            "subfamily" : "TDSANINTERIOR", // Actualmente no existe pero lo necesitamos para saber contra qué Subfamily hay que mapear este formulario 
            "activityType" : "formulari" //
            "messages": {  // mensajes a enviar a la carpeta en el momento de recepción, en caso de que un requerimiento haya caducado, en caso de que se acepte el formulario o en caso de que no se acepte. Revisar si solo aplica a los Requerimientos de Formulario o aplica a TODO.
                          "ABRE" : "",
                          "CADUCAT" : "",
                          "ACCEPTA" : "",
                          "REBUTJAT" : ""
                      },
             "petitioner" : "INFEST", //Trmaite GSIT sirve para crear el functionalID....revisar ja que el petitioner te un altre signat en d'altres operacions.
             "modality" : "SOLC", //Modalitat GSIT sirve para crear el functionalID concatenando con petitiones. Una vez creado no se puede modificar.
             "activityId" : 10000, // a ver como lo ligamos con la tarea de SAFATA de entrada del workflow logicApp asociada...
             "nomFormulari" : "Sol·licitud d'informe d'estrangeria.", 
             "documentType" : "1", //Hay que transformar en TD-XXX-XXX
             "documentTypeAcusamentRebuda" : "1", //Hay que transformar en TD-XXX-XXX
             "forCreation" : true,
             "autoConsolidate" : true, //No confundir con AutoCommit. Yo creo que en este caso es necesario aquí.
             "skipPetitionerValidation" : true,
             "skipRequerimentValidation" : true,

             "scopes" : {
                            "jsonPath" : "$.sollicitudGsit.Cos.Contingut.DadesParticulars.provincia"
             },
             "mapFields" : [ //Mapeo de campos a datos de expediente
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
                     {"source":"default", "target":1},
                     {"source" : "TD06-013-003", "target" : 254} // El target pasará a ser un TXX-XXX-XXX
                  ]
          }
         "paymentEntity" : "pagament$infraccio",
         "channelPath": "acordInici",
         "instanceAction" : [
                            101,
                            102
                            ]

}


~~~~


![image](https://github.com/user-attachments/assets/a19385c2-ba17-48bc-8011-700474593172)
![image](https://github.com/user-attachments/assets/712bc236-e497-4cf8-b0b0-106a811830d0)
![image](https://github.com/user-attachments/assets/88d8a512-8ab4-4c7f-8d46-0012977b9e81)
![image](https://github.com/user-attachments/assets/3294b44c-f732-4fbf-9d8b-8ddfa84281fa)
![image](https://github.com/user-attachments/assets/a81ee567-7749-429a-9d33-e8fe3cd22447)
![image](https://github.com/user-attachments/assets/0b6a89e2-0011-404c-95a2-52d1ffc39263)
![image](https://github.com/user-attachments/assets/518c30b8-47b2-433f-80bd-0a84af7752c6)


# 2 Catàleg Alta Carpeta
IMPORTANT: la configuración de ALTA carpeta actualmente solo tiene cierta config en los automatismos. Proponemos incorporar a la Alta Carpeta (activitySubtype : channel) la configuración que actualmente reside a nivel de subfamilia. Así, dentro del config tendriamos:

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/435297~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/435297~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{color:black;
	font-size:6.5pt;
	font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border:1.0pt solid #C0C6D0;
	background:#F3F4F7;
	mso-pattern:black none;
	white-space:normal;
	padding-left:12px;
	mso-char-indent-count:1;}
.xl66
	{color:black;
	font-size:6.5pt;
	font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border-top:1.0pt solid #C0C6D0;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	background:#F3F4F7;
	mso-pattern:black none;
	white-space:normal;
	padding-left:12px;
	mso-char-indent-count:1;}
.xl67
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:1.0pt solid #C0C6D0;
	white-space:normal;}
.xl68
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	white-space:normal;}
.xl69
	{font-size:6.0pt;
	font-family:"Times New Roman", serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	white-space:normal;}
.xl70
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:justify;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:1.0pt solid #C0C6D0;
	white-space:normal;}
.xl71
	{color:red;
	font-size:6.5pt;
	font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid #C0C6D0;
	border-right:none;
	border-bottom:none;
	border-left:1.0pt solid #C0C6D0;
	background:yellow;
	mso-pattern:black none;
	white-space:normal;}
.xl72
	{color:red;
	font-size:6.5pt;
	font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid #C0C6D0;
	border-right:none;
	border-bottom:none;
	border-left:none;
	background:yellow;
	mso-pattern:black none;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


Nombre | Modalidad   (activitySubtype) | Descripción | Tipo de Valor | Obligatorio | SOLO AUTO | Valores Permitidos | Ejemplo de   configuración
-- | -- | -- | -- | -- | -- | -- | --
fullAutoCommit | Todos | La actividad propaga los   datos al árbol de datos cuando se ha producido una modificación | Boolean | SI |   | true\|false | "fullAutoCommit": true
automationChannelName | channel | Nombre del canal por   defecto (Tramitación auto. y manual)) en alta carpeta | String | SI |   |   | "automationChannelName":   "Principal"
automation   PetitionerChannel | channel | Parte interesada contra la   que se abrirá el canal de alta carpeta (Tramitación auto.) | String | Solo en caso de AUTO | AUTO |   | "automationPetitionerChannel":   "infractor$00001",
automationAvisCiutada | channel | Se activa o desactiva el   flga de "avís al ciutadà" en alta carpeta (Tramitación auto.) | String | Solo en caso de AUTO | AUTO | "Si"\|"No" | "automationAvisCiutada":   "No"
retriesNumber | Todos | Número de reintentos de la   actividad (Tramitación auto.) | Number | Solo en caso de AUTO | AUTO |   | "retriesNumber": 3
searchChannel | channel | En Alta Carpeta, en   instanciación asocia el canal generado en la creación del expediente | Boolean | No |   | true\|false |  
channelPath | Todos | La actividad recupera el   canal más antiguo del path del árbol configurado. Si no se informa ningún   path, se recuperarà del listado de canales por defecto (model.channels) | String | No |   |   | "channelPath": "acordInici"
docTypeEvidencia | channel | Alta carpeta evidencia EACAT | Number | Si, pero pondremos un atributo   tecnico no modificable |   |   | "docTypeEvidencia": 309
CAMPOS A AÑADIR POR ORIOL SANS que dejaran de estar en   Subfamilia como lo estan ahora
petitioner | channel | Codi d'organisme PICA sobre el   que es farà la petició d'alta carpeta | string | SI |   | 8 char | "petitioner":   "1DPBE000",
procedure | channel | codi del tràmit GSIT | string | SI |   | 6 char | "procedure":   "INFEST"
modality | channel | modalitat del tràmit GSIT | string | SI |   | 4 char | "modality":   "SOLC"
version | channel | versió del tràmit GSIT a donar   d'alta | string | SI |   | numèric 6 dígits | "version":   "202401"



</body>

</html>







# 3 Catàleg canvi d'estats carpeta

Els atributs associats a canvis d'estat a la carpeta són aquests:

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/435297~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/435297~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{color:black;
	font-size:6.5pt;
	font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border:1.0pt solid #C0C6D0;
	background:#F3F4F7;
	mso-pattern:black none;
	white-space:normal;
	padding-left:12px;
	mso-char-indent-count:1;}
.xl66
	{color:black;
	font-size:6.5pt;
	font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border-top:1.0pt solid #C0C6D0;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	background:#F3F4F7;
	mso-pattern:black none;
	white-space:normal;
	padding-left:12px;
	mso-char-indent-count:1;}
.xl67
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:1.0pt solid #C0C6D0;
	white-space:normal;}
.xl68
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	white-space:normal;}
.xl69
	{font-size:6.0pt;
	font-family:"Times New Roman", serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	white-space:normal;}
.xl70
	{font-size:6.5pt;
	font-family:"Courier New", monospace;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


Nombre | Modalidad   (activitySubtype) | Descripción | Tipo de Valor | Obligatorio | Solo AUTO | Valores Permitidos | Ejemplo de   configuración
-- | -- | -- | -- | -- | -- | -- | --
fullAutoCommit | Todos | La actividad propaga los   datos al árbol de datos cuando se ha producido una modificación | Boolean | Sí |   | true\|false | "fullAutoCommit": true
retriesNumber | Todos | Número de reintentos de la   actividad (Tramitación auto.) | Number | Sí |   |   | "retriesNumber": 3
status | changeStatus | Estado a dejar el   expediente cuando se procesa un AT "activityType":   "changeStatus" | Change Status | Sí |   | Están definidos en   el mind 6.4 Estados Expediente - changeStatus | "status":   "pedentPropostaResolucio"
channelPath | Todos | La actividad recupera el   canal más antiguo del path del árbol configurado. Si no se informa ningún   path, se recuperarà del listado de canales por defecto (model.channels) | String | No |   |   | "channelPath": "acordInici"



</body>

</html>



# 4 Catàleg requeriment doc o formulari

La configuració del CONFIG de requeriments de documents o formularis necessita aquesta atributs:


<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/435297~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/435297~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{color:black;
	font-size:6.5pt;
	font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border:1.0pt solid #C0C6D0;
	background:#F3F4F7;
	mso-pattern:black none;
	white-space:normal;
	padding-left:12px;
	mso-char-indent-count:1;}
.xl66
	{color:black;
	font-size:6.5pt;
	font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border-top:1.0pt solid #C0C6D0;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	background:#F3F4F7;
	mso-pattern:black none;
	white-space:normal;
	padding-left:12px;
	mso-char-indent-count:1;}
.xl67
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:1.0pt solid #C0C6D0;
	white-space:normal;}
.xl68
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	white-space:normal;}
.xl69
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:none;
	border-left:1.0pt solid #C0C6D0;
	white-space:normal;}
.xl70
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:none;
	border-left:none;
	white-space:normal;}
.xl71
	{color:#172B4C;
	font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	white-space:normal;}
.xl72
	{font-size:6.0pt;
	font-family:"Times New Roman", serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	white-space:normal;}
.xl73
	{color:#172B4C;
	font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:none;
	border-left:none;
	white-space:normal;}
.xl74
	{font-size:6.0pt;
	font-family:"Times New Roman", serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:none;
	border-left:none;
	white-space:normal;}
.xl75
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border:1.0pt solid #C0C6D0;
	white-space:normal;}
.xl76
	{color:#172B4C;
	font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:1.0pt solid #C0C6D0;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	white-space:normal;}
.xl77
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:1.0pt solid #C0C6D0;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	white-space:normal;}
.xl78
	{font-size:6.0pt;
	font-family:"Times New Roman", serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:1.0pt solid #C0C6D0;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	white-space:normal;}
.xl79
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:justify;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	white-space:normal;}
.xl80
	{color:#172B4C;
	font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:1.0pt solid #C0C6D0;
	white-space:normal;}
.xl81
	{color:#4472C4;
	font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:none;
	border-left:none;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


Nombre | Modalidad   (activitySubtype) | Descripción | Tipo de Valor | Obligatorio | Solo Auto | Valores Permitidos | Ejemplo de   configuración
-- | -- | -- | -- | -- | -- | -- | --
fullAutoCommit | Todos | La actividad propaga los   datos al árbol de datos cuando se ha producido una modificación | Boolean | SI |   | true\|false | "fullAutoCommit": true
entity | missatgeria,   recepcio-documents, reqDoc, | Entidad procedimental del   árbol de datos donde se propagará la información de la actividad | String | SI |   |   | "entity": "recepcioRecurs"
documents | reqDoc | Define los valores por defecto   que se crean los requerimientos en los procesos automáticos y que se usarán   para abrir el requerimiento en GSIT "GRD_PETICIO_ACCIO_DOCUMENT" | OBJECT | Si, en AUTO | AUTO |   | ver Siguiente tabla
notificationKey | reqDoc | Especifica el atributo del   expediente donde localizar la notificación asociada al requerimiento | String | No |   |   | "notificationKey":   "acordInici$notificacio"
nameFieldstatusDocToPropagate | reqDoc | Atributo del expediente   donde propagar el estado del requerimiento, se usa cuando   "activitySubtype": "reqDoc" | String | No |   |   | "nameFieldstatusDocToPropagate":   "requerimientDocumentacioReconeixement$documentStatus"
channelPath | Todos | La actividad recupera el   canal más antiguo del path del árbol configurado. Si no se informa ningún   path, se recuperarà del listado de canales por defecto (model.channels) | String | No |   |   | "channelPath": "acordInici"
searchReqDoc | reqDoc | Indicador para saber debe   cargar requerimientos dados de alta desde un formulario Gsit | Boolean | No |   | true\|false |  



</body>

</html>

Descripció de l'objecte DOCUMENT en detall segueix aquests atributs:

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/435297~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/435297~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{color:black;
	font-size:6.5pt;
	font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border:1.0pt solid #C0C6D0;
	background:#F3F4F7;
	mso-pattern:black none;
	white-space:normal;
	padding-left:12px;
	mso-char-indent-count:1;}
.xl66
	{color:black;
	font-size:6.5pt;
	font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border-top:1.0pt solid #C0C6D0;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	background:#F3F4F7;
	mso-pattern:black none;
	white-space:normal;
	padding-left:12px;
	mso-char-indent-count:1;}
.xl67
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:1.0pt solid #C0C6D0;
	white-space:normal;}
.xl68
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	white-space:normal;}
.xl69
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border:1.0pt solid #C0C6D0;
	white-space:normal;}
.xl70
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:1.0pt solid #C0C6D0;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	white-space:normal;}
.xl71
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:justify;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	white-space:normal;}
.xl72
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


DOCUMENTS |   |   |   |   |   |   |  
-- | -- | -- | -- | -- | -- | -- | --
Nombre | Modalidad   (activitySubtype) | Descripción | Tipo de Valor | Obligatorio | Solo Auto | Valores Permitidos | Ejemplo de   configuración
documentT ype | N/A | el id   del documentCatalog, del documento que se asociará al requerimiento | String | Si |   |   | "documentType": "73"
title | N/A | título del requerimiento | String | Si |   |   | "title":   "Declaració de reconeixement voluntari de responsabilitat i de   sol·licitud de pagament voluntari avançat",
description | N/A | descripción de requerimiento | String | Si |   |   | "description":   "Declaració de reconeixement voluntari de responsabilitat i de   sol·licitud de pagament voluntari avançat"
maxSize | N/A | Tamaño máximo de documento permitido | String | Si |   |   | "maxSize": "5"
exts | N/A | Extensiones permitidas de documentos | String | Si |   |   | "exts": "docx,pdf"
allowInteresteds | N/A | Acceso a otros interesados | Boolean | Si |   | true\|false | "allowInteresteds": true
requiredAuth | N/A | Acción autenticada | Boolean | Si |   | true\|false | "requiredAuth": true
limitOn | N/A | Fecha limite del requerimiento | Date | Si |   |   | "limitOn": "2023-10-05T14:48:00.000Z"
requirimentType | N/A | tipo del requerimiento a dar de alta | String | Si |   | "FORM"\|"   DOCUMENT" | "requirimentType": "DOCUMENT"
formId | N/A | Posición del formulario en   el array de formularisConfig. Formulario que debe asociarse el requerimiento   cuando requirimentType: "FORM" | String | Si |   |   | "formId": "0"



</body>

</html>

# 5 Catàleg Safata d'entrada documents
Actualment la configuració és aquesta...caldria revisar quin comportament té l'activitat en aquests casos.


<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/435297~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/435297~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{color:black;
	font-size:6.5pt;
	font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border:1.0pt solid #C0C6D0;
	background:#F3F4F7;
	mso-pattern:black none;
	white-space:normal;
	padding-left:12px;
	mso-char-indent-count:1;}
.xl66
	{color:black;
	font-size:6.5pt;
	font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border-top:1.0pt solid #C0C6D0;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	background:#F3F4F7;
	mso-pattern:black none;
	white-space:normal;
	padding-left:12px;
	mso-char-indent-count:1;}
.xl67
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:1.0pt solid #C0C6D0;
	white-space:normal;}
.xl68
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


Nombre | Modalidad   (activitySubtype) | Descripción | Tipo de Valor | Obligatorio | Solo AUTO | Valores Permitidos | Ejemplo de   configuración
-- | -- | -- | -- | -- | -- | -- | --
fullAutoCo   mmit | Todos | La actividad propaga los   datos al árbol de datos cuando se ha producido una modificación | Boolean | Si |   | true\|false | "fullAutoCommit": true
retriesNum   ber | Todos | Número de reintentos de la   actividad (Tramitación auto.) | Number | Si |   |   | "retriesNumber": 3
channelPath | Todos | La actividad recupera el   canal más antiguo del path del árbol configurado. Si no se informa ningún   path, se recuperarà del listado de canales por defecto (model.channels) | String | No |   |   | "channelPath": "acordInici"
documentCatalegId | safata-entrada | Id del catálogo de   documentos que se aplicará a los documentos de evidencia con la comunicación   GSIT/EACAT | Number | Si |   |   | "documentCatalegId": 284



</body>

</html>

OJO: Aquests camps de mapeoCampos caldrà afegir-ho a la confgi tot i que no està actualment a CONFIG

![image](https://github.com/user-attachments/assets/3e4e7480-8331-4521-ab1d-36a9e163e1d2)


# 6 Safata d'entrada de Formularis

L'objectiu de la tasca és la de poder rebre formularis GSIT d'entrada tan en l'alta d'expedient com en modificacions de dades dels expedients.

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/435297~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/435297~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{color:black;
	font-size:6.5pt;
	font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border:1.0pt solid #C0C6D0;
	background:#F3F4F7;
	mso-pattern:black none;
	white-space:normal;
	padding-left:12px;
	mso-char-indent-count:1;}
.xl66
	{color:black;
	font-size:6.5pt;
	font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border-top:1.0pt solid #C0C6D0;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	background:#F3F4F7;
	mso-pattern:black none;
	white-space:normal;
	padding-left:12px;
	mso-char-indent-count:1;}
.xl67
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:1.0pt solid #C0C6D0;
	white-space:normal;}
.xl68
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	white-space:normal;}
.xl69
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:none;
	border-left:none;
	white-space:normal;}
.xl70
	{font-size:6.0pt;
	font-family:"Times New Roman", serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	white-space:normal;}
.xl71
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:1.0pt solid #C0C6D0;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:none;
	border-left:1.0pt solid #C0C6D0;
	white-space:normal;}
.xl72
	{font-size:6.0pt;
	font-family:"Times New Roman", serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:1.0pt solid #C0C6D0;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:none;
	border-left:1.0pt solid #C0C6D0;
	white-space:normal;}
.xl73
	{font-size:6.0pt;
	font-family:"Times New Roman", serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:1.0pt solid #C0C6D0;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


Nombre | Modalidad   (activitySubtype) | Descripción | Tipo de Valor | Obligatorio | Solo AUTO | Valores Permitidos | Ejemplo de   configuración
-- | -- | -- | -- | -- | -- | -- | --
fullAutoCommit | Todos | La actividad propaga los   datos al árbol de datos cuando se ha producido una modificación | Boolean | Si |   | true\|false | "fullAutoCommit": true
retriesNumber | Todos | Número de reintentos de la   actividad (Tramitación auto.) | Number | Si |   |   | "retriesNumber": 3
searchTray | formularis-gsit | En safata entrada formularis, en   instanciación asocia el formulario de creación del expediente |   | Si |   | true\|false |  
Boolean |  
channelPath | Todos | La actividad recupera el   canal más antiguo del path del árbol configurado. Si no se informa ningún   path, se recuperarà del listado de canales por defecto (model.channels) | String | No |   |   | "channelPath": "acordInici"



</body>

</html>


# 7 Missatge a la carpeta

És la capacitat de poder enviar un missatge a la carpeta de qualsevol de les carpetes obertes

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/435297~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/435297~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{color:black;
	font-size:6.5pt;
	font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border:1.0pt solid #C0C6D0;
	background:#F3F4F7;
	mso-pattern:black none;
	white-space:normal;
	padding-left:12px;
	mso-char-indent-count:1;}
.xl66
	{color:black;
	font-size:6.5pt;
	font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border-top:1.0pt solid #C0C6D0;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	background:#F3F4F7;
	mso-pattern:black none;
	white-space:normal;
	padding-left:12px;
	mso-char-indent-count:1;}
.xl67
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:1.0pt solid #C0C6D0;
	white-space:normal;}
.xl68
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	white-space:normal;}
.xl69
	{color:#172B4C;
	font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	white-space:normal;}
.xl70
	{font-size:6.0pt;
	font-family:"Times New Roman", serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


Nombre | Modalidad   (activitySubtype) | Descripción | Tipo de Valor | Obligatorio | Solo Auto | Valores Permitidos | Ejemplo de   configuración
-- | -- | -- | -- | -- | -- | -- | --
fullAutoCommit | Todos | La actividad propaga los   datos al árbol de datos cuando se ha producido una modificación | Boolean | Sí |   | true\|false | "fullAutoCommit": true
entity | missatgeria,   recepcio-documents, reqDoc, | Entidad procedimental del   árbol de datos donde se propagará la información de la actividad | String | Sí |   |   | "entity": "recepcioRecurs"
retriesNumber | Todos | Número de reintentos de la   actividad (Tramitación auto.) | Number | Sí |   |   | "retriesNumber": 3
channelPath | Todos | La actividad recupera el   canal más antiguo del path del árbol configurado. Si no se informa ningún   path, se recuperarà del listado de canales por defecto (model.channels) | String | No |   |   | "channelPath": "acordInici"



</body>

</html>





# 8 Recepció de documents

La recepció de documents és la tasca que permet indicar un punt del flux que s'executarà tan bon punt es consolidi el document rebut a la safata d'entrada de documents.

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/435297~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/435297~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{color:black;
	font-size:6.5pt;
	font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border:1.0pt solid #C0C6D0;
	background:#F3F4F7;
	mso-pattern:black none;
	white-space:normal;
	padding-left:12px;
	mso-char-indent-count:1;}
.xl66
	{color:black;
	font-size:6.5pt;
	font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border-top:1.0pt solid #C0C6D0;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	background:#F3F4F7;
	mso-pattern:black none;
	white-space:normal;
	padding-left:12px;
	mso-char-indent-count:1;}
.xl67
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:1.0pt solid #C0C6D0;
	white-space:normal;}
.xl68
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	white-space:normal;}
.xl69
	{color:#172B4C;
	font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	white-space:normal;}
.xl70
	{font-size:6.0pt;
	font-family:"Times New Roman", serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:none;
	white-space:normal;}
.xl71
	{font-size:6.5pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:justify;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid #C0C6D0;
	border-bottom:1.0pt solid #C0C6D0;
	border-left:1.0pt solid #C0C6D0;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


Nombre | Modalidad   (activitySubtype) | Descripción | Tipo de Valor | Obligatorio | Solo AUTO | Valores Permitidos | Ejemplo de   configuración
-- | -- | -- | -- | -- | -- | -- | --
fullAutoCommit | Todos | La actividad propaga los   datos al árbol de datos cuando se ha producido una modificación | Boolean | Si |   | true\|false | "fullAutoCommit": true
entity | missatgeria,   recepcio-documents, reqDoc, | Entidad procedimental del   árbol de datos donde se propagará la información de la actividad | String | Si |   |   | "entity": "recepcioRecurs"
retriesNumber | Todos | Número de reintentos de la   actividad (Tramitación auto.) | Number | Si |   |   | "retriesNumber": 3
tramitarAuto | recepcio-documents | Permite la tramitación de   la actividad de manera automática trs recibir un documento | Boolean | Si |   | true\|false | "tramitarAuto": true
messageWarningSafata | recepcio-documents | Mensaje que sale por   pantalla, cuando asocias un doc de safata d'entrada a una at de recurso. | String | Si |   |   | "messageWarningSafata":   "Un recurs d’alçada/reposició atura la via de constrenyiment i anul·la   el pagament de la resolució, hi esteu d’acord?",
channelPath | Todos | La actividad recupera el   canal más antiguo del path del árbol configurado. Si no se informa ningún   path, se recuperarà del listado de canales por defecto (model.channels) | String | No |   |   | "channelPath": "acordInici"
documentCatalegId | recepcio-documents | Id del catálogo   de documentos que se aplicará a los documentos de evidencia con la   comunicación GSIT/EACAT | Number | No |   |   | "documentCatalegId":   284



</body>

</html>





