<p align="right">
  <strong>日本語</strong> ·
  <a href="./README.en.md">English</a> ·
  <a href="./README.zh-CN.md">简体中文</a> ·
  <a href="./README.ko.md">한국어</a> ·
  <a href="./README.ru.md">Русский</a>
</p>

<p align="center">
  <img src="./assets/profile-hero.svg" alt="AZSOFT.JP — Systems Engineer / Independent Builder" width="100%">
</p>

<p align="center">
  <strong>変わったアイデアを、実際に動くシステムへ。</strong><br>
  <sub>AIシステム、メディア処理、デバイス連携、自動化の境界を作っています。</sub>
</p>

<p align="center">
  <a href="https://azsoft.jp">Website</a> ·
  <a href="https://github.com/Azsoft-jp?tab=repositories">Repositories</a>
</p>

## About

インフラ運用を本業にしながら、ブラウザ、デバイス、メディア、AIの境界にある仕組みを個人開発しています。

アイデアをデモで終わらせず、実装、性能、安全性、観測、障害時の縮退や復旧まで含めて、実際に使える形へ落とし込むことを重視しています。

| 領域 | 主な関心 |
| --- | --- |
| **AI Systems** | 状態認識、人格・記憶、音声生成、オーケストレーション |
| **Browser & Devices** | Web Bluetooth、光学通信、ローカルファーストなデバイス連携 |
| **Media & Audio** | 楽曲解析、Web Audio、WebCodecs、リアルタイム処理 |
| **Operations** | 自動化、可観測性、再現性、障害復旧、ドキュメント整合性 |

## Selected Work

| Project | What it does | Status |
| --- | --- | --- |
| **[DeckGhost](https://github.com/Azsoft-jp/DeckGhost-public)** | 楽曲解析と技法知識ベースから、選曲、CUE、トランジション、EQ、フェーダー、FXの演奏計画を生成・実行するブラウザベースのアルゴリズムDJエンジン。 | `PUBLIC` `ACTIVE` |
| **[MCard-StarterKit](https://github.com/Azsoft-jp/MCard-StarterKit)** | メディア変換、フレーム生成、BLE転送、再送制御、エミュレーションを統合した、電子バッジ型デバイス向けのローカルファースト実験基盤。 | `PUBLIC` `ACTIVE` |
| **[ColorGrid-Tx](https://github.com/Azsoft-jp/ColorGrid-Tx)** | ディスプレイとカメラを使い、適応的画像認識、誤り訂正、欠落検出、双方向再送を行う光学式データ転送プロトコル。 | `PUBLIC` `EXPERIMENTAL` |
| **[WaveformGen](https://github.com/Azsoft-jp/WF-GEN)** | 画像と音声から、波形アニメーション付きMP4をブラウザ内で生成する5言語対応ツール。WebCodecsとWeb Workerで処理を完結。 | `PUBLIC` `STABLE` |
| **[anticat](https://github.com/Azsoft-jp/anticat)** | 単語、真偽値、数値、論理、順序を「反対側」へ変換する、決定論的なRust製Unixフィルター。 | `PUBLIC` `LAB` |

## Private R&D

### Project Janus

ゲーム状態分析、人格・記憶、音声生成、配信制御を接続するAI実況・配信基盤を開発しています。

公開コードの展示ではなく、複数の知覚・判断・発話・操作系を、安全境界と監査可能性を保ちながら統合するための個人研究です。

`PRIVATE` `ACTIVE DEVELOPMENT`

## Engineering Principles

> **Evidence before assertion.** 断定より先に、証拠と鮮度を確認する。
>
> **Useful before flashy.** 見栄えより先に、使えることを証明する。
>
> **Design includes operations.** 実装だけでなく、観測、縮退、復旧、更新まで設計する。

## Toolbox

`TypeScript` · `Node.js` · `React` · `Python` · `Rust` · `Web Audio` · `WebCodecs` · `WebGL` · `Web Bluetooth` · `Cloudflare` · `Docker` · `Linux`

---

<sub>この `README.md` が正本です。翻訳版は日本語版の内容を追随します。</sub>
