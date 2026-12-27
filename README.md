# Atlas der biblischen Ortsnamen
 
Interaktive Karte und alphabetische Liste mit 1.285 Ortsnamen aus dem Alten und Neuen Testament. Zu jedem Namen stehen die deutsche Form, die hebräische Form mit Umschrift, die griechische Form (Septuaginta und Neues Testament), die deutsche Bedeutung des Namens, Bibelstellen und die Lage.
 
**Online ansehen:** `https://BENUTZERNAME.github.io/REPONAME/` (Adresse nach dem Einrichten von GitHub Pages hier eintragen)
 
Der ganze Atlas steckt in einer einzigen Datei, [`index.html`](index.html). Sie lädt nichts von fremden Servern, setzt keine Cookies, speichert nichts im Browser und läuft auch offline.
 
## Funktionen
 
- **Karte** vom westlichen Mittelmeer bis Persien mit 1.252 verorteten Namen. Zoomen und Verschieben mit Fingern, Maus oder Tastatur (`+`, `-`, Pfeiltasten).
- **Beschriftung in drei Schriften:** Deutsch, Hebräisch oder Griechisch, per Umschalter auf der Karte.
- **Suche** nach deutschem, hebräischem oder griechischem Namen und nach der Bedeutung, zum Beispiel „Brunnen“. Schreibvarianten wie Bethel und Beth-El oder Beerscheba und Beerseba werden gefunden, Hebräisch auch ohne Vokalzeichen, Griechisch auch ohne Akzente.
- **Filter** nach Art des Ortes und nach Testament.
- **Liste** aller 1.285 Namen von A bis Z, auch der 33 ohne bekannte Lage.
- **Detailansicht** zu jedem Namen mit allen Angaben und den übrigen Namen am selben Punkt.
- Helles und dunkles Farbschema nach der Einstellung des Geräts.
 
## Zeichen auf der Karte
 
| Farbe und Darstellung | Bedeutung |
| --- | --- |
| blau | Name kommt nur im Alten Testament vor |
| rot | Name kommt nur im Neuen Testament vor |
| blau mit rotem Rand | Name kommt in beiden Testamenten vor |
| blass mit `?` | Lage unsicher |
| `+3` hinter einem Namen | Am selben Punkt liegen drei weitere Namen. Ein Tipp auf den Punkt zeigt alle. |
 
| Form | Art |
| --- | --- |
| gefüllter Kreis | Ort |
| Ring | Region, Volk |
| Dreieck | Berg, Fels |
| Raute | Gewässer, Quelle |
| Dreieck mit Spitze nach unten | Tal |
| Quadrat | Tor, Bau, Stätte |
| Kreis mit Ring | Insel |
 
## Der Bestand in Zahlen
 
| | Anzahl |
| --- | ---: |
| Ortsnamen insgesamt | 1.285 |
| nur im Alten Testament | 1.107 |
| nur im Neuen Testament | 129 |
| in beiden Testamenten | 49 |
| mit hebräischer Form | 1.282 |
| mit griechischer Form | 989 |
| davon aus der Septuaginta | 858 |
| davon aus dem Neuen Testament | 175 |
| mit Lage auf der Karte | 1.252 |
| Lage gesichert | 496 |
| Lage wahrscheinlich | 481 |
| Lage unsicher | 275 |
 
## Veröffentlichen mit GitHub Pages
 
1. `index.html` in das Wurzelverzeichnis des Repositorys legen.
2. Im Repository **Settings** öffnen und in der Seitenleiste **Pages** wählen.
3. Unter „Build and deployment“ bei „Source“ **Deploy from a branch** wählen, dann den Branch (meist `main`) und den Ordner `/ (root)` einstellen und speichern.
4. Kurz darauf ist der Atlas unter `https://BENUTZERNAME.github.io/REPONAME/` erreichbar.
 
Ein Build-Schritt ist nicht nötig. Wer den Atlas nur lokal ansehen will, lädt `index.html` herunter und öffnet sie im Browser.
 
## Aufbau der Datei
 
- Seite, Gestaltung und Programm stehen lesbar und unverkleinert in `index.html`.
- Die Karte wird auf ein `<canvas>` gezeichnet, in Mercator-Projektion von 12° West bis 72° Ost und von 8° bis 50° Nord.
- `<script type="application/json" id="data-places">` enthält die 1.285 Namen, ein Datensatz je Zeile.
- `<script type="application/json" id="data-basemap">` enthält Küsten, Seen, Flüsse und alte Wege als Koordinatenlisten (Länge, Breite).
- Eingebettet sind außerdem die Schriften (WOFF2 als Base64) und d3-zoom mit den Modulen, von denen es abhängt, für Zoomen und Verschieben.
 
Felder eines Ortsdatensatzes:
 
| Feld | Inhalt |
| --- | --- |
| `d` | deutscher Name |
| `e` | englischer Name nach OpenBible.info (ESV) |
| `t` | Art, zum Beispiel Ort, Region, Berg, Fluss, Tor |
| `c` | Gruppe für Filter und Kartenzeichen: `ort`, `region`, `berg`, `wasser`, `tal`, `bau`, `insel` |
| `m` | Bedeutung des Namens |
| `v` | die ersten Bibelstellen, höchstens drei |
| `n` | Zahl der Verse, in denen der Name vorkommt |
| `k` | laufende Nummer bei gleichnamigen Einträgen |
| `h` | hebräische Form |
| `r` | Umschrift, nur bei Formen mit Vokalzeichen |
| `hd` | `1`, wenn die hebräische Form aus Delitzschs hebräischem Neuen Testament stammt |
| `l` | griechische Form der Septuaginta |
| `lt` | `1`, wenn die Septuaginta den Namen übersetzt, statt ihn lautlich wiederzugeben |
| `g` | griechische Form des Neuen Testaments |
| `o` | `1` nur Altes Testament, `2` nur Neues Testament, `3` beide |
| `y`, `x` | geografische Breite und Länge in Grad; fehlen bei Namen ohne bekannte Lage |
| `q` | Sicherheit der Lage: `3` gesichert, `2` wahrscheinlich, `1` unsicher |
| `i` | Hinweis zur Lage, etwa der heutige Ort |
 
## Grenzen der Daten
 
- **Umfang.** Grundlage ist die Ortsliste von OpenBible.info, die der englischen ESV folgt. Gleichnamige Orte führt sie einzeln, auch wenn sie wohl denselben Ort meinen. Im Atlas sind sie nummeriert.
- **Bedeutungen.** Sie geben die gängigen Lexikon-Deutungen auf Deutsch wieder. Viele Namensdeutungen sind unsicher und dann so gekennzeichnet. Fachlich einzeln geprüft wurden sie nicht.
- **Griechisch.** Die Formen der Septuaginta wurden automatisch über Wort- und Lautvergleich zugeordnet und durchgesehen. Bei 296 Namen ließ sich keine griechische Form sicher ermitteln, das Feld bleibt dort leer.
- **Hebräisch.** Für die 126 Orte, die nur im Neuen Testament vorkommen, steht die Form aus Franz Delitzschs hebräischem Neuen Testament, meist ohne Vokalzeichen. Das ist kein Beleg aus der hebräischen Bibel. Drei Namen haben keine hebräische Form.
- **Lage.** Koordinaten und ihre Einstufung stammen aus den Bewertungen von OpenBible.info. Regionen sind durch einen einzelnen Punkt vertreten.
- **Namen und Verszählung.** Beides folgt der Elberfelder Bibel von 1905, bekannte Namen stehen in heutiger Schreibung. In anderen deutschen Bibeln kann die Zählung vereinzelt um einen Vers abweichen, und nicht an jeder genannten Stelle steht der Name wörtlich im deutschen Text.
- **Entstehung.** Die Daten wurden im Dezember 2026 mit Unterstützung des KI-Assistenten Claude (Anthropic) aus den unten genannten Quellen zusammengeführt, gekürzt, automatisch zugeordnet und ins Deutsche übertragen.
 
## Quellen und Lizenzen
 
| Quelle | Lizenz | Verwendet für |
| --- | --- | --- |
| [OpenBible.info, Bible Geocoding Data](https://www.openbible.info/geo/) | CC BY 4.0 | Ortsliste, Bibelstellen, Koordinaten und ihre Bewertung, Flussläufe, Totes Meer und See Genezareth |
| [STEPBible Data](https://github.com/STEPBible/STEPBible-Data), STEPBible.org, Tyndale House Cambridge | CC BY 4.0 | Eigennamen (TIPNR), hebräisches und griechisches Lexikon (TBESH, TBESG), Verszählung (TVTMS) |
| [MACULA Hebrew Linguistic Datasets](https://github.com/Clear-Bible/macula-hebrew), © Biblica, Inc., entwickelt von Clear Bible | CC BY 4.0 | hebräischer Text mit zugeordneter Septuaginta |
| [Zefania XML Bibles](https://github.com/kohelet-net-admin/zefania-xml-bibles) | Elberfelder 1905 und Delitzsch gemeinfrei; für den Septuaginta-Text nennt die Quelle keine Lizenz | deutsche Namen und Verszählung, Septuaginta-Text, hebräisches Neues Testament von Franz Delitzsch |
| James Strong, Hebrew and Greek Dictionaries (1890), aufbereitet von [Open Scriptures](https://github.com/openscriptures/strongs) | Wörterbuch gemeinfrei | Abgleich der Namensbedeutungen |
| [Natural Earth](https://www.naturalearthdata.com/) | gemeinfrei | Küsten, weitere Seen, große Flüsse |
| Gentium Book Plus (SIL International), Frank Ruhl Libre, Alegreya Sans | SIL Open Font License 1.1 | eingebettete Schriften |
| [D3](https://d3js.org/) von Mike Bostock: d3-zoom und abhängige Module | ISC, d3-ease BSD-3-Clause | Zoomen und Verschieben der Karte |
 
Die Quellen unter CC BY 4.0 verlangen eine Namensnennung. Sie steht auch in der Seite selbst hinter dem „i“-Knopf. Die Lizenztexte der eingebetteten Schriften und Programmteile stehen am Ende von `index.html`.
 
Für den Atlas selbst, also Zusammenstellung, deutsche Texte und Programm, ist bisher keine eigene Lizenz festgelegt.
 
## Stand
 
Dezember 2026. Getestet in Chrome 159 in Desktop- und Handygröße mit simulierten Touch-Gesten. Auf echten Geräten sowie in Safari und Firefox ist der Atlas nicht geprüft.
