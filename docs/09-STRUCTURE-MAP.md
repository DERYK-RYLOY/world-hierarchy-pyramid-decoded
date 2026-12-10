# 09 — Structure Map

This chapter gives you the document's skeleton in diagram form, plus the coordinate system used by the reconstruction project.

## The whole document as a tree

```mermaid
graph TD
    ROOT["World Hierarchy Pyramid<br/>2-page PDF, 2023"] --> P1["PAGE 1 — Poster"]
    ROOT --> P2["PAGE 2 — Essay: Learn to Read the Map"]
    P1 --> SKY["Sky zone: checkerboard, ribbons,<br/>gold glyphs, all-seeing eye"]
    P1 --> LEFT["Left tree: Gnostic light/dark"]
    P1 --> PYR["Central pyramid: 5 tiers + apex"]
    P1 --> RIGHT["Right tree: War in Heaven"]
    P1 --> GROUND["Ground: staircase, obelisk,<br/>capstone, skyscraper"]
    PYR --> A["APEX: YHWH / I AM THAT I AM"]
    PYR --> T5["Tier 5 Aether — Angelic Realm"]
    PYR --> T4["Tier 4 Tektite — Extraterrestrials"]
    PYR --> T3["Tier 3 Gold — Priesthoods & Bloodlines"]
    PYR --> T2["Tier 2 Silver — Secret Societies"]
    PYR --> T1["Tier 1 Bronze — General Population"]
    T1 --> MX["THE MATRIX base"]
```

## The pyramid as a stack

```mermaid
block-beta
  columns 1
  A["APEX · YHWH<br/>Holy Trinity · Light/Source/Logos"]
  B["TIER 5 · AETHER<br/>9 Choirs · Grail Stone · Metatron"]
  C["TIER 4 · TEKTITE<br/>Extradimensional circle · Anunnaki · Orion · Demiurge"]
  D["TIER 3 · GOLD<br/>Priesthoods · Bloodlines · Vatican · Jesuits · Royalty"]
  E["TIER 2 · SILVER<br/>Hexagon · Octagon · Masons · Illuminati · Intelligence"]
  F["TIER 1 · BRONZE<br/>Finance · Resources · Institutions · Corporations · Population Control"]
  G["THE MATRIX<br/>9-5 Slaves · Debtors · Zombies · Goyim · Livestock"]
```

## The left tree

```mermaid
flowchart TD
    GOD["God / Unknowable Supreme Being<br/>First Principle"] --> BARBELO["Barbelo<br/>Divine Androgyny / Mother"]
    GOD --> CHRISTOS["Christos<br/>Divine Self Origins"]
    BARBELO --> AEONS["Aeons"]
    CHRISTOS --> AEONS
    AEONS --> LUM["Luminaries:<br/>Harmozel · Oroael · Eleleth · Daveithe · Sophia"]
    LUM --> BARRIER{"Barrier of the Realms"}
    BARRIER -->|above| LIGHT["THE REALM OF LIGHT / PLEROMA"]
    BARRIER -->|below| DARK["THE REALM OF DARKNESS"]
    DARK --> DEMI["Demiurge + 365 Archons"]
    DEMI --> YALD["Yaldabaoth · Samael · Satan · Lilith"]
    YALD --> HUM["Adam · Eve · Seth · Abel · Cain · Rex Mundi"]
    HUM --> JES["Jesus Christ · Mary Magdalene · Saklas"]
    JES --> MER["Priory of Sion → Merovingian Kings"]
```

## The right tree

```mermaid
flowchart TD
    GOD["GOD"] --> SON["SON"] & HS["HS"]
    SON & HS --> LUF["LUCIFER"]
    SON & HS --> GAB["GABRIEL"]
    SON & HS --> MIC["MICHAEL"]
    LUF & GAB & MIC --> ALL["ALL OTHER ANGELS"]
    ALL --> FALL["FALLEN ANGELS"]
    LUF --> REBEL["Lucifer-Prometheus-Azazel-Loki"]
    FALL --> SAT["SATAN + LILITH (Talmud)"]
    SAT --> DK["DARK KINGDOM HIERARCHY"]
    DK --> CHAIN["Apollyon · Abaddon · Belial · The Beast · The Watchers · Nephilim"]
    CHAIN --> DEM["Astaroth · Baal · Magog · Beelzebub · Paimon · Asmodeus · Ariton · Mammon"]
    REBEL --> AZ["Azazel · Book of Enoch · Enochian Mythos"]
    AZ --> SOL["72 Angels of Shem Hamephorash · Baphomet · King Solomon · 72 Demons"]
```

## Page 2 section order

```mermaid
flowchart LR
    A[Header credits] --> B[Learn to Read the Map]
    B --> C[Tier 1 Bronze]
    C --> D[Tier 2 Silver]
    D --> E[Tier 3 Gold]
    E --> F[Tier 4 Tektite]
    F --> G[Tier 5 Aether]
    G --> H[Chessboard World: The Simulation]
    H --> I[Closing: Time-Cube Prism / Golden Age]
    I --> J[Seal: A145 THE MAPMAKER]
```

## The coordinate system used in the reconstruction

The PDF page is 612 × 792 points. The embedded raster is 2625 × 3375 pixels — exactly 4.289 pixels per point. Every text node in the TypeScript data model is stored in that native raster space:

```
Box = { x, y, w, h }   // pixels from top-left of the 2625 x 3375 image
```

Why this matters:

- It keeps the data independent of display size. The same nodes render at 1024 px for proofing and at 7680 px for the 8K master.
- Crops for icons use the same coordinates, calibrated with a grid overlay (`assets/grid-page-1.png`, `grid-page-2.png`).
- The renderer converts once: `viewBox="0 0 2625 3375"` plus a resize factor.

## Figure cross-reference map

| Figure | Region |
|---|---|
| Fig. A | Apex / source area, top centre |
| Fig. B | Biblical Mythos beside the angelic stack |
| Fig. C | War in Heaven / Baphomet / 72 area, right |
| Fig. D | Vatican / Priesthoods, lower centre-right |
| Fig. E | Feudal System diamond, right of the pyramid |
| Fig. F | Scottish Rite degrees on the left staircase |
| Fig. G | Masonic structure wheel in the Secret Societies band |

## Colour-to-tier map

| Colour on poster | Tier | Page-2 name |
|---|---|---|
| Red / brown | Base + Tier 1 | Bronze |
| Pink / grey | Tier 2 | Silver |
| Gold / yellow | Tier 3 | Gold |
| Teal + gold | Tier 4 | Tektite |
| Green / teal crystal | Tier 5 | Aether |
| White | Apex | (unnamed) |

Continue to [10 — How to Read Critically](10-HOW-TO-READ-CRITICALLY.md).
