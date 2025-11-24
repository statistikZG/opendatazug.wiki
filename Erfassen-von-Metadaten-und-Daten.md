Im OGD-Katalog werden Datensätze erfasst, beschrieben und publiziert. Der Katalog soll die Daten sichtbar und auffindbar machen. Im Datenkatalog werden **Datensätze** und **Distributionen** unterschieden. Ein Datensatz ist eine zusammengehörende Sammlung von Daten - z.B. Daten einer Erhebung aus verschiedenen Jahren und beinhaltet:

* **Metadaten**, welche den Datensatz beschreiben.
* **Distributionen**, welche die eigentlichen Dateien enthalten. Beispiele für eine Distribution: Ein File, welches im OGD-Katalog gespeichert ist; ein Link zu einem File irgendwo im Web. Distributionen können verschiedene Formate ausweisen, bspw. csv, json, etc.

Diese Dokumentation soll Dich dabei anleiten, Metadaten und Distributionen im Zuger OGD-Katalog zu erfassen und zu publizieren. Sie stützt sich auf die <a href="https://docs.entryscape.com/en/catalog/" target="_blank">offizielle Entryscape-Doku</a> der Firma Metasolutions. Die entsprechenden Kapitel sind jeweils verlinkt.


<details closed>
<summary>

## Im OGD-Katalog anmelden

</summary>

Gehe auf data.zg.ch und melde Dich mit den Dir zur Verfügung gestellten Login-Credentials ein.
![image](https://github.com/statistikZG/opendatazug/assets/58164485/81c45f9a-d496-4704-9ffc-be468bff580b)

Du gelangst auf die Startseite mit der Auswahl

- Kataloge
- Suche
- Dokumentation
![image](https://github.com/statistikZG/opendatazug/assets/58164485/cfdc37a6-f4ec-478b-a303-3edfadb61e00)

Unter "Kataloge" findest Du sämtliche Kataloge, auf die Du berechtigt bist (in diesem Beispiel "Sandbox Katalog"). ![image](https://github.com/statistikZG/opendatazug/assets/58164485/d06b3abe-c1d7-47f7-8041-d9c9a30ba709)

Auf folgende Rubriken werden in der Folge näher eingegangen:

- Vorschläge
- Datensätze
- Dokumente
- Statistik

## Vorschläge

Hier können Vorschläge für konkrete Datensätze erfasst werden, die zu einem späteren Zeitpunkt als OGD publiziert werden sollen. ![image](https://github.com/statistikZG/opendatazug/assets/58164485/55fcc820-a35a-419e-b643-b361cb8d7c0d) Die Checkliste enthält die zentralen Punkte, die im Vorfeld einer Publikation abzuklären sind (jene mit rotem Ausrufezeichen sind zwingend). Sobald alle Pflichtfelder abgearbeitet wurden, ändert der Balken seine Farbe auf grün, nun kann der Datensatz erfasst werden.

</details>

<details closed>
<summary>

## Metadaten erfassen ("Datensätze")

</summary>

![image](https://github.com/statistikZG/opendatazug/assets/58164485/6e3f4deb-6ddc-4593-9b89-5fd9fd98e1f0)[Entryscape-Doku](https://docs.entryscape.com/en/catalog/datasets/#datasets-and-distributions)

Klicke unter "Vorschläge" auf den gewünschten Datensatz. Nun öffnest Du mit Klick auf "Datensatz erstellen" eine neue Erfassungsmaske.

![image](https://github.com/statistikZG/opendatazug/assets/58164485/b237cb40-6c96-4039-8b13-075cbb1ebbc1)

Wenn Du Dir über die nötigen Abklärungen im Klaren bist und sie mit gutem Gewissen beantworten kannst, also die Checkliste nicht benötigst, kannst Du die Erfassungsmaske auch direkt unter "Datensätze" öffnen.

**Wir empfehlen den Weg über "Vorschläge" und die enthaltene Checkliste. Dies hilft sicherzustellen, dass sämtliche Aspekte abgeklärt wurden.**

![image](https://github.com/statistikZG/opendatazug/assets/58164485/026a5cf6-5268-42b9-9875-3208d81f8535)

Fülle nun die Eingabemaske "Empfohlen" Schritt für Schritt aus. Die mit einem \* gekennzeichneten Felder enthalten Pflichtangaben.
![image](https://github.com/statistikZG/opendatazug/assets/58164485/a633a0cb-4ef4-447d-97d0-4698efd78eaf)


### :warning: Identifikator
Das Metadatenfeld "Identifikator" dient als stabile Referenz für einen Metadatensatz. Mit einem Identifikator kann ein Metadatensatz jederzeit eindeutig referenziert werden.

Der Identifikator hat das Format **_[Source-Dataset-ID]@[Source-Organisation-ID]_**

Während die Datensatz-ID automatisch generiert wird, ist die Organisations-ID davon abhängig, in welcher Organisation Du tätig bist und muss von Dir ausgewählt werden:
* **Kanton Zug**: @kanton-zug
* **Stadt Zug**: @stadt-zug


![image](https://github.com/statistikZG/opendatazug/assets/58164485/7711b3b2-06d6-40de-8f59-cabbc9a7221f)


[:arrow_forward: Erläuterungen Metadaten-Felder](https://github.com/statistikZG/opendatazug/wiki/Metadaten:-Felder-und-ihre-Bedeutung)

</details>



<details closed>
<summary>

## Distributionen erfassen

</summary>

![image](https://github.com/statistikZG/opendatazug/assets/58164485/375926ec-6070-40b1-b6cf-730ec45cf5ae)[Entryscape-Doku](https://docs.entryscape.com/en/catalog/datasets/#distributions)

Zum bereits erfassten Metadatensatz können unter "Distributionen" eine oder mehrere Dateien hinzugefügt werden. ![image](https://github.com/statistikZG/opendatazug/assets/58164485/953bf50c-7e66-4d99-a45c-22bb3b229276)

In der nun geöffneten Eingabemaske wählst Du wiederum die "Empfohlen"-Angabe. Nun kann unter "Datei" eine Datei hochgeladen oder unter "Webadresse" eine URL zu einer Datei angegeben werden. Anschliessend füllst Du die Eingabemaske Schritt für Schritt aus und speicherst die Eingaben.
Gib der Distribution einen passenden Namen. In den meisten Fällen kann derselbe Name verwendet werden, der bereits für den Metadatensatz verwendet wurde. (Für die Bezeichnung der eigentlichen Datei: siehe auch [:arrow_forward: Erläuterungen zur Dateibenennung](https://github.com/statistikZG/opendatazug/wiki/Anforderungen-an-Daten-und-Datenstruktur#dateibenennung)

![image](https://github.com/statistikZG/opendatazug/assets/58164485/d76cd646-99a6-4c72-92c1-174360844224)

Die Datei wird nun als Distribution dem Datensatz hinzugefügt.

![image](https://github.com/statistikZG/opendatazug/assets/58164485/7bef6ec2-9c7c-436b-8714-949d17c21958)

</details>

<details closed>
<summary>

## Visualisierungen erstellen

</summary>

![image](https://github.com/statistikZG/opendatazug/assets/58164485/10bd4317-115c-4c01-a7e6-2c630c069099)[Entryscape-Doku](https://docs.entryscape.com/en/catalog/datasets/#visualizations)

Sowohl für Geodaten wie auch für Sachdaten können Visualisierungen im Sinne einer Vorschau erstellt werden. Vorschauen erleichtern das Verstehen des Dateiinhalts, da die User bereits ohne vorgängigen Dateidownload einen visuellen Vorgeschmack über den Inhalt erhalten.

### Fall GEODATEN

Um eine Geodaten-Visualisierung zu erstellen, muss vorgängig ein Geodienst (WMS) erfasst werden.

![image](https://github.com/statistikZG/opendatazug/assets/58164485/f41b073c-3002-4013-ac49-7dfa0bf63be3)

Anschliessend kann über "Visualisierung" eine Vorschau erstellt werden. Als Titel verwenden wir "Kartenvorschau: \[Thema\]"

![image](https://github.com/statistikZG/opendatazug/assets/58164485/da8636be-07f8-4db5-8cd2-c50d6053794e)

### Fall SACHDATEN

![image](https://github.com/statistikZG/opendatazug/assets/58164485/28b2f46e-2d5c-436c-ab96-1fe504d3e885)

Im Falle von Sachdaten stehen mehrere Möglichkeiten der Vorschau zur Auswahl:

![image](https://github.com/statistikZG/opendatazug/assets/58164485/796435b6-ecee-43c7-b8e3-4d2bef98163d)
#### Diagramme (Balken / Linien)

Für Diagramme wird angegeben, welche Spalten der Datentabelle (Distribution) als x-Achse und y-Achse agieren sollen. Als Titel verwenden wir "Diagramm: \[Thema\]"

![image](https://github.com/statistikZG/opendatazug/assets/58164485/9c81b4a7-b609-4ece-a390-3802fda21dd5)

#### Tabelle

Im Falle der Tabelle wird die Datentabelle direkt als tabellarische Datenvorschau verwendet. Als Titel verwenden wir "Tabelle: \[Thema\]"

**Wir empfehlen für Sachdaten mindestens die Tabellenvorschau zu erstellen, wo sinnvoll ergänzt durch ein aussagekräftiges Diagramm.**

</details>

<details closed>
<summary>

## Datensatz publizieren

</summary>

![image](https://github.com/statistikZG/opendatazug/assets/58164485/85101649-748f-4dfc-a60d-1e074a581f5a)[Entryscape-Doku](https://docs.entryscape.com/en/catalog/datasets/#publish)

Über "Voransicht" kann jederzeit geprüft werden, wie ein Datensatz im OGD-Katalog später angezeigt werden wird. Wir empfehlen, dies vor der abschliessenden Publikation durchzugehen.

![image](https://github.com/statistikZG/opendatazug/assets/58164485/f441d95e-d403-4dca-a6e9-c9c6f83c8711)

Sobald Du mit den Metadatensatz samt seinen Distributionen zufrieden bist und den Stand für publikationswürdig erachtest, informierst Du Open Data Zug. Wir können anschliessend den Status auf "publiziert" ändern. Ab diesem Zeitpunkt ist der Datensatz für alle im Internet auf dem kantonalen OGD-Katalog sichtbar.

</details>

<details closed>
<summary>


## Dokumente

</summary>

![image](https://github.com/statistikZG/opendatazug/assets/58164485/4639894f-5791-4105-9c6c-04aaf96fd3f2)[Entryscape-Doku](https://docs.entryscape.com/en/catalog/documents/)

In der Rubrik "Dokumente" können Dateien auf dem OGD-Katalog gespeichert werden, die nicht explizit die Anforderungen per Definition von "Daten" erfüllen. Hierzu zählen beispielsweise Lizenztexte, Spezifikationen, Anleitungstexte/Dokumentationen, sowie ergänzende Unterlagen zu einem bestimmten Thema.

![image](https://github.com/statistikZG/opendatazug/assets/58164485/45f0e552-cf35-4a0f-b549-2e683b8dc168)

Als "Dokument" erfasste Dateien können bei jedem beliebigen Metadatensatz referenziert werden.

![image](https://github.com/statistikZG/opendatazug/assets/58164485/5e7aa764-5af7-44a5-a19c-62864be71691)


## Statistik

</summary>

![image](https://github.com/statistikZG/opendatazug/assets/58164485/4639894f-5791-4105-9c6c-04aaf96fd3f2)[Entryscape-Doku](https://docs.entryscape.com/en/catalog/statistics/#statistics)

Unter "Statistik" können Zugriffe auf den jeweiligen Datenkatalog und einzelne enthaltene Datensätze eingesehen werden. Nebst einer zeitlichen Filterung kann auch die Art des Zugriffsziels spezifiziert werden:

* Dateien
* Dokumente
* API-Aufrufe

![image](https://github.com/statistikZG/opendatazug/assets/58164485/5543283b-757c-4fd3-965f-2abd8e511408)

</details>

***
[:arrow_backward: zurück zum Hauptprozess](https://github.com/statistikZG/opendatazug/wiki/OGD-Datenpublikation)
