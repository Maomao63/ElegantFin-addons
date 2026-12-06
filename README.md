# ElegantFin-addons

Selbst gehostete CSS-Dateien für das Jellyfin-Custom-CSS (über GitHub Pages).

| Datei | Inhalt |
|---|---|
| `elegantfin.css` | [ElegantFin](https://github.com/lscambo13/ElegantFin) von lscambo13, Stand v25.10.27 (Nightly), unverändert bis auf den Fußzeilentext |
| `heart.css` | Favoriten-Herz rot und ausgefüllt |
| `show-homebutton.css` | Home-Knopf in der Kopfzeile wieder anzeigen |
| `hide-forgotpassword.css` | Knopf "Passwort vergessen" ausblenden |

## Einbinden (Jellyfin → Dashboard → Allgemein → Custom CSS)

```css
@import url("https://maomao63.github.io/ElegantFin-addons/elegantfin.css?v=1");
@import url("https://maomao63.github.io/ElegantFin-addons/heart.css?v=1");
@import url("https://maomao63.github.io/ElegantFin-addons/show-homebutton.css?v=1");
@import url("https://maomao63.github.io/ElegantFin-addons/hide-forgotpassword.css?v=1");
```

Nach einer Änderung an einer Datei `?v=` hochzählen, damit Browser die neue Version laden.

## Lizenz

ElegantFin steht unter der GPL-2.0 (siehe `LICENSE`), Quelle: https://github.com/lscambo13/ElegantFin
