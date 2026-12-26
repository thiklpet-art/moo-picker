# Moo-Picker

Minimalistischer, DSGVO- und EU-datenschutzkonformer Kuh-Zufallsgenerator für Zahlen, Namen und beliebige Textfolgen – als eigenständige Single-File-Web-App (Zero-Dependency Vanilla JS).

## Starten & Hosting

- **Live-Demo (GitHub Pages):** `https://thiklpet-art.github.io/moo-picker/`
- **100 % offline / lokal:** Einfach [index.html](index.html) herunterladen und direkt im Browser öffnen (`file://`) oder auf einem eigenen bzw. schulischen EU-Webserver ablegen. Es sind kein Build-Schritt und keine externen Pakete erforderlich.

> **Hinweis zu GitHub Pages (DSGVO):** Auch über GitHub Pages verbleiben sämtliche Eingaben, Listen, der Verlauf und eigene Sounds lokal im Browser (`localStorage` / `IndexedDB`) und es werden keine Cookies oder Tracker gesetzt. Beim bloßen Aufruf der GitHub-Pages-URL erhält GitHub Inc. (USA) jedoch technisch bedingt die IP-Adresse (Server-Logfiles). Für den streng datensparsamen Schuleinsatz ohne US-Hoster einfach `index.html` lokal öffnen oder selbst hosten.

## Datenschutz & DSGVO-Konzept

- **Keine Cookies, kein Tracking, keine externen CDNs oder Webfonts** im Grundbetrieb.
- **100 % lokal:** Eingabelisten, Ziehungsverlauf und Einstellungen verbleiben ausschließlich lokal im Browser (`localStorage`), hochgeladene Audio-Dateien in `IndexedDB`.
- **Strenges Opt-in für Online-Soundsuche:** Standardmäßig deaktiviert. Erst nach ausdrücklicher Aktivierung werden Anfragen an die Wikimedia Commons API (`commons.wikimedia.org`) gesendet, um lizenzklare Audio-Dateien (CC0 / Gemeinfrei / CC-BY) zu suchen und optional lokal in `IndexedDB` zu übernehmen. Danach kann die Online-Suche sofort wieder deaktiviert werden.
- **Lokale Daten löschen:** Über den Button im Footer lassen sich sämtliche gespeicherten Daten (`localStorage` & `IndexedDB`) mit einem Klick entfernen.
- **Unterrichts-Hinweis:** Bei echten Schülerdaten möglichst Kürzel oder Nummern (z. B. `A1`, `B2` oder `1–25`) statt Klarnamen verwenden.

## Funktionen

### Zufallsgenerator-Kern
- **3 Modi:**
  1. **Zahlenbereich:** `Von`, `Bis` und `Schrittweite` (auch Dezimalschritte ohne Rundungsfehler).
  2. **Namen / Textliste:** Zeilenumbruch oder CSV-Paste (Komma/Semikolon), optionales Entfernen von Duplikaten.
  3. **Schnell-Presets:** Würfel (1–6), W20, Klasse 1–25, Münzwurf, Ja/Nein, Tischgruppen, Schultage, anonyme Kürzel (A1–D3).
- **Zufallszahlen-Qualität:** Verwendet `crypto.getRandomValues()` (Web Crypto API) mit Rejection Sampling gegen Modulo-Bias.
- **Ohne Zurücklegen:** Inklusive Anzeige der verbleibenden Einträge und Button **„Alle wieder einlegen“**.
- **Verlauf / Historie:** Zeitstempel, Kopieren in die Zwischenablage, lokaler CSV-Export (UTF-8 mit BOM für Excel).
- **Beamer- / Tafel-Modus:** Vergrößerte, kontrastreiche Bühnenansicht ohne Ablenkung.

### Audio-System (Muhen am Ende jedes Durchlaufs)
1. **Synthetisch (Web Audio API – Offline-Fallback):** Immer verfügbar, mehrere Kuhstimmen, automatischer Fallback bei fehlenden oder nicht unterstützten Audio-Dateien.
2. **Lokale Sound-Uploads (Empfohlen für echten Klang):** MP3, WAV oder OGG per Dateiauswahl oder Drag & Drop in `IndexedDB` speichern; mehrere Dateien als Zufalls-Pool kombinierbar.
3. **Online-Soundsuche (Opt-in, standardmäßig AUS):** Suche nach CC0-/Gemeinfrei- oder CC-BY-Dateien auf Wikimedia Commons mit direkter Übernahme in den lokalen Pool.

### Tastenkürzel
| Taste | Aktion |
| --- | --- |
| `Space` | Ziehen |
| `R` | Alle wieder einlegen (bei *Ohne Zurücklegen*) |
| `M` | Muhen an / aus |
| `F` | Beamer- / Vollbildmodus umschalten |

## Lizenz & Open-Source-Hinweis

Dieses Projekt nutzt ausschließlich **Zero-Dependency Vanilla HTML5, CSS3 und JavaScript** (Browser-Standard-APIs: Web Crypto API, Web Audio API, IndexedDB, localStorage) ohne eingebundene Drittanbieter-Bibliotheken und steht unter der **MIT-Lizenz** (siehe [LICENSE](LICENSE)).

Bei Nutzung der optionalen Online-Soundsuche (Wikimedia Commons) gelten für heruntergeladene Audio-Dateien die jeweils im Treffer ausgewiesenen Lizenzen (z. B. CC0 / Public Domain oder CC-BY mit Namensnennung).
