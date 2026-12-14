---
planId: 2026-12-14-sd-karte-aus-dem-browser
revision: 2
spec: null
teamSync: false
status: Entwurf, abgestimmt am 14.12.2026, nichts gebaut
---

# SD-Karte aus dem Browser: Entwurf

**Ziel:** Wer die Seite im Browser benutzt (eigener Rechner, Docker-Container, später gehostet), kann den Inhalt
seiner SD-Karte vom eigenen Rechner in den Emulator geben: Ordner wählen oder Dateien hineinziehen, die Karte
verhält sich für die Firmware wie eine eingelegte Karte. Die Dateien liegen dabei nur im Browser. Auf dem Rechner
des Dienstes entsteht keine Kopie, nichts wird irgendwohin geschickt, und im Repository landet weiterhin keine
Korg-Datei.

## Entscheidungen (14.12.2026)

1. **Speicher:** zuerst OPFS (`navigator.storage.getDirectory()`), IndexedDB als Rückfall. Die Karte übersteht ein
   Neuladen.
2. **Keine Serverkopie:** die eingelegte Karte ist ein Abbild im Arbeitsspeicher des Dienstes. Der Kartenordner
   `~/.gelumpe/sd/card` (im Container `/SD`) bleibt unberührt.
3. **Umfang der ersten Fassung:** `e2sSample.all` und die Patterns unter `KORG/<Ordner>/`, sonst nichts. Keine
   WAVs, keine `settings.a.bin`, kein beliebiger Baum.

## Ausgangslage (Stand 1.4.11, im Code gelesen)

- **Die Karte ist ein Ordner des Dienstes.** `~/.gelumpe/sd/card`, anderer Ort über `GELUMPE_SD_DIR` oder
  `--sd-dir`; im Container `GELUMPE_SD_DIR=/SD` (`Dockerfile`), gemountet als `./SD`. `POST /sd/insert` kopiert
  den Ordner in ein FAT32-Abbild von 1 GiB im Speicher, schützt den Ordner schreibgeschützt und spiegelt
  Änderungen der Firmware eine Sekunde nach dem letzten Schreiben zurück (`tools/emu/cardstore.py`,
  `docs/emulator.md`).
- **Herein kommt heute nur, was auf diesem Rechner liegt.** Dateimanager über `POST /sd/open`, in der App der
  Ordnerdialog (`src-tauri/src/card.rs`), in Chrome und Edge `showDirectoryPicker` für Blechys Kartenprüfung
  (`site/app/card-access.mjs`). In Safari und Firefox liest Blechy nur (`webkitdirectory`).
- **Einzelne Dateien gehen schon durch die Seite.** `POST /firmware` (VSB), `POST /flash` (Flash-Abbild),
  `POST /check`, `POST /sd/system` (eine VSB als `SYSTEM.VSB` auf die Karte, für die Update-Probe). Der gewählte
  VSB liegt schon jetzt im Browser (`keep` in `site/app/emulator.mjs`) und übersteht ein Neuladen. Das ist der
  Weg, den die Karte nachmacht.
- **Was fehlt:** Samples und Patterns aus dem Browser, und eine Karte, die nur im Browser existiert.

## Was "nur im Browser" heißt

1. **Kein fremder Weg.** Die Bytes gehen höchstens an den Emulator-Dienst auf demselben Rechner (wie `/firmware`
   heute), nie an einen fremden Dienst, und der Dienst schreibt sie nicht auf die Platte.
2. **Kein Kartenordner.** Die eingelegte Karte ist ein Abbild im Arbeitsspeicher. `~/.gelumpe/sd/card` bleibt
   unberührt, auch beim Ziehen und beim Beenden. Wer die Dateien behalten will, lädt sie aus dem Browser herunter.
3. **Der Browser ist der Speicher.** Nach einem Neuladen ist die Karte noch da, bis die Person sie löscht.
   "Website-Daten löschen" nimmt sie mit, wie den gemerkten VSB.

Der Dienst sieht die Dateien weiterhin im RAM, aber nichts bleibt liegen. Das ist der Unterschied zum heutigen
Ordner, nicht ein anderer Vertrauenskreis.

## Phase 1: Karte lesen und im Browser halten (nur Seite)

- Neues Modul `src/browser-card.mjs` (läuft im Browser, kein `node:`): aus einem gewählten Ordner oder aus einer
  Dateiliste dieselbe Sicht wie `clone_folder`: Pfad, Größe, Zeit. Filter wie dort (versteckte Dateien,
  `Thumbs.db`, `desktop.ini`, Verknüpfungen, Dateien über 4 GiB), Namen für FAT angepasst (`_fat_name`).
- **Zugeschnitten:** aufgenommen werden nur `KORG/<Ordner>/Sample/e2sSample.all` und die Pattern-Dateien, die die
  Firmware und die App kennen (`KORG/<Ordner>/`, Endungen `.e2sallpat`, `.e2spat`, `.e2pat`). Alles andere wird
  gezählt und abgelehnt, nicht kopiert; die Seite nennt die Zahl.
- Speicher: OPFS über `navigator.storage.getDirectory()` unter einem festen Ordner, dazu ein Manifest
  (`card.json`: Pfad, Größe, Zeit, Quelle). Fehlt OPFS, gehen die Bytes in eine IndexedDB-Ablage mit demselben
  Manifest. Vor dem Schreiben `navigator.storage.estimate()` prüfen.
- Quelle wählbar: Ordnerfreigabe (Chrome, Edge), `<input webkitdirectory>` (überall), Ziehen eines Ordners oder
  der zwei Dateien auf das Panel. Nach einem Neuladen ist die Freigabe erneut zu erlauben, die Kopie im Browser
  nicht; die Seite sagt den Unterschied.
- Bedienung: Liste mit Dateiname, Größe und Zeit, "Karte löschen", "als ZIP herunterladen". Kein stilles
  Aufräumen, keine Warnung ohne Knopf.

## Phase 2: Dienst nimmt die Karte ohne Ordner

- Neue Routen, Vorschlag `POST /sd/from-browser` (Manifest plus Inhalt in einem Zug, Längenangabe je Datei) und
  `POST /sd/from-browser/file` (eine Datei nach der anderen, für eine große `e2sSample.all`). Beides nur mit
  Schlüssel und Herkunft wie die übrigen Routen.
- `CardStore` bekommt eine zweite Bauart: `insert_from_browser(files)` legt dasselbe FAT32-Abbild an, aber ohne
  `_protect` und ohne `_mirror` in den Ordner. `card_folder()` bleibt die Quelle für den Ordnernamen; fehlt er,
  legt die Seite ihn an.
- `GET /sd` bekommt ein Feld `source: "browser" | "folder"`. Die Statuszeile der Seite nennt es.
- Ziehen: das Abbild fällt weg. Was die Firmware geschrieben hat, meldet der Dienst beim Ziehen als Unterschied
  an die Seite, die es in den Browser-Speicher übernimmt: Liste der geänderten und neuen Dateien mit Bytes in
  Stücken. Ein ZIP-Download ist der Rückfall, wenn ein Browser die Stücke nicht annimmt.
- Grenzen wie heute: 1 GiB Karte, Dateien bis 4 GiB, Namen wie `_fat_name`. Zu groß heißt abgelehnt mit Grund,
  kein halb eingelegtes Abbild. Ein zweiter Upload ersetzt die Karte, ein Wechsel zwischen Ordner und Browser
  zieht die alte vorher.
- Bei `source: "browser"` lehnt der Dienst `POST /sd/open` ab (es gibt keinen Ordner zu zeigen) und sagt das in
  der Antwort.

## Phase 3: Seite, Texte, Docs

- Panel im Bereich Emulator neben dem bestehenden Schalter (`site/app/sdcard.mjs`): Knopf "Karte von deinem
  Computer", Zustand (eingelegt, Firmware schreibt, Fehler), Quelle in der Statuszeile, "Karte löschen" und
  "herunterladen".
- Elf Sprachen (`site/app/i18n-*.mjs`), `test/i18n.test.mjs` verlangt sie vollständig.
- Texte: was der Browser speichert, dass nichts hochgeladen wird, was "Website-Daten löschen" bedeutet, dass ein
  Wechsel die alte Karte zieht.
- Docs: Abschnitt in `docs/emulator.md` (Routen, Speicher, Unterschied zum Ordner), Satz in `README` und
  `README.en.md` bei der Docker-Nutzung. Kein neues Design-System-Muster: `ui-dropzone`, `ui-switch`, `ui-list`
  reichen (`DESIGN.md`).

## Tests

- `test/browser-card.test.mjs`: Filter (nur `e2sSample.all` und Patterns), FAT-Namen, Pfadprüfung, Manifest,
  Größenprüfung; ohne Browser, mit Attrappen wie in `test/sdcard.test.mjs`.
- `tools/emu/test_server.py`: neue Routen mit Schlüssel, ohne Schlüssel 401, falscher Körper 400, zu große Karte
  413, `GET /sd` meldet `source`, `POST /sd/open` bei Browser-Karte abgelehnt, und: im Kartenordner ist nach dem
  Einlegen nichts Neues.
- `test/emulator-card.test.mjs` oder eigener Fall: Firmware startet von einer Karte, die über HTTP kam, EXPORT
  ALL PATTERN landet im Browser-Abbild, `~/.gelumpe/sd/card` ist danach bytegleich zu vorher.
- `test/e2e/support/emulator-suite.mjs`: Panel mit `fakeService`, Ordnerwahl über den Attrappen-Speicher, Ziehen,
  zu große Karte, Wechsel Ordner zu Browser.
- Keine Korg-Daten: Testkarten aus `test/helpers.mjs` und `tools/emu/sampleset.py`, wie bisher.

## Risiken

- **Speicher im Browser ist nicht unbegrenzt.** Chrome räumt Website-Daten bei Platzmangel weg. Die Seite muss vor
  dem Einlegen prüfen und sagen, wenn die Karte nicht mehr vollständig ist.
- **Zwei Kartenquellen** (Ordner und Browser) dürfen sich nicht überschreiben; der Zustand "eingelegt" gehört zu
  genau einer Quelle, ein Wechsel zieht die alte Karte.
- **Der Container** hat kein Fenster für den Dateimanager; die Browser-Karte ist dort der einzige Weg, eigene
  Samples und Patterns hineinzubekommen. Das ist der eigentliche Gewinn.
- **Nur zwei Dateiarten** heißt: Wer eine ganze Karte erwartet, findet den Rest nicht. Die Seite sagt das beim
  Hochladen und nennt den Weg über den Kartenordner für alles andere.

## Offen

- Der zweite Weg aus dem Emulator in den Browser (Stücke beim Ziehen) braucht eine Grenze je Antwort; die
  endgültige Größe legt der erste Test fest, der an einer vollen `e2sSample.all` scheitert.
- Ob die App (Tauri) dasselbe Panel zeigt und zusätzlich ihren Ordnerdialog anbietet, ist nicht entschieden; für
  die Seite ändert die Antwort nichts.
