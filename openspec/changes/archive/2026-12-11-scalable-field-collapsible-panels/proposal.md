# Proposal

## Why

Das Spielfeld-Canvas nimmt immer die volle Spaltenbreite ein (`width:100%`, Seitenverhältnis 3:2). Auf großen Bildschirmen wird es dadurch höher als das Fenster, und man muss scrollen, um Feld, Motoranzeige und Steuerung gleichzeitig zu sehen. Die Karten in der rechten Spalte und die lokalen Testbefehle belegen außerdem dauerhaft Platz, auch wenn man sie gerade nicht braucht.

## What Changes

- Das Spielfeld passt sich automatisch an die verfügbare Breite **und** die Fensterhöhe an und behält dabei das Seitenverhältnis 3:2.
- Ein Zoom-Regler verkleinert das Feld zusätzlich (z. B. 30–100 % der automatisch ermittelten Größe). Der Wert wird in `localStorage` gespeichert.
- Die Karten „Verbindung“, „Poti“, „Nachrichten“ und „Lokale Testbefehle“ lassen sich ein- und ausklappen. Der Zustand jeder Karte wird in `localStorage` gespeichert.
- Auch eingeklappt zeigt die Karte „Verbindung“ in der Kopfzeile den Verbindungsstatus (Punkt plus Text).
- Klick-Auswahl der Robos auf dem Feld und die Zeichnung bleiben bei jeder Größe korrekt.

## Capabilities

### New Capabilities
- `field-display`: Darstellung des Spielfelds, also Größenanpassung an den Viewport, Zoom und Klick-Koordinaten.
- `panel-layout`: Ein- und Ausklappen der Bedienkarten und Speichern ihres Zustands.

### Modified Capabilities
- keine

## Impact

- Nur `index.html` ist betroffen: CSS, Markup der Karten und JS für Größe, Zoom und den Klappzustand.
- Keine Änderungen an MQTT-Topics, Fahrbefehl-Auswertung oder Kinematik.
- Es werden neue `localStorage`-Schlüssel eingeführt (`robosim.zoom`, `robosim.collapsed.*`).
