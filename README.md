# ElegantFin-addons

Selbst gehostete CSS-Dateien für das Jellyfin-Custom-CSS (über GitHub Pages).

| Datei | Inhalt |
|---|---|
| `elegantfin.css` | [ElegantFin](https://github.com/lscambo13/ElegantFin) von lscambo13, Stand v25.10.27 (Nightly), unverändert bis auf den Fußzeilentext |
| `heart.css` | Favoriten-Herz rot und ausgefüllt |
| `show-homebutton.css` | Home-Knopf in der Kopfzeile wieder anzeigen |
| `hide-forgotpassword.css` | Knopf "Passwort vergessen" ausblenden |
| `black.css` | Schwarzer statt bläulicher Hintergrund, Leisten und Rahmen neutral grau |
| `glossy.css` | "Black Glossy" im Stil von theme.park "Dark": grauer Verlauf mit dezentem Glanz und leichter Marmorierung, durchsichtige Kopfzeile, glänzende Reiter-Knöpfe (nach `black.css` einbinden) |
| `login.css` + `login-bg.jpg` | Login-Seite mit eigenem Hintergrund (Manga-/Kino-Collage, cyan/lila, KI-generiert), Anmeldekasten als dunkles Glas |
| `square-posters.css` | Eckige Poster/Karten statt abgerundeter Kanten (Buttons und runde Darsteller-Fotos bleiben), auch in der Merkliste (Watchlist-Plugin) mit Postergröße wie auf der Startseite |

## Einbinden (Jellyfin → Dashboard → Allgemein → Custom CSS)

```css
@import url("https://maomao63.github.io/ElegantFin-addons/elegantfin.css?v=1");
@import url("https://maomao63.github.io/ElegantFin-addons/heart.css?v=1");
@import url("https://maomao63.github.io/ElegantFin-addons/show-homebutton.css?v=1");
@import url("https://maomao63.github.io/ElegantFin-addons/hide-forgotpassword.css?v=1");
@import url("https://maomao63.github.io/ElegantFin-addons/square-posters.css?v=1");
@import url("https://maomao63.github.io/ElegantFin-addons/black.css?v=1");
@import url("https://maomao63.github.io/ElegantFin-addons/glossy.css?v=1");
@import url("https://maomao63.github.io/ElegantFin-addons/login.css?v=1");
```

Nach einer Änderung an einer Datei `?v=` hochzählen, damit Browser die neue Version laden.

## Lizenz

ElegantFin steht unter der GPL-2.0 (siehe `LICENSE`), Quelle: https://github.com/lscambo13/ElegantFin

## Silo
`silo-login-bg.webp`: dasselbe Login-Hintergrundbild fuer Silo (Einstellungen -> Anmeldehintergrund), auf 2560x1440 hochskaliert, die Abdunklung aus `login.css` ist ins Bild eingerechnet (Silo erlaubt kein eigenes CSS).
