# Design

## Context

Die ganze App steckt in einer einzigen `index.html` (inline CSS und JS, kein Build). So funktioniert die Darstellung des Spielfelds heute:

- Das Canvas hat fest `width="900" height="600"` und wird per CSS mit `width:100%` gestreckt. Die Höhe ergibt sich aus dem Seitenverhältnis, eine Begrenzung nach oben gibt es nicht.
- `draw()` rechnet mit `s = cv.width / FIELD_W` und Schriftgrößen in Canvas-Pixeln. Ein `devicePixelRatio` wird nicht berücksichtigt.
- Der Klick-Handler rechnet über `getBoundingClientRect()` auf Feldkoordinaten um und ist damit bereits unabhängig von der Größe.
- Die Karten sind `div.card` mit `h2`. Die Regel `details{…}` gilt global für das vorhandene mosquitto-`<details>`.

## Goals / Non-Goals

**Goals:**
- Feldgröße per CSS steuern. JS passt nur die Pixel-Auflösung des Canvas an.
- Möglichst wenig neuer Code, keine neuen Abhängigkeiten.

**Non-Goals:**
- Kein Pan oder Mausrad-Zoom innerhalb des Feldes.
- Kein Zoom über 100 % der automatisch ermittelten Größe.
- Kein Umbau des Zwei-Spalten-Layouts und keine verschiebbaren Karten.

## Decisions

### 1. Feldgröße per CSS, Zoom als Custom Property
Das Canvas bekommt `aspect-ratio:3/2` und
`width: calc(min(100%, (100dvh - var(--field-reserve)) * 1.5) * var(--zoom))`.
`--field-reserve` (≈ 240 px) deckt Header, Kartenüberschrift und die Bedienzeilen unter dem Feld ab. Der Zoom-Regler setzt `--zoom` (0.3–1) und speichert den Wert unter `robosim.zoom`.
- *Alternative*: Größe komplett in JS aus `innerHeight` minus gemessener Elemente berechnen. Das ist genauer, braucht aber mehr Code und mehr Resize-Logik. Die CSS-Lösung reicht, weil der Zoom-Regler Ungenauigkeiten ausgleicht.

### 2. Canvas-Auflösung über ResizeObserver und devicePixelRatio
Ein `ResizeObserver` auf dem Canvas setzt `cv.width/height = clientSize × devicePixelRatio`. `draw()` arbeitet dann in CSS-Pixeln: `ctx.setTransform(dpr,0,0,dpr,0,0)` und `s = cssWidth / FIELD_W`. Dadurch bleiben Schrift- und Linienstärken bei jeder Größe gleich groß, und die Darstellung bleibt auf HiDPI-Bildschirmen scharf. Alle Stellen in `draw()`, die `cv.width/height` direkt verwenden (Rasterlinien, Texte), werden auf die CSS-Maße umgestellt.
- *Alternative*: Feste Auflösung 900×600 beibehalten. Das wird bei kleinem Zoom unnötig teuer und bei großem Feld unscharf, und Texte würden mitskaliert.

### 3. Einklappen über natives `<details>`/`<summary>`
Die vier Karten werden zu `<details class="card" open data-key="…">`, deren `<summary>` das `h2` enthält. Damit funktioniert die Tastaturbedienung (Enter/Leertaste) ohne zusätzlichen Code, und das `toggle`-Event speichert den Zustand unter `robosim.collapsed.<key>`. Der Indikator ▸/▾ entsteht per CSS (`summary::before`, abhängig von `[open]`), der Standard-Marker wird ausgeblendet. Die bestehende globale `details`-Regel wird auf das mosquitto-Element eingeschränkt (eigene Klasse), damit sie nicht auf die Karten wirkt.
- *Alternative*: `h2` als Button mit `aria-expanded` und eigener Logik. Das ist mehr Code und bringt keinen Vorteil.

### 4. Verbindungsstatus in der Summary
Statuspunkt und Statustext (`#dot`, `#statusTxt`) wandern in die `<summary>` der Karte „Verbindung“. Damit sind sie ein- und ausgeklappt sichtbar, ohne dass der Status doppelt gepflegt werden muss. Der Verbinden-Button bleibt im Karteninhalt.

### 5. Zoom-Regler-Position
Der Regler sitzt in der Überschriftzeile der Karte „Spielfeld“, rechts neben „Spielfeld“, und zeigt den Prozentwert an. So ist er immer sichtbar, ohne Platz unter dem Feld zu belegen.

## Risks / Trade-offs

- [Fester Wert für `--field-reserve` passt nicht zu jeder Schriftgröße oder Fensterbreite, sodass das Feld leicht über die Fensterhöhe hinausragen kann] → Zoom-Regler gleicht das aus. Der Wert wird so gewählt, dass bei Standard-Schrift auf 1080p nicht gescrollt werden muss.
- [`dvh` wird von sehr alten Browsern nicht unterstützt] → Davor eine Fallback-Deklaration mit `vh` setzen.
- [Ein ResizeObserver-Callback mitten im Frame kann kurzes Flackern verursachen] → Im Callback sofort `draw()` aufrufen.
- [Die Summary fängt Klicks ab, sodass ein Klick in der Überschrift der Karte „Verbindung“ die Karte umschaltet] → Gewollt. Statuselemente sind nicht interaktiv.
