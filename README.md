# Frame Wide for RTSS

A compact Wide 3 Rows preset based on [Slick Overlay for RTSS](https://github.com/HeyOkay/Slick-Overlay-for-RTSS) by HeyOkay. It packs FPS, frame time, CPU and GPU telemetry, and GPU fan RPM into a 777 × 78 layout.

CPU accents are configured for red on AMD and blue on Intel. GPU accents are configured for green on NVIDIA, red on AMD, and blue on Intel.

![Frame Wide overlay preview](Frame-Wide-Preview.png)

[Download Frame Wide ZIP](https://github.com/wes0ff/frame-wide-rtss/releases/download/v1.0.0/Frame-Wide.zip)

## Frame Line

A single-row preset with FPS statistics, hardware readings, fan RPM, and a frametime graph. The preview shows the top-center layout.

![Frame Line overlay preview](https://github.com/user-attachments/assets/b49863e3-1e2a-478a-964c-7e4301ce5984)

[Download Frame Line ZIP](https://github.com/wes0ff/frame-wide-rtss/releases/download/v1.1.0/Frame-Line-Refined-v2.zip) · [Download centered variants](https://github.com/wes0ff/frame-wide-rtss/releases/download/v1.1.0/Frame-Line-Center-v3.zip)

## Frame Side Detail v2

A vertical preset with FPS and lows, a frametime graph, GPU stats, per-core CPU clocks and loads, and RAM usage.

![Frame Side Detail overlay preview](https://github.com/user-attachments/assets/8aa2be4b-51ca-4dea-b817-3c0afa2b8ba6)

[Download Frame Side v2 ZIP](https://github.com/wes0ff/frame-wide-rtss/releases/download/v1.2.0/Frame-Side-Detail-v2.zip) · [Setup and CPU compatibility](https://github.com/wes0ff/frame-wide-rtss/releases/tag/v1.2.0)

The ZIP includes six ready-made CPU layouts. Pick your core and thread count and open the OVL directly. For hybrid CPUs and other thread layouts, the optional CMD launcher runs the included PowerShell generator, reads CPU topology from Windows, and builds the OVL files locally.

## Install

1. Download and extract the ZIP.
2. Install Adderley Bold from the included TTF.
3. Keep the OVL and PNG in the same folder. In RTSS OverlayEditor, choose **Layouts → Load** and select the OVL.
4. To collect FPS statistics automatically, enable **Benchmark mode** and set **Percentile buffer** to **Ring** in RTSS.

## Credits and licenses

Original layout and artwork by HeyOkay, distributed under the included MIT license. Adderley Bold is included unmodified under the SIL Open Font License.
