Die steigende Nachfrage nach qualitativ hochwertigen Daten, insbesondere öffentlich zugänglichen Daten (Open Data), erhöht das Bewusstsein für Datenqualität. Schlechte Datenqualität erschwert die Wiederverwendung von Daten, da diese unklar, ungenau oder unvollständig sein können. Dadurch werden sie für Benutzer schwerer verständlich, schwieriger zu verarbeiten und, als Konsequenz daraus, weniger oder falsch verwendet, was letztlich die Glaubwürdigkeit des Datenanbieters beeinträchtigen kann. Um Daten leicht wiederverwendbar zu machen, ist es wichtig, dass Datenanbieter sicherstellen, dass diese leicht zu finden, zu analysieren und zu visualisieren sind. Die Datenqualität umfasst verschiedene Aspekte wie Konsistenz, Konformität und Vollständigkeit sowie die Dokumentation der Daten. Die **FAIR**-Grundsätze bieten einen Rahmen für die Verwaltung von Daten, der vier Dimensionen umfasst:

- **F**indability (Auffindbarkeit)
- **A**ccessibility (Zugänglichkeit)
- **I**nteroperability (Interoperabilität)
- **R**eusability (Wiederverwendbarkeit)

Durch die Gewährleistung von Daten höchster Qualität sowie von Datenkonsistenz, Konformität und Vollständigkeit helfen die Datenanbieter den Nutzern, Daten leicht zu entdecken, wiederzuverwenden, zu analysieren, zu visualisieren und Daten für Analysen und Business Intelligence zu visualisieren und zu verarbeiten.

<details>
<summary>

## Auffindbarkeit

</summary>

Metadaten sind deskriptive Daten. Sie beschreiben die eigentlichen Daten. Auf diese Weise helfen sie interessierten Usern festzustellen, ob die vorliegenden Daten den von ihnen gesuchten Inhalten entsprechen oder nicht. Vollständige Metadaten verschaffen dem User einen Überblick über den Inhalt der Daten, ohne dass dieser die Dateien tatsächlich herunterladen und durchsuchen muss. Dies macht hochwertige Metadaten zu _der_ essentiellen Komponente bei der Auffindbarkeit von Daten.

Beim Erstellen von Metadaten sollte darauf geachtet werden, möglichst präzise Angaben zu machen, um einen möglichst grossen Nutzen zu erzeugen. Es sollte möglichst viel (Kontext-) Information vermittelt werden.

**Gutes Beispiel**

![image](https://github.com/statistikZG/opendatazug/assets/58164485/203e2012-62a2-48b1-9779-a1d3eb97bb5c)

**Schlechtes Beispiel**

![image](https://github.com/statistikZG/opendatazug/assets/58164485/17a5fa86-88e8-403c-9d5a-c562f155f27b)

</details>

<details>
<summary>

## Zugänglichkeit

</summary>
 Eine des Grundprinzipien von Open Data ist Zugänglichkeit, also die ständige Verfügbarkeit der Daten und einfacher Zugriff auf ebendiese. Um eine umfangreiche Nutzung zu ermöglichen, sollte auf sämtliche Restriktionen verzichtet werden. Dies gelingt, indem Daten ohne Login/Registrierung von einer frei zugänglichen Website ("OGD-Katalog") heruntergeladen werden können.Um eine hohe Zugänglichkeit zu gewährleisten, sollte es dem User ermöglicht werden, mit möglichst wenigen Schritten zum gesuchten Datendownload zu gelangen. Dies bedingt, dass Dateien direkt aus dem OGD-Katalog heruntergeladen werden können und nicht bspw. auf eine weitere Seite verwiesen wird, auf der die Downloads getätigt werden können (kurzer Weg von der Suche bis zum Download).Pro Metadatensatz können mehrere Dateien zum Download angeboten werden, jedoch sollten sich diese strukturell nicht unterscheiden. Andernfalls wird empfohlen, einen neuen, passenden Metadatensatz zu erstellen.
</details>

<details>
<summary>

## Interoperabilität

</summary>

**Formatierung von Datum und Zeit**

Daten und Metadaten enthalten oftmals Angaben zu Datum und Zeit. Es gibt x-verschiedene Arten, ein Datum oder eine Uhrzeit zu schreiben. Um Missverständnissen vorzubeugen und möglichst hohe Interoperabilität zu gewährleisten, ist es daher wichtig, gängigen Standards zu folgen. Für Datum und Zeit verwenden wir darum wenn immer möglich [ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html) (YYYY-MM-DD hh:mm:ss).

Die nachfolgende Beispiele zeigen Ausschnitte aus Tabellen im csv-Format.

![image](https://github.com/statistikZG/opendatazug/assets/58164485/725910b4-6886-4ab8-819f-fd5b039c8f7b)

**Formatierung von Dezimalzahlen und grossen Zahlen**

Dezimalzahlen sollten streng mathematisch mit einem Punkt anstatt eines Kommas geschrieben werden. Auf Tausendertrennzeichen sollte, wiederum streng mathematisch, verzichtet werden. Zwar können derartige Trennzeichen die Lesbarkeit bei der visuellen Betrachtung verbessern, sind aber bei der maschinellen Datenanalyse hinderlich. Zudem kann die Verwendung von Kommas die Integrität von csv-Dateien unterwandern, da sie mit den als Separatoren verwendeten Kommas in Konflikt geraten können.

![image](https://github.com/statistikZG/opendatazug/assets/58164485/c028d36c-c792-4180-b5bd-9df04ad52a56)

**Standardisierte Buchstaben-Kodierung**

Um eine bestmögliche Kompatibilität mit verwendeten Programmen zu gewährleisten, sollten Buchstaben stets standardisiert kodiert werden. Um diesem Anspruch gerecht zu werden, sollten Sie Buchstaben als [UTF-8](https://www.w3schools.com/charsets/ref_html_utf8.asp) kodieren. URF-8 beschreibt Unicode, einen gängigen Standard zur Wiedergabe von Buchstaben und Symbolen. Um die Gefahr von Konflikten weiter zu reduzieren, wird empfohlen auf Umlaute zu verzichten und diese stattdessen auszuschreiben.

![image](https://github.com/statistikZG/opendatazug/assets/58164485/173bc0cc-3caf-419f-b6ff-41ed75e196fc)

</details>

<details>
<summary>

## Wiederverwendbarkeit

</summary>
Voraussetzung für eine hohe Wiederverwendbarkeit ist nebst der zuvor aufgeführten Punkte die Verfügbarkeit einer ausreichenden Menge an Daten. Dazu zählen nicht nur gut beschriebene Metadaten um möglichst viel Kontext zu geben, sondern auch konkrete Daten mit möglichst hoher Auflösung/Granularität. Beispielsweise ist eine csv-Datei mit zwei, drei Zeilen weit weniger interessant zur Analyse, als eine hochaufgelöste Datei mit 100000 Zeilen. Dies soll jedoch kein Plädoyer für ausufernde Datensätze sein. Die publizierende Stelle sollte sich stets auch überlegen, welche Attribute wichtig sind und welche bloss die Dateien unnötig aufblähen. Es hilft auch, Datensätze wo sinnvoll in mehrere Dateien aufzuteilen. Es bietet sich z.B. an, Daten, die sich über mehrere Jahre erstrecken, in einzelne Jahresstände zu unterteilen.

**Schlechtes Beispiel**

![image](https://github.com/statistikZG/opendatazug/assets/58164485/173d7fc3-6cbb-4488-8390-d11870b15199)

**Gutes Beispiel**

![image](https://github.com/statistikZG/opendatazug/assets/58164485/46acc13b-ed0d-4812-aae6-9d1bae9d8677)

Durch diese Aufteilung bleibt jede Datei in sich beständig, auch wenn neue Jahresstände dazukommen. Dies erleichtert die Verarbeitung der zur Verfügung stehenden Daten.
</details>

### Diese Qualitätsstandards fliessen in die folgenden Vorgaben mit ein.

## Sachdaten

Sachdaten sollten für OGD nach dem Prinzip "[tidy data](https://cran.r-project.org/web/packages/tidyr/vignettes/tidy-data.html#:\~:text=Tidy%20data%20is%20a%20standard,each%20column%20is%20a%20variable.)" aufbereitet werden. Tidy data stellt sicher, dass die publizierten Dateien maschinenlesbar sind und dass einfach auf sie zugegriffen und mit ihnen gearbeitet werden kann.

<details>
<summary>

### Pro Variable eine Spalte

</summary>
Keine Spalten-Hierarchien, also keine miteinander zusammengeführten Zellen (z.B. um Ober- und Unterkategorien zu repräsentieren), sondern Oberkategorien in einer ersten Spalte, Unterkategorien in einer zweiten Spalte.


Spaltenüberschriften (Variabeln):

- beginnen nicht mit einer Zahl,
- haben keine Leerzeichen, sondern sind entweder zusammengeschrieben (Gross- und Kleinbuchstaben sind möglich) oder besser mittels 'Underscore' verbunden (z.B. gesuche_total),
- haben keine Umlaute, sondern sind ausgeschrieben als ae, oe, ue und
- haben keine Sonderzeichen, sondern sind ausgeschrieben (z.B. prozent statt %).


```
jahr,organisationseinheit,gesuche_haengig_jan,gesuche_total,zugang_uneingeschraenkt_gewaehrt
2013,Direktion des Innern,1,52,45
2014,Direktion des Innern,11,31,19
...
```

Wir verzichten auf überflüssige Variablen (z.B. mit demselben Wert über die gesamte Reihe). Die Anzahl Variablen ist nicht beschränkt.

Dabei spielt es keine Rolle, wenn man in der Fensteransicht nicht mehr alle Variablen auf einmal sieht.

</details>

<details>
<summary>

### Pro Beobachtung eine Zeile

</summary>

- Keine Leerzeilen.
- Keine Fussnoten und ähnliche Verweise. Hinweise vermitteln wir:
  - entweder in einer eigenen Spalte oder
  - (wenn kurz) in der Metadaten-Beschreibung der entsprechenden Daten-Ressource oder
  - (wenn ausführlicher) als HTML-Page, TXT- oder PDF-Datei, die wir in den Metadaten unter "Weitere Informationen" referenzieren.

</details>


<details>
<summary>

### Pro Wert eine Zelle

</summary>
Alle Zellen einer Spalte haben dasselbe Daten-Format. Die häufigsten sind:

1. Text
2. Zahl
3. Datum
4. Uhrzeit
5. URL. Einheitsangaben dürfen nicht zusammen mit Werten in derselben Zelle stehen. Stattdessen ist die Masseinheit Teil des Spaltentitels (Zeile 1)

</details>


<details>
<summary>

### 1. Text

</summary>
 Werte mit Daten-Format Text, die Kommas enthalten, klammern wir zwingend mittels Anführungs- und Schlusszeichen ein (z.B. "Französisch, Deutsch"). Dies ist wichtig, damit diese Textinhalte (in der Fachsprache bezeichnet als String bzw. Zeichenkette) trotz Leerzeichen oder Kommas als zusammengehörend interpretiert werden.
</details>

<details>
<summary>

### 2. Zahl

</summary>

 Werte mit Daten-Format Zahl formatieren wir einheitlich ohne Hochkommas, Leerzeichen oder andere 1000er-Trennzeichen.

- Als Dezimaltrennzeichen verwenden wir einen Punkt.
- Ob man rundet oder nicht, kommt auf den Datensatz und seine Nutzung an. Falls gerundet wird, muss dies aber in den Metadaten deklariert werden.

</details>

<details>
<summary>

### 3. Datum

</summary>
 Werte mit Daten-Format Datum geben wir nicht als Zeichenketten (z.B. 24. Dez. 2021) an, sondern verwenden den internationalen Standard ISO 8601: YYYY-MM-DD (z.B. 2021-12-24).
</details>

<details>
<summary>

### 4. Uhrzeit

</summary>
 Werte mit Daten-Format Uhrzeit geben wir dem internationalen Standard ISO 8601 gemäss an als hh:mm:ss.Wir verwenden die Zeitzone UTC+1: YYYY-MM-DDThh:mm:ssTZD (z.B. 2021-12-24T19:20:30+01:00).
</details>

<details>
<summary>

### 5. URL

</summary>
 Werte mit Daten-Format URL schreiben wir standardmässig aufrufbar aus im Format https://....
</details>

## Geodaten

Geodaten werden wenn immer möglich in den folgenden Datenformaten publiziert

| Dateiformat | EPSG |
|-------------|------|
| gpkg | CH1903+ / LV95 (EPSG:2056) |
| geojson | WGS84 (EPSG:4326) |
| WMS / WFS / WMTS | CH1903+ / LV95 (EPSG:2056) |

Im Übrigen folgen Geodaten den etablierten Geodatenstandards.

# Dateibenennung

Für die Benennung der als OGD bereitgestellten Dateien empfehlen wir folgende Aspekte zu beachten:

1. Der Dateiname sollte möglichst sprechend, der ungefähre Inhalt also ohne Weiteres erkennbar sein
2. Der Dateiname sollte keine Leerzeichen enthalten. An deren Stelle verwenden wir Underscores
3. Umlaute werden ausgeschrieben
4. Bei Zeitständen wird die Zeitangabe nachgestellt mitgegeben

### Gute Beispiele

* Bevoelkerung_pro_Gemeinde_2023.csv
* Besucherfrequenz_Hallenbaeder_2021.csv
* Arbeitslosenquote_1993-2023.csv
* Geomorphologie_Phaenomene.gpkg

## Spezialfälle

Gehören mehrere, inhaltlich unterschiedliche Dateien zu einem Metadatensatz, sollte anhand des Dateinamens der Unterschied hervorgehoben werden.

#### Beispiel 1

* Verkehrszaehlstellen_Messdaten.csv
* Verkehrszaehlstellen_Standorte.gpkg

#### Beispiel 2

* Geomorphologie_Phaenomene.gpkg
* Geomorphologie_Prozesse.gpkg


***
[:arrow_backward: zurück zum Hauptprozess](https://github.com/statistikZG/opendatazug/wiki/OGD-Datenpublikation)

[:arrow_backward: zurück zu Erfassen von Metadaten und Daten](https://github.com/statistikZG/opendatazug/wiki/Erfassen-von-Metadaten-und-Daten)
