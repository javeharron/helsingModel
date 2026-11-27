# helsingModel

HELSING — Methods and Results

HELSING is a manually cycled, 3D-printed repeating pistol crossbow blaster built around compliant mechanisms (structures that move by elastic deflection instead of pinned joints or bearings). It fires 13 mm × 40 mm, ~1 g darts (foam, and dimensionally/mass-matched PLA), is printed in PLA on a Bambu Lab A1 mini, and has a measured muzzle velocity of 5.0 ± 0.6 m/s.
This document is written from the four project archives (`helSing.v.0-cadFiles.zip`, `helSingMedia.zip`, `helSingScripts.zip`, `helSingDocuments.zip`) and the project brief. Every statement carries an evidence tag, and anything the files do not support is marked not specified in the provided files.

Tag	Meaning
[BRIEF]	Stated in the project brief; not independently verifiable from the files
[CAD]	Measured by me directly from the supplied STL/3MF/FCStd meshes
[SCRIPT]	Read from, or reproduced by running, the supplied scripts (`analysis.py` re-run in a scratch copy; output matched the report)
[DOC]	Claimed in the prior report / user guide (PDF, DOCX); a model estimate unless stated
[MEDIA]	Observed in the photos or video
[NS]	Not specified in the provided files
---
1. Methods
1.1 System architecture and design modifications
The design has three layers. Each is attributed to its source and tied to the files that evidence it.
Layer	Origin	What it is	Evidence
A. Baseline crossbow	Earlier session [BRIEF]	A single printed-flat compliant body: two tapered PLA limb flexures (62 mm long, 48 mm tall, 2.0 mm root thickness tapering to 1.0 mm), two integral 2.2 × 16 mm strips acting as the "string", a print-in-place slider (0.4 mm side clearances), a 13.6 mm-wide dart channel, a cantilever sear beam with a hook (3° self-locking catch face, ~40° lead-in ramp), and a pull tab. Cocked by hand-drawing the slider back 36 mm.	`params.py`, `geom.py`, `solver.py`, `analysis.py` [SCRIPT]; `helSingReport.md` §1–7 [DOC]; `helSing.v.0-mainBow1.stl/.3mf` [CAD]
B. Compliant-spring latch pack	User [BRIEF]; confirmed by the report [DOC]	A serpentine spring pack added to the latch: a left frame tied to the rear block, 3 serpentine rows × 6 strands = 18 strands (1.5 mm wire, 4.5 mm pitch, 15.95 mm row height), and a right bar that extends the old pull tab and carries the hook and beam tip. It sits mechanically in parallel with the sear beam. The sear beam, hook and pull tab are baseline parts; the user's addition is the pack.	`params.py` (`SPR_*`) and `geom.spring_ops()` [SCRIPT]; report §8 [DOC]; the three serpentine rows are visible in photos 1 and 3 [MEDIA]; present in `mainBow1` [CAD]
C. Top-mounted box magazine	User [BRIEF]	Two additional printed bodies, `megaMag1` and `magTop2`, that sit above the channel.	`megaMag1`/`magTop2` STL and 3MF [CAD]; box visible in all photos and the video [MEDIA]. Not present in any script, in the report, or in the user guide.
Why the pack exists [DOC]: the original sear beam alone could not hold the bow cocked. The report models a 5.8 N hold load applied 3–5 mm off the beam axis, giving a hook lift of 1.6–2.0 mm against 2.4 mm of tooth engagement (3.1° hook rotation, which cancels the 3° catch relief). With the pack, the model gives 0.036 mm lift and 0.06° rotation [SCRIPT: reproduced, `hook_lift_with_pack_mm` = 0.036, `hook_rot_with_pack_deg` = 0.062]. The report itself states this is the most plausible mechanism, not a confirmed diagnosis.
Attribution note. The brief describes the user's work as "an on-bow trigger assembly incorporating compliant springs." The files show that the pull bar, sear beam and hook already existed in the baseline. The user-designed element is the compliant spring pack that stiffens the latch and returns the bar. This document uses "compliant-spring latch/trigger pack" for layer B. If the project wants "trigger assembly" to mean the whole latch system, the README should say so explicitly.
Cycling model. The magazine converts the single-shot baseline into a repeater [BRIEF]. The guide documents only single-dart loading (dart laid on the tongue ahead of the slider). The magazine feed path (how a dart moves from the magazine onto the tongue or into the channel) is not documented anywhere in the provided files [NS]. The CAD shows a floor opening in the magazine over the channel region (see 1.2), which is consistent with gravity feed, but that is an inference.
1.2 CAD inventory and cross-checks
Files in `helSing.v.0-cadFiles.zip`:
File	Content [CAD]
`helSing.v.0.FCStd` (+ `.FCBak`)	FreeCAD document with four `Part::Feature` solids labelled `megaMag1`, `magTop2`, `mainBow1`, `mainBolt0`. These are static shapes, not a parametric feature tree. The `.FCBak` is an autosave backup of the same document (it differs from the `.FCStd` byte-wise).
`…-mainBow1.stl` / `.3mf`	Bow body including the spring pack
`…-megaMag1 (Solid).stl` / `.3mf`	Magazine box
`…-magTop2 (Solid).stl` / `.3mf`	Two-prong part that mates with the magazine
`…-mainBolt0.stl` / `.3mf`	Dart-like "bolt" (presumed to be the PLA dart; see 1.4)
Mesh measurements (millimetres; vertex coordinates read directly; volumes by signed-tetrahedron sum; all meshes have zero non-manifold edges; each STL/3MF pair agrees on triangle count, bounding box and volume):
Part	Triangles	Bounding box (X × Y × Z)	Extents	Mesh volume
`mainBow1`	11,944	158.0 × 158.0 × 48.0	x −96…62, y −79…79, z 0…48	75.02 cm³
`megaMag1`	272	60.0 × 80.5 × 39.0	x −2…58, y −58.5…22, z 16.5…55.5	41.47 cm³
`magTop2`	76	47.0 × 31.5 × 39.0	x 11.5…58.5, y −87.5…−56, z 16.5…55.5	12.21 cm³
`mainBolt0`	914	12.48 × 12.49 × 38.38	upright, z 0…38.38	2.86 cm³
Coordinate frame. `mainBow1`, `megaMag1` and `magTop2` share one assembled-pose frame (X forward, Y lateral, Z up). The `magTop2` 3MF stores a local mesh plus a build transform (translation −0.5, 2.5, 36.5 mm) that places it at the same pose as its STL. `mainBolt0` is modelled standing along Z at the origin, so it is a part file, not an assembled pose.
Scripts ↔ CAD. I rasterised `geom.build_ops()` (the 2D polygon operation list behind the generator) and the `mainBow1` mesh on the same 0.25 mm grid. Intersection-over-union was 0.996–0.997 at z = 1, 5.25, 8, 12 and 15.5 mm, and 1.000 at z = 16.5, 20, 30 and 47 mm. Residuals were 5–8 mm² out of ~3,500 mm². So the supplied FreeCAD/STL body is, to within rasterisation, the generator's as-built geometry including the spring pack. The bounding box (158 × 158 × 48) and the volume (75.02 cm³, matching the guide's "75 cm³") are consistent with the guide. How the FreeCAD file was produced from the scripts is not specified [NS]: the report says `build_cq.py` was never run, and no CadQuery STEP/STL output is in the archive.
Magazine geometry (0.25 mm raster; resolves ~0.25 mm):
Thin-walled box with walls ≈ 1.75 mm thick (e.g. x = −1.9…−0.1, 10.1…11.9, 56.1…57.9 mm at y = −20, z = 20).
Clear interior length along X between the inner walls ≈ 44.2 mm (x = 11.9…56.1), versus the 40 mm dart length.
A closed top plate (solid at z = 55, absent at z = 50) and a floor plate (solid at z = 17, absent at z = 20).
A floor opening ≈ 16.2 mm wide in Y (y = −7.1…9.1 at x = 35), which spans the 13.6 mm channel.
`magTop2` extends from y = −56 to −87.5, about 29 mm beyond the −Y end of the box. In photos 1 and 3 this appears as two prongs protruding from the box edge [MEDIA]. Its function is not documented [NS].
Magazine capacity (number of darts) is not specified [NS].
Fit between magazine and bow (0.5 mm voxel interference test):
The magazine floor sits at z ≈ 16.5, 0.5 mm above the body top (z = 16, the report's `ZW`). Vertical clearance is therefore ~0.5 mm.
The only bow–magazine overlap is 157 mm³, confined to one voxel row at y ≈ 10.75 mm, x = 0.25…9.75 mm, z = 16.75…47.75 mm. That is the magazine's +Y wall against the limb root block (x 0…10, y 10.3…17). This is the only place where the CAD shows interpenetration or contact, so any friction fit must act here (or elsewhere on faces that were not resolved). The interference depth is below the grid resolution and cannot be quantified [NS]. There is no clearance or interference parameter in any script or document [NS].
`magTop2` does not overlap the bow. It overlaps the magazine by ~51 mm³ (a mating region).
Assembled-pose envelope (bow + magazine + prongs): ≈ 158 × 166.5 × 55.5 mm (x −96…62, y −87.5…79, z 0…55.5). This is derived by me from the CAD extents.
1.3 Materials and additive manufacturing
Material: PLA [BRIEF]. The prints in the photos and video are orange PLA [MEDIA]. Brand, grade and filament lot are [NS].
Printer: Bambu Lab A1 mini [BRIEF]. The report cites a 180 × 180 × 180 mm build volume from a third-party comparison (All3DP) and says it was not checked against Bambu's own spec page [DOC]. The bow's 158 × 158 mm footprint leaves 11 mm per side.
Print orientation of the bow: flat, Z up, no supports [DOC recommendation; consistent with the `mainBow1` 3MF, which sits at z = 0…48 with an identity transform [CAD]]. Flat orientation puts all bending loads in-plane, along the layers.
Magazine parts: The 3MFs store them in assembled pose (not bed-placed). Print orientation for `megaMag1` and `magTop2` is [NS]. `mainBolt0` is modelled upright (axis along Z).
Slicer settings actually used for the prototypes: [NS]. The guide gives recommended settings (0.20 mm layers, 4 wall loops, 100 % sparse infill, slice-gap-closing radius 0, elephant-foot compensation 0.1–0.2 mm, outer wall ~60 mm/s, no brim on moving parts, dry PLA). These are design guidance, not a record of what was printed. Layer height, nozzle size, temperatures, infill, print time and filament usage for the physical prints are not in the files.
Print-in-place features [DOC; geometry confirmed by `geom.py`]: slider clearances 0.4–0.5 mm in XY and 0.5 mm in Z (crossbar bridge); 0.55 mm row-to-row gap and 3.0 mm strand-to-strand gap in the spring pack. The report identifies the 0.55 mm gap as the main print risk (fusing/strings).
Material parameters used in the models [SCRIPT `params.py`]: E_XY = 2,900 MPa, UTS_XY = 47 MPa, failure strain 1.75 %, density 1.24 g/cm³, friction μ = 0.35. These come from literature cited in the report, not from tests of this printer or filament. The 0.7 % sustained and 1.0 % transient strain allowables are stated engineering judgement.
Assembly: The bow is a one-piece print with print-in-place slider. The magazine is attached by friction fit [BRIEF]. No fasteners, adhesives or fit tolerances are specified in the files [NS].
Mass: no measured mass of any printed part [NS]. The guide gives "about 93 g maximum" for the bow, computed as 75 cm³ × 1.24 g/cm³ at 100 % fill. That is an upper bound, and it matches the `mainBow1` mesh volume. By the same arithmetic the magazine meshes add at most ≈ 51 g (`megaMag1`) + 15 g (`magTop2`), but the guide predates the magazine and does not include them.
1.4 Projectile and test setup
Projectiles [BRIEF]: 13 mm diameter × 40 mm long, ~1 g, in two types: foam darts and PLA darts matched in dimension and mass.
Guide's dart envelope [DOC]: 13 mm × 40 mm, 0.75–1.4 g. The channel is 13.6 mm wide (0.3 mm per side) [SCRIPT `CH_HW` = 6.8].
`mainBolt0` (presumed PLA dart) [CAD]: 12.48 mm diameter × 38.38 mm long, i.e. ≈ 0.5 mm under diameter and ≈ 1.6 mm under length relative to the stated 13 × 40. Its cross-sections show a 3 mm solid base disc (z 0–3), then a tube with ≈ 4 mm bore radius (wall ≈ 2.2 mm), and a thin ≈ 1.2 mm wall over the last ~2.4 mm. Mesh volume is 2.86 cm³. At the guide's 1.24 g/cm³ and 100 % fill that is ≈ 3.5 g, so a ~1 g printed dart implies a much lower effective fill or different geometry than the one in the file. The print settings and measured mass of the PLA darts are [NS]. The link between `mainBolt0` and the PLA dart is an inference from its shape and name.
Foam dart source/brand, density, tail design: [NS].
Manual cycling workflow [DOC, single-dart procedure; no magazine steps]:
Hold the rear block, pinch the two slider legs, and draw the slider straight back 36 mm until the hook clicks behind the tooth.
Load a dart on the 9 mm × 5 mm tongue ahead of the slider (the guide says to keep the bow level, because the tongue has no side walls).
Pull the bar outward ≈ 3.5 mm to release the hook and fire.
Wait for the limbs to stop, then re-cock.
The guide also gives a break-in procedure (partial draws, a latch-hold test, a spring-scale trigger-pull check, first shots with the lightest dart at a backstop ≥ 2 m away). Whether any of it was carried out is [NS].
Measurement method for muzzle velocity: a ballistic chronograph was used [BRIEF, user-confirmed]. The chronograph make/model, its sensor type and calibration, the muzzle-to-sensor distance, the number of shots per dart type, the dart masses actually used, and what "± 0.6 m/s" denotes (standard deviation, range or uncertainty) are all [NS]. No chronograph readout, photo or log is in the media archive.
Evidence available in the media [MEDIA]:
`helsingphoto1.jpg` (4080 × 1824): bow resting on a wooden table beside a 12 in / 30 cm ruler, uncocked (limbs straight), magazine box on the muzzle side of the limbs.
`helsingphoto3.jpg` (4080 × 1824): the same arrangement cocked (limbs visibly bowed rearward, slider retracted at the spring-pack block). This photo has no ruler.
`helsingphoto2.jpg` (1824 × 4080): bow held in one hand against a wall.
`helsingVideo.mp4`: H.264 848 × 480 (stored rotation −90°, so displayed portrait), 39 video frames, 1.301 s, ≈ 29.97 fps, AAC audio. Hand-held. The bow is held in one hand with the magazine on top. No scale reference or dart track is usable for velocity (see 2.1).
---
2. Results
2.1 Ballistic performance
Headline figure [BRIEF]: muzzle velocity 5.0 m/s ± 0.6 m/s, for ~1 g, 13 × 40 mm foam and PLA darts.
For context, arithmetic from the brief's numbers (not additional measurement): ½mv² at 1.0 g and 5.0 m/s = 12.5 mJ; the ± 0.6 m/s band gives 9.7–15.7 mJ.
Model predictions from the prior report/guide [DOC; every figure reproduced by re-running `analysis.py` [SCRIPT]]:
Dart mass	Freshly cocked	After long hold (15 % relaxation assumed)	Dart kinetic energy (fresh)
0.75 g	5.27 m/s	4.84 m/s	10.4 mJ
1.00 g	5.14 m/s	4.72 m/s	13.2 mJ
1.40 g	4.95 m/s	4.55 m/s	17.2 mJ
Underlying model values [SCRIPT]: stored energy 71.3 mJ at 36 mm draw; draw force 5.82 N; effective moving mass 5.11 g; assumed rub force 0.10 N.
Reading the two together. The measured 5.0 ± 0.6 m/s (4.4–5.6 m/s) overlaps the model range 4.55–5.27 m/s for 0.75–1.4 g darts, so the measurement does not contradict the model. It is not a validation of it either, because:
the brief names the instrument type (a ballistic chronograph) but gives no sample count, no sensor distance or setup details, and no definition of the ± term;
foam and PLA are pooled into one figure, and a per-material split is [NS];
the model treats foam and PLA identically except through dart mass (a single assumed 0.10 N rub force), so it cannot predict a foam-vs-PLA difference;
the model's inputs (E, relaxation, friction, slider mass) are assumptions and literature values, not measurements of these prints;
the guide's "about 5 m/s" is a model prediction written before any measurement and should not be cited as a measured result.
Video analysis. `helsingVideo.mp4` cannot yield a velocity. It is 1.30 s of hand-held, moving-camera footage with no calibrated scale, and I could not identify a dart in flight in the frames I reviewed (a contact sheet of all 39 frames plus three full-resolution frames). A small orange object appears on the bedding in the later frames, which could be a landed dart, but this is unverified. The audio track has one clear transient at about 0.15–0.30 s (RMS ≈ 1,600–3,100 against a baseline under 20), consistent with a shot or the slider hitting its stop, but I cannot confirm what it is. At 29.97 fps a 5 m/s dart moves ≈ 0.17 m per frame, so a speed estimate would need a known length scale in the dart's plane. None is visible.
Drop and range. The guide's no-drag figures: ≈ 0.2 m fall in the first metre and ≈ 0.75 m over two metres at 5 m/s, and a 45° upper bound of ≈ 2.5 m [DOC; the first two reproduce from ½gt²]. No range or accuracy measurements are in the files [NS].
2.2 Mechanical and ergonomic observations
Dimensions [CAD]: bow body 158 × 158 × 48 mm (limb tip to limb tip 158 mm, rear block to muzzle 158 mm, 48 mm limb height); with the magazine and prongs the assembled envelope is ≈ 158 × 166.5 × 55.5 mm. The brief's "pistol crossbow" form factor is consistent with these dimensions, but no hand-grip geometry (dedicated grip, trigger guard) is modelled, and the guide says to hold the rear block [DOC].
Ruler photo [MEDIA]: in `helsingphoto1.jpg` the ruler's 30 cm span gives ≈ 35.5 px/cm in the 2000-px-wide view I examined. On that scale the part measures roughly 16.2 cm from the spring-pack block's rear edge to the box's front edge and roughly 17 cm limb tip to limb tip, against 15.8 cm from CAD. The 3–8 % excess is of the size expected from parallax, since the part's top surface (up to 48 mm above the table) is nearer the camera than the ruler. This is a sanity check, not a measurement, and the photo's pixel scale was not independently calibrated.
Uncocked vs cocked [MEDIA, CAD, SCRIPT]:
Uncocked (photo 1): limbs straight and parallel to the lateral axis, slider at the front of its pocket, and the three serpentine rows unloaded.
Cocked (photo 3): both limbs bowed rearward toward the latch, and the slider retracted to the hook.
Modelled cocked state: 36 mm draw, limb-tip deflection 10.5 mm, strip angle 21.2°, strip tension 8.1 N, local limb-root strain 0.67 % against a 0.70 % sustained allowable (only 4 % margin; 2.6× on failure strain) [SCRIPT].
A quantitative cocked-state measurement from photos is not possible: photo 3 has no ruler and the camera is oblique. Whether the pack bar is pre-loaded was also not determinable from the photos, as the report itself notes [DOC].
Latch and trigger [SCRIPT/DOC, model only]: as-built trigger pull ≈ 25.5 N (hook friction 2.34 N + 6.6 N/mm × 3.5 mm), versus 4.1 N for the beam alone. The model flags this as above an assumed 20 N one-finger comfort limit (advisory, not a standard), and flags the as-built pack's peak strain at 1.44 % when over-pulled 1.6× (limit 1.0 %). No measured trigger-pull force exists in the files [NS]. The guide instructs the user to measure it with a scale.
Magazine fitment [CAD]: described in 1.2. The files do not report whether the magazine seats securely, how much force removes it, or whether it interferes with the limbs during cocking. In photos 1 and 3 the magazine sits on the muzzle side of the limbs. In photo 3 it appears to rest on the body without obstructing the bowed limbs (the limbs here are shown at the full cocked deflection), but that is a visual impression only.
Handheld form factor [MEDIA]: in photo 2 and the video, the bow is held one-handed at the rear block with the magazine box on top and the limbs extending sideways. The thin protruding elements at the far end in photo 2 are visible but not identifiable from the image. The video shows the bow steady enough in one hand to be pointed, but there is no evidence of a full cocking/feeding cycle on camera.
2.3 Documentation and artifact audit
Confirmed consistent
`REPORT.md` (in the scripts archive) and `helSingReport.md` (in the documents archive) are byte-identical.
Re-running `analysis.py` (in a scratch copy) reproduced the report's numbers: 71.3 mJ, 5.8 N, 10.5 mm tip deflection, 5.11 g effective mass, velocities 5.27 / 5.14 / 4.95 m/s fresh, 25.5 N trigger pull, 0.036 mm hook lift, 1.44 % over-pull strain, and the two FAIL lines (over-pull strain and 20 N pull limit).
The `mainBow1` mesh matches the generator geometry (IoU ≥ 0.996 at every sampled height), including the spring pack, and its bounding box and volume match the guide.
PDF and DOCX user guides are both Rev 0.2, 25 Nov 2026. A numeric-token comparison of the extracted text found only two differing numbers (`14` only in the PDF text, `1.8` only in the DOCX text); layout-related text differences account for the rest. I did not compare them figure by figure.

