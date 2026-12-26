<h1 align="center"><img src="docs/picturedock.png" width="48" height="48" align="absmiddle" alt=""> PictureDock</h1>
<p align="center"><strong>From the first RAW preview to a contact sheet for your client</strong><br>
Windows 10 and 11 x64 · About 12 MB · Free for personal and professional use</p>
<p align="center"><strong><a href="https://github.com/tempchar01/PictureDock/releases/download/v1.1.0/PictureDock-1.1.0-Windows-x64-Setup.exe">Download Setup.exe</a>　·　<a href="https://github.com/tempchar01/PictureDock/releases/download/v1.1.0/PictureDock-1.1.0-Windows-x64-Portable.zip">Download Portable.zip</a></strong><br>
<a href="https://github.com/tempchar01/PictureDock/releases/tag/v1.1.0">Version 1.1.0</a> · <a href="https://github.com/tempchar01/PictureDock/releases/download/v1.1.0/SHA256SUMS.txt">SHA-256</a> · <a href="docs/gallery.en.md">Gallery</a> · <a href="README.md">Русский</a></p>

![Lake Bordaglia in dark mode with image details and the RGB histogram on the right](docs/screenshots/en/viewer-dark.webp)
*Viewer. Browse the filmstrip, check focus with the magnifier and sample a pixel with the color picker. Prefer solid panels? Turn off the glass effect in Settings.*

PictureDock processes photos on your computer. It requires no account and collects no telemetry of its own. The WebView2 runtime may send diagnostic data to Microsoft. [Privacy details](docs/privacy.md)

### Five workspaces for one shoot

Once you’ve narrowed the selection, put two similar shots side by side. Zoom in and pan to a detail in one frame. The other follows. Crop the keeper and adjust the colors before export.

| Compare | Quick Edit |
| --- | --- |
| ![Two waterfalls with synchronized zoom and pan](docs/screenshots/en/compare.webp) | ![Color controls and an RGB histogram beside a waterfall](docs/screenshots/en/quick-edit.webp) |
| Inspect the same area in both frames as you move. | Adjust brightness, contrast and saturation. Check the histogram and switch back to the original. |

| Batch Processing | Contact Sheet |
| --- | --- |
| ![Five files queued with a naming pattern and a 3 MB limit](docs/screenshots/en/batch.webp) | ![Four photos with filenames on a landscape A4 page](docs/screenshots/en/contact-sheet.webp) |
| Resize, convert and rename the whole series with one pattern. | Send a captioned PDF so your client can pick shots by filename. |

### RAW files and gigapixel images

**RAW.** An embedded preview appears first when available. PictureDock then develops the sensor data into RGB16, with 16 bits per channel. This works with supported camera models across eight RAW formats. [Sony ARW example](docs/gallery.en.md#raw)

**TIFF and BigTIFF.** As you zoom in, PictureDock loads the regions you need. We verified [100% viewing on a 1,600 MP test BigTIFF](docs/gallery.en.md#bigtiff) in version 1.1.0. Editing an image that large can still exceed available memory.

### Export to a file size limit

Need a JPEG under 2 MB? Set the limit and PictureDock adjusts quality while keeping the pixel dimensions. If the file can’t fit, it won’t be saved. In a batch, the limit applies to each file. [See the export dialog](docs/gallery.en.md#export)

PictureDock chooses a bit depth for the output format and preserves compatible ICC profiles. Choose PNG or TIFF for transparency and 16-bit color. JPEG fills transparent areas with a background. EXIF, including GPS coordinates, is removed by default.

### Installation and limitations

Both editions require [WebView2 Evergreen](https://developer.microsoft.com/microsoft-edge/webview2/) and [Visual C++ v14 x64](https://aka.ms/vc14/vc_redist.x64.exe) 14.51.36231 or later. **Setup** installs for the current user. For **Portable**, extract the entire ZIP into a writable folder and run `PictureDock.exe`. Keep `Backend` beside it.

AVIF, HEIC and HEIF require a Windows decoder. PSD and PSB open as flattened images. TIFF opens on the first page only. [Formats and limitations](docs/compatibility.md) · [What’s new](docs/release-1.1.0.md) · [Accessibility](ACCESSIBILITY.md)

[License](LICENSE.txt) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [Reporting bugs and ideas](CONTRIBUTING.md) · [Open an issue](https://github.com/tempchar01/PictureDock/issues/new/choose)

Created by Maksim Pershikov · [Contact](mailto:tempchar1@outlook.com) · [Support the project](https://app.lava.top/tempchar)
