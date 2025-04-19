D'acord, aquí tens la versió revisada del document Markdown. He incorporat l'opció { upsert: true } a les comandes de MongoDB en aquells casos on aporta valor (principalment operacions de creació o actualització/addició que es beneficien de garantir l'existència del document), i he mantingut les comandes originals (sense upsert) on aquesta opció seria problemàtica o no tindria sentit (eliminacions, actualitzacions posicionals complexes). He afegit petites notes explicatives a cada secció de MongoDB.

# Tipus d'Actualitzacions de Dades en JSON (amb exemples MongoDB optimitzats amb Upsert)

JSON (JavaScript Object Notation) és un format lleuger d'intercanvi de dades, àmpliament utilitzat en aplicacions web i API. Sovint, necessitem modificar dades existents en format JSON. Aquest document descriu diferents tipus d'actualitzacions que es poden realitzar sobre una estructura JSON, amb exemples pràctics i la seva correspondència amb operacions d'actualització de MongoDB, utilitzant l'opció `upsert` quan és beneficiós.

Suposem que tenim una col·lecció MongoDB anomenada `collection`.

**Nota sobre els exemples:** Als JSON resultants, els valors **actualitzats o afegits** es mostraran en **negreta**. Les **eliminacions** s'indicaran mitjançant un comentari `//` al costat o a la línia corresponent en el JSON final, mostrant l'estat després de l'eliminació.

## 1. Actualització d'un Atribut Simple

Canvi del valor d'una clau simple.

**JSON Original:**

```json
{
  "_id": ObjectId("..."),
  "id": 123,
  "nom": "Producte A",
  "actiu": true,
  "stock": 50
}


Actualització: Canviar actiu a false.

JSON Resultant:

{
  "_id": ObjectId("..."),
  "id": 123,
  "nom": "Producte A",
  "actiu": **false**, // Valor actualitzat
  "stock": 50
}
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
Json
IGNORE_WHEN_COPYING_END

Semàntica MongoDB:

S'utilitza $set. L'opció { upsert: true } és molt útil aquí: si el document amb id: 123 existeix, l'actualitza; si no existeix, el crea directament amb id: 123 i actiu: false.

db.collection.updateOne(
  { "id": 123 },                 // Filtre
  { $set: { "actiu": false } },  // Actualització
  { upsert: true }              // Opció: Crea si no existeix
);
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
JavaScript
IGNORE_WHEN_COPYING_END
2. Actualització d'un Atribut Simple Múltiple (Array Simple)

Actualització d'un array de valors simples.

2.1. Substitució Completa de l'Array

Reemplaçar tot l'array.

JSON Original:

{
  "_id": ObjectId("..."),
  "id_usuari": 456,
  "nom": "Anna",
  "etiquetes": ["client", "vip", "promocio"]
}
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
Json
IGNORE_WHEN_COPYING_END

Actualització: Canviar etiquetes a ["inactiu", "arxivat"].

JSON Resultant:

{
  "_id": ObjectId("..."),
  "id_usuari": 456,
  "nom": "Anna",
  "etiquetes": **["inactiu", "arxivat"]** // Array completament substituït
}
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
Json
IGNORE_WHEN_COPYING_END

Semàntica MongoDB:

S'usa $set. { upsert: true } assegura que l'usuari 456 existeixi i tingui exactament aquestes etiquetes, creant-lo si és necessari.

db.collection.updateOne(
  { "id_usuari": 456 },
  { $set: { "etiquetes": ["inactiu", "arxivat"] } },
  { upsert: true }
);
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
JavaScript
IGNORE_WHEN_COPYING_END
2.2. Addició d'Elements a l'Array

Afegir nous elements a l'array existent.

JSON Original:

{
  "_id": ObjectId("..."),
  "id_usuari": 456,
  "nom": "Anna",
  "etiquetes": ["client", "vip"]
}
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
Json
IGNORE_WHEN_COPYING_END

Actualització: Afegir "newsletter".

JSON Resultant:

{
  "_id": ObjectId("..."),
  "id_usuari": 456,
  "nom": "Anna",
  "etiquetes": ["client", "vip", **"newsletter"**] // Element afegit
}
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
Json
IGNORE_WHEN_COPYING_END

Semàntica MongoDB:

S'usa $addToSet (o $push). { upsert: true } garanteix que l'usuari existeixi i tingui l'etiqueta. Si l'usuari no existeix, es crea amb l'array etiquetes contenint només l'element afegit.

db.collection.updateOne(
  { "id_usuari": 456 },
  { $addToSet: { "etiquetes": "newsletter" } }, // $addToSet evita duplicats
  { upsert: true }
);
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
JavaScript
IGNORE_WHEN_COPYING_END
3. Actualització d'un Atribut Complex (Objecte)

Modificació d'un objecte anidat.

3.1. Substitució Completa de l'Objecte

Reemplaçar tot l'objecte anidat.

JSON Original:

{
  "_id": ObjectId("..."),
  "id_comanda": 789,
  "producte": "Llibre",
  "detalls_enviament": {
    "adreça": "Carrer Major, 1",
    "ciutat": "Barcelona",
    "codi_postal": "08001"
  }
}
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
Json
IGNORE_WHEN_COPYING_END

Actualització: Canviar completament detalls_enviament.

JSON Resultant:

{
  "_id": ObjectId("..."),
  "id_comanda": 789,
  "producte": "Llibre",
  "detalls_enviament": **{
    "empresa": "Missatgeria Ràpida",
    "numero_seguiment": "XYZ123456",
    "estimat_lliurament": "2024-03-15"
  }** // Objecte completament substituït
}
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
Json
IGNORE_WHEN_COPYING_END

Semàntica MongoDB:

S'usa $set. { upsert: true } assegura que la comanda existeixi amb els detalls d'enviament especificats, creant-la si no existeix.

const nouObjecte = {
  "empresa": "Missatgeria Ràpida",
  "numero_seguiment": "XYZ123456",
  "estimat_lliurament": "2024-03-15"
};
db.collection.updateOne(
  { "id_comanda": 789 },
  { $set: { "detalls_enviament": nouObjecte } },
  { upsert: true }
);
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
JavaScript
IGNORE_WHEN_COPYING_END
3.2. Fusió (Merge) de l'Objecte

Actualitzar/afegir camps dins l'objecte anidat.

JSON Original:

{
  "_id": ObjectId("..."),
  "id_comanda": 789,
  "producte": "Llibre",
  "detalls_enviament": {
    "adreça": "Carrer Major, 1",
    "ciutat": "Barcelona",
    "codi_postal": "08001"
  }
}
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
Json
IGNORE_WHEN_COPYING_END

Actualització: Canviar ciutat i afegir telefon_contacte.

JSON Resultant:

{
  "_id": ObjectId("..."),
  "id_comanda": 789,
  "producte": "Llibre",
  "detalls_enviament": {
    "adreça": "Carrer Major, 1",
    "ciutat": **"Girona"**, // Valor actualitzat
    "codi_postal": "08001",
    **"telefon_contacte": "930000000"** // Camp afegit
  }
}
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
Json
IGNORE_WHEN_COPYING_END

Semàntica MongoDB:

S'usa $set amb notació de punt. { upsert: true } permet crear la comanda si no existeix, inicialitzant directament l'objecte detalls_enviament amb els camps especificats.

db.collection.updateOne(
  { "id_comanda": 789 },
  { $set: {
      "detalls_enviament.ciutat": "Girona",
      "detalls_enviament.telefon_contacte": "930000000"
    }
  },
  { upsert: true }
);
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
JavaScript
IGNORE_WHEN_COPYING_END
4. Actualització d'un Atribut Complex Múltiple (Array d'Objectes)

Modificació d'un array que conté objectes.

4.1. Substitució Completa de l'Array d'Objectes

Reemplaçar tot l'array d'objectes.

JSON Original:

{
  "_id": ObjectId("..."),
  "id_projecte": "PROJ01",
  "tasques": [
    {"id": 1, "descripcio": "Disseny inicial", "estat": "Completat"},
    {"id": 2, "descripcio": "Desenvolupament", "estat": "En progrés"}
  ]
}
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
Json
IGNORE_WHEN_COPYING_END

Actualització: Reemplaçar totes les tasques.

JSON Resultant:

{
  "_id": ObjectId("..."),
  "id_projecte": "PROJ01",
  "tasques": **[
    {"id": 3, "descripcio": "Revisió QA", "estat": "Pendent"},
    {"id": 4, "descripcio": "Desplegament", "estat": "Pendent"}
  ]** // Array d'objectes completament substituït
}
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
Json
IGNORE_WHEN_COPYING_END

Semàntica MongoDB:

S'usa $set. { upsert: true } garanteix que el projecte existeixi amb exactament aquestes tasques, creant el projecte si cal.

const nouArrayTasques = [
  {"id": 3, "descripcio": "Revisió QA", "estat": "Pendent"},
  {"id": 4, "descripcio": "Desplegament", "estat": "Pendent"}
];
db.collection.updateOne(
  { "id_projecte": "PROJ01" },
  { $set: { "tasques": nouArrayTasques } },
  { upsert: true }
);
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
JavaScript
IGNORE_WHEN_COPYING_END
4.2. Addició d'Objectes a l'Array

Afegir nous objectes a l'array.

JSON Original:

{
  "_id": ObjectId("..."),
  "id_projecte": "PROJ01",
  "tasques": [
    {"id": 1, "descripcio": "Disseny inicial", "estat": "Completat"}
  ]
}
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
Json
IGNORE_WHEN_COPYING_END

Actualització: Afegir una nova tasca.

JSON Resultant:

{
  "_id": ObjectId("..."),
  "id_projecte": "PROJ01",
  "tasques": [
    {"id": 1, "descripcio": "Disseny inicial", "estat": "Completat"},
    **{"id": 2, "descripcio": "Desenvolupament", "estat": "Pendent"}** // Objecte afegit
  ]
}
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
Json
IGNORE_WHEN_COPYING_END

Semàntica MongoDB:

S'usa $push. { upsert: true } assegura que el projecte existeixi i contingui la nova tasca. Si el projecte no existeix, es crea amb l'array tasques contenint només la nova tasca.

const novaTasca = { "id": 2, "descripcio": "Desenvolupament", "estat": "Pendent" };
db.collection.updateOne(
  { "id_projecte": "PROJ01" },
  { $push: { "tasques": novaTasca } },
  { upsert: true }
);
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
JavaScript
IGNORE_WHEN_COPYING_END
4.3. Actualització d'Objectes Específics dins l'Array

Modificar objectes concrets dins l'array, identificats per un camp.

4.3.1. Substitució d'un Objecte Específic (per ID)

Reemplaçar completament un objecte dins l'array.

JSON Original:

{
  "_id": ObjectId("..."),
  "id_projecte": "PROJ01",
  "tasques": [
    {"id": 1, "descripcio": "Disseny inicial", "estat": "Completat"},
    {"id": 2, "descripcio": "Desenvolupament", "estat": "En progrés"}, // Aquest es substituirà
    {"id": 3, "descripcio": "Documentació", "estat": "Pendent"}
  ]
}
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
Json
IGNORE_WHEN_COPYING_END

Actualització: Substituir la tasca amb id: 2.

JSON Resultant:

{
  "_id": ObjectId("..."),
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
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
Json
IGNORE_WHEN_COPYING_END

Semàntica MongoDB:

S'usa $set amb arrayFilters. No s'utilitza upsert: true aquí. Si el document PROJ01 no existís, l'upsert el crearia buit (sense l'array tasques), i l'actualització amb arrayFilters no trobaria l'element elem.id: 2 per substituir. La lògica upsert no funciona bé amb actualitzacions posicionals que depenen d'estructura interna preexistent.

const filtre = { "id_projecte": "PROJ01", "tasques.id": 2 };
const objecteSubstitut = {
  "id": 2, "descripcio": "Desenvolupament Backend", "estat": "Completat", "assignat_a": "Joan"
};
db.collection.updateOne(
  filtre,
  { $set: { "tasques.$[elem]": objecteSubstitut } },
  { arrayFilters: [ { "elem.id": 2 } ] } // NO upsert: true
);
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
JavaScript
IGNORE_WHEN_COPYING_END
4.3.2. Fusió (Merge) d'un Objecte Específic (per ID)

Actualitzar camps específics d'un objecte dins l'array.

JSON Original:

{
  "_id": ObjectId("..."),
  "id_projecte": "PROJ01",
  "tasques": [
    {"id": 1, "descripcio": "Disseny inicial", "estat": "Completat"},
    {"id": 2, "descripcio": "Desenvolupament", "estat": "En progrés"} // Aquest es modificarà
  ]
}
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
Json
IGNORE_WHEN_COPYING_END

Actualització: Canviar estat a "Revisió" i afegir prioritat a la tasca amb id: 2.

JSON Resultant:

{
  "_id": ObjectId("..."),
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
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
Json
IGNORE_WHEN_COPYING_END

Semàntica MongoDB:

S'usa $set amb notació de punt i arrayFilters. No s'utilitza upsert: true per la mateixa raó que al cas 4.3.1: l'actualització de l'element de l'array fallaria si el document es creés des de zero mitjançant upsert.

const filtre = { "id_projecte": "PROJ01", "tasques.id": 2 };
db.collection.updateOne(
  filtre,
  { $set: { "tasques.$[elem].estat": "Revisió", "tasques.$[elem].prioritat": "Alta" } },
  { arrayFilters: [ { "elem.id": 2 } ] } // NO upsert: true
);
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
JavaScript
IGNORE_WHEN_COPYING_END
5. Eliminació d'un Atribut

Eliminar un parell clau-valor complet.

JSON Original:

{
  "_id": ObjectId("..."),
  "id": 101,
  "nom": "Article Temporal",
  "descripcio": "Això s'ha d'eliminar", // Aquest camp s'eliminarà
  "data_creacio": "2024-01-01"
}
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
Json
IGNORE_WHEN_COPYING_END

Actualització: Eliminar el camp descripcio.

JSON Resultant:

{
  "_id": ObjectId("..."),
  "id": 101,
  "nom": "Article Temporal",
  // El camp 'descripcio' ha estat eliminat
  "data_creacio": "2024-01-01"
}
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
Json
IGNORE_WHEN_COPYING_END

Semàntica MongoDB:

S'usa $unset. No s'utilitza upsert: true. L'objectiu és eliminar un camp d'un document existent. Si el document no existeix, utilitzar upsert crearia un document nou ({id: 101}) només basat en el filtre, la qual cosa probablement no és el comportament desitjat en una operació d'eliminació.

db.collection.updateOne(
  { "id": 101 },
  { $unset: { "descripcio": "" } }
  // NO upsert: true
);
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
JavaScript
IGNORE_WHEN_COPYING_END
6. Eliminació d'un Element d'un Array

Treure un element específic d'un array.

6.1 Eliminació per Valor (Array Simple)

Eliminar un valor concret d'un array simple.

JSON Original:

{
  "_id": ObjectId("..."),
  "id_config": "C001",
  "permisos": ["llegir", "escriure", "eliminar", "compartir"] // "eliminar" es treurà
}
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
Json
IGNORE_WHEN_COPYING_END

Actualització: Eliminar el permís "eliminar".

JSON Resultant:

{
  "_id": ObjectId("..."),
  "id_config": "C001",
  "permisos": ["llegir", "escriure", "compartir"] // L'element "eliminar" ha estat eliminat
}
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
Json
IGNORE_WHEN_COPYING_END

Semàntica MongoDB:

S'usa $pull. No s'utilitza upsert: true. Igual que amb $unset, l'objectiu és modificar un document existent eliminant-ne una part. L'ús d'upsert podria crear un document nou no desitjat si el document original no es troba.

db.collection.updateOne(
  { "id_config": "C001" },
  { $pull: { "permisos": "eliminar" } }
  // NO upsert: true
);
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
JavaScript
IGNORE_WHEN_COPYING_END
6.2 Eliminació d'Objecte per ID (Array d'Objectes)

Eliminar un objecte sencer de l'array basant-se en una condició.

JSON Original:

{
  "_id": ObjectId("..."),
  "id_cistella": "CART99",
  "items": [
    {"product_id": "A1", "quantitat": 2},
    {"product_id": "B2", "quantitat": 1}, // Aquest objecte s'eliminarà
    {"product_id": "C3", "quantitat": 5}
  ]
}
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
Json
IGNORE_WHEN_COPYING_END

Actualització: Eliminar l'item amb product_id: "B2".

JSON Resultant:

{
  "_id": ObjectId("..."),
  "id_cistella": "CART99",
  "items": [
    {"product_id": "A1", "quantitat": 2},
    // L'objecte amb product_id: "B2" ha estat eliminat
    {"product_id": "C3", "quantitat": 5}
  ]
}
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
Json
IGNORE_WHEN_COPYING_END

Semàntica MongoDB:

S'usa $pull amb una condició. No s'utilitza upsert: true per la mateixa raó que en els casos anteriors d'eliminació.

db.collection.updateOne(
  { "id_cistella": "CART99" },
  { $pull: { "items": { "product_id": "B2" } } }
  // NO upsert: true
);
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
JavaScript
IGNORE_WHEN_COPYING_END
