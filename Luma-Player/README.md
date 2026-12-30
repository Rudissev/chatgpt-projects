<p align="center">
  <img src="./docs/assets/luma.svg" width="108" alt="Значок Luma Player">
</p>

<h1 align="center">Luma Player</h1>

<p align="center"><strong>Фильмы, сериалы и прямой эфир на Mac</strong><br>
Продолжайте фильм с места остановки или возвращайтесь к последнему каналу IPTV.</p>

<p align="center">
  <img src="./docs/assets/platform.svg" width="470" alt="Версия 1.6 · macOS 11+ · Intel и Apple Silicon · IPTV · EPG">
</p>

<p align="center">
  <a href="https://github.com/Rudissev/rudissev-studio/releases/download/v1.6/Luma-Player-1.6-macOS.zip"><img src="./docs/assets/download.svg" width="244" alt="Скачать Luma Player 1.6 для Mac"></a><br>
  <a href="https://github.com/Rudissev/rudissev-studio/releases/download/v1.6/Luma-Player-1.6-macOS.zip">Luma Player 1.6</a> · ZIP · 34,68 МиБ · Русский интерфейс
</p>

<p align="center">
  <a href="#скриншоты">Скриншоты</a> &nbsp; · &nbsp; <a href="#установка">Установка</a> &nbsp; · &nbsp; <a href="#управление">Управление</a> &nbsp; · &nbsp; <a href="#история-версий">Все версии</a>
</p>

## Скриншоты

Нажмите на снимок, чтобы рассмотреть детали.

<table>
<tr>
<td width="50%" align="center"><a href="./screenshots/media-info-clock.png"><img src="./screenshots/media-info-clock.png" alt="Информация о медиа и часы" width="100%"></a><br><strong>Информация о медиа и часы</strong></td>
<td width="50%" align="center"><a href="./screenshots/local-playlist.png"><img src="./screenshots/local-playlist.png" alt="Локальный плейлист" width="100%"></a><br><strong>Локальный плейлист</strong></td>
</tr>
<tr>
<td width="50%" align="center"><a href="./screenshots/epg-my-channels.png"><img src="./screenshots/epg-my-channels.png" alt="EPG · Мои каналы" width="100%"></a><br><strong>EPG · Мои каналы</strong></td>
<td width="50%" align="center"><a href="./screenshots/epg-all.png"><img src="./screenshots/epg-all.png" alt="EPG · Весь каталог" width="100%"></a><br><strong>EPG · Весь каталог</strong></td>
</tr>
<tr>
<td width="50%" align="center"><a href="./screenshots/iptv-gold.png"><img src="./screenshots/iptv-gold.png" alt="IPTV · Золотистая тема" width="100%"></a><br><strong>IPTV · Золотистая тема</strong></td>
<td width="50%" align="center"><a href="./screenshots/iptv-purple.png"><img src="./screenshots/iptv-purple.png" alt="IPTV · Сиреневая тема" width="100%"></a><br><strong>IPTV · Сиреневая тема</strong></td>
</tr>
</table>

## Что нового в 1.6

- **Поиск по EPG.** Находите передачи и фильмы в телепрограмме.
- **Интеграция с браузером.** Открывайте видео из совместимых веб-приложений через протокол `lumaplayer://`.
- **Плейлисты.** Дополнительные возможности размещения панели и отдельное окно.
- **Управление окнами.** Расширенные настройки просмотра.
- **Сетевое видео.** Улучшения обработки медиапотоков.

## Установка

1. Скачайте архив для Mac и распакуйте его в Finder.
2. Перенесите **Luma Player.app** в «Программы». VLC уже входит в комплект в виде библиотеки VLCKit.
3. Откройте приложение. Для доступа к домашнему серверу разрешите плееру работу в локальной сети.

> Сборка 18 имеет локальную подпись ad hoc. Нотаризация Apple отсутствует, поэтому macOS может заблокировать первый запуск.

<details>
<summary><strong>Проверка целостности архива</strong></summary>

SHA-256 архива `Luma-Player-1.6-macOS.zip`

`4b0354229f57135285a20e22269626277a1d171ebcea7158e7bbacde186e8d62`

</details>

## Возможности

**Фильмы и сериалы.** Перетащите папку с сезонами из Finder. Luma сохранит структуру папок и запомнит позицию и скорость для каждого видео. Для просмотра с домашнего сервера откройте DLNA через `⌘K`.

**Прямой эфир.** Загрузите список каналов и подключите программу передач. Рядом с названием канала появится текущая передача, а в отдельном окне можно посмотреть расписание на выбранную дату.

**Информация о медиа и часы.** Нажмите `⌘I`, чтобы увидеть сведения о видео, включая разрешение и кодек. Клавиши `⌘T` управляют часами независимо от панели сведений. Для часов можно выбрать угол экрана.

**Десять тем** в меню «Оформление» — Lite, Classic Light, Dark, Cinema, Liquid Glass, Шалфей, Лавандовый вечер, Персиковый чай, Северное сияние и Акварель.

<details>
<summary><strong>Как настроить IPTV и телепрограмму EPG</strong></summary>

В боковой панели две вкладки. В **«Плейлисте»** остаются ваши файлы и папки, а в **IPTV** собраны каналы, категории, поиск и избранное. Рядом с каналом видно, какая передача идёт сейчас и во сколько она началась.

### Как настроить телевидение

1. **Добавьте каналы.** Откройте M3U или M3U8 через `⇧⌘I` либо вставьте ссылку провайдера через `⇧⌘U`. Для одного потока выберите «Прямой эфир».
2. **Подключите программу передач.** Нажмите `⌘G` и выберите источник XMLTV на диске или в интернете. Подойдут файлы `.xml`, `.xmltv`, `.xml.gz` и `.xmltv.gz`.
3. **Выберите канал и дату.** В разделе «Мои каналы» видны каналы плейлиста, в «Все EPG» — весь каталог источника. Если автоматический подбор ошибся, выберите соответствие вручную.
4. **Вернитесь к просмотру.** При следующем запуске плеер откроет сохранённые на Mac копии и запросит обновления. Список каналов можно обновить вручную через `⌘R`.

Плейлисты и программу передач предоставляет ваш провайдер. Их можно удалить из плеера по отдельности. Исходные файлы останутся на диске.

</details>

<details>
<summary><strong>Плейлисты, воспроизведение и домашняя сеть</strong></summary>

- **Папки и очередь.** Перетащите папку из Finder. Сезоны можно свернуть и включить автоматический переход к следующей серии. Ширину панели можно менять.
- **Семь вариантов сортировки.** По имени в обоих направлениях, по формату, размеру, дате изменения или порядку добавления в обоих направлениях. Удаление строк из списка сохраняет файлы на диске.
- **Память просмотра.** Позиция и скорость сохраняются отдельно для каждого локального видео. Меню «Файл» позволяет продолжить последний сеанс или выбрать одно из десяти недавних видео.
- **Воспроизведение.** Доступны 16 скоростей от 0,25× до 4×, выбор звуковой дорожки и субтитров, перемотка и полноэкранный режим.
- **Сеть.** Через `⌘U` откройте прямую ссылку HTTP, HTTPS или HLS. Для просмотра каталога домашнего сервера нажмите `⌘K`. Mac и сервер DLNA должны находиться в одной сети.

</details>

<details>
<summary><strong>Все 36 расширений файлов и плейлистов</strong></summary>

Плеер распознаёт 36 расширений файлов и плейлистов.

| Группа | Расширения |
| --- | --- |
| Видеофайлы | MP4, MKV, AVI, MOV, WebM, WMV, M4V |
| MPEG | MPEG, MPG, M2V, MPG2, MPG4, MPEG2, MPEG4 |
| Транспортные потоки | TS, MTS, M2TS |
| DVD и профессиональные записи | VOB, MXF, DV |
| HEVC / H.265 | HEVC, H265, 265 |
| Плейлисты и потоки | M3U, M3U8, HLS |
| Другие | 3GP, FLV, F4V, OGV, ASF, RM, RMVB, DIVX, XVID, M4P |

Расширение определяет, какие файлы появятся в списке. Воспроизведение зависит от кодеков внутри файла и возможностей VLCKit. Для M4P подходят файлы без DRM.

</details>

## Управление

Нажмите **Пробел** для паузы, **F** для полного экрана или **⌘G** для телепрограммы.

<details>
<summary><strong>Все сочетания клавиш</strong></summary>

| Клавиши | Действие |
| --- | --- |
| ⌘O / ⇧⌘O | Открыть файлы и папки / добавить к списку |
| ⌘L | Скрыть или вернуть боковую панель |
| ⌘U / ⌘K | Открыть поток / найти DLNA-сервер |
| ⇧⌘T | Показать каналы IPTV |
| ⇧⌘I / ⇧⌘U | Открыть IPTV из файла / по ссылке |
| ⌘R / ⌘G | Обновить каналы / открыть EPG |
| ⌘I / ⌘T | Сведения о видео / часы |
| Правая кнопка мыши или Control + щелчок по видео | Открыть меню настроек |
| Пробел | Пауза или продолжение |
| − / + / 1 | Замедлить / ускорить / вернуть 1× |
| ← / → | Перемотать на 10 секунд |
| ⌘← / ⌘→ | Предыдущее / следующее видео |
| ⌘0 | Перейти к началу |
| ↑ / ↓ | Изменить громкость с шагом 5 |
| M / F | Выключить звук / переключить полноэкранный режим |

Когда выделен плейлист, стрелки перемещают выделение и раскрывают папки. Enter открывает выбранную запись, Delete убирает её из очереди.

</details>

## История версий

| Версия | Основные изменения | Скачать для Mac |
| :--- | :--- | :---: |
| [1.6](https://github.com/Rudissev/rudissev-studio/releases/tag/v1.6) | Поиск EPG, интеграция с браузером и управление окнами | [ZIP](https://github.com/Rudissev/rudissev-studio/releases/download/v1.6/Luma-Player-1.6-macOS.zip) |
| [1.5.1](https://github.com/Rudissev/rudissev-studio/releases/tag/v1.5.1) | Возврат к последнему каналу и быстрое меню | [ZIP](https://github.com/Rudissev/rudissev-studio/releases/download/v1.5.1/Luma-Player-1.5.1-macOS.zip) |
| [1.5](https://github.com/Rudissev/rudissev-studio/releases/tag/v1.5) | IPTV и телепрограмма | [ZIP](https://github.com/Rudissev/rudissev-studio/releases/download/v1.5/Luma-Player-1.5-macOS.zip) |
| [1.4](https://github.com/Rudissev/rudissev-studio/releases/tag/v1.4) | Сетевое видео и вложенные папки | [ZIP](https://github.com/Rudissev/rudissev-studio/releases/download/v1.4/Luma-Player-1.4-macOS.zip) |
| [1.3](https://github.com/Rudissev/rudissev-studio/releases/tag/v1.3) | Папки и перетаскивание | [ZIP](https://github.com/Rudissev/rudissev-studio/releases/download/v1.3/Luma-Player-1.3-macOS.zip) |
| [1.2](https://github.com/Rudissev/rudissev-studio/releases/tag/v1.2) | Скорость с клавиатуры | [ZIP](https://github.com/Rudissev/rudissev-studio/releases/download/v1.2/Luma-Player-1.2-macOS.zip) |
| [1.1](https://github.com/Rudissev/rudissev-studio/releases/tag/v1.1) | Боковой плейлист | [ZIP](https://github.com/Rudissev/rudissev-studio/releases/download/v1.1/Luma-Player-1.1-macOS.zip) |
| [1.0](https://github.com/Rudissev/rudissev-studio/releases/tag/v1.0) | Первый выпуск | [ZIP](https://github.com/Rudissev/rudissev-studio/releases/download/v1.0/Luma-Player-1.0-macOS.zip) |

<details>
<summary><strong>Подробная история изменений с 1.0 до 1.6</strong></summary>

### 1.6 · Новый уровень удобства

Поиск по телепрограмме, открытие видео из совместимых веб-приложений, дополнительные настройки плейлистов и окон, улучшения сетевого воспроизведения.

### 1.5.1 · Возврат к последнему каналу и быстрое меню

Исправлено восстановление сеанса IPTV. Настройки воспроизведения теперь доступны по правому щелчку на видео. Отключён сетевой поиск метаданных VLC.

### 1.5 · IPTV и телепрограмма

Открывайте M3U и M3U8 из файла или по ссылке, ищите каналы по имени и номеру, отмечайте избранное. Подключите XMLTV, чтобы видеть текущую передачу и расписание по дням. Плеер сохраняет оба источника и обновляет их при запуске. Часы и сведения о видео включаются независимо. В меню оформления теперь десять тем.

### 1.4 · Сетевое видео и вложенные папки

Появились прямые ссылки, HLS и поиск медиасерверов DLNA. В плейлисте можно сворачивать папки сезонов, менять ширину панели и очищать очередь. Добавлены пять тем, расширена поддержка форматов до 35 расширений.

### 1.3 · Папки и перетаскивание

В окне выбора теперь доступны целые каталоги. Чтобы добавить несколько серий за один раз, перетащите файлы или папку из Finder в окно Luma Player.

### 1.2 · Скорость с клавиатуры

Клавиши `−` и `+` позволяют замедлить сложный фрагмент или ускорить знакомую часть лекции, не открывая меню.

### 1.1 · Боковой плейлист

Появилась очередь видео справа от окна просмотра. Можно добавлять файлы, сортировать список, выбирать следующую запись и убирать лишние строки.

### 1.0 · Первый выпуск

Откройте локальное видео на Mac, выберите скорость и поставьте фильм на паузу. Плеер запоминает позицию и скорость, чтобы продолжить просмотр после перезапуска.

</details>

<details>
<summary><strong>English</strong></summary>

Luma Player for macOS combines folder playlists, per-file playback memory, IPTV, XMLTV guides, HLS streaming and DLNA browsing. The universal app runs on Intel and Apple Silicon Macs with macOS 11 or later. Bring your own channel list and guide.

</details>

<details>
<summary><strong>Компоненты и лицензии</strong></summary>

В комплект входит VLCKit 3.7.3 от VideoLAN (libVLC 3.0.23). Уведомления и лицензии находятся в `Contents/Resources/Notices.txt` и `LGPL-2.1.txt`, исходные файлы плеера — в `Contents/Resources/Source`.

</details>

---

<p align="center"><strong>Rudissev Studio</strong><br>© 2026</p>
