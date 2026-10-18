Welcome to the PUYA_orgel_SW_SPI_BTL wiki!

> 💡 **Circuit Schematic Version Notice**
> 本ページは、オリジナル開発元（名張市つつじが丘おもちゃ病院様）の更新に基づき、**「SPIフラッシュのISP書き込み」に対応した最新のピン割り当て・回路図**を掲載しています。
> 
> ※2026年10月14日以前の初期回路（旧プロトタイプ基板など）の情報をお探しの場合は、こちらの [v1.0.0_Proto](https://github.com/ToyDr-W/PUYA_orgel_SW_SPI_BTL/wiki/v1.0.0_Proto) ページをご参照ください。



# 🧸 PUYAマイコン搭載 電子オルゴール基板 (SW_SPI_BTL)

本プロジェクトは、名張市つつじが丘おもちゃ病院 院長Dr.大泉さま をはじめとする先達の修理事例やノウハウをリサーチし、その成果を共有・発展させる精神に基づき、糸魚川で活動する私（おもちゃクリニックゆりかご 代表ToyDr.わたなべ）の責任で公開しています。
安価なマイコン **PY32F002A** を使用し、IMA-ADPCMによる高音質な音声再生とおもちゃ修理への応用を目指した電子オルゴールプロジェクトです。
各地のおもちゃ病院で活動するドクターの皆様が、各自で基板を発注・製作して修理やカスタマイズに活用できるよう、回路図・基板レイアウト・ソースコードを公開しています。

---

## 🌟 プロジェクトの概要と特徴
- **高音質再生**: SPI接続のフラッシュメモリ（または内蔵）から、IMA-ADPCM形式の音声をクリアに再生。
- **おもちゃ修理に最適**: 8ピン/16ピンの回路をベースに、各種スイッチ（SW、CdS、CVD）による制御に対応。
- **面実装（SMD）の練習基板**: JLCPCB等の格安基板製造サービスを活用し、面実装技術の練習を兼ねた設計。
- **低コスト**: 10cm角の基板に6〜9枚を面付け可能（1枚あたり数十円の超低コスト）。

---

## 🛠 仕様・動作パラメーター (技術情報)
おもちゃの仕様に合わせて、ソースコード内のコメントアウトや設定値を調整して使用します。

- **省エネ・省コスト**：電力消費効率に優れた`BTL=3`出力で、100均のおにぎり容器に収まる省スペース設計。
- **特上レベルの音質**：SYSCLK 48MHz、PWM周期は 21μs、PWMステップ数 999 などの優れた設計。
- **ADPCMで音声再生**：外部SPIフラッシュの音源データを、IMA-ADPCM形式で高音質再生。
- **豊かな音楽表現力**: オルゴール演奏は、約180曲の楽曲とエフェクト制御による豊かな音楽表現。
- **楽しく遊べる設計**：タクトSW、CdS光センサ、CVDタッチセンス、LED点滅をサポート。

---

## 📂 リポジトリの構成 (格納ファイル案内)

本リポジトリには、開発元である `orgel1_4` パッケージをベースとした以下のプログラムおよび設計データが格納されています。

| フォルダ・ファイル名 | 内容説明 | 主要な格納ファイル・要素 |
| :---- | :--- | :--- |
| **orgel1_4_260929** | PUYA電子オルゴール Ver1.4 プロジェクトロケーション | 開発環境ルートフォルダ、共通ファイルはビルド中に自動インクルードされるファイルあり要注意 |
| ├── **orgel_SW_F002A_8_SPI_BTL/** | 8ピン仕様マイコン用のプロジェクト環境 | `PY32F002.uvprojx`、`main.c`、`conf.bat` など |
| ├── **orgel_SW_F002A_16_SPI_BTL/** | 16ピン仕様マイコン用のプロジェクト環境 | `PY32F002.uvprojx`、`main.c`、`conf.bat` など |
| ├── **Include/** | 共通のインクルード定義ファイル群 | 各種ヘッダーファイル（`.h`） |
| └── **tool_song/** | 曲データのインデックス処理用ツール | `sss.bat`、`ttt.bat` など |
| └── **tool_voice/** | 音声データの変換・処理用ツール群 | `txt2asm`、`txt2c`、`wav2hex`、`wav2txt` 等と出力（Release） |
| └── **voice_Mirrorna/** | 音源データの書込み用ファイル | `xxxx.wav`、`wav2hex.bat`、`wavlist.txt` など |
| └── **voiceS_GRADUATE/** | 音源データの書込み用ファイル | `xxxx.wav`、`wav2hex.bat`、`wavlist.txt` など |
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

## 📊 回路図・基板レイアウト・プロトタイプ

新人ドクターを迎えてマイコン換装の技術も次世代への承継を念頭に、我流のやり方を見直しました。
初心者でも簡単に無料で新しい部品を使った回路が作れる「EasyEDA」というオンラインソフトと、日本語での導入チュートリアルを見つけました。
部品ライブラリに PY32F002A あり、基板レイアウトの練習がてら、オリジナル基板の発注までを一気通貫で体験してみました。

### ⚙ 回路図 (Circuit Schematic)
<p align="center">
  <img width="80%" alt="orgel_SW_F002A_8_SPI_BTL" src="https://github.com/user-attachments/assets/f4b52c9b-e98b-46b3-a06c-2231d3a564a9" />
  <br>
  <em>▲ orgel_SW_F002A_8_SPI_BTL 回路図</em>
  <br>
  <br>
  <br>
  <img width="80%" alt="orgel_SW_F002A_16_SPI_BTL" src="https://github.com/user-attachments/assets/2b6297bf-c67f-4cf6-bfb0-336272bf5db9" />
  <br>
  <em>▲ orgel_SW_F002A_16_SPI_BTL 回路図</em>
</p>

<br>

### 🗺 基板レイアウト (PCB Layout)

<p align="center">
<!-- 表面と裏面の画像を横に並べたい場合は、2つのimgタグを連続して書きます -->
  <img width="45%" alt="orgel_SW_F002A_8_SPI_BTL" src="https://github.com/user-attachments/assets/51662417-930e-4c1d-a145-3e11297f635b" />
  <br>
  <em>▲ 基板レイアウト表面（上：回路図再掲 / 下：EasyEDA画面）</em>
  <br>
  <br>
  <img width="45%" alt="orgel_SW_F002A_8_SPI_BTL_pcb" src="https://github.com/user-attachments/assets/6e5f7650-347d-4d38-87f0-7cfed2f631b8" />
  <br>
  <em>▲ 基板レイアウト（表面の3Dイメージ / 裏面はメッシュGND仕様）</em>
  <br>
  <br>
  <br>
  <img width="45%" alt="orgel_SW_F002A_SPI_BTL (1)" src="https://github.com/user-attachments/assets/151deb8a-4264-4ce6-8028-1f8dd95e29bd" />
  <br>
  <em>▲ 基板レイアウト表面（上：EasyEDA画面 / 下：3Dイメージ）</em>
  <br>
  <br>
  <img width="45%" alt="orgel_SW_F002A_SPI_BTL (2)" src="https://github.com/user-attachments/assets/527f9a70-e8cb-4f99-a5fe-d9dca012421a" />
  <br>
  <em>▲ 基板レイアウト裏面（メッシュGNDノイズ対策仕様）</em>
  <br>
</p>

### 💡 プロトタイプで面実装（SMD）の練習
1. **手はんだ付けの練習**: 表面実装IC（PY32等）のはんだ付けには、フラックスを活用するのがコツです。
2. **CVDチューニング**: プロジェクトのメインソースでタッチセンスの微調整が可能。
  
<p align="center">
  <img width="45%" alt="260929_JLCPCB" src="https://github.com/user-attachments/assets/3d0b39b9-d29f-4b9b-ba12-a16e288c34e2" />
</p>




---

## 🤝 次世代のエンジニアの皆様へ（お力添えのお願い）

このプロジェクトをご覧いただき、ありがとうございます。管理人の ToyDr-W（渡辺）です。
私はおもちゃを直したいという情熱や、諸先輩方の素晴らしい回路・コードを自分なりにカスタマイズする楽しさに惹かれて活動していますが、実は事務畑一筋で生きてきたため、現代のITコミュニティにおける「スマートなファイル管理」や「オープンな開発環境（PlatformIOなど）への最適化」といった最新のセオリーには詳しくありません。
現在のリポジトリは、手元にあるソースコードや階層構造をそのまま登録した状態です。もしよろしければ、皆様が普段使われている「Gitの整理術」や「モダンなビルド環境の知識」を、このプロジェクトを未来へ繋ぐために少しだけお分けいただけないでしょうか。

### 📁 例えば、以下のようなアドバイスや実務を歓迎します

• リポジトリのクリーンアップ：ビルド時の一時ファイルを除外する .gitignore の適切な設定など
• モダンな環境へのコンバート：VSCode等で誰もが一発でビルドできるようにするための環境構築の提案
• コードの見通し改善：他のドクターが曲の差し替えやピンアサインをより簡単に行えるような、フォルダ配置や構成のリファクタリング提案

### 📬 参加方法

高度な技術論で私からお返しすることは難しいかもしれませんが、皆様からいただいたご提案（プルリクエストやIssue）は、責任を持って丁寧・誠実に確認し、承認（マージ）させていただきます。
世代を超えて、この小さな電子オルゴールの技術を次の時代へ、そして未来の子供たちへ残すため、バックアップメンバーとして力を貸していただける方をお待ちしております。どうぞよろしくお願いいたします。

---

## 🔄 改訂履歴 (Change Log)

<details>
<summary>クリックして詳細を展開 / Click to view details</summary>

### 📄 本リポジトリの更新情報
- **2026/10/14**: v1.0.0 （GitHub開始時、安定版） 2026/9/2 ＩＭＡ－ＡＤＰＣＭをサポート

</details>

---

## 📄 参考文献・リンク
*※外部サイトは Ctrl（MacはCmd）キーを押しながらクリックすると別タブで開けます。*

- **開発者ブログ**: [PUYA電子オルゴールVer1_4 (ADPCMをサポート) - 名張市つつじが丘おもちゃ病院 ↗](https://tutujith.blog.fc2.com/blog-entry-1077.html)
- **解説ブログ**: [おもちゃ修理「電子カルテ」（ToyDr.わたなべ個人ブログ） ↗](https://blog.canpan.info/charts/archive/423)
- **開発環境・基板設計ツール**: MounRiverStudio v1.92 / EasyEDA STD / JLCPCB
