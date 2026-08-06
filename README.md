# online-warmer

A web application designed to turn your device into a hand warmer using Web APIs and hardware stress testing techniques.

## Operating Principle

This project utilizes standard Web APIs to run intensive computations on your device's hardware, converting electrical power into heat:

- CPU Full Load: Uses Web Workers to spawn multiple threads executing heavy floating-point and transcendental functions (tanh, atan).
- RAM and L3 Cache Stress: Non-contiguous memory reading and writing inside workers to drive memory chips and buses to heat up.
- GPU Peak Rendering: Employs WebGL fragment shaders executing high-density math loops every frame.
- Media Engine Activity: Calls MediaRecorder with Canvas Capture Stream to force hardware encoders into high bitrate video encoding.
- Display Control: Uses Screen Wake Lock API to prevent the device from going to sleep.

## Technical Highlights

- Full Chip Coverage: Combines CPU, GPU, memory bus, and video encoding hardware.
- Crash Prevention: Uses microsecond-level execution scheduling (45ms computation / 1ms release) to keep the browser UI responsive.
- WebGL Context Recovery: Listens to webglcontextlost events to automatically recover from thermal throttling without crashing the page.
- Cross Platform: Detects iOS, Android, and Desktop environments to adapt VP9 or H.264 video encoding formats.

## Quick Start

### Online Demo

Open `index.html` directly in your browser or host it via GitHub Pages.

URL: https://lancer1234.github.io/online-warmer/

## Disclaimer

- This application is an intensive hardware stress test that causes high battery consumption and rapid heating.
- Do not place the device in enclosed or unventilated environments while using this app.
- Users assume all risk regarding battery consumption and potential hardware wear.

## License

MIT License
