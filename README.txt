# FLOW PWA – Installation

## Dateien
Diese ZIP enthält die PWA. Lade den gesamten Ordner `flow_pwa` auf einen HTTPS-Host.

## Einfacher Weg: GitHub Pages
1. Melde dich bei GitHub an und erstelle ein neues Repository, z. B. `flow-focus`.
2. Lade alle Dateien und den `icons`-Ordner aus diesem Paket in das Repository hoch (nicht den ZIP-Ordner selbst).
3. Repository → **Settings** → **Pages**.
4. Unter **Build and deployment**: `Deploy from a branch`, Branch `main`, Ordner `/ (root)`, speichern.
5. Warte auf die Veröffentlichung. GitHub zeigt dir eine URL, z. B. `https://DEINNAME.github.io/flow-focus/`.

## Auf dem iPhone installieren
1. Öffne die veröffentlichte URL **in Safari**.
2. Tippe auf Teilen.
3. Wähle **Zum Home-Bildschirm**.
4. Falls verfügbar, aktiviere **Als Web-App öffnen**.
5. Tippe auf Hinzufügen.

FLOW startet danach über das Homescreen-Icon im eigenständigen App-Modus. Service Worker ermöglicht die Offline-Nutzung nach dem ersten erfolgreichen Laden.

## Daten
Aufgaben und Zeiten werden lokal im Browser-Speicher abgelegt. Sie werden nicht automatisch zwischen Geräten synchronisiert. Exportiere deine Daten gelegentlich über die Exportfunktion.
