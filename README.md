<h1 align="center"><img src="docs/picturedock.png" width="48" height="48" align="absmiddle" alt=""> PictureDock</h1>
<p align="center"><strong>От первого просмотра RAW до контактного листа для клиента</strong><br>
Windows 10 и 11 x64 · Около 12 МБ · Бесплатно, в том числе для профессиональной работы</p>
<p align="center"><strong><a href="https://github.com/tempchar01/PictureDock/releases/download/v1.1.0/PictureDock-1.1.0-Windows-x64-Setup.exe">Скачать Setup.exe</a>　·　<a href="https://github.com/tempchar01/PictureDock/releases/download/v1.1.0/PictureDock-1.1.0-Windows-x64-Portable.zip">Скачать Portable.zip</a></strong><br>
<a href="https://github.com/tempchar01/PictureDock/releases/tag/v1.1.0">Версия 1.1.0</a> · <a href="https://github.com/tempchar01/PictureDock/releases/download/v1.1.0/SHA256SUMS.txt">SHA-256</a> · <a href="docs/gallery.md">Галерея</a> · <a href="README.en.md">English</a></p>

![Озеро Бордалья в тёмной теме. Справа открыты сведения о снимке и гистограмма RGB](docs/screenshots/ru/viewer-dark.webp)
*Просмотр. Листайте серию в нижней ленте, проверяйте резкость лупой и берите цвет пикселя пипеткой. Стеклянные панели можно сделать непрозрачными.*

PictureDock обрабатывает фотографии на компьютере. Аккаунт не нужен. У приложения нет собственной телеметрии. Среда WebView2 может отправлять диагностику Microsoft. [Подробнее о данных](docs/privacy.md)

### Пять рабочих пространств для одной съёмки

После просмотра откройте два похожих кадра рядом. Увеличьте один и сдвиньте его к нужной детали. Второй повторит движение. Выбранный кадр можно обрезать и поправить перед экспортом.

| Сравнение | Быстрая правка |
| --- | --- |
| ![Два водопада при синхронном увеличении](docs/screenshots/ru/compare.webp) | ![Панель цветокоррекции и гистограмма RGB](docs/screenshots/ru/quick-edit.webp) |
| Смотрите один и тот же участок в обоих кадрах. | Меняйте яркость, контраст и насыщенность. Сверяйте результат с оригиналом и гистограммой. |

| Пакетная обработка | Контактный лист |
| --- | --- |
| ![Пять файлов с шаблоном имён и лимитом 3 МБ](docs/screenshots/ru/batch.webp) | ![Четыре фотографии с именами файлов на странице А4](docs/screenshots/ru/contact-sheet.webp) |
| Меняйте размер, конвертируйте и переименовывайте всю серию по шаблону. | Отправьте клиенту PDF с подписями, чтобы он мог назвать выбранные кадры. |

### RAW и крупные снимки

**RAW.** Сначала появляется встроенное превью, если оно есть. Затем PictureDock проявляет данные сенсора в RGB16 — 16 бит на канал. Проявка доступна для поддерживаемых моделей камер в восьми форматах RAW. [Пример Sony ARW](docs/gallery.md#raw)

**TIFF и BigTIFF.** При увеличении программа подгружает нужные участки. В версии 1.1.0 проверили [просмотр тестового BigTIFF на 1 600 Мп](docs/gallery.md#bigtiff) при масштабе 100%. Для правки такого файла памяти может не хватить.

### Экспорт с лимитом в МБ

Если для отправки нужен JPEG до 2 МБ, укажите лимит. PictureDock подберёт качество без изменения разрешения. Если уложиться нельзя, файл не создаётся. В пакетном режиме лимит действует на каждый файл. [Окно экспорта](docs/gallery.md#export)

Программа подбирает глубину цвета под формат и сохраняет совместимый ICC-профиль. Для прозрачности и 16 бит выбирайте PNG или TIFF. В JPEG прозрачные области получат фон. По умолчанию EXIF, включая координаты GPS, удаляется.

### Установка и ограничения

Для обеих версий нужны [WebView2 Evergreen](https://developer.microsoft.com/microsoft-edge/webview2/) и [Visual C++ v14 x64](https://aka.ms/vc14/vc_redist.x64.exe) 14.51.36231 или новее. **Setup** устанавливает приложение для текущего пользователя. **Portable** распакуйте целиком в доступную для записи папку и запустите `PictureDock.exe`. Оставьте `Backend` рядом.

AVIF, HEIC и HEIF открываются при наличии декодера Windows. PSD и PSB показываются без слоёв. У TIFF читается первая страница. [Форматы и ограничения](docs/compatibility.md) · [Что нового](docs/release-1.1.0.md) · [Доступность](ACCESSIBILITY.md)

[Лицензия](LICENSE.txt) · [Сторонние компоненты](THIRD_PARTY_NOTICES.md) · [Об ошибках и предложениях](CONTRIBUTING.md) · [Создать обращение](https://github.com/tempchar01/PictureDock/issues/new/choose)

Created by Maksim Pershikov · [Написать автору](mailto:tempchar1@outlook.com) · [Поддержать проект](https://app.lava.top/tempchar)
