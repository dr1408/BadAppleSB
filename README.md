# BadAppleSB

BadAppleSB is a rootless SpringBoard tweak that plays a video across the Home Screen using app icons as dots. Press and hold an empty area of the Home Screen for 10 seconds to start playback. Double-tap to exit.

## This fork's test build

This fork bundles an **18-second test clip** converted from `sudan.mp4`. The package contains the generated `badapple.bin` (72 × 54 grayscale frames at 30 fps) and `badapple.m4a` (AAC audio), **not** the source MP4 or the full four-minute Bad Apple video. The tweak plays these two assets together.

The iPhone XR on iOS 18.7.12 (22H390, XRa1n) has been checked statically against its SpringBoard and SpringBoardHome binaries. The required Home Screen, icon, and image-cache APIs are present. One newer cover-sheet dismiss hook is installed only if that selector exists; it is absent on this XR build. **Playback on the XR has not yet been tested.**

The upstream project reports working tests on an iPhone 12 mini running iOS 17.0 with Dopamine rootless and on an iOS 27.0.1 virtual iPad with ElleKit rootless.

## Behavior

- A 10-second long press on Home Screen whitespace starts playback. Touches on app icons, widgets, Dock, Search, controls, or an open folder are rejected.
- The 72 × 54 frame grid is rendered over the Home Screen. The stage is rotated clockwise for landscape-style playback while the Home Screen remains portrait. Only cells that change between frames are updated.
- Audio uses `AVAudioPlayer`; video timing follows the audio playback position through `CADisplayLink`.
- Playback stops on a double-tap, screen lock, cover-sheet presentation, leaving the Home Screen, or when audio finishes.
- The existing audio-session category and Home Screen appearance are restored when playback stops.

## Build on GitHub

The [Build BadAppleSB](.github/workflows/build.yml) workflow runs on macOS, builds a rootless `arm64`/`arm64e` package with Theos, verifies that the generated media is included, and uploads the `.deb` as a workflow artifact. It runs on pushes to `main` that change build inputs, or can be started manually from **Actions → Build BadAppleSB → Run workflow**.

The package requires a rootless tweak loader providing `mobilesubstrate` and iOS 17 or newer. ElleKit on the XR provides the dependency.

## Build locally or replace the clip

Theos is required to build the tweak. Python 3 and `ffmpeg` are needed only when converting a different local video. The source video must have an audio track and be readable by `ffmpeg`.

```bash
python3 scripts/generate_assets.py --input /path/to/video.mp4
make clean package FINALPACKAGE=1
```

The converter writes `layout/Library/Application Support/BadAppleSB/badapple.bin` and `badapple.m4a`. These generated assets are tracked for this test build. If you replace them, review the new clip before committing; the source video itself is ignored by Git.

Install a built `.deb` with your rootless package manager, then reload SpringBoard. On the Home Screen, press an empty area for 10 seconds to play and double-tap to stop.

## Source layout

| Path | Purpose |
|---|---|
| `src/Tweak.x` | SpringBoard hooks and selector-presence gating |
| `src/BadAppleController.m` | Gesture, icon collection, playback, and audio lifecycle |
| `src/BadAppleCanvasView.m` | Rotated dot-grid rendering |
| `src/BadApplePrivate.h` | Private SpringBoard declarations used by the tweak |
| `scripts/generate_assets.py` | Converts a local video into frame and audio assets |
| `layout/Library/Application Support/BadAppleSB/` | Assets packaged into the rootless `.deb` |
| `.github/workflows/build.yml` | GitHub Actions rootless package build |
