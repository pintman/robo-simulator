# panel-layout Specification

## Purpose

Legt fest, wie sich die Bedienkarten des Simulators ein- und ausklappen lassen, damit nur die gerade benötigten Elemente Platz belegen.

## Requirements

### Requirement: Bedienkarten sind einklappbar
Die Karten „Verbindung“, „Poti (current_speed)“, „Nachrichten“ und „Lokale Testbefehle“ MUST sich per Klick auf ihre Überschrift ein- und ausklappen lassen. Eingeklappt ist nur die Überschriftzeile sichtbar. Die Karte „Spielfeld“ MUST nicht einklappbar sein.

#### Scenario: Karte einklappen
- **WHEN** der Nutzer auf die Überschrift „Nachrichten“ klickt, während die Karte ausgeklappt ist
- **THEN** wird der Karteninhalt ausgeblendet und nur die Überschrift bleibt sichtbar

#### Scenario: Karte ausklappen
- **WHEN** der Nutzer auf die Überschrift einer eingeklappten Karte klickt
- **THEN** wird der Karteninhalt wieder angezeigt

#### Scenario: Tastaturbedienung
- **WHEN** der Fokus auf der Überschrift einer Karte liegt und der Nutzer Enter oder Leertaste drückt
- **THEN** wechselt die Karte zwischen ein- und ausgeklappt

### Requirement: Klappzustand ist erkennbar
Jede einklappbare Überschrift MUST einen Indikator zeigen (z. B. ▸ eingeklappt, ▾ ausgeklappt), der zum aktuellen Zustand passt.

#### Scenario: Indikator wechselt
- **WHEN** eine Karte eingeklappt wird
- **THEN** zeigt ihr Indikator den eingeklappten Zustand

### Requirement: Klappzustand wird gespeichert
Der Zustand jeder einklappbaren Karte MUST in `localStorage` gespeichert und beim Laden der Seite wiederhergestellt werden. Ohne gespeicherten Zustand MUST jede Karte ausgeklappt sein.

#### Scenario: Zustand nach Neuladen
- **WHEN** der Nutzer „Lokale Testbefehle“ einklappt und die Seite neu lädt
- **THEN** ist „Lokale Testbefehle“ eingeklappt und alle anderen Karten behalten ihren gespeicherten Zustand

#### Scenario: Erster Aufruf
- **WHEN** die Seite ohne gespeicherte Klappzustände geladen wird
- **THEN** sind alle Karten ausgeklappt

### Requirement: Verbindungsstatus bleibt sichtbar
Ist die Karte „Verbindung“ eingeklappt, MUST ihre Überschriftzeile den aktuellen Verbindungsstatus zeigen (Statuspunkt und Text).

#### Scenario: Statuswechsel bei eingeklappter Karte
- **WHEN** die Karte „Verbindung“ eingeklappt ist und die Verbindung abbricht
- **THEN** zeigt die Überschriftzeile den Fehlerstatus

### Requirement: Funktionen laufen eingeklappt weiter
Das Einklappen einer Karte MUST ihre Funktion unverändert lassen: Die MQTT-Verbindung bleibt bestehen, Poti-Werte werden weiter gesendet und Log-Einträge werden weiter erfasst.

#### Scenario: Log bei eingeklappter Karte
- **WHEN** die Karte „Nachrichten“ eingeklappt ist und ein Fahrbefehl eintrifft
- **THEN** erscheint der Eintrag im Log, sobald die Karte wieder ausgeklappt wird
