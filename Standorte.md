# Standorte & Garten-View

Beim ersten Start des Spiels wählt man einen **Standort**. Das ist keine kosmetische Entscheidung — der Standort bestimmt, wer den Honig klaut, welche Shop-Items verfügbar sind und wie die Außenwelt aussieht.

---

## Warum Standorte?

Eine Honigbiene in Berlin lebt ein anderes Leben als eine im Bayerischen Wald. Auf einem Hochhausdach schleicht der Waschbär. Im Wald kommt der Bär. Jeder Kontext hat seine eigene Logik, und das soll spürbar sein — nicht nur als anderes Hintergrundbild.

---

## Implementierte Standorte

### Stadtdach

Ein Bienenstock auf einem Berliner Hochhaus. Lavendel in Hochbeeten, Satellitenschüsseln, Wassertanks. Nachts glimmen Fenster in der Skyline dahinter.

**Honig-Dieb: Waschbär**
Kommt nachts, nimmt 20–40 % des Honigs. Unberechenbar, schwer zu stoppen. Hinterlässt keine Spuren.

### Wald

Tiefer Mischwald, moosige Steine, ein Bach. Bienenschwarm hängt frei an einem Ast — kein Holzkasten, ein Naturstock. Mehrschichtige Bäume (Silhouetten hinten, volle Kronen vorne).

**Honig-Dieb: Bär**
Kommt seltener als der Waschbär, nimmt dafür 60–90 % auf einmal. Kann Waben beschädigen — das kostet Wachs und Zeit zum Reparieren.

---

## Geplante Standorte (noch nicht implementiert)

| Standort | Dieb | Besonderheit |
|----------|------|--------------|
| Area 51 | Alien | Nimmt präzise 10–20 %, hinterlässt Technologie-Abfall |
| Nordwald | Wikinger | Kommt saisonal im Herbst, nimmt 70–80 % für Met |
| Zauberwald | Hexe | Nur bestimmte Honig-Typen, dafür häufig |
| Savanne | Honigdachs | Immun gegen Stiche, aggressiv |
| Tropeninsel | Pirat | Zufällige Überfälle, durch Wächter-Bienen abzuhalten |
| Cyberpunk-Stadt | Roboter | Kalkuliert, algorithmisch, hinterlässt Tech-Schrott |
| Garten | Imker | Kooperationspartner statt echter Dieb (eigener Standort) |

---

## Honig-Dieb — Verhalten im Detail (implementiert)

Der Dieb folgt einer einfachen Zustandsmaschine:

```
WARTET → KOMMT → KLAUT → GEHT → (zurück zu WARTET)
```

| Standort | Dieb | Wartezeit | Klauprozent | Besonderheit |
|----------|------|-----------|-------------|--------------|
| Stadtdach | Waschbär | 40–80 s | 20–40 % | Kommt nur nachts |
| Wald | Bär | 90–200 s | 60–90 % | Kommt bei trockenem Wetter |

**Während `KLAUT`** wird der Honig gleichmäßig über die Verweildauer abgezogen. Die Bienen verstecken dabei einen Teil:

- Waschbär: ~30 % des gestohlenen Honigs wird versteckt
- Bär: ~15 % (kommt zu schnell)

Versteckter Honig konvertiert direkt in MCP (0,8 MCP pro Gramm).

## Honig-Fluss und Mind Control Points (geplant)

Der Kern des Spielgefühls:

```
Bienen sammeln Nektar
       ↓
Honig wird produziert
       ↓
Honig-Dieb kommt und nimmt X%   (standortabhängig)
       ↓
Verbleibender Honig: Bienen können ihn VERSTECKEN
       ↓
Versteckter Honig → Mind Control Points (MCP)
       ↓
MCP → Shop freischalten → Dinge in die Umgebung bauen lassen
```

Die Bienen "flüstern" dem Dieb ins Ohr — bringen ihn dazu, Dinge zu bauen, die dem Volk nützen. Der Dieb denkt, er handelt aus freiem Willen. Die Bienen steuern ihn.

**Spielgefühl:** Wir sind die geheimen Strippenzieher.

---

## Shop-System (geplant)

Jeder Dieb hat seinen eigenen Shop mit standort-spezifischen Items. Items kauft man mit MCP und zieht sie per Maus in die Außenansicht (Sims-Mechanik, Snap-to-Grid optional).

Items haben spielmechanische Effekte:

| Item-Typ | Effekt |
|----------|--------|
| Blumenbeete / Obstbäume | Erhöhen Nektar-/Pollenertrag |
| Wasserstelle / Teich | Verbessern Thermoregulation |
| Sonnenschutz / Hecke | Reduzieren Bedrohungslevel |
| Dekorations-Items | Erhöhen Happiness → schnelleres Wachstum |

---

## Code — Standort-Daten (`src/kern/standort.h`)

```c
typedef enum {
    STANDORT_STADTDACH = 0,
    STANDORT_WALD,
    STANDORT_ANZAHL
} StandortTyp;

typedef struct {
    const char* name;
    const char* beschreibung;
    const char* dieb_name;
    const char* dieb_beschr;
} StandortInfo;

static const StandortInfo STANDORT_INFOS[STANDORT_ANZAHL] = {
    [STANDORT_STADTDACH] = {
        .name      = "Stadtdach",
        .dieb_name = "Waschbär",
        ...
    },
    [STANDORT_WALD] = {
        .name      = "Wald",
        .dieb_name = "Bär",
        ...
    },
};
```

Der gewählte Standort liegt in `spiel->standort` (Typ `StandortTyp`) und wird mit dem Spielstand gespeichert. Beim Laden eines Saves entfällt die Auswahl.

---

## Auswahl-Screen

Der Vorspiel-Screen (`standortauswahl.c`) zeigt pro Standort eine animierte Karte:
- Mini-Illustration (Skyline / Wald-Silhouette)
- Name, Beschreibung, Dieb-Info
- Wabenmuster-Hintergrund, Glow-Effekt auf der gewählten Karte
- Steuerung: `←` / `→` navigieren, `ENTER` bestätigen
