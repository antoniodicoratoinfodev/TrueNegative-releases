<p align="center"><img src="assets/truenegative-logo.png" width="135" alt="TrueNegative"></p>

<h1 align="center">TrueNegative</h1>

**Film and print scanning for macOS, with individual adjustments for every frame.**

TrueNegative converts negatives, saves the original TIFFs by roll and sends scans to [TrueRenderer](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases) for cataloguing and layered editing. It also works on its own.

**Mac beta 0.1.7 · build 41** · Apple Silicon · macOS 13 or later · Compatible SANE driver and `scanimage` required.

[Scanner compatibility](#compatibility) · [Purchase enquiries](#purchase-enquiries) · [Scan animations](#scan-animations) · [Negative conversion](#from-negative-to-positive)

[![TrueNegative in full screen with a connected scanner ready for a preview](assets/truenegative-scanner-ready.jpg)](assets/truenegative-scanner-ready.jpg)

## Key features

- **Batch scanning** captures up to 36 marked areas from a single preview.
- **Per-frame development** keeps separate adjustments and undo history for each photograph.
- **Negative conversion** supports colour and black-and-white film, with automatic or manual controls.
- **Roll archive** keeps each TIFF together with its capture settings.

## Scan animations

The simulated scanner loads the film, advances each frame and sweeps the light across it. The **Kitten** preview below uses the cat photographs from development build 43. The film artwork only affects the animation.

<p align="center"><a href="assets/scan-kitten.webp"><img src="assets/preview/scan-kitten.webp" width="490" alt="Front close-up of the Kitten film strip moving through the scanner"></a></p>

[Kitten at full size](assets/scan-kitten.webp) · All five loops are rendered at 60 fps and encoded as lossless WebP. Each preview links to its full-size animation.

<details>
<summary>Isometric view · whole scanner and film close-up</summary>

| Whole scanner | Film close-up |
| --- | --- |
| [![Three-quarter view of the entire scanner loading a roll and reading frames](assets/preview/scan-isometric.webp)](assets/scan-isometric.webp) | [![Three-quarter close-up of the film advancing under the scanning light](assets/preview/scan-isometric-zoom.webp)](assets/scan-isometric-zoom.webp) |

</details>

<details>
<summary>Front view · whole scanner and film close-up</summary>

| Whole scanner | Film close-up |
| --- | --- |
| [![Full scanner seen from the front during a simulated scan](assets/preview/scan-front.webp)](assets/scan-front.webp) | [![Front close-up of the film holder and moving light](assets/preview/scan-front-zoom.webp)](assets/scan-front-zoom.webp) |

</details>

## Frame selection

TrueNegative suggests frame boundaries or accepts rectangles and custom outlines. Numbered areas set the capture order. Each frame has its own crop, curves, colour, detail and local masks.

[![Two real 35 mm negatives outlined in capture order with the Scanner controls visible](assets/truenegative-scan-workspace.jpg)](assets/truenegative-scan-workspace.jpg)

<details>
<summary>The same two frames after automatic conversion</summary>

[![The two developed rose photographs side by side in full screen with Tools hidden](assets/truenegative-preview-positive-fullscreen.jpg)](assets/truenegative-preview-positive-fullscreen.jpg)

</details>

## From negative to positive

These two 35 mm frames were scanned on an **Epson Perfection 2480 Photo**. Auto color measures the RGB range of each frame separately, preserving the different lighting in the two photographs.

| Frame | Negative · Original TIFF | Positive · Auto color |
| :---: | :---: | :---: |
| **01** | [![Frame 1 · original colour negative of a rose](assets/rose-negative.jpg)](assets/rose-negative.jpg) | [![Frame 1 · red rose against a yellow background](assets/rose-positive.jpg)](assets/rose-positive.jpg) |
| **02** | [![Frame 2 · original colour negative of the backlit rose](assets/rose-2-negative.jpg)](assets/rose-2-negative.jpg) | [![Frame 2 · bright pink petals and a diagonal stem after conversion](assets/rose-2-positive.jpg)](assets/rose-2-positive.jpg) |

<details>
<summary>Film base, white balance and conversion modes</summary>

- **Film base and white balance** can use shared samples from clear film and neutral grey, or each frame can have its own white balance in Develop.
- **Auto color** measures shadows and highlights per channel. The final TIFF can differ from the lower-resolution preview.
- **Manual** keeps fixed RGB ranges and a shared contrast curve throughout capture.
- **Linear density** controls midtone brightness through the density scale.

</details>

## TIFF masters and roll archive

Each frame has a numbered TIFF and a matching `.acquisizione.json` capture record. Custom outlines leave the surrounding area transparent and preserve the full rectangular scan in `Originali/`.

TrueNegative reopens earlier rolls and exports numbered 16-bit sRGB TIFF copies. Standalone edits last for the session. [TrueRenderer for Mac](https://github.com/antoniodicoratoinfodev/TrueRenderer-releases) imports each frame’s development settings and saves further edits in its catalogue.

<details>
<summary>Storage locations and TrueRenderer workspace</summary>

Standalone Mac scans are stored in `~/Applications/TrueNegative/Profilo/Scansioni/`. When launched by TrueRenderer, scans go into the active TrueRenderer profile.

[![Full-screen Develop view in TrueRenderer build 155 with a sample landscape](assets/truerenderer-develop-fullscreen.jpg)](assets/truerenderer-develop-fullscreen.jpg)

[See the full-screen TrueRenderer grid](assets/truerenderer-grid-fullscreen.jpg)

</details>

## Compatibility

Available sources, resolutions and bit depths depend on the scanner driver. The Mac beta uses SANE. Drivers and firmware are separate.

<details>
<summary>Epson Perfection 2480 Photo</summary>

The `snapscan` backend may require the manufacturer’s `esfw41.bin` firmware. The Transparency Adapter reads frames 1–3 in holder position A and 4–6 in position B.

</details>

## Purchase enquiries

[Contact Antonio Dicorato](mailto:truerenderer@gmail.com?subject=TrueNegative%20purchase%20enquiry) for pricing and availability on macOS, Windows or Linux. Include the scanner model, operating system version and film formats.

## License and image credits

TrueNegative is proprietary software by Antonio Dicorato. See the [license](LICENSE). Third-party components remain subject to their own licences.

The [Kitten photographs](assets/scanner-kitten.txt) are CC0 images from Wikimedia Commons, cropped and converted to simulated colour negatives.

The rose photographs come from two original 35 mm film scans. The TrueRenderer screenshots use public-domain U.S. National Park Service photographs. Credits and original sources are listed below.

- *Grand Teton – Sunrise* and *Avalanche Lake* — NPS / David Restivo. [Grand Teton – Sunrise](https://commons.wikimedia.org/wiki/File:Grand_Teton_National_Park_(33106145651).jpg) · [Avalanche Lake](https://commons.wikimedia.org/wiki/File:Avalanche_Lake,_Glacier_National_Park.jpg)
- *Grand Teton – Winter* — National Park Service. [Grand Teton – Winter](https://commons.wikimedia.org/wiki/File:Grand_Teton_in_Winter-NPS.jpg)
- *Zion – The Watchman* — NPS Photo. [Zion – The Watchman](https://npgallery.nps.gov/AssetDetail/98b15eba-155d-451f-6776-104114f96789)
