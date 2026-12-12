# Ember

Persönliche App für Rhetorik und Ausstrahlung. Der Inhalt ist mit einem Passwort verschlüsselt (AES-256). Ohne Passwort ist im Code nichts lesbar.

## Dateien
- `index.html` – die verschlüsselte App mit Passwort-Abfrage
- `manifest.webmanifest`, `sw.js`, `icon-*.png` – damit sie sich wie eine App installieren lässt und offline startet

## Aktualisieren
Neue Dateien hochladen und die alten ersetzen. Die installierte App holt sich das Update beim nächsten Öffnen.

## Gerät vergessen
Wenn „Auf diesem Gerät merken“ aktiv war und das Passwort wieder abgefragt werden soll: in den Browser-Einstellungen die Website-Daten dieser Seite löschen.
