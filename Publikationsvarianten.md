
## Speicherort der Dateien
Die schlussendlich als OGD-Datensätze auf dem OGD-Katalog publizierten Dateien können auf zwei unterschiedliche Arten bereitgestellt werden:

1. **Dateiupload in den Katalog** auf den OGD-Katalog (Datei ist auf dem Datenkatalog gespeichert)
2. **Verlinkung** mit Download-Link auf dem OGD-Katalog (Datei liegt auf anderem System)

Das Vorgehen zur Erfassung einer Datei / eines Links im OGD-Katalog ist [:arrow_forward: hier](https://github.com/statistikZG/opendatazug/wiki/Erfassen-von-Metadaten-und-Daten#distributionen-erfassen) ausführlich Schritt-für-Schritt beschrieben.

<details>
<summary>

### Dateiupload in den Katalog

</summary>
Ein Dateiupload kann sowohl manuell über die Eingabemaske "Distribution" im Datenkatalog erfolgen, als auch über die Schnittstelle (API) automatisiert werden. Gerade bei selten aktualisierten oder bloss einmalig hochgeladenen Dateien bietet sich der manuelle Upload durch seine Einfachheit an.

Werden Dateien aber regelmässig (täglich bis monatlich) aktualisiert, ist das Einrichten einer Automatisierung sinnvoll. (Hierbei sind wir gerne behilflich. Bitte wende Dich dazu an opendata@zg.ch)

Falls Du über einen Webserver verfügst, auf dem Deine Organisation Dateien aus dem Internet zugänglich machen kann,
</details>

<details>
<summary>

### Verlinkung

</summary>
Falls Du über einen Webserver verfügst, auf dem Deine Organisation Dateien aus dem Internet zugänglich machen kann, empfehlen wir die Variante "Verlinkung". Auf diese Weise entfällt die zusätzliche Komplexität der Schnittstelle und Du brauchst Dich bloss Deinerseits auf Deinem vertrauten System um die Aktualisierung zu kümmern.



**:warning: Wichtig**: der verwendete Link (URL) muss
* direkt auf die Download-Datei zeigen (nicht auf eine Website). Ein Klick auf diesen Link sollte also direkt den Download starten.
* stabil bleiben. Bedenke dies führzeitig bei der Dateibezeichnung.


</details>

# Publikationsvarianten

Über die Art und Weise, wie die Datensätze vom Datenowner auf den OGD-Katalog gelangen, entscheiden folgende Faktoren:

* Aktualisierungshäufigkeit
* OGD-Konformität der vorliegenden Datenstruktur
* Stabilität der vorliegenden Datenstruktur
* Vorhandensein von Automatisierungs-Tools

<img width="1587" height="350" alt="grafik" src="https://github.com/user-attachments/assets/579a47ca-24ad-43c1-ace9-38d963c532b1" />

Daraus ergeben sich verschiedene Publikationsvarianten:

<details>
<summary>

## 1. Manueller Upload in den OGD-Katalog

</summary>
Die zuständige Person seitens Datenowner meldet sich im OGD-Katalog unter data.zg.ch an und lädt die Datei selbständig hoch. Er/Sie passt die Metadaten an und speichert sie gemäss Vorgaben.

**Voraussetzung**: Datei liegt in OGD-konformer Struktur und in maschinenlesbarem Format vor.

<img width="468" height="166" alt="grafik" src="https://github.com/user-attachments/assets/3448b4d1-6bb9-4e2e-8a73-fddb4aa56172" />


</details>

<details>
<summary>

## 2. Automatisierter Upload durch den Datenowner

</summary>
Die zuständige Person seitens Datenowner erstellt einen Auto-Upload im OGD-Katalog. Er/Sie passt die Metadaten an und speichert sie gemäss Vorgaben.

**Voraussetzung**: Datei liegt in OGD-konformer Struktur und in maschinenlesbarem Format vor. Ein Tool zur Automatisierung ist vorhanden.

<img width="461" height="148" alt="grafik" src="https://github.com/user-attachments/assets/1c3392bb-59b5-43b0-9cbb-aeee9b1a690c" />


</details>

<details>
<summary>

## 3. Datenlieferung an Open Data Zug, Verarbeitung & Upload

</summary>
Falls beim Datenowner keine Automatisierungstools vorhanden sind, ein manueller Upload jedoch wegen einer hohen Aktualisierungshäufigkeit nicht in Frage kommt, hilft Open Data Zug:
Der Datenowner liefert die Datei in einer festgelegten Form/Struktur, Open Data Zug übernimmt die OGD-konforme Aufbereitung der Datei sowie die Aktualisierung. Dieser Prozess wird wenn immer möglich automatisiert.

**Voraussetzung**: Mindestvoraussetzung hierfür ist eine stabile Datenstruktur. Darauf basierend kann seitens Open Data Zug ein Prozess erstellt werden, der eine OGD-konform strukturierte, maschinenlesbare Datei generiert.

<img width="847" height="162" alt="grafik" src="https://github.com/user-attachments/assets/7f8c01a4-b381-40ec-a38c-e23fc82e2156" />

</details>

***
[:arrow_backward: zurück zum Hauptprozess](https://github.com/statistikZG/opendatazug/wiki/OGD-Datenpublikation)
