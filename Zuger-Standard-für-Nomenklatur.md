Wir möchten die Arbeit mit den Zuger Daten möglichst einfach halten.
Hierfür definieren wir hier einen Standard für die Nomenklatur, also die Benennung von Variablen sowie Werten, innerhalb von als OGD publizierten Datensätzen.

Als Erweiterung der FAIR-Grundsätze gelten für die Zuger OGD-Datensätze folgende Vorgaben, die wenn möglich umzusetzen sind.

| Variable| Beispiel | Bemerkung | Wertebereich
|-------------|------|------|------|
| datum|2021-12-24|ISO 8601: YYYY-MM-DD||
| uhrzeit|14:30:00|ISO 8601: hh:mm:ss|
| zeit|2021-12-24T14:30:00|ISO 8601: YYYY-MM-DDThh:mm:ss||
| jahr|1984|||
| monat|Januar||Januar, Februar, März, April, Mai, Juni, Juli, August, September, Oktober, November, Dezember|
| gemeinde|Baar||Zug, Oberägeri, Unterägeri, Menzingen, Baar, Cham, Hünenberg, Steinhausen, Risch, Walchwil, Neuheim|
| bfscode|1701|Gemeindenummer gemäss BFS|1701 - 1999|
| ort|Inwil||**Zug**: Zug, Oberwil, Zugerberg |
| |||**Oberägeri**: Oberägeri, Alosen, Böschi, Morgarten|
| |||**Unterägeri**: Unterägeri|
| |||**Menzingen**: Menzingen, Edlibach, Finstersee|
| |||**Baar**: Baar, Allenwinden, Blickensdorf, Deinikon, Inwil, Neuägeri, Sihlbrugg Dorf, Walterswil|
| |||**Cham**: Cham, Lindencham, Friesencham, Rumentikon, Hagendorn, Bibersee, Niederwil, Oberwil, Hatwil, Islikon, Wannhäusern, Enikon |
| |||**Hünenberg**: Hünenberg, Hünenberg See |
| |||**Steinhausen**: Steinhausen|
| |||**Risch**: Rotkreuz, Buonas, Holzhäusern, Risch|
| |||**Walchwil**: Walchwil|
| |||**Neuheim**: Neuheim|
| plz|6300|||
| land|Dänemark|||
| gebiet|Schweiz|Falls verschiedene räumliche Einheiten in derselben Spalte (bspw. Vergleich Schweiz vs. Kt ZG)||
| geschlecht|f|**f** (feminin, weiblich, Frau, Frauen) und **m** (maskulin, männlich, Mann, Männer)|m/f|
| kennzahl|jährliches Wachstum|||
| anzahl|156042|||
| betrag_chf|1200000000|Masseinheit dem Spaltentitel nachgestellt ("_chf")||
| anteil_prozent|34.81|Masseinheit dem Spaltentitel nachgestellt ("_prozent")|falls Dezimalen: gerundet auf thematisch sinnvolle Stellen|
| laenge_km|23.4|Masseinheit dem Spaltentitel nachgestellt ("_km")|falls Dezimalen: gerundet auf thematisch sinnvolle Stellen|
| laenge_m|1350|Masseinheit dem Spaltentitel nachgestellt ("_m")||
| url|https://...|||










* die Liste ist nicht abschliessend, die Grundprinzipien sollten auch für neue Variablen-Namen befolgt werden.