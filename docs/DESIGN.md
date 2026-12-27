# Design v2 — "Seed to Orchard"

The second design direction for Northwind Advisory. Same brand, same logo, same facts, same seven pillars. Completely different register.

## Why a second direction

v1 (`northwind/`, "Orchard Lab") is light, flat and editorial — calm, precise, trustworthy, aimed at a finance or healthcare buyer who wants to feel the firm is careful. It is good at being credible and quiet.

What it is not is **memorable on first contact**. A visitor who lands for three seconds gets a clean page, not a reason to stay. v2 is built for that visitor: an experience worth scrolling, which earns the attention the credible version then rewards.

## The idea

The firm is called NORTHWIND. A northwind is fruit. Fruit grows.

So the seven service pillars are told as **seven stages of one growing thing**, visited in order as the visitor scrolls through a twilight orchard. One continuous 3D world, one camera travelling through it, seven stations.

| # | Chapter | Pillar | The scene |
|---|---|---|---|
| 01 | The Seed | AI education | A seed splits; a shoot spirals up; leaves unfurl. Fireflies drift. |
| 02 | The Trellis | AI consulting | A trellis assembles strut by strut; the vine chooses one path and it lights. |
| 03 | The Roots | Data science & engineering | Below ground: a root network with water pulses travelling it. |
| 04 | The Greenhouse | Web & app development | Glass panels fly in and assemble a structure around the mature vine. |
| 05 | The Seasons | AMC | The same tree cycles growth, prune, rest, regrowth. The lantern stays steady. |
| 06 | Pollination | Growth marketing | Pollen carries outward; new shoots sprout at a distance. |
| 07 | The Harvest | Accounting & bookkeeping | Fruit detaches and fills crates; a tally rises beside them. |

Each metaphor earns its pillar rather than decorating it:

- **The Trellis** is consulting because a vine left alone sprawls and a vine given a frame climbs — that is what a roadmap does.
- **The Roots** is data engineering because it is the part that decides whether anything survives and the part nobody photographs.
- **Pollination** is growth marketing because new growth appears at a distance from the thing that caused it — which is exactly the attribution problem.
- **The Seasons** is AMC because weather arrives every year whether anyone is tending or not.

The copy leans on this without being precious about it: each station turns from metaphor to offer in one `bridge` sentence.

## Theme — "Orchard Nocturne"

| | v1 Orchard Lab | v2 Orchard Nocturne |
|---|---|---|
| Base | Bone #f4f1ea | Night #06211c |
| Text | Ink on light | Cream #f5efe2 on dark |
| Accents | Northwind green + clay | Glow green, lantern amber, water teal, blossom |
| Type | Space Grotesk / Instrument Serif | Figtree / **Fraunces** / JetBrains Mono |
| Surface | Flat cards, hairline rules | Lantern glass, film grain, vignette |
| 3D | Abstract instruments, one per page | One continuous orchard, seven stations |
| Register | Calm, precise, editorial | Cinematic, warm, alive |

Fraunces is doing deliberate work: it is an organic, slightly wonky serif, which suits a growing thing in a way a neutral grotesk cannot.

## Interaction

- **Scroll drives the journey.** Scroll position maps to an active station plus a 0–1 progress within it; both feed the single canvas, so the models animate as you move rather than looping idly.
- **Drag to look around.** Clamped camera steer that springs back. Horizontal drags steer; vertical gestures still scroll the page.
- **Clickable hotspots.** Three per station, anchored to the model, each opening a card with the real deliverables. Keyboard operable, Escape closes.
- **Station rail.** Seven dots; click to fly to any stage.
- **The accent follows you** — the whole section tints to the active station's colour.

## The non-negotiables

1. **The text never depends on the canvas.** Every word is readable with WebGL off, on a phone, or with reduced motion. The 3D is enrichment, never the carrier.
2. **No scroll-jacking on mobile.** The journey degrades to seven ordinary stacked sections with a static visual each.
3. **The logo and the facts are untouched.** Same wordmark, same contact details, same seven pillars, same copy discipline.
4. **Still no invented numbers.** The metric slots stay hidden until a real, client-approved figure exists. A prettier site does not get to make looser claims.

## Risks, honestly

| Risk | Mitigation |
|---|---|
| Spectacle reads as unserious to a bank or hospital buyer | The service pages stay sober; the journey is the front door, not the whole house. v1 exists as the conservative alternative. |
| Heavy on low-end devices | Static single frame on mobile and reduced motion; `low` renderer path; lazy-loaded three.js |
| Metaphor gets twee | One bridge sentence per station turns it into plain business language immediately |
| Build complexity vs v1 | Shares the data layer, directives, logo and honesty rules with v1 — only the theme and world differ |

## Which to ship

Not a decision to make from a description — they need to be seen side by side. v1 is the safe, credible choice; v2 is the one people send to a colleague. A third option exists: **v2 as the home page, v1's sober treatment for the service pages**, which is the combination this build is structured to allow.
