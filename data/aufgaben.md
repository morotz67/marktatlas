# Aufgaben aus Leser-Feedback (Stand 9.12.2026)

Jeder Lauf erledigt **zuerst genau eine** offene Aufgabe von oben nach unten (höchstens etwa ein Drittel der Laufzeit), danach wie gewohnt einen Künstler. Eine Aufgabe, die länger dauert, in Teilschritte aufteilen und nur einen Teilschritt erledigen. Nach dem Erledigen hier `[x]` mit Datum und einer Zeile Ergebnis eintragen, committen (`aufgabe: <Kurzname>`) und auf `sammeln` pushen. Blockierte Aufgaben überspringen.

Bereits am 9.12.2026 von Hand erledigt: Platzhalter auf der Clarenbach-Seite entfernt, Studium (1893/1897) vereinheitlicht, Satz „Jede Zahl ist mit ihrer Quelle verlinkt“ auf allen Seiten abgeschwächt, Spitzenpreise bei Clarenbach verlinkt, Hargesheimer-Satz ohne Quelle gestrichen, „Montabaur (?)“ erklärt, Tabelle überall „ohne Zuschlag“, Zeile „Maße unbekannt“, Schätzungsquote nur für Gemälde (passt zu den Diagrammen), Startseite: einheitliche Zeile „Gemälde: meist X–Y € Zuschlag“, Erklärung „Zuschlag“, Datenstand, kleinere Karte auf dem Handy.

## Offen

- [ ] **2b. Schriften auf der Clarenbach-Seite (blockiert).** Dieselben CSS-Änderungen wie in `generator/artist_style.css.part` (Variablen `--serif`/`--sans`, h1–h3, `.brand`, `.figs b`, `.tl dt`, `button.btn`) in `site/kuenstler/max-clarenbach/index.html`. Der automatische Lauf vom 9.12. durfte die Datei nicht ändern, weil CLAUDE.md sie unter „Nicht anfassen“ führt. Von Hand erledigen oder dort ausdrücklich freigeben.

- [ ] **4. Quellen-Prüfung der Fließtexte (mittel, je Lauf 5 Seiten).** Je Seite alle Beträge in `euro_ok` und alle Spitzenpreise oder Zahlen, die nicht aus den Losen kommen, gegen `quellen` prüfen. Fehlt der Beleg: Quelle ergänzen (nur geprüfte Seiten) oder den Satz streichen. Erledigte Slugs hier notieren: –

- [ ] **5. Aufgeld-Rechner (groß, drei Teilschritte).**
  - [ ] 5a. `data/haeuser.json` anlegen: je Auktionshaus Aufgeldsatz (Käufer) mit Zeitraum, Steuerart (Differenz-/Regelbesteuerung) und Quelle (AGB-Seite oder nachgerechnetes Los mit URL). Nur belegte Sätze. Startpunkt: Van Ham 32 % (2021 teils 29 %), Lempertz 25/26/27 %, Bassenge 25 %, Ketterer, Grisebach, Karl & Faber, Stahl, Plückbaum, Hampel.
  - [ ] 5b. Rechner auf jeder Künstlerseite unter „Was der Käufer zahlt“: Betrag eingeben, Haus wählen, Anzeige Zuschlag → Kaufpreis mit Aufgeld (und umgekehrt: aus einem Preis mit Aufgeld den Zuschlag). Nur die Häuser der Seite. Ohne externe Bibliotheken, funktioniert ohne Speicher. Verkäuferseite (Einlieferungsprovision) nur, wenn ein Haus seine Provision öffentlich nennt, mit Quelle; sonst ein Satz, dass die Provision verhandelt wird.
  - [ ] 5c. Prüfen: mobil, Desktop, dunkel, Tastatur; Rechenbeispiele gegen drei Lose mit bekanntem Ergebnis inkl. Aufgeld.

- [ ] **6. Abbildungen gemeinfreier Werke (blockiert).** Wartet auf die Klärung der Bildrechte durch den Betreiber (siehe Grundsätze in CLAUDE.md). Nicht anfangen, bis diese Zeile geändert ist.

## Erledigt

- [x] **3. Lücken bei Häusern sichtbar machen** (10.12.2026): `offer_gaps()` in `generator/build.py` listet Häuser aus `offers` mit mindestens 3 Angeboten und ohne Los in `lots` (Abgleich über den Namen bis zum Komma); `artist.html.j2` zeigt darunter „Ohne geprüfte Ergebnisse auf dieser Seite: … (n Angebote)“. Betrifft derzeit nur Hermanns (Leo Spik, 3). Clarenbach von Hand nach derselben Regel: Düsseldorfer Auktionshaus (8), Wettmann (8), Historia Auctionata (4), Hargesheimer (3). Selbsttest prüft die Liste; Hermanns und Clarenbach mobil, Desktop und dunkel geprüft, kein Überlauf.
- [x] **2. Schriften angleichen** (9.12.2026): `generator/artist_style.css.part` nutzt jetzt `--serif` (Stapel der Startseite) für h1–h3, Markenname, Künstlername und große Kennzahlen, `--sans` (Systemgrotesk wie Startseite) für Text, Tabellen, Knöpfe und Jahreszahlen der Zeitleiste; Archivo und Source Sans 3 (nie geladen) entfernt, h3 19 px halbfett. Alle 41 generierten Seiten neu gebaut; Startseite, Felixmüller und von Bochmann mobil, Desktop und dunkel geprüft, kein Überlauf. Clarenbach-Seite nicht geändert (siehe 2b).
- [x] **1. Link „verschneoiten“ prüfen** (9.12.2026): Link funktioniert, der Tippfehler steht in Van Hams eigener Adresse (Losseite 75063-5, Auktion 490 Fine Art, 17.11.2022, Los 856, 5.940 € inkl. = 4.500 € Zuschlag, Daten stimmen mit der Seite überein). Nichts geändert.

