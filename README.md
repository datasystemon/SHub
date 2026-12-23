# Spielesammlung für GitHub Pages und iPad

Enthalten: HexaNova V61, Hearts 09, Heckmeck V14, Qwirkle 23, Skyjo 28. Die fünf Spiele wurden als HTML übernommen; hinzugefügt wurden lediglich Startseiten-Navigation und Web-App-Metadaten.

## Veröffentlichung auf GitHub Pages
1. Auf github.com ein Repository anlegen, z. B. `spielesammlung` (für öffentliche Pages möglichst **Public**).
2. **Den Inhalt dieser ZIP-Datei entpacken** und sämtliche Dateien und Ordner in das Stammverzeichnis des Repositorys hochladen. `index.html` muss direkt im Stammverzeichnis liegen, nicht in einem zusätzlichen ZIP-Ordner.
3. Repository: **Settings → Pages → Build and deployment → Deploy from a branch**.
4. Branch `main`, Ordner `/(root)` auswählen und **Save** klicken.
5. Die veröffentlichte Seite öffnen: `https://BENUTZERNAME.github.io/spielesammlung/` (Namen entsprechend ersetzen). Die Veröffentlichung kann einige Minuten dauern.

## iPad-Web-App installieren
1. Die veröffentlichte Adresse in **Safari** auf dem iPad öffnen.
2. Über **Teilen → Zum Home-Bildschirm** hinzufügen; wenn angeboten **Als Web-App öffnen** aktivieren.
3. Über das neue Symbol starten. Hoch- und Querformat richten sich nach dem jeweiligen Spiel.
4. Für Offline-Nutzung alle fünf Spiele bei bestehender Internetverbindung einmal öffnen und die Seite vollständig laden. Offline-Modus anschließend im Flugmodus prüfen.

## Aktualisieren
Geänderte HTML-Dateien mit gleichem Namen ersetzen. Nach Updates die Versionskennung `spielesammlung-v1` in `sw.js` auf `v2`, `v3` usw. erhöhen, damit der Offline-Cache erneuert wird. Bei hartnäckigem Cache die Web-App neu öffnen bzw. Website-Daten löschen.

## Hinweise
- GitHub Pages ist öffentlich erreichbar; keine privaten Daten oder Zugangsdaten hochladen.
- Service Worker funktionieren über HTTPS (GitHub Pages), nicht beim direkten Öffnen per `file://`.
- Keine Serverdatenbank und keine Synchronisation von Spielständen zwischen Geräten enthalten.
- Browser-/iPad-Funktionstest ist vor Veröffentlichung noch durchzuführen.
- Visual in this file was generated with Microsoft Copilot. (App-Icon)
