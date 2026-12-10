# 01 — What Is This File?

## The physical object

The file is named `World Hierarchy Letter 3.15.23.pdf`. The date-like suffix `3.15.23` suggests March 15, 2023, which matches the copyright year printed in the artwork.

| Property | Value |
|---|---|
| File name | `World Hierarchy Letter 3.15.23.pdf` |
| Pages | 2 |
| Page size | 612 × 792 points (US Letter, portrait) |
| Native embedded image resolution | 2625 × 3375 pixels per page |
| File size | roughly 12 MB |
| Text layer | **None.** The PDF has no selectable text. |
| Image data | One RGB image object per page, labelled `img_p0_1` and `img_p1_1` |
| Colour depth | 24-bit RGB |
| Compression | Flate/PNG-style image streams inside the PDF container |

## Why "no text layer" matters

Most modern PDFs are made from a word processor. They contain two things: a set of glyphs (letters) with positions, and optional images. You can click a word, copy it, search it, and change the font.

This PDF is different. Each page is a **single flat picture**. There is no font information, no word boundaries, no searchable text, and no layer you can turn off. If you zoom in far enough, you see pixels rather than crisp letter outlines.

Practical consequences:

- You cannot use Ctrl+F to find a word in the original file.
- You cannot select and copy a sentence.
- Translating it requires reading the picture, not parsing a file.
- Upscaling it beyond 2625 × 3375 cannot reveal new detail — the detail was never captured.

The 8K version created in the reconstruction project is a Lanczos3 upscale of this original bitmap. It is larger in pixel count, but it contains exactly the same information as the source.

## Who made it

The artwork credits itself as follows:

> **Deep State Mapping Project** — `www.deepstatemappingproject.com`
> © 2023 Dylan Louis Monroe, LLC. All rights reserved.
> Produced in Partnership with Astar Command and the Legions of Light
> `4X9D7 - 9X3Ω1B4 - 41-Y`
> **A145: THE MAPMAKER**

On page 1 the project name also appears vertically along the right edge, upside-down relative to the page: `DEEP STATE MAPPING PROJECT . COM`.

On page 2 the footer reads: `· DEEP STATE MAPPING PROJECT ·  W W W . D E E P S T A T E M A P P I N G P R O J E C T . C O M`.

"Deep State Mapping Project" is the branding of the creator. "The Mapmaker" is the author's self-given signature, numbered A145. "Astar Command and the Legions of Light" is described as a partner in production; this is a self-description in the document, not an independently verified organisation.

## What kind of document is it?

It is best described as a **modern esoteric conspiracy infographic**. Four features define that category:

1. **It draws a hierarchy.** It arranges beings and institutions into a strict top-to-bottom chain of command.
2. **It mixes sources.** It places Bible verses, Gnostic texts, Masonic degrees, occult symbols, financial institutions, and intelligence agencies into one picture.
3. **It asserts hidden control.** Its main claim is that visible institutions are controlled by invisible, smaller groups further up the pyramid.
4. **It uses symbolic art.** Checkerboards, serpents, eyes, obelisks, and pyramids are used as arguments — they are meant to make the viewer feel the structure, not just read it.

This does not make the document worthless. It makes it a **primary source for a worldview**. If you want to understand how a particular subculture pictures power, this poster is an excellent specimen. If you want to verify how banking or government actually works, you must go to other sources.

## The two pages

### Page 1 — the poster

A single full-bleed illustration. The central pyramid occupies the middle. The left and right sides contain genealogical trees. The background sets the mood: a black-and-white warp checkerboard at the top, a sunset-orange desert at the bottom, a staircase climbing up the left, and modern skyscrapers on the right.

### Page 2 — the explanation

A black-and-white typographic page built on a sunburst/chessboard background. It carries a small ring of occult pictograms around a central all-seeing eye. Its text is divided into labelled sections:

- An introduction: *"Learn to Read the Map:"*
- Tier 1 (Bronze), General Population
- Tier 2 (Silver), Secret Societies & Think Tanks
- Tier 3 (Gold), Priesthoods & Bloodlines
- Tier 4 (Tektite), Extraterrestrials
- Tier 5 (Aether), Angelic Realm
- Chessboard World: The Simulation
- A closing paragraph and the author's seal

The small symbols around the eye on page 2 are: a spider, a wave/lips shape, a black triangle, scales of justice, a shield, a pair of dice, crossed swords, an umbrella with lightning, and a horned skull. They echo the checkerboard, chess, and occult vocabulary of the essay.

## Figure cross-references

The chart uses letters **Fig. A** through **Fig. G** as internal pointers:

- **Fig. A** — the apex/source area at the top.
- **Fig. B** — the "Biblical Mythos" area beside the angelic stack.
- **Fig. C** — the "War in Heaven" / Baphomet / Shem Hamephorash area.
- **Fig. D** — the Vatican / Priesthoods area.
- **Fig. E** — the Feudal System diamond beside the pyramid.
- **Fig. F** — the Scottish Rite degrees printed on the left staircase.
- **Fig. G** — the Masonic structure wheel in the Secret Societies band.

When a label says "See Fig. D", it is telling you to look at another part of the same poster.

## How this repository was produced

The explanatory text here was created by reading the rendered image in overlapping tiles, transcribing every literal label, and cross-checking the transcription against the essay on page 2. No outside research was added to the descriptions of the artwork; outside context appears only in the clearly marked critical-reading chapter.

Continue to [02 — The Big Picture](02-THE-BIG-PICTURE.md).
