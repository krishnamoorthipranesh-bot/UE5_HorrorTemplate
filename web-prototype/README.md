# PARANORMAL: THE UNKNOWN — Browser Prototype

This is the first playable 3D vertical-slice prototype for the original game concept. It is separate from the Unreal Engine template because the repository currently does not contain an Unreal project (`.uproject`, `Content/`, or `Config/`).

## Run it
Because the prototype uses Three.js as an ES module, serve this folder through a local web server rather than opening the HTML as a file.

For example, with Python installed:
```bash
cd web-prototype
python -m http.server 8000
``
Then open `http://localhost:8000` in a modern browser. Internet access is required to load Three.js from jsDelivr.

## Controls
- PC: WASD to move, mouse to look, E to interact, F to toggle flashlight.
- Mobile: left virtual joystick to move, drag the right side of the screen to look, USE and LIGHT buttons.

## Current prototype features
- First-person 3D scene with an abandoned hospital exterior and enclosed courtyard.
- Rain, fog, flickering courtyard lamps, flashlight, and a distant atmospheric silhouette.
- Investigation van, gate interaction, entrance-door interaction, and a first evidence pickup.
- Responsive touch controls.

## Known limitations
This is an early browser prototype, not the finished game and not an Unreal Engine build. It currently has no interior level, save system, audio implementation, full investigation equipment, multiplayer, or Android package. The Unreal project source is still needed to implement the full game in the UE template.
