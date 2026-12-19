<div align="center">
  <img src="./screenshots/app-icon.png" width="80" height="80" alt="QuickLight Workspace" />
  <h1>轻量工作台 · QuickLight Workspace</h1>
  <p><strong>Mac 双栏文件管理器、应用分组启动器与照片图库工作台 / Two-Pane File Manager & App Launcher for Mac</strong></p>
  <p>
    <a href="https://www.qlmf.com/qlworkspace/">官方网站 (中文)</a> ·
    <a href="https://www.qlmf.com/qlworkspace/en/">Official Website (EN)</a> ·
    <a href="https://github.com/qlmac/QuickLightWorkspace/releases/latest">下载最新版 / Latest Release</a> ·
    <a href="https://www.qlmf.com/qlworkspace/help/">使用帮助 / Help</a> ·
    <a href="https://www.qlmf.com/qlworkspace/faq/">常见问题 / FAQ</a>
  </p>
  <p><code>macOS 14.0+ · Apple Silicon & Intel Universal · Apple Notarized · 9 Languages</code></p>
  <p>
    <a href="#lang-zh-hans">简体中文</a> ·
    <a href="#lang-en">English</a> ·
    <a href="#lang-zh-hant">繁體中文</a> ·
    <a href="#lang-ja">日本語</a> ·
    <a href="#lang-ko">한국어</a> ·
    <a href="#lang-de">Deutsch</a> ·
    <a href="#lang-es">Español</a> ·
    <a href="#lang-fr">Français</a> ·
    <a href="#lang-pt-br">Português (Brasil)</a>
  </p>
</div>

---

<a id="lang-zh-hans"></a>

## 简体中文 — 轻量工作台（QuickLight Workspace）

**轻量工作台（QuickLight Workspace）** 把双栏文件管理、应用分组启动与系统照片图库整合进同一个原生 Mac 窗口。左边看项目目录、右边挑图片素材，选好文件直接跨栏复制或移动，兼顾轻快响应与顺手的传统操作习惯。

### 核心功能与产品亮点

- **双栏文件管理与清晰进度**：左右两栏分别打开不同目录，支持跨栏复制、移动与多标签页切换；传输过程实时显示当前文件、速度与预计剩余时间，中途取消仍保留已完成文件。
- **应用分组与启动组合**：按写作、设计、会议等用途归类应用与常用网站，一键按顺序与自定义间隔启动整组应用，也可固定到菜单栏随时呼出。
- **系统照片图库直览**：授权后直接在工作台内放大缩略图挑片，查看尺寸与拍摄时间，右键收藏、分享、编辑或导出。
- **增强右键菜单与压缩预览**：右键直接创建普通或加密 ZIP，双击即可先预览包内文件再按需提取选中项。
- **内置图片轻编辑**：选中图片即可直接裁剪、旋转、调色、标注或添加水印，画布与图片尺寸可分别调整。
- **AI 批量改名与高级搜索**：用自然语言描述改名规则并配合本地连续编号，逐项核对预览后再确认执行；按类型、大小与时间快速检索并送入左右栏继续整理。

### 版本说明与系统要求

- **系统要求**：macOS 14.0（Sonoma）及以上，支持 Apple Silicon 与 Intel Mac（Universal 通用安装包），支持 9 种界面语言。
- **授权与版本**：官网直装版推广期三年内免费使用（免注册在本机一键激活 VIP）；同时提供 Mac App Store 版本。
- **签名与隐私**：官方直装包均经 Apple Developer ID 签名并通过苹果公证（Notarization），数据默认在本机处理。

### 真实使用截图

#### 双栏文件管理与跨栏传输

![双栏文件管理与跨栏传输](./screenshots/01-files.jpg)

#### 应用分组与一键启动组合

![应用分组与一键启动组合](./screenshots/02-groups.jpg)

#### 菜单栏快捷启动与自定义快捷键

![菜单栏快捷启动与自定义快捷键](./screenshots/03-launch.jpg)

#### 右键加密压缩与双击预览 ZIP

![右键加密压缩与双击预览 ZIP](./screenshots/04-archives.jpg)

#### AI 批量改名与逐项预览确认

![AI 批量改名与逐项预览确认](./screenshots/05-rename.jpg)

### 官方安装包、校验与自动升级说明

本仓库是 **轻量工作台（QuickLight Workspace）** 的官方 macOS 直装安装包与 Sparkle 自动升级分发源（仅包含发布说明、安装包资产与 `appcast.xml`，不包含应用源代码）。镜像仓库：[Gitee](https://gitee.com/qlmac/QuickLightWorkspace)。

- 最新安装包下载：[Releases](https://github.com/qlmac/QuickLightWorkspace/releases/latest)
- Sparkle 自动更新清单：[`appcast.xml`](https://raw.githubusercontent.com/qlmac/QuickLightWorkspace/main/appcast.xml)
- 下载后可在终端校验哈希与 Apple 官方签名：

```bash
shasum -a 256 <下载的安装包.dmg>
codesign --verify --deep --strict --verbose=2 "/Applications/轻量工作台.app"
spctl -a -vv "/Applications/轻量工作台.app"
```

---

<a id="lang-en"></a>

## English — QuickLight Workspace

**QuickLight Workspace** brings a two-pane file manager, app group launcher, and system Photos browser into one native macOS window. Open project folders on the left, pick assets on the right, and move or copy files across panes without clutter.

### Key Features & Highlights

- **Two-Pane File Manager**: Open two folders side by side with multi-tab navigation, cross-pane copy/move, live speed and ETA progress, and safe cancellation.
- **App Groups & Launch Sets**: Organize apps and websites by workflow (writing, design, meetings) and launch an entire set in order with configurable delays or from the menu bar.
- **Photos Library Browser**: Browse your macOS Photos library with large thumbnails, inspect dimensions and capture dates, and favorite, edit, or export directly.
- **Archive Preview & Encryption**: Create standard or password-protected ZIP archives from the context menu, or preview archive contents and extract selected files only.
- **Built-in Quick Image Editing**: Crop, rotate, color-adjust, annotate, and watermark images right inside your file workflow.
- **AI Batch Rename & Smart Search**: Describe rename rules in plain language with local sequential numbering and side-by-side preview before applying.

### System Requirements & Licensing

- **Requirements**: macOS 14.0 (Sonoma) or later. Universal binary for Apple Silicon and Intel Macs, available in 9 languages.
- **Editions & Licensing**: Direct download edition includes a 3-year promotional VIP license (one-click local activation, no account required). Also available on the Mac App Store.
- **Security & Privacy**: Signed with an Apple Developer ID certificate and notarized by Apple. Processing stays on your Mac by default.

### Screenshots

| Feature | Preview |
| :--- | :---: |
| **Two-Pane File Manager & Cross-Pane Transfer** | <img src="./screenshots/01-files.jpg" width="460" alt="Two-Pane File Manager & Cross-Pane Transfer" /> |
| **App Groups & Scheduled Launch Sets** | <img src="./screenshots/02-groups.jpg" width="460" alt="App Groups & Scheduled Launch Sets" /> |
| **Menu Bar Quick Launch & Custom Shortcuts** | <img src="./screenshots/03-launch.jpg" width="460" alt="Menu Bar Quick Launch & Custom Shortcuts" /> |
| **Context-Menu ZIP Encryption & Archive Preview** | <img src="./screenshots/04-archives.jpg" width="460" alt="Context-Menu ZIP Encryption & Archive Preview" /> |
| **AI Batch Rename with Preview Confirmation** | <img src="./screenshots/05-rename.jpg" width="460" alt="AI Batch Rename with Preview Confirmation" /> |

### Releases, Verification & Auto-Updates

This repository hosts official macOS direct-download releases and the Sparkle `appcast.xml` feed for **QuickLight Workspace** (binary distribution only; source code is not included). Mirror: [Gitee](https://gitee.com/qlmac/QuickLightWorkspace).

- Latest installer: [Releases](https://github.com/qlmac/QuickLightWorkspace/releases/latest) · [Website](https://www.qlmf.com/qlworkspace/en/) · [Help](https://www.qlmf.com/qlworkspace/help/) · [FAQ](https://www.qlmf.com/qlworkspace/faq/)
- Sparkle update feed: [`appcast.xml`](https://raw.githubusercontent.com/qlmac/QuickLightWorkspace/main/appcast.xml)

---

<a id="lang-zh-hant"></a>

## 繁體中文

**輕量工作台（QuickLight Workspace）** — 將雙欄檔案管理、應用分組啟動與系統照片圖庫整合於同一個原生 Mac 視窗，兼顧輕快與高效率。

- 雙欄檔案管理與多標籤頁瀏覽，跨欄複製與移動即時顯示進度與速度。
- 按用途建立應用分組與啟動組合，支援自訂啟動順序、間隔與選單列快速呼出。
- 直接瀏覽系統照片圖庫，放大縮圖挑片並快速編輯或匯出。
- 右鍵建立加密 ZIP，雙擊即可預覽壓縮包內容並僅擷取所選檔案。
- 內建圖片裁剪調色與 AI 批次改名，改名前可逐項預覽核對。

支援 macOS 14.0 以上（Apple Silicon 與 Intel 通用，經 Apple 公證） · [官方網站](https://www.qlmf.com/qlworkspace/) · [下載最新版](https://github.com/qlmac/QuickLightWorkspace/releases/latest)

---

<a id="lang-ja"></a>

## 日本語

**QuickLight Workspace（軽量ワークスペース）** — 2ペインファイル管理、アプリグループ起動、写真ライブラリ閲覧を1つのネイティブ Mac ウィンドウに統合した作業ワークスペースです。

- 2ペイン＆タブ対応のファイル管理：左右で別フォルダを開き、転送速度や残り時間を確認しながらコピー・移動できます。
- アプリグループ＆起動セット：執筆・デザイン・会議などの用途ごとにアプリや Web サイトをまとめ、順序と間隔を指定して一括起動できます。
- 写真ライブラリ連携：サムネイルを拡大して写真を選び、撮影日時や解像度の確認、編集・書き出しまでスムーズに行えます。
- ZIP プレビューと暗号化圧縮：右クリックでパスワード付き ZIP を作成でき、解凍前に中身をプレビューして必要なファイルだけ取り出せます。
- AI 一括リネーム＆内蔵画像編集：自然な言葉でリネーム規則を指定し、変更前後を確認してから実行できます。

対応環境：macOS 14.0 以降（Apple Silicon / Intel ユニバーサル、Apple 公証済み） · [公式サイト](https://www.qlmf.com/qlworkspace/en/) · [最新版をダウンロード](https://github.com/qlmac/QuickLightWorkspace/releases/latest)

---

<a id="lang-ko"></a>

## 한국어

**QuickLight Workspace** — 듀얼 패널 파일 관리자, 앱 그룹 런처, 사진 보관함 브라우저를 하나의 네이티브 Mac 창에 담은 가벼운 작업 공간입니다.

- 듀얼 패널 파일 관리: 좌우 패널에서 서로 다른 폴더를 열고 멀티 탭과 실시간 전송 진행률로 빠르게 복사·이동합니다.
- 앱 그룹 및 실행 세트: 업무별로 앱과 웹사이트를 묶어 순서와 간격을 지정해 한 번에 실행하거나 메뉴 막대에서 바로 호출합니다.
- 사진 보관함 탐색: 큰 썸네일로 사진을 고르고 크기·촬영일을 확인한 뒤 바로 편집하거나 내보낼 수 있습니다.
- 압축 파일 미리보기 및 암호화: 마우스 오른쪽 버튼으로 암호화 ZIP을 만들고, 압축을 풀기 전에 내부 파일을 미리 보고 선택 추출합니다.
- AI 일괄 이름 바꾸기 및 기본 이미지 편집: 자연어 규칙과 순차 번호를 조합해 변경 결과를 미리 확인한 후 안전하게 적용합니다.

시스템 요구 사항: macOS 14.0 이상 (Apple Silicon 및 Intel 유니버설, Apple 공증 완료) · [공식 웹사이트](https://www.qlmf.com/qlworkspace/en/) · [최신 버전 다운로드](https://github.com/qlmac/QuickLightWorkspace/releases/latest)

---

<a id="lang-de"></a>

## Deutsch

**QuickLight Workspace** — Zwei-Spalten-Dateimanager, App-Gruppen-Starter und Fotos-Browser in einem schlanken, nativen macOS-Fenster.

- Zwei-Spalten-Dateimanager mit Tabs, schnellem Kopieren/Verschieben zwischen Bereichen sowie Live-Anzeige von Tempo und Restzeit.
- App-Gruppen & Start-Sets: Apps und Websites nach Workflow bündeln und in festgelegter Reihenfolge oder direkt aus der Menüleiste starten.
- Direkter Zugriff auf die Fotos-Mediathek mit großen Vorschauen, Metadaten und schnellem Export.
- ZIP-Vorschau & Verschlüsselung: Passwortgeschützte Archive per Rechtsklick erstellen oder Inhalte vor dem Entpacken gezielt auswählen.
- KI-Stapelumbenennung & integrierte Bildbearbeitung mit Vorschau vor der endgültigen Übernahme.

Erfordert macOS 14.0 oder neuer (Universal für Apple Silicon & Intel, von Apple notarisiert) · [Offizielle Website](https://www.qlmf.com/qlworkspace/en/) · [Neueste Version](https://github.com/qlmac/QuickLightWorkspace/releases/latest)

---

<a id="lang-es"></a>

## Español

**QuickLight Workspace** — Gestor de archivos de doble panel, lanzador de grupos de apps y explorador de Fotos en una sola ventana nativa para Mac.

- Gestión de archivos en doble panel con pestañas, transferencia rápida entre paneles e indicador de velocidad y tiempo restante.
- Grupos de apps y conjuntos de inicio para abrir tus herramientas y sitios web habituales en orden o desde la barra de menús.
- Exploración directa de la fototeca del sistema con miniaturas ampliables, edición rápida y exportación.
- Compresión ZIP con contraseña y vista previa de archivos comprimidos para extraer solo lo que necesitas.
- Renombrado por lotes con IA y edición básica de imágenes, con vista previa paso a paso antes de confirmar.

Requiere macOS 14.0 o posterior (Universal Apple Silicon e Intel, notarizado por Apple) · [Sitio oficial](https://www.qlmf.com/qlworkspace/en/) · [Última versión](https://github.com/qlmac/QuickLightWorkspace/releases/latest)

---

<a id="lang-fr"></a>

## Français

**QuickLight Workspace** — Gestionnaire de fichiers à double volet, lanceur de groupes d'applications et navigateur Photos réunis dans une fenêtre native pour Mac.

- Navigation double volet avec onglets, copie et déplacement fluides entre dossiers et suivi précis de la vitesse de transfert.
- Groupes d'applications et séquences de lancement pour ouvrir vos apps et sites web par projet, depuis la barre des menus ou un raccourci.
- Parcours direct de la photothèque macOS avec aperçus agrandis, retouche rapide et exportation.
- Création d'archives ZIP chiffrées et aperçu du contenu avant d'extraire uniquement les fichiers choisis.
- Renommage par lots assisté par IA avec numérotation locale et prévisualisation avant validation.

Nécessite macOS 14.0 ou ultérieur (Universel Apple Silicon et Intel, notarié par Apple) · [Site officiel](https://www.qlmf.com/qlworkspace/en/) · [Dernière version](https://github.com/qlmac/QuickLightWorkspace/releases/latest)

---

<a id="lang-pt-br"></a>

## Português (Brasil)

**QuickLight Workspace** — Gerenciador de arquivos em painel duplo, iniciador de grupos de apps e navegador de Fotos em uma única janela nativa para Mac.

- Gerenciamento em dois painéis com abas, cópia e movimentação rápidas entre pastas e progresso detalhado da transferência.
- Grupos de aplicativos e conjuntos de inicialização para abrir apps e sites de trabalho em sequência ou direto pela barra de menus.
- Navegação direta na biblioteca do Fotos com miniaturas amplas, edição rápida e exportação.
- Criação de arquivos ZIP protegidos por senha e visualização prévia do conteúdo para extrair apenas itens selecionados.
- Renomeação em lote com IA e edição integrada de imagens, com revisão antes de aplicar.

Requer macOS 14.0 ou superior (Universal Apple Silicon e Intel, autenticado pela Apple) · [Site oficial](https://www.qlmf.com/qlworkspace/en/) · [Versão mais recente](https://github.com/qlmac/QuickLightWorkspace/releases/latest)

---

<div align="center">
  <sub>© QuickLight Mac (qlmf.com) · <a href="https://www.qlmf.com/qlworkspace/">中文官网</a> · <a href="https://www.qlmf.com/qlworkspace/en/">English</a> · <a href="https://www.qlmf.com/qlworkspace/help/">Help</a> · <a href="https://www.qlmf.com/qlworkspace/faq/">FAQ</a></sub>
</div>
