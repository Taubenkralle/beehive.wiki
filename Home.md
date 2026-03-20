# Beehive — Wiki

**Beehive** ist ein biologisch realistischer 2D-Bienenvolk-Simulator, geschrieben in C mit raylib.

Die Simulation modelliert ein lebendiges Bienenvolk mit echten Mechanismen: Bienenentwicklung, Aufgabenverteilung, Ressourcenwirtschaft, Thermoregulation, Pheromonkommunikation und Wetter.

---

## Wiki-Seiten

| Seite | Inhalt |
|-------|--------|
| [Bienen-Lebenszyklus](Bienen-Lebenszyklus) | Ei → Larve → Puppe → Adult, Entwicklungszeiten |
| [Rollen & Aufgaben](Rollen-und-Aufgaben) | Alle 12 Arbeiterinnen-Rollen, das Auftragssystem |
| [Ressourcen](Ressourcen) | Honig, Nektar, Pollen, Wachs, Wasser — wie sie fließen |
| [Brutpflege & Thermoregulation](Brutpflege) | 35 °C im Brutnest halten |
| [Pheromon-System](Pheromon-System) | Alarm, Spur, Nasonov — wie Bienen kommunizieren |
| [Außenwelt & Wetter](Aussenwelt) | Trachtquellen, Tag-Nacht-Rhythmus, Wetter |
| [Standorte & Garten-View](Standorte) | Stadtdach, Wald — Honig-Diebe, Mind Control Points |
| [Navigation & Pathfinding](Navigation) | Flowfield-BFS — tausende Bienen, kein Ruckeln |
| [Speichersystem](Speichersystem) | Spielstand speichern und laden (F5 / F9) |
| [Architektur](Architektur) | Code-Struktur, Module, Datenfluss |

---

## Zwei Ansichten

Das Spiel hat zwei Kameraperspektiven, zwischen denen mit **TAB** gewechselt wird:

### Stock-Ansicht (Querschnitt)
Innenleben des Bienenstocks — Wabenzellen, arbeitende Bienen, die Königin in der Mitte.
Zeigt: Zellinhalte, Bienenpositionen, Volksdaten (Honig, Pollen, Temperatur, Brut).

### Garten-Ansicht (Außenwelt)
Die Umgebung des Stocks. Wie sie aussieht hängt vom gewählten **Standort** ab — ein Berliner Hochhausdach oder ein tiefer Wald sind die ersten beiden. Sammlerinnen verschwinden am Bildrand und kommen mit Ressourcen zurück; was draußen passiert, bleibt unsichtbar.

Der Standort wird einmal beim Start des Spiels gewählt. Er bestimmt das visuelle Thema, den Honig-Dieb und später den Shop.

---

## Spielstart — Standort-Auswahl

Beim ersten Start erscheint ein Auswahlscreen mit je einer Karte pro Standort. Mit `←` / `→` navigieren, mit `ENTER` bestätigen. Ist ein Spielstand vorhanden, wird er direkt geladen und die Auswahl übersprungen — der gespeicherte Standort bleibt erhalten.

---

## Steuerung

| Taste | Aktion |
|-------|--------|
| TAB | Zwischen Stock- und Garten-Ansicht wechseln |
| ← / → | Standort-Auswahl navigieren (nur im Auswahlscreen) |
| ENTER | Standort bestätigen (nur im Auswahlscreen) |
| **B** | Shop-Panel in der Garten-Ansicht öffnen/schließen |
| **LMB** (im Shop) | Item auswählen → Drag starten |
| **LMB** (im Garten) | Drag-Item platzieren (kostet MCP) |
| **ESC** (beim Drag) | Drag abbrechen |
| P | Pheromon-Debug-Overlay ein/ausschalten |
| LMB | Alarmpheromon an Mausposition setzen (Debug) |
| S (gehalten) | Spurpheromon an Mausposition setzen (Debug) |
| F5 | Spielstand speichern |
| F9 | Spielstand laden |
