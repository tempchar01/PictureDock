# PictureDock 1.1.0 · Third-party notices

[Русский](README.md) · [English](README.en.md)

Условия PictureDock относятся к собственной части приложения. Для библиотек, шрифтов и фотографий действуют отдельные лицензии. Уведомления и условия Microsoft приведены ниже. Лицензия PictureDock не ограничивает права получателей по этим документам.

The PictureDock license covers the proprietary application. Third-party licenses govern their respective components and take precedence for those components.

| Component | Terms and notices |
| --- | --- |
| Rust crates, Tauri, React, Glisse, Vite, WebView2 loader and Inter | [Versioned inventory, copyright and license texts](docs/licenses/THIRD_PARTY_NOTICES.txt) |
| Rust standard library | [Rust notices](docs/licenses/Rust-COPYRIGHT-library.html) |
| Native libraries including libvips, LibRaw, GLib and libexif | [Backend notices and license texts](docs/licenses/Backend-NOTICES.txt) |
| AVIF, HEIC, HEIF | Optional system decoding via Windows Imaging Component. No AV1 or HEVC codec is distributed. |
| Setup | [NSIS](docs/licenses/NSIS-LICENSE.txt) · [Microsoft WebView2 terms](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) |
| Photographs | [Credits and permissions](docs/gallery.md#credits) |

### Source availability and replacement

The matching source for [option-ext 0.2.0](https://crates.io/api/v1/crates/option-ext/0.2.0/download) is supplied as `Licenses/option-ext-0.2.0.crate` under [MPL 2.0](https://www.mozilla.org/MPL/2.0/). Its SHA-256 is `04744f49eae99ab78e0d5c0b603ab218f515ea8cfe5a456d7629ad883a3b6e7d`.

The corresponding source and build instructions for the native libraries are available alongside both binary packages in [Backend-Sources.zip](https://github.com/tempchar01/PictureDock/releases/download/v1.1.0/Backend-Sources.zip). The kit includes the LGPL 2.1 patch for LibRaw X-Trans buffer checks. The LGPL libraries are loaded from `Backend`. Recipients may use compatible replacements, modify the program for their own use and reverse engineer it to debug those modifications under the applicable LGPL. The libraries are provided without warranty.

This software is based in part on the work of the Independent JPEG Group. This product includes DNG technology under license by Adobe.

Microsoft Visual C++ runtime © Microsoft Corporation. All rights reserved. LibRaw and the native worker link the static runtime. Libvips uses the installed [Microsoft Visual C++ v14 x64 runtime](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist). The packages do not ship a VC Redistributable DLL. WebView2 is installed separately. See the [privacy notice](docs/privacy.md) for diagnostic data and Microsoft Defender SmartScreen.

For questions or help obtaining third-party source files, contact [Maksim Pershikov](mailto:tempchar1@outlook.com).
