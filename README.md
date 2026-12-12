# OpenPalm — phone VR playground

An experimental mobile web app for exploring hand-controlled drawing and a simple cardboard viewer. Start with a phone and a browser; a headset is optional.

## Try it

Serve the directory with any static server, for example:

```sh
python3 -m http.server 3000 --bind 0.0.0.0
```

Open `http://localhost:3000` on the same computer. **A phone accessing the server over your network needs an HTTPS URL** for camera permission; the Python command itself does not provide HTTPS. Deploy the folder to an HTTPS static host, or use an HTTPS preview/tunnel. Internet is needed for the MediaPipe library and model files (loaded from jsDelivr), and for Google/YouTube searches. If they fail to load, touch/mouse drawing still works.

1. Open the app on your phone and tap **Start camera**. Grant camera permission. The app requests the rear camera; browser/device selection can vary. Keep it uncovered and point it toward your hands in good lighting.
2. Move your index fingertip to aim. Pinch thumb and index to select or draw; release to stop. Accuracy varies by phone and lighting. Touch and mouse work too.
3. Try **Air canvas**, or enter **Cardboard mode**, rotate to landscape and place the phone in a compatible viewer. The two eye views provide a simplified Home and Air canvas. Exit with the on-screen button before placing the phone in the viewer if you need to interact outside these screens.
4. Read [the headset plan](docs/HEADSET_PLAN.md) before building. The rear camera must be visible through a cutout.

## Important limitations

- This is a **flat duplicated interface**, not a stereoscopic 3D scene; there is no head tracking, passthrough, lens distortion correction, or full Meta Quest functionality. Cardboard lens alignment is not calibrated and may cause double vision. Stop if uncomfortable.
- Google and YouTube search open the actual sites in the same browser tab. Other sites do not reliably allow embedding, and hand gestures from this app cannot control their pages. The browser back button returns to OpenPalm. Popup-free navigation also supports touch/mouse search.
- Camera frames are processed locally by MediaPipe and aren't uploaded by this application. Third-party scripts/model files are downloaded from jsDelivr; Google/YouTube receive search queries when you leave for their sites. Avoid sensitive searches if you do not want to share them with those services.
- The app does not save drawings. The camera stops when leaving the page or tapping **Stop camera**. No performance or device compatibility is guaranteed.

## Safety

Use seated in a clear area, keep sessions short, and stop immediately if dizzy, uncomfortable, seeing double, or the phone gets hot. Never use while moving, driving, or charging. Supervise children and follow your headset/lens manufacturer's age and safety guidance. Do not point lenses at the sun. Secure the phone so it cannot fall.

## Sources

- [Google Cardboard manufacturer guide and lens guidance](https://developers.google.com/cardboard/manufacturers)
- [MediaPipe Hand Landmarker](https://developers.google.com/edge/mediapipe/solutions/vision/hand_landmarker)
- [YouTube player parameters and deprecated search embeds](https://developers.google.com/youtube/player_parameters)

Plain HTML, CSS and JavaScript; no build step. This project is independent and is not affiliated with Meta or Google.
