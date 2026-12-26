# Sudip Ghimire

🇳🇵 _सुदिप घिमिरे_ | 🇯🇵 _ギミレ・スディップ_

![Cover Photo](res/cover.jpg)

---

- I'm a Systems engineer operating below the standard abstraction layers.
- With roots in hardware, electronics, and IoT, I specialize in building
  concurrent backends, distributed architectures, and custom systems tooling.
- I enjoy building tools, not just apps — state, sync, correctness, and
  performance

## Tools I use

## 🛠️ Core Stack & Domains

### 🚀 Systems & Concurrency

![Rustlang](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)

- **Focus:** Asynchronous runtimes (`Tokio`), custom CLI tool distribution, memory safety without garbage collection, and raw resource optimization.

### 🌐 Backend & Distributed Infrastructure

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

- **Focus:** High-throughput polyglot microservices, multi-tenant database synchronization, and real-time state orchestration via WebSockets.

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

- **AWS Ecosystem:** Production experience orchestrating container clusters (`ECS`), event-driven serverless computing (`Lambda`), elastic resources (`EC2`), decoupled notification queues (`SNS`), and scalable messaging components (`SES`).
- **GCP Infrastructure:** Practical insights into managed cloud environments, storage abstractions, and foundational computing pipelines.
- **CI/CD & Automation:** Building, testing, and distributing packages via automated execution tracks using both **GitHub Actions** and enterprise-grade **CircleCI** matrices.
- **Observability & Health:** Implementing log aggregation, synthetic monitoring, performance telemetry tracing, and live system metrics inside **Datadog**.
- **Orchestration & Env:** Containerizing cross-language microservices with Docker and maintaining deterministic Linux host runtime configurations.

## 📂 Core Implementations & Reference Libraries

### 🚀 Featured Systems Tooling

#### 🦀 [furl-cli](https://github.com/ghimiresdp/furl-cli)

*High-Performance Multithreaded Async Download Engine_

- **Core Stack:** `Rust` | `Tokio` | `Reqwest` | `Indicatif`
- **Architecture:** Implements a decoupled library-and-binary crate ecosystem. Features an asynchronous chunk-splitting execution loop restricted to a strict 10MB maximum chunk buffer to optimize OS network interfaces and memory consumption.
- **Status:** Fully Functional / Active Maintenance. Distributed natively via Crates.io and WinGet.

#### 🎛️ [tunecraft](https://github.com/ghimiresdp/tunecraft)

**_Linux System Tuning from One Place, with a CLI and TUI_**

- **Core Stack:** `Rust` | `Ratatui` | `Clap` | `systemd` | `sysctl` | `zram`
- **Architecture:** Splits into `core`, `tui`, and `cli` crates. Tuning modules only read the system and return the changes they want, so every change can be previewed as a diff, applied with a snapshot, and reverted in one step.
- **Status:** Active Development. Covers memory settings and zram on systemd distros today. Distributed via Crates.io and static binaries for x86_64 and arm64.

---

### 📚 Structural & Educational References

#### ⚔️ [rust-raid](https://github.com/ghimiresdp/rust-raid)

**_Idiomatic Rust Design Patterns & Concurrency Sandbox_**

- **Core Stack:** `Rust` (Async/Await, Multithreading, Unsafe Sandbox)
- **Purpose:** A structured open-source reference mapping out complex language paradigms. Focuses on safe memory management without a Garbage Collector, dynamic dispatch traits, explicit type-system constraints, and manual multi-threaded worker configurations (`std::thread`, `Futures`).
- **Status:** Curated Patterns Archive (Stable implementations with occasional additions).

#### 🐍 [python-perks](https://github.com/ghimiresdp/python-perks)

**_Advanced Python Optimization & Design Patterns_**

- **Core Stack:** `Python` (Advanced Metaprogramming, Multiprocessing, Asyncio)
- **Purpose:** A comprehensive code repository illustrating clean software design principles in Python. Features deep dives into custom context managers, decorator architectures, memory-optimized generator loops, and high-performance concurrent scheduling.
- **Status:** Curated Patterns Archive (Stable implementations with occasional additions).
