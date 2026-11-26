# Anwendungsfälle

## Einzeilige Ausgabe Alias / Value

Kombination von 1-n Attributwert-Teilen eines Features zu einer einzeiligen 
Ausgabe "Alias / Value":
* Einfache Konfiguration: Statischer Alias. Wert aus skalar Attribut. - A)
* Komplexe Konfiguration: Alias und Wert sind je das Resultat eines Jinja-Templates, 
welches aus 1-n Attributwert-Teilen und Konstanten den anzuzeigenden Wert und Alias definiert ?)

## Mehrzeilige Ausgabe: Eine Ausgabezeile pro Json-Objekt

Kombination von 1-n Attributwert-Teilen eines Json-Listenattributs zu einer mehrzeiligen
Ausgabe. Eine Zeile pro Json-Objekttemplate.



## Mehrzeilige Ausgabe: Mehrere Ausgabezeilen pro Json-Objekt

Kombination von 1-n Attributwert-Teilen eines Json-Listenattributs zu einer mehrzeiligen
Ausgabe. Mehrere Zeilen pro Json-Objekttemplate.

Beispiel: Eine Zeile pro Json-Attribut

* Ein Zeile pro Json-Objekt
* Mehrere Zeilen pro Json-Objekt


Ausgabetypen:
* Gruppenalias / Jsonalias / Wert
* Gruppenalias / Wert
* Jsonalias / Wert


*Config*:

```json
"attributes": [
  {
    "name": "<Name>",
    "alias": "<Alias>",
    "child_rows": [
      {"name": "<Key1>", "alias": "<Alias1>"}, --generiert 
      {"name": "<Key2>", "alias": "<Alias2>"}
      ...

    ]
  }
]
```