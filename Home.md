Welcome to the PUYA_orgel_SW_SPI_BTL wiki!

> 💡 **Circuit Schematic Version Notice**
> 本ページは、オリジナル開発元（名張市つつじが丘おもちゃ病院様）の更新に基づき、**「SPIフラッシュのISP書き込み」に対応した最新のピン割り当て・回路図**を掲載しています。
> 
> ※2026年10月26日以前の評価版回路（プロトタイプ基板など）の情報については、こちらの [v1.1.2_Proto](https://github.com/ToyDr-W/PUYA_orgel_SW_SPI_BTL/wiki/v1.1.2_Proto) ページをご参照ください。
> 
> ※2026年10月14日以前の初期回路（旧プロトタイプ基板など）の情報をお探しの場合は、こちらの [v1.0.0_Proto](https://github.com/ToyDr-W/PUYA_orgel_SW_SPI_BTL/wiki/v1.0.0_Proto) ページをご参照ください。
> 
> *Please refer to the [v1.1.2_Proto](https://github.com/ToyDr-W/PUYA_orgel_SW_SPI_BTL/wiki/v1.1.2_Proto) page for evaluation circuit (provisional board) used prior to October 26, 2026.
>
> *Please refer to the [v1.0.0_Proto](https://github.com/ToyDr-W/PUYA_orgel_SW_SPI_BTL/wiki/v1.0.0_Proto) page for early circuit designs and legacy prototype boards used prior to October 14, 2026.
>



# 🧸 PUYAマイコン搭載 電子オルゴール基板 (SW_SPI_BTL)

本プロジェクトは、名張市つつじが丘おもちゃ病院 院長Dr.大泉さま をはじめとする先達の修理事例やノウハウをリサーチし、その成果を共有・発展させる精神に基づき、糸魚川で活動する私（おもちゃクリニックゆりかご 代表ToyDr.わたなべ）の責任で公開しています。
安価なマイコン **PY32F002A** を使用し、電子オルゴール演奏と *ADPCM* 音声をコンカレントに再生、周辺回路の制御機能も含めて実装可能で、おもちゃ修理への応用を目指したファームウェアの提案です。
各地のおもちゃ病院で活動するドクターの皆さまが、各自で基板を発注・製作して修理やカスタマイズに活用できるよう、回路図・基板レイアウト例・ソースコードを公開しています。
<p align="center">
  <br>
  <a href="<p align="center">
  <br>
  <a href="https://youtu.be/BIdHJYOoOMQ?si=h7QThXw21s1Fm-mC">
<img src="https://github.com/user-attachments/assets/36ef7815-7113-41d0-aee8-45531e684696" alt="251011_NATURE" width="40%">
  <br>
       <em>▶️ YouTubeで動作確認動画を再生する ↗</em>
  </a>
</p>

---

## 🌟 プロジェクトの概要と特徴

おもちゃの仕様に合わせて、ソースコード内のコメントアウトや設定値を調整して使用します。

> 💬 **オリジナル [開発元のブログ ↗](https://tutujith.blog.fc2.com/blog-entry-91.html) から引用**  
> 「おもちゃに使われているＩＣやマイコンが壊れている場合は修理を諦めてしまうことが多いと思うが、つつじが丘おもちゃ病院ではＰＩＣ、ＡＶＲ、ＳＴＭ３２、Ｒ８Ｃ、ＣＨ３２Ｖ等の廉価な１チップマイコンを使って、その代替品を作っている。」

- **豊かな音楽表現力**：オルゴール演奏は、約180曲の楽曲とエフェクト制御による豊かな音楽表現。
- **ADPCMで音声再生**：外部SPIフラッシュの音源データを、IMA-ADPCM形式で音声をコンカレントに再生可能。
- **楽しく遊べる設計**：タクトSW、CdS光センサ、CVDタッチセンス、LED点滅をサポート。
- **おもちゃ修理に最適**: 8ピン/16ピンの回路をベースに、各種スイッチ（SW、CdS、CVD）による制御に対応。
- **省エネ・省コスト**：電力消費効率に優れた`BTL=3`出力で、100均のおにぎり容器に収まる省スペース設計。
- **面実装（SMD）の練習基板**: JLCPCB等の格安基板製造サービスを活用し、面実装技術の練習を兼ねた設計例。
- **低コスト**: 10cm角の基板に6〜9枚を面付け可能（1枚あたり数十円の超低コスト）。

---

### 🛠️ 現役ドクターの皆様へ：修理報告・カルテ募集中！
本プログラム（PUYA_orgelシリーズ）を活用し、おもちゃのマイコン換装やオルゴール化による修理（蘇生）に成功しましたら、ぜひ知見をご共有ください！
皆様が残した1つのカルテが、全国の同志の「次の臨床」を支える大きな力になります。

#### 👉 **[おもちゃ修理・マイコン換装 報告フォームからカルテを投稿する](https://github.com/ToyDr-W/PUYA_orgel_SW_SPI_BTL/issues)**
（Issues画面右上の「New issue」ボタンをクリックし、報告フォームを選択）

---

## 🛠️ 対象プロジェクト（2モデル）

マイコンのPWM出力を活用したBTL駆動に対応する2つのモデルを同梱する予定です。

* **`orgel_SW_F002A_8`**: 省スペースな8ピンパッケージ採用、スイッチ切り替えとBTL駆動を両立した小型おもちゃ向け。
* **`orgel_SW_F002A_16`**: 16ピンパッケージ採用、複数スイッチやセンサー制御、LEDなどを追加しやすく拡張性が高い。


> [!NOTE]
> ### 📥 最新データのダウンロードについて（v1.2.0正式リリースまで）
> 開発元（名張市つつじが丘おもちゃ病院様）の公開ダウンロードファイルは随時更新されます。次のアップデートがあったときは、本リポジトリへの反映は しばらく様子を見て、安定後に **v1.2.0（安定版）** としてリリース予定です。
> 
>> それまでの間、最新の回路図およびプログラム一式をダウンロードするには、 リポジトリTOPページ右上にある緑色の [ <> Code ] ボタンをクリックし、メニューの一番下にある Download ZIP から一括ダウンロードできます。 
> 若しくは、[ここをクリックしてください。 ⬇️](https://github.com/ToyDr-W/PUYA_orgel_SW_SPI_BTL/archive/refs/heads/main.zip)
> ダウンロード（6.4 MBのZIPファイル）が直ちに開始されます。
>
> ---
>
> ### 📥 Downloading the Latest Data (Prior to v1.2.0 Official Release)
> The file made available for download by the developer (Nabari City Tsutsujigaoka Toy Hospital) is updated periodically. When a new update is released, it will not be immediately incorporated into this repository; instead, we will monitor it for a while, and once it has proven stable, we plan to release it as **v1.2.0 (stable version)**.
> 
> In the meantime, [please click here to download ⬇️](https://github.com/ToyDr-W/PUYA_orgel_SW_SPI_BTL/archive/refs/heads/main.zip) the latest circuit diagrams and the complete set of programs. The download (6.4 MB ZIP file) will begin immediately.
> 

---

## 📂 リポジトリの構成 (格納ファイル案内)

本リポジトリには、開発元である `orgel1_4` パッケージをベースとした以下のプログラムおよび設計データが格納されています。

| フォルダ・ファイル名 | 内容説明 | 主要な格納ファイル・要素 |
| :---- | :--- | :--- |
| **orgel1_4_261018** | PUYA電子オルゴール Ver1.4 プロジェクトロケーション | 開発環境ルートフォルダ（新）、共通ファイルはビルド中に自動インクルードされるファイルあり要注意 |
| ├── **orgel_SW_F002A_8/** | 8ピン仕様マイコン用のプロジェクト環境 | `PY32F002.uvprojx`、`main.c`、`conf.bat` など |
| ├── **orgel_SW_F002A_16/** | 16ピン仕様マイコン用のプロジェクト環境 | `PY32F002.uvprojx`、`main.c`、`conf.bat` など |
| ├── **Include/** | 共通のインクルード定義ファイル群 | 各種ヘッダーファイル（`.h`） |
| └── **tool_song/** | 曲データのインデックス処理用ツール | `sss.bat`、`ttt.bat` など |
| └── **tool_voice/** | 音声データの変換・処理用ツール群 | `txt2asm`、`txt2c`、`wav2hex`、`wav2txt` 等と出力（Release） |
| └── **voice_xxxx/** | 音源データの書込み用ファイル | `xxxx.wav`、`wav2hex.bat`、`wavlist.txt` など |
| **apl_xxxx.c** | プロジェクト共通のアプリ機能ソースコード | アプリ機能別の処理ロジック |
| **common.c** | プロジェクト共通のコア処理ソースコード | 各ピン仕様共通の処理ロジック |
| **dev_xxxx.c** | 共通化のためのデバイス設定ソースコード | デバイス別の処理ロジック |
| **effect_XXXX.asm** | 内蔵効果音のソースコード | `effect_BLINKER.asm`、`effect_KANE.asm` など |
| **enve_XXXX.asm** | オルゴール曲の減衰波形データ | `enve_EXP.asm`、`enve_TREMOLO.asm`、`enve_VIB.asm` など |
| **func_xxxx.c** | プロジェクト共通の操作処理ソースコード | 操作別の処理ロジック |
| **onpu_XXXX.asm** | オルゴール曲の音符データ群 | `onpu_ANPANMAN.asm` 〜 `onpu_FURUSATO.asm` など多数の楽曲データ |
| **orgel.?** | オルゴールエンジン部 | `orgel.h`、`orgel.inc`、`orgel.c` |
| **pitch_XXXX.asm** | ピッチ制御のソースコード | `song_ANPANMAN.asm` 〜 `song_FURUSATO.asm` など多数の楽曲データ |
| **song_XXXX.asm** | オルゴール曲の設定ファイル群 | `song_ANPANMAN.asm` 〜 `song_FURUSATO.asm` など多数の楽曲データ |
| **voice_XXXX.c** | 内蔵音声のソースコード | `voice_WAN.c`、`voice_DAME.c`、`voice_CHIKO.c` などの短い音声データ |
| **wave_XXXX.asm** | オルゴール曲の音源波形データ | `wave_SIN14.asm`、`wave_RING3.asm`、`wave_SHEPARD.asm` など |

---

## 📊 回路図・基板レイアウト例・プロトタイプ

> 💡 **Circuit Schematic Version Notice**
> 本ページは、オリジナル開発元（名張市つつじが丘おもちゃ病院様）の更新に基づき、**「SPIフラッシュのISP書き込み」に対応した最新のピン割り当て・回路図**を掲載しています。
> 低電圧時の動作安定と雑音低減を図るため、各ICの直近に電源パスコンを適宜追加挿入しています。
> 

### ⚙ 回路図 (Circuit Schematic)
<p align="center">
<img width="90%" alt="PUYA_orgel_F002A_16_SPI_BTL" src="https://github.com/user-attachments/assets/bea0f1a5-d119-404e-9d66-f210ba030c44" />
  <br>
  <em>▲ orgel_SW_F002A_16_SPI_BTL 回路図</em>
<br>
<br>
<img width="90%" alt="PUYA_orgel_F002A_8_SPI_BTL" src="https://github.com/user-attachments/assets/aa160bcb-82cf-4895-8fcd-e8697d1f8dd9" />
  <br>
  <em>▲ orgel_SW_F002A_8_SPI_BTL 回路図</em>
<br>
</p>

### 🗺 基板レイアウト例 (PCB Layout)

> 基板レイアウト裏面の `GNDメッシュ` 領域を、マイコン系とアンプ系に２分割して雑音の回り込みを極力低減します。
> 2026/11/2 現在、基板レイアウトを再設計して、暫定版公開直後の画像と置き換え更新しました。
> 

<p align="center">
<!-- 表面と裏面の画像を横に並べたい場合は、2つのimgタグを連続して書きます -->
<img width="40%" alt="PUYA_orgel_F002A_16_SPI_BTL (1)" src="https://github.com/user-attachments/assets/c68e5790-a43c-4629-9a2d-f2110aa123a8" />
<img width="43%" alt="PUYA_orgel_F002A_8_SPI_BTL (1)" src="https://github.com/user-attachments/assets/cfc475df-eecc-47bc-9201-232f600b4ab6" />
  <br>
<img width="40%" alt="PUYA_orgel_F002A_16_SPI_BTL (2)" src="https://github.com/user-attachments/assets/4afbf778-6994-45ee-8c80-23467749ee79" />
<img width="43%" alt="PUYA_orgel_F002A_8_SPI_BTL (2)" src="https://github.com/user-attachments/assets/2c897ab2-d152-4abb-b2e9-a0f269155562" />
  <br>
  <em>▲ 基板レイアウト表面（上：EasyEDA画面 / 下：基板の3Dイメージ）</em>
  <br>
  <br>
<img width="40%" alt="PUYA_orgel_F002A_16_SPI_BTL (3)" src="https://github.com/user-attachments/assets/273d1fd9-e8ea-4cca-9f87-db49d093b077" />
<img width="45%" alt="PUYA_orgel_F002A_8_SPI_BTL (3)" src="https://github.com/user-attachments/assets/8e81c753-5e70-49a4-a973-da9ec4e21a08" />
  <br>
  <em>▲ 基板レイアウト（基板裏面はメッシュGND仕様）</em>
  <br>
</p>

### 💡 プロトタイプで面実装（SMD）の練習
1. **手はんだ付けの練習**: 表面実装IC（PY32等）のはんだ付けには、フラックスを活用するのがコツです。
2. **CVDチューニング**: プロジェクトのメインソースでタッチセンスの微調整が可能。

<p align="center">
<img width="45%" alt="PUYA_orgel_SPI_BTL" src="https://github.com/user-attachments/assets/bae97f9e-0694-4787-86ad-068a138ce371" />
</p>


---

## 🔄 改訂履歴 (Change Log)

<details>
<summary>クリックして詳細を展開 / Click to view details</summary>

### 📄 本リポジトリの更新情報（オリジナルの開発元の更新を随時反映します）
- **2026/11/02**: v1.1.3 （Wiki/Homeの更新） 基板レイアウトで `GNDメッシュ` 領域を見直して修正更新
- **2026/10/27**: v1.1.2 （評価版をリリース） wiki/v1.1.2_Protoを追加、wiki/Homeを修正更新
- **2026/10/19**: v1.1.1 （Wiki/Homeの更新） 回路図と基板レイアウト図に、８ピンデバイス分を追加
- **2026/10/18**: v1.1.0 （改版、安定版） 2026/10/18 ＳＰＩフラッシュのＩＳＰ書き込みのサポート
- **2026/10/14**: v1.0.0 （GitHub開始時、安定版） 2026/9/2 ＩＭＡ－ＡＤＰＣＭをサポート

</details>

---

## 📄 参考文献・リンク
*※外部サイトは Ctrl（MacはCmd）キーを押しながらクリックすると別タブで開けます。*

- **開発者ブログ**: [(ＳＰＩフラッシュのＩＳＰ書き込みのサポート） - 名張市つつじが丘おもちゃ病院 ↗](https://tutujith.blog.fc2.com/blog-entry-1091.html)
- **初期回路ブログ**: [おもちゃ修理「電子カルテ」（ToyDr.わたなべ個人ブログ） ↗](https://blog.canpan.info/charts/archive/527)
- **開発環境・基板設計ツール**: Keil MDK μVision v5.41 / EasyEDA STD / JLCPCB
