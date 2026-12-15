# Frame Wide for RTSS

## Frame Wide v9

Frame Wide is a 1296 × 90 px overlay with three rows. It shows FPS and lows, GPU and CPU telemetry, VRAM and RAM, GPU fan speed, and an autoscaling frametime chart with the graphics API and driver version.

### Icons

![Frame Wide v9 with icons](Frame-Wide-v9-Icons.png)

### Minimal

![Frame Wide v9 without icons](Frame-Wide-v9-Minimal.png)

**[Download Frame Wide v9](https://github.com/wes0ff/frame-wide-rtss/releases/download/v1.6.0/Frame-Wide-v9.zip)** · [Release notes](https://github.com/wes0ff/frame-wide-rtss/releases/tag/v1.6.0)

The ZIP includes both styles in Top, Bottom, and Movable layouts. Both styles use the same font. RTSS draws the overlay directly.

## Frame Line v1.4.0

Choose a single-row overlay centered at the top or bottom of the screen. Both versions show FPS, average FPS, 1% and 0.1% lows, GPU and CPU readings, VRAM, RAM, fan speed, and an autoscaling frametime graph.

### Minimal · 1599 × 33 px

![Frame Line without icons](Frame-Line-Preview.png)

**[Download Minimal (v15)](https://github.com/wes0ff/frame-wide-rtss/releases/download/v1.4.0/Frame-Line-v15.zip)** · Install `FrameLineNine-Medium.ttf`.

### Icons · 1779 × 33 px

![Frame Line with icons](Frame-Line-Icons-Preview.png)

**[Download Icons (v16)](https://github.com/wes0ff/frame-wide-rtss/releases/download/v1.4.0/Frame-Line-v16.zip)** · Install `FrameLineSixteen-Medium.ttf` to display the icons.

Extract each ZIP into its own folder. Install the matching font, restart RTSS, then choose **Layouts → Load** in OverlayEditor and select the Top or Bottom OVL. Both fonts can be installed together. RTSS draws the rounded panel and dividers directly. No PNG is required.

Both fonts are adapted from [SONKO Medium by Dazor](https://www.fonts.uprock.ru/fonts/sonko) with a standard 7 and a degree sign. [Release notes](https://github.com/wes0ff/frame-wide-rtss/releases/tag/v1.4.0)

## Frame Side v6

**Focus** keeps FPS, frametime, hardware load, temperatures, and memory in a compact panel. **Detail** adds clocks, power, fan speed, and per-core readings.

| Focus | Detail (8 cores) |
| --- | --- |
| ![Frame Side Focus preview](Frame-Side-Focus-Preview.png) | ![Frame Side Detail preview](Frame-Side-Detail-Preview.png) |

**[Download Frame Side v6](https://github.com/wes0ff/frame-wide-rtss/releases/download/v1.5.0/Frame-Side-Detail-v6.zip)** · [Release notes and setup](https://github.com/wes0ff/frame-wide-rtss/releases/tag/v1.5.0)

The ZIP includes 34 OVL files with fixed and movable layouts. For Detail, select a preset by core and thread count, or run `Build-for-this-PC.cmd` to generate both layouts for your CPU, including hybrid P/E configurations.

## Install Frame Wide

1. Download and extract the ZIP.
2. Install `FrameWideNine-Medium.ttf` and restart RTSS.
3. In RTSS OverlayEditor, choose **Layouts → Load** and select an OVL file.
4. To collect FPS statistics automatically, enable **Benchmark mode** and set **Percentile buffer** to **Ring** in RTSS.

## Credits and licenses

Original layout and artwork by HeyOkay, distributed under the included MIT license. Adderley Bold is included unmodified under the SIL Open Font License.

