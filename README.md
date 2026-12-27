<p align="center"><img src="assets/truenegative-logo.png" width="135" alt="TrueNegative"></p>

<h1 align="center">TrueNegative</h1>

<p align="center"><strong>Film and print scanning for Mac</strong></p>

<p align="center">Up to <strong>36 frames in one batch</strong>, each with its own colour, contrast and crop.<br>TrueNegative keeps the original TIFF masters together by roll.</p>

<p align="center"><strong><a href="#downloads">Download the Mac beta</a></strong> · <a href="mailto:truerenderer@gmail.com?subject=TrueNegative%20pricing"><strong>Request pricing</strong></a> · <a href="#from-negative-to-positive">Before and after</a> · <a href="#mac-beta">Mac beta · Colour &amp; restoration</a> · <a href="#scanner-compatibility">Scanner compatibility</a></p>

[![The two developed rose photographs side by side in full screen with Tools hidden](assets/truenegative-preview-positive-fullscreen.jpg)](assets/truenegative-preview-positive-fullscreen.jpg)

*Two 35 mm frames scanned with an Epson Perfection 2480 Photo. The workspace previews use a simulated scanner in TrueNegative 0.1.7 for Mac, builds 52 and 53.*

## Downloads

<!-- macos-download:start -->

| Platform | Download | Version |
|---|---|---|
| **macOS · Apple Silicon** | **[Download for Mac — Installer PKG · 63 MB](https://github.com/antoniodicoratoinfodev/TrueNegative-releases/releases/download/v0.3.1.0.65-macos.20261222/TrueNegative-0.3.1.0.65-macos-arm64.pkg)** | 0.3.1.0.65 · Beta |

<!-- macos-download:end -->

**[Request beta access](mailto:truerenderer@gmail.com?subject=TrueNegative%20beta%20access)** · [Scanner compatibility](#scanner-compatibility) · [Release notes](https://github.com/antoniodicoratoinfodev/TrueNegative-releases/releases/tag/v0.3.1.0.65-macos.20261222) · [SHA-256 checksum](https://github.com/antoniodicoratoinfodev/TrueNegative-releases/releases/download/v0.3.1.0.65-macos.20261222/SHA256SUMS.txt)

macOS 13 or later. Sign-in is required. The PKG is unsigned. The app is ad-hoc signed and has not been notarised.

## From negative to positive

The first rose sits in warm, soft light. In the next frame, sunlight catches the edges of the petals. **Auto color** measures the red, green and blue channels separately for each negative, giving each photograph its own starting point.

| 01 · Negative | 01 · Positive | 02 · Negative | 02 · Positive |
| :---: | :---: | :---: | :---: |
| <a href="assets/rose-negative.jpg"><img src="assets/preview-rose-negative.jpg" width="212" alt="Frame 1 · colour negative of a rose"></a> | <a href="assets/rose-positive.jpg"><img src="assets/preview-rose-positive.jpg" width="212" alt="Frame 1 · red rose against a warm yellow background"></a> | <a href="assets/rose-2-negative.jpg"><img src="assets/preview-rose-2-negative.jpg" width="212" alt="Frame 2 · colour negative of a backlit rose"></a> | <a href="assets/rose-2-positive.jpg"><img src="assets/preview-rose-2-positive.jpg" width="212" alt="Frame 2 · sunlight on pink petals and a diagonal stem"></a> |

*Details from the original negatives and the retouched positives. Each image links to the full workspace.*

**Manual RGB controls** give each channel its own black point and density range. **Linear density** offers a simpler conversion. TrueNegative also develops black-and-white negatives and scans slides and prints as positives.

## Batch scanning

TrueNegative suggests frames from the openings in a dark film holder. Rectangles and custom outlines accommodate mixed sizes on the same scan bed. Numbers show the capture order. The outlines and sample points stay aligned with the film as the preview rotates.

[![Two 35 mm rose negatives outlined in capture order with the Scanner controls on the right](assets/truenegative-scan-workspace.jpg)](assets/truenegative-scan-workspace.jpg)

### A separate edit for every frame

An unexposed edge of film gives the strip a common base. A neutral sample sets white balance. Curves and local masks bring out detail in backlit petals without changing the next frame. Each frame has its own edit history during the session.

[![The first rose in the TIFF workspace with the RGB histogram, film conversion settings and exposure controls](assets/rose-positive.jpg)](assets/rose-positive.jpg)

*The TIFF workspace pairs a full-resolution master with an RGB histogram and film controls. Automatic cleanup targets dust and small marks.*

#### Film conversion, tone and detail

The RGB histogram shows how black points, density ranges, midpoint and contrast shape the positive. A descending point curve offers another way to invert a scan. Crop, geometry, optics, sharpening and advanced colour controls are independent for each frame. Individual adjustments can be switched off and restored with their values intact.

In the **Mac preview**, **Develop** and **TIFF** share the same histogram controls. Red, green and blue keep a common scale, so a peak is easy to compare from one channel to the next.

### Workspace layouts

Six themes, three icon styles, four tab styles and a resizable panel on either side shape the workspace. Both layouts below show the same scanner in Mac build 53.

| Standard · tools on the right | White 80% · tools on the left |
| --- | --- |
| <a href="assets/scanner-standard.jpg"><img src="assets/scanner-standard.jpg" width="420" alt="Dark scanner workspace with controls on the right"></a> | <a href="assets/scanner-white-80.jpg"><img src="assets/scanner-white-80.jpg" width="420" alt="Light scanner workspace with controls on the left"></a> |

## Mac beta

*TrueNegative 0.3.1.0.65 for Apple Silicon. The gallery shows earlier builds.*

[Colour across a roll](#one-roll-different-light) · [Restoration](#dust-scratches-and-film-grain) · [Multipass and exposure options](#scanner-compatibility)

**Workspace preferences** (Mac preview) · The menu groups scanner, roll and workspace settings by category. Develop has ten switch styles, with a round graphite button as the default. When opened from TrueRenderer, TrueNegative follows its theme, icons, tabs and switches. On its own, it remembers its own appearance settings.

### One roll, different light

The warmth of a late afternoon can carry through a roll without making every frame equally bright. The **AI assistant** can extract a palette from a reference frame, adapt its colours to a different scene or learn a treatment from an aligned before-and-after pair.

**Check series** shows which open TIFFs would change and which need individual attention. A style card can preserve the light in each frame, protect skin tones and neutrals, and travel between TrueNegative and TrueRenderer.

A whole frame, a selected area or a single face can guide the light measurement. Optional local memory keeps preferences and feedback by project or film stock. Colour strength and the balance of shadows, midtones and highlights remain adjustable. A compatible global colour layer can be copied into a reusable card. Before-and-after palettes and warnings for new colours outside sRGB help assess the result. An optional companion client can propose the grade for just the frames matching a description.

### Dust, scratches and film grain

A fine scratch can run alongside a strand of hair. The **Isolated marks only** filter prioritises likely defects. A wider search flags less certain areas for review. A synchronised **1:1 view** pairs the full frame with a close-up of the repair and its source texture. You decide what to keep.

#### Restoration, portrait detail and protected areas

- **Scan cleanup** offers sensitivity, strength and protected areas. Maps highlight possible dust, scratches, halos, noise and changes in sharpness, colour and texture.
- **Scratch repair** checks the path and both edges against the sampled area. Clone and healing strokes can be compared with the original. Portrait checks compare skin texture and colour at the same points before and after an edit.
- **Compare repairs** tests up to four source areas with cloning, healing or both in sequence. It checks for remaining marks across the width of the scratch and can recommend keeping the original.

**No extra AI subscription is required.** If your existing AI subscription includes image editing, **Generate and edit** lets you copy the image and instructions to your provider’s app and paste the result back. You can also run AI models locally on your Mac without a subscription or usage credits.

Optional image API requests require your confirmation and may be billed separately by the provider.

### Generate and edit

A torn corner of a print can be filled using the surrounding scene as a guide. Other options remove an object, extend the borders, transform the whole image or create an image from text. Up to three variants can be compared at adjustable opacity, with checks for seams and changes in grain. Generated detail is an interpretation. A new layered project or 16-bit PNG keeps it separate from the TIFF master.

The built-in manager downloads, verifies and removes six optional model profiles on Apple Silicon with Python 3. LaMa specialises in repairs. SD 1.5, SDXL, SDXL Lightning, FLUX.2 Klein 4B and Z-Image Turbo support local creation up to 4,096 × 4,096 px.

### Assisted scanning and connected tools

The assistant can review driver settings, adjust frame outlines and capture order, rotate the overview and sample the film base and white balance. Starting a physical scan requires separate confirmation.

**Film analysis** compares film base, density and colour shifts across scans. Measurements include a waveform, vectorscope, false colour and ΔE00 colour differences. An authorised client can compare up to eight edit variants against clipping and texture limits.

Direct commands and measurements work without an AI model. The assistant can also use a local vision model or an optional external service. Time-limited access through the local API, CLI or MCP supports continuous review and a virtual pointer for samples and strokes. On a native TIFF, proposals can include local masks, brush strokes and a handwritten signature. The photographer reviews the changes in TrueNegative.

### A note from Antonio on photography and AI

> For me, photography is a deeply human and personal process. It’s made by people, for people.
>
> From the moment I press the shutter to the final adjustment, I make countless small choices. Sometimes a single change seems insignificant. Then I look at the photograph again and see my vision taking shape in the sum of those choices.
>
> I also know how much AI can help people who make a living from photography. In commercial and industrial work, letting AI repeat the same correction across hundreds of photographs can save hours.
>
> The very step I’d happily leave to AI might be the one you care about most. That’s why I want you to decide whether, when and how to use AI in TrueNegative.
>
> **Antonio, creator of TrueNegative**

## Scanner views

During capture, the scanner animation shows the full device or a close-up of the film from two angles.

[![Six synchronised scanner views. Isometric on the left and front on the right, with full scanner, film and Kitten close-ups.](assets/preview/scanner-views.svg)](assets/preview/scanner-views.svg)

| Isometric | Front |
| :---: | :---: |
| [Scanner](assets/scan-isometric.webp) · [Film](assets/scan-isometric-zoom.webp) · [Kitten](assets/scan-isometric-kitten.webp) | [Scanner](assets/scan-front.webp) · [Film](assets/scan-front-zoom.webp) · [Kitten](assets/scan-kitten.webp) |

## Your film archive

Each **full-resolution TIFF master** comes with a record of the scan settings. TrueNegative exports the finished photograph as a separate **16-bit sRGB TIFF**, leaving the original scan ready for a fresh edit.

**Roll archive** (Mac beta) · Rolls saved from build 53 onwards reopen from their original folder under the same user profile, with the capture settings for each frame. The TIFF workspace recognises compatible RGB and greyscale ICC profiles.

TrueNegative works on its own. With the combined plan, a roll can go straight to [TrueRenderer](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases) for cataloguing and layered retouching, with each frame’s initial development settings in place. Simulated exposures stay with the exported TrueNegative copy.

*Catalogue and Develop in TrueRenderer for Mac (build 164).*

| TrueRenderer · Catalogue | TrueRenderer · Develop |
| --- | --- |
| [![Four landscapes in the TrueRenderer catalogue with camera settings on the right](assets/truerenderer-grid-fullscreen.jpg)](assets/truerenderer-grid-fullscreen.jpg) | [![Grand Teton – Sunrise in TrueRenderer with white balance, Light controls and the filmstrip](assets/truerenderer-develop-fullscreen.jpg)](assets/truerenderer-develop-fullscreen.jpg) |

## Scanner compatibility

**Mac beta** · Apple Silicon · macOS 13 or later

Batch scanning requires a compatible SANE driver and `scanimage`. Film requires transparency support. Resolution and bit depth depend on the scanner and driver.

### Additional capture options in the Mac beta

| Capture option | What it brings to the scan |
| --- | --- |
| **Single pass** | One physical reading per frame. |
| **Multipass** | Up to 16 readings at the same exposure help reduce random noise when the film stays still. |
| **Multiple exposures** | Compatible scanners can bracket two to seven exposure times for dense and transparent areas. The Epson Perfection 2480 Photo uses Base and Long with its dedicated driver extension. |
| **Combined** | Repeated passes at each exposure, up to 16 readings per frame. |
| **Simulated exposures** | Three, five or seven virtual exposures (±1, ±2 or ±3 EV) from one TIFF, with separate strength and noise controls. This changes the positive without another scan and cannot recover detail clipped in every reading. |

Searchable settings show each scanner’s sources, resolutions and bit depths. Driver checks flag inactive or read-only options. The macOS scanner panel can also bring TIFFs from compatible local or network scanners into a roll. TrueNegative manages multiple physical readings through SANE.

**[Check compatibility and request a quote](mailto:truerenderer@gmail.com?subject=TrueNegative%20compatibility%20and%20pricing)** · [Full workspace](assets/truenegative-scanner-ready.jpg)

## License and image credits

TrueNegative is proprietary software by Antonio Dicorato. See the [license](LICENSE). Third-party components remain subject to their own licences.

The [Kitten photographs](assets/scanner-kitten.txt) are CC0 images from Wikimedia Commons, cropped and converted to simulated colour negatives.

The rose photographs come from two original 35 mm film scans. The TrueRenderer screenshots use public-domain U.S. National Park Service photographs. Credits and original sources are listed below.

- *Grand Teton – Sunrise* and *Avalanche Lake* — NPS / David Restivo. [Grand Teton – Sunrise](https://commons.wikimedia.org/wiki/File:Grand_Teton_National_Park_(33106145651).jpg) · [Avalanche Lake](https://commons.wikimedia.org/wiki/File:Avalanche_Lake,_Glacier_National_Park.jpg)
- *Grand Teton – Winter* — National Park Service. [Grand Teton – Winter](https://commons.wikimedia.org/wiki/File:Grand_Teton_in_Winter-NPS.jpg)
- *Zion – The Watchman* — NPS Photo. [Zion – The Watchman](https://npgallery.nps.gov/AssetDetail/98b15eba-155d-451f-6776-104114f96789)
