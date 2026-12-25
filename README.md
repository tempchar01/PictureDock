<h1><img src="docs/picturedock.png" width="48" height="48" align="absmiddle" alt=""> PictureDock</h1>

**[Скачать 1.1.0](https://github.com/tempchar01/PictureDock/releases/tag/v1.1.0)** · [English](README.en.md) · [Галерея](docs/gallery.md) · [Что нового в 1.1.0](docs/release-1.1.0.md)

Бесплатное приложение для Windows, в котором можно просмотреть съёмку, сравнить похожие кадры и подготовить выбранные фотографии к отправке или печати.

![Осеннее озеро в PictureDock. Справа открыты сведения о снимке и гистограмма](docs/screenshots/viewer.webp)

### От отбора до экспорта

Откройте фотографию и листайте соседние файлы в нижней ленте. Лупа поможет проверить резкость, пипетка покажет цвет пикселя. Чтобы выбрать лучший дубль, откройте два кадра рядом и увеличивайте их синхронно.

| [Сравнение кадров](docs/screenshots/compare.webp) | [Быстрая правка](docs/screenshots/quick-edit.webp) |
| --- | --- |
| ![Два водопада при общем увеличении](docs/screenshots/compare.webp) | ![Яркость, контраст, насыщенность и гистограмма](docs/screenshots/quick-edit.webp) |

Обрежьте снимок, поправьте цвет и сохраните копию. Для целой папки можно задать один размер, формат и шаблон имени. А если нужно показать всю серию на одной странице, соберите контактный лист с подписями и сохраните его в PDF.

### Установка

[Setup.exe](https://github.com/tempchar01/PictureDock/releases/download/v1.1.0/PictureDock-1.1.0-Windows-x64-Setup.exe) · [Portable.zip](https://github.com/tempchar01/PictureDock/releases/download/v1.1.0/PictureDock-1.1.0-Windows-x64-Portable.zip) · [SHA-256](https://github.com/tempchar01/PictureDock/releases/download/v1.1.0/SHA256SUMS.txt)

Для обеих версий нужны **Windows 10 или 11 x64**, [WebView2 Evergreen](https://developer.microsoft.com/microsoft-edge/webview2/) и [Visual C++ v14 x64](https://aka.ms/vc14/vc_redist.x64.exe) версии 14.51.36231 или новее. Недостающие компоненты установите с сайта Microsoft.

- **Setup** устанавливает PictureDock для текущего пользователя. Программу для открытия изображений можно выбрать в параметрах Windows.
- **Portable** распакуйте целиком в папку с правом записи и запустите `PictureDock.exe`. Оставьте `Backend` рядом.

### Форматы

JPEG, PNG, WebP, TIFF, анимированные GIF и WebP, RAW восьми типов и другие [поддерживаемые форматы](docs/compatibility.md). AVIF, HEIC и HEIF открываются только при наличии соответствующего декодера Windows. Сохранить результат можно, например, в PNG или JPEG. PSD и PSB открываются без слоёв. Очень большие снимки можно просматривать по частям, но для правки может не хватить памяти.

[Лицензия](LICENSE.txt) · [Сторонние компоненты](THIRD_PARTY_NOTICES.md) · [Конфиденциальность](docs/privacy.md)

Created by Maksim Pershikov · [Сообщить об ошибке](https://github.com/tempchar01/PictureDock/issues/new/choose) · [Написать автору](mailto:tempchar1@outlook.com) · [Поддержать проект](https://app.lava.top/tempchar)
