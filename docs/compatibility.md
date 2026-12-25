# PictureDock 1.1.0 · Форматы / Formats

[Русский](../README.md) · [English](../README.en.md)

**Windows 10/11 x64** · WebView2 Evergreen · [Visual C++ v14 x64](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) ≥ 14.51.36231. Проверки проводились на Windows 10 x64. Отдельный прогон Windows 11 не выполнялся. / Tested on Windows 10 x64. Windows 11 was not independently tested.

| Формат / Format | Просмотр / View | Экспорт / Export | Особенности / Notes |
| --- | --- | --- | --- |
| JPG, JPEG, JFIF | ✓ | JPEG | Настройка качества / Adjustable quality |
| PNG, BMP, TGA | ✓ | ✓ | Статические изображения / Stills |
| TIF, TIFF, BigTIFF | ✓ | TIFF | Первая страница, без записи BigTIFF / First page, no BigTIFF output |
| WebP | ✓ | WebP | Анимация при просмотре, запись без потерь одного кадра / Animation playback, lossless still export |
| GIF | ✓ | — | Включая анимацию / Includes animation |
| PNM, PBM, PGM, PPM | ✓ | PBM, PGM, PPM | PBM чёрно-белый / Monochrome PBM |
| ICO | ✓ | ICO | Крупнейший читаемый вариант, запись до 256 × 256 / Largest readable entry, up to 256 × 256 on export |
| AVIF | WIC | — | Нужен системный декодер AV1 и поддержка контейнера / Requires AV1 and HEIF support in Windows |
| HEIC, HEIF | WIC | — | Зависит от установленного кодека Windows / Requires a compatible Windows codec |
| CR2, CR3, NEF, ARW, DNG, RAF, ORF, RW2 | ✓ | — | Превью и проявка RGB16 для поддерживаемых камер / Preview and RGB16 development for supported cameras |
| PSD, PSB | ✓ | — | Сведённое изображение RGB или Gray, 8 бит / Flattened 8-bit RGB or grayscale |
| SVG | ✓ | — | Статическое подмножество UTF-8 без DTD, до 2 МиБ и 8 Мп / Static UTF-8 subset without DTD, up to 2 MiB and 8 MP |
| DDS, HDR, EXR | ✓ | — | Поддерживаются отдельные варианты / Selected variants only |
| JPEG XL | — | — | Не входит в 1.1.0 / Not included in 1.1.0 |

## Ограничения

- Прочерк в столбце экспорта означает, что программа не записывает этот формат. Контактные листы можно сохранить в PDF, JPEG и PNG.
- В Viewer воспроизводится анимация. Для правки и сравнения используется первый кадр. Поддержка RAW зависит от камеры и режима съёмки. Цвет может отличаться от камерного JPEG.
- При просмотре отдельных TIFF программа читает видимые области. Для примера BigTIFF размером 40 000 × 40 000 пикселей это сработало. Для правки нужен полный буфер, предел составляет до 160 Мп и 65 535 пикселей по стороне при достаточной памяти.
- На тестовом компьютере Windows не смогла декодировать AVIF и HEIC/HEIF. Проверено сообщение об отсутствии кодека. Для остальных форматов поддержка зависит от конкретного варианта файла.

## Limits

- A dash under Export means the app cannot write that format. Contact sheets can be saved as PDF, JPEG or PNG.
- Viewer plays animations. Editing and comparison use the first frame. RAW support depends on the camera and shooting mode. Colors may differ from the camera JPEG.
- The viewer can read visible regions of large TIFFs. A 40,000 × 40,000 BigTIFF opened in testing. Editing needs a full buffer and is limited to 160 MP and 65,535 pixels per side, subject to available memory.
- The test PC lacked a working system decoder for AVIF and HEIC/HEIF. The missing-codec response was verified. Support for other formats depends on the file variant.

## Сохранение / Saving

PNG и TIFF подходят для изображений с прозрачностью и 16 битами на канал. Совместимый ICC сохраняется. При коррекции цвета и преобразовании профилированного CMYK используются цвета sRGB. Без профиля точное совпадение CMYK с печатью не гарантируется. JPEG сохраняет 8 бит на канал и заменяет прозрачность фоном, по умолчанию белым. Для ICO изображение вписывается в 256 × 256. TGA записывается без сжатия. EXIF, включая координаты, по умолчанию удаляется.

При заданном лимите программа подбирает качество JPEG, сохраняя разрешение. Если лимит недостижим, файл не создаётся. Для контактных листов ограничение применяется отдельно к каждой странице JPEG или PNG. На PDF оно не распространяется.

Choose PNG or TIFF for transparency and 16 bits per channel. Compatible ICC profiles are retained. Color adjustments and conversions from tagged CMYK use sRGB. Untagged CMYK cannot guarantee a print match. JPEG uses 8 bits per channel and fills transparent areas with a background, white by default. ICO fits within 256 × 256. TGA is uncompressed. EXIF including location is omitted by default.

With a size limit, PictureDock adjusts JPEG quality without resizing. If the file cannot fit, it is not saved. For contact sheets, the limit applies to individual JPEG or PNG pages. It does not apply to PDF.
