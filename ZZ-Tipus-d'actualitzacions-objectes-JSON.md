JSON (JavaScript Object Notation) és un format lleuger d'intercanvi de dades, àmpliament utilitzat en aplicacions web i API. Sovint, necessitem modificar dades existents en format JSON. Aquest document descriu diferents tipus d'actualitzacions que es poden realitzar sobre una estructura JSON, amb exemples pràctics i la seva correspondència amb operacions d'actualització de MongoDB.

Suposem que tenim una col·lecció MongoDB anomenada `collection`.

**Nota sobre els exemples:** Als JSON resultants, els valors **actualitzats o afegits** es mostraran en **negreta**. Les **eliminacions** s'indicaran mitjançant un comentari `//` al costat o a la línia corresponent en el JSON final, mostrant l'estat després de l'eliminació.

## 1. Actualització d'un Atribut Simple

Canvi del valor d'una clau simple.

**JSON Original:**

```json
{
  "_id": ".....",
  "id": 123,
  "nom": "Producte A",
  "actiu": true,
  "stock": 50
}
```

**Actualització:** Canviar `actiu` a `false`.

**JSON Resultant:**

```json
{
  "_id": ".....",
  "id": 123,
  "nom": "Producte A",
  "actiu": **false**, // Valor actualitzat
  "stock": 50
}
```

**Semàntica MongoDB:**

```javascript
// Filtre: { "id": 123 }
// Actualització: { $set: { "actiu": false } }
db.collection.updateOne({ "id": 123 }, { $set: { "actiu": false } });
```

---

## 2. Actualització d'un Atribut Simple Múltiple (Array Simple)

Actualització d'un array de valors simples.

### 2.1. Substitució Completa de l'Array

Reemplaçar tot l'array.

**JSON Original:**

```json
{
  "_id": "...",
  "id_usuari": 456,
  "nom": "Anna",
  "etiquetes": ["client", "vip", "promocio"]
}
```

**Actualització:** Canviar etiquetes a `["inactiu", "arxivat"]`.

**JSON Resultant:**

```json
{
  "_id": "...",
  "id_usuari": 456,
  "nom": "Anna",
  "etiquetes": **["inactiu", "arxivat"]** // Array completament substituït
}
```

**Semàntica MongoDB:**

```javascript
// Filtre: { "id_usuari": 456 }
// Actualització: { $set: { "etiquetes": ["inactiu", "arxivat"] } }
db.collection.updateOne({ "id_usuari": 456 }, { $set: { "etiquetes": ["inactiu", "arxivat"] } });
```

### 2.2. Addició d'Elements a l'Array

Afegir nous elements a l'array existent.

**JSON Original:**

```json
{
  "_id": "...",
  "id_usuari": 456,
  "nom": "Anna",
  "etiquetes": ["client", "vip"]
}
```

**Actualització:** Afegir `"newsletter"`.

**JSON Resultant:**

```json
{
  "_id": "...",
  "id_usuari": 456,
  "nom": "Anna",
  "etiquetes": ["client", "vip", **"newsletter"**] // Element afegit
}
```

**Semàntica MongoDB:**

```javascript
// Filtre: { "id_usuari": 456 }
// Actualització (usant $addToSet per evitar duplicats):
// { $addToSet: { "etiquetes": "newsletter" } }
db.collection.updateOne({ "id_usuari": 456 }, { $addToSet: { "etiquetes": "newsletter" } });
```

---

## 3. Actualització d'un Atribut Complex (Objecte)

Modificació d'un objecte anidat.

### 3.1. Substitució Completa de l'Objecte

Reemplaçar tot l'objecte anidat.

**JSON Original:**

```json
{
  "_id": "...",
  "id_comanda": 789,
  "producte": "Llibre",
  "detalls_enviament": {
    "adreça": "Carrer Major, 1",
    "ciutat": "Barcelona",
    "codi_postal": "08001"
  }
}
```

**Actualització:** Canviar completament `detalls_enviament`.

**JSON Resultant:**

```json
{
  "_id": "...",
  "id_comanda": 789,
  "producte": "Llibre",
  "detalls_enviament": **{
    "empresa": "Missatgeria Ràpida",
    "numero_seguiment": "XYZ123456",
    "estimat_lliurament": "2024-03-15"
  }** // Objecte completament substituït
}
```

**Semàntica MongoDB:**

```javascript
const filtre = { "id_comanda": 789 };
const nouObjecte = {
  "empresa": "Missatgeria Ràpida",
  "numero_seguiment": "XYZ123456",
  "estimat_lliurament": "2024-03-15"
};
// Filtre: { "id_comanda": 789 }
// Actualització: { $set: { "detalls_enviament": nouObjecte } }
db.collection.updateOne(filtre, { $set: { "detalls_enviament": nouObjecte } });
```

### 3.2. Fusió (Merge) de l'Objecte

Actualitzar/afegir camps dins l'objecte anidat.

**JSON Original:**

```json
{
  "_id": "...",
  "id_comanda": 789,
  "producte": "Llibre",
  "detalls_enviament": {
    "adreça": "Carrer Major, 1",
    "ciutat": "Barcelona",
    "codi_postal": "08001"
  }
}
```

**Actualització:** Canviar `ciutat` i afegir `telefon_contacte`.

**JSON Resultant:**

```json
{
  "_id": "...",
  "id_comanda": 789,
  "producte": "Llibre",
  "detalls_enviament": {
    "adreça": "Carrer Major, 1",
    "ciutat": **"Girona"**, // Valor actualitzat
    "codi_postal": "08001",
    **"telefon_contacte": "930000000"** // Camp afegit
  }
}
```

**Semàntica MongoDB:**

```javascript
// Filtre: { "id_comanda": 789 }
// Actualització (usant dot notation):
// { $set: { "detalls_enviament.ciutat": "Girona", "detalls_enviament.telefon_contacte": "930000000" } }
db.collection.updateOne({ "id_comanda": 789 }, {
  $set: {
    "detalls_enviament.ciutat": "Girona",
    "detalls_enviament.telefon_contacte": "930000000"
  }
});
```

---

## 4. Actualització d'un Atribut Complex Múltiple (Array d'Objectes)

Modificació d'un array que conté objectes.

### 4.1. Substitució Completa de l'Array d'Objectes

Reemplaçar tot l'array d'objectes.

**JSON Original:**

```json
{
  "_id": "...",
  "id_projecte": "PROJ01",
  "tasques": [
    {"id": 1, "descripcio": "Disseny inicial", "estat": "Completat"},
    {"id": 2, "descripcio": "Desenvolupament", "estat": "En progrés"}
  ]
}
```

**Actualització:** Reemplaçar totes les tasques.

**JSON Resultant:**

```json
{
  "_id": "...",
  "id_projecte": "PROJ01",
  "tasques": **[
    {"id": 3, "descripcio": "Revisió QA", "estat": "Pendent"},
    {"id": 4, "descripcio": "Desplegament", "estat": "Pendent"}
  ]** // Array d'objectes completament substituït
}
```

**Semàntica MongoDB:**

```javascript
const filtre = { "id_projecte": "PROJ01" };
const nouArrayTasques = [
  {"id": 3, "descripcio": "Revisió QA", "estat": "Pendent"},
  {"id": 4, "descripcio": "Desplegament", "estat": "Pendent"}
];
// Filtre: { "id_projecte": "PROJ01" }
// Actualització: { $set: { "tasques": nouArrayTasques } }
db.collection.updateOne(filtre, { $set: { "tasques": nouArrayTasques } });
```

### 4.2. Addició d'Objectes a l'Array

Afegir nous objectes a l'array.

**JSON Original:**

```json
{
  "_id": "...",
  "id_projecte": "PROJ01",
  "tasques": [
    {"id": 1, "descripcio": "Disseny inicial", "estat": "Completat"}
  ]
}
```

**Actualització:** Afegir una nova tasca.

**JSON Resultant:**

```json
{
  "_id": "...",
  "id_projecte": "PROJ01",
  "tasques": [
    {"id": 1, "descripcio": "Disseny inicial", "estat": "Completat"},
    **{"id": 2, "descripcio": "Desenvolupament", "estat": "Pendent"}** // Objecte afegit
  ]
}
```

**Semàntica MongoDB:**

```javascript
const filtre = { "id_projecte": "PROJ01" };
const novaTasca = { "id": 2, "descripcio": "Desenvolupament", "estat": "Pendent" };
// Filtre: { "id_projecte": "PROJ01" }
// Actualització: { $push: { "tasques": novaTasca } }
db.collection.updateOne(filtre, { $push: { "tasques": novaTasca } });
```

### 4.3. Actualització d'Objectes Específics dins l'Array

Modificar objectes concrets dins l'array, identificats per un camp.

#### 4.3.1. Substitució d'un Objecte Específic (per ID)

Reemplaçar completament un objecte dins l'array.

**JSON Original:**

```json
{
  "_id": "...",
  "id_projecte": "PROJ01",
  "tasques": [
    {"id": 1, "descripcio": "Disseny inicial", "estat": "Completat"},
    {"id": 2, "descripcio": "Desenvolupament", "estat": "En progrés"}, // Aquest es substituirà
    {"id": 3, "descripcio": "Documentació", "estat": "Pendent"}
  ]
}
```

**Actualització:** Substituir la tasca amb `id: 2`.

**JSON Resultant:**

```json
{
  "_id": "...",
  "id_projecte": "PROJ01",
  "tasques": [
    {"id": 1, "descripcio": "Disseny inicial", "estat": "Completat"},
    **{ // Objecte completament substituït dins l'array
      "id": 2,
      "descripcio": "Desenvolupament Backend",
      "estat": "Completat",
      "assignat_a": "Joan"
    }**,
    {"id": 3, "descripcio": "Documentació", "estat": "Pendent"}
  ]
}
```

**Semàntica MongoDB:**

```javascript
const filtre = { "id_projecte": "PROJ01", "tasques.id": 2 };
const objecteSubstitut = {
  "id": 2, "descripcio": "Desenvolupament Backend", "estat": "Completat", "assignat_a": "Joan"
};
// Actualització amb arrayFilters:
// { $set: { "tasques.$[elem]": objecteSubstitut } }
// Opcions: { arrayFilters: [ { "elem.id": 2 } ] }
db.collection.updateOne(
  filtre,
  { $set: { "tasques.$[elem]": objecteSubstitut } },
  { arrayFilters: [ { "elem.id": 2 } ] }
);
```

#### 4.3.2. Fusió (Merge) d'un Objecte Específic (per ID)

Actualitzar camps específics d'un objecte dins l'array.

**JSON Original:**

```json
{
  "_id": "...",
  "id_projecte": "PROJ01",
  "tasques": [
    {"id": 1, "descripcio": "Disseny inicial", "estat": "Completat"},
    {"id": 2, "descripcio": "Desenvolupament", "estat": "En progrés"} // Aquest es modificarà
  ]
}
```

**Actualització:** Canviar `estat` a `"Revisió"` i afegir `prioritat` a la tasca amb `id: 2`.

**JSON Resultant:**

```json
{
  "_id": "...",
  "id_projecte": "PROJ01",
  "tasques": [
    {"id": 1, "descripcio": "Disseny inicial", "estat": "Completat"},
    {
      "id": 2,
      "descripcio": "Desenvolupament",
      "estat": **"Revisió"**, // Valor actualitzat
      **"prioritat": "Alta"** // Camp afegit
    }
  ]
}
```

**Semàntica MongoDB:**

```javascript
const filtre = { "id_projecte": "PROJ01", "tasques.id": 2 };
// Actualització amb arrayFilters i dot notation:
// { $set: { "tasques.$[elem].estat": "Revisió", "tasques.$[elem].prioritat": "Alta" } }
// Opcions: { arrayFilters: [ { "elem.id": 2 } ] }
db.collection.updateOne(
  filtre,
  { $set: { "tasques.$[elem].estat": "Revisió", "tasques.$[elem].prioritat": "Alta" } },
  { arrayFilters: [ { "elem.id": 2 } ] }
);
```

---

## 5. Eliminació d'un Atribut

Eliminar un parell clau-valor complet.

**JSON Original:**

```json
{
  "_id": "...",
  "id": 101,
  "nom": "Article Temporal",
  "descripcio": "Això s'ha d'eliminar", // Aquest camp s'eliminarà
  "data_creacio": "2024-01-01"
}
```

**Actualització:** Eliminar el camp `descripcio`.

**JSON Resultant:**

```json
{
  "_id": "...",
  "id": 101,
  "nom": "Article Temporal",
  // El camp 'descripcio' ha estat eliminat
  "data_creacio": "2024-01-01"
}
```

**Semàntica MongoDB:**

```javascript
// Filtre: { "id": 101 }
// Actualització: { $unset: { "descripcio": "" } }
db.collection.updateOne({ "id": 101 }, { $unset: { "descripcio": "" } });
```

---

## 6. Eliminació d'un Element d'un Array

Treure un element específic d'un array.

### 6.1 Eliminació per Valor (Array Simple)

Eliminar un valor concret d'un array simple.

**JSON Original:**

```json
{
  "_id": "...",
  "id_config": "C001",
  "permisos": ["llegir", "escriure", "eliminar", "compartir"] // "eliminar" es treurà
}
```

**Actualització:** Eliminar el permís `"eliminar"`.

**JSON Resultant:**

```json
{
  "_id": "...",
  "id_config": "C001",
  "permisos": ["llegir", "escriure", "compartir"] // L'element "eliminar" ha estat eliminat
}
```

**Semàntica MongoDB:**

```javascript
// Filtre: { "id_config": "C001" }
// Actualització: { $pull: { "permisos": "eliminar" } }
db.collection.updateOne({ "id_config": "C001" }, { $pull: { "permisos": "eliminar" } });
```

### 6.2 Eliminació d'Objecte per ID (Array d'Objectes)

Eliminar un objecte sencer de l'array basant-se en una condició.

**JSON Original:**

```json
{
  "_id": "...",
  "id_cistella": "CART99",
  "items": [
    {"product_id": "A1", "quantitat": 2},
    {"product_id": "B2", "quantitat": 1}, // Aquest objecte s'eliminarà
    {"product_id": "C3", "quantitat": 5}
  ]
}
```

**Actualització:** Eliminar l'item amb `product_id: "B2"`.

**JSON Resultant:**

```json
{
  "_id": "...",
  "id_cistella": "CART99",
  "items": [
    {"product_id": "A1", "quantitat": 2},
    // L'objecte amb product_id: "B2" ha estat eliminat
    {"product_id": "C3", "quantitat": 5}
  ]
}
```

**Semàntica MongoDB:**

```javascript
// Filtre: { "id_cistella": "CART99" }
// Actualització: { $pull: { "items": { "product_id": "B2" } } }
db.collection.updateOne({ "id_cistella": "CART99" }, { $pull: { "items": { "product_id": "B2" } } });
```

D'acord, afegim un nou apartat que analitza l'efecte de l'opció `upsert: true` en cada un dels escenaris d'actualització definits anteriorment a MongoDB.

```markdown
# Tipus d'Actualitzacions de Dades en JSON (amb exemples MongoDB)

... (Contingut anterior de l'1 al 6) ...

---

## 7. Comportament amb Upsert (`upsert: true`) a MongoDB

L'opció `upsert: true` en les operacions d'actualització de MongoDB (`updateOne`, `updateMany`, `findAndModify`, `findOneAndUpdate`, `findOneAndReplace`) té un comportament específic:
*   Si el filtre (`filter`) troba un o més documents, s'aplica l'actualització com s'ha descrit anteriorment (al primer document trobat per `updateOne` o `findOneAndUpdate`, o a tots per `updateMany`).
*   Si el filtre **no troba cap document**, MongoDB **insereix un nou document**. Aquest nou document es crea combinant els camps del **filtre d'igualtat** amb els camps aplicats per l'operador d'actualització (`$set`, `$push`, etc.).

Analitzem com afecta això a cada cas:

### 7.1. Upsert en Actualització d'Atribut Simple (Cas 1)

*   **Operació Original:** `db.collection.updateOne({ "id": 123 }, { $set: { "actiu": false } });`
*   **Amb Upsert:** `db.collection.updateOne({ "id": 123 }, { $set: { "actiu": false } }, { upsert: true });`
*   **Comportament si `id: 123` NO existeix:** MongoDB crearà un nou document. Combinarà el filtre (`id: 123`) amb el `$set` (`actiu: false`).
*   **Document Creat:** `{ "_id": ObjectId("..."), "id": 123, "actiu": false }`
*   **Anàlisi:** Simplifica. Permet crear el document amb el valor inicial desitjat si no existeix, o actualitzar-lo si ja hi és, en una sola operació. És un ús molt comú i eficient de `upsert`.

### 7.2. Upsert en Actualització d'Array Simple

#### 7.2.1. Substitució Completa (Cas 2.1)

*   **Operació Original:** `db.collection.updateOne({ "id_usuari": 456 }, { $set: { "etiquetes": ["inactiu", "arxivat"] } });`
*   **Amb Upsert:** `db.collection.updateOne({ "id_usuari": 456 }, { $set: { "etiquetes": ["inactiu", "arxivat"] } }, { upsert: true });`
*   **Comportament si `id_usuari: 456` NO existeix:** Es crearà un nou document.
*   **Document Creat:** `{ "_id": ObjectId("..."), "id_usuari": 456, "etiquetes": ["inactiu", "arxivat"] }`
*   **Anàlisi:** Simplifica. Assegura que l'usuari existeixi amb aquelles etiquetes exactes, creant-lo si és necessari.

#### 7.2.2. Addició d'Elements (Cas 2.2)

*   **Operació Original:** `db.collection.updateOne({ "id_usuari": 456 }, { $addToSet: { "etiquetes": "newsletter" } });`
*   **Amb Upsert:** `db.collection.updateOne({ "id_usuari": 456 }, { $addToSet: { "etiquetes": "newsletter" } }, { upsert: true });`
*   **Comportament si `id_usuari: 456` NO existeix:** Es crearà un nou document. L'operador `$addToSet` (o `$push`) aplicat a un camp inexistent el crea com un array amb l'element especificat.
*   **Document Creat:** `{ "_id": ObjectId("..."), "id_usuari": 456, "etiquetes": ["newsletter"] }`
*   **Anàlisi:** Simplifica. Garanteix que l'usuari existeixi i que tingui l'etiqueta (creant l'usuari i l'array si cal).

### 7.3. Upsert en Actualització d'Objecte Complex

#### 7.3.1. Substitució Completa (Cas 3.1)

*   **Operació Original:** `db.collection.updateOne({ "id_comanda": 789 }, { $set: { "detalls_enviament": { ... } } });`
*   **Amb Upsert:** `db.collection.updateOne({ "id_comanda": 789 }, { $set: { "detalls_enviament": { ... } } }, { upsert: true });`
*   **Comportament si `id_comanda: 789` NO existeix:** Es crearà un nou document.
*   **Document Creat:** `{ "_id": ObjectId("..."), "id_comanda": 789, "detalls_enviament": { ... } }` (amb el nou objecte)
*   **Anàlisi:** Simplifica. Assegura que la comanda existeixi amb els detalls d'enviament especificats.

#### 7.3.2. Fusió (Merge) (Cas 3.2)

*   **Operació Original:** `db.collection.updateOne({ "id_comanda": 789 }, { $set: { "detalls_enviament.ciutat": "Girona", "detalls_enviament.telefon_contacte": "..." } });`
*   **Amb Upsert:** `db.collection.updateOne({ "id_comanda": 789 }, { $set: { "detalls_enviament.ciutat": "Girona", "detalls_enviament.telefon_contacte": "..." } }, { upsert: true });`
*   **Comportament si `id_comanda: 789` NO existeix:** Es crearà un nou document. La notació de punt crearà l'estructura anidada necessària.
*   **Document Creat:** `{ "_id": ObjectId("..."), "id_comanda": 789, "detalls_enviament": { "ciutat": "Girona", "telefon_contacte": "..." } }`
*   **Anàlisi:** Simplifica. Permet inicialitzar una comanda amb camps específics dins d'un objecte anidat, fins i tot si la comanda no existia prèviament.

### 7.4. Upsert en Actualització d'Array d'Objectes

#### 7.4.1. Substitució Completa (Cas 4.1)

*   **Operació Original:** `db.collection.updateOne({ "id_projecte": "PROJ01" }, { $set: { "tasques": [ ... ] } });`
*   **Amb Upsert:** `db.collection.updateOne({ "id_projecte": "PROJ01" }, { $set: { "tasques": [ ... ] } }, { upsert: true });`
*   **Comportament si `id_projecte: "PROJ01"` NO existeix:** Es crearà un nou document.
*   **Document Creat:** `{ "_id": ObjectId("..."), "id_projecte": "PROJ01", "tasques": [ ... ] }` (amb el nou array de tasques)
*   **Anàlisi:** Simplifica. Assegura que el projecte existeixi amb exactament aquestes tasques.

#### 7.4.2. Addició d'Objectes (Cas 4.2)

*   **Operació Original:** `db.collection.updateOne({ "id_projecte": "PROJ01" }, { $push: { "tasques": { ... } } });`
*   **Amb Upsert:** `db.collection.updateOne({ "id_projecte": "PROJ01" }, { $push: { "tasques": { ... } } }, { upsert: true });`
*   **Comportament si `id_projecte: "PROJ01"` NO existeix:** Es crearà un nou document, i `$push` crearà l'array `tasques` amb el nou objecte.
*   **Document Creat:** `{ "_id": ObjectId("..."), "id_projecte": "PROJ01", "tasques": [ { ... } ] }` (amb la tasca nova)
*   **Anàlisi:** Simplifica. Assegura que el projecte existeixi i contingui la tasca indicada (creant el projecte i l'array si cal).

#### 7.4.3. Actualització d'Objectes Específics (Cas 4.3.1 i 4.3.2)

*   **Operacions Originals:** Utilitzen `arrayFilters` per identificar l'element dins l'array.
    *   `updateOne({ "id_projecte": "PROJ01", "tasques.id": 2 }, { $set: { "tasques.$[elem]": ... } }, { arrayFilters: ..., upsert: true });`
    *   `updateOne({ "id_projecte": "PROJ01", "tasques.id": 2 }, { $set: { "tasques.$[elem].estat": ... } }, { arrayFilters: ..., upsert: true });`
*   **Comportament si `id_projecte: "PROJ01"` NO existeix (o cap projecte compleix `tasques.id: 2`):** MongoDB intentarà crear un nou document basat en el filtre. El filtre conté `"id_projecte": "PROJ01"`. L'element `"tasques.id": 2` és una condició sobre un array *existent*.
    *   Quan es crea el document nou, només tindrà `id_projecte: "PROJ01"`. **No tindrà un array `tasques` preexistent**.
    *   L'operador d'actualització (`$set` amb `$[elem]`) depèn que `arrayFilters` trobi un element que coincideixi. Com que l'array `tasques` no existeix en el moment de la inserció (upsert), `arrayFilters` no trobarà res.
    *   **Resultat probable:** Es crea un document `{ "_id": ObjectId("..."), "id_projecte": "PROJ01" }`, però l'actualització sobre l'element de l'array **no s'aplica**. Això **no** és probablement el que es busca (que seria crear el projecte JA AMB la tasca específica modificada o inserida).
*   **Document Creat:** `{ "_id": ObjectId("..."), "id_projecte": "PROJ01" }` (l'actualització de la tasca falla en la inserció)
*   **Anàlisi:** **Complica / No funciona com s'esperaria intuitivament**. L'ús d'`upsert` amb actualitzacions posicionals (`$` o `arrayFilters`) és problemàtic perquè l'element que es vol modificar no existeix en el moment de la creació del document. En aquests casos, és millor:
    1.  Fer un upsert simple per assegurar que el document principal existeix (p.ex., només amb `id_projecte`).
    2.  Fer una segona operació d'actualització (sense upsert) per modificar/afegir l'element a l'array.
    O bé, gestionar la lògica de creació completa a l'aplicació.

### 7.5. Upsert en Eliminació d'Atribut (Cas 5)

*   **Operació Original:** `db.collection.updateOne({ "id": 101 }, { $unset: { "descripcio": "" } });`
*   **Amb Upsert:** `db.collection.updateOne({ "id": 101 }, { $unset: { "descripcio": "" } }, { upsert: true });`
*   **Comportament si `id: 101` NO existeix:** Es crearà un nou document només amb els camps del filtre. `$unset` no té efecte durant la creació, ja que el camp `descripcio` no existeix per ser eliminat.
*   **Document Creat:** `{ "_id": ObjectId("..."), "id": 101 }`
*   **Anàlisi:** Complicació lleu / Efecte secundari inesperat. Si la intenció era *només* eliminar el camp si existia, fer un upsert pot crear un document nou no desitjat. Si la intenció és "assegurar que el document existeix i que NO té el camp `descripcio`", llavors funciona, però pot ser confús. Normalment, les operacions d'eliminació (`$unset`, `$pull`) no es combinen amb `upsert`.

### 7.6. Upsert en Eliminació d'Element d'Array (Cas 6)

#### 7.6.1 Eliminació per Valor Simple (Cas 6.1)

*   **Operació Original:** `db.collection.updateOne({ "id_config": "C001" }, { $pull: { "permisos": "eliminar" } });`
*   **Amb Upsert:** `db.collection.updateOne({ "id_config": "C001" }, { $pull: { "permisos": "eliminar" } }, { upsert: true });`
*   **Comportament si `id_config: "C001"` NO existeix:** Es crearà un nou document `{ "_id": ObjectId("..."), "id_config": "C001" }`. `$pull` no té efecte en la creació.
*   **Anàlisi:** Similar a `$unset`, complica si la intenció era només eliminar. L'upsert crea un document buit (sense l'array `permisos`).

#### 7.6.2 Eliminació d'Objecte per ID (Cas 6.2)

*   **Operació Original:** `db.collection.updateOne({ "id_cistella": "CART99" }, { $pull: { "items": { "product_id": "B2" } } });`
*   **Amb Upsert:** `db.collection.updateOne({ "id_cistella": "CART99" }, { $pull: { "items": { "product_id": "B2" } } }, { upsert: true });`
*   **Comportament si `id_cistella: "CART99"` NO existeix:** Es crearà un nou document `{ "_id": ObjectId("..."), "id_cistella": "CART99" }`. `$pull` no té efecte en la creació.
*   **Anàlisi:** Igual que l'anterior, complica si la intenció era només eliminar l'element.

### Conclusió sobre Upsert

*   **Simplifica** enormement els casos on es vol **definir o afegir** informació (amb `$set`, `$push`, `$addToSet`), assegurant que el document existeix amb l'estat desitjat. Funciona bé per a camps simples, objectes complets, arrays complets i addicions a arrays/objectes.
*   **Complica o no funciona intuïtivament** quan l'actualització depèn de l'**existència prèvia d'estructura dins el document**, com és el cas de les actualitzacions posicionals en arrays (`arrayFilters`, `$`).
*   **Generalment no és adequat** per a operacions que tenen com a objectiu principal l'**eliminació** (`$unset`, `$pull`), ja que l'efecte secundari de crear un document pot ser no desitjat.

Cal avaluar cas per cas si el comportament d'`upsert` s'alinea amb la lògica de negoci desitjada quan el document no existeix.
```
