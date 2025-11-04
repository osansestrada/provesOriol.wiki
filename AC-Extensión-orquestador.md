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

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Word.Document>
<meta name=Generator content="Microsoft Word 15">
<meta name=Originator content="Microsoft Word 15">
<link rel=File-List
href="file:///C:/Users/435297~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<link rel=Edit-Time-Data
href="file:///C:/Users/435297~1/AppData/Local/Temp/msohtmlclip1/01/clip_editdata.mso">
<!--[if !mso]>
<style>
v\:* {behavior:url(#default#VML);}
o\:* {behavior:url(#default#VML);}
w\:* {behavior:url(#default#VML);}
.shape {behavior:url(#default#VML);}
</style>
<![endif]--><!--[if gte mso 9]><xml>
 <o:OfficeDocumentSettings>
  <o:AllowPNG/>
 </o:OfficeDocumentSettings>
</xml><![endif]-->
<link rel=themeData
href="file:///C:/Users/435297~1/AppData/Local/Temp/msohtmlclip1/01/clip_themedata.thmx">
<link rel=colorSchemeMapping
href="file:///C:/Users/435297~1/AppData/Local/Temp/msohtmlclip1/01/clip_colorschememapping.xml">
<!--[if gte mso 9]><xml>
 <w:WordDocument>
  <w:View>Normal</w:View>
  <w:Zoom>0</w:Zoom>
  <w:TrackMoves/>
  <w:TrackFormatting/>
  <w:HyphenationZone>21</w:HyphenationZone>
  <w:PunctuationKerning/>
  <w:ValidateAgainstSchemas/>
  <w:SaveIfXMLInvalid>false</w:SaveIfXMLInvalid>
  <w:IgnoreMixedContent>false</w:IgnoreMixedContent>
  <w:AlwaysShowPlaceholderText>false</w:AlwaysShowPlaceholderText>
  <w:DoNotPromoteQF/>
  <w:LidThemeOther>CA</w:LidThemeOther>
  <w:LidThemeAsian>X-NONE</w:LidThemeAsian>
  <w:LidThemeComplexScript>X-NONE</w:LidThemeComplexScript>
  <w:Compatibility>
   <w:BreakWrappedTables/>
   <w:SnapToGridInCell/>
   <w:WrapTextWithPunct/>
   <w:UseAsianBreakRules/>
   <w:DontGrowAutofit/>
   <w:SplitPgBreakAndParaMark/>
   <w:EnableOpenTypeKerning/>
   <w:DontFlipMirrorIndents/>
   <w:OverrideTableStyleHps/>
  </w:Compatibility>
  <m:mathPr>
   <m:mathFont m:val="Cambria Math"/>
   <m:brkBin m:val="before"/>
   <m:brkBinSub m:val="&#45;-"/>
   <m:smallFrac m:val="off"/>
   <m:dispDef/>
   <m:lMargin m:val="0"/>
   <m:rMargin m:val="0"/>
   <m:defJc m:val="centerGroup"/>
   <m:wrapIndent m:val="1440"/>
   <m:intLim m:val="subSup"/>
   <m:naryLim m:val="undOvr"/>
  </m:mathPr></w:WordDocument>
</xml><![endif]--><!--[if gte mso 9]><xml>
 <w:LatentStyles DefLockedState="false" DefUnhideWhenUsed="false"
  DefSemiHidden="false" DefQFormat="false" DefPriority="99"
  LatentStyleCount="376">
  <w:LsdException Locked="false" Priority="0" QFormat="true" Name="Normal"/>
  <w:LsdException Locked="false" Priority="9" QFormat="true" Name="heading 1"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 2"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 3"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 4"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 5"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 6"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 7"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 8"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 9"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 9"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 1"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 2"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 3"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 4"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 5"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 6"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 7"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 8"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 9"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footnote text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="header"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footer"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index heading"/>
  <w:LsdException Locked="false" Priority="35" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="caption"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="table of figures"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="envelope address"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="envelope return"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footnote reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="line number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="page number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="endnote reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="endnote text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="table of authorities"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="macro"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="toa heading"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 5"/>
  <w:LsdException Locked="false" Priority="10" QFormat="true" Name="Title"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Closing"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Signature"/>
  <w:LsdException Locked="false" Priority="1" SemiHidden="true"
   UnhideWhenUsed="true" Name="Default Paragraph Font"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Message Header"/>
  <w:LsdException Locked="false" Priority="11" QFormat="true" Name="Subtitle"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Salutation"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Date"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text First Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text First Indent 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Note Heading"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Block Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Hyperlink"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="FollowedHyperlink"/>
  <w:LsdException Locked="false" Priority="22" QFormat="true" Name="Strong"/>
  <w:LsdException Locked="false" Priority="20" QFormat="true" Name="Emphasis"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Document Map"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Plain Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="E-mail Signature"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Top of Form"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Bottom of Form"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal (Web)"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Acronym"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Address"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Cite"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Code"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Definition"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Keyboard"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Preformatted"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Sample"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Typewriter"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Variable"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal Table"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation subject"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="No List"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Contemporary"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Elegant"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Professional"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Subtle 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Subtle 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Balloon Text"/>
  <w:LsdException Locked="false" Priority="39" Name="Table Grid"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Theme"/>
  <w:LsdException Locked="false" SemiHidden="true" Name="Placeholder Text"/>
  <w:LsdException Locked="false" Priority="1" QFormat="true" Name="No Spacing"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 1"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 1"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 1"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 1"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 1"/>
  <w:LsdException Locked="false" SemiHidden="true" Name="Revision"/>
  <w:LsdException Locked="false" Priority="34" QFormat="true"
   Name="List Paragraph"/>
  <w:LsdException Locked="false" Priority="29" QFormat="true" Name="Quote"/>
  <w:LsdException Locked="false" Priority="30" QFormat="true"
   Name="Intense Quote"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 1"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 1"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 1"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 1"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 1"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 2"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 2"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 2"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 2"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 2"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 2"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 2"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 3"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 3"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 3"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 3"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 3"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 3"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 3"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 4"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 4"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 4"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 4"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 4"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 4"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 4"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 5"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 5"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 5"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 5"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 5"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 5"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 5"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 6"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 6"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 6"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 6"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 6"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 6"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 6"/>
  <w:LsdException Locked="false" Priority="19" QFormat="true"
   Name="Subtle Emphasis"/>
  <w:LsdException Locked="false" Priority="21" QFormat="true"
   Name="Intense Emphasis"/>
  <w:LsdException Locked="false" Priority="31" QFormat="true"
   Name="Subtle Reference"/>
  <w:LsdException Locked="false" Priority="32" QFormat="true"
   Name="Intense Reference"/>
  <w:LsdException Locked="false" Priority="33" QFormat="true" Name="Book Title"/>
  <w:LsdException Locked="false" Priority="37" SemiHidden="true"
   UnhideWhenUsed="true" Name="Bibliography"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="TOC Heading"/>
  <w:LsdException Locked="false" Priority="41" Name="Plain Table 1"/>
  <w:LsdException Locked="false" Priority="42" Name="Plain Table 2"/>
  <w:LsdException Locked="false" Priority="43" Name="Plain Table 3"/>
  <w:LsdException Locked="false" Priority="44" Name="Plain Table 4"/>
  <w:LsdException Locked="false" Priority="45" Name="Plain Table 5"/>
  <w:LsdException Locked="false" Priority="40" Name="Grid Table Light"/>
  <w:LsdException Locked="false" Priority="46" Name="Grid Table 1 Light"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark"/>
  <w:LsdException Locked="false" Priority="51" Name="Grid Table 6 Colorful"/>
  <w:LsdException Locked="false" Priority="52" Name="Grid Table 7 Colorful"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 1"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 1"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 1"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 2"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 2"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 2"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 3"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 3"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 3"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 4"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 4"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 4"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 5"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 5"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 5"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 6"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 6"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 6"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="46" Name="List Table 1 Light"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark"/>
  <w:LsdException Locked="false" Priority="51" Name="List Table 6 Colorful"/>
  <w:LsdException Locked="false" Priority="52" Name="List Table 7 Colorful"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 1"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 1"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 1"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 2"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 2"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 2"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 3"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 3"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 3"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 4"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 4"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 4"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 5"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 5"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 5"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 6"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 6"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 6"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Mention"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Smart Hyperlink"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Hashtag"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Unresolved Mention"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Smart Link"/>
 </w:LatentStyles>
</xml><![endif]-->
<style>
<!--
 /* Font Definitions */
 @font-face
	{font-family:"Cambria Math";
	panose-1:2 4 5 3 5 4 6 3 2 4;
	mso-font-charset:0;
	mso-generic-font-family:roman;
	mso-font-pitch:variable;
	mso-font-signature:-536869121 1107305727 33554432 0 415 0;}
@font-face
	{font-family:Calibri;
	panose-1:2 15 5 2 2 2 4 3 2 4;
	mso-font-charset:0;
	mso-generic-font-family:swiss;
	mso-font-pitch:variable;
	mso-font-signature:-469750017 -1073732485 9 0 511 0;}
@font-face
	{font-family:Aptos;
	mso-font-charset:0;
	mso-generic-font-family:swiss;
	mso-font-pitch:variable;
	mso-font-signature:536871559 3 0 0 415 0;}
 /* Style Definitions */
 p.MsoNormal, li.MsoNormal, div.MsoNormal
	{mso-style-unhide:no;
	mso-style-qformat:yes;
	mso-style-parent:"";
	margin:0cm;
	mso-pagination:widow-orphan;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;
	mso-fareast-font-family:Calibri;
	mso-fareast-theme-font:minor-latin;}
a:link, span.MsoHyperlink
	{mso-style-priority:99;
	color:blue;
	text-decoration:underline;
	text-underline:single;}
a:visited, span.MsoHyperlinkFollowed
	{mso-style-noshow:yes;
	mso-style-priority:99;
	color:#954F72;
	mso-themecolor:followedhyperlink;
	text-decoration:underline;
	text-underline:single;}
p
	{mso-style-noshow:yes;
	mso-style-priority:99;
	margin:0cm;
	mso-pagination:widow-orphan;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;
	mso-fareast-font-family:Calibri;
	mso-fareast-theme-font:minor-latin;}
p.elementtoproof, li.elementtoproof, div.elementtoproof
	{mso-style-name:elementtoproof;
	mso-style-unhide:no;
	margin:0cm;
	mso-pagination:widow-orphan;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;
	mso-fareast-font-family:Calibri;
	mso-fareast-theme-font:minor-latin;}
.MsoChpDefault
	{mso-style-type:export-only;
	mso-default-props:yes;
	font-size:10.0pt;
	mso-ansi-font-size:10.0pt;
	mso-bidi-font-size:10.0pt;
	mso-font-kerning:0pt;
	mso-ligatures:none;}
@page WordSection1
	{size:612.0pt 792.0pt;
	margin:70.85pt 3.0cm 70.85pt 3.0cm;
	mso-header-margin:35.4pt;
	mso-footer-margin:35.4pt;
	mso-paper-source:0;}
div.WordSection1
	{page:WordSection1;}
-->
</style>
<!--[if gte mso 10]>
<style>
 /* Style Definitions */
 table.MsoNormalTable
	{mso-style-name:"Taula normal";
	mso-tstyle-rowband-size:0;
	mso-tstyle-colband-size:0;
	mso-style-noshow:yes;
	mso-style-priority:99;
	mso-style-parent:"";
	mso-padding-alt:0cm 5.4pt 0cm 5.4pt;
	mso-para-margin:0cm;
	mso-pagination:widow-orphan;
	font-size:10.0pt;
	font-family:"Times New Roman",serif;}
</style>
<![endif]-->
</head>

<body lang=CA link=blue vlink="#954F72" style='tab-interval:35.4pt;word-wrap:
break-word'>
<!--StartFragment-->

<p><span style='color:black'>1.- Grade. Entiendo el comportamiento de REQUIRED
y OPTIONAL pero no el de CONDITION y ACTION. Nos lo puedes explicar?</span><o:p></o:p></p>

<p><span style='color:black'>&nbsp;</span><o:p></o:p></p>


grade | nivel   de execución del nodo | String | Back   y Front | "required"   \| "optional" \| "condition" \| "action" |  
-- | -- | -- | -- | -- | --




<p>&nbsp;<o:p></o:p></p>

<p>Saludos<o:p></o:p></p>

<p><span style='color:#1F497D'>&nbsp;</span><o:p></o:p></p>

<!--EndFragment-->
</body>

</html>
1.- Grade. Entiendo el comportamiento de REQUIRED y OPTIONAL pero no el de CONDITION y ACTION. Nos lo puedes explicar?
 
grade	nivel de execución del nodo	String	Back y Front	"required" | "optional" | "condition" | "action"	
 
CONDITION no tiene aplicación actualmente, se puede descartar. 
ACTION se utiliza para el menú informacional, cuando una fase de informacional tiene grade: action no se instancias las actividades hijas hasta que no se accede desde front a la actividad. Si lo entiendo bien, en Informacional tenemos instaciación de pantallas en función de si hemos accedido a una pantalla de informacional padre? O si hemos accedido a una tarea del flujo sobre la que hemos indicado en la informacional que es padre de las tareas de informacional?
[EMILIO]Disculpas, me refería al menú de Actividades Adicionales, no al informacional, en el menú de Actividades Adicionales, tanto la fase, como las actividades hijas llevan esta marca para que no se instancien hasta que se necesita el acceso
 
 
2.- Necesito entender para qué los usamos. Algun caso de uso que hagamos uso de estas propiedades:
 
parentId	Listado de Id de nodo del que cuelga el nodo actual  (opcional)	List<Long> 	Back y Front	[0-9]+	
next	Id del nodo que sigue a la ejecución del actual (opcional)	Long	Back 	[0-9]+	
 
El parentId es un atributo que se asigna a todas las actividades, fases o nodegroups. Su función principal es indicar la jerarquía del flujo de trabajo, aunque este definido como array, solo puede tener 1 elemento 
Para que el flujo no se bloquee, es necesario que el nodo padre de cada elemento esté abierto. 
Yanet, a modo de tener trazas, creo que estaria bien que ens las instancias incluyamos el ID y nombre de la tarea que ha abierto cada tarea nueva si puede ser. O al menos la Fase padre si viene de un subflujo.
 
Next: 
Este atributo se utiliza para dirigir el flujo del proceso y puede asignarse a cualquier nodo. 
Lo más importante es mantener el orden jerárquico en la dirección del flujo: 
primero se ejecutan los nodos definidos como children (si es un array de hijos) o child si solo tiene un nodo hijo, y posteriormente el nodo definido como next. 
Yanet, esto entiendo que nosotros lo suplimos con la logiApp, al final lo que indica es lo que tengo que abrir que es children o child y next. 
Emilio, el next no se usa para saber qué TAREA mostrar al usuario cuando tramito una, saber de todas las que se abren, cual debería cargar?
[EMILIO]NO el Next indica el nodo por el que debe continuar el flujo cuando han finalizado todos los nodos hijos de ese nodo.
 
 
3.- Esto es lo de actividades en AUTO o en MANUAL? O se refiere a las que son como los cambios de Estado que siempre son AUTOMáticas?
 
autoProcess	Indica si la AT es autoprocesada	Boolean	Back	(true | false)	
 
autoProcess -> si, indica si la actividad es auto o manual,  tambien se utiliza para las fases que permanecen abiertas en toda la vida del expedediente, para indicar que se puede cerrar cuando se finaliza el expediente
Yanet, Esto de las Fases que se mantienen abiertas creo que nos lo hemos dejado. Creo que lo hablamos de meter dentro de Tramitación como una especie de menú Informacional pero creo que no tenemos un catalogo para ello. Podría ser un catalogo como el de actividades adicionales pero que metemos en tramitación al principio y que no instancia flujo, son simplemente agupaciones de actividades siempre disponibles.
 
4.- Esto de SALVA se refiere a que la ACTIVIDAD debe guardar los datos en SU BBDD al crearse? O se refiere al orquestador? Para el resto nos puedes indicar el contexto en que se usa? El caso de uso? Es que necesitamos saber si esto mismo se puede resolver en LogixApp o no y debemos solucionarlo por código. Por eso necesitamos entender los casos de uso.
 
forceSaveInstance	Salva en BBDD la instancia en cuanto se genera	Boolean	Back	(true | false)	
forceFindParent	En condicionales fuerza la recuperación del Id padre	Number	Boolean	(true | false)	
forceNoCloseParent	Indica si debe o no cerrarse el nodo padre al tramitar la AT	Boolean	Back y Front	(true | false)	
 
forceSaveInstance,  cuando el orquestador va ejecutando el workflow, puede encontrar situaciones en que pueda crear las intancias de varios nodos (tareas paralelas, condicionales automáticos, etc... ), en estas situaciones en general no se guardan en BBDD las instancias creadas hasta que el orquestador llega a un punto en que debe esperar antes de continuar  con el workflow. Con este flag se fuerza que la instancia se guarde en BBDD inmediatamente tras su creación, sin esperar al "bloqueo" del workflow
Yanet, esto creo que no lo necesitamos, no? El workflow deberá ir generando las tareas a medida que la logicApp lo indique. Si hay un problema de sobrecarga ya veremos como lo solucionamos. Entiendo que si ellos creaban tareas por fases, a veces han necesitado forzar cierto orden dentro de la fase. Nosotros entiendo que vamos a ir creando a medida que se vayan generando las tareas.
 
forceFindParent  fuerza a buscar el id de la instancia Padre verdadera , para que el padre verdadero no se auto-cierre al no tener actividades hijas vivas.Generalmente el idInstancia padre de un node lo hereda del nodo que ha dado paso a la actividad. Pero hay situaciones en los que queremos que el padre real sea otro nodo. Se utiliza por ejemplo,  cuando hay un condicionales fuera de una fase, o cuando en una fase, se incluye un nodegroup a mitad de la ejecución de la fase con una actividad opcional y la actividad se debe cerrar cuando finalizan las AT del node group y no cuando finaliza la fase.
Yanet, estos casos deberemos ver si logicApp lo soporta. Entiendo que el cierre de una Fase o actividad se poroduce por una tarea de otra fase. Seguramente en logicApp tengamos un nodo que haga SKIP de unas tareas concretas. Pero Bueno, hay que ver con flujos reales como lo haríamos. Por lo tanto sería un atributo a eliminar de la configuración si lo soportamos por logicApp.
 
 
forceNoCloseParent, cuando hay flujos en paralelo (nodegroups) le ejecución no es realmente en paralelo, sino que el orquestador instancia primero las actividades de una rama antes de continuar con la siguiente, si al procesar esa rama se completan todas las tareas de esa rama y el nodegroup no tiene ningun hijo abierto se cierra automáticamente. Para evitar esa situción se utiliza este flag.
Una situación donde podría suceder esta situción es cuando hay dos actividades en paralelo pero una de ellas tiene un condicional al principio de la rama para decicir si se abre la siguiente actividad o si se salta la actividad.
Yanet, entiendo que el engine de logicApp sí que entiende de actividades en paralelo sin tener que hacer estos ajustes con lo que este atributo tiene pinta que lo podemos hacer desaparecer..
 
 
 
A continuación incluimos más detalle para los puntos 2 y 4.
 
 
 
ParentId 
El parentId es un atributo que se asigna a todas las actividades, fases o nodegroups. Su función principal es indicar la jerarquía del flujo de trabajo, aunque este definido como array, solo puede tener 1 elemento 
Para que el flujo no se bloquee, es necesario que el nodo padre de cada elemento esté abierto. 
En el caso de Convenia, se observa que la fase con id: 8 tiene como padre el id: 1, que corresponde a un nodegroup inicial que contiene múltiples actividades en paralelo (por ejemplo, la Carpeta Ciudadana, la Bandeja de Entrada, entre otras), así como el propio flujo del subproceso. 
  
En la imagen se muestra que el parentId de todos los nodos es el 8, por lo que es indispensable que este nodo se mantenga abierto en el orquestador. 
El comportamiento normal del flujo es el siguiente: 
una vez se tramita la AT con id: 8, se ejecuta el condicional correspondiente y, posteriormente, el nodo con id: 9 
¿Qué ocurriría si el parentId del nodo con id 10 fuera distinto al del id 8, es decir, perteneciera a un nodo ya finalizado? 
  
El flujo continuaría funcionando correctamente. 
  
  
¿Qué ocurre si el parentId de una fase corresponde a una fase finalizada? 
Cuando el nodo padre (por ejemplo, el id: 8) se encuentra cerrado, el flujo se bloquea e impide la tramitación de la AT. 
  
Aunque se intente tramitar la actividad, la siguiente fase no se instancia, ya que su parentId hace referencia a un nodo que ya está cerrado. 
  
 
Next: 
Este atributo se utiliza para dirigir el flujo del proceso y puede asignarse a cualquier nodo. 
Lo más importante es mantener el orden jerárquico en la dirección del flujo: 
primero se ejecutan los nodos definidos como children (si es un array de hijos) o child si solo tiene un nodo hijo, y posteriormente el nodo definido como next. 
De forma habitual, en una fase se especifican mediante children los nodos hijos que deben instanciarse, y mediante next el nodo que debe ejecutarse una vez que todos los hijos se han instanciado y finalizado correctamente. 
 
 
 
forceFindParent 
Un ejemplo de uso del atributo forceFindParent se presenta en el siguiente escenario: 
  
Existe un nodegroup del que cuelga solo un condicional para decidir si se abre o no una fase. 
Se introduce el atributo forceFindParent dentro del condicional. 
En este flujo, el comportamiento esperado es que después de ejecutar el condicional se instancie el nodo con id: 51.
 
 
Sin embargo, si no se fuerza a que el condicional con id: 80 encuentre correctamente a su padre (id: 85), el nodo 85 se finaliza prematuramente, provocando que el nodo 51 tenga un padre finalizado. 
  
Como consecuencia, el nodo 51 también se finaliza automáticamente, lo que bloquea el flujo.  
 
 
 
forceNoCloseParent 
 
  
El nodo con id: 3332 corresponde a un nodegroup que, al ejecutar el condicional, se finaliza automáticamente. 
Si se elimina el atributo forceNoCloseParent, el nodegroup 3332 se cierra, lo que impide la instanciación de los nodos 47 y 62. 
Es decir, el atributo forceNoCloseParent garantiza que el nodo padre permanezca abierto durante la ejecución del condicional, permitiendo así que se instancien correctamente los nodos dependientes (en este caso, los ids 47 y 62). 
  
 
 
 
 

Emilio J. Saldaña Mangas
ARQUITECTURA Y MODERNIZACIÓN
 
[indracompany.com](http://www.indracompany.com/)

 
 
 	 
 	 
 	 


 
 
________________________________________
De: SANS ESTRADA, ORIOL <[oriol.sans@gencat.cat](mailto:oriol.sans@gencat.cat)>
Enviado: lunes, 20 de octubre de 2025 08:52
Para: Saldaña Mangas, Emilio José <[ejsaldana@minsait.com](mailto:ejsaldana@minsait.com)>; Pros Torruella, Pol <[ppros@minsait.com](mailto:ppros@minsait.com)>; Nogués Adam, Francisco De Borja <[fnogues@minsait.com](mailto:fnogues@minsait.com)>
Cc: Silva-Fernandez Yanet <[yanet.silva@inetum.com](mailto:yanet.silva@inetum.com)>
Asunto: RE: Dubtes configuracions de tasques.
 
Emilio, algunas dudas:
 
1.- Grade. Entiendo el comportamiento de REQUIRED y OPTIONAL pero no el de CONDITION y ACTION. Nos lo puedes explicar?
 
grade	nivel de execución del nodo	String	Back y Front	"required" | "optional" | "condition" | "action"	
 
2.- Necesito entender para qué los usamos. Algun caso de uso que hagamos uso de estas propiedades:
 
parentId	Listado de Id de nodo del que cuelga el nodo actual  (opcional)	List<Long> 	Back y Front	[0-9]+	
next	Id del nodo que sigue a la ejecución del actual (opcional)	Long	Back 	[0-9]+	
 
 
3.- Esto es lo de actividades en AUTO o en MANUAL? O se refiere a las que son como los cambios de Estado que siempre son AUTOMáticas?
 
autoProcess	Indica si la AT es autoprocesada	Boolean	Back	(true | false)	
 
 
4.- Esto de SALVA se refiere a que la ACTIVIDAD debe guardar los datos en SU BBDD al crearse? O se refiere al orquestador? Para el resto nos puedes indicar el contexto en que se usa? El caso de uso? Es que necesitamos saber si esto mismo se puede resolver en LogixApp o no y debemos solucionarlo por código. Por eso necesitamos entender los casos de uso.
 
forceSaveInstance	Salva en BBDD la instancia en cuanto se genera	Boolean	Back	(true | false)	
forceFindParent	En condicionales fuerza la recuperación del Id padre	Number	Boolean	(true | false)	
forceNoCloseParent	Indica si debe o no cerrarse el nodo padre al tramitar la AT	Boolean	Back y Front	(true | false)	
 
Saludos