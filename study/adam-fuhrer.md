# Adam Fuhrer: Study Notes

Hans sent the Instagram post on Nov 28, 2026 and ordered the study the same day. This is a standalone Hans-sent study, not part of the hourly numbered study sequence; no study number is assigned.

**Site:** Adam Fuhrer, born 1995, Canadian, Toronto-based visual artist and software engineer, known for optical art (@adamfuhrer, 41,855 followers). His site (adamfuhrer.com) describes the practice as "Algorithmic art, pen plots, and hardware pieces." The pen plotter is his primary tool.

**Doorway:** Takes up the open question from the holotx study in the same Hans-sent trio: holotx asks whether a cycle can be drama; Fuhrer asks whether the algorithm can be visible in the finished work — a sine wave that is never drawn, only assembled by the eye from a field of strokes.

**Depth:** Inspected the Instagram post itself — caption ("sine waves / pen plot, may 2023") and all 4 slides, two pen plots each photographed twice (straight-on and at an angle), viewed in the browser at 2× enlargement and read through the Instagram API (posted Nov 24, 2026; 403 likes, 6 comments). Researched the artist from his site's public tag index, the Ragnar Digital artist page, and his Hacker News submission history. NOT read end to end: any single project page. NOT established: the plotter model and the pen choices for the May 2023 sine prints specifically — the pen brands named (Rotring Isograph, Stabilo Point 88, W&N Fineliner) are from the practice overall.

**Relevance:** (1) Whether a static system can still be a system when the system is visible in the strokes and the viewer's eye does the animating — and whether moiré, an emergent interference, can be the reward rather than a defect. (2) The evidence is the two May 2023 prints: a field of short dashes whose angle and spacing are the only two variables, from which the wave, the scallops, and the relief all fall out.

## The post, print by print

The post is https://www.instagram.com/p/DgIXpA2lRSh/ — Nov 24, 2026. Caption: "sine waves / pen plot, may 2023". 403 likes, 6 comments. 4 slides, all still images: two pen plots, each photographed twice (straight-on and at an angle).

- Print 1 (slides 1–2): a single thick vertical sine wave, about 2 cycles top to bottom, wavelength about one third of the sheet height, peak-to-peak amplitude about one quarter to one third of the sheet width. Built entirely of short separate black pen dashes in closely spaced horizontal rows; stroke angle rotates systematically — diagonals around 30–45 degrees on the left, near-vertical fanning at the wave, opposite slope on the right. Densest at the crests (near-solid black), sparsest in large white lens/teardrop scallops holding only isolated strokes. Strong moiré/vibration; the scallops read as scales, petals, or a folded ribbon.
- Print 2 (slides 3–4): about 20–22 stacked horizontal sine-wave rows, about 4–5 peaks per row, wavelength about one fifth of the sheet width, amplitude about one row-spacing. Each row is built from short near-vertical strokes/hatching between wave lines; strokes fan and lengthen on the rise and fall, converge and crowd at peaks and troughs into solid black scalloped caps; clean white lens gaps between rows. Fish-scale / roof-tile / folded-ribbon relief illusion: the black caps look raised, the white lenses like hollow channels.

## The practice

Adam Fuhrer, born 1995, Canadian, Toronto-based visual artist and software engineer, known for optical art. His site (adamfuhrer.com) describes the practice as "Algorithmic art, pen plots, and hardware pieces." The pen plotter is his primary tool; he translates ideas onto paper "through a range of pens, papers, and drawing techniques" (Ragnar Digital artist page).

The site's own tag index maps the practice by volume: Inkscape 472, Pen Plot 422, Digital 365, Rotring Isograph 259, JavaScript 251, RGB 168, Halftone 122, Cube 118, Stabilo Point 88 116, Sphere 107, Moiré 104, Chromatic Aberration 87, Silhouette 84, Screen 72, Pixelated 70, Interpolation 67, ESP32 54, W&N Fineliner 39, Dithering 36, CMYK 32, Lenticular 23, Shader 21, Sketchbook 21, Post-it 17, Chromatic Induction 15, Thermal Print 10, 3D 5, MIDI 4.

His public writing and project history (his site and Hacker News submissions) fill in the method: generative art coded in p5.js; pen plotting SVGs at small scale, including postcard-sized daily doodles; mixing complementary colours with p5.brush and Spectral.js; controlling a GLSL shader with a Teenage Engineering TX-6; generative wall art running on a Raspberry Pi; pixel noise paintings; glitch art tools; a physical gradient editor. Series include the Post-It Plotter Collection (2024). The sine-wave prints in this post are from May 2023, early in a plotting practice that was already public by then ("One month into pen plotting" posts). Pens named across the work: Rotring Isograph, Stabilo Point 88, W&N Fineliner.

He is a builder of systems that end on paper: code (p5.js, GLSL, Inkscape/SVG) → plotter → pen on paper, with the pen, paper, and scale as part of the medium, not an afterthought. That is the closest of the three artists to the gallery's own working method.

## Subject

A sine wave that is never drawn. What is on the paper is a field of short strokes; the wave is what the eye assembles from them.

## Visual principle

1. **The line is not a line.** The wave exists only as the collective effect of dashes. Up close it is strokes; at arm's length it is a wave; the piece lives in the shuttling between those two readings — the same three-scale move as Robertson, executed with a ruler instead of a brush.
2. **Angle and density are the only two variables.** Stroke angle rotates with position; stroke density rises with the field value. Everything in the image — the wave, the scallops, the relief — comes from those two functions.
3. **Moiré is the reward, not a defect.** The interference between the stroke grid and the wave produces scallops and vibration the artist did not draw line by line. The pattern is emergent.
4. **Fake relief from flat ink.** Solid black caps read as raised; white lenses read as hollow channels. A two-tone print fakes a folded ribbon. The illusion depends on the caps and lenses alternating rhythmically — break the rhythm and it collapses into noise.

**Takeaway:** The wave is never drawn; angle and spacing do all the work, and the moiré is emergent, not programmed.

## Computational mechanism

A scalar field (sine wave plus harmonics) evaluated on a grid; at each grid cell, draw one short dash whose angle is a function of the field gradient (or of the field value) and whose spacing is a function of the field magnitude. Threshold the field: above the threshold, strokes crowd until they merge into solid black caps; below it, they thin out and leave white lenses. The wave curve is never stroked. Print 2 is the same rule with the field rotated ninety degrees and stacked in rows: each row is a sine wave, and the strokes between rows are vertical hatching whose length follows the local slope. The moiré is not programmed — it falls out of the grid interacting with the wave.

**Takeaway:** One rule per cell — angle from the gradient, spacing from the magnitude — and the wave, the caps, and the moiré all fall out of it.

## Artistic opportunity

This is the most directly buildable of the three studies, and the most honest about computation: the piece IS the algorithm, printed. A live version can do what the paper cannot — let the viewer move the wave and watch the moiré crawl, or let the field itself evolve. It also answers the gallery's recurring question of how a static system can still be a system: here the system is visible in the strokes, and the viewer's eye does the animating.

**Takeaway:** The piece is the algorithm, printed — and a live version lets the viewer move the wave and watch the moiré crawl.

## Mechanism ideas

1. **Stroke-field wave.** A sine field rendered only as dashes, angle from the field gradient, density from the field value. *Acceptance: no curve is ever stroked, yet the wave is unmistakable at arm's length and dissolves into dashes up close.*
2. **Moiré scallops.** Two overlapping stroke grids at slightly different angles/frequencies; drag shifts the interference. *Acceptance: moving a slider or dragging visibly crawls the scallop pattern across the sheet.*
3. **Cap/lens relief.** Threshold the field so strokes crowd into solid black caps above it and vanish into white lenses below it. *Acceptance: caps and lenses alternate rhythmically and the surface reads as a folded ribbon, not noise.*
4. **The plotter's draw.** A mode that draws the piece stroke by stroke in real time, pen-lift visible, like watching the plotter work. *Acceptance: the full draw completes in under 60 seconds and the image is legible halfway through.*

## The trio

The three posts Hans sent on Nov 28, 2026 form a small arc. Robertson: hand-drawn density, static, the flock as one body. holotx: live fluid, temporal, one mass in two states. Fuhrer: computed stroke field, static on paper, the wave as an emergent reading. The shared lesson is economy: in all three, one or two variables — density; compression/release; stroke angle and spacing — carry the whole image. Nothing in any of them needs colour, texture, or narrative. The gallery-relevant question each raises is different: Robertson asks whether a still frame can hold three scales of reading; holotx asks whether a cycle can be drama; Fuhrer asks whether the algorithm can be visible in the finished work.
