# BadAppleSB

BadAppleSB is a rootless SpringBoard tweak that plays a video across the Home Screen using app icons as dots. Press and hold an empty area of the Home Screen for 10 seconds to start playback. Double-tap to exit.

## This fork's video build

This fork bundles the **3-minute, 52-second** [Bad Apple!! shadow animation from Alstroemeria Records](https://www.youtube.com/watch?v=i41KoE0iMYU), converted into `badapple.bin` (72 × 54 grayscale frames at 30 fps) and `badapple.m4a` (AAC audio). The source MP4 is not committed; the tweak plays the two generated assets together.

The iPhone XR on iOS 18.7.12 (22H390, XRa1n) has been checked statically against its SpringBoard and SpringBoardHome binaries. The required Home Screen, icon, and image-cache APIs are present. One newer cover-sheet dismiss hook is installed only if that selector exists; it is absent on this XR build. **Earlier clips played on the XR; this official-source build and revised framing have not yet been tested on-device.**

The upstream project reports working tests on an iPhone 12 mini running iOS 17.0 with Dopamine rootless and on an iOS 27.0.1 virtual iPad with ElleKit rootless.

## Behavior

- A 10-second long press on Home Screen whitespace starts playback. Touches on app icons, widgets, Dock, Search, controls, or an open folder are rejected.
- The complete 72 × 54 frame grid is centered over the Home Screen without cropping. The stage is rotated clockwise for landscape-style playback while the Home Screen remains portrait; the wallpaper remains visible around the grid. Only cells that change between frames are updated.
- Audio uses `AVAudioPlayer`; video timing follows the audio playback position through `CADisplayLink`.
- Playback stops on a double-tap, screen lock, cover-sheet presentation, leaving the Home Screen, or when audio finishes.
- The existing audio-session category and Home Screen appearance are restored when playback stops.

## Build on GitHub

The [Build BadAppleSB workflow in XRa1n](https://github.com/dr1408/XRa1n/blob/main/.github/workflows/build-badapplesb.yml) runs on macOS, checks out this repository, builds a rootless `arm64`/`arm64e` package with Theos, verifies that the generated media is included, and uploads the `.deb` as a workflow artifact. Start it manually from **XRa1n → Actions → Build BadAppleSB → Run workflow** with `badapplesb_ref=main`.

The package requires a rootless tweak loader providing `mobilesubstrate` and iOS 17 or newer. ElleKit on the XR provides the dependency.

## Build locally or replace the clip

Theos is required to build the tweak. Python 3 and `ffmpeg` are needed only when converting a different local video. The source video must have an audio track and be readable by `ffmpeg`.

```bash
python3 scripts/generate_assets.py --input /path/to/video.mp4
make clean package FINALPACKAGE=1
```

The converter writes `layout/Library/Application Support/BadAppleSB/badapple.bin` and `badapple.m4a`. These generated assets are tracked. If you replace them, review the new clip before committing; the source video itself is ignored by Git.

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
| [XRa1n build workflow](https://github.com/dr1408/XRa1n/blob/main/.github/workflows/build-badapplesb.yml) | GitHub Actions rootless package build |
