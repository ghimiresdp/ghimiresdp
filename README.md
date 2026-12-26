# Sudip Ghimire

🇬🇧 **English** | 🇳🇵 [नेपाली](https://github.com/ghimiresdp/ghimiresdp/blob/main/README.ne.md) | 🇯🇵 [日本語](https://github.com/ghimiresdp/ghimiresdp/blob/main/README.ja.md)

🇳🇵 _सुदिप घिमिरे_ | 🇯🇵 _ギミレ・スディップ_

![Cover Photo](res/cover.jpg)

---

- I'm a software engineer with a background in electronics and IoT.
- I build backends, real-time web systems, blockchain applications, and Rust
  command-line tools.
- I enjoy building tools, not just apps — state, sync, correctness, and
  performance

## 🛠️ Core Stack & Domains

### 🚀 Systems & Concurrency

![Rustlang](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)

- **Focus:** Async Rust with `Tokio`, and building and distributing command-line tools.

### 🌐 Backend & Distributed Infrastructure

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

- **Focus:** REST and GraphQL APIs, microservices, and real-time collaboration over WebSockets.

### ⛓️ Blockchain & Web3

![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white)
![Ethereum](https://img.shields.io/badge/Ethereum-3C3C3D?style=flat-square&logo=ethereum&logoColor=white)
![Optimism](https://img.shields.io/badge/Optimism-FF0420?style=flat-square&logo=optimism&logoColor=white)

- **Focus:** Writing, testing, and deploying `Solidity` smart contracts (ERC-20 and ERC-721) with `Hardhat`, connecting them to web apps, and building digital credentials as NFTs.

### 🔌 Embedded Systems & IoT

![ESP](https://img.shields.io/badge/Espressif-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=flat-square&logo=raspberry-pi&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=flat-square&logo=arduino&logoColor=white)

- **Focus:** Firmware development, hardware-to-software bridging, serial communication interfaces (`UART`, `SPI`, `I2C`), and sensor array integration.

### ⚙️ Cloud Infrastructure & DevOps

![AWS](https://img.shields.io/badge/Amazon_AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=white)
![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=google-cloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)

- **AWS:** Serverless functions (`Lambda`), containers (`ECS`), virtual machines (`EC2`), notifications (`SNS`), and email (`SES`).
- **GCP:** Working familiarity with Google Cloud.
- **CI/CD:** Building, testing, and releasing packages with GitHub Actions and CircleCI.
- **Monitoring:** Logs and metrics in Datadog.
- **Containers:** Packaging services with Docker and running them on Linux.

## 📂 Projects

### 🚀 Systems Tools

#### 🦀 [furl-cli](https://github.com/ghimiresdp/furl-cli)

**_Multithreaded Async File Downloader_**

- **Core Stack:** `Rust` | `Tokio` | `Reqwest` | `Indicatif`
- **Architecture:** A library crate (`furl-core`) with a CLI built on top. Splits large files into ranges, 10MB at most by default, and downloads several at once with a fixed-size worker pool.
- **Status:** Actively maintained. Available from Crates.io and WinGet.

#### 🎛️ [tunecraft](https://github.com/ghimiresdp/tunecraft)

**_Safe, Reversible Linux Tuning, with a CLI and TUI_**

- **Core Stack:** `Rust` | `Ratatui` | `Clap` | `systemd` | `sysctl` | `zram`
- **Architecture:** Splits into `core`, `tui`, and `cli` crates. Tuning modules only read the system and return the changes they want, so every change can be previewed as a diff, applied with a snapshot, and reverted in one step.
- **Status:** In active development. Covers memory settings and zram on systemd distros today. Available from Crates.io and as static binaries for x86_64 and arm64.

---

### ⛓️ Blockchain

#### 🎓 Learn To Earn ([contracts](https://github.com/henkaku-center/cit-coin-contract), [web app](https://github.com/henkaku-center/cit-coin-ui))

**_Decentralized Learning App with Token Rewards and NFTs_**

- **Core Stack:** `Solidity` | `Hardhat` | `Next.js` | `ethers` | `wagmi`
- **Role:** Led the design, development, and deployment, and top contributor to both repositories. Built for the Henkaku Center at Chiba Institute of Technology.
- **Status:** First deployed to Polygon, then to Optimism for the second iteration.

---

### 📚 Learning Resources

#### ⚔️ [rust-raid](https://github.com/ghimiresdp/rust-raid)

**_Rust Algorithms, Design Patterns, and Concurrency Examples_**

- **Core Stack:** `Rust` | `Tokio`
- **Purpose:** Runnable examples for Rust learners: data structures and algorithms, design patterns, smart pointers, macros, `unsafe`, async tasks, and threads, plus a few small demo projects.
- **Status:** Stable, with occasional additions.

#### 🐍 [python-perks](https://github.com/ghimiresdp/python-perks)

**_Python Course Notes, Examples, and Exercises_**

- **Core Stack:** `Python` | `unittest` | `pytest`
- **Purpose:** Notes and quizzes that go from the basics to OOP, decorators, type hints, and testing, along with common algorithms, data structures, and design patterns.
- **Status:** Stable, with occasional additions.
