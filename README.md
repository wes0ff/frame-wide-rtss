# Frame Wide for RTSS

A compact Wide 3 Rows preset based on [Slick Overlay for RTSS](https://github.com/HeyOkay/Slick-Overlay-for-RTSS) by HeyOkay. It packs FPS, frame time, CPU and GPU telemetry, and GPU fan RPM into a 777 × 78 layout.

CPU accents are configured for red on AMD and blue on Intel. GPU accents are configured for green on NVIDIA, red on AMD, and blue on Intel.

![Frame Wide overlay preview](Frame-Wide-Preview.png)

[Download Frame Wide ZIP](https://github.com/wes0ff/frame-wide-rtss/releases/download/v1.0.0/Frame-Wide.zip)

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

## Frame Side Detail v2

A vertical preset with FPS and lows, a frametime graph, GPU stats, per-core CPU clocks and loads, and RAM usage.

![Frame Side Detail overlay preview](https://github.com/user-attachments/assets/8aa2be4b-51ca-4dea-b817-3c0afa2b8ba6)

[Download Frame Side v2 ZIP](https://github.com/wes0ff/frame-wide-rtss/releases/download/v1.2.0/Frame-Side-Detail-v2.zip) · [Setup and CPU compatibility](https://github.com/wes0ff/frame-wide-rtss/releases/tag/v1.2.0)

The ZIP includes six ready-made CPU layouts. Pick your core and thread count and open the OVL directly. For hybrid CPUs and other thread layouts, the optional CMD launcher runs the included PowerShell generator, reads CPU topology from Windows, and builds the OVL files locally.

## Install Frame Wide

1. Download and extract the ZIP.
2. Install Adderley Bold from the included TTF.
3. Keep the OVL and PNG in the same folder. In RTSS OverlayEditor, choose **Layouts → Load** and select the OVL.
4. To collect FPS statistics automatically, enable **Benchmark mode** and set **Percentile buffer** to **Ring** in RTSS.

## Credits and licenses

Original layout and artwork by HeyOkay, distributed under the included MIT license. Adderley Bold is included unmodified under the SIL Open Font License.
