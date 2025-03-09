# Anàlisi de Fórmules i Manipulacions d'Atributs en Definició JSON de "Ferroviari Sancions"

Aquest document analitza les fórmules i manipulacions d'atributs definides en el fitxer JSON d'especificació d'atributs per a la família "Sancions", subfamília "Ferroviari". L'objectiu és comprendre la lògica de negoci i les dependències entre els atributs, així com el funcionament de càlculs i transformacions aplicades a les dades.

## 1.  Tipus de Manipulacions Detectades

En el fitxer JSON s'han identificat els següents tipus principals de manipulacions i lògica:

*   **Concatenació de camps de text (`concatenate`)**:  Combina el contingut de diversos camps de text en un sol camp, usant un separador opcional.
*   **Càlculs aritmètics (`calculation`)**:  Realitza operacions aritmètiques entre camps numèrics, definint el resultat en un altre camp.
*   **Avaluació condicional (`evaluation`)**:  Assigna un valor a un camp en funció d'una condició basada en altres camps.
*   **Priorització en llistes (`listPriority`)**: Determina el valor d'un camp a partir de la prioritat dels valors presents en una llista d'altres camps
*   **Enllaç amb dades de referència (`referenceDataBinding`, `binding`)**: Controlen valors depenent de la selecció en un altre camp de dades de referència.
*   **Visibilitat condicional (`visibility`)**: Mostra o oculta camps en funció del valor d'altres camps.
*   **Format de data (`dateFormat`)**: Formateja un camp de data segons un patró específic.
*   **Dependències de requisit (`required`)**: Fer obligatori un camp basat en els valors d'altres camps.
*   **Consolidació (`consolidable`)**: Copia valors d'un camp a un altre camp.
*   **Master-Detail Binding v2 (`masterData-v2` / `master`):**  Enllaça atributs a valors d'una taula mestra.

## 2.  Exemples i Semàntica

### 2.1. Concatenació de Camps de Text (`concatenate`)

Aquesta manipulació s'utilitza per construir un camp de text complet a partir de fragments de dades.

**Exemple:**

```json
{
    "id": 1,
    "type": "text",
    "name": "titolExpedient",
    "validations": [
        "required"
    ],
    "dependencies": {
        "concatenate": {
            "list": [
                "infractor$00001$raoSocial",
                "infractor$00001$primerCognom",
                "infractor$00001$segonCognom",
                "infractor$00001$nom"
            ],
            "separator": " "
        }
    }
}
