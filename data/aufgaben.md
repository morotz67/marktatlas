# Aufgaben aus Leser-Feedback (Stand 9.12.2026)

Jeder stündliche Lauf erledigt **zuerst genau eine** offene Aufgabe von oben nach unten (höchstens etwa ein Drittel der Laufzeit), danach wie gewohnt einen Künstler. Eine Aufgabe, die länger dauert, in Teilschritte aufteilen und nur einen Teilschritt erledigen. Nach dem Erledigen hier `[x]` mit Datum und einer Zeile Ergebnis eintragen, committen (`aufgabe: <Kurzname>`) und auf `sammeln` pushen. Blockierte Aufgaben überspringen.

Bereits am 9.12.2026 von Hand erledigt: Platzhalter auf der Clarenbach-Seite entfernt, Studium (1893/1897) vereinheitlicht, Satz „Jede Zahl ist mit ihrer Quelle verlinkt“ auf allen Seiten abgeschwächt, Spitzenpreise bei Clarenbach verlinkt, Hargesheimer-Satz ohne Quelle gestrichen, „Montabaur (?)“ erklärt, Tabelle überall „ohne Zuschlag“, Zeile „Maße unbekannt“, Schätzungsquote nur für Gemälde (passt zu den Diagrammen), Startseite: einheitliche Zeile „Gemälde: meist X–Y € Zuschlag“, Erklärung „Zuschlag“, Datenstand, kleinere Karte auf dem Handy.

## Offen

- [ ] **1. Link „verschneoiten“ prüfen (klein).** Clarenbach-Seite, Los „Boote am verschneiten Rheinufer“ (17.11.2022): URL `https://www.van-ham.com/en/artist/max-clarenbach/boote-am-verschneoiten-rheinufer.html`. Über eine Suche die Losseite finden und öffnen. Funktioniert der Link, bleibt er (der Tippfehler steht dann in Van Hams eigener Adresse). Sonst die richtige URL in `site/kuenstler/max-clarenbach/index.html` einsetzen (Tabelle und Datenblock `const D`).

- [ ] **2. Schriften angleichen (mittel).** Die Startseite nutzt für Titel und Namen eine Buchschrift (`--serif` in `generator/home.html`), die Künstlerseiten Archivo/Systemgrotesk. Ziel: eine Website. Titel (h1–h3), Künstlername und große Kennzahlen auf den Künstlerseiten in denselben Schriftstapel wie die Startseite (`"Iowan Old Style","Palatino Linotype",Palatino,"Book Antiqua","URW Palladio L",P052,Georgia,serif`), Fließtext, Tabellen und Bedienung bleiben Systemgrotesk. Änderung in `generator/artist_style.css.part`, gleich in der Clarenbach-Seite. Keine fremden Webfonts. Prüfen: Startseite und zwei Künstlerseiten mobil, Desktop und dunkel; nichts darf umbrechen oder überlaufen.

- [ ] **3. Lücken bei Häusern sichtbar machen (mittel).** Wo eine Seite `offers` hat, im Abschnitt Absatzmarkt automatisch einen Satz ergänzen: „Ohne geprüfte Ergebnisse in dieser Seite: <Haus> (<n> Angebote), …“ für jedes Haus aus `offers` mit mindestens 3 Angeboten und ohne Los in `lots`. Umsetzung im Generator (`build_artist`, Vorlage `artist.html.j2`). Bei Clarenbach (handgebaut) denselben Satz von Hand: Düsseldorfer Auktionshaus und Wettmann fehlen in den Preisdaten (Zahlen aus der Angebotsgrafik der Seite übernehmen). Selbsttest und Build müssen durchlaufen.

- [ ] **4. Quellen-Prüfung der Fließtexte (mittel, je Lauf 5 Seiten).** Je Seite alle Beträge in `euro_ok` und alle Spitzenpreise oder Zahlen, die nicht aus den Losen kommen, gegen `quellen` prüfen. Fehlt der Beleg: Quelle ergänzen (nur geprüfte Seiten) oder den Satz streichen. Erledigte Slugs hier notieren: –

- [ ] **5. Aufgeld-Rechner (groß, drei Teilschritte).**
  - [ ] 5a. `data/haeuser.json` anlegen: je Auktionshaus Aufgeldsatz (Käufer) mit Zeitraum, Steuerart (Differenz-/Regelbesteuerung) und Quelle (AGB-Seite oder nachgerechnetes Los mit URL). Nur belegte Sätze. Startpunkt: Van Ham 32 % (2021 teils 29 %), Lempertz 25/26/27 %, Bassenge 25 %, Ketterer, Grisebach, Karl & Faber, Stahl, Plückbaum, Hampel.
  - [ ] 5b. Rechner auf jeder Künstlerseite unter „Was der Käufer zahlt“: Betrag eingeben, Haus wählen, Anzeige Zuschlag → Kaufpreis mit Aufgeld (und umgekehrt: aus einem Preis mit Aufgeld den Zuschlag). Nur die Häuser der Seite. Ohne externe Bibliotheken, funktioniert ohne Speicher. Verkäuferseite (Einlieferungsprovision) nur, wenn ein Haus seine Provision öffentlich nennt, mit Quelle; sonst ein Satz, dass die Provision verhandelt wird.
  - [ ] 5c. Prüfen: mobil, Desktop, dunkel, Tastatur; Rechenbeispiele gegen drei Lose mit bekanntem Ergebnis inkl. Aufgeld.

- [ ] **6. Abbildungen gemeinfreier Werke (blockiert).** Wartet auf die Klärung der Bildrechte durch den Betreiber (siehe Grundsätze in CLAUDE.md). Nicht anfangen, bis diese Zeile geändert ist.

## Erledigt

(noch nichts)
