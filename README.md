# INJS2065 servo holder for LEGO Technic

A printable clamshell that holds an INJS2065 servo in a Technic build. Two retaining clips close the housing, and a bearing-supported output hub connects the servo shaft to a Technic cross socket.

[Editable Limo CAD model](cad/current.limo) · [Print files](#print-files) · [Assembly guide](docs/assembly.md) · [Release validation](docs/validation.md)

**Start with the [single-plate PETG coupon set](print/retention/coupons-complete.3mf).**
It includes three clips and their three receiver rails in one color. The new tool-released latch needs printed
fit and load testing. Follow the [test instructions and print files](docs/retention-trial.md)
before printing a complete housing. The gallery below shows the control design.

![Servo holder viewed from every side](docs/images/turntable.gif)

<details>
<summary>See a still assembled view</summary>

![Assembled servo holder](docs/images/assembly.png)

</details>

## The parts

- Upper and lower shells with Technic mounting holes.
- Two hex-pattern retaining clips with rounded snap nubs.
- An output hub with a servo friction-fit socket and a Technic cross socket.

Print the **five plastic parts in PETG**. The servo and bearing are not included on the print plate.

## Bill of materials

Purchased parts:

- **1 × INJS2065 servo**
- **1 × MR128 bearing** — 8 mm bore × 12 mm outer diameter × 3.5 mm width

## Inside the holder

![Exploded servo holder with all seven parts labeled](docs/images/exploded.png)

<details>
<summary>See the assembled rear, underside and opposite exploded view</summary>

![Assembled rear and cable side](docs/images/assembly-rear.png)

![Underside and servo opening](docs/images/underside.png)

![Exploded assembly from the opposite side](docs/images/exploded-rear.png)

</details>

![The cavities and mounting features inside both shells](docs/images/shell-interiors.png)

<details>
<summary>Look closer at the clips and output hub</summary>

![Clip pocket side and flat rear face](docs/images/clip-detail.png)

![The hub's servo socket and Technic cross socket](docs/images/hub-detail.png)

</details>

## How we made it

We designed and refined the holder in **[Limo CAD](https://github.com/limo-cad/Limo-CAD)**, exported the parts, then prepared the PETG print project in Bambu Studio. The editable model and saved print settings are included so you can adapt the holder to your own build.

The last print fit reasonably, but its clips slid in loosely. The new latch
adds a defined spring tongue and retaining shoulder. Both versions use continuous
end-wall toolpaths; physical acceptance of the new latch is pending.

## Print files

All projects use **Bambu X2D, a 0.4 mm main nozzle, textured PEI and one color of Bambu PETG Basic**. The full plates print by object without supports, brims or skirts. Purchased hardware is listed above.

- [Full holder with original clips](print/servo-holder.3mf), about 3 h 25 min and 22.49 g. The original clip fit is the control for the retention trial.
- [Full holder with experimental latch A](print/retention/holder-latch-A.3mf), about 3 h 27 min and 22.36 g. Test the coupons before printing this version.
- [Single-plate retention test](print/retention/coupons-complete.3mf), about 2 h 4 min and 10.99 g. Includes three receiver rails with brims and three clips.

![Bambu Studio toolpath preview of all five full latch A parts](docs/images/holder-latch-a-sliced.jpg)

Print the [retention coupons](docs/retention-trial.md) first. If a coupon passes,
test the corresponding complete housing for clip retention, end finish, hub
engagement, bearing rotation and loaded operation before putting it into service.

## Make your own

- [Retention trial: print files, part identification and test procedure](docs/retention-trial.md)
- [Editable Limo CAD latch model](cad/retention/latch.limo)
- [Editable Limo CAD control model](cad/current.limo)
- [Bambu Studio control project — all five parts](print/servo-holder.3mf)
- [Control model JSON](cad/current.model.json)

[Design and print workflow](docs/workflow.md) · [Dimensions and fit](DESIGN.md) · [Sources](REFERENCES.md)

## Use GitHub Actions

The **Print release check** workflow compares the staged files in `cad/` and `print/` and the [validation notes and linked receipts](docs/validation.md) with the recorded Git blob IDs. Use Limo CAD and Bambu Studio to validate the affected models and plates before updating the record. After validating a change, stage the CAD, print and validation files, run `cargo run --locked -- record`, then stage `docs/release-files.txt` and run `cargo run --locked -- check`. A stale GitHub check also offers a proposed record as a workflow artifact. Review it against the files you tested before committing it.

This project follows the [Limo CAD print project starter](https://github.com/jeffglousher/garden-auger-technic/tree/22b069a1848a3e78908410604920a8c55294cb16/templates/limo-print-project). Model license selection is pending.
