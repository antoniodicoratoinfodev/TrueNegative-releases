# TrueNegative

Scan film and prints, develop each frame and keep the original TIFFs together by roll. Work in TrueNegative on its own or send your scans to [TrueRenderer](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases) for cataloguing and layered editing.

[**Download for Mac · PKG · 48 MB**](https://github.com/antoniodicoratoinfodev/TrueNegative-releases/releases/download/v0.1.7-macos.20261217/TrueNegative-0.1.7-macos-arm64.pkg) · **0.1.7 beta · build 41** · [Release notes](https://github.com/antoniodicoratoinfodev/TrueNegative-releases/releases/tag/v0.1.7-macos.20261217) · [SHA-256](https://github.com/antoniodicoratoinfodev/TrueNegative-releases/releases/download/v0.1.7-macos.20261217/SHA256SUMS.txt)

**Apple Silicon · macOS 13 or later.** A compatible SANE driver and `scanimage` are required for capture. [Check compatibility](#compatibility) before installing.

[![TrueNegative in full screen with a connected scanner ready for a preview](assets/truenegative-scanner-ready.jpg)](assets/truenegative-scanner-ready.jpg)

[Watch a scan](#watch-a-scan) · [Choose frames](#choose-your-frames) · [Develop a negative](#from-negative-to-positive) · [Save and reopen a roll](#keep-your-masters) · [Purchase enquiries](#purchase-enquiries)

## Watch a scan

These four loops show the same **simulated scan** in build 41. Follow the film as it loads, advances and stops for each pass of the light. Click a loop to open it at full size.

| Camera | Whole scanner | Zoom in on film |
| --- | --- | --- |
| **Isometric** · side view | [![Three-quarter view of the entire scanner loading a roll and reading frames](assets/scan-isometric.webp)](assets/scan-isometric.webp) | [![Three-quarter close-up of the film advancing under the scanning light](assets/scan-isometric-zoom.webp)](assets/scan-isometric-zoom.webp) |
| **Front** | [![Full scanner seen from the front during a simulated scan](assets/scan-front.webp)](assets/scan-front.webp) | [![Front close-up of the film holder and moving light](assets/scan-front-zoom.webp)](assets/scan-front-zoom.webp) |

Choose **Appearance → Scanner animation → Isometric** or **Front**. Toggle **Zoom in on film** even while scanning. The view returns to the whole scanner when reading stops. With a preview already open, the animation moves to the upper right. On macOS, Reduce Motion replaces it with a still image.

When using TrueNegative on its own, choose one of six themes or **Follow TrueRenderer** in **Appearance**.

The lid opens when the driver detects a scanner. The amber light signals a search. On a long scan the animation cycles through 35 mm and 120 film. The numbered outlines in your preview determine which areas the driver reads and in what order.

## Choose your frames

1. In **Scanner**, choose **Find scanners** and select a device. Choose the source, colour mode, resolution and bit depth, then use **Check settings**. For a print, choose the flatbed and **Positive**. For negatives, scan a positive transparency and choose **Color negative** or **Black-and-white negative** in TrueNegative.
2. Select **Preview scan** to see the entire source. Rotate in 90° steps. Drag a **Rectangle** around each frame or use **Suggest frames** and check the edges. For an irregular border, choose **Point outline**, click at least three corners and close the shape at the first point. Combine up to 36 areas.
3. Before scanning, open **Develop** and select a frame number. Adjust light, curves, colour, crop, geometry, optics, detail and local masks. Each frame has its own adjustments and undo history. **From Scanner** restores its starting settings. The preview helps with tone and framing. Check sharpness on the final scan.
4. Return to **Scanner** and choose **Scan frames**. With no outlines, **Scan TIFF** reads the area specified in the driver.

[![Six numbered areas on a simulated holder with the Scanner controls visible](assets/truenegative-scan-workspace.jpg)](assets/truenegative-scan-workspace.jpg)

*The sample holder uses six positive frames. Use **Tools** to hide the controls in full screen. Zoom with the wheel or trackpad, pan with Shift-scroll or the middle mouse button, and choose **Fit** to see the whole bed.*

[![Full-screen bed preview with controls hidden and all six numbered areas visible](assets/truenegative-preview-fullscreen.jpg)](assets/truenegative-preview-fullscreen.jpg)

## From negative to positive

The two screenshots show **the same 35 mm colour negative**, scanned on an Epson Perfection 2480 Photo. Switch **Original** on to see the scanner data, then off to check the developed image. Open either screenshot to inspect the controls and histogram.

| Original TIFF | Auto color |
| --- | --- |
| [![Original colour negative of a rose in the TIFF tab](assets/rose-negative.jpg)](assets/rose-negative.jpg) | [![The rose after colour conversion, with the three measured channel ranges](assets/rose-positive.jpg)](assets/rose-positive.jpg) |

- **Film base and white balance.** Use **Sample film base** on clear, developed film away from lettering and perforations. Use **WB eyedropper** on a neutral grey to share a white point across the batch. The scanner measures these points again at capture. Leave **WB in Develop** selected for per-frame balancing.
- **Auto color.** For colour negatives with **WB in Develop**, TrueNegative measures the shadow and highlight range of each RGB channel for each frame. Check the final TIFF because the preview uses fewer pixels.
- **Manual.** Start with the automatic reading. Adjust **Black** and **Span** for each channel, then use **Midpoint** and **Contrast** to shape the common curve. Manual values stay fixed through capture.
- **Linear density.** Increase **Density scale** to darken midtones. To try a descending tone curve instead, switch to **Positive** first to avoid inverting twice.

## Keep your masters

TrueNegative saves a numbered TIFF and a matching `.acquisizione.json` record for each frame. A point outline leaves the surrounding area transparent and keeps the full rectangular scan in `Originali/`. Keep the entire roll together. The roll output format suggests TIFF, JPEG or PNG for later export. Capture always produces TIFF masters.

Standalone Mac scans are stored in `~/Applications/TrueNegative/Profilo/Scansioni/`. When launched by TrueRenderer, scans go into the active TrueRenderer profile.

Choose a destination for the batch when scanning finishes.

| Choice | What happens next |
| --- | --- |
| **TrueNegative** | Check grain, dust and sharpness on the full-resolution masters in **TIFF**. Use **Export TIFF** to save a numbered 16-bit sRGB copy before closing. Edits made here last for the session. |
| **TrueRenderer** | Open the masters in **Develop** with their capture settings. TrueRenderer keeps further edits in its catalogue. |
| **Later** | Revisit the most recent batch during this session from **Roll archive → Last scan…**. |

Use **Roll archive → Open a roll…** to revisit earlier scans. **Send again** retries a transfer and **Open master in TrueRenderer…** opens a single frame.

## Edit in TrueRenderer

Install [TrueRenderer for Mac](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases#downloads) separately. In build 155, **File → Film scanning…** launches TrueNegative with the active profile and theme. The first import reads each frame’s development settings, including manual conversion. Compare versions, retouch in layers, then export a finished copy.

[![Full-screen Develop view in TrueRenderer build 155 with a sample landscape](assets/truerenderer-develop-fullscreen.jpg)](assets/truerenderer-develop-fullscreen.jpg)

[See the full-screen TrueRenderer grid](assets/truerenderer-grid-fullscreen.jpg)

## Compatibility

**Mac installation.** Quit TrueNegative before updating. Open the PKG and follow the installer, then launch TrueNegative from Applications. The beta installer is unsigned. The app is ad-hoc signed and has not been notarized.

**Scanner support.** The driver determines available sources, bit depths and resolutions. The Mac beta uses SANE. Drivers and firmware are separate. The Epson Perfection 2480 Photo uses the `snapscan` backend. In **Driver setup**, select the manufacturer's `esfw41.bin` if required. Choose **Transparency Adapter** for film. Preview holder position A for frames 1–3, then move to B and preview again for 4–6.

For **Windows, macOS or Linux**, contact us to check availability for your scanner and film format. The download above is for Apple Silicon Macs.

## Purchase enquiries

Email [truerenderer@gmail.com](mailto:truerenderer@gmail.com?subject=TrueNegative%20purchase%20enquiry) for pricing, availability and help checking your scanner. Include your scanner model, operating system and version, and the film formats you use.

## License and image credits

TrueNegative is proprietary software by Antonio Dicorato. See the [license](LICENSE). Third-party components remain subject to their own licences.

The rose is from a real film scan. The simulated holder and TrueRenderer screenshots use public-domain U.S. National Park Service photographs. Credits and original sources are listed below.

- *Grand Teton – Sunrise* and *Avalanche Lake* — NPS / David Restivo. [Grand Teton – Sunrise](https://commons.wikimedia.org/wiki/File:Grand_Teton_National_Park_(33106145651).jpg) · [Avalanche Lake](https://commons.wikimedia.org/wiki/File:Avalanche_Lake,_Glacier_National_Park.jpg)
- *Grand Teton – Winter* — National Park Service. [Grand Teton – Winter](https://commons.wikimedia.org/wiki/File:Grand_Teton_in_Winter-NPS.jpg)
- *Zion – The Watchman* — NPS Photo. [Zion – The Watchman](https://npgallery.nps.gov/AssetDetail/98b15eba-155d-451f-6776-104114f96789)
