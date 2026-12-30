# Allan Bisonga

Calvin University ECE student, CS minor, embedded ML focus.

I build data pipelines, small backend/tooling systems, and evaluation harnesses with an emphasis on honest baselines, reproducible tests, and removing unsupported claims.

## Shipped / Public Projects (Verified Only)

- **[kenya-price-forecaster-v2](https://github.com/AllanOnyonka-ltsm/kenya-price-forecaster-v2)** — Next-month Kenyan crop price forecasting API and static demo ([live demo](https://allanbisonga.me/kenya-price-forecaster-v2/)). Six ML variants failed to beat the `naive_last` baseline over 1,508 walk-forward predictions, so the naive baseline is served. Latest backtest (`champion.json`): 2,021 forecasts over 60 months, 9.7% median / 15.6% mean absolute error. Caveat: static November 2026 snapshot covers 35 of 342 series across 177 markets (28 of 35 ranges stale per review).
- **[AI-Obsidian-Flow](https://github.com/AllanOnyonka-ltsm/AI-Obsidian-Flow)** — Utility and MCP server turning ChatGPT and Claude chat exports into linked Obsidian markdown notes.
- **[datasprint-finaccess-2024](https://github.com/AllanOnyonka-ltsm/datasprint-finaccess-2024)** — Archived DataPals team hackathon submission on FinAccess 2024 data. Honest framing: ~0.49 F1 clean baseline (retrospective single-wave survey; clean-room rerun untested).
- **[kenya-economic-graph](https://github.com/AllanOnyonka-ltsm/kenya-economic-graph)** — Knowledge graph prototype of 20 Kenyan economic entities. Earlier synthetic-price accuracy scores were withdrawn after review; pivoting to sourced ownership links.
- **[wildfire-firms-watch](https://github.com/AllanOnyonka-ltsm/wildfire-firms-watch)** — NASA FIRMS hotspot watcher (`rev-b/firms_watch.py`) with SQLite tracking and tests. Unvalidated classifier path is not pitched as a decision tool.

## Currently Building (In Progress)

All items below are in progress and are NOT claimed as shipped results or resume metrics yet:

- **ts-cloud-starter** (In Progress, scaffold only) — TypeScript fullstack, SQL migrations, CI, and zero-cost AWS Terraform IaC scaffold.
- **ros2-watchdog-sim** (In Progress, scaffold only) — Modern C++17 deterministic lab watchdog state machine with optional ROS2 (`rclcpp`) wrapper and Docker setup.
- **onnx-int8-benchmark** (In Progress, scaffold only) — Respiratory-sound ONNX INT8 latency/accuracy harness with SQLite eval ledger (clinical asthma diagnosis claims blocked; zero numbers published).
- **esp32-sensor-node** (In Progress, scaffold only) — Simulation-first ESP32 RTOS sensor node with embedded C11 CRC-16 ring-buffer storage module.
- **plc-hmi-sim** (In Progress, scaffold only) — Simulation-first IEC 61131-3 tank-interlock scan-cycle evaluator and plain HTML HMI template.
- **[smart-phage-greenhouse](https://github.com/AllanOnyonka-ltsm/smart-phage-greenhouse)** (In Progress, design/planning docs only, firmware pending) — Benchtop soil-monitoring greenhouse documentation and BOM for college phage discovery work.
- **Controls in progress:** gimbal PID controller, phage watchdog, plotter donor mechanism.

## Skills

### Proven (In Public Repos)

- Python (pandas, scikit-learn, FastAPI, Flask, stdlib `unittest`, `sqlite3`)
- Data/ML pipelines, walk-forward backtesting, and baseline evaluation
- Forecasting and honest error reporting
- C/C++ (FTXUI desktop/terminal UI)
- React / Vite, Git, GitHub Actions, Linux configuration, MCP server development

### Building / Learning (Not Yet Claimed as Shipped)

- Embedded firmware (STM32/ESP32 SPI, I2C, UART, FreeRTOS debugging)
- ONNX INT8 quantization and latency/accuracy optimization
- ROS2 (`rclcpp`, `colcon`) and Docker robotics simulation
- Terraform / AWS cloud IaC and CI/CD security hardening
- PLC / HMI (IEC 61131-3 Structured Text, Modbus/TCP)
- Storage, OS internals, and assembly inspection
- Controls (PID tuning, watchdog interlocks)

## Contact and Links

- Website: https://allanbisonga.me (live GitHub Pages site; root `index.html` not built yet, hosts `kenya-price-forecaster-v2` demo)
- GitHub: https://github.com/AllanOnyonka-ltsm
