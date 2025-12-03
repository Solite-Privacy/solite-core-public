# 🛡️ Solite Open Core: The Privacy-First Web Infrastructure

![License: MIT](https://img.shields.io/badge/License-MIT-green.svg) ![Privacy: 100%](https://img.shields.io/badge/Privacy-100%25-blue.svg) ![Architecture: Client--Side](https://img.shields.io/badge/Architecture-Client--Side-orange.svg) ![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-brightgreen.svg)

**Solite** is a sovereign, client-side utility suite designed to replace cloud-dependent tools. Unlike traditional web apps that upload your files to a server, Solite processes everything locally on your device using **WebAssembly (WASM)** and vanilla JavaScript.

This repository contains the **Open Core** logic that powers [Solite.in](https://solite.in)—the live platform hosting 150+ privacy-focused tools for developers, freelancers, and enterprises.

---

## 🚀 Why Solite? (The "Zero-Knowledge" Architecture)

We believe the cloud is broken. You shouldn't have to upload a passport scan to a remote server just to resize it. Solite restores data sovereignty through a strict **Offline-First** architecture:

* **🔒 100% Client-Side:** Your data never leaves your browser. Logic runs in your local memory.
* **✈️ Offline Capable:** Built as a Progressive Web App (PWA). Works in subways, flights, and air-gapped environments.
* **🏥 GDPR & HIPAA Compliant:** Since we process no data, we store no data. Perfect for regulated industries (Finance, Defense, Healthcare).

---

## 🛠️ Featured Modules in this Repo

We have open-sourced the core algorithms for our most popular utilities to ensure transparency and auditability. These modules are available for review to prove our "No-Server" promise.

| Tool | Description | Source Code | Live Demo |
| :--- | :--- | :---: | :---: |
| **Color Picker** | Extract colors from images locally using Canvas API. | [View Code](./image-color-picker.html) | [Live Demo](https://solite.in/image-color-picker.html) |
| **UUID Generator** | Generate v4 UUIDs cryptographically (CSPRNG). | [View Code](./uuid-generator.html) | [Live Demo](https://solite.in/uuid-generator.html) |
| **Base64 Encoder** | Encode/Decode text and files instantly in-browser. | [View Code](./base64-encoder-decoder.html) | [Live Demo](https://solite.in/base64-encoder-decoder.html) |
| **Password Strength** | Entropy analysis (NIST standards) without transit. | [View Code](./password-strength-checker.html) | [Live Demo](https://solite.in/password-strength-checker.html) |
| **Unit Converter** | Fast, offline-ready unit conversions (Metric/Imperial). | [View Code](./unit-converter.html) | [Live Demo](https://solite.in/unit-converter.html) |

> *Note: These are the standalone core modules. For the full suite of 150+ tools including PDF editors and Image compressors, visit the main platform.*

---

## 🔗 The Solite Ecosystem

* **Main Platform:** [Solite.in](https://solite.in) (150+ Tools)
* **Enterprise Edition:** [Solite for Business](https://solite.in/enterprise) (Self-Hosted Docker Containers for Intranets)
* **Status:** [Uptime & System Status](https://solite.in)

---

## 🔒 Security Philosophy

1.  **Zero Data Transit:** No data is ever sent to a server. We do not have a database for user files.
2.  **Local Execution:** All logic runs in your browser's V8 engine or WebAssembly modules.
3.  **No Trackers:** This core code is free of analytics or tracking scripts.



[Image of browser-based client-side architecture diagram]


---

## 🤝 Contributing & License

We are building the **Parallel Internet**—a web that works without the cloud.

* **Audit our code:** Check the logic in this repo to verify our architecture.
* **License:** This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

### Support the Mission
If you believe in a private, offline-capable web, please support us:

<div align="center">
  <h3>⭐️ Star this Repo to support Privacy ⭐️</h3>
</div>
