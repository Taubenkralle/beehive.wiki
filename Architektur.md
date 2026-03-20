# Architektur

---

## Code-Struktur

```
src/
  main.c                    ← Einstiegspunkt, Standort-Auswahl, Spielschleife
  kern/                     ← Kern-Datentypen (nur Header, keine Logik)
    spielzustand.h          ← Master-Spielzustand-Struct + Fensterkonstanten
    standort.h              ← StandortTyp-Enum, StandortInfo-Struct (Presets)
    dieb.h                  ← HonigDiebPhase-Enum + HonigDieb-Struct (data-only)
    garten_objekt.h         ← GartenObjektTyp-Enum + GartenObjekt-Struct (max 48)
    zelle.h                 ← ZellenTyp-Enum + Zelle-Struct
    biene.h                 ← BienZustand, BienRolle, BienBewegung, Biene-Struct
    auftrag.h               ← AuftragsTyp-Enum + Auftrag-Struct
    trachtquelle.h          ← TrachtTyp-Enum + Trachtquelle-Struct
  szenen/                   ← Ansichts-Renderer (lesen Simulationszustand, zeichnen ihn)
    bienenstock.h/.c        ← ANSICHT_STOCK: Querschnitt des Stocks
    garten.h/.c             ← ANSICHT_GARTEN: Stadtdach/Wald, Shop-Panel, Drag-and-Drop
    standortauswahl.h/.c    ← Vorspiel-Screen: animierte Karten, Wabenmuster-BG
  sim/                      ← Simulationsmodule (gesamte Logik hier)
    pheromon.h/.c           ← Pheromonfelder: Diffusion + Zerfall
    haushalt.h/.c           ← Reine Physikformeln (kein Zustand)
    agent_biene.h/.c        ← Bienen-KI: Wahrnehmen → Entscheiden → Handeln → Kosten
    sim_stock.h/.c          ← Stocksimulation auf Volksebene
    sim_welt.h/.c           ← Außenwelt: Wetter, Trachtquellen (nutzt shop_*_bonus)
    pfad_stock.h/.c         ← Indoor-Flowfields (5 Zonen)
    pfad_welt.h/.c          ← Outdoor-Flowfields (pro Quelle + Heimweg)
    speicher.h/.c           ← Spielstand speichern/laden (binäres Format)
    honig_dieb.h/.c         ← Dieb-KI: WARTET→KOMMT→KLAUT→GEHT, MCP-Gutschrift
    garten_shop.h/.c        ← Shop-Katalog, Kauf, Boni-Berechnung
memory/                     ← Claude-Session-Memory (keine Spieldaten)
assets/                     ← Texturen, Sounds, Fonts (noch leer)
Makefile
CLAUDE.md
```

---

## Der Master-Zustand (`Spielzustand`)

Alles lebt in einem `static Spielzustand spiel` in `main.c`. Keine dynamische Speicherallokation. Alle Subsysteme lesen und schreiben diesen Struct.

```c
typedef struct {
    // Ansicht + Standort
    Ansicht     ansicht;           // ANSICHT_STOCK oder ANSICHT_GARTEN
    StandortTyp standort;          // Gewählter Standort (beim Start festgelegt)
    float       zeit;              // Verstrichene Zeit in Sekunden

    // Ressourcen (echte physikalische Einheiten)
    float honig_reif_g;        // Reifer Honig (Gramm)
    float nektar_unreif_g;     // Nektar in Verarbeitung
    float pollen_g;            // Pollenvorrat
    float wasser_g;            // Wasservorrat
    float wachs_mg;            // Wachsvorrat (Milligramm)

    // Brutzähler pro Stadium
    int brut_ei, brut_larve, brut_puppe;

    // Klima
    float temperatur_c;        // Brutnest-Temperatur (Ziel: 35 °C)
    float bedrohungslevel;     // Alarmpheromon-Level am Eingang

    // Wetter
    float tageszeit;           // 0,0 = Mitternacht, 0,5 = Mittag, 1,0 = Mitternacht
    float aussentemp_c;
    float wind_staerke;        // 0,0–1,0
    bool  regen;
    float wetter_timer;
    bool  flug_gesperrt;       // wird von agent_biene.c gelesen

    // Flache Simulations-Arrays (cache-freundlich, kein malloc)
    Biene        bienen[1000];
    Zelle        zellen[578];
    Auftrag      auftraege[256];
    Trachtquelle quellen[64];
    int bienen_anzahl, zellen_anzahl, auftraege_anzahl, quellen_anzahl;

    // Pheromonfelder
    PheromonFeld pheromonfelder[3];
    bool         pheromon_debug;

    // Honig-Dieb + Mind-Control-Wirtschaft
    HonigDieb honig_dieb;
    float     versteckter_honig_g;
    float     mind_control_punkte;

    // Platzierte Garten-Objekte (gekauft via Shop)
    GartenObjekt garten_objekte[48];
    int          garten_objekte_anzahl;

    // Shop-Boni (jedes Tick neu berechnet von garten_shop_effekte)
    float shop_nektar_bonus;
    float shop_pollen_bonus;
    float shop_wasser_bonus;
    float shop_dieb_verlangsamung;

    // Legacy-HUD-Felder
    int   volksgroesse;
    float honig, pollen;
} Spielzustand;
```

**Warum `static`?** Der Struct ist über 300 KB groß — zu viel für den Stack. `static` gibt eine feste Adresse, null-initialisiert, keine Fragmentierung.

---

## Programmstart — Ablauf

```
1. Spielstand laden versuchen (beehive.sav)
   → erfolgreich: Standort kommt aus dem Save, Auswahl überspringen
   → kein Save: Standort-Auswahl anzeigen (← → ENTER)

2. Nach Standort-Wahl:
   bienenstock_init   → 578 Hexgitterzellen füllen
   garten_init        → Dach-/Wald-Deko platzieren, 22 Flugbienen initialisieren
   pheromon_init      → 3 × 128×72-Felder auf null
   haushalt_selbsttest → Physikformeln per assert() prüfen
   welt_init          → 4 Trachtquellen, Startzeit 06:00
   stock_init         → Ressourcen, 10 Startbienen
   pfad_stock_init    → BFS für 5 Indoor-Zonen
   pfad_welt_init     → BFS pro Trachtquelle

3. Hauptschleife (60 FPS):
   Eingabe → garten_shop_effekte → honig_dieb_aktualisieren
   → welt_aktualisieren → pheromon_aktualisieren
   → alle_bienen_aktualisieren → stock_aktualisieren
   → [Szene aktualisieren] → BeginDrawing → [Szene zeichnen] → EndDrawing
```

**Grundregel:** Renderer lesen `spiel` nur, schreiben nie. Simulation läuft unabhängig von der aktiven Ansicht.

---

## Datendesign-Philosophie

### Flache Arrays (kein malloc pro Biene)

```c
Biene bienen[1000];   // NICHT: Biene** bienen; bienen[i] = malloc(sizeof(Biene))
```

Alle Bienen liegen in einem zusammenhängenden Block. Cache-freundlich: lineare Iteration, CPU kann prefetchen. Tote Bienen haben `aktiv = false`, ihr Slot wird wiederverwendet.

### Eine Datei = Eine Verantwortung

- `sim_stock.c` — Stocksimulation auf Volksebene
- `agent_biene.c` — Bienen-KI pro Biene
- `bienenstock.c` — Rendering der Stock-Ansicht
- `garten.c` — Rendering der Garten-Ansicht

Simulationslogik gehört **nie** in Renderer, Rendering-Code **nie** in die Simulation.

### Header zuerst

Jede `.h`-Datei definiert die vollständige öffentliche API, bevor die `.c`-Datei geschrieben wird.

---

## Hexgitter

Die Stock-Ansicht nutzt ein **flach liegendes Hexagon-Gitter** (flat-top):

```
Radius (Spitze zu Spitze / 2):   18 px
Spaltenschritt (x):               18 × 1,5   = 27 px
Zeilenschritt (y):                18 × √3    ≈ 31,2 px
Ungerade-Spalten-Versatz (y):     18 × 0,866 ≈ 15,6 px
Gitter-Start:                     (162, 72)
Gittergröße:                      34 Spalten × 17 Zeilen = 578 Zellen
```

Zellen-Index: `index = zeile × HEX_SPALTEN + spalte`

Zellentyp nach Abstand von der Mitte:

| Abstand | Zone |
|---------|------|
| < 18 % | Brut-Eier (innerer Kern) |
| 18–50 % | Brut-Larven + Pollen |
| 50–80 % | Honig + Pollen |
| > 80 % | Honig + Leer |

---

## Build

```bash
make        # kompilieren → ./beehive
make run    # kompilieren + starten
make clean  # .o-Dateien + Binary löschen
```

Compiler: `gcc -Wall -O2`
Abhängigkeiten: raylib 5.5 (Homebrew, `/opt/homebrew`)
Plattform: macOS Apple Silicon (OpenGL 4.1 Metal)
