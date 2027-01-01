# Phone-stand inspection fixture

An aluminium fixture that puts a phone back in the same place every time, with an open window under the camera so the lens is never blocked.

![Plan view and front view of the fixture, with dimensions](fixture-drawing.png)

Full drawing: [fixture-drawing.pdf](fixture-drawing.pdf)

## The problem

Taking a photo with a phone is easy. Taking the *same* photo tomorrow is not. If the phone is a millimetre to the left, or a degree off square, or a few millimetres further away, the two pictures no longer line up and there is nothing to compare.

For repeatable camera inspection the phone has to be a repeatable part of the setup: it goes into a seat, it stops, and it is in the same position it was in last time, without the operator having to judge anything. The seat also has to leave the camera alone, because anything in front of the lens turns every photo into a photo of the fixture.

## How the phone is located

The fixture is a flat plate with two walls along two of its edges, meeting at one corner. The phone drops into the corner and is pushed against both walls.

Those three surfaces are a 3-2-1 location:

| Surface | Takes away |
| --- | --- |
| Plate face (3 points) | height, and tilt about two axes |
| 172 mm wall (2 points) | position along one axis, and rotation in the plane |
| 84 mm wall (1 point) | position along the other axis |

Six constraints against six degrees of freedom, so the phone has exactly one place to sit. Everything the phone does not touch is left open, so nothing else can push it somewhere new.

The walls are 8 mm wide and 8 mm tall, and both have a 3 x 3 mm undercut where they meet the plate. The undercut is the part that makes the location work: a phone's edge is rounded, and without a relief the rounded edge would land on the fillet at the bottom of the wall and hold the flat of the phone off the plate. With the undercut, the flat of the phone lands on the plate face and the straight part of its edge touches the wall.

The phone the fixture is drawn around is 162 x 77 x 10 mm. Both walls run a little past the far edges of the phone (172 against 162, 84 against 77), and the phone is 10 mm thick against 8 mm walls, so 2 mm of the phone stands proud of the walls, which is what you take hold of to lift it out.

## Dimensions

All in millimetres, taken from the drawing.

| Feature | Size |
| --- | --- |
| Plate | 200 x 120 x 12 |
| Wall along the long edge | 172 long, 8 wide, 8 tall |
| Wall along the short edge | 84 long, 8 wide, 8 tall |
| Undercut at the base of both walls | 3 x 3 |
| Phone the drawing is made for | 162 x 77 x 10 |
| Lens window | Ø28 through, +0.2 / -0 |
| Recess around the window | Ø38 x 3 deep |
| Fixing holes | 4 x Ø5.5 through, Ø11 csk 90°, for M5 x 20 |
| Fixing hole pattern | 88 x 168 centres, 16 in from each edge |
| Supports under the plate | 2 off, 16 wide, 88 back from the plate, 8 in from each end |

## The camera window

The window is a Ø28 hole straight through the plate, with a Ø38 x 3 mm recess around it on the phone side. Each of those numbers is doing a job.

- **Ø28 clear.** The hole has to be wider than the camera island, the raised block the lenses sit in (usually 20-30 mm across on a phone this size), so the lens sees the subject and not the far edge of the hole. A much bigger hole would take away the plate area the phone body rests on, and the phone would start to bridge the hole instead of sitting on the plate.
- **Ø38 x 3 recess.** The camera bump stands proud of the back of the phone. Without a recess the phone would rock on the lens ring and sit at an angle, which is exactly the error the fixture is meant to remove. The recess swallows the bump so the flat of the phone lands on the plate.
- **+0.2 / -0 on the Ø28.** The hole is a working aperture, not a locating feature, so the tolerance is one-sided: it may come out a little larger than nominal, never smaller. A hole that comes out under size starts to vignette the picture.
- **Not on the centre line.** Measured off the drawing, the centre of the window is about 24 mm from the long edge that runs along the 172 mm wall, and about 22 mm from the far short end of the phone. That is where the camera sits on a phone, so the window follows the phone rather than the middle of the plate.

## Fixing points

Four Ø5.5 holes, one 16 mm in from each corner of the plate, on an 88 x 168 mm pattern, each with a 90° Ø11 countersink. They take M5 x 20 screws. The countersink lets the heads finish flush with the plate face, so nothing stands proud where the phone has to sit. A 20 mm screw through a 12 mm plate leaves 8 mm of thread in whatever the fixture is bolted to.

## The supports

The front view shows the plate standing on two supports, 16 mm wide, running 88 mm back from the plate face, set 8 mm in from each end. They hold the plate 88 mm clear of the bench, so the height of the phone above whatever it is looking at is set by the fixture rather than by where it was put down.

## Notes on the drawing

The notes block on the drawing says:

1. All dimensions in millimetres.
2. Lens window Ø28, +0.2 / -0. Recess Ø38 x 3 deep.
3. 4 x Ø5.5 through + Ø11 csk 90°, M5 x 20 screws.
4. Datum walls 8 x 8, undercut 3 x 3 at the base.
5. Fillet 2 mm outside, 0.5 mm inside.
6. 6061-T6 aluminium, black anodised.
7. Drawn for a 162 x 77 x 10 mm phone. If the real phone differs, only the window position, the wall lengths and the outline change.

Note 7 is the one that decides how useful the drawing is: it says which features belong to the phone and which do not. Change the phone and you re-place the window, re-length the two walls and re-draw the outline; the plate, the screw pattern and the thickness stay as they are.

Note 5 is worth reading twice. 2 mm outside is a handling radius. 0.5 mm inside is the relief that lets an end mill cut the internal corners of the walls cleanly instead of leaving a radius the phone would sit on.

Note 6: 6061-T6 is a free-machining aluminium that holds a flat face and does not move much with temperature, and the black anodise gives a hard, non-marking surface for a part the phone is dragged across.

Two Ø5 holes are drawn on the plate just outside the phone outline, about 8 mm clear of it. The notes do not name them, so they are left as drawn.

## What I would change next

- **No clearance.** The phone outline is drawn at exactly 162 x 77 against both walls, so the part only works if the phone is exactly that size and square. Real phones have corner radii and a tolerance on the body. I would put 0.2-0.3 mm between the phone and each wall and let the undercut do the rest.
- **No clamp.** The phone is located but not held. On a horizontal plate gravity does most of the work, but nothing stops the phone being knocked out of the corner between shots. A light spring finger across the open corner, or a strap, would close that.
- **Nothing stops a 180° load.** The fixture fixes the position but not the orientation: the same phone loaded the other way round would also fit. A small pin or a notch on one wall, matched to a mark on the phone, would settle it.
- **The window is not dimensioned.** Its position is drawn but not dimensioned, and there is no position tolerance on the Ø28. For a part whose whole job is repeatability I would add datum callouts A/B/C on the plate face and the two walls, and a true-position tolerance on the window.
- **The two Ø5 holes** need a dimension, or they should come off the drawing.

## Files

- `fixture-drawing.pdf`: the drawing as exported from AutoCAD, with the plan view, the front view, the dimensions and the notes.
- `fixture-drawing.png`: the same drawing as an image, for this page.
- `LICENSE`: MIT.

## About this drawing

I drew this fixture in AutoCAD as a work sample for an internship application. The design is mine. It is not a Corridor Numerics design and I have not worked there.
