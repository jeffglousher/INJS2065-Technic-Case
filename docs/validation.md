# Release validation

Checked on 2026-12-05. The CAD and print files, validation notes and saved receipts are listed by Git blob ID in [release-files.txt](release-files.txt).

## CAD and fit

- **Models.** [Original clip holder](../cad/current.limo) and [experimental latch A holder](../cad/retention/latch.limo). The archives contain the original Limo CAD 0.2.2 manifests. Both embedded model payloads match their editable JSON and replayed in Limo CAD 0.3.0 with seven bodies and zero geometry errors.
- **Nominal dimensions.** The clip pockets have 0.10 mm clearance per hex flat. The 7.94 mm hub journal has 0.030 mm radial clearance at the MR128 bearing bore. Latch A uses a 1.2 mm tongue, 0.40 mm nominal hook overlap and 0.15 mm axial allowance. These are CAD dimensions. Printed clearances are pending. See [dimensions and fit](../DESIGN.md) and the [retention trial](retention-trial.md).
- **Mating checks.** The lower and upper test rails have zero positive-volume interference at the seated seam. Modeled hook engagement and a rigid release probe passed. Actual release margin is narrow and needs a physical test. See the [retention review](retention-review.md).

## Slicing

All five 3MFs passed slicing for an X2D with a 0.4 mm main nozzle, textured PEI and one Bambu PETG Basic filament. The 3MFs carry Bambu Studio 2.8.2.61 save stamps. The fresh full latch A G-code header records Bambu Studio 2.9.2.62. Sequential clearance passed with no warnings or filament changes. Every object has its own first-layer extrusion at Z = 0.20 mm. No support or skirt paths were generated.

| Project | Parts on its single plate | Native estimate | First layer and adhesion |
| --- | --- | --- | --- |
| [Full holder, original clips](../print/servo-holder.3mf) | Two shells, two original clips, hub | 3 h 25 min, 22.49 g | Five footprints, no brims |
| [Full holder, latch A](../print/retention/holder-latch-A.3mf) | Two shells, two latch A clips, hub | 3 h 27 min, 22.36 g | Five footprints, no brims |
| [Complete coupon set](../print/retention/coupons-complete.3mf) | Three receiver rails and three clips | 2 h 4 min, 10.99 g | Six footprints, 2 mm outside brims on rails |
| [Receiver-only coupons](../print/retention/coupons-receivers.3mf) | Shared lower rail and two upper rails | 1 h 48 min, 8.65 g | Three footprints, 2 mm outside brims |
| [Clip-only coupons](../print/retention/coupons-clips.3mf) | Original clip and latch A/B clips | 22 min, 2.34 g | Three footprints, no brims |

Times are rounded to the nearest minute from the saved command-line receipts for the [control](validation.json), [latch and separate coupon plates](retention-validation.json), and [complete coupon plate](retention-complete-validation.json). The desktop preview of the full latch A plate shows 3 h 28 min and 22.35 g. The files use the same nominal geometry and saved process settings. [Bambu Studio preview](images/holder-latch-a-sliced.jpg)

### Shell ends

The previous four regional speed modifiers split the shell outer walls at their boundaries. On the old upper-shell slice at Z = 2.00 mm, both ends had 0.42 mm toolpath centerline gaps at Y = 169.59–170.01 mm and 179.99–180.41 mm. The corrected projects apply the speed limits to whole shells. At that same height, the full latch A slice covers Y = 163.21–186.79 mm continuously at both ends. The [shell-end comparison](shell-end-comparison.json) records the measured intervals and source G-code hashes. The original-clip and latch A plates also passed the eight end-wall probes across 74 lower-shell layers and 181 upper-shell layers at each applicable location. See the [original correction](https://github.com/jeffglousher/INJS2065-Technic-Case/pull/11), [control evidence](validation.json) and [latch evidence](retention-validation.json).

## Physical print

- **Original clips.** A prior print fit reasonably but its clips slid in loosely. The owner also reported end grooves on that print. A full print of the corrected version is still needed to confirm the end finish.
- **Latch coupons.** Two slotted latch clips and one original clip were printed in PETG. The complete six-piece green PETG test was started on an X2D on 2026-11-16. The user reports retention is still uncertain. Printed latch seating, snap, pull-out resistance, clean release and repeated cycles are pending. [Test sequence](retention-trial.md)
- **Full latch A holder.** Printed fit and loaded operation are pending.
