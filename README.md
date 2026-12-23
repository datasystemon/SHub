# SHub für GitHub Pages und iPad

Enthalten: HexaNova V61, Hearts 09, Sternenjagd V14, Formenreihen 23, Kartentausch 28. Die fünf Spiele wurden als HTML übernommen und drei Titel umbenannt; hinzugefügt wurden lediglich Startseiten-Navigation und Web-App-Metadaten.

## Veröffentlichung auf GitHub Pages
1. Auf github.com ein Repository anlegen, z. B. `SHub` (für öffentliche Pages möglichst **Public**).
2. **Den Inhalt dieser ZIP-Datei entpacken** und sämtliche Dateien und Ordner in das Stammverzeichnis des Repositorys hochladen. `index.html` muss direkt im Stammverzeichnis liegen, nicht in einem zusätzlichen ZIP-Ordner.
3. Repository: **Settings → Pages → Build and deployment → Deploy from a branch**.
4. Branch `main`, Ordner `/(root)` auswählen und **Save** klicken.
5. Die veröffentlichte Seite öffnen: `https://BENUTZERNAME.github.io/SHub/` (Namen entsprechend ersetzen). Die Veröffentlichung kann einige Minuten dauern.

## iPad-Web-App installieren
1. Die veröffentlichte Adresse in **Safari** auf dem iPad öffnen.
2. Über **Teilen → Zum Home-Bildschirm** hinzufügen; wenn angeboten **Als Web-App öffnen** aktivieren.
3. Über das neue Symbol starten. Hoch- und Querformat richten sich nach dem jeweiligen Spiel.
4. Für Offline-Nutzung alle fünf Spiele bei bestehender Internetverbindung einmal öffnen und die Seite vollständig laden. Offline-Modus anschließend im Flugmodus prüfen.

## Aktualisieren
Geänderte HTML-Dateien mit gleichem Namen ersetzen. Nach Updates die Versionskennung `SHub-v2` in `sw.js` auf `v2`, `v3` usw. erhöhen, damit der Offline-Cache erneuert wird. Bei hartnäckigem Cache die Web-App neu öffnen bzw. Website-Daten löschen.

## Hinweise
- GitHub Pages ist öffentlich erreichbar; keine privaten Daten oder Zugangsdaten hochladen.
- Service Worker funktionieren über HTTPS (GitHub Pages), nicht beim direkten Öffnen per `file://`.
- Keine Serverdatenbank und keine Synchronisation von Spielständen zwischen Geräten enthalten.
- Browser-/iPad-Funktionstest ist vor Veröffentlichung noch durchzuführen.
- Visual in this file was generated with Microsoft Copilot. (App-Icon)

## Datenschutz und Schutzrechte
`datenschutz.html` ist ein technischer Musterhinweis. Vor Veröffentlichung Verantwortlichen und Kontakt ergänzen sowie rechtliche Pflichten prüfen. Umbenennung allein klärt keine Rechte an Spielgestaltung oder Regeln.

## Zugangscode und Suchmaschinen
Der Standardcode für die Spielauswahl lautet `SHub2026!`. Zum Ändern in `index.html` den Wert von `const CODE=` ändern und in `sw.js` die Cachekennung erhöhen. Nach einmaliger Eingabe wird die Freigabe im Browser per `localStorage` gespeichert. Zum Zurücksetzen Website-Daten löschen. **Achtung:** Dies ist nur eine Bedienhürde: Der Code ist öffentlich im Quelltext und Spiel-HTML-Dateien sind direkt aufrufbar.
Alle HTML-Seiten enthalten `noindex, nofollow`; dies ist kein Zugriffsschutz und Suchmaschinen können Anweisungen ignorieren. Bei GitHub Pages unter einem Repository-Pfad wirkt eine `robots.txt` im Projektordner nicht als hostweite robots.txt.
Repositoryname: `SHub`, URL: `https://BENUTZERNAME.github.io/SHub/`. Nach Umbenennung alte Pages-Links aktualisieren.
