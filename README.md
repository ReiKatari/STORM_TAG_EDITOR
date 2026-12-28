<p align="center">
  <img src="logo.png" alt="STORM TAG EDITOR" width="128" height="128"/>
</p>

<h1 align="center">STORM TAG EDITOR</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows_10_%2F_11_x64-3b82f6?style=for-the-badge" alt="Platform Windows 10 / 11 x64"/>
  <img src="https://img.shields.io/badge/Language-Python-06b6d4?style=for-the-badge&logo=python&logoColor=white" alt="Language Python"/>
  <img src="https://img.shields.io/badge/Audio-MP3_%2F_FLAC_%2F_M4A_%2F_OGG_%2F_OPUS-8b5cf6?style=for-the-badge" alt="Audio MP3 / FLAC / M4A / OGG / OPUS"/>
  <img src="https://img.shields.io/badge/Tags-ID3_%2F_Vorbis_%2F_APEv2_%2F_MP4-10b981?style=for-the-badge" alt="Tags ID3 / Vorbis / APEv2 / MP4"/>
  <img src="https://img.shields.io/badge/Artwork-High--Res_Covers_%26_ReplayGain-f59e0b?style=for-the-badge" alt="Artwork High-Res Covers & ReplayGain"/>
  <img src="https://img.shields.io/badge/Workflow-Batch_Renamer_%26_Tag_Parser-ec4899?style=for-the-badge" alt="Workflow Batch Renamer & Tag Parser"/>
</p>

## Описание

**STORM TAG EDITOR** - пакетный редактор метаданных (ID3, Vorbis Comments, APEv2, MP4 Tags) для музыкальных аудиофайлов распространенных форматов, включая MP3, FLAC, M4A, OGG, WAV, APE и OPUS. Приложение предназначено для массовой правки тегов (артист, альбом, название трека, номер, год, жанр, композитор и тексты песен LRC), встраивания, извлечения и масштабирования обложек альбомов в высоком разрешении, нормализации громкости по стандарту ReplayGain, парсинга метаданных из структуры папок и имен файлов, а также автоматического переименования треков на диске по пользовательским шаблонам. Репозиторий содержит исходные Python-модули, пакетные скрипты запуска, графические ресурсы и готовый исполняемый файл для Windows.


<details>
<summary><strong>Скриншоты интерфейса</strong></summary>

<p align="center">
  <img src="assets/screenshots/about.png" alt="Интерфейс STORM TAG EDITOR - about" width="900"/>
</p>
<p align="center">
  <img src="assets/screenshots/converter.png" alt="Интерфейс STORM TAG EDITOR - converter" width="900"/>
</p>
<p align="center">
  <img src="assets/screenshots/settings.png" alt="Интерфейс STORM TAG EDITOR - settings" width="900"/>
</p>
<p align="center">
  <img src="assets/screenshots/tracks.png" alt="Интерфейс STORM TAG EDITOR - tracks" width="900"/>
</p>
<p align="center">
  <img src="assets/screenshots/visualizer.png" alt="Интерфейс STORM TAG EDITOR - visualizer" width="900"/>
</p>

</details>

## Происхождение и форки

Оригинальная разработка для пакетной обработки музыкальных библиотек, сочетающая исходные модули на Python и пакетные сценарии запуска (`.bat`) в репозитории с архитектурой, описанной на базе библиотек TagLib-Sharp и мультимедийного движка FFmpeg.

## Описание технологического стека

- **Языки и сценарии репозитория**: Python (основные исходные модули `.py` в каталогах `Sources` и `STORM TAG EDITOR`), пакетные сценарии Windows (`.bat`), а также задокументированные компоненты C# (.NET) / C++.
- **Интерфейс**: настольное окно с пакетной таблицей файлов для быстрого редактирования тегов (в спецификации интерфейса - WPF, XAML).
- **Движки и библиотеки метаданных**: TagLib-Sharp, FFmpeg API и ImageSharp для разбора аудиотегов, анализа параметров и обработки изображений обложек.
- **Ресурсы проекта**: иконка приложения (`app.ico`), логотип (`logo.png`) и вспомогательные файлы каталогов `Files` и `STORM TAG EDITOR`.

## Ключевые возможности

- **Пакетное редактирование любых тегов**: массовое заполнение и правка полей артиста, альбома, названия трека, номера дорожки, года, жанра, композитора и встроенных текстов песен (LRC).
- **Работа с обложками альбомов**: встраивание изображений в высоком разрешении, извлечение, пропорциональное масштабирование и удаление встроенных обложек из аудиофайлов.
- **Нормализация громкости ReplayGain**: анализ и запись метаданных уровня громкости ReplayGain для выравнивания звучания между разными альбомами и треками.
- **Автоматическое переименование по шаблону**: пакетное переименование аудиофайлов на диске по настраиваемым маскам вида `{TrackNumber}. {Artist} - {Title}`.
- **Парсер информации из имен файлов**: автоматическое извлечение и заполнение тегов на основе структуры каталогов и названий музыкальных файлов.
- **Широкая поддержка аудиоформатов и стандартов тегов**: одновременная работа с контейнерами MP3, FLAC, M4A, OGG, WAV, APE, OPUS и стандартами ID3, Vorbis Comments, APEv2 и MP4 Tags.

## Поддерживаемые платформы и форматы

- **Операционные системы**: Windows 10, Windows 11 (x64).
- **Поддерживаемые аудиоконтейнеры**: MP3, FLAC, M4A, OGG, WAV, APE, OPUS.
- **Поддерживаемые стандарты метаданных**: ID3, Vorbis Comments, APEv2, MP4 Tags, LRC, ReplayGain.

## Установка и запуск

- **Готовый релиз для Windows**: скачайте исполняемый файл `STORM_TAG_EDITOR.exe` (либо пакет `Setup.exe` / `Portable.zip` при их наличии) со страницы **Releases** и запустите приложение.
- **Запуск из исходного кода**: клонируйте репозиторий, перейдите в каталог проекта, используйте скрипты из папки `Sources` / `STORM TAG EDITOR` (Python-модули `.py` и пакетные файлы `.bat`) для локального запуска.
- **Быстрый старт работы**: перетащите аудиофайлы или папки с музыкой в окно программы, выберите нужные треки в таблице и примените пакетное редактирование тегов, обложек или переименование по шаблону.

## Благодарности

- **Библиотеки метаданных**: Brian Nickel, Gabriel Burt и команда TagLib-Sharp (Novell / GNOME) - за библиотеку чтения и записи аудиотегов; Scott Wheeler и авторы оригинального C++ TagLib (KDE) - за спецификации разбора метаданных.
- **Мультимедийный стек и графика**: Fabrice Bellard, Michael Niedermayer и команда FFmpeg - за эталонный мультимедийный фреймворк; разработчики ImageSharp - за обработку и масштабирование изображений обложек.
- **Поддерживаемые стандарты и форматы**: спецификации ID3, Vorbis Comments, APEv2, MP4 Tags, ReplayGain и синхронизированных текстов LRC для контейнеров MP3, FLAC, M4A, OGG, WAV, APE и OPUS.
- **Инфраструктура и дистрибуция**: экосистема Python и .NET, а также пакетные сценарии запуска Windows (.bat) для локальной работы и сборки исполняемых модулей.

## Локализация и описание на 16 языках

<details>
<summary><strong>Deutsch</strong></summary>

<div>

**Leistungsstarker Batch-Metadaten-Editor für Audiodateien mit High-Res-Albumcovern, ReplayGain-Normalisierung und musterbasierter Umbenennung.**

- Stapelverarbeitung von Metadaten (ID3, Vorbis Comments, APEv2, MP4) für MP3, FLAC, M4A, OGG, WAV, APE und OPUS.
- Einbetten, Extrahieren, Skalieren und Entfernen hochaufloesender Albumcover direkt in Audiodateien.
- Lautstaerkenormalisierung über ReplayGain sowie Verwaltung von Songtexten im LRC-Format.
- Automatisches Umbenennen nach konfigurierbaren Mustern und Tag-Parsing aus Ordnerstrukturen und Dateinamen.

Laden Sie die Windows-Ausfuehrungsdatei über die Seite Releases herunter oder starten Sie die Python-Quelldateien und ziehen Sie Musikdateien per Drag-and-Drop ins Fenster.

</div>

</details>

<details>
<summary><strong>English</strong></summary>

<div>

**Batch audio metadata editor for MP3, FLAC, M4A, OGG, WAV, APE, and OPUS with high-resolution artwork, ReplayGain, and pattern renaming.**

- Batch tag editing across ID3, Vorbis Comments, APEv2, and MP4 for MP3, FLAC, M4A, OGG, WAV, APE, and OPUS files.
- High-resolution album artwork embedding, extraction, resizing, and removal directly inside audio containers.
- ReplayGain loudness normalization and embedded LRC lyrics management across entire music libraries.
- Pattern-based disk file renaming and automated tag parsing from directory structures and track filenames.

Download the standalone Windows executable from the Releases page or run from Python sources, then drag audio files or music folders into the window.

</div>

</details>

<details>
<summary><strong>Español</strong></summary>

<div>

**Editor por lotes de metadatos de audio para MP3, FLAC, M4A, OGG y OPUS con caratulas en alta resolucion, ReplayGain y renombrado por plantillas.**

- Edicion por lotes de etiquetas ID3, Vorbis Comments, APEv2 y MP4 para archivos MP3, FLAC, M4A, OGG, WAV, APE y OPUS.
- Incrustacion, extraccion, redimensionado y eliminacion de caratulas de albumes en alta resolucion.
- Normalizacion de volumen mediante ReplayGain y gestion de letras de canciones en formato LRC.
- Renombrado automatico de archivos mediante plantillas configurables y extraccion de metadatos desde nombres y carpetas.

Descarga el ejecutable de Windows desde la pagina Releases o ejecuta los scripts fuente en Python y arrastra tus archivos de audio a la ventana.

</div>

</details>

<details>
<summary><strong>Français</strong></summary>

<div>

**Editeur par lots de metadonnees audio pour MP3, FLAC, M4A, OGG et OPUS avec pochettes haute resolution, ReplayGain et renommage par modeles.**

- Edition par lots des metadonnees ID3, Vorbis Comments, APEv2 et MP4 pour les formats MP3, FLAC, M4A, OGG, WAV, APE et OPUS.
- Integration, extraction, redimensionnement et suppression des pochettes d'album en haute resolution.
- Normalisation du volume sonore via ReplayGain et gestion des paroles synchronisees LRC.
- Renommage automatique des fichiers selon des modeles personnalises et analyse des tags depuis l'arborescence.

Telechargez l'executable Windows depuis la page Releases ou lancez les scripts source Python, puis glissez vos fichiers audio dans la fenetre.

</div>

</details>

<details>
<summary><strong>Italiano</strong></summary>

<div>

**Editor batch di metadati audio per MP3, FLAC, M4A, OGG e OPUS con copertine ad alta risoluzione, ReplayGain e rinomina tramite modelli.**

- Modifica in batch dei metadati ID3, Vorbis Comments, APEv2 e MP4 per file MP3, FLAC, M4A, OGG, WAV, APE e OPUS.
- Incorporamento, estrazione, ridimensionamento e rimozione delle copertine degli album ad alta risoluzione.
- Normalizzazione del volume con ReplayGain e gestione dei testi delle canzoni in formato LRC.
- Rinomina automatica dei file su disco tramite modelli personalizzati e parsing dei tag dai nomi di file e cartelle.

Scarica l'eseguibile per Windows dalla pagina Releases oppure avvia i sorgenti Python e trascina i file audio nella finestra.

</div>

</details>

<details>
<summary><strong>Português (Brasil)</strong></summary>

<div>

**Editor em lote de metadados de audio para MP3, FLAC, M4A, OGG e OPUS com capas em alta resolucao, ReplayGain e renomeacao por modelos.**

- Edicao em lote de tags ID3, Vorbis Comments, APEv2 e MP4 para arquivos MP3, FLAC, M4A, OGG, WAV, APE e OPUS.
- Incorporacao, extracao, redimensionamento e remocao de capas de album em alta resolucao.
- Normalizacao de volume ReplayGain e gerenciamento de letras de musicas no formato LRC.
- Renomeacao automatica de arquivos por padroes configuraveis e extracao de tags a partir de pastas e nomes de arquivos.

Baixe o executavel do Windows na pagina Releases ou execute pelos scripts Python e arraste seus arquivos de audio para a janela.

</div>

</details>

<details>
<summary><strong>Tiếng Việt</strong></summary>

<div>

**Trinh chinh sua metadata am thanh hang loat cho MP3, FLAC, M4A, OGG va OPUS voi anh bia do phan giai cao, ReplayGain va doi ten theo mau.**

- Chinh sua hang loat the ID3, Vorbis Comments, APEv2 va MP4 cho cac dinh dang MP3, FLAC, M4A, OGG, WAV, APE va OPUS.
- Nhung, trich xuat, thay doi kich thuoc va xoa anh bia album do phan giai cao truc tiep trong tep am thanh.
- Chuan hoa am luong ReplayGain va quan ly loi bai hat LRC tich hop.
- Tu dong doi ten tep theo mau tuy chinh va phan tich the tu cau truc thu muc cung ten tep nhac.

Tai tep thuc thi Windows tu trang Releases hoac chay tu ma nguon Python, sau do keo tep am thanh hoac thu muc nhac vao cua so chuong trinh.

</div>

</details>

<details>
<summary><strong>Беларуская</strong></summary>

<div>

**Пакетны рэдактар аўдыяметаданых з падтрымкай вокладак высокага разрознення, ReplayGain і аўтаматычнага перайменавання па шаблонах.**

- Пакетнае рэдагаванне тэгаў (ID3, Vorbis Comments, APEv2, MP4) для фарматаў MP3, FLAC, M4A, OGG, WAV, APE і OPUS.
- Убудаванне, выманне, маштабаванне і выдаленне вокладак альбомаў высокага разрознення.
- Нармалізацыя гучнасці па стандарце ReplayGain і праца з тэкстамі песень LRC.
- Аўтаматычнае перайменаванне файлаў па шаблонах і парсінг метаданых са структуры каталогаў.

Спампуйце гатовы выканальны файл для Windows са старонкі Releases або запусціце праект з зыходнага кода на Python і перацягніце аўдыяфайлы ў акно праграмы.

</div>

</details>

<details>
<summary><strong>Русский</strong></summary>

<div>

**Пакетный редактор аудиометаданных для MP3, FLAC, M4A, OGG и OPUS с поддержкой обложек, ReplayGain и переименования по шаблонам.**

- Пакетное редактирование тегов ID3, Vorbis Comments, APEv2 и MP4 для форматов MP3, FLAC, M4A, OGG, WAV, APE и OPUS.
- Встраивание, извлечение, масштабирование и удаление обложек альбомов в высоком разрешении.
- Нормализация громкости по стандарту ReplayGain и поддержка текстов песен LRC.
- Автоматическое переименование файлов по настраиваемым шаблонам и парсер тегов из структуры папок и имен треков.

Скачайте готовый исполняемый файл для Windows со страницы Releases или запустите проект из исходного кода Python, затем перетащите аудиофайлы в окно программы.

</div>

</details>

<details>
<summary><strong>Українська</strong></summary>

<div>

**Пакетний редактор аудіометаданих для MP3, FLAC, M4A, OGG і OPUS із підтримкою обкладинок, ReplayGain та перейменування за шаблонами.**

- Пакетне редагування тегів ID3, Vorbis Comments, APEv2 та MP4 для форматів MP3, FLAC, M4A, OGG, WAV, APE і OPUS.
- Вбудовування, вилучення, масштабування та видалення обкладинок альбомів високої роздільної здатності.
- Нормалізація гучності за стандартом ReplayGain та керування текстами пісень LRC.
- Автоматичне перейменування файлів за шаблонами й парсер метаданих зі структури папок та назв треків.

Завантажте готовий виконуваний файл для Windows зі сторінки Releases або запустіть проєкт із вихідного коду Python та перетягніть аудіофайли у вікно програми.

</div>

</details>

<details>
<summary><strong>اردو</strong></summary>

<div dir="rtl">

**ہائی ریزولوشن کورز، ReplayGain اور پیٹرن ری نیمنگ کے ساتھ MP3، FLAC، M4A، OGG اور OPUS کے لیے بیچ آڈیو میٹاڈیٹا ایڈیٹر۔**

- MP3، FLAC، M4A، OGG، WAV، APE اور OPUS فائلوں کے لیے ID3، Vorbis Comments، APEv2 اور MP4 ٹیگز کی بیچ ایڈیٹنگ۔
- اعلی ریزولوشن البم کور آرٹ ایمبیڈ کرنا، نکالنا، ری سائز کرنا اور ہٹانا۔
- ReplayGain والیوم نارملائزیشن اور LRC گیتوں کے بول (لرکس) کی مکمل معاونت۔
- کسٹم پیٹرنز کے مطابق فائلوں کا خودکار نام تبدیل کرنا اور فولڈر و فائل کے ناموں سے ٹیگ پارسننگ۔

Releases صفحے سے Windows ایگزیکیوٹیبل فائل ڈاؤن لوڈ کریں یا Python سورس سے چلائیں اور آڈیو فائلز ونڈو میں ڈریگ کریں۔

</div>

</details>

<details>
<summary><strong>العربية</strong></summary>

<div dir="rtl">

**محرر وسوم صوتية جماعي سريع لصيغ MP3 و FLAC و M4A و OGG و OPUS مع دعم الأغلفة عالية الدقة و ReplayGain وإعادة التسمية بالقوالب.**

- تحرير جماعي شامل لجميع الوسوم (ID3 و Vorbis Comments و APEv2 و MP4) عبر صيغ MP3 و FLAC و M4A و OGG و WAV و APE و OPUS.
- تضمين أغلفة الألبومات عالية الدقة واستخراجها وتغيير حجمها وإزالتها مباشرة داخل الملفات الصوتية.
- تطبيع مستوى الصوت عبر ReplayGain ودعم كلمات الأغاني المنسقة بصيغة LRC.
- إعادة تسمية الملفات تلقائيا وفق قوالب مخصصة واستخراج الوسوم من أسماء الملفات وبنية المجلدات.

قم بتنزيل الملف التنفيذي الجاهز لنظام Windows من صفحة Releases أو شغّل السكربتات المصدرية بلغة Python ثم اسحب ملفاتك الصوتية إلى النافذة.

</div>

</details>

<details>
<summary><strong>हिन्दी</strong></summary>

<div>

**हाई-रेज़ॉल्यूशन कवर, ReplayGain और पैटर्न रीनेमिंग के साथ MP3, FLAC, M4A, OGG और OPUS के लिए बैच ऑडियो मेटाडेटा संपादक।**

- MP3, FLAC, M4A, OGG, WAV, APE और OPUS फ़ाइलों के लिए ID3, Vorbis Comments, APEv2 और MP4 टैग का बैच संपादन।
- उच्च-रिज़ॉल्यूशन एल्बम कवर आर्ट एम्बेड करना, निकालना, रीसाइज़ करना और हटाना।
- ReplayGain वॉल्यूम नॉर्मलाइज़ेशन और LRC गीत (लिरिक्स) प्रबंधन की सुविधा।
- कस्टम पैटर्न के अनुसार फ़ाइल का नाम बदलना और फ़ोल्डर व फ़ाइल नाम से स्वचालित टैग पार्सिंग।

Releases पेज से Windows निष्पादन योग्य फ़ाइल डाउनलोड करें या Python स्रोत से चलाएँ और ऑडियो फ़ाइलों को विंडो में ड्रैग करें।

</div>

</details>

<details>
<summary><strong>বাংলা</strong></summary>

<div>

**MP3, FLAC, M4A, OGG ও OPUS অডিও ফাইলের জন্য উচ্চ-রেজোলিউশন কভার, ReplayGain ও টেমপ্লেট রিনেমিংসহ ব্যাচ মেটাডেটা সম্পাদক।**

- MP3, FLAC, M4A, OGG, WAV, APE ও OPUS ফাইলের জন্য ID3, Vorbis Comments, APEv2 ও MP4 ট্যাগের ব্যাচ সম্পাদনা।
- উচ্চ রেজোলিউশনের অ্যালবাম কভার আর্ট এম্বেড, এক্সট্র্যাক্ট, রিসাইজ এবং অপসারণ।
- ReplayGain ভলিউম নরমালাইজেশন এবং LRC গানের কথা সম্পাদনা ও সংরক্ষণ।
- কাস্টম প্যাটার্ন অনুযায়ী ফাইল রিনেমিং এবং ফোল্ডার ও ফাইলের নাম থেকে স্বয়ংক্রিয় ট্যাগ পার্সিং।

Releases পৃষ্ঠা থেকে Windows এক্সিকিউটেবল ডাউনলোড করুন অথবা Python সোর্স ফাইল থেকে চালু করে অডিও ফাইল উইন্ডোতে ড্র্যাগ করুন।

</div>

</details>

<details>
<summary><strong>日本語</strong></summary>

<div>

**高解像度カバー埋め込み・ReplayGain・パターン一括リネームに対応した多形式オーディオメタデータ一括編集ツール。**

- MP3・FLAC・M4A・OGG・WAV・APE・OPUS の ID3 / Vorbis Comments / APEv2 / MP4 タグを一括編集。
- 高解像度アルバムアートワークの埋め込み、抽出、リサイズ、削除に対応。
- ReplayGain による音量ノーマライズおよび LRC 歌詞データの管理機能を搭載。
- カスタムパターンによる自動ファイル名変更とフォルダ・ファイル名からのタグ自動抽出に対応。

Releases ページから Windows 用実行ファイルをダウンロードするか Python ソースから起動し、音楽ファイルやフォルダをウィンドウへドラッグしてください。

</div>

</details>

<details>
<summary><strong>简体中文</strong></summary>

<div>

**支持高分辨率封面、ReplayGain 音量标准化与模板重命名的多格式音频元数据批量编辑器。**

- 批量编辑 MP3、FLAC、M4A、OGG、WAV、APE 和 OPUS 文件的 ID3、Vorbis Comments、APEv2 与 MP4 标签。
- 支持高分辨率专辑封面的嵌入、提取、缩放与移除操作。
- 支持 ReplayGain 音量标准化以及内嵌 LRC 歌词文本管理。
- 支持按自定义模板批量重命名本地文件，并可从目录结构和文件名自动解析标签。

从 Releases 页面下载 Windows 可执行文件或通过 Python 源码运行，然后将音频文件或音乐文件夹拖入窗口即可开始编辑。

</div>

</details>
