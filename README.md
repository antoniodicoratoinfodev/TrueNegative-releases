# TrueNegative

**Scan film and prints. Keep an archival TIFF of every frame.**

TrueNegative is a film-scanning companion for **TrueRenderer** and a **standalone macOS app**. Choose what to capture on a full-screen preview, organise scans by roll, and keep a TIFF master for each frame. If you already use TrueRenderer, send a scan straight to **Develop** and adjust it while keeping the original TIFF intact.

[Ask about pricing and availability](mailto:truerenderer@gmail.com?subject=TrueNegative%20purchase%20enquiry) · [Check scanner compatibility](#scanner-compatibility) · [See the TrueRenderer workflow](#from-scan-to-develop)

[![TrueNegative scan workspace in English with six numbered frames, the framing tools and 16-bit capture settings](assets/truenegative-scan-workspace.jpg)](assets/truenegative-scan-workspace.jpg)

*TrueNegative with a simulated film-holder preview and six frames outlined for capture.*

## What you can do

- **Frame each scan precisely.** Draw a rectangle or trace a custom outline on the SANE preview. Zoom and rotate the preview to place the frame edges accurately.
- **Keep a master for every frame.** Capture colour or grayscale TIFFs, including 16 bits per channel where the driver supports it. The capture record stores the scanner settings and the file checksum. A custom outline preserves transparency around the selected area.
- **Sample from the film before capture.** Pick the clear film base and a neutral area in the SANE preview. Send the scan to TrueRenderer with white balance that you can refine in Develop.

## Standalone or with TrueRenderer

| Workflow | How it works |
|---|---|
| **Standalone scanning** | Launch TrueNegative on its own. Scan into a roll folder and keep the TIFFs and capture records for your archive. |
| **TrueRenderer companion plug-in** | Install TrueNegative alongside TrueRenderer. Choose **File → Scan film…** from TrueRenderer or send a saved scan from TrueNegative. Open it in **Develop** to refine film inversion, white balance and exposure, then export a finished copy. The full workflow shown here uses TrueRenderer build 147. |

## From scan to Develop

**Frame the roll in TrueNegative.** Full-screen preview keeps the film and the numbered scan areas in view.

[![TrueNegative in full-screen preview with six numbered scan areas](assets/truenegative-preview-fullscreen.jpg)](assets/truenegative-preview-fullscreen.jpg)

**Continue in TrueRenderer.** Develop lets you refine white balance and exposure before exporting a finished copy.

[![TrueRenderer in full-screen Develop with the photograph, histogram and editing controls](assets/truerenderer-develop-fullscreen.jpg)](assets/truerenderer-develop-fullscreen.jpg)

[See the full-screen TrueRenderer grid](assets/truerenderer-grid-fullscreen.jpg)

## Scanner compatibility

**Current TrueNegative build** · Apple Silicon Mac with macOS 13 or later. Acquisition uses a compatible SANE installation or a manufacturer driver recognised by macOS Image Capture. Install the driver separately. The current installer requires a separately supplied firmware file for the Epson 2480 on SANE.

| Status | Scanner | What you can rely on |
|---|---|---|
| **Verified on hardware** | Epson Perfection 2480 Photo | Reflective flatbed scanning tested over USB with SANE `snapscan` and Epson `esfw41.bin`, including 16-bit RGB capture. Film transparency remains to be verified on this model. |
| **Driver candidates** | Epson Perfection V700, V750, V800 and V850 | SANE lists these models for `epson2`. Film capture in TrueNegative still requires verification on each model. |
| **Driver candidates** | Plustek OpticFilm 7200–7600 series and original 8100 and 8200i | Check the exact model and USB ID against SANE `genesys`. For the original 8100 and 8200i, the IDs are `07b3:130c` and `07b3:130d`. TrueNegative has yet to verify these units on hardware. |
| **Manufacturer-driver candidates** | Epson Perfection V500, V550 and V600, and newer Plustek OpticFilm families | Ask about your exact model and Mac version before buying. The available driver and the functions it exposes vary by scanner and hardware revision. |

The macOS Image Capture panel provides its own preview and controls. TrueNegative's custom frame outlines and preview eyedroppers are available through the SANE workflow. Windows scanner acquisition is planned. [SANE device list](https://www.sane-project.org/sane-mfgs.html) · [Epson 2480 driver information](https://snapscan.sourceforge.net/index.html)

## Purchase enquiries

Email [truerenderer@gmail.com](mailto:truerenderer@gmail.com?subject=TrueNegative%20purchase%20enquiry) for pricing, availability and help checking your scanner. Include the scanner model, macOS version and film formats you use.

## License and image credits

TrueNegative is proprietary software by Antonio Dicorato. See the [license](LICENSE). Drivers, firmware and third-party components keep their own terms.

The screenshots contain public-domain U.S. National Park Service photographs. Credits and original sources are listed below.

- *Grand Teton – Sunrise* and *Avalanche Lake* — NPS / David Restivo. [Grand Teton – Sunrise](https://commons.wikimedia.org/wiki/File:Grand_Teton_National_Park_(33106145651).jpg) · [Avalanche Lake](https://commons.wikimedia.org/wiki/File:Avalanche_Lake,_Glacier_National_Park.jpg)
- *Grand Teton – Winter* — National Park Service. [Grand Teton – Winter](https://commons.wikimedia.org/wiki/File:Grand_Teton_in_Winter-NPS.jpg)
- *Zion – The Watchman* — NPS Photo. [Zion – The Watchman](https://npgallery.nps.gov/AssetDetail/98b15eba-155d-451f-6776-104114f96789)
