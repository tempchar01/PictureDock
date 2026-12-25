<h1><img src="docs/picturedock.png" width="48" height="48" align="absmiddle" alt=""> PictureDock</h1>

**[Download 1.1.0](https://github.com/tempchar01/PictureDock/releases/tag/v1.1.0)** · [Русский](README.md) · [Gallery](docs/gallery.md) · [What's new in 1.1.0](docs/release-1.1.0.md)

PictureDock is a free Windows app for reviewing a shoot, comparing similar frames and preparing photos to share or print.

![An autumn lake in PictureDock with file details and the RGB histogram open](docs/screenshots/viewer.webp)

### From selection to export

Open a photo and browse its folder in the filmstrip. Use the magnifier to check focus or sample a pixel with the color picker. To choose between two shots, put them side by side and zoom in on both at once.

| [Compare two frames](docs/screenshots/compare.webp) | [Process a folder](docs/screenshots/batch.webp) |
| --- | --- |
| ![Two waterfalls at the same zoom](docs/screenshots/compare.webp) | ![Batch queue with four photos and an export preview](docs/screenshots/batch.webp) |

Crop, adjust color and save a copy. For a full folder, choose the output size, format and naming pattern once. To share the selection on a single page, make a contact sheet with captions and save it as a PDF.

### Installation

[Setup.exe](https://github.com/tempchar01/PictureDock/releases/download/v1.1.0/PictureDock-1.1.0-Windows-x64-Setup.exe) · [Portable.zip](https://github.com/tempchar01/PictureDock/releases/download/v1.1.0/PictureDock-1.1.0-Windows-x64-Portable.zip) · [SHA-256](https://github.com/tempchar01/PictureDock/releases/download/v1.1.0/SHA256SUMS.txt)

Both editions require **Windows 10 or 11 x64**, [WebView2 Evergreen](https://developer.microsoft.com/microsoft-edge/webview2/) and [Visual C++ v14 x64](https://aka.ms/vc14/vc_redist.x64.exe) 14.51.36231 or later. Install missing components from Microsoft first.

- **Setup** installs PictureDock for the current user. Choose your default image viewer in Windows Settings.
- **Portable** runs without installation. Extract the entire ZIP into a writable folder and run `PictureDock.exe`. Keep `Backend` next to it.

### Formats

Open JPEG, PNG, WebP, TIFF, animated GIF and WebP, eight camera RAW formats and [more](docs/compatibility.md). AVIF, HEIC and HEIF are read-only and require the corresponding Windows decoder. Save a copy as PNG or JPEG. PSD and PSB open as flattened images. A very large photo may fit in the viewer but exceed the memory available for editing.

[License](LICENSE.txt) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [Privacy](docs/privacy.md)

Created by Maksim Pershikov · [Report an issue](https://github.com/tempchar01/PictureDock/issues/new/choose) · [Contact](mailto:tempchar1@outlook.com) · [Support the project](https://app.lava.top/tempchar)
