# ギミレ・スディップ

🇬🇧 [English](https://github.com/ghimiresdp/ghimiresdp/blob/main/README.md) | 🇳🇵 [नेपाली](https://github.com/ghimiresdp/ghimiresdp/blob/main/README.ne.md) | 🇯🇵 **日本語**

_Sudip Ghimire_ | _सुदिप घिमिरे_

![カバー写真](res/cover.jpg)

---

- 電子工学と IoT のバックグラウンドを持つソフトウェアエンジニアです。
- バックエンド、リアルタイム Web システム、ブロックチェーンアプリケーション、Rust 製のコマンドラインツールを開発しています。
- アプリだけでなく、ツールを作ることも好きです。特に状態管理、同期、正確さ、パフォーマンスに関心があります。

## 🛠️ 主な技術と分野

### 🚀 システムと並行処理

![Rustlang](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)

- **注力分野:** `Tokio` を使った非同期 Rust、コマンドラインツールの開発と配布。

### 🌐 バックエンドと分散インフラ

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

- **注力分野:** REST・GraphQL API、マイクロサービス、WebSocket によるリアルタイムコラボレーション。

### ⛓️ ブロックチェーンと Web3

![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white)
![Ethereum](https://img.shields.io/badge/Ethereum-3C3C3D?style=flat-square&logo=ethereum&logoColor=white)
![Optimism](https://img.shields.io/badge/Optimism-FF0420?style=flat-square&logo=optimism&logoColor=white)

- **注力分野:** `Hardhat` を使った `Solidity` スマートコントラクト（ERC-20、ERC-721）の実装・テスト・デプロイ、Web アプリとの連携、NFT によるデジタル証明書の開発。

### 🔌 組み込みシステムと IoT

![ESP](https://img.shields.io/badge/Espressif-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=flat-square&logo=raspberry-pi&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=flat-square&logo=arduino&logoColor=white)

- **注力分野:** ファームウェア開発、ハードウェアとソフトウェアの連携、シリアル通信インターフェース（`UART`、`SPI`、`I2C`）、センサーアレイの統合。

### ⚙️ クラウドインフラと DevOps

![AWS](https://img.shields.io/badge/Amazon_AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=white)
![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=google-cloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)

- **AWS:** サーバーレス関数（`Lambda`）、コンテナ（`ECS`）、仮想マシン（`EC2`）、通知（`SNS`）、メール（`SES`）。
- **GCP:** Google Cloud の基本的な利用経験。
- **CI/CD:** GitHub Actions と CircleCI によるパッケージのビルド、テスト、リリース。
- **監視:** Datadog でのログとメトリクスの管理。
- **コンテナ:** Docker によるサービスのコンテナ化と Linux 上での運用。

## 📂 プロジェクト

### 🚀 システムツール

#### 🦀 [furl-cli](https://github.com/ghimiresdp/furl-cli)

**_マルチスレッド対応の非同期ファイルダウンローダー_**

- **主な技術:** `Rust` | `Tokio` | `Reqwest` | `Indicatif`
- **構成:** ライブラリクレート（`furl-core`）と、それを利用する CLI。大きなファイルを範囲（デフォルトで最大 10MB）に分割し、固定サイズのワーカープールで複数を同時にダウンロードします。
- **状況:** 継続的にメンテナンス中。Crates.io と WinGet で公開しています。

#### 🎛️ [tunecraft](https://github.com/ghimiresdp/tunecraft)

**_CLI と TUI を備えた、安全で元に戻せる Linux チューニング_**

- **主な技術:** `Rust` | `Ratatui` | `Clap` | `systemd` | `sysctl` | `zram`
- **構成:** `core`、`tui`、`cli` の各クレートに分割。チューニングモジュールはシステムを読み取り、必要な変更を返すだけです。そのため、すべての変更を diff で事前に確認し、スナップショットを取って適用し、一度の操作で元に戻せます。
- **状況:** 活発に開発中。現在は systemd を採用したディストリビューションのメモリ設定と zram に対応。Crates.io のほか、x86_64 と arm64 向けの静的バイナリでも公開しています。

---

### ⛓️ ブロックチェーン

#### 🎓 Learn To Earn（[コントラクト](https://github.com/henkaku-center/cit-coin-contract)、[Web アプリ](https://github.com/henkaku-center/cit-coin-ui)）

**_トークン報酬と NFT を備えた分散型学習アプリ_**

- **主な技術:** `Solidity` | `Hardhat` | `Next.js` | `ethers` | `wagmi`
- **役割:** 設計、開発、デプロイを主導し、両リポジトリで最も多くコントリビュート。千葉工業大学の変革センター（Henkaku Center）向けに開発しました。
- **状況:** 最初は Polygon に、第 2 期は Optimism にデプロイ。

---

### 📚 学習リソース

#### ⚔️ [rust-raid](https://github.com/ghimiresdp/rust-raid)

**_Rust のアルゴリズム、デザインパターン、並行処理のサンプル集_**

- **主な技術:** `Rust` | `Tokio`
- **目的:** Rust 学習者向けの実行可能なサンプル集。データ構造とアルゴリズム、デザインパターン、スマートポインタ、マクロ、`unsafe`、非同期タスク、スレッドに加え、小さなデモプロジェクトも含みます。
- **状況:** 安定。ときどき内容を追加しています。

#### 🐍 [python-perks](https://github.com/ghimiresdp/python-perks)

**_Python 講座のノート、サンプル、演習_**

- **主な技術:** `Python` | `unittest` | `pytest`
- **目的:** 基礎から OOP、デコレータ、型ヒント、テストまでを扱うノートとクイズ。代表的なアルゴリズム、データ構造、デザインパターンも収録しています。
- **状況:** 安定。ときどき内容を追加しています。
