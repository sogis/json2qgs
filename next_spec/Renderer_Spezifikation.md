# Modularisiertes Featureinfo: Spezifikation

## Ausgangslage und Ziele

Die Konfiguration der Featureinfo-Ausgabe erfolgt heute für die standardisierten Fälle "Einzelattribut" und "Json-Tabelle" 
bezogen auf das jeweilige Quellattribut. Beim Einsatz eines Jinja-Template können keine Quellattribute auf standardisiertem
Weg konfiguriert werden. Das Template übernimmt das komplette Rendering der Featureinfo-Ausgabe.

Bei den etwas komplexeren Konfigurationsarten (Json-Tabelle und Template) ist für die Themenkonfiguratoren schwer nachvollziehbar,
ob ihre Konfiguration zur angestrebten Darstellung führt. Es gibt keine "Preview", welche eine schnelle Verifikation der Konfiguration
erlaubt.

### Ziele

Auf Next R1 wird ein Featureinfo-Designer bereitgestellt, mit dem die neu als Json konfigurierte Featureinfo-Ausgabe mit einem Klick
in einem Vorschaufenster gerendert werden kann. Das Rendering entspricht 1:1 dem Rendering im Web GIS Client.

Das Rendering wird harmonisiert: Sowohl die beiden standardisierten Fälle wie der Einsatz von Jinia-Templates beziehen sich 
auf einzelne Quellattribute und bestimmen "nur" die Ausgabe "ihres" Teilenblocks der Featureinfo-Ausgabe. Die ganze Featureinfo-Ausgabe
wird modular aus den einzelnen Zeilenblöcken zusammengesetzt.

## Zeilenblöcke

### Visuelle Uebersicht

```text
+----------------------+--------------------------------+
| Alias                | Value                          |
+----------------------+--------------------------------+
| _________________ DIVIDER ___________________________ |
+----------------------+--------------------------------+
| Listalias            | Alias       | Value            |
|                      | Alias       | Value            |
|                      | Alias       | Value            |
+----------------------+--------------------------------+
```

Zeilenblocktypen (von oben nach unten, durch "DIVIDER" getrennt):
* Einzelzeile (Row)
* Zeilenblock (Block)

### Unterausprägungen des Zeilenblocks

Die Zeilenblöcke können bezüglich der Aliase in drei Ausprägungen konfiguriert werden:
* Listalias und Alias
* Nur Alias
* Nur Listalias

```text
+----------------------+--------------------------------+
| Listalias            | Alias       | Value            |
|                      | Alias       | Value            |
|                      | Alias       | Value            |
+----------------------+--------------------------------+
| _________________ DIVIDER ___________________________ |
+----------------------+--------------------------------+
| Alias                | Value                          |
+----------------------+--------------------------------+
| Alias                | Value                          |
+----------------------+--------------------------------+
| Alias                | Value                          |
+----------------------+--------------------------------+
| _________________ DIVIDER ___________________________ |
+----------------------+--------------------------------+
| Listalias            | Value                          |
|                      | Value                          |
|                      | Value                          |
+----------------------+--------------------------------+
```

## Renderer 

Die Renderer sind die Bindeglieder zwischen den Quellattributen und den generierten Zeilenblöcken.

Einzelzeilen werden generiert mittels Simple- und ComplexRowRenderer, Zeilenblöcke mittels Simple- und ComplexBlockRenderer.

### SimpleRowRenderer

Stellt Informationen aus einem Quellattribut eines Features in einer Zeile dar. Entspricht der heutigen 
Attributausgabekonfiguration in SIMI mit Alias und optionaler Formatierung.

#### Config

```json
"attributes": [
  {
    "name": "<Name>",
    "alias": "<Alias>",
    "_format": "Formatierungsanweisung"
  }
]
```

#### Ausgabe

```text
+----------------------+--------------------------------+
| Alias                | Value                          |
+----------------------+--------------------------------+
```

### ComplexRowRenderer

Stellt Informationen aus 1-n skalaren oder verschachtelten Attributen des Features dar.

#### Datenbeispiel

|ort_plz|strasse_hnr|
|---|---|
|Solothurn 4500|{<br>"strasse":"Rötihof",<br>"hnr":"15a"<br>}|


```json
{
  "ortPlz": "Solothurn 4500",
  "strasseHausnummer": {
    "strasse": "Rötihof",
    "hnr": "15a"
  }
}
```

#### Config:

```json
"attributes": [
  {
    "alias_tpl": "{{'Adresse'}}",
    "value_tpl": "{{ hier weiterfahren }}",
  }
]
```

#### Ausgabe

|Alias|Wert|
|---|---|
|Adresse|Rötihof 15a, 4500 Solothurn|



## ListRenderer

Stellt sortierte Informationen aus einem Json-Listenfeld dar. 

td: PromotedAttribute


### SimpleListRenderer

Stellt ausgewählte Attribute der Listenobjekte dar.

Entspricht:
* JSON Objektliste-Attribut

#### Daten:

```json
{
  "Dokumente": [
    {"titel":"Verordnung","nr":24,"datum":"2026-05-24"},
    {"titel":"RRB","nr":5,"datum":"2022-03-12"}
  ]
}
```

#### Config:

```json
"attributes": [
  {
    "name": "<Name>",
    "_listalias": "<Alias>",
    "input_attributes": [
      {"name": "<Key1>", "_alias": "<Alias1>", "_format":"Formattierungsregel"},
      {"name": "<Key2>", "_alias": "<Alias2>", "_format":"Formattierungsregel"}
      ...
    ],
    "_order_tpl": "<Template, welches die Reihenfolge der darzustellenden Objekte festlegt>"
  }
]
```

#### Ausgabe:

|Gruppenalias|Attributalias|Wert
|---|---|---|
|Dokumente|Nr|24|
|Dokumente|Datum|24.5.2026|
|Dokumente|Nr|5|
|Dokumente|Datum|3.12.2022|

Alternative Ausgaben:
* Weglassen des Gruppenalias
* Weglassen des Attributalias

### ComplexListRenderer

Kombiniert 1-n Attribute des Listenobjekts zu einer Ausgabezeile. 
Kann eine oder mehrere Zeilen pro Objekt ausgeben. Ausgabe sortiert
gemäss Datenquelle oder gemäss Ausgabe

Entspricht:
* JSON Listen-Attribut
* 

#### Config:

```json
"attributes": [
  {
    "name": "<Name>",
    "_listalias": "<Alias>",
    "output_attributes": [
      {"_alias_tpl": "<Template, welches n Json-Quellattribute verarbeitet>", "value_tpl": "<Template, welches n Json-Quellattribute verarbeitet>"},
      ...
    ],
    "_order_tpl": "<Template, welches die Reihenfolge der darzustellenden Objekte festlegt>"
  }
]
```

#### Beispiel 1

```json
{
  "Dokumente": [
    {"titel":"Verordnung","nr":24,"datum":"2026-05-24"},
    {"titel":"RRB","nr":5,"datum":"2022-03-12"}
  ]
}
```

Beispiel mit Ausgabe einer Zeile ohne Attributalias, sortiert
gemäss Ausgabe

Ausgabe

|Gruppenalias|Wert
|---|---|
|Dokumente|RRB Nr. 5 vom 3.12.2022|
|Dokumente|Verordnung Nr. 24 vom 24.5.2026|

Alternative Ausgaben:
* Weglassen des Gruppenalias
* Anzeigen des Attributalias

#### Beispiel 2

```json
{
  "Dokumente": [
    {"titel":"Verordnung","nr":24,"datum":"2026-05-24"},
    {"titel":"RRB","nr":5,"datum":"2022-03-12"}
  ]
}
```




## ChapterRenderer

Stellt eine statische Überschrift dar

## SimpleChapterRenderer



## ComplexChapterRenderer






## Todo

# Beispiele

## Darstellung von Stoffkonzentrationen

### Daten

```json
{
  "stoffe":[
    {"alias":"CaCO3", "nr":15, "wert":3.45, "einheit":"mg/l"}
  ]
}
```

### Config:

```json
"attributes": [
  {
    "name": "<Name>",
    "output_attributes": [
      {"_alias_tpl": "alias", "value_tpl": "Konkatenierung von wert und einheit"},
    ]
  }
]
```

### Ausgabe:

|Alias|Wert|
|---|---|
|CaCO3|3.45 mg/l|


## Anpassung am Metamodell gegenüber SIMI

Die Renderer werden als Kinder jeder einzelnen Tableview erfasst.  
Vorteil: Zugehörigkeit und Reihenfolge der Renderer für eine Tableview sind intuitiv auf einen Blick erfassbar.
Nachteil: Redundanz bei gleich gerenderten Attributen in mehreren Tableviews (Beispielsweise zwischen "Standorte" und "Standorte geschützt")

## Fragen

* Systematische Darstellung der Einheit beim Wert anstelle des Alias?
* Alternative Lösungen für Stoffliste?
* Abbildung von Boden Untertypen? 
* Sortierung innerhalb der json-liste

Besprechen:
* Attribute vs. ListRendering
* Simple vs. Complexrendering
* Quellattributliste bei ComplexAttributeRenderer
* Namenskonventionen _prefix für optionale, Benennung listAlias vs. alias, _tpl für die Anwendung eines Template.

Fragen
* Fehlerhandling? Ausgabe von als Wert
* "Autoalias" ue -> ü, Grossschreiben
* (Sortierung innerhalb Liste)




