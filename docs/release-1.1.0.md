# PictureDock 1.1.0 · Windows x64

[Русский](../README.md) · [English](../README.en.md) · [Форматы / Formats](compatibility.md)

## Что изменилось

- При сохранении PictureDock сам подбирает глубину цвета и обрабатывает прозрачность. Ограничение в МБ действует на каждый файл. Фон и сохранение EXIF доступны в дополнительных настройках.
- Добавлена проверка размеров буферов при проявке Fujifilm X‑Trans.
- На масштабе 100% загружаются все видимые участки фотографии. Сравнение снимков разного размера сохраняет общий масштаб относительно вписанного кадра.
- Для больших TIFF и BigTIFF программа запрашивает нужные области. При работе с крупными JPEG и PNG временный кэш создаётся по мере необходимости.
- Для поддерживаемых RAW сначала появляется встроенное превью, если оно есть, затем изображение RGB16. Клавиша Esc отменяет проявку.
- Добавлен просмотр сведённых PSB. При открытии ICO программа выбирает самый крупный читаемый вариант.

Для обычной установки выберите Setup. Для запуска из папки распакуйте Portable целиком. Для обоих вариантов нужны WebView2 и Visual C++ v14 x64. Для чтения AVIF, HEIC и HEIF используются системные кодеки Windows. Встроенных кодеков AV1 и HEVC и записи AVIF нет. JPEG XL в этот выпуск не входит.

## What's changed

- Export now handles color depth and transparency automatically. The optional MB limit applies to each file. Background and EXIF controls are under advanced settings.
- Added buffer dimension checks for Fujifilm X-Trans RAW development.
- At 100% zoom the viewer loads all visible tiles. Synchronized comparison now scales each photo relative to its own fit size.
- Large TIFF and BigTIFF images can be read by region. Large JPEG and PNG files use temporary storage on demand.
- Supported RAW files show an embedded preview when available, followed by a 16-bit RGB image. Press Esc to cancel development.
- Open flattened PSB files and see the largest readable image in a multi-size ICO.

Choose Setup for a per-user installation or extract the entire Portable ZIP to run from a folder. Both require WebView2 and Visual C++ v14 x64. AVIF, HEIC and HEIF use Windows decoders. This release has no bundled AV1 or HEVC codec and no AVIF export. JPEG XL is not included.

Created by Maksim Pershikov · [Contact](mailto:tempchar1@outlook.com) · [Support](https://app.lava.top/tempchar)
