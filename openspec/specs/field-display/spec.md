# field-display Specification

## Purpose

Legt fest, wie das Spielfeld auf dem Bildschirm dargestellt wird: Es passt sich an Fenstergröße und Zoom an und Klicks werden korrekt auf Feldkoordinaten abgebildet.

## Requirements

### Requirement: Spielfeld passt sich an den Viewport an
Das Spielfeld MUST vollständig in die verfügbare Breite seiner Karte und in die Fensterhöhe passen. Das Seitenverhältnis von 3:2 (300 × 200 cm) MUST erhalten bleiben. Bei 100 % Zoom MUST das Spielfeld ohne vertikales Scrollen der Seite sichtbar sein, solange das Fenster mindestens 500 px hoch ist.

#### Scenario: Breites, niedriges Fenster
- **WHEN** das Fenster 1920 × 900 px groß ist
- **THEN** ist die Höhe des Spielfelds durch die Fensterhöhe begrenzt
- **AND** das Spielfeld ist vollständig sichtbar, ohne die Seite zu scrollen

#### Scenario: Fenstergröße ändert sich
- **WHEN** der Nutzer die Größe des Browserfensters ändert
- **THEN** passt sich das Spielfeld ohne Neuladen der Seite an
- **AND** das Seitenverhältnis bleibt 3:2

#### Scenario: Schmales Fenster
- **WHEN** das Fenster schmaler als 900 px ist (einspaltiges Layout)
- **THEN** ist die Breite des Spielfelds höchstens so groß wie die Kartenbreite

### Requirement: Zoom-Regler für das Spielfeld
Ein Regler MUST die Größe des Spielfelds stufenlos zwischen 30 % und 100 % der automatisch ermittelten Größe einstellen. Der eingestellte Wert MUST in `localStorage` gespeichert und beim Laden der Seite wiederhergestellt werden. Fehlt ein gespeicherter Wert, MUST 100 % gelten.

#### Scenario: Verkleinern
- **WHEN** der Nutzer den Zoom-Regler auf 50 % stellt
- **THEN** ist das Spielfeld halb so breit und halb so hoch wie bei 100 %

#### Scenario: Wert bleibt erhalten
- **WHEN** der Nutzer 60 % einstellt und die Seite neu lädt
- **THEN** steht der Regler auf 60 % und das Spielfeld wird entsprechend dargestellt

### Requirement: Darstellung bleibt bei jeder Größe scharf und korrekt
Raster, Spuren, Robos und Namen MUST bei jeder Darstellungsgröße maßstabsgetreu gezeichnet werden. Auf Bildschirmen mit hoher Pixeldichte MUST die Zeichnung scharf bleiben.

#### Scenario: Kleine Darstellung
- **WHEN** das Spielfeld auf 30 % verkleinert ist
- **THEN** liegen Robos und Spuren an denselben relativen Positionen wie bei 100 %

### Requirement: Klick-Auswahl funktioniert bei jeder Größe
Ein Klick auf einen Robo MUST diesen Robo unabhängig von Fenstergröße und Zoom auswählen.

#### Scenario: Auswahl bei verkleinertem Feld
- **WHEN** das Spielfeld auf 40 % verkleinert ist und der Nutzer auf einen Robo klickt
- **THEN** wird dieser Robo zum ausgewählten Robo
