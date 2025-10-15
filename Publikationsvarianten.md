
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

Werden Dateien aber regelmässig (täglich bis monatlich) aktualisiert, ist das Einrichten einer Automatisierung sinnvoll.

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
* [OGD-Konformität](https://github.com/statistikZG/opendatazug/wiki/Anforderungen-an-Daten-und-Datenstruktur) der vorliegenden Datenstruktur
* Stabilität der vorliegenden Datenstruktur
* Vorhandensein von Automatisierungs-Tools

<img width="1757" height="350" alt="grafik" src="https://github.com/user-attachments/assets/d9edf482-4e46-4d0a-b752-5845d8e774e8" />

Daraus ergeben sich verschiedene Publikationsvarianten:

<details>
<summary>

## 1. Manueller Upload in den OGD-Katalog

</summary>
Du (oder eine andere Person Deiner Organisationseinheit) meldet sich im OGD-Katalog unter data.zg.ch an und lädt die Datei selbständig hoch. Du passt die Metadaten an und speicherst sie gemäss Vorgaben.

**Voraussetzung**: Datei liegt in OGD-konformer Struktur und in maschinenlesbarem Format vor.

<img width="456" height="154" alt="grafik" src="https://github.com/user-attachments/assets/995fc1fe-f457-4d84-b800-edb7a802a06c" />


</details>

<details>
<summary>

## 2. Automatisierter Upload durch den Datenowner

</summary>
Du (oder eine andere Person Deiner Organisationseinheit) erstellst einen Auto-Upload im OGD-Katalog. Du passt die Metadaten an und speicherst sie gemäss Vorgaben.

**Voraussetzung**: Datei liegt in OGD-konformer Struktur und in maschinenlesbarem Format vor. Ein Tool zur Automatisierung ist vorhanden.

<img width="457" height="155" alt="grafik" src="https://github.com/user-attachments/assets/f2b5d5c6-85f5-4f9f-9c65-7d62625c1ba4" />


</details>

<details>
<summary>

## 3. Datenlieferung an Open Data Zug, Verarbeitung & Upload

</summary>
Falls in Deiner Organisationseinheit keine Automatisierungstools vorhanden sind, ein manueller Upload jedoch wegen einer hohen Aktualisierungshäufigkeit nicht in Frage kommt, hilft Open Data Zug:
Du lieferst die Datei in einer festgelegten Form/Struktur, wir von Open Data Zug übernehmen die OGD-konforme Aufbereitung der Datei sowie die Aktualisierung. Dieser Prozess wird wenn immer möglich automatisiert.

**Voraussetzung**: Mindestvoraussetzung hierfür ist eine stabile Datenstruktur. Darauf basierend kann seitens Open Data Zug ein Prozess erstellt werden, der eine OGD-konform strukturierte, maschinenlesbare Datei generiert.

<img width="843" height="152" alt="grafik" src="https://github.com/user-attachments/assets/be745742-4681-4ebd-88d7-f39bd1c69151" />

</details>

***
[:arrow_backward: zurück zum Hauptprozess](https://github.com/statistikZG/opendatazug/wiki/OGD-Datenpublikation)
