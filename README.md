# Frame Wide for RTSS

A compact Wide 3 Rows preset based on [Slick Overlay for RTSS](https://github.com/HeyOkay/Slick-Overlay-for-RTSS) by HeyOkay. It packs FPS, frame time, CPU and GPU telemetry, and GPU fan RPM into a 777 × 78 layout.

CPU accents are configured for red on AMD and blue on Intel. GPU accents are configured for green on NVIDIA, red on AMD, and blue on Intel.

![Frame Wide overlay in Minecraft](Frame-Wide-Preview.png)

[Download Frame Wide ZIP](https://github.com/wes0ff/frame-wide-rtss/releases/download/v1.0.0/Frame-Wide.zip)

## Frame Line

A single-row preset with FPS statistics, hardware readings, fan RPM, and a frametime graph. The screenshot shows the top-center layout in Minecraft.

![Frame Line overlay in Minecraft](Frame-Line-Minecraft.png)

[Download Frame Line ZIP](https://github.com/wes0ff/frame-wide-rtss/releases/download/v1.1.0/Frame-Line-Refined-v2.zip) · [Download centered variants](https://github.com/wes0ff/frame-wide-rtss/releases/download/v1.1.0/Frame-Line-Center-v3.zip)

## Frame Side Detail v2

A vertical preset with FPS and lows, a frametime graph, GPU stats, per-core CPU clocks and loads, and RAM usage.

![Frame Side Detail in Minecraft before the final spacing adjustments](https://github.com/user-attachments/assets/ec7e7d8e-cd59-42e3-8d2d-6f760b9e03af)

[Download Frame Side v2 ZIP](https://github.com/wes0ff/frame-wide-rtss/releases/download/v1.2.0/Frame-Side-Detail-v2.zip) · [Setup and CPU compatibility](https://github.com/wes0ff/frame-wide-rtss/releases/tag/v1.2.0)

The ZIP includes six ready-made CPU layouts. Pick your core and thread count and open the OVL directly. For hybrid CPUs and other thread layouts, the optional CMD launcher runs the included PowerShell generator, reads CPU topology from Windows, and builds the OVL files locally.

## Install

1. Download and extract the ZIP.
2. Install Adderley Bold from the included TTF.
3. Keep the OVL and PNG in the same folder. In RTSS OverlayEditor, choose **Layouts → Load** and select the OVL.
4. To collect FPS statistics automatically, enable **Benchmark mode** and set **Percentile buffer** to **Ring** in RTSS.

## Credits and licenses

Original layout and artwork by HeyOkay, distributed under the included MIT license. Adderley Bold is included unmodified under the SIL Open Font License.
