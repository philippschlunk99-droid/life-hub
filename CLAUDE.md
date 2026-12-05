# Life Hub – Notizen für Claude

Philipp ist kein Entwickler: auf Deutsch antworten, einfach und kurz erklären. Er will nichts selbst klicken, nur bestätigen.

## Aufbau (wie der Creator Hub)
- `docs/index.html` – die ganze App in einer Datei (Router `go`/`paint`). GitHub Pages zeigt den Ordner `docs/`.
- `docs/sw.js` – Offline-Kopie (zuerst Internet). Bei größeren Änderungen `CACHE`-Namen hochzählen.
- `apps-script/Code.gs` – Datenspeicher in Philipps Google-Konto (Projekt „Life Hub“). Aktionen per `doPost`: hubLaden, hubSpeichern, hubLoeschen, hubMehrere. Prüft den Schlüssel `API_KEY` (Skripteigenschaft).
- Automatiken: `morgenMail` (täglich ca. 7 Uhr), `wochenBackup` (sonntags 3 Uhr, 8 Kopien).
- Nach Änderungen an Code.gs: im Apps-Script-Editor einfügen, speichern, Bereitstellen > Bereitstellungen verwalten > Bearbeiten > Neue Version. Die Web-App-Adresse bleibt gleich.

## Regeln
- Repo ist öffentlich! Nie Schlüssel, Verbindungs-Code, Web-App-URL, Tabellen-ID, Mailadressen, Backup-Daten oder echte Beträge committen.
- Keine Passwörter, Steuer-ID oder Kontonummern im Hub speichern, nur wo sie liegen.
- Nichts löschen ohne Philipps Ja.
