Aquí expliquem les plantilles

~~~python
def aplicar_customitzacio_fitxer():
  try:
    json_base = llegir_fitxer_json("jsonBase.json")
    customitzacio = llegir_fitxer_json("customitzacio.json")
    json_resultat = aplicar_customitzacio(json_base, customitzacio)
    with open("jsonResultat.json", "w") as file:
      json.dump(json_resultat, file, indent=2)
    print("Fitxer generat: JsonResultat", json_resultat)
  except Exception as e:
    print("Error en llegir el fitxer JSON xx:", e)

~~~