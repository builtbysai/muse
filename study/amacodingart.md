# amacodingart: Study Notes

**Site:** AmaCodingArt (Ama), generative artist working in p5.js; Instagram @amacodingart (910 posts, 23,679 followers at pull time), site amacodingart.com, print shop inprnt.com/gallery/amacodingart. Hans original-reference save genart-027 (Generative Art collection, manifest author amacodingart) is Instagram post CfDr0C6ozU7, 2022-06-20, a carousel whose first frame is a filled disc of nested polygonal bands on black, ringed by a dotted circle and a crown of about 119 radial bars; Hans's saved frame is a crop of that full frame, and all counts below use the full frame (leg 1). Stated constants (2023 randomness post): black background and a fixed colour palette (cream, gold, burnt orange, rust red, teal, mint), p5.js random() confined to per-instance parameters inside fixed structure. Study carrier declared: a ring stack of filled regular polygons with circumradius R_k, order n_k, rotation phi_k, colour c_k, band k drawn as polygon_k minus polygon_{k-1} over black; polygon radius function r(theta) = R cos(pi/n) / cos(((theta - phi) mod 2pi/n) - pi/n). Two-centre extension: two stacks with centres separated by d in an open plane, ring pitch p, seam policies nearest-centre (Voronoi), weighted (Apollonius), and additive (interference). Parent sims sim1030.py (E1-E10), sim1030b.py (S1-S3), sim1030c.py (T1-T6) price every mechanism below; renders renders-1030.png (6 panels, viewed) and renders-1030-seam.png (nearest-centre seam, viewed).

**Doorway:** The 650th doorway. Takes up the open question from the two-vertex-systems (#1029) study: section 7 priced transport between two singularities joined by a room edge -- a shared absorption budget, a mid-edge umbilic seam, phase debt parked along a segment -- and the #1029 log named transport between singularities outside the room as the next question. #1030 is a multiple of five, so the original-reference rule binds: the pick is Hans's Generative Art save genart-027, whose ring stack transports symmetry outward from one centre singularity in an open plane with no wall to pin the field. What does the stack pay per order step, where does it pinch, how do its colour and rotation clocks interfere with its order clock, and when two such centres share one plane, what seam, beat, and ornament laws replace the room edge? The visual language (flat colour rings on black) is a deliberate break from #1026-#1029 room dot and ellipse studies; the doorway chains the question, never the person.

**Depth:** Leg 1 inspected 34 images (28 Instagram thumbnails ig01-ig28, Hans's genart-027 frame, 2 After Kusama blog pieces, the randomness code figure, 1 INPRNT thumbnail, counting crops), kept 30 works W01-W30 spanning 2022-01-15 to 2026-12-04, and read the About page, the After Kusama post, and the Embracing Randomness post end to end. Its key correction: genart-027's full frame is centred with crown and dot ring running 360 degrees, and ray sampling finds 35-40 colour bands with side counts rising 4, 4, 5, 5 to roughly 20-24 at the rim -- about +1 side per 2 bands, not +1 per ring, with a diamond (order 4) centre, not a pentagon. Leg 2 inventoried 28 canon sources S01-S28 (FULL 4, the rest PARTIAL/SNIPPET marked honestly), taxonomy A (single-centre transport) and B (two-centre systems), conflicts, gaps N1-N6, derived hooks D1-D10 marked as derivation. Its standing negative: canon prices rings, seams, and interference separately, and nothing prices polygon-order steps as transport events or two discrete-order stacks colliding (N1, N2). Parent sims price the steps, the pinch, the seam, and the beat; renders were viewed panel by panel. Not accessible: carousel slides beyond frame 1, reel motion (thumbnails only), any artwork source code (per-piece laws are marked STATED or INFERRED in leg 1), and the exact n(r) law of W01, whose post has no caption. Leg files: leg1-corpus.md, leg2-canon.md, relevance.txt, sim logs in ~/workspace/fly-watch/1030-amacodingart/. Relevance verdict: HOLDS WITH CORRECTIONS -- the ring stack is a priced transport record as claimed, but the centre order is 4, the increment is about +1 side per 2 bands, and two-stack collision is unobserved in the artist's corpus (her two-centre vocabulary is field lines and boundaries, W17/W28/W16); the collision laws below are the study's priced extension, fenced as such.

## 1. The stack is a walk through symmetry groups, and turning is conserved

Each ring is a regular n-gon with dihedral symmetry D_n. A stack with orders n_k is a radial walk through symmetry groups, and its invariant is total turning: every ring's exterior angles sum to 2pi, whatever n is (leg 2 A3). The per-ring price of being polygonal rather than round is the sagitta s(n, R) = R(1 - cos(pi/n)), approximately R pi^2/(2 n^2) (D1, E1): at R = 1, s runs 0.5000 (n = 3), 0.1910 (5), 0.1340 (6), 0.0761 (8), 0.0489 (10), 0.0341 (12), 0.0123 (20), 0.0012 (64). Doubling n quarters the debt, so circularization is front-loaded: most of the becoming-round happens in the first steps and rim steps are nearly free. The area ratio (n/2) sin(2pi/n)/pi tells the same story (0.7568 at n = 5, 0.9355 at 10, 0.9984 at 64). One order step n to n+1 pays debt ds = R[cos(pi/(n+1)) - cos(pi/n)] and redistributes turning: per-vertex turning falls by 2pi/(n(n+1)) while total turning stays 2pi (D2, T5). Priced steps: 4 to 5 pays 0.1019 R with turning 90 to 72 degrees; 5 to 6 pays 0.0570 R, 72 to 60; 6 to 7 pays 0.0349 R; 10 to 11 pays 0.0084 R; 16 to 17 pays 0.0022 R; 20 to 21 pays 0.0011 R. The step is a transport event with a price that falls quadratically, which is why W01 reads as diamond at the core and as circle at the rim while never becoming a circle: at canvas radius 400 px a polygon reads as round (sagitta under 0.5 px) only for n above 62.8 (E1), and W01's rim order near 22 still carries sagitta 3.84 px at radius 200 px (T6) -- legible polygon, priced. **Takeaway:** order transport spends a conserved turning budget; the early steps are the expensive, visible ones, and a piece staging order growth must spend its rings where ds is large or ledger the small steps numerically.

## 2. Order steps rupture symmetry; doublings nest

Consecutive orders share no nontrivial rotation: gcd(n, n+1) = 1 always, so D_n and D_{n+1} are maximally non-commensurate (D3). Vertex sets confirm it (E2): at phi = 0 both rings, n to n+1 has exactly 1 exact vertex alignment for every n from 5 to 12, with mean nearest-vertex offset 18.000 degrees (5 to 6) falling to 7.456 (12 to 13) and maximum offset 36.000 to 13.846. The single alignment is the shared vertex on the phi axis; everywhere else the outer ring's vertices fall between the inner ring's. Doubling is the opposite extreme (E2b): n to 2n aligns n of 2n vertices exactly (5 to 10: 5/10, max offset 36.000; 8 to 16: 8/16), because D_n sits inside D_{2n}. Step size is therefore a dial between rupture (+1, strongest break) and nesting (x2, weakest). W01 uses the rupture end: +1 side per 2 bands means half its band transitions are pure colour steps at constant order and half are ruptures, which is why its bands read as continuous colour flow interrupted by geometry events. Her kaleidoscopes sit at the other end (W20-W22: order 5, 6, 8 constant at all radii, copy-around-centre stated), and W22 proves copy order and ring order are independent parameters: about 12-gon centre rings inside an 8-fold frame. **Takeaway:** +1 steps maximally rupture, x2 steps nest, and constant order does not transport at all; name the step law before claiming transport.

## 3. The pinch law: an order step forces a minimum radial ratio

Filled bands between two polygons have angle-varying thickness t(theta) = r_2(theta) - r_1(theta). At R2/R1 = 1.12 the thickness ratios are priced (E3): 5 to 5 aligned, tmin 0.0971 tmax 0.1200 ratio 1.236; 6 to 7, ratio 27.687 (tmin 0.0091, near pinch); 8 to 9, ratio 3.722; 10 to 11, ratio 2.258; 5 to 6, tmin negative (-0.0247) -- the bands overlap, the outer polygon's edge cuts the inner polygon's vertices. The overlap threshold is a law (S2): rings n to n+1 at phi = 0 touch at R2/R1 = 1/cos(pi/(n+1)) up to small off-axis corrections -- 4 to 5: 1.236068 (exact), 5 to 6: 1.148375 against bound 1.154701, 6 to 7: 1.109916 (exact), 8 to 9: 1.064178 (exact), 12 to 13: 1.029928, 16 to 17: 1.017322. The mechanism is the inner vertex meeting the outer apothem. Half-step stagger at constant order obeys the same form (S2b): n to n at phi = pi/n pinches at exactly 1/cos(pi/n) (5: 1.236068; 10: 1.051462). So any stack whose radial ratio per band falls below the pinch ratio for its step law draws self-intersecting bands; above it, band thickness waves with the priced ratio. W01's bands are 5-15 px wide at radius up to 365 px, ratios near 1.02-1.04 per band -- below the 5-to-6 pinch ratio 1.1484 -- which is consistent with its observed structure only because its order increments every second band and its polygons are drawn largest-first as filled shapes, so pinch reads as band thinning to a wedge, not as outline crossing. The render P5 shows both regimes: ratio 1.125 pinches, 1.20 clears. **Takeaway:** radial spacing is not free under order transport; the pinch ratio 1/cos(pi/(n+1)) is the floor, and below it the piece must declare filled-overpaint rendering or accept wedge bands.

## 4. Three clocks: order, colour, rotation

W01 runs three independent clocks. Order: +1 side per 2 bands, 4 to about 22 over 35-40 bands. Colour: palette cycle period about 5-6 bands with recurring thin teal separators, crossing polygon vertices without alignment (leg 1 ray sampling). Rotation: a small phase drift, south vertex migrating east at about 1-2 degrees per band (INFERRED, low-moderate confidence; the stated version of the same law is W10 Perfect, 2025: each echo faded, rotated slightly, and drifted further from the core). Independent clocks compose by least common multiple: colour period 5 against a 12-ring order cycle closes at 60 (E10); colour 7 against 12 closes at 84. Rotation drift closes like a hypotrochoid (D4, E6): drift delta = 2pi u/v cycles in v rings (n = 5, delta 7.2 degrees closes at K = 10; delta 9 degrees at K = 8; n = 8, delta 5 degrees at K = 9), and irrational delta never closes, equidistributing into shimmer. Crown and dot ring are further clocks: about 119 bars (angular scan at r = 560) and 28 dots (r = 455) in W01's full frame. Bar-to-order aliasing is priced by gcd (E7): M bars against order n align gcd(M, n) bars per revolution with beat period M/gcd bars (M = 60, n = 5: 5 aligned, beat 12; M = 60, n = 7: gcd 1, beat 60, no alignment rhythm). W18 (polar hatch disc) is the cell analogue of the order clock: cells per ring grow proportional to r at constant arc length, about 22 rings, colour banded by radius with soft transitions -- order transport with the chord held constant, the exact alternative W01 refutes (its chord grows 53 to 99 px). **Takeaway:** a ring stack is three clocks, not one; closure, beat, and shimmer are lcm arithmetic, and each clock must be named before any periodicity is claimed.

## 5. Two centres in an open plane: three seam laws

Remove the room and two stacks meet under one of three seam laws (leg 2 D9). (i) Nearest-centre (Voronoi): equal growth rates give the straight bisector. The director kink along the seam is priced (S1): at distance |y| from the midpoint on the bisector of centres d apart, the angle between the two radial directors follows 2 atan(d/(2|y|)) in vector form, with director kink 90 degrees at |y| = d/2, 53.13 at |y| = d, 22.62 at |y| = 2.5 d, healing to 0 far away and head-on (180 vector, 0 director kink, crest-to-crest) at the midpoint. The seam render shows the kink: rings bend at the bisector and colour/order mismatch is visible along it. (ii) Weighted growth (Apollonius): ring-index equality dist1/dr1 = dist2/dr2 with ratio lam bends the seam to a circle, centre (1 + lam^2)/(lam^2 - 1), radius 2 lam/|lam^2 - 1| in d = 2 units (E4): lam 1.25 gives centre 4.5556 radius 4.4444; lam 1.5 gives 2.6000/2.4000; lam 2.0 gives 1.6667/1.3333. (iii) Additive interference: rings cross, and nodal hyperbolas |r1 - r2| = (m + 1/2) p number floor(d/p - 1/2) + 1 branches (T3): d = 2, p = 0.18 gives 11; d = 5 gives 28. Ring-crossing pairs are plentiful: 158 of 225 (k1, k2) pairs cross at d = 2, dr = 0.18 (E5). Charge bookkeeping replaces the room wall (D8, E9): one centre carries director index +1 (vector winding 2pi), a large loop around two same-sign centres also totals +1 in nearest-centre director terms because the far field is radial from the pair's midpoint, and the seam carries the compensating saddle structure priced by the kink profile. Her corpus prices the boundary versions, not the collision: W17 field lines between 7 nodes with third-party bending (STATED), W28 exclusion-radius nearest-centre colouring, W16 Voronoi cells with triple junctions. No kept work collides two growing-order stacks; sections 5-6 are the study's extension into that unobserved territory. **Takeaway:** outside the room the seam is chosen, not given: bisector, Apollonius circle, or interference hyperbolas, each with its own kink and count laws.

## 6. Seam ornament, beat field, and the morph carrier

Where two stacks meet, their orders at the seam decide the ornament. Shared vertex directions between orders n1 and n2 number gcd(n1, n2), and seam pattern density scales with lcm(n1, n2) (D6, T2): (5, 6) gives gcd 1, lcm 30 -- ornament-free, dense; (6, 9) gives 3/18; (8, 12) gives 4/24; (5, 10) gives 5/10, fully nested; (7, 11) gives 1/77, the densest coprime seam. At the midpoint of centres d = 2 apart with pitch 0.18, each stack is at ring index 5.556 (E5), so an n = 5 + k stack arrives at the seam near order 10-11 from both sides; coprime arrivals (10, 11) give the ornament-free seam, commensurate arrivals (10, 10) give aligned vertices. The moire beat between two ring fields is local (D5, T1): D = p1 p2 / sqrt(p1^2 + p2^2 - 2 p1 p2 cos theta), finest on the centre line (D = p/2 at theta = 180 degrees), D = p at 60 degrees, 1.93 p at 30 degrees, infinite at theta = 0 where the fields run parallel; unequal pitches add the far-field pitch-beat p1 p2/|p1 - p2| (0.18/0.20 gives 1.80). Transporting a vertex across an order step needs a carrier (D7, T4): radial interpolation between r_n(theta) and r_m(theta) carries vertex identity by angle, not index; max radial deviation is 0.2361 for 5 to 6 (at theta = 180 degrees), 0.1519 for 6 to 7, and the mid-morph shape's radial range (1.0000 to 1.1654 for 5 to 6) exceeds both parents' apothem-to-vertex span, so the morph bulges -- a priced artefact any animated order step must declare. **Takeaway:** the seam's ornament is gcd arithmetic, its beat is a field with a priced minimum on the centre line, and morphing across a step bulges by a measurable amount.

## 7. What the corpus proves, and what it does not

Leg 1's 30 works divide into ring stacks (W01, W03, W04, W18, W19, W22, W24, W28), copy-around-centre systems (W09, W13, W20-W23), plural-centre transport (W04, W16, W17, W28), field-under-pattern systems (W02, W06, W11, W12, W27), and shading-by-marks systems (W13, W15, W29). Five findings bind the sims. (1) Order growth is real and early: W01 (June 2022) already transports order 4 to about 22, drew 524 likes against 50-93 for neighbours, and refutes constant-chord growth (chord 53 to 99 px). (2) Colour and order clocks are independent in W01 and in the stated method (W08 code: colour index by random() inside fixed structure). (3) Rotation drift per ring is stated vocabulary (W10) and inferred in W01 at 1-2 degrees per band. (4) Copy order and ring order are independent parameters (W22: 12-gon rings in an 8-fold frame; W23: order 3 centre, 8 satellites decorrelated by design). (5) Two-centre transport in her work is field lines, exclusion boundaries, and Voronoi borders -- never stack collision. Not proven: W01's exact n(r) law (band-index fits the 4,4,5,5 pairing; round(c sqrt(r)) cannot be excluded on counts alone), any motion (reels are thumbnails), carousel variants, and any perceptual threshold for pinch, seam kink, or beat visibility. The sims' pinch law explains W01's wedge-thin bands only under largest-first filled rendering; outline rendering at her spacings would cross. **Takeaway:** the corpus certifies order transport, independent clocks, and boundary-style two-centre laws; the collision regime is priced here for the first time and must be labelled as extension, not observation.

## 8. Aesthetic logic

A ring stack is a journey with a budget. The eye travels outward and audits the centre's promise: symmetry spent step by step, turning conserved, debt falling quadratically, until the rim is almost a circle and the core is still a diamond. The beauty available is expenditure made visible: a 5-to-6 step that pays 0.057 R and ruptures every vertex alignment but one; bands that thin to wedges where the pinch law bites; colour crossing vertices on its own clock so the disc never quite repeats; a crown whose 119 bars beat against the rim order with no shared rhythm. Two centres double the audit: the seam is where two budgets meet, and its ornament is arithmetic -- coprime orders meet clean, commensurate orders interlock, and the kink heals with distance at a priced rate. The failure mode is the unpriced stack: rings whose order, colour, and rotation all change at once with no law named, reading as decoration rather than transport. Her strongest work avoids it by holding two constants (black ground, fixed palette) and letting exactly one clock run loud at a time. **Takeaway:** stage one transport currency per piece -- step, pinch, drift, seam, beat -- and ledger it; hold the other clocks flat or name their periods.

## 9. Candidates M1-M14

Each candidate separates Subject, Visual principle, Computational mechanism, and Artistic opportunity (parent-priced from sections 1-6; corpus evidence from leg 1).

### M1. Order-step stack (doorway)
- Subject: one centre, rings of rising polygon order on black.
- Visual principle: symmetry order as radial gradient; diamond core, near-circle rim.
- Computational mechanism: n_k = 4 + floor(k/2), K = 24 rings, R_k geometric or linear; per-step ledger prints ds, turning, sagitta; colour period 5 named separately.
- Artistic opportunity: the transport itself is the picture; early steps visibly expensive, rim steps free.

### M2. Pinch threshold crossing
- Subject: two adjacent rings, n to n+1, radial ratio swept through 1/cos(pi/(n+1)).
- Visual principle: bands thin to wedges, then overlap; a geometric phase change at a priced ratio.
- Computational mechanism: ratio dial {1.08, 1.1484, 1.20, 1.30} at 5 to 6; thickness profile t(theta) ledgered; filled vs outline rendering declared.
- Artistic opportunity: a threshold the viewer can cross and watch bands break.

### M3. Band-thickness wave
- Subject: one transition pair at fixed ratio, thickness varying around the circumference.
- Visual principle: the band breathes -- thick where vertices align, thin where they interleave.
- Computational mechanism: t(theta) computed from both radius functions; ratio max/min ledgered per transition (6 to 7: 27.687 at 1.12).
- Artistic opportunity: thickness as a waveform portrait of the step.

### M4. Vertex misalignment field
- Subject: vertex sets of consecutive rings, offsets drawn as ticks.
- Visual principle: rupture made countable -- one alignment, the rest interleaved.
- Computational mechanism: nearest-vertex offset per outer vertex; mean/max ledgered (5 to 6: mean 18.000, max 36.000); x2 control with n alignments.
- Artistic opportunity: commensurability as a visible rhythm that breaks at +1 steps.

### M5. Rotation-drift closure
- Subject: constant-order stack with per-ring rotation drift.
- Visual principle: locked rosette vs dense shimmer, decided by rationality of delta.
- Computational mechanism: phi_k = k delta; delta stops rational (7.2, 9, 36 degrees) and irrational (golden angle); closure period K ledgered.
- Artistic opportunity: closure as a number-theoretic event the viewer can dial.

### M6. Bisector seam kink
- Subject: two stacks, nearest-centre seam.
- Visual principle: rings kink at the bisector; kink heals with distance from midpoint.
- Computational mechanism: nearest-centre assignment per pixel/ring segment; kink angle ledgered against 2 atan(d/(2|y|)) form; d dial.
- Artistic opportunity: a seam with a priced profile, sharp at centre, invisible far away.

### M7. Apollonius seam bend
- Subject: two stacks with unequal ring pitch.
- Visual principle: the seam curves into a circle around the faster centre.
- Computational mechanism: ring-index equality seam; lam stops {1.0, 1.25, 1.5, 2.0}; centre/radius ledgered against closed form.
- Artistic opportunity: growth-rate difference drawn as geometry.

### M8. Seam ornament by gcd
- Subject: two stacks arriving at the seam with orders (n1, n2).
- Visual principle: coprime orders meet clean; commensurate orders interlock at shared vertices.
- Computational mechanism: order-pair stops (5,6), (6,9), (8,12), (5,10), (7,11); shared directions = gcd, density = lcm, ledgered.
- Artistic opportunity: number theory as ornament, switchable by one integer.

### M9. Beat field between stacks
- Subject: additive interference of two ring fields.
- Visual principle: moire fringes finest on the centre line, coarsening away from it.
- Computational mechanism: summed ring fields; local beat D(theta) ledgered (p/2 at 180 degrees, p at 60); pitch-mismatch control 0.18/0.20.
- Artistic opportunity: a beat with a geography, not a uniform texture.

### M10. Nodal hyperbola count
- Subject: interference nodes between two centres.
- Visual principle: hyperbolic node lines whose count is set by d/p.
- Computational mechanism: |r1 - r2| = (m + 1/2) p loci; d dial; branch count ledgered against floor(d/p - 1/2) + 1.
- Artistic opportunity: counting as composition -- each d stop adds branches at priced thresholds.

### M11. Bar-crown aliasing
- Subject: radial bar crown over a polygon rim (W01's outer clocks).
- Visual principle: bars align with vertices or beat against them by gcd.
- Computational mechanism: M bars, rim order n; stops (60,5), (60,7), (64,8); aligned count and beat period ledgered.
- Artistic opportunity: the crown as a second transport record wrapped around the first.

### M12. Morph across an order step
- Subject: one ring morphing n to n+1 by radial interpolation.
- Visual principle: vertices are born by angle, not by index; the morph bulges mid-way.
- Computational mechanism: r_t = (1-t) r_n + t r_m; bulge ledgered (5 to 6 max deviation 0.2361); t dial, no autoplay claim.
- Artistic opportunity: the step as a continuous event with a priced artefact.

### M13. Charge and loop audit
- Subject: director field of one and two centres, loops drawn.
- Visual principle: winding totals that must balance; seam saddle as the compensating defect.
- Computational mechanism: director winding integrals on loops (one centre +1, pair far field +1, seam kink profile); loop radius/centre dials.
- Artistic opportunity: topology audited live, the open plane's substitute for the room wall.

### M14. Three-clock closure
- Subject: order, colour, and rotation clocks composed.
- Visual principle: the stack repeats only at the lcm of its clocks; below that, every ring differs.
- Computational mechanism: periods (order 2 bands, colour 5, drift K) composed; closure ring ledgered (5 and 12 give 60); single-clock controls.
- Artistic opportunity: non-repetition with an exact expiry date.

## 10. Fences F-ACR1 to F-ACR16

F-ACR1: order claims name n_k law (band-index, radius, or chord) and counting method; W01 counts are approximate at the rim (20-24).
F-ACR2: sagitta and step prices name R normalization; ds values are per unit R unless R is printed.
F-ACR3: pinch claims name rendering mode (filled largest-first vs outline); below pinch ratio, outline bands cross.
F-ACR4: thickness claims name R2/R1 and phi offset; aligned and staggered transitions never mixed unnamed.
F-ACR5: alignment claims name phi of both rings; the single +1 alignment sits on the shared phi axis.
F-ACR6: closure claims name delta rationality; irrational drift is shimmer, never closure.
F-ACR7: seam claims name the seam law (bisector, Apollonius, interference); kink values name d and |y|.
F-ACR8: ornament claims name (n1, n2) at the seam, not at the centres.
F-ACR9: beat claims name theta convention and pitches; D = p/2 holds on the centre line only.
F-ACR10: nodal counts name d and p; branch formula floor(d/p - 1/2) + 1.
F-ACR11: crown claims name M and rim n; W01's 119 bars and 28 dots are angular-scan counts, not stated parameters.
F-ACR12: morph claims name the carrier (radial interpolation); bulge values are carrier-specific.
F-ACR13: winding claims name loop centre, radius, and director vs vector convention.
F-ACR14: corpus claims respect STATED vs INFERRED marks from leg 1; W01 has no caption, its law is inferred.
F-ACR15: two-stack collision is study extension, unobserved in the artist's corpus; never attributed to her work.
F-ACR16: perceptual claims (legible, shimmer, clean) are labelled unpriced; pixel thresholds name canvas radius.

## 11. Next pick

Top pick #1031: field-line transport between centres (651st doorway; chained question: when transport runs along curves between singularities instead of across a seam, what do bundle spread, third-party bending, and loop-home closure price at?). Carried: W17's stated bending law, W04 straight-chord primitive, W28 exclusion boundaries, W16 Voronoi triple junctions. #1035 is the next original-reference return.
