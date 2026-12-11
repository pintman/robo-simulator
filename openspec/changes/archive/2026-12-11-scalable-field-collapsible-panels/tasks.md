# Tasks

Es gibt keine Test-Infrastruktur (eine einzelne HTML-Datei). Deshalb wird manuell im Browser geprüft, jeweils mit dem angegebenen Prüfschritt.

## 1. Canvas in CSS-Pixeln zeichnen (HiDPI)

- [x] 1.1 Feste Attribute `width`/`height` vom Canvas entfernen. Einen `ResizeObserver` ergänzen, der `cv.width/height = clientWidth/clientHeight × devicePixelRatio` setzt und danach `draw()` aufruft. Prüfen: In DevTools stimmen `cv.width` und `clientWidth × dpr` überein.
- [x] 1.2 `draw()` auf CSS-Pixel umstellen: `ctx.setTransform(dpr,0,0,dpr,0,0)`, `s = cssWidth / FIELD_W`, Rasterlinien und Texte mit den CSS-Maßen statt `cv.width/height`. Prüfen: Raster endet genau am Rand, Texte „Raster 10 cm“ und Robo-Namen sind gleich groß wie vorher und scharf.

## 2. Feld an den Viewport anpassen und Zoom

- [x] 2.1 CSS für das Canvas: `aspect-ratio:3/2`, Breite `calc(min(100%, (100dvh - var(--field-reserve)) * 1.5) * var(--zoom))`, davor ein Fallback mit `vh`, zentriert. Prüfen: Bei 1920×900 ist das Feld vollständig sichtbar, ohne zu scrollen. Bei Größenänderung des Fensters passt es sich an. Unter 900 px Breite ist es höchstens so breit wie die Karte.
- [x] 2.2 Zoom-Regler (30–100 %, mit Prozentanzeige) in der Überschriftzeile der Karte „Spielfeld“. Er setzt `--zoom` und speichert den Wert in `robosim.zoom`. Ohne gespeicherten Wert gilt 100 %. Prüfen: Bei 50 % hat das Feld die halbe Breite und Höhe. Nach dem Neuladen bleibt der Wert erhalten.
- [x] 2.3 Klick-Auswahl prüfen: Bei 40 % Zoom und schmalem Fenster wählt ein Klick auf einen Robo genau diesen aus, auch an verbundenen Rändern.

## 3. Einklappbare Karten

- [x] 3.1 Die globale CSS-Regel `details{…}` auf das mosquitto-Element einschränken (eigene Klasse). Prüfen: Die mosquitto-Hilfe sieht unverändert aus.
- [x] 3.2 Die Karten „Verbindung“, „Poti“, „Nachrichten“ und „Lokale Testbefehle“ in `<details class="card" open data-key>` mit `<summary><h2>` umbauen. CSS-Indikator ▸/▾ ergänzen, Standard-Marker ausblenden. Prüfen: Klick oder Enter/Leertaste auf die Überschrift klappt die Karte um, der Indikator wechselt, die Karte „Spielfeld“ ist nicht einklappbar.
- [x] 3.3 Statuspunkt und -text (`#dot`, `#statusTxt`) in die `<summary>` der Karte „Verbindung“ verschieben. Prüfen: Bei eingeklappter Karte zeigt die Überschrift „verbunden“, „getrennt“ oder den Fehlerstatus.
- [x] 3.4 Den Klappzustand über das `toggle`-Event in `robosim.collapsed.<key>` speichern und beim Laden wiederherstellen. Ohne gespeicherten Wert ist die Karte ausgeklappt. Prüfen: „Lokale Testbefehle“ einklappen, neu laden, die Karte ist noch eingeklappt. Bei leerem `localStorage` sind alle Karten offen.
- [x] 3.5 Prüfen, dass Funktionen eingeklappt weiterlaufen: Bei eingeklappter Verbindung, Poti und Nachrichten wird verbunden, der Poti sendet weiter und eintreffende Fahrbefehle erscheinen nach dem Ausklappen im Log.

## 4. Integration

- [x] 4.1 Gesamtcheck im Hell- und Dunkelmodus, bei 1080p und in schmaler Ansicht (< 900 px): Layout, Feldgröße, Zoom und Einklappen funktionieren zusammen, keine Konsolenfehler.
