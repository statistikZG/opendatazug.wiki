Über die Art und Weise, wie die Datensätze vom Datenowner auf den OGD-Katalog gelangen, entscheiden folgende Faktoren:

* Aktualisierungshäufigkeit
* OGD-Konformität der vorliegenden Datenstruktur
* Stabilität der vorliegenden Datenstruktur
* Vorhandensein von Automatisierungs-Tools

<img width="1587" height="400" alt="grafik" src="https://github.com/user-attachments/assets/579a47ca-24ad-43c1-ace9-38d963c532b1" />

Daraus ergeben sich verschiedene Publikationsvarianten:
* Direkter manueller Upload in den OGD-Katalog
* Automatisierter Upload durch die Fachstelle für Daten und Statistik
* Automatisierte Verarbeitung und anschliessender Upload durch die Fachstelle für Daten und Statistik





Die schlussendlich als OGD-Datensätze auf dem OGD-Katalog publizierten Dateien können auf zwei unterschiedliche Arten bereitgestellt werden:

1. **Dateiupload** auf den OGD-Katalog (Datei ist auf dem Datenkatalog gespeichert)
2. **Verlinkung** mit Download-Link auf dem OGD-Katalog (Datei liegt auf anderem System)

Das Vorgehen zur Erfassung einer Datei / eines Links im OGD-Katalog ist [:arrow_forward: hier](https://github.com/statistikZG/opendatazug/wiki/Erfassen-von-Metadaten-und-Daten#distributionen-erfassen) ausführlich Schritt-für-Schritt beschrieben.

<details open>
<summary>

## Dateiupload

</summary>
Ein Dateiupload kann sowohl manuell über die Eingabemaske "Distribution" im Datenkatalog erfolgen, als auch über die Schnittstelle (API) automatisiert werden. Gerade bei selten aktualisierten oder bloss einmalig hochgeladenen Dateien bietet sich der manuelle Upload durch seine Einfachheit an.

Werden Dateien aber regelmässig (täglich bis monatlich) aktualisiert, ist das Einrichten einer Automatisierung sinnvoll. (Hierbei sind wir gerne behilflich. Bitte wende Dich dazu an opendata@zg.ch)

Falls Du über einen Webserver verfügst, auf dem Deine Organisation Dateien aus dem Internet zugänglich machen kann,
</details>

<details open>
<summary>

## Verlinkung

</summary>
Falls Du über einen Webserver verfügst, auf dem Deine Organisation Dateien aus dem Internet zugänglich machen kann, empfehlen wir die Variante "Verlinkung". Auf diese Weise entfällt die zusätzliche Komplexität der Schnittstelle und Du brauchst Dich bloss Deinerseits auf Deinem vertrauten System um die Aktualisierung zu kümmern.



**:warning: Wichtig**: der verwendete Link (URL) muss
* direkt auf die Download-Datei zeigen (nicht auf eine Website). Ein Klick auf diesen Link sollte also direkt den Download starten.
* stabil bleiben. Bedenke dies führzeitig bei der Dateibezeichnung.


</details>

***
[:arrow_backward: zurück zum Hauptprozess](https://github.com/statistikZG/opendatazug/wiki/OGD-Datenpublikation)
