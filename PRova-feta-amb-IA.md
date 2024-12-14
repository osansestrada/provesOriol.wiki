# Documentació: Tasca de Pagament No Domiciliat dels Danys

## Introducció
Aquest document descriu els detalls de la tasca de pagament no domiciliat dels danys. Aquesta tasca té com a objectiu generar un requeriment de pagament per a una persona, utilitzant la configuració proporcionada al JSON.

## Detalls Principals de la Tasca

### Identificació i Descripció
```json
{
  "id": 37,
  "name": "pagamentDanys",
  "title": "Pagament no domiciliat dels danys",
  "description": "Pagament no domiciliat dels danys",
  "type": "Activity",
  "activityType": "pagament",
  "grade": "required"
}
```
- **ID de la tasca:** Identificador únic de la tasca. En aquest cas, el valor és `37`.
- **Nom:** Identifica la tasca amb un codi breu (`pagamentDanys`).
- **Títol:** Descripció breu que apareix a la interfície (`Pagament no domiciliat dels danys`).
- **Descripció:** Explica l'objectiu de la tasca.
- **Tipus:** Categoria de la tasca (`Activity`).
- **Tipus d'activitat:** Defineix que és una activitat de pagament (`pagament`).
- **Grau:** Determina si la tasca és obligatòria (`required`).

### Jerarquia i Navegació
```json
{
  "next": 33,
  "parentId": [20],
  "orderMenu": 9004
}
```
- **Pròxima activitat:** Referència a la següent tasca en el procés (`33`).
- **Parent ID:** Identificador del procés pare (`20`).
- **Ordre del menú:** Determina la prioritat o posició al menú (`9004`).

## Configuració Específica
```json
{
  "origin": ["DANY"],
  "retriesNumber": 3,
  "phase": "A",
  "subPhase": "AA",
  "paymentType": "C",
  "term": 90,
  "notification": "pagament",
  "entity": "pagament$danys",
  "amountRequired": "importTotalRequeritDanys",
  "waitingDays": 2,
  "sendRequeriment": true,
  "relateNotification": true,
  "relateNotificationLocked": false,
  "notificationSearchPath": "pagament"
}
```
- **Origen:** Identifica l'origen del pagament (`DANY`).
- **Número de reintents:** Màxim de reintents en cas d'error (`3`).
- **Fase/Subfase:** Classificació del procés (`A/AA`).
- **Tipus de pagament:** `C` indica que és un pagament no domiciliat.
- **Termini:** Dies per completar el pagament (`90`).
- **Entitat associada:** Identificador de l'entitat (`pagament$danys`).
- **Import requerit:** Camp per l'import total (`importTotalRequeritDanys`).
- **Dies d'espera:** Temps abans de l'activació del següent pas (`2`).
- **Enviar requeriment:** Especifica si s'envia automàticament (`true`).
- **Relació amb notificació:** Vincula notificacions amb el pagament (`true`).
- **Camí de recerca:** Defineix on buscar notificacions (`pagament`).

## Missatges i Avisos
```json
{
  "avisos": [
    {
      "tipus": "Conciliació",
      "descripcio": "La conciliació del pagament ens indica que el seu estat és %s",
      "esdeveniment": "Recepció d'un estat final des de GIDECAT",
      "destinatari": null
    }
  ]
}
```
- **Tipus:** Categoria de l'avís (`Conciliació`).
- **Descripció:** Missatge dinàmic sobre l'estat del pagament.
- **Esdeveniment activador:** Acció que genera l'avís (estat rebut de GIDECAT).
- **Destinatari:** No especificat (`null`).

## Permisos i Rols
```json
{
  "security": {
    "activitySecurity": {
      "permisPerRol": {
        "instructorSSTT": ["edicio", "tramitacio", "consulta"],
        "interiorOficina": ["auditoria", "consulta"],
        "supervisor": ["auditoria", "consulta"]
      }
    }
  }
}
```
- **Permisos per Rol:** Defineix què pot fer cada rol.
  - Exemple: `instructorSSTT` té permisos d'edició, tramitació i consulta.
- **Rols clau:** `interiorOficina`, `supervisor`.

## Consideracions Finals
Aquest requeriment de pagament està dissenyat per simplificar la gestió i conciliació dels danys dins el context dels expedients sancionadors. Inclou notificacions automàtiques, permisos definits per rol, i un procés totalment integrat amb la plataforma GIDECAT.


