# holotx: Study Notes

Hans sent the Instagram post on Nov 28, 2026 and ordered the study the same day. This is a standalone Hans-sent study, not part of the hourly numbered study sequence; no study number is assigned.

**Site:** holotx, verified creator account (@holotx), listed as based in Georgia, 34,054 followers, 307 posts. Bio: "New media artist. Generative, audio-reactive, and immersive art. Commissions open | Tutorials ↓". Link in bio to linktr.ee/holotx.

**Doorway:** Takes up the open question from the Tim Robertson study in the same Hans-sent trio: Robertson asks whether a still frame can hold three scales of reading; holotx asks whether a cycle can be drama — one mass of luminous matter breathing between two states, compressed and released, in time.

**Depth:** Watched all four videos of the post "Pressure --> emission" (posted Nov 2, 2026; 1,354 likes, 18 comments), each for 30+ seconds in the browser (video 4 for about 47 seconds), unmuted; read the caption and the post metadata through the Instagram API. Researched the artist's practice from his own post captions, which establish the tooling: real-time caustics in his own path tracer, Gaussian splats in his path tracer in TouchDesigner with real-time rendering, a series called "Chromaquarium", one post tagged #touchdesigner. NOT verified: the audio-reactivity of "Pressure --> emission" — the browser could only distinguish speech from non-speech audio, could not describe pitch, tempo, or instrumentation, and saw no beat-driven pulses in the motion. NOT accessible: linktr.ee/holotx (blocked to this study, contents unknown). NOT found: any other public site or interview; the rest of his practice is visible only through the Instagram feed itself. NOT exposed: direct video file URLs or clip durations.

**Relevance:** (1) Whether a system with a built-in cycle — pressure then release — can be drama the viewer reads without instruction, and whether brightness can stand in for density so that pressure is visible as light. (2) The evidence is the four videos: one mass, black void, slow continuous motion, no cuts, the same two phases in four variations.

## The post, video by video

The post is https://www.instagram.com/p/DfPxMZRET4A/ — Nov 2, 2026. Caption: "Pressure --> emission". 1,354 likes, 18 comments. 4 slides, all video.

Each video was watched 30+ seconds in the browser (video 4 for about 47 seconds). Pure black background in all four. A luminous blue particle/fluid cloud — deep and electric blue with cyan-white highlights and bright round droplets; fine speckles, filaments, wisps, like ink, smoke, or a living sculpture. Motion is slow, continuous, fluid, with no cuts and no abrupt jumps.

- Video 1: diagonally elongated mass, dense bright-blue clumps top and bottom, a thin white diagonal streak, wispy filaments. Becomes a vertical elongated mass with a dense core upper-middle and a trailing lower lobe, then folds into a C/hook (dense bright head upper-left, tail curving down-right), shedding scattered particles.
- Video 2: compact triangular/wing-like mass, bright cyan-white core centre-left, filamentary tendrils. Spreads into a wide X/cross with two lobes, bright droplets, filaments stretching diagonally. The clearest splitting/emission moment.
- Video 3: the most diffuse and smoke-like. An S-shaped twisted ribbon, dense plume top, broad fan bottom; opens into a broad lacy veil/fan with a bright upper arc, trailing filaments, particles raining down the left. Emission as diffusion, not droplets.
- Video 4: a large curved sheet/sail like a breaking wave or wing, bright blue upper arc, dense speckled interior, trailing lower curl; then a ring/loop (dense lower-left lobe, thin upper arch); later a large arch/hammerhead at top with vertical filaments descending and droplets below.

"Pressure" is the dense, bright, compact core phase. "Emission" is stretching, splitting, spraying, diffusing — droplets and thin filaments escaping, never one explosion.

Audio caveat, important: the artist's bio says "audio-reactive" and the machine-generated description claimed beats, drones, and pulsing tones synced to the motion. The browser could only distinguish speech from non-speech, could not describe pitch, tempo, or instrumentation, and saw no beat-driven pulses in the motion. On video 4, audio was detected for the first ~20 seconds, then nothing played for ~27 seconds while the visuals continued and the control still showed "Audio is playing" — unconfirmed whether the track is short, fades out, or the monitor missed it. Carry "audio-reactive" as the artist's claim, not as observed fact.

No direct video file URLs were exposed; no durations shown; no cuts, text, people, or objects in any video.

## The practice

holotx is a verified creator account, listed as based in Georgia, 34,054 followers, 307 posts, link in bio to linktr.ee/holotx (the link page itself was blocked to this study — its contents are unknown). Bio: "New media artist. Generative, audio-reactive, and immersive art. Commissions open | Tutorials ↓".

His own recent post captions establish the tooling — this is not guessed: he writes about implementing real-time caustics in his own path tracer, adding support for Gaussian splats to his path tracer in TouchDesigner with real-time rendering, and a series called "Chromaquarium"; one post is tagged #touchdesigner. So the work is made in TouchDesigner around a custom GPU path tracer, with particle/Gaussian-splat rendering. No other public site or interview was found in search; the rest of his practice is visible only through the Instagram feed itself.

## Subject

One mass of luminous matter breathing between two states: compressed and released. Pressure in, emission out.

## Visual principle

1. **Two phases, one mass.** The whole piece is a slow cycle: compact/bright/dense, then stretched/dim/diffuse. The title is the structure, not a caption.
2. **Brightness is density.** The dense core glows cyan-white; thin filaments go dim blue. Light encodes how much matter is there, so the eye reads pressure as brightness without any gauge or label.
3. **The black void does the framing.** There is nothing else in the frame, so every filament reads, and the mass has nowhere to hide. The void is also what makes the slow motion hypnotic rather than boring — the eye has one thing to follow.
4. **Continuity is the trust.** No cuts, no jumps. Because the mass never breaks the frame, the viewer accepts it as one living thing rather than a sequence of effects.

**Takeaway:** The title is the structure, not a caption — pressure in, emission out, and the light tells you how much matter is there.

## Computational mechanism

A particle system with two regimes driven by a slow phase oscillator. Compression phase: particles are pulled toward a moving core, density and per-particle brightness rise, the mass compacts. Emission phase: the core splits or sheds, particles are ejected along curl-noise filaments with drag, brightness falls with density. Rendering is additive glowing sprites with bloom on black — brightness per particle is a function of local density, which is what makes pressure visible as light. In the artist's own terms this is a GPU particle/splat system; in the gallery's terms it is a few thousand canvas particles with a phase clock. The audio-reactive version would modulate the phase speed and the emission rate from audio energy bands — the artist claims this; it was not verified in the observed videos.

**Takeaway:** One mass, two regimes, one clock — and pressure is visible because brightness is density.

## Artistic opportunity

The gallery's fluid pieces are mostly watch-only loops or tap-to-disturb systems. This is a system with a built-in drama — a cycle the viewer can read without instruction, pressure then release — and it is the clearest "one mass, two states" mechanism in the three posts. It also pairs naturally with interaction: the viewer's hand becomes the pressure.

**Takeaway:** The cycle is the drama, and the hand can become the pressure.

## Mechanism ideas

1. **Pressure cycle.** A particle cloud breathes between compact core and emission on a slow clock. *Acceptance: over 60 seconds the mass completes at least two full compress/release cycles with visibly distinct phases.*
2. **Split emission.** When core density crosses a threshold, the core splits into two lobes (video 2's X/cross). *Acceptance: at least one split per cycle; lobes re-merge or dissolve, never freeze.*
3. **Filament shedding.** Emitted particles leave thin fading trails rather than dots. *Acceptance: trails visible for 2+ seconds after emission; no hard dots at the tail.*
4. **Drag to pressurize.** Pointer hold compresses the cloud (density and brightness rise); release triggers emission. *Acceptance: holding 3 seconds then releasing produces a visible burst of filaments and droplets.*

## The trio

The three posts Hans sent on Nov 28, 2026 form a small arc. Robertson: hand-drawn density, static, the flock as one body. holotx: live fluid, temporal, one mass in two states. Fuhrer: computed stroke field, static on paper, the wave as an emergent reading. The shared lesson is economy: in all three, one or two variables — density; compression/release; stroke angle and spacing — carry the whole image. Nothing in any of them needs colour, texture, or narrative. The gallery-relevant question each raises is different: Robertson asks whether a still frame can hold three scales of reading; holotx asks whether a cycle can be drama; Fuhrer asks whether the algorithm can be visible in the finished work.
