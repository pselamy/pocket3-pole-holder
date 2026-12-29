# Pocket 3 backpack pole holder

A 3D-printed holder that carries a DJI Osmo Pocket 3 on a backpack pole mount, for filming from behind.

**Status: designed, never printed.** Fit and strength are estimates until someone prints the fit test and tries the real camera in it. Read "What is not known yet" before printing the full holder.

This repository is the starting point for more work. Give this README and the files in `design/` to your AI assistant and ask it to continue from here.

## The printer this is made for

| | |
|---|---|
| Printer | Bambu Lab A1 Combo (the A1 with the AMS lite, up to 4 colors) |
| Build volume | 256 x 256 x 256 mm |
| Slicer | Bambu Studio |
| Material for this part | PETG. PLA is fine for the fit test only |

## How the holder works

- The camera's handle slides down into a cradle lined with thin foam.
- A hook-and-loop strap wraps around the cradle and the camera to lock it in. Two ridges on each side keep the strap from creeping.
- A 1/4-20 hex nut drops into a pocket in the base. The pole's screw comes up through the bottom and pulls the nut against a ledge.
- A hole in an ear at the top takes a safety cord. The cord goes through that hole, through the camera's wrist loop and around the pole itself.
- The back is flat, so the part prints lying on its back with no supports.

## What is in `design/`

The design is written in a text CAD format ("partdown"). Every size is a named parameter with a comment, so it can be read and changed as text, or rebuilt in any CAD tool from the numbers.

| File | What it is |
|---|---|
| `cradle.part.txt` | The printed holder. All the main parameters are at the top |
| `fit_test.part.txt` | The bottom 20 mm of the holder, to test the fit before printing the whole thing |
| `camera.part.txt` | A rough stand-in for the camera, used only to check the fit |
| `strap.part.txt`, `nut.part.txt`, `foam.part.txt`, `foam_back.part.txt` | The bought and hand-cut parts |
| `main.asm.txt` | How the parts go together |
| `stumble.test.txt`, `tether.test.txt` | The two strength checks that were run |
| `printer.txt`, `design.json`, `manifest.txt`, `try_it.tab.txt` | Settings of the design tool |

There are no STL, STEP or 3MF files here yet. They still have to be exported.

## Key sizes

| Parameter | Value | Note |
|---|---|---|
| Camera body width | 33.6 mm | **A guess.** See below |
| Camera body thickness | 28 mm | **A guess.** See below |
| Foam, when squeezed | 1.5 mm | The sheet starts at 2 mm |
| Side and back walls | 5 mm | |
| Height of the side walls | 68 mm | |
| Nut pocket, across flats | 11.4 mm | For a 7/16 in nut |
| Hole for the pole's screw | 7 mm | |
| Tether hole | 7 mm | |

## Print settings

- PETG, lying flat on its back, no supports.
- 6 walls and 60% infill. The strength depends on these, so check that the slicer really uses them.
- Estimated plastic: about 31 g for the fit test, about 58 to 60 g for the holder.

## Parts to buy

- One 1/4-20 UNC hex nut, stainless, 7/16 in across flats.
- 2 mm EVA craft foam.
- One hook-and-loop strap, 13 mm wide, 250 mm or longer.
- Thin, strong cord for the tether.

## What is not known yet

1. **The grip size is a guess.** 33.6 x 28 mm comes from DJI's numbers for the clip-on battery handle, not from the camera body. Measure the real camera with calipers, just below the screen, and change `body_w` and `body_t` in `cradle.part.txt`.
2. **Nothing has been printed.** The nut pocket, the foam fit and the strap path are untested.
3. **Screen and button positions on the stand-in camera are guesses.** Check on the real camera that the strap misses the screen and the buttons.
4. **Strength is a computer estimate only.** Two cases were checked, each with a target of twice the strength needed: a stumble or snag (8 times the weight of camera and holder, pushing near the top of the camera) and the tether catching a falling camera (40 times that weight on the tether hole). The first version failed and was thickened; this version passed both. A bad print can still break.
5. **Not checked at all:** long-term bouncing, the pole's screw working loose, heat, and layer bonding of a real print.

## Order of work

1. Measure the real camera and update the two body sizes.
2. Export and print the fit test. Try the nut and the camera in it.
3. Adjust, then print the full holder in PETG.
4. Glue in the foam, drop in the nut, fit the strap and the cord.
5. Test it over something soft before anyone wears it.

## Safety

A camera on a pole above a backpack can fall on someone or be lost. Always loop the cord around the pole itself, not only through the holder. Have an adult who knows this kind of thing look at the printed part before it is used.
