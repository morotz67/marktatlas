# Marktatlas – Arbeitsanweisung für automatische Läufe

Marktatlas (https://marktatlas.netlify.app) ist eine sachliche Informationsseite zu deutschen Künstlern: Auktionsergebnisse mit Quelle, Marktwert, bester Absatzmarkt, Echtheitsmerkmale, Werk und Leben. Betreiber ist Moritz, ein Kunsthändler in Köln. Jeder Push auf `main` wird von Netlify veröffentlicht (`netlify.toml`, Ordner `site/`) und kostet Netlify-Credits.

Ein Lauf baut **eine** neue Künstlerseite (bei viel Restzeit eine zweite) und legt sie auf dem Zweig `sammeln` ab. Arbeite ohne Rückfragen; niemand schaut zu.

## Zweige und Veröffentlichung (seit 7.12.2026)

- **Die regelmäßigen Läufe (Künstlerseiten bauen) arbeiten nur auf dem Zweig `sammeln`** und pushen nur dorthin (`git push origin sammeln`). Nie auf `main` committen oder pushen.
- **Einmal pro Woche** führt die geplante Aufgabe „Marktatlas – Wochenveröffentlichung“ `sammeln` in `main` zusammen (Schritte unten). Nur dieser Push löst einen Netlify-Build aus.
- `netlify.toml` lässt Netlify nur `main` bauen (`ignore`-Befehl), damit Pushes auf `sammeln` keine Credits kosten.
- Wartungs-Commits, die ausnahmsweise auf `main` müssen, tragen `[skip netlify]` in der Commit-Nachricht.

## Grundsätze (nicht verhandelbar)

- **Nur belegte Zahlen.** Jeder Zuschlag stammt von einer Losseite oder Ergebnisliste, deren URL im Los steht. Nichts schätzen, runden oder aus dem Gedächtnis ergänzen. Lieber weniger Lose als ein unbelegtes.
- **Sachlich, nicht werbend.** Keine Kaufempfehlungen, keine Superlative ohne Zahl, keine Prognosen. Schwache Märkte so beschreiben, wie sie sind.
- **Eigener Bestand offenlegen.** Bei Einträgen mit `"eigener_bestand": true` in der Queue (Karl Raupp, Heinrich Nauen) setzt du in der Künstlerdatei das Feld `eigener_bestand`: „Der Betreiber von Marktatlas besitzt ein Werk von <Name> und könnte es verkaufen. Alle Zahlen auf dieser Seite stammen aus den verlinkten Auktionsergebnissen.“ Diese Seiten werden genauso nüchtern geschrieben wie alle anderen.
- **Keine Abbildungen von Werken.** Bis die Bildrechte geklärt sind, nutzt jede Seite nur die Regionsillustration.
- **robots.txt und Sperren respektieren.** Wenn ein Abruf abgelehnt wird, nicht umgehen (kein curl, kein Cache, kein Spiegel); andere Quelle nehmen.
- **Nicht anfassen:** `site/kuenstler/max-clarenbach/` (handgebaut; Ausnahme: Aufgaben in `data/aufgaben.md`, die diese Seite ausdrücklich nennen), `generator/impressum.html`, `generator/datenschutz.html`, `site/impressum/`, `site/datenschutz/` (nur der Generator schreibt diese aus den Vorlagen).

## Nachtfenster (seit 29.12.2026)

Die Künstler-Läufe starten stündlich um :03 Uhr von Montag 22:03 bis Dienstag 8:03 Uhr (Europe/Berlin), jeder als eigener Lauf. Die Wochenveröffentlichung folgt dienstags um 9:23 Uhr. Ziel: im Fenster möglichst viele Künstler, bei unverändertem Qualitätsstandard. Qualität geht vor Anzahl.

- Beim Start `TZ=Europe/Berlin date` notieren. Einen weiteren Künstler nur beginnen, wenn seit dem Start weniger als 35 Minuten vergangen sind; danach übernimmt der nächste Lauf. Nach 8:35 Uhr keinen neuen Künstler mehr beginnen.
- Reicht das Suchbudget (rund 200 Websuchen je Lauf) nicht für einen weiteren Künstler, keinen mehr reservieren.
- Schritt 1b (Aufgabe aus `data/aufgaben.md`) macht im Nachtfenster nur der erste Lauf um 22:03 Uhr, die anderen überspringen ihn.
- Läufe können sich kurz überschneiden. Fremde Reservierungen unter 3 Stunden nie anfassen, sondern den nächsten freien Künstler nehmen. Meldet `git pull --rebase` Konflikte: in `data/log.md` beide Zeilen und in `data/queue.json` beide Einträge behalten; bei Dateien unter `site/` eine Seite wählen und `python3 generator/build.py` neu laufen lassen. Dann `git add` und `git rebase --continue`. Nie mit Gewalt pushen.

## Ablauf eines Laufs

1. `git fetch origin && git checkout sammeln && git pull --rebase origin sammeln && git merge --no-edit origin/main` (holt Änderungen, die von Hand auf `main` kamen). `pip install jinja2 playwright --break-system-packages -q` falls nötig. Gibt die Zusammenführung Konflikte nur in `site/index.html` oder `site/sitemap.xml`: `git checkout --ours` für diese Dateien, `python3 generator/build.py`, `git add -A site`, `git commit --no-edit`.
1b. **Eine Aufgabe aus `data/aufgaben.md`.** Ist dort eine Aufgabe offen und nicht blockiert, zuerst genau diese eine (oder einen Teilschritt) erledigen, wie in der Datei beschrieben, höchstens etwa ein Drittel der Laufzeit. Selbsttest, Build und Seitenprüfung wie in Schritt 4, dann `[x]` mit Datum eintragen, Commit `aufgabe: <Kurzname>`, `git push origin sammeln`. Danach weiter mit Schritt 2.
2. **Künstler wählen und reservieren.** In `data/queue.json` den ersten Eintrag nehmen mit `status: "open"` oder `status: "claimed"` und `claimed_at` älter als 3 Stunden (die Reihenfolge in der Datei ist die Priorität; Karl Raupp und Heinrich Nauen stehen bewusst vorn). Setze `status: "claimed"`, `claimed_at` (ISO-Zeit, UTC). Sofort committen und pushen (`claim: <slug>`, `git push origin sammeln`). Schlägt der Push wegen eines Konflikts fehl: `git pull --rebase origin sammeln`, prüfen, ob ein anderer Lauf denselben Künstler genommen hat, dann den nächsten freien wählen.
3. **Recherchieren** (siehe unten) und `data/artists/<slug>.json` schreiben. Vorlage mit allen Feldern: `generator/tests/beispiel.json`.
4. **Bauen und prüfen:**
   - `python3 generator/selftest.py` (Generator intakt?)
   - `python3 generator/build.py` – bricht ab bei fehlenden Feldern, falschen Losen oder Euro-Beträgen im Text ohne Beleg.
   - `python3 generator/check_page.py site/kuenstler/<slug>/index.html /tmp/shots` und die Bilder `mobil.png`, `mobil_voll.png`, `desktop_voll.png`, `dunkel.png` mit dem Read-Werkzeug ansehen. Mobil zuerst: nichts darf überlaufen, abgeschnitten oder überlappt sein.
   - Jeden Satz mit Zahl gegen die Daten lesen.
5. **Abschließen.** In der Queue `status: "done"`, `done_at`, `lots: <Anzahl>`. Eine Zeile in `data/log.md` anhängen (Datum, Künstler, Lose, Häuser, Auffälligkeiten). Commit `künstler: <Name>` und `git push origin sammeln`. Live geht die Seite mit der nächsten Wochenveröffentlichung.
6. Findest du **weniger als 5 belegte Lose**, keine Seite bauen: Queue `status: "zu_wenig_daten"` mit `note`, Log-Zeile, push auf `sammeln`, nächsten Künstler nehmen.
7. Bricht etwas ab, das du nicht lösen kannst: Queue `status: "fehler"` mit `note`, Log-Zeile, push auf `sammeln`. Nie halbfertige Seiten mit `status: "published"` hinterlassen.

## Wochenveröffentlichung (nur die wöchentliche Aufgabe)

1. `git fetch origin`. Gibt es auf `origin/sammeln` keine Commits, die nicht in `origin/main` sind (`git log origin/main..origin/sammeln` leer): still beenden, nichts pushen.
2. Ein laufender Künstler-Lauf hält die Veröffentlichung nicht auf: Es geht nur mit, was auf `sammeln` committet ist (eine Reservierung ohne fertige Seite ist harmlos).
3. `git checkout sammeln && git pull --rebase origin sammeln`, dann `python3 generator/selftest.py` und `python3 generator/build.py`. Ändert der Build Dateien, als `build: Wochenstand` auf `sammeln` committen und pushen. Bricht der Build ab: nichts veröffentlichen, Betreiber benachrichtigen.
4. `git checkout main && git pull --rebase origin main && git merge --ff-only origin/sammeln`. Klappt kein Fast-Forward (jemand hat auf `main` committet): `git merge --no-edit origin/sammeln`, `python3 generator/build.py`, Ergebnis committen.
5. `git push origin main` (ohne `[skip netlify]`). Danach `sammeln` auf denselben Stand bringen: `git checkout sammeln && git merge --ff-only main && git push origin sammeln`.
6. **Online-Prüfung** (Netlify überspringt Builds ohne Fehlermeldung, wenn das Guthaben aufgebraucht ist, so am 8. und 13.12.2026). Zwei Minuten nach dem Push eine der neuen Künstlerseiten und `https://marktatlas.netlify.app/index.html` abrufen: Die Startseite muss dieselbe Zahl („N Künstler an M Orten“) zeigen wie `site/index.html`. Sonst bis zu dreimal im Abstand von fünf Minuten wiederholen (Abrufe werden bis zu 15 Minuten zwischengespeichert, daher jedes Mal einen neuen Zusatz wie `?v=2` anhängen). Sind Netlify-Werkzeuge verfügbar, den Status des letzten Builds nachsehen („skipped“ = nicht online). Bleibt die Seite alt: Betreiber mit Grund benachrichtigen, nicht erneut pushen.
7. Keine eigene Log-Zeile schreiben (wäre ein zusätzlicher Commit). Stattdessen den Betreiber kurz benachrichtigen: welche Künstler neu online gehen.

## Recherche

**Lose (Kern der Seite).** Ziel 20–60 Lose der letzten fünf Jahre, Gemälde zuerst. Quellen in dieser Reihenfolge:
- Van Ham: `https://www.van-ham.com/en/artist/<name>.html` (Künstlerliste mit Seiten, Losdetail mit Datum). Deutsche Seiten und PDFs sind per robots.txt gesperrt – nicht verwenden.
- Lempertz: `https://www.lempertz.com/en/catalogues/lot/<auktion>/<los>-<name>.html`; Künstlerseiten unter lempertz.com.
- Ketterer, Grisebach, Karl & Faber, Neumeister, Nagel, Dorotheum, Hargesheimer, Stahl – je nach Künstler.
- Für Spitzenkünstler zusätzlich Christie's, Sotheby's, Phillips (nur Ergebnisse mit Losseite).

**Zuschlag statt Preis mit Aufgeld.** Gespeichert wird der Hammerpreis. Veröffentlicht ein Haus nur den Preis mit Aufgeld, rechne mit dem Aufgeldsatz des Hauses **zum Auktionsdatum** zurück (AGB/Konditionen nachsehen) und nenne den Satz in `methodik_extra`. Bekannt: Van Ham ÷ 1,32 (auch 2021, die Website rechnet alte Lose mit 32 %), Lempertz ÷ 1,26 (2021: ÷ 1,25); das Ergebnis ist meist eine runde Zahl – ist es das nicht, stimmt der Satz nicht. Gestaffelte Aufgelder (Christie's, Sotheby's, Ketterer) nach Staffel zurückrechnen. Ist der Zuschlag nur ungefähr bestimmbar (gerundete Preise, unklare Staffel), `"est_hammer": true` setzen.

**Los-Felder:** `house` (kurzer Hausname, einheitlich), `date` (JJJJ-MM-TT), `sale`, `lot`, `title`, `year` (optional), `tech` (wie im Katalog, deutsch), `medium` (`lw` Öl/Acryl auf Leinwand · `karton` Ölstudie auf Karton/Papier/Holz · `papier` Aquarell, Zeichnung, Gouache · `druck` Druckgrafik · `skulptur` · `foto`), `h`, `w` (cm), `lo`, `hi` (Schätzung), `hammer`, `status` (`v` verkauft, `u` vom Haus als unverkauft gemeldet, `n` ohne Ergebnis in der Liste), `url` (Losseite), optional `est_hammer`, `note`.

**Biografie und Fakten:** Wikipedia (de), Deutsche Biographie/DNB, Museumsseiten. Lebensdaten mit Ort. `same_as` mit Wikipedia/Wikidata/GND-Links.

**Absatzmarkt (`offers`, optional):** Angebote der letzten rund zehn Monate nach Haus zählen (z. B. Invaluable-Künstlerseite, falls abrufbar), dritter Wert `true` für Häuser in der Kernregion. Ohne verlässliche Zählung `offers` weglassen und keine Kennzahl dazu im Text verwenden.

**Ort auf der Karte der Startseite (`ort`):** Haupt-Wirkungsort, genau ein Name aus `PLACES` in `generator/build.py` (z. B. Düsseldorf, Hamburg, Worpswede, Berlin, Dresden, München, Chiemsee). Fehlt der Ort dort, mit Breite, Länge und Seite des Namens (`r`/`l`) ergänzen; liegen zwei Orte sehr nah beieinander, den kleineren Ort mit `l` beschriften oder den größeren Nachbarort nehmen. Danach die Startseite mobil prüfen (`check_page.py site/index.html`), ob Namen auf der Karte überlappen.

**Region der Illustration (`region`):** `kueste` (Ostsee, Nordsee, Ahrenshoop, Hiddensee, Sylt) · `moor` (Worpswede, Bremen, Hamburg, Norddeutschland) · `rhein` (Düsseldorf, Köln, Rheinland, Ruhr, Westfalen) · `mitte` (Dresden, Leipzig, Berlin, Weimar, Sachsen, Thüringen, Hessen) · `alpen` (München, Murnau, Bayern, Stuttgart, Karlsruhe, Südwesten). Nach Haupt-Wirkungsort.

## Texte

- Deutsch, zugänglich, kurze Sätze, keine Fachsprache ohne Erklärung. Gedankenstriche sparsam.
- **Euro-Beträge im Text als Platzhalter**, damit sie zu den Daten passen: `{max_hammer}`, `{med_new_main}`, `{q1_new_main}`–`{q3_new_main}`, `{med_old_main}`, `{years_old}`, `{years_new}`, `{main}`, `{sold_rate}`, `{period}`, `{n_lots}`, `{below_est_new_main}` von `{n_est_new_main}`, `{offers_region_pct}` usw. (vollständige Liste: `compute_stats` in `generator/build.py`). Beträge, die nicht aus den Losen kommen (z. B. ältere Rekorde mit Aufgeld), in `euro_ok` eintragen und in `quellen` belegen.
- `split_year`: Jahr, ab dem die Zeit „jetzt“ zählt (Standard 2024). So wählen, dass beide Hälften genug Lose haben.
- `figs`: vier Kennzahlen, `list_line`: nur die Kurzbeschreibung für die Startseite (z. B. „Brücke-Expressionist“). Den Preisteil setzt der Generator einheitlich: „Gemälde: meist X–Y € Zuschlag“ (mittlere Hälfte aller Gemälde-Zuschläge; ohne Gemälde die häufigste Technik). Steht noch „ · …“ dahinter, wird es ignoriert.
- Im `lead` steht am Ende: „Jeder Zuschlag ist mit seiner Quelle verlinkt, weitere Angaben belegen die Quellen am Ende der Seite.“ (nicht „Jede Zahl …“). Jede Zahl im Text, die nicht aus den Losen kommt, braucht einen Eintrag in `quellen`.
- `{below_est_…}` und `{n_est_…}` zählen nur die Lose der Kennzahlen (Gemälde, ohne Gemälde alle Zuschläge); im Text daher „von {n_est_old} Gemälde-Zuschlägen“.
- `echtheit`: konkrete Merkmale dieses Künstlers (Signatur, typische Rückseiten, Druckgrafik vs. Unikat, Werkverzeichnis und wer Expertisen ausstellt, bekannte Fälschungsfälle nur mit Quelle).
- `faq`: 4–6 Fragen, die Käufer und Erben wirklich stellen.

## Dateien

- `data/queue.json` – Reihenfolge und Status aller Künstler (Welle 1 Watchlist zuerst).
- `data/artists/<slug>.json` – eine Datei je Künstler; `status: "stub"` = Platzhalterseite (noindex, nicht auf der Startseite), `"published"` = volle Seite.
- `generator/` – `build.py`, Templates (`artist.html.j2`, `stub.html.j2`, `legal.html.j2`), Startseite `home.html`, Illustrationen `strips/`, Prüfskripte.
- `site/` – fertige Website, wird committet und von Netlify (nur aus `main`) ausgeliefert. Nie von Hand ändern, immer über `build.py`.
- `data/log.md` – eine Zeile pro Lauf.
- `data/aufgaben.md` – Verbesserungen aus Leser-Feedback, je Lauf eine (Schritt 1b).
