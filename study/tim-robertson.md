# Tim Robertson: Study Notes

Hans sent the Instagram post on Nov 28, 2026 and ordered the study the same day. This is a standalone Hans-sent study, not part of the hourly numbered study sequence; no study number is assigned.

**Site:** Tim Robertson, London artist (@timrobertson.art), 9,721 followers; maker of starling murmuration drawings in ink and brush, translated into limited-edition silkscreen prints by Harvey Lloyd Screens on Somerset Velvet paper with hand-deckled edges.

**Doorway:** No numbered predecessor — this study opens the trio of Hans-sent posts from Nov 28, 2026. It takes up the question the post itself poses: how does a flock read as one body, with no outlines, when the only material is how many marks fall where?

**Depth:** Inspected the Instagram post itself — caption and all 3 slides of the carousel, viewed in the browser at 2× enlargement and read through the Instagram API (posted Nov 26, 2026; 10 comments). Read the Rowley Gallery piece on *Grimoire*, the book made with his brother, the poet Robin Robertson, and the four ink drawings *Host*, *Crowd*, *Fugue*, *Throng* (May 2021), including Robertson's quoted words. NOT consulted: any interview or process video beyond the Rowley Gallery piece. NOT checked: the silkscreen edition sizes and prices.

**Relevance:** (1) What happens when a picture is carried by a single variable — how many marks, where — and whether a still frame can hold three scales of reading at once: the individual bird, the abstract pattern, the whole shape. (2) The evidence is the four prints themselves: 'The summoning sky' plus 'The language of birds', 'A feathered dark', 'Evensong' — each a density gradient on white, each with half the sheet empty, each read three ways at once.

## The post, slide by slide

The post is https://www.instagram.com/p/DgN7SRGkcPl/ — Nov 26, 2026. Caption: 'The summoning sky', limited edition silkscreen print, from ink and brush original. Printed by Trace and Steve at Harvey Lloyd Screens on Somerset Velvet paper with hand-deckled edges. New smaller size 47cm x 31cm, plus three other murmuration images: 'The language of birds', 'A feathered dark', 'Evensong'. For sales or commissions, DM or email.

Correction, verified by browser: the carousel has 3 slides, not 4. The "four" is four framed prints, two per slide on slides 2 and 3.

- Slide 1: the artist holding the unframed print. Black speckled marks on white: a very dense, near-solid black mass at top-left sweeps down-right in a broad curved band, curls into a tight spiral/hook like a "6" at centre-right, then tapers to a thin sparse tail at the right edge, mid-height. Large blank white lower-left and lower-right.
- Slide 2, top print: a horizontal crescent / breaking-wave swoop. Dense solid black point at the left tip, smooth curved upper edge, a darker S-curve in the middle, dispersing into loose sparse speckles right and below. Lower half mostly blank white.
- Slide 2, bottom print: a large dense triangular/fan mass filling right and centre. Marks almost merge into solid black on the right, falling off left into isolated dots and a white triangle at bottom-left. Lower edge a curved diagonal.
- Slide 3, top print: a horizontal figure-8 / infinity / bowtie. Left lobe larger and more diffuse, right lobe rounder and denser along its lower edge, pinched at the centre by a dark diagonal band — the densest part of the print.
- Slide 3, bottom print: 'The summoning sky' framed, the same image as slide 1.

## The practice

Robertson is a London artist. His murmuration work began with the book *Grimoire*, made with his brother, the poet Robin Robertson: the murmuration was the final drawing in the book, and it led him to explore "this world of flight and flux" in four ink drawings (*Host*, *Crowd*, *Fugue*, *Throng* — Rowley Gallery, May 2021). At art college he spent months drawing the Museum of Scotland's stuffed corvids. His stated aim, in his own words: the intention "is not to be too representational, but to express the movement of the birds and the restless fluidity of the shapes they make." And: "my eye is constantly drawn (with a slightly dizzying shift of perspective), from each individual bird, out to the abstract patterns that they form, and then out again to the whole shape, which seems to change subtly every time I see it."

The prints are ink-and-brush originals translated into silkscreen by a print studio — hand work, then a hand printing process. No code, no plotter, no simulation anywhere in the chain. That matters: the mechanism below is a translation of his hand logic into computation, not a description of how he works.

## Subject

A starling murmuration at the moment it is one shape: not birds, but the flock as a single flowing body with a dense head, a sweeping body, and a dissolving tail.

## Visual principle

Density is the medium. There are no outlines; the flock's edge is wherever the marks stop. Three things do the work:

1. **A density gradient along a curve.** Every print runs dense → thin → dense again → sparse: a heavy mass, a sweeping band, a second concentration (the hook, the S-curve, the pinched centre), then a tail that evaporates into isolated dots.
2. **Three scales at once.** Robertson names this himself: the individual bird, the abstract pattern, the whole shape. The eye shuttles between them, and the whole shape "seems to change subtly every time" — the print is static but the reading is not.
3. **White space is structural.** Half of every sheet is empty, and the emptiness is what makes the flock read as a body in the sky rather than a texture. The white is the sky, not the background.

**Takeaway:** The flock has no edge except where the marks stop, and the white is the sky, not the background.

## Computational mechanism

A flock as a density field on a moving spine. Concretely: N particles advected along a flow field with a vortex core; each particle is rendered as one fixed-size ink dot (no bird shapes, no outlines); local dot density is a function of distance to a parametric spine curve, so the flock reads as a solid mass where the spine passes and dissolves where it leaves. The spiral hook is the vortex core tightening; the tail is particles shed with decaying density. The spine itself is never drawn — only the dots. The mechanism is density, not depiction.

**Takeaway:** The mechanism is density, not depiction; the spine is never drawn, only the dots.

## Artistic opportunity

The gallery has no piece whose whole image is a density gradient on white, and no piece about a flock as one body. Robertson's prints show that a single variable — how many marks, where — can carry an entire image. A live version has something the prints cannot: the three-scale reading becomes literal, as the flock continuously forms, holds, and dissolves.

**Takeaway:** One variable carries the whole image, and a live version makes the three-scale reading literal.

## Mechanism ideas

1. **Density-field murmuration.** Boids with a wandering attractor spine; each bird one dot, fixed size; density carries the shape. *Acceptance: any still frame reads as a Robertson print — dense head, sweeping band, sparse tail, half the sheet white.*
2. **The vortex hook.** A vortex core that wanders and periodically tightens; particles orbit it and shed. *Acceptance: the "6" hook forms and dissolves on its own at least once per 60 seconds, with no input.*
3. **Three-scale reading.** Tap toggles bird-level (individual dots, moving) against field-level (dots merged into a solid mass). *Acceptance: both readings legible, transition smooth, no jump.*
4. **Pull a print.** Tap freezes the live flock into a stipple still on white, deckled edge, as if pulled from the press. *Acceptance: the still reads as a print, not a screenshot — no UI, no motion blur, dots crisp.*

## The trio

The three posts Hans sent on Nov 28, 2026 form a small arc. Robertson: hand-drawn density, static, the flock as one body. holotx: live fluid, temporal, one mass in two states. Fuhrer: computed stroke field, static on paper, the wave as an emergent reading. The shared lesson is economy: in all three, one or two variables — density; compression/release; stroke angle and spacing — carry the whole image. Nothing in any of them needs colour, texture, or narrative. The gallery-relevant question each raises is different: Robertson asks whether a still frame can hold three scales of reading; holotx asks whether a cycle can be drama; Fuhrer asks whether the algorithm can be visible in the finished work.
