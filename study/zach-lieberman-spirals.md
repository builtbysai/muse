# Zach Lieberman (spiral series): Study Notes

One post, studied on Hans's order, Nov 28, 2026. A general Lieberman study already exists in this repo (`study/zach-lieberman.md` — Land Lines); this note is about one thing only: the spiral/vortex series in the Nov 28 post. Seen vs inferred is marked throughout.

## Zach Lieberman (@zach.lieberman) — spiral / vortex carousel

**Post:** https://www.instagram.com/p/DgS-iW7GYpY/?img_index=6 — Nov 28, 2026, 11:12. Verified, 226,219 followers. 10 slides, 395 likes. The linked slide is #6.
Bio: "images that come from nothing but words / zach.li / yesyesno / openframeworks / @sfpc_nyc / @mitmedialab / code poems."
No caption on the post.

### What was seen

Ten still images, no video. Every slide the same composition: a central swirling vortex of layered curved bands of color radiating outward, like a painted tunnel or spiral, centered in the frame against a dark textured background. No figures, no text. Purely aesthetic: color interaction, depth, motion illusion.

- The palette shifts per slide: reds/blues/oranges, greens/purples, monochrome grays, and others. The composition does not shift. Only the colors change.
- The bands are layered and curved, converging on a central point. The eye reads rotation and depth — a tunnel you fall into — although nothing in any slide moves. The motion is entirely in the viewer's eye.
- Slide 6 (the linked slide) is one variation in that sequence, not a distinct work. The post is a set of variations on one system, presented as a carousel.

### The series, not just the post (researched)

This is not a one-off. The same spiral/vortex carousel appears repeatedly in Lieberman's 2026 daily sketches with the same grammar:

- Feb 5, 2026 (https://www.instagram.com/p/DUYxAJWCYuw/): an eight-slide vortex carousel — orange/yellow/blue/red lines radiating from a central point, then pink/blue/purple, then red-orange-purple, then radial motion blur and light streaks, then red-to-blue gradients, then a full rainbow spectrum. Same constant composition, palette as the variable.
- Feb 6, 2026 (https://www.instagram.com/p/DUZzyJfDQhl/): a ten-slide spiral carousel — rainbow vortex, red-and-blue tunnel, orange-blue interlocking bands, a fractal spiral of red/pink/purple pulsing from a white core.

So the Nov 28 post is the third known outing of the same study in 2026: one spiral system, re-run with new palettes. The carousel format is the point — it is a palette study laid out as ten frames, and the viewer flips through them the way the artist flipped through parameters.

### The artist's practice (researched)

Zach Lieberman (b. 1977) is an artist, researcher, and educator: co-creator of openFrameworks, co-founder of the School for Poetic Computation (2013), leader of the Future Sketches group at the MIT Media Lab. His stated goal: he wants you surprised.

The daily sketch practice began on New Year's Day 2016: a small digital experiment in code, posted to Instagram nearly every day, now a decade long. Artsy, on the 2025–26 survey show *10 Years of Daily Sketches*: "Every day I'm often taking code from the day before, and remixing it to see what it tells me." The practice treats Instagram as a studio journal, not a gallery wall — a space for experimentation without the weight of the finished artwork. The sketches explore "how code shapes movement, color, light, and form."

Two facts about his method matter for the mechanism below, and both are from his own words in interviews:

1. The sketches are coded in openFrameworks (Xcode); a few use paper.js. In a comment thread on another 2026 work he confirmed openFrameworks and GLSL as the tools.
2. He does not publish the sketch code. "I don't use github, I don't keep code clean, I just make and record without thinking very carefully about anything. I sketch up until the point I think it's interesting, record it, post it and clock out." (PlayJunkie interview.)

Consequence: **there is no public source for the spiral algorithm.** No repository, no writeup, no process post about this series was found. The mechanism below is therefore a reconstruction from the image, not a description from the artist. It is the standard construction that produces exactly this picture, and it is consistent with his confirmed tooling (a GLSL fragment shader in openFrameworks), but it is labeled as inference throughout. Do not present it as his method.

### Subject

A tunnel that is not a tunnel. Concentric bands of color converge on a point, and the eye supplies the depth and the spin. The subject is the vortex as a pure form — no object, no scene, only the pull toward the center.

### Visual principle

1. **Composition constant, palette variable.** Ten slides, one geometry. The series proves the geometry is doing the structural work and the palette is doing the emotional work: the same spiral reads as violent (red/orange), calm (blue/green), or severe (monochrome) with nothing else changed. That is the whole lesson of the carousel format.
2. **The motion is in the viewer, not the image.** These are stills. The spiral reads as rotating because curved bands converging on a center trigger the same motion detectors as a real rotating pattern. Lieberman does not animate the spin; he draws the shape that implies it. (Contrast with his video sketches, where the motion is literal.)
3. **The dark ground does the framing.** A dark textured background with no edge, no horizon, no reference object. The vortex has nothing to be *in front of*, so it reads as depth itself — a hole in the frame rather than a picture on it.
4. **Bands, not lines.** The image is built from broad curved bands of color, layered and overlapping, not from thin outlines. The bands have soft edges and internal gradients, so the spiral reads as painted and volumetric rather than diagrammatic. The tunnel effect depends on the bands getting narrower and brighter toward the center.

### Computational mechanism

**One sentence:** a polar twist field — concentric color bands whose angular offset grows with radius, so straight radial bands shear into a spiral that reads as a tunnel.

Reconstructed, step by step (inferred from the image, not from a source):

1. For each pixel, compute polar coordinates (r, θ) around the frame center.
2. Displace the angle by a function of radius: θ' = θ + k·r (or θ + a·sin(r·f)). The twist coefficient k is the one structural variable. At k = 0 the bands are straight radial spokes; as k grows they shear into a spiral.
3. Color the pixel by banding functions of r and θ': bands are stripes in r (concentric rings) crossed with stripes in θ' (radial wedges), so the two bandings interfere into curved spiral arms. Palette is a lookup: band index → color from the slide's palette.
4. Modulate brightness and band width with r: bands narrow and brighten toward the center, which sells the depth; add a fine grain/texture over the dark ground so the background is not flat black.

What is *not* claimed: that Lieberman used this exact formula, a flow field, or any particular shader. A flow field (advecting particles along a rotational vector field) would produce a similar image, and so would layered arcs drawn with rotation offsets. The polar twist is the simplest construction matching the picture, and the one a gallery piece should build from — but it is a reconstruction. If the exact algorithm matters later, the only honest source would be the artist.

### Artistic opportunity

The gallery has spiral pieces, but none built on this exact economy: one geometry held fixed while palette does all the emotional work, presented as a set of variations. The carousel itself is the idea — a system with two controls (twist, palette) and ten outputs. A live version has something the stills cannot: the viewer can turn the twist themselves and watch a spoke field become a tunnel, and can flip palettes the way the carousel flips slides. It also answers the gallery's recurring question about still images as systems: here the system is visible in the *set* (ten slides, one rule), and the live piece makes the rule itself the interaction.

### Mechanism ideas

1. **Polar twist field.** Concentric bands, angle offset = f(radius); drag changes the twist coefficient, the spiral winds and unwinds live. *Acceptance: at rest it reads as a still Lieberman vortex; dragging visibly winds it tighter or unwinds it toward straight spokes.*
2. **Palette as the variable.** One fixed twist field; tap or time advances through ten palettes, composition never changes. *Acceptance: the same spiral reads as ten different moods, and the geometry is recognizably identical across all ten.*
3. **Still that spins.** A static spiral with no animation loop; pointer movement shifts the twist center, so the eye reads rotation from the displacement. *Acceptance: without moving the pointer the image is perfectly still; moving it makes the vortex appear to turn.*
4. **Tunnel depth.** Band width and brightness fall off with radius to fake depth; drag changes the falloff, the tunnel deepens or flattens. *Acceptance: the center reads as a hole to fall into at one end of the range and a flat disc at the other.*

---

## Pairing note

The two posts are a pair, and the pairing is the lesson. Lieberman: a spiral that spins although it is still. Wilding: a grid that moves although it is still. Both are flat, still, black-and-white-or-color images whose motion is manufactured inside the viewer's visual system — one by curved bands converging on a center, one by two line families beating against each other. Neither artist animates anything. The movement is the viewer's, and the artwork is the arrangement that summons it.

The shared economy is the same as the previous study's: one or two variables carry the whole image. Lieberman: twist coefficient and palette. Wilding: line spacing and angle. Nothing in either needs narrative, figure, or color beyond what the system itself provides — and in Wilding's case it needs no color at all.

The gallery-relevant question each raises is different: Lieberman asks whether a still image can be a system when the system is the *set* (ten slides, one rule); Wilding asks whether the viewer can be the motor of the piece. A live version of either answers its question by letting the viewer turn the variable the artist fixed.

## Limits and unknowns

- The exact spiral algorithm is not public. Lieberman does not publish sketch code (his own words), and no writeup of this series was found. The polar-twist mechanism is a reconstruction from the image, consistent with his confirmed tooling (openFrameworks/GLSL), and is labeled as such. The Feb 5 and Feb 6 spiral carousels were identified from search-index summaries, not opened slide by slide. The existing general study (`study/zach-lieberman.md`, Land Lines) was read in full and is not repeated here.

## Sources

- Lieberman post: https://www.instagram.com/p/DgS-iW7GYpY/
- Lieberman spiral carousels, Feb 2026: https://www.instagram.com/p/DUYxAJWCYuw/ (Feb 5, 8 slides), https://www.instagram.com/p/DUZzyJfDQhl/ (Feb 6, 10 slides)
- Artsy, "10 Years of Daily Sketches": https://www.artsy.net/show/nguyen-wahed-gallery-10-years-of-daily-sketches/info
- Bre Pettis Collection, Zach Lieberman: https://www.bre.art/artists/zach-lieberman
- PlayJunkie, "Zach Lieberman Creates Artwork Using Code": https://playjunkie.com/zach-lieberman-creates-artwork-using-code/
- Existing general study: study/zach-lieberman.md (builtbysai/muse)
