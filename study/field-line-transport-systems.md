# field-line-transport-systems: Study Notes

**Site:** Field-line transport between centres, a systems study (no single artist). Study carrier declared: a two-dimensional incompressible field built from point singularities (sources of strength Q, vortices of circulation Gamma, counter-clockwise positive) plus uniform flow U, with streamfunction psi (u = dpsi/dy, v = -dpsi/dx), field lines as integral curves of the field, and transport as marks (bundles, dashes, capsules, loops) advected along those curves between centres. Default normalisation in every parent sim: Q = 2pi and Gamma = 2pi, so a lone centre drives speed 1/r; source-sink centres sit at (-1, 0) and (+1, 0) unless a section names otherwise; streamlines are traced by RK4 with arclength step ds = 0.005 (dt = ds/|v|) from a launch ring eps = 0.05, and every transit, width, and closure number names its eps, ds, and stop radius. Parent sims sim1031.py (E1-E10), sim1031b.py (R1-R7), and sim1031c.py (period, threshold, and separatrix refinements) price every mechanism below; renders renders-1031.png (6 panels P1-P6, viewed panel by panel) carry the visual proof. Leg files leg1-canon.md, leg2-corpus.md, leg3-blind.md, relevance.txt, and sim logs live in ~/workspace/fly-watch/1031-field-line-transport-systems/.

**Doorway:** The 651st doorway. Takes up the open question from the amacodingart (#1030) study: sections 5-6 priced two-centre transport across chosen seams (bisector kink, Apollonius circle, interference hyperbolas) in an open plane, and the #1030 log named curve transport as the next question -- when transport runs along curves between singularities instead of across a seam, what do bundle spread, third-party bending, and loop-home closure price at? Carried evidence: W17 field lines between nodes with third-party bending (stated law in the #1030 corpus), W04 straight-chord primitive, W28 exclusion boundaries, W16 Voronoi triple junctions. #1031 is not a multiple of five; #1035 is the next original-reference return. The visual language (thin field lines, bundles, and loops on black) continues the open-plane break from the room studies while replacing #1030's filled bands with one-dimensional carriers, so width, time, and return error become the priced currencies.

**Depth:** Leg 1 inventoried 15 canon sources S01-S15 (FULL/PARTIAL/SNIPPET marked honestly per source), conflicts C1-C7 (vortex sign and doublet 2pi conventions fixed in the Site line above before any sim ran), gaps N1-N8, and derived hooks D1-D10 marked as derivation; its standing negative is that canon prices flux, capture, and periods separately and never prices bundle width as ink, deflection as composition, or closure error as a visible event. Leg 2 inspected 21 works W01-W21 with 18 frames in frames/ (Rankine oval/half-body/cylinder family, Lamb-Chaplygin dipole, simulator-traced dipole/like/unequal/quadrupole nets, UCSB iron-filings photographs of bar, like, and unlike poles, Hobbs Fidenza as negative control, Hoffman 2003 charge drawings including a multi-centre cluster and a six-in-line row; W19-W21 text/spec-inspected only, limitations stated in the leg). Leg 3 (blind) proposed mechanisms M1-M14, tripwire laws L1-L9, and falsifiers F-FLT1 to F-FLT10 from first principles; parent sims test L1-L9 directly. Relevance verdict: HOLDS WITH PRICED ANSWERS on all three arms -- bundle width prices against speed within about 1 percent in the interior (E1/R6), third-party deflection prices as 1/h with a topology-switch threshold Gc about 0.058 h^2 (E4/R4), and loop-home return error prices by integrator order with Euler spiralling across separatrices that RK4 respects (E3/E8/R2). Not accessible and not claimed: any artwork source code for the corpus pieces, reel or sequence motion (stills and simulator frames only), perceptual thresholds for width or deflection legibility, and unsteady (moving-centre) transport, which no leg priced and which the next pick takes up. Two-dimensional density readings from photographs are qualitative (leg 2 states the 1/r against 1/r^2 caveat); every number below comes from parent sims, never from measuring a photograph.

## 1. Bundle width is speed, inverted

A bundle between two neighbouring field lines carries fixed flux dpsi, so its perpendicular width obeys w times |v| = dpsi exactly (leg 1 S05/D1): the bundle is narrow where the field is fast and wide where it is slow, with no other freedom. Parent sim E1 launches a 4-degree bundle (58 to 62 degrees, dpsi = 0.07066 measured against Q dtheta/2pi = 0.06981, the excess being the sink contribution to psi on the launch ring) from source to sink and measures width at nine stations: width times speed holds 0.07068 to 0.07153 across the interior (spread about 1.2 percent of dpsi, the residual being nearest-point width sampling), while width itself runs 0.0035 at the source ring to 0.0478 at midplane and speed runs 20.25 down to 1.48 -- width ratio 13.7 against speed ratio 14.0. The final station at the sink ring reads 0.10321 and is a sampling artefact (both neighbours collapse onto the sink inside one ds step), fenced in F-FLT3. At midplane the widening from the launch ring is priced per launch angle (R6): a 4-degree bundle widens x11.0 at theta = 30 degrees, x13.7 at 60, x20.5 at 90, x41.1 at 120, each with w times speed within 2 percent of dpsi. Width therefore pinches below one pixel near any centre at ordinary canvas scales: at 200 px per unit, a dpsi = 0.07 bundle is 9.33 px wide at speed 1.5, 2.80 px at speed 5, 0.70 px at speed 20, 0.28 px at speed 50 (R6), so line bundles merge into solid fans within r about 0.07 of a unit centre unless the piece seeds by psi and declares its pinch radius. Leg 2 confirms the reading direction in every frame (lines crowd at centres, spread in slow wings, W06/W11/W13) and warns that seeding decides what is seen: uniform-angle seeding and uniform-psi seeding draw different pictures of the same field (E9: on x = 0, speed is exactly 2/(1+y^2), so uniform-psi spacing dy = dpsi/speed crowds lines at y = 0 by a factor 5 against y = 2). **Takeaway:** width is not a style parameter; seed by psi, ledger w times |v| against dpsi, and name the radius where bundles pinch below a pixel.

## 2. Transit geography: circles, a tangent law, and cubic far loops

Equal source-sink streamlines are circles through both centres. The midplane height obeys y(0) = tan(theta/2) up to the launch-ring factor 1.0250 = 1 + eps/2 (R1: measured ratios 1.0250 to 1.0256 at theta 30 to 170 degrees), and the circle top is the excursion radius Rmax = y(0). Transit time (eps ring to eps ring) is priced against that radius (E2/R1): centre-line theta = 5 degrees takes t = 0.667 (analytic integral 0.664), theta = 90 takes 2.079, theta = 120 takes 6.240, theta = 150 takes 47.49, theta = 165 takes 377.4, theta = 175 takes 10181, and theta = 179 does not arrive inside the box at all. Far loops obey t about 0.79 Rmax^3 (t/Rmax^3 measures 0.85, 0.81, 0.79 at Rmax 3.83, 5.81, 11.72; log-log slope 2.87 over Rmax above 1.5, approaching the dipole prediction 3, since far speed falls as 2/r^2 (E7: speed times r^2 tends to 2.00 on both axes) and arc length grows as R). The geography is therefore extreme: half the launch angles (theta below 90) deliver within t below 2.1, while the last 10 degrees of launch angle cost more time than the first 170 combined. A piece that animates transport at constant frame rate without a time ledger will show far bundles frozen and near bundles racing, which is the truth of the field, not a bug -- but it must be declared (leg 1 gap N8, frame time against fluid time). Render P2 shows the fan: six streamlines whose transit times span 0.7 to 47.5. **Takeaway:** transit time is a cubic geography in excursion radius; ledger t(theta) and Rmax, or the animation lies about which deliveries are late.

## 3. Capture is flux arithmetic

Weaken the sink and capture becomes a counting law. With |Qsink|/Qsource = ratio, the captured fraction of source flux equals ratio exactly (E10: measured 0.899, 0.749, 0.497, 0.246 at ratios 0.90, 0.75, 0.50, 0.25 over 179 launch angles), the dividing streamline leaves the source at theta_div = 180 times ratio degrees in the upper half (measured capture maxima 161, 134, 89, 44 degrees against 162, 135, 90, 45), and the stagnation point where escaped flux turns away sits on axis at x = (1+ratio)/(1-ratio) (19.0, 7.0, 3.0, 1.667). Nothing here is tunable by taste: strength ratio alone sets the captured wedge, and the separatrix through the stagnation point is the barrier no streamline crosses (leg 1 S03/S04/S09; leg 2 W08 shows the same law in electrostatics, exactly 8 of 24 lines captured by the -1 charge against +3, and W12 against W13 is the controlled contrast, like poles capturing zero with a void gap, unlike poles capturing across). A competing third sink splits capture by geometry as well as strength (E4): source at (-1,0), sink A at (1,0) full strength, sink B at (0,2) strength g -- B's share of source flux measures 0.100, 0.250, 0.339, 0.467, 0.667 at g = 0.1, 0.25, 0.5, 1.0, 2.0, against the naive g/(1+g) values 0.091, 0.200, 0.333, 0.500, 0.667; position bends the split at small g (B sits over the high-flux midplane) and the naive law only recovers when B dominates. Total sink strength above source strength draws the balance from infinity, so shares are shares of source flux, never of total sink flux. **Takeaway:** capture fractions are flux bookkeeping with a dividing angle and a stagnation address; count captured lines against ratio, and never quote g/(1+g) without the geometry correction.

## 4. Stagnation residence: the logarithmic pause

Near a saddle stagnation point, transport pays in logarithm. Source plus uniform flow (Rankine half-body, U = 1, Q = 2pi) stagnates at x = -1 with strain rate |lambda| = 1 (leg 1 S03/S10/D5). Particles released upstream at (-3, y0) spend t = 1.57, 2.41, 3.41, 4.12, 4.83 inside the stagnation box at y0 = 0.1, 0.05, 0.02, 0.01, 0.005 (E5): each halving of y0 adds about 0.71, matching ln 2 / |lambda| = 0.693, and the fitted slope is 1.14 against the theoretical 1.0, the excess being box-entry definition (fenced in F-FLT6). The separatrix half-width downstream is priced on the same system: y = 1.571 at x = 0, 2.029 at x = 1, 2.289 at x = 2, 2.654 at x = 5, 2.863 at x = 10, tending to pi. Render P5 shows the pile-up: streamlines crowd toward the stagnation cross and the body interior stays empty because the separatrix admits nothing. Leg 2 adds the seeding warning that governs every stagnation picture: the same null reads as an empty void under sparse seeding (W07, W12) or as a dense X-wall under dense seeding (W16, W18), so residence must be ledgered in time, never read off line density. **Takeaway:** the pause at a saddle costs (1/|lambda|) ln(1/epsilon); a piece staging hesitation must ledger epsilon and lambda, and must not let seeding density impersonate dwell.

## 5. Third-party bending: 1/h deflection, sign decides embrace or avoidance

A bystander centre bends the road without touching it. A third vortex at (0, h) deflects the theta = 90 source-sink streamline by shift times h about constant (E4: at G = +0.25 x 2pi, shift = -0.215, -0.157, -0.099, -0.072, -0.046 at h = 1.5, 2, 3, 4, 6, with shift times h = -0.323 to -0.276), the 1/h law of a vortex perturbation speed G/(2pi h) integrated along the transit. Sign is destiny: a counter-clockwise vortex above the centreline (G positive) pushes the streamline down and speeds delivery (at h = 2, G = +1: y(0) 1.025 to 0.631, t 2.079 to 0.999), while a clockwise vortex (G negative) pulls it up toward itself and slows delivery (G = -1: y(0) to 2.906, t to 4.778), with superlinear growth as the streamline approaches the bystander (at h = 3, G = -1 shifts +3.049). Deflection is therefore not a blur or a warp: it is a signed, priced displacement with a transit-time side effect of the opposite sign. This is W17's stated vocabulary in the #1030 corpus (field lines between nodes with third-party bending) and leg 2 W17's cluster frame, where bundles detour around bystander centres and split into captured-beyond against deflected-past with visible territory seams -- the curve-transport successor to #1030's straight seams. Far-field discipline bounds the effect: the source-sink pair itself decays as a dipole (speed 2/r^2, E7), while a lone vortex decays as 1/r, so a vortex bystander out-reaches the pair it bends; influence radii must name which decay is being quoted (F-FLT8). **Takeaway:** bending prices as strength over distance with a sign; ledger shift, h, G, and the transit-time change together, because the bystander always edits the schedule as well as the path.

## 6. Capture threshold: the topology switch at Gc about 0.058 h^2

Push the clockwise bystander harder and bending becomes capture: the central streamline stops passing under the third vortex and winds around it, a topology switch with a measurable threshold. Bisection on winding (R4) locates the switch at |Gc| in (0.109, 0.125) x 2pi at h = 1.5, (0.250, 0.266) at h = 2, (0.547, 0.562) at h = 3, (0.859, 0.875) at h = 4 -- Gc/h^2 = 0.052, 0.064, 0.062, 0.054, so Gc about 0.058 h^2 in 2pi units over h 1.5 to 4. The threshold is a strain criterion, not a speed criterion (Gc/h rises 0.078 to 0.217 across the same range): capture begins when the bystander's velocity gradient at the centreline rivals the base field's strain, creating the stagnation pair that re-routes the streamline. The switch is violent in the ledger: maxy jumps 1.497 to 2.168 at h = 2 and 1.778 to 5.085 at h = 4, transit time jumps 8.95 to 29.34 at h = 4, because the captured streamline must loop the bystander through its slow far field. Below threshold the same knob is a smooth deflection dial (section 5); above it, delivery still succeeds (every swept streamline reached the sink) but by a different route with a different clock. Render P4 shows both regimes at h = 2 (G = -0.5 already wound, G = +1.0 pressed down). No closed form for mixed-type capture exists in canon (leg 1 gap N7); the h^2 law is a measured scaling over four heights, fenced as such in F-FLT7, and pieces must re-bisect Gc at their own geometry rather than importing the coefficient. **Takeaway:** one knob, two worlds, with the border at Gc about 0.058 h^2; stage the switch by bisecting it live, and ledger winding, maxy, and transit on both sides.

## 7. Loop-home closure: periods, shear, and separatrix slowing

Closed field lines come home on a schedule. A lone vortex (Gamma = 2pi) has period T = 2pi r^2 (T = 4pi^2 r^2/Gamma in general, leg 1 S06/D4). The counter-rotating pair at (0, +-0.5) translates at U_pair = 1; in its co-moving frame (U = -1) stagnation points sit at x = +-sqrt(3)/2 = +-0.8660 on axis, the separatrix is psi = 0, and each vortex carries its own closed-loop family (render P3). First-winding periods price the shear (R3): T = 0.139, 0.528, 1.143, 2.097 at launch radii 0.15, 0.3, 0.45, 0.6 from the top vortex, each 2 to 10 percent faster than the lone-vortex T at the same radius (partner and frame assist), rising to T = 5.233 at psi = 0.0108 near the separatrix, where saddle slowing stretches the loop's outer arc. Vortex plus uniform flow shows the same slowing as a divergence: at U = 1 (stagnation (0,1), psi_sep = 1.0), closed-loop periods run T = 0.156, 0.302, 0.540, 0.968, 2.155 as psi - psi_sep falls 0.897, 0.609, 0.386, 0.204, 0.050 (R8), the logarithmic approach to the saddle. Shear dT/dpsi is the visual engine: neighbouring loops lap each other at a priced rate, so a ring of marks winds into a spiral by differential period alone, with no chaos anywhere in these integrable fields (section 8). Leg 2 confirms closure is geometric in every still (W05 Lamb-Chaplygin cells inside r = a, W11 filing arcs) and that no corpus frame prices return error or period -- those ledgers are this study's contribution. **Takeaway:** loops come home at T(psi); ledger period against psi, name the separatrix value, and let shear, not noise, wind the spiral.

## 8. Integrator counterfeit and integrable stretch

The cheapest way to fake transport is to integrate it badly. Euler stepping spirals across streamlines secularly: on a lone vortex, radial drift per period is linear in dt (R2: dr = +0.0536, +0.0288, +0.0150 at dt = 0.01, 0.005, 0.0025 for r = 0.5, with dpsi = -0.102, -0.056, -0.030), while RK4 holds radius to 1e-5 and errs only in phase. In arclength stepping the same split reads as return distance (R2: Euler min-return 0.261, 0.063, 0.031, 0.016 at ds = 0.05, 0.02, 0.01, 0.005 against RK4 0.017 falling to a 0.002 sampling floor). The counterfeit has consequences a viewer can see: in vortex plus uniform flow (U = 0.5), Euler ejects marks from closed loops across the separatrix (maxr 1.33 to 1.57, render P6) where RK4 comes home indefinitely, so an Euler piece stages escape that the field forbids. Stretch tells the complementary truth: these fields shear but do not mix. Source-sink bundle stretch peaks mid-transit and recompresses (E6: stretch 20.7 at mid-transit for theta = 90 falling to 4.4 at the sink ring; theta = 150 peaks at 155.5 then falls to 4.8), finite-time Lyapunov exponents decay toward zero along every trajectory, and vortex-pair loop neighbours oscillate in separation (stretch 29 to 61 to 30) instead of diverging exponentially. Filamentation near saddles is real but algebraic-plus-logarithmic, never chaotic; any piece claiming mixing, turbulence, or exponential splay from steady two-centre fields is counterfeiting. Capsule dashes inherit the same honesty (R7): time-launched dash separation tracks speed times dt within 6 percent (dash length is a speedometer), arclength-launched dashes hold constant length (dash length is a ruler); the two must never be mixed unnamed. **Takeaway:** name the integrator, the step law, and the dash law; Euler escape and steady-field chaos are both fakes, and both are detectable in the ledger.

## 9. What the corpus proves, and what it does not

Leg 2's 21 works divide into canonical systems (W01-W10), material evidence (W11-W13 filings photographs), generative art (W14 Fidenza, W15-W18 Hoffman), and production systems inspected as text only (W19-W21). Five findings bind the sims. (1) Capture is countable in frames and priced by strength ratio (W08: 8/24 lines; W12 against W13 controlled contrast), matching E10's flux law. (2) Third-party bending with a capture split is visible in multi-centre work (W17 cluster: detour, split, territory seams), matching sections 5-6. (3) Loop closure is geometric everywhere and priced nowhere in the corpus; periods and return errors exist only as author measurements in W19-W21 text, which the parent sims now supply. (4) Stagnation visibility is seeding-dependent (void W07/W12 against X-wall W16/W18), matching the E9 seeding law. (5) Bundle pinch/splay alone proves nothing about centres: Fidenza (W14) and W19's angle field show vivid pinch with no centres at all, so centre transport must be credited only where width, capture, or closure ledgers move with centre parameters. Not proven by the corpus: any transit-time or residence pricing (stills carry no clock), any return-error staging, W01's interior source-to-sink transit (hidden inside the oval body), W15's capture fraction (a stated seeding artefact, never to be read as flux), and Fidenza's full-output behaviour (viewed as a studio photograph of a print). Early against recent evolution is thin in this corpus (Hoffman 2003 program drawings against 2021 Fidenza and current simulator frames); the field-line visual language is stable across two decades, and what changes is the ledger, not the line. **Takeaway:** the corpus certifies capture counting, bending splits, and seeding discipline; time, period, and error pricing are new here and must be labelled as measurement, not observation.

## 10. Aesthetic logic

Field-line transport is a delivery service with three currencies: width, time, and homecoming. The eye audits each one. Width: bundles breathe by speed alone, pinching to hairlines at centres and swelling in slow wings, so line density becomes a speedometer the viewer reads without numbers. Time: near deliveries arrive in under a second of fluid time while far loops take thousands, so a single frame contains both the express lane and the exile route, separated by launch angle alone. Homecoming: closed loops return on a shear schedule, lapping each other into spirals, while one integrator step too coarse quietly breaks the promise and ejects the traveller. The bystander is the drama: a third centre that first bends the road by 1/h, then at Gc about 0.058 h^2 steals the route entirely, tripling the journey. The failure mode is the unpriced flow field: pretty streamlines seeded by angle, stepped by Euler, animated at frame rate, claiming transport while width, capture, and closure all drift unledgered -- Fidenza's beauty is real, but it is texture, and this study's pieces must be instruments. Hold the field's parameters few (two centres, one bystander, one seeding law, one integrator), ledger one currency loudly per piece, and let the other two run as named controls. **Takeaway:** stage one transport currency per piece -- width, time, capture, bending, threshold, period, or honesty -- and print its ledger; a flow field without a ledger is decoration.

## 11. Candidates M1-M14

Each candidate separates Subject, Visual principle, Computational mechanism, and Artistic opportunity (parent-priced from sections 1-8; corpus evidence from leg 2; blind forms from leg 3).

### M1. Bundle width law (doorway)
- Subject: one source-sink pair, a psi-seeded bundle in transit.
- Visual principle: flux-tube breathing -- hairline at centres, swell at midplane.
- Computational mechanism: bundle dpsi fixed; width ledgered against |v| at stations; seed law (psi against angle) switchable as control.
- Artistic opportunity: width as a speedometer the viewer can audit station by station.

### M2. Transit-time geography
- Subject: launch-angle fan from one source to one sink.
- Visual principle: isochrone fan -- express core, exiled rim, cubic far loops.
- Computational mechanism: t(theta) and Rmax = tan(theta/2) ledgered; markers released at equal fluid-time intervals.
- Artistic opportunity: lateness as composition; the last 10 degrees cost more than the first 170.

### M3. Separatrix barrier
- Subject: Rankine half-body or oval separatrix with traffic on both sides.
- Visual principle: the line nothing crosses; interior stays empty by law.
- Computational mechanism: separatrix psi value ledgered; test particles released on both sides; crossing count must stay zero under RK4.
- Artistic opportunity: a border with a proof, not a drawing.

### M4. Stagnation residence
- Subject: particles approaching a saddle stagnation point.
- Visual principle: the log-priced pause -- hesitation that grows by ln 2 per halving.
- Computational mechanism: release offset epsilon dial; residence ledgered against (1/|lambda|) ln(1/epsilon); lambda from the Jacobian at the saddle.
- Artistic opportunity: dwell time as a dial with an exact price.

### M5. Third-party bending
- Subject: source-sink transport past one bystander vortex.
- Visual principle: the bystander bends the road; sign decides embrace or avoidance.
- Computational mechanism: shift ledgered against G/(2pi h) scaling; h and G dials; transit-time change ledgered with shift.
- Artistic opportunity: influence at a distance, priced in displacement and delay together.

### M6. Capture threshold
- Subject: clockwise bystander swept through Gc.
- Visual principle: one knob, two worlds -- deflection below, winding capture above.
- Computational mechanism: live bisection of Gc at the piece's geometry; winding, maxy, transit ledgered on both sides.
- Artistic opportunity: a topology switch the viewer can cross and recross.

### M7. Loop-home closure
- Subject: closed loops in a vortex pair or vortex-plus-uniform field.
- Visual principle: coming back to the start, priced in return distance.
- Computational mechanism: first-winding period and return error ledgered per loop; separatrix psi named.
- Artistic opportunity: homecoming as a measurable promise.

### M8. Period shear spiral
- Subject: a ring of marks on neighbouring closed loops.
- Visual principle: differential period winds the ring into a spiral without noise.
- Computational mechanism: T(psi) ledgered per loop; lap count predicted from dT/dpsi; separatrix slowing included.
- Artistic opportunity: a spiral wound by arithmetic, tightening toward the separatrix.

### M9. Integrator counterfeit
- Subject: the same closed loop traced by Euler and RK4 side by side.
- Visual principle: fake escape against true homecoming.
- Computational mechanism: dt/ds dials; radial drift dpsi and return error ledgered per integrator; separatrix crossing flagged.
- Artistic opportunity: honesty as the exhibit; the piece indicts its own stepping.

### M10. Stretch and recompression
- Subject: a material segment advected source to sink.
- Visual principle: stretch peaks mid-journey and recompresses at arrival; no mixing.
- Computational mechanism: segment stretch and FTLE ledgered along transit; peak stretch against launch angle.
- Artistic opportunity: splay that heals -- the anti-turbulence exhibit.

### M11. Flux-density ink
- Subject: full field-line picture seeded uniform in psi.
- Visual principle: line spacing as speedometer across the whole canvas.
- Computational mechanism: seeding law switchable (psi, angle, uniform-y); spacing ledgered against 1/speed at probe lines.
- Artistic opportunity: the whole field readable as a speed map, with the seeding artefact switchable.

### M12. Dipole far-field decay
- Subject: source-sink pair viewed at increasing canvas radius.
- Visual principle: where influence ends -- 2/r^2 against a vortex 1/r.
- Computational mechanism: probe speeds ledgered against r; influence radius (perturbation below 5 percent) computed per centre type.
- Artistic opportunity: reach as a priced horizon, different for pairs and lone vortices.

### M13. Topology switch by strength ratio
- Subject: unequal source-sink swept through ratio 1.
- Visual principle: captured wedge opens and closes; stagnation point walks in from infinity.
- Computational mechanism: ratio dial; captured fraction, dividing angle, stagnation x ledgered against closed forms.
- Artistic opportunity: three worlds (full capture, partial capture, escape) on one dial.

### M14. Separatrix splitting and lobe transport
- Subject: time-periodic perturbation of a separatrix (moving centre).
- Visual principle: the barrier leaks periodically; lobes carry flux across.
- Computational mechanism: requires unsteady field (oscillating centre position or strength); lobe area per period ledgered. No steady-field version exists.
- Artistic opportunity: the first honest leak -- reserved for the moving-centre study, never faked with steady fields.

## 12. Fences F-FLT1 to F-FLT16

F-FLT1: every numeric claim names Q, Gamma, U, centre positions, and frame (lab against co-moving); co-moving results never quoted as lab-frame motion.
F-FLT2: width claims name dpsi and seeding law (psi, angle, or uniform-y); angle-seeded density never quoted as flux density.
F-FLT3: width stations exclude the launch and arrival rings (eps neighbourhoods), where nearest-point sampling collapses; pinch claims name canvas scale in px per unit.
F-FLT4: transit claims name eps, stop radius, and box; non-arrival inside the box is reported as non-arrival, never as infinite time.
F-FLT5: capture claims name ratio, launch-angle count, and stop radius; shares are shares of source flux; g/(1+g) quoted only with its geometry correction.
F-FLT6: residence claims name the stagnation-box definition and lambda; slope fits report the box bias (fitted 1.14 against theory 1.0 here).
F-FLT7: threshold claims re-bisect Gc at the piece's own geometry; Gc about 0.058 h^2 is a measured scaling over h 1.5 to 4 at the studied positions, never a universal constant.
F-FLT8: far-field claims name the decay (dipole 2/r^2 against vortex 1/r) and the radius range fitted; influence radii name their percentage criterion.
F-FLT9: period claims name psi, psi_sep, and the winding detector (first winding against min-return); min-return periods over long traces are sampling artefacts.
F-FLT10: closure claims name integrator, dt or ds law, and step count; Euler escape never staged as field behaviour.
F-FLT11: stretch claims name segment definition and FTLE horizon T; steady two-centre fields never claimed chaotic, turbulent, or mixing.
F-FLT12: dash claims name the launch law (time-launched length tracks speed; arclength-launched length is constant); the two never mixed unnamed.
F-FLT13: corpus claims respect leg 2 limits (W19-W21 text-only, W14 print photograph, W15 seeding artefact, 2D density qualitative); no number is measured from a photograph.
F-FLT14: animation claims name the time mapping (fluid time against frame time) and any time compression; far-loop freezing is declared, never hidden by per-line speed normalisation.
F-FLT15: perceptual claims (legible, crowded, calm) are labelled unpriced; pixel thresholds name canvas radius and scale.
F-FLT16: unsteady mechanisms (M14 lobes, moving-centre capture) are reserved for the moving-centre study; steady-field pieces never stage lobe transport.

## 13. Next pick

Top pick #1032: moving-centre transport (652nd doorway; chained question: when the centres themselves travel -- translating pairs, rotating dipoles, oscillating bystanders -- which steady laws survive in the co-moving frame, and what does separatrix splitting charge per period for the first honest leak across the barrier?). Carried: M14 lobe transport (reserved here under F-FLT16), the co-moving frame discipline of section 7, and the Gc bisection method of section 6, now swept in time. #1035 is the next original-reference return.
