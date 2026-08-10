# Hi, I'm William Mar 👋

Electrical & Computer Engineering student at **The University of Texas at Austin**, building software end-to-end across the stack — **low-latency C++ systems, safety-critical embedded firmware (Zephyr RTOS), full-stack web apps, applied ML, LLM-powered services, and even formally-verified hardware (SystemVerilog)**. I like shipping things that actually run: most of my projects have a live demo or a green CI badge, not just a README.

🎯 **Seeking Software Engineering internships for Fall 2026 & Spring 2027.**
📍 Austin, TX

---

### 🛠️ Tech I work with

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-FA7343?logo=swift&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=black)
![Zephyr RTOS](https://img.shields.io/badge/Zephyr%20RTOS-7929D5?logo=zephyrproject&logoColor=white)
![Embedded](https://img.shields.io/badge/Embedded%20%2F%20ARM%20Cortex--M-555)
![SystemVerilog](https://img.shields.io/badge/SystemVerilog-orange)

![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-0071e3?logo=swift&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)

---

### 🚀 Featured projects

Each of these ships with tests and CI; two have live demos you can click right now.

| Project | What it is | Built with |
| --- | --- | --- |
| **[governor](https://github.com/billdmar/governor)** · [![ci](https://github.com/billdmar/governor/actions/workflows/ci.yml/badge.svg)](https://github.com/billdmar/governor/actions/workflows/ci.yml) | Production-style **Zephyr RTOS** telemetry-and-control node, verified like safety-critical software: HAL-abstracted sensor drivers, a 100 Hz PID loop, a CRC-framed reliable UART link (ARQ + dedup), and an explicit `INIT→RUN→DEGRADED→SAFE_STOP` safety state machine. Proven with a **16-scenario fault-injection matrix** (required safe-state outcomes + deterministic replays), **178.8M-run libFuzzer+ASan** on the parser with zero findings, property tests, **98% coverage**, zero post-init allocation, and **CI on simulated hardware** (QEMU + Renode STM32). Emulated timing honestly labeled. | Zephyr · C · Renode · QEMU · libFuzzer · Python |
| **[nanobook](https://github.com/billdmar/nanobook)** | C++20 NASDAQ TotalView-ITCH 5.0 limit order book + price-time matching engine, engineered like HFT infra: a **zero-allocation hot path** (proven by a counting-allocator test), **O(1) top-of-book** via an occupancy bitmap, and a lock-free symbol-sharded pipeline — verified against a `std::map` oracle over millions of messages, 67.7M-execution fuzzing, ASan/UBSan/TSan, **~99% coverage**, and a real 268M-message trading day. | C++20 · CMake · GoogleTest · libFuzzer |
| **[Aquify ATX](https://github.com/billdmar/aquify-atx)** · [🌐 live](https://aquify-atx.vercel.app) | Full-stack map of 30+ Austin water fountains with Firebase auth, community reviews, and a climate-driven hydration recommendation engine using live weather. **150 tests, CI green.** | React · Vite · Firebase · Leaflet |
| **[Travel AI](https://github.com/billdmar/travel-ai-tai)** · [🌐 live](https://travel-ai-tai.onrender.com) | LLM travel-itinerary generator: async REST API with a preference→prompt recommendation engine, response caching, rate limiting, and a multi-step React UI. | FastAPI · React · OpenAI · Docker |
| **[ASL Sign-Language CNN](https://github.com/billdmar/asl-cnn-classifier)** | Real-time American Sign Language recognition across 29 classes — PyTorch CNN + MobileNetV2, OpenCV live-camera inference, and latency benchmarking. **94% test coverage.** | PyTorch · OpenCV · Python |
| **[Edutok](https://github.com/billdmar/Edutok)** | TikTok-style AI learning feed: Gemini-generated flashcards with spaced repetition, gamification, and a never-empty resilience guarantee. **74 tests, 0 lint warnings, @Observable, CI.** | SwiftUI · Gemini · Firebase · Observation |
| **[SystemVerilog FIFO Verification Suite](https://github.com/billdmar/fifo-verification-suite)** | Sync, async (dual-clock CDC) & AXI4-Stream FIFOs **formally proven** with SymbiYosys (BMC + k-induction + liveness), Verilator-simulated to 100% coverage closure, and FPGA-characterized on ECP5 + iCE40. | SystemVerilog · SVA · SymbiYosys · Verilator · Yosys/nextpnr |

<details>
<summary><strong>More projects (iOS / Swift)</strong></summary>

| Project | What it is | Built with |
| --- | --- | --- |
| **[SafeWalk](https://github.com/billdmar/SafeWalk)** | An AI safety companion that checks in on you while you walk alone at night and escalates to emergency contacts if you stop responding. | SwiftUI · Gemini · Core Location · MapKit |
| **[PomodoroTimer](https://github.com/billdmar/PomodoroTimer)** | A polished Pomodoro focus-timer with customizable sessions, a focus-mode lock, stats, and a Firebase leaderboard. | SwiftUI · Firebase |

</details>

---

### 📊 GitHub stats

![William's GitHub stats](https://github-readme-stats.vercel.app/api?username=billdmar&show_icons=true&hide_border=true&theme=default)
![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=billdmar&layout=compact&hide_border=true&theme=default)

---

### 📫 Get in touch

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/williamdmar/)
[![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:billdmar@gmail.com)
