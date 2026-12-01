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

Das Rendering wird harmonisiert: Sowohl die beiden standardisierten Fälle wie der Einsatz von Jinja-Templates beziehen sich 
auf einzelne Quellattribute und bestimmen "nur" die Ausgabe "ihres" Zeilenblocks der Featureinfo-Ausgabe. Die ganze Featureinfo-Ausgabe
wird modular aus den einzelnen Zeilenblöcken zusammengesetzt.

## Zeilenblöcke

### Visuelle Uebersicht

```text
+----------------------+--------------------------------+
| Kapitelüberschrift                                    |
+----------------------+--------------------------------+
| Alias                | Value                          |
+----------------------+--------------------------------+
| Listalias            | Alias       | Value            |
|                      | Alias       | Value            |
|                      | Alias       | Value            |
+----------------------+--------------------------------+
```

Zeilenblocktypen (von oben nach unten):
* Kapitelzeile (Chapter)
* Einzelzeile (Row)
* Zeilenblock (Block)

### Unterausprägungen des Zeilenblocks

Die Zeilenblöcke können bezüglich der Sichtbarkeit der Aliase in 
drei Ausprägungen konfiguriert werden:
* Listalias und Alias
* Nur Alias
* Nur Listalias

```text
+----------------------+--------------------------------+
| Listalias            | Alias       | Value            |
|                      | Alias       | Value            |
|                      | Alias       | Value            |
+----------------------+--------------------------------+

+----------------------+--------------------------------+
| Alias                | Value                          |
+----------------------+--------------------------------+
| Alias                | Value                          |
+----------------------+--------------------------------+
| Alias                | Value                          |
+----------------------+--------------------------------+

+----------------------+--------------------------------+
| Listalias            | Value                          |
|                      | Value                          |
|                      | Value                          |
+----------------------+--------------------------------+
```

## Renderer 

Die Renderer sind die Bindeglieder zwischen den Quellattributen und den generierten Zeilenblöcken.

Einzelzeilen werden generiert mittels Simple- und ComplexRowRenderer, Zeilenblöcke mittels Simple- und ComplexBlockRenderer. Kapitelüberschriften mittels ChapterRenderer.

Optionale Angaben in der Konfiguration der Renderer sind gemäss Next-Konzept mit führendem Underline notiert (Beispiel _format).

### SimpleRowRenderer

Stellt Informationen aus einem Quellattribut eines Features in einer Zeile dar. Entspricht der heutigen 
Attributausgabekonfiguration in SIMI mit Alias und optionaler Formatierung.

#### Config

```json
"renderer": [
  {
    "type": "SimpleRowRenderer",
    "attribute_name": "<Name>",
    "attribute_alias": "<Alias>",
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

#### Daten

|ort_plz|strasse_hnr|
|---|---|
|Solothurn 4500|{<br>"strasse":"Rötihof",<br>"hnr":"15a"<br>}|


#### Config:

```json
"renderer": [
  {
    "type": "ComplexRowRenderer",
    "alias_template":"{{'Adresse'}}",
    "value_template":"{{ 'Template, welches aus ort_plz und strasse_hnr die Ausgabe konkateniert' }}",
    "source_attributes":["ort_plz","strasse_hnr"] 
  }
]
```

#### Ausgabe

|Alias|Wert|
|---|---|
|Adresse|Rötihof 15a, 4500 Solothurn|

## BlockRenderer

Stellt sortierte Informationen aus einem Json-Listenfeld dar. 

### SimpleBlockRenderer

Stellt ausgewählte Attribute der Listenobjekte im Json-Quellattribut dar.

#### Daten

|dokumente|
|---|
|[<br>{<br>"titel":"Verordnung",<br>"nr":24,<br>"datum":"2026-05-24"<br>},<br>{<br>"titel":"RRB",<br>"nr":5,<br>"datum":"2022-03-12"<br>}<br>]|

#### Config:

```json
"renderer": [
  {
    "type":"SimpleBlockRenderer",
    "attributename":"dokumente",
    "listalias": "Dokumente",
    "json_attributes": [
      {"name": "nr", "_alias": "Nr", "_format":"Formattierungsregel"},
      {"name": "datum", "_alias": "Datum", "_format":"Formattierungsregel"}
      ...
    ]
  }
]
```

Bemerkung: Auf die im folgenden ComplexBlockRenderer mögliche Angabe der
Sortierung der Ausgabe wird hier der Einfachheit halber verzichtet.

#### Ausgabe:

```text
+----------------------+--------------------------------+
| Dokumente            | Nr          | 24               |
|                      | Datum       | 24.5.2026        |
|                      | Nr          | 5                |
|                      | Datum       | 12.3.2022        |
+----------------------+--------------------------------+
```

Alternative Ausgabe durch Weglassen des Json-Attributalias, falls das eine ausgewählte 
Json-Attribut für das Ganze Json-Objekt steht (Beispielsweise bei sprechenden Schlüsseln).

Config: `..."jsonAttributes":[{"name": "rrb_nr"}]...`   

Ausgabe:

```text
+----------------------+--------------------------------+
| RRB's                | 24/2026                        |
|                      | 5/2022                         |
+----------------------+--------------------------------+
```


### ComplexBlockRenderer

Kombiniert 1-n Attribute des Listenobjekts zu einer Ausgabezeile. 
Kann eine oder mehrere Zeilen pro Objekt ausgeben. Ausgabe sortiert
gemäss Datenquelle oder Sortierregel.

Analog zum SimpleRowRenderer werden auch hier die Ausgabezeilen ausmultipliziert
aus:
* Den im Json-Listenattribut enthaltenen Objekten
* Den in der Konfiguration enthaltenen "rows"

Beispiel: Aus drei Objekten im Listenattribut und zwei "rows" in der Konfiguration folgen
sechs Ausgabezeilen.

#### Konfiguration

```json
"renderer": [
  {
    "type":"ComplexBlockRenderer",
    "attributename":"<Name des Json-Listenattributs, dessen Json-Objekte gerendert werden>", 
    "_listalias":"<Name des Listen-Alias>",  
    "rows": [
      {
        "_alias_template": "<Template, welches n Json-Quellattribute verarbeitet>",
        "value_template": "<Template, welches n Json-Quellattribute verarbeitet>"
      },
      ...
    ],
    "_object_order":{
      "template":"<Template, welches die Reihenfolge der darzustellenden Objekte festlegt>",
      "ascending":true
    }
  }
]
```

#### Beispiel 1 - Darstellung der Stoffe einer Messstelle

##### Daten:

|stoffe|
|---|
|[<br>{<br>"name":"Fe",<br>"nr":14,<br>"wert":"68",<br>"einheit":"mg/l"<br>},<br>{<br>"name":"CaCO3",<br>"nr":3489,<br>"wert":"21",<br>"einheit":"mg/l"<br>}<br>]|

##### Konfig:

```json
"renderer": [
  {
    "type":"ComplexBlockRenderer",
    "attributename":"stoffe", 
    "rows": [
      {
        "_alias_template": "<Template, welches 'name' und 'einheit' konkateniert>",
        "value_template": "<Template, welches das Json-Attribut 'wert' referenziert>"
      }
    ],
    "_object_order":{
      "template":"<Template, welches das Json-Attribut 'wert' referenziert>",
      "ascending":true
    }
  }
]
```
Bemerkung: In diesem Beispiel ist kein Listen-Alias konfiguriert

##### Ausgabe:

```text
+----------------------+--------------------------------+
| CaCO3 [mg/l]         | 21                             |
+----------------------+--------------------------------+
| Fe [mg/l]            | 68                             |
+----------------------+--------------------------------+
```

#### Beispiel 2 - Darstellung RRB Nummer und Titel

##### Daten:

|beschluesse|
|---|
|[<br>{<br>"titel":"Bauzonenplan Grossfeld",<br>"nr":"2022/65"<br>},<br>{<br>"titel":"Erschliessungsplan Rüti",<br>"nr":"2026/24"<br>}<br>]|

##### Konfig:

```json
"renderer": [
  {
    "type":"ComplexBlockRenderer",
    "attributename":"beschluesse", 
    "_listalias":"Beschlüsse",
    "rows": [
      {
        "value_template": "<Template, welches die Json-Attribute 'nr' und 'titel' konkateniert>"
      }
    ],
    "_object_order":{
      "template":"<Template, welches das Json-Attribut 'nr' referenziert>",
      "ascending":false
    }
  }
]
```
Bemerkung: In diesem Beispiel ist kein _alias_template konfiguriert.

##### Ausgabe:

```text
+----------------------+----------------------------------+
| Beschlüsse           | 2026/24: Erschliessungsplan Rüti |
|                      | 2022/65: Bauzonenplan Grossfeld  |
+----------------------+----------------------------------+
```

### ChapterRenderer

Stellt eine statische Überschrift dar

#### Konfig:

```json
"renderer": [
  {
    "type":"ChapterRenderer",
    "chapter":"Kontaktinformationen" 
  }
]
```
#### Ausgabe:

```text
+----------------------+----------------------------------+
| Kontaktinformationen                                    |
+----------------------+----------------------------------+
```

## Anpassung am Metamodell gegenüber SIMI

Die Renderer werden als Kinder jeder einzelnen Tableview erfasst.  
Vorteil: Zugehörigkeit und Reihenfolge der Renderer für eine Tableview sind intuitiv auf einen Blick erfassbar.
Nachteil: Redundanz bei gleich gerenderten Attributen in mehreren Tableviews (Beispielsweise zwischen "Standorte" und "Standorte geschützt")




