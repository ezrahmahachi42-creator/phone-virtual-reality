# DIY cardboard phone viewer

This is a **starting concept**, not a precision cutting template. Phone size, cameras, lenses, and eye spacing vary. For the original measured plans and materials, consult [Google's Cardboard manufacturer guide](https://developers.google.com/cardboard/manufacturers). Google's guide recommends matching biconvex lenses with approximately 45 mm focal length; the diameter alone does not specify focus. It also describes E-flute cardboard and fasteners.

## Materials

- Thin, sturdy corrugated cardboard (a clean shoebox or sheet); scissors or craft knife, ruler, pencil, tape or glue.
- Two matching biconvex Cardboard-type lenses around **45 mm focal length**. Measure their actual diameter before cutting seats; don't assume random magnifiers will focus correctly.
- Hook-and-loop fastener and/or elastic to keep the phone secure; optional soft padding. A strap is optional; hand-holding is safer for first tests.

## Layout (side view, not to scale)

```text
     your face         lens panel        adjustable phone holder
      EYE  ─────────── [ LENS ]  ─────── [ SCREEN | PHONE | REAR CAMERA ] ── hands
                                   ~40–45 mm          camera unobstructed
```

- Cut two snug **lens seats** in the face-side panel, starting with their centres approximately **63–64 mm apart**. Adjust to your own eye spacing; don't make two separate 70 mm eye holes at 63 mm centres, because they overlap.
- Place the phone **screen toward the lenses**, in landscape, centred on the divider. Start with a lens-to-screen distance around 40–45 mm; make the phone holder adjustable to focus with your particular lenses. This is a starting estimate, not guaranteed calibration.
- On the outside of the phone holder, cut a window where the phone's **rear camera** sits. The camera faces outward toward your hands, not into the dark box or toward your face. Camera position differs by phone; measure first. Don't cover its field of view with tape or straps.

## Build and test

1. Measure the phone's width, height, thickness and rear camera location. Make a cardboard tray slightly larger than the phone, with a retaining lip and fastener so it cannot slide out. Leave buttons, ventilation and camera clear.
2. Make a face-side lens panel. Measure the lenses, mark their centres to match your eyes, and cut seats slightly smaller than the lenses so the rims have support. Attach around the edges without scratching the lenses or obstructing the clear centre.
3. Join the panel and phone tray with cardboard side walls. Include slots or a sliding mechanism for adjusting lens-to-screen distance; start at about 40–45 mm. Add a nose notch and soft padding as needed. Make sure nothing sharp or glued touches your face or phone.
4. Open OpenPalm over HTTPS, allow the camera, and check hand detection with the uncovered rear camera. Enter Cardboard mode and rotate the phone to landscape. Secure the phone with its screen facing the lenses and its camera looking out through the window.
5. Seated, briefly look through the lenses. Move the phone tray to find a comfortable focus and align the split-screen centre with the centre of the viewer. This app does not provide optical calibration or true 3D, so the image may not fuse. Stop if uncomfortable; don't force it.

## Safety and reality check

Take frequent breaks and stop immediately for dizziness, eyestrain, double vision or overheating. Do not walk or drive in the viewer; never use while charging or point the lenses at the sun. Children need supervision and appropriate manufacturer guidance. Do not leave an unsecured phone in a viewer.

Hand tracking runs experimentally in the phone browser. A rear camera sees only its field of view and ordinary lighting; this setup cannot replicate a Quest's depth sensing, spatial tracking, passthrough or controllers. Google and YouTube open as external pages and cannot be controlled by this app's gestures. The split view is a duplicate flat UI, not a 3D stereo renderer, and does not compensate for lens distortion.

## References

- [Google Cardboard manufacturer's kit and lens recommendations](https://developers.google.com/cardboard/manufacturers)
- [Google MediaPipe Hand Landmarker](https://developers.google.com/edge/mediapipe/solutions/vision/hand_landmarker)
- [YouTube embedded player parameters](https://developers.google.com/youtube/player_parameters)
