
Tens tota la raó! Em vaig descuidar de detallar les transformacions per a càlculs aritmètics i avaluacions condicionals. Aquí tens el document Markdown actualitzat amb aquestes addicions:

```markdown
# Anàlisi de Fórmules i Manipulacions d'Atributs en Definició JSON de "Activitat Ordre Social Sancions" i Implementació en FormsIO

Aquest document analitza les fórmules i manipulacions d'atributs definides en el fitxer JSON d'especificació d'atributs per a la família "Sancions", subfamília "Activitat ordre social". L'objectiu és comprendre la lògica de negoci i les dependències entre els atributs, així com el funcionament de càlculs i transformacions aplicades a les dades i com s'implementarien en un formulari FormsIO.

## 1. Tipus de Manipulacions Detectades

En el fitxer JSON s'han identificat els següents tipus principals de manipulacions i lògica:

*   **Concatenació de camps de text (`concatenate`)**: Combina el contingut de diversos camps de text en un sol camp, usant un separador opcional.
*   **Priorització en llistes (`listPriority`)**: Determina el valor d'un camp a partir de la prioritat dels valors presents en una llista d'altres camps.
*   **Enllaç amb dades de referència (`referenceDataBinding`, `binding`)**: Controlen valors depenent de la selecció en un altre camp de dades de referència.
*   **Visibilitat condicional (`visibility`)**: Mostra o oculta camps en funció del valor d'altres camps.
*   **Format de data (`dateFormat`)**: Formateja un camp de data segons un patró específic.
*   **Dependències de requisit (`required`)**: Fer obligatori un camp basat en els valors d'altres camps.
*   **Consolidació (`consolidable`)**: Copia valors d'un camp a un altre camp.
*   **Master-Detail Binding v2 (`masterData-v2` / `master`):** Enllaça atributs a valors d'una taula mestra.
*   **Validació de Patró (`pattern`)**: Validació d'un camp de text en funció d'una expressió regular.
*   **Càlculs aritmètics (`calculation`)**:  Realitza operacions aritmètiques entre camps numèrics, definint el resultat en un altre camp.
*   **Avaluació condicional (`evaluation`)**:  Assigna un valor a un camp en funció d'una condició basada en altres camps.

## 2. Implementació en FormsIO

Aquesta secció descriu com implementar les manipulacions d'atributs detectades en FormsIO. Per a cada tipus de manipulació, s'indica la configuració corresponent en FormsIO i com identificar els camps afectats.

### 2.1. Concatenació de Camps de Text (`concatenate`)

**Semàntica en FormsIO:**

FormsIO no té una funció de concatenació directa predefinida. S'ha d'implementar mitjançant una expressió condicional en el camp objectiu.

**Configuració FormsIO:**

1.  **Camp Objectiu**: Crea un camp de text on es mostrarà el resultat concatenat.
2.  **Expressió Condicional (Calculated Value):** En la pestanya "Calculated Value" del camp objectiu, utilitza JavaScript per concatenar els camps d'origen. L'expressió JavaScript dependrà de la sintaxi acceptada per FormsIO.

**Identificació de Camps:**

*   Els camps d'origen es troben en la secció `"dependencies"` -> `"concatenate"` -> `"list"` de la definició JSON.
*   El camp objectiu és el camp que conté la secció `"dependencies"` -> `"concatenate"`.

**Exemple:**

Per al camp `titolExpedient` de l'exemple anterior, la configuració en FormsIO seria:

* Camp titolExpedient, tipus text

*   **Calculated Value:**
    ```javascript
    data.infractor['00001'].raoSocial + " " + data.infractor['00001'].primerCognom + " " + data.infractor['00001'].segonCognom + " " + data.infractor['00001'].nom;
    ```

### 2.2 Priorització en llistes (`listPriority`)

**Semàntica en FormsIO:**

Aquesta dependència es pot implementar amb una lògica personalitzada de JavaScript a FormsIO.

**Configuració FormsIO:**

1.  **Camp Objectiu**: Crea un camp on es mostrarà el resultat de la priorització.
2.  **Expressió Condicional (Calculated Value):** Utilitza una expressió JavaScript complexa per avaluar els valors de la llista i assignar el valor amb la prioritat més alta.

**Identificació de Camps:**

*   La llista de camps a prioritzar es troba a `"dependencies"` -> `"listPriority"` -> `"list"`.
*   L'ordre de prioritat es troba a `"dependencies"` -> `"listPriority"` -> `"priority"`.
*   El camp objectiu és el camp que conté la secció `"dependencies"` -> `"listPriority"`.

**Exemple:**

Per al camp `gravetatInfraccioCalculada` de l'exemple anterior, la configuració en FormsIO seria:

* Camp gravetatInfraccioCalculada, tipus text

*   **Calculated Value:**
    ```javascript
    let gravetats = data.infraccionsList.map(function(infraccio) { return infraccio.gravetatInfraccio; });
    if (gravetats.includes("Molt greu")) {
        return "Molt greu";
    } else if (gravetats.includes("Greu")) {
        return "Greu";
    } else {
        return "Lleu";
    }
    ```

### 2.3 Enllaç amb dades de referència (`referenceDataBinding`, `binding`)

**Semàntica en FormsIO:**

FormsIO proporciona components per carregar dades de referència externament, i implementar dependències entre selectors.

**Configuració FormsIO:**

1.  **Component de Selecció Principal (p.ex., Municipi)**: Utilitza un component de selecció (Dropdown, Select) i configura'l per carregar les dades de referència (llista de municipis) des d'una font externa (API, fitxer JSON).
2.  **Component de Selecció Dependent (p.ex., Codi Postal)**: Utilitza un altre component de selecció per al codi postal.
3.  **Expressió Condicional (Data Source):** En la configuració del component de selecció dependent, utilitza una expressió JavaScript per filtrar les dades de referència basant-se en el valor seleccionat al component principal.

**Identificació de Camps:**

*   El camp principal es troba a `"dependencies"` -> `"binding"`.
*   El camp dependent és el camp que conté la secció `"dependencies"` -> `"binding"`.
*   El recurs de dades de referència es troba a `"referenceData"`.

**Exemple:**

Per als camps `codiPostal` i `municipi` de l'exemple anterior, la configuració en FormsIO seria:

*   Municipi:
    *   Type: select
    *   Data Source Type: URL
    *   Data Source URL: /api/municipis
*   Codi Postal:
    *   Type: select
    *   Data Source Type: URL
    *   Data Source URL: `/api/codis_postals?municipi={{data.municipi}}`

### 2.4. Visibilitat Condicional (`visibility`)

**Semàntica en FormsIO:**

FormsIO proporciona la funcionalitat de "Conditional" per mostrar o ocultar components basant-se en expressions.

**Configuració FormsIO:**

1.  **Component**: Selecciona el component que vols mostrar/ocultar.
2.  **Conditional**: A la pestanya "Conditional" del component, defineix una expressió JavaScript que determini si el component ha de ser visible.

**Identificació de Camps:**

*   La condició de visibilitat es troba a `"dependencies"` -> `"visibility"`.
*   El camp afectat és el camp que conté la secció `"dependencies"` -> `"visibility"`.

**Exemple:**

Per al camp `prescripcioExpedientSancionadorGreu` de l'exemple anterior, la configuració en FormsIO seria:

*   prescripcioExpedientSancionadorGreu:
    *   Type: Date
    *   Conditional: `data.gravetatInfraccioCalculada === 'Greu'`

### 2.5. Format de Data (`dateFormat`)

**Semàntica en FormsIO:**

FormsIO permet formatar les dates mitjançant la configuració del component "Date".

**Configuració FormsIO:**

1.  **Component**: Selecciona el component Date
2.  **Format de visualització (Display Format)**: Selecciona o introdueix el format desitjat.
3.  **Format d'emmagatzematge (Storage Format)**: Selecciona o introdueix el format en el qual s'emmagatzemarà la data.

**Identificació de Camps:**

*   El format es troba a  `"decorator"` -> `"target"`.
*   El camp objectiu és el camp que conté la secció `"decorator"` -> `"rule":"dateFormat"`.

**Exemple:**

Per al camp `dataAltaExpedientSancionador` de l'exemple anterior, la configuració en FormsIO seria:

*  dataAltaExpedientSancionador
* Format de visualització: `dd/MM/yyyy`

### 2.6. Dependències de Requisit (`required`)

**Semàntica en FormsIO:**

FormsIO permet fer que un camp sigui obligatori condicionalment mitjançant la configuració "Required".

**Configuració FormsIO:**

1.  **Component**: Selecciona el component que vols fer obligatori condicionalment.
2.  **Required**: Utilitza una expressió javascript per que sigui True en el cas que sigui obligatori i False en cas contrari.

**Identificació de Camps:**

*   La condició per fer obligatori el camp es troba a `"dependencies"` -> `"required"`.
*   El camp objectiu és el camp que conté la secció `"dependencies"` -> `"required"`.

**Exemple:**

Per al camp `numIdentificacioSolicitantPracticaProves` de l'exemple anterior, la configuració en FormsIO seria:

*   numIdentificacioSolicitantPracticaProves
    *   Required: `data.tipusDocumentSolicitantPracticaProves === '2' || data.tipusDocumentSolicitantPracticaProves === '3'`

### 2.7 Consolidació (`consolidable`)

**Semàntica en FormsIO:**

Permet copiar el valor d'un camp a un altre. Això es fa amb una regla al Value component

**Configuració FormsIO:**

1. **Components**: Es necessari tindre els dos components
2. **Value**: S'ha d'escriure una regla javascript al camp objectiu que es compleixi amb el valor del camp a consolidar, d'aquesta manera, al modificar un camp, s'aplicarà a l'altre automàticament

**Identificació de Camps:**

*  El camp origen i desti es troba a `decorator` -> `target`

**Exemple:**

Per al camp `codiConducteInfractora` de l'exemple anterior, la configuració en FormsIO seria:

*   CodiConducteInfractora:
    *   Value (Javascript): `data.codiConducteInfractoraCapcalera`

### 2.8 Master-Detail Binding v2 (`masterData-v2` / `master`)

**Semàntica en FormsIO:**

Aquesta dependència es pot implementar amb una lògica personalitzada de JavaScript a FormsIO, connectant el selector amb una taula de dades i poblant valors depenent de la selecció.

**Configuració FormsIO:**

1.  **Component de Selecció Principal (p.ex., Categoria)**: Utilitza un component de selecció (Dropdown, Select) i configura'l per carregar les dades de referència (llista de categories) des d'una font externa (API, fitxer JSON).
2.  **Camps dependents**: Utilitza una expressió Javascript per popular els camps depenent de la fila seleccionada

**Identificació de Camps:**

*   El camp que dispara la dependencia es troba a `"dependencies"` -> `"binding"`
*   Els camps que es popularan es troben a `attributes`

**Exemple:**

Per al camp `infraccio` de l'exemple anterior, la configuració en FormsIO seria:

*  Categoria: Llista de Categories a una Taula Mestra
*  Als camps que s'han de popular (Javascript): `data.llistaCategories[data.categoria].preu`

### 2.9. Validació de Patró (`pattern`)

**Semàntica en FormsIO:**

FormsIO permet fer validacions per pattern

**Configuració FormsIO:**

1.  **Component**: Selecciona el component on vols incloure la validació
2.  **Regex**: Incloure la regular expression al camp

**Identificació de Camps:**

*   El pattern es troba a`pattern`.
*   El camp objectiu és el camp que conté l'atribut pattern

**Exemple:**

Per al camp `ampliacioDeDades$numeroRegistreEntradaInformacioRequerida` de l'exemple anterior, la configuració en FormsIO seria:

*   ampliacioDeDades$numeroRegistreEntradaInformacioRequerida
    *   Regex:  `^[0-9]+[\/][0-9]+[\/][0-9]+$`

### 2.10. Càlculs Aritmètics (`calculation`)

**Semàntica en FormsIO:**

S'implementa amb una expressió en JavaScript al Value component

**Configuració FormsIO:**

1. **Components**: Component de Text, per assignar el valor.
2. **Value**: Incloure una funció Javascript a l'objecte que faci el cálcul

**Identificació de Camps:**

*  Els camps que intervenen a l'operació es troben a `dependencies` -> `calculation` -> `fields`.
*  L'operació aritmètica a realitzar a `dependencies` -> `calculation` -> `formula`.

**Exemple:**

Per al camp `importReduccioReconeixement` de l'exemple anterior, la configuració en FormsIO seria:

*  importReduccioReconeixement: Value (Javascript): `data.sumatorioInfraccions* data.percBonificiacioReconeixement`

### 2.11 Avaluació Condicional (`evaluation`)

**Semàntica en FormsIO:**

S'implementa amb una expressió condicional (Calculated Value) javascript al Value component

**Configuració FormsIO:**

1. **Components**: Component de Text, per assignar el valor.
2. **Value**: Incloure una expressió Javascript que avalui la condició i assigni el valor corresponent.

**Identificació de Camps:**

*  El pattern es troba a`dependencies` -> `evaluation` -> `source`.
*   El camp objectiu és el camp que conté la secció `"decorator"` -> `"evaluation"`.

**Exemple:**

Per al camp `tipusDocument` de l'exemple anterior, la configuració en FormsIO seria:

*  tipusDocument
*   **Calculated Value:**
    ```javascript
    data.infractor['00001'].tipusDocument === '3' || data.infractor['00001'].tipusDocument === '5' || data.infractor['00001'].tipusDocument === '6' || data.infractor['00001'].tipusDocument === '7' || data.infractor['00001'].tipusDocument === '8' ? "Desconegut" : "Identificat"
    ```

## 3. Camps que cal anar a buscar a la BBDD

Per als camps que requereixen dades des de la base de dades (llistes de selecció, valors calculats a partir d'una taula mestra, etc.), s'han d'identificar i configurar les seves connexions a les fonts de dades externes a FormsIO. Els atributs del JSON que ajuden a identificar aquests camps són:

*   `referenceData`: Indica que el camp obté els seus valors d'una llista predefinida (taula lookup). El valor de `referenceData` indica el nom de la taula lookup.
*   `master`: Indica que el camp està enllaçat a un valor d'una taula mestra. Els atributs `column` i `table` indiquen la columna i la taula a la qual està enllaçat.

## 4. Conclusions

La migració de les definicions d'atributs i fórmules des del JSON a FormsIO requereix traduir la lògica existent a les capacitats de configuració i expressió de FormsIO. Algunes transformacions són directes, mentre que altres necessiten implementacions de JavaScript personalitzades. La clau per a una migració exitosa és una comprensió clara de les capacitats de FormsIO i una traducció precisa de la lògica de negoci original.
```

Ara aquest document hauria de ser complet i oferir una guia més detallada per a la implementació de les transformacions a FormsIO.
