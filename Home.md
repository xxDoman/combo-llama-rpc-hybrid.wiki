
---

# 🚀 LianLi Hybrid Cluster: RTX 4070 + MI50 + Intel RPC Module

A proprietary hybrid cluster project for hosting Large Language Models (LLM), optimized for stability during extremely large context windows on the **"LianLi - Compile Test Maker Machine"** host.

## 🧠 1. Intel RPC Module: Satellite Memory Expansion & Stability

The [`xxdoman/llama-rpc-intel`](https://www.google.com/search?q=%5Bhttps://hub.docker.com/r/xxdoman/llama-rpc-intel%5D(https://hub.docker.com/r/xxdoman/llama-rpc-intel)) module is the core element managing the host's resources.

* **Hybrid Memory**: Utilizes **31.2 GiB of physical RAM** as a unified VRAM expansion for the cluster.
* **"No-Crash" Architecture**: Eliminates Out-Of-Memory (OOM) errors by offloading model data and KV Cache when the 12 GB VRAM of the NVIDIA card and 32 GB VRAM of the AMD MI50 are saturated.
* **Network Performance**: Handles a stable RPC data flow of **~39.40 MB/s** at idle and up to **765 MB/s** during intensive binary tensor exchange.
* **CPU Management**: The i5-12400F processor (4.00 GHz) manages RPC logic with a power draw of only **25.3 W** under load and a record-low **3.08 W** at idle.

---

## 📊 2. Performance Test Results (Benchmark: Qwen3-30B)

Full trace of the context window traversal for the **Qwen3-VL-30B-A3B-Instruct-Q5_K_M.gguf** model.

| Test Phase | Context | Generated Tokens | Speed (Tokens/s) | Status |
| --- | --- | --- | --- | --- |
| **Start** | **1%** | 353 | **50.13 tok/s** | Stable |
| **Work** | **28%** | 9,140 | **32.31 tok/s** | High Performance |
| **Mid-point** | **63%** | 16,099 | **25.34 tok/s** | VRAM Saturated |
| **End Phase** | **85%** | 23,228 | **22.49 tok/s** | Intel RPC Active |
| **Limit** | **88%** | **24,253** | **22.13 tok/s** | **"No-Crash" Success** |

* **Test Duration**: Generating 24,253 tokens took **1096.04 s**.
* **Stability**: At 88% context, the system maintains generation fluidity due to RAM offloading.

---

## ⚡ 3. Diagnostic Specification: `monitor.sh`

The monitoring script requires root privileges (`sudo ./monitor.sh`) to read joule data from the `intel-rapl` interface.

* **CPU Power Consumption**:
* Idle: **3.08 W**.
* Load: **25.3 W**.


* **GPU Power Consumption**:
* **NVIDIA RTX 4070**: **37.40 W** (Idle) to **50.17 W** (Load).
* **AMD MI50**: **95.00 W** (Base) to **230.00 W** (Peak: 155W PPT + 75W PCIe Slot Overwrite).


* **Total Cluster Power (Peak)**: Estimated at **~305 W**.

---

## 🌡️ 4. Thermals and Cooling (NCT6687)

* **Intel CPU**: Cooled by a **SilentiumPC (SPC)** "satellite" cooler, maintaining **35.0°C - 49.0°C**.
* **AMD MI50**: Junction Hotspot stabilizes at **71.0°C** at **1851 RPM** (System Fan #4).
* **Motherboard**: PCH Bridge: **55.0°C** / VRM Section: **44.5°C**.

---

## 🛠️ 5. Deployment (Docker & Docker-Compose)

### `Dockerfile.intel_rpc`

```dockerfile
FROM ubuntu:22.04 AS builder
RUN apt-get update && apt-get install -y build-essential cmake git libcurl4-openssl-dev libssl-dev libopenblas-dev
WORKDIR /app
RUN git clone https://github.com/ggerganov/llama.cpp .
RUN mkdir build && cd build && cmake .. -DGGML_NATIVE=ON -DGGML_OPENBLAS=ON -DGGML_RPC=ON -DCMAKE_BUILD_TYPE=Release && cmake --build . --config Release -j$(nproc)

FROM ubuntu:22.04
RUN apt-get update && apt-get install -y libcurl4 libssl3 libgomp1 libopenblas0
WORKDIR /app
COPY --from=builder /app/build/bin/*rpc-server* /app/rpc-server
COPY --from=builder /app/build/bin/*.so* /app/
ENV LD_LIBRARY_PATH=/app:$LD_LIBRARY_PATH
EXPOSE 50052
ENTRYPOINT ["/app/rpc-server", "-p", "50052"]

```

### `docker-compose-hybrid-cpu.yml` (Execution)

```bash
# Command to launch the entire cluster:
docker-compose -f docker-compose-hybrid-cpu.yml up -d

```

---

## ⚠️ 6. Compatibility and Hoster Guarantee

Full diagnostics and 100% sensor support are verified exclusively for the following host:

> **Target Device**: `LianLi - Compile Test Maker Machine`

* Requires the specific **NCT6687** library (nct6687-isa-0a20) for PCH and VRM monitoring.
* Integration with the `xxdoman/llama-rpc-intel` image guarantees RAM stability for the 30B model.
* Reading CPU wattage is blocked without root privileges (requires `sudo`).

---

## 🌐 7. User Interfaces

* **Llama Server UI**: `http://localhost:8099` (NVIDIA Master Diagnostics).
* **Open-WebUI**: `http://localhost:8090` (Main Chat Interface).

----

# 🚀 Combo-Llama: Hybrid NVIDIA + AMD (MI50) + Laptop VRAM Cluster

### Performance-Optimized Distributed Inference (RTX 40-Series, GFX906 & Mobile RTX)

**Combo-Llama** is a high-performance LLM cluster designed to bridge the gap between NVIDIA and AMD ecosystems. By utilizing the **llama.cpp RPC protocol**, this project aggregates the VRAM of an **NVIDIA RTX 4070 (12GB)**, a professional **AMD Instinct MI50 (32GB)** accelerator, and an additional **RTX 3050 (4GB)** mobile node into a single, cohesive compute unit with **48GB of total usable VRAM**.

## ⚙️ Point 0: Host & Hardware Prerequisites

* **Host Driver Stack:** Ensure **Linux Kernel KFD drivers** are installed.
* **ROCm Version:** Optimized for **ROCm 7.1**.
* **MI50 Firmware:** Custom firmware is required for **1725MHz SCLK** stability.
* **Cooling:** Active cooling modification is **MANDATORY**.
* **Docker Access:** User must be in `video` and `render` groups.

## 🏗️ System Architecture (Distributed Hybrid)

* **Master (NVIDIA RTX 4070):** Runs the core engine and orchestrates the cluster.
* **Worker 1 (AMD MI50):** Dedicated ROCm compute node (Local or Remote).
* **Worker 2 (NVIDIA RTX 3050 Laptop):** Distributed node connected via network (WiFi/Ethernet).

## 📊 Performance Benchmarks (Qwen2.5-Coder-32B Q5_K_M)

| Network Configuration | Devices | Context | Generation Speed |
| --- | --- | --- | --- |
| **Local + MI50 RPC** | 4070 + MI50 | 32k | **54.28 tokens/s** |
| **Hybrid (WiFi)** | 4070 + MI50 + Laptop | 32k | **44.53 tokens/s** |
| **Local Only** | RTX 4070 (RAM Spill) | 32k | **15.87 tokens/s** |

> **⚠️ Performance Note:** While adding the laptop increases total VRAM capacity, the WiFi latency currently causes an **~18% drop** in speed compared to the wired Local + MI50 setup.

## 🌐 Accessing the Interfaces

If you are running the Master node locally, you can access the interfaces via **localhost**. If accessing from another device on the network, replace `localhost` with the Master's IP (e.g., `192.168.0.222`).

* **Open WebUI (Primary Chat):** [[http://localhost:8090](https://www.google.com/search?q=http://localhost:8090)](https://www.google.com/search?q=http://localhost:8090)
* **Llama.cpp UI (Backend/Monitoring):** [[http://localhost:8099](https://www.google.com/search?q=http://localhost:8099)](https://www.google.com/search?q=http://localhost:8099)

## 🛠️ Configuration & Customization

> [!IMPORTANT]
> All IP addresses, ports, and paths used in this project are **placeholders**. You can modify them in the `.yml` files to fit your specific network and hardware setup.

### 📝 RPC Command Line (docker-compose-hybrid.yml):

```yaml
 --rpc 192.168.0.220:50052,mi50-rpc:50052 

```

### ⚖️ Technical Justification:

* **Dynamic Addressing:** For remote nodes (like the laptop), you must provide the exact Slave IP. For services running on the same machine, `localhost` or internal Docker DNS names (e.g., `mi50-rpc`) can be used.
* **Port Mapping:** The default RPC port is **50052**. Ensure this port is open on the Slave's firewall.
* **Configurable UI:** Both the Open WebUI (**8090**) and Llama UI (**8099**) ports can be remapped in the `ports` section of the Docker Compose files.
* **Node Resilience:** If a Slave node (e.g., the laptop) is offline at startup, the Master **will not crash**. It will log a `connect error` and continue running using the remaining active hardware.

## 🛠️ Hardware Compatibility Matrix

| Device | Architecture | VRAM | Role |
| --- | --- | --- | --- |
| **RTX 4070** | `sm_89` | 12GB | **Master** |
| **RTX 3050 (Laptop)** | `sm_86` | 4GB | **Distributed Slave** |
| **Instinct MI50** | `gfx906` | 32GB | **Worker** |

## 🚀 Quick Start

1. **Deploy Master:** `docker compose -f docker-compose-hybrid.yml up -d`
2. **Deploy Slave:** `docker compose -f docker-compose-slave.yml up -d`
3. **Chat:** Open `http://localhost:8090`

---

Developed by **xxdoman** | AI Master of Disaster | Tomorrow: Gigabit Ethernet Flight Test 🚀

