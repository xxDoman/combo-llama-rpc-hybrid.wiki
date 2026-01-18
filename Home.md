# 🚀 Combo-Llama: Hybrid NVIDIA + AMD (MI50) + Laptop VRAM Cluster

### Performance-Optimized Distributed Inference (RTX 40-Series, GFX906 & Mobile RTX)

**Combo-Llama** is a high-performance LLM cluster designed to bridge the gap between NVIDIA and AMD ecosystems. By utilizing the **llama.cpp RPC protocol**, this project aggregates the VRAM of an **NVIDIA RTX 4070 (12GB)**, a professional **AMD Instinct MI50 (32GB)** accelerator, and an additional **RTX 3050 (4GB)** mobile node into a single, cohesive compute unit with **48GB of total usable VRAM**.

## ⚙️ Point 0: Host & Hardware Prerequisites

Before deploying the containers, your host system must be configured according to the **ROCm 7.1** specifications. This is the foundation for stable communication between the hardware and Docker.

* **Host Driver Stack:** Ensure the **Linux Kernel KFD drivers** are correctly installed on the host.
* **ROCm Version:** This setup is optimized and tested for **ROCm 7.1**. Follow the driver/firmware matrix in the [[Project Wiki](https://github.com/xxDoman/ollama-amd-rocm71-vl/wiki)](https://github.com/xxDoman/ollama-amd-rocm71-vl/wiki).
* **MI50 Firmware:** Specific firmware is required to unlock the full **1725MHz SCLK** potential.
* **Cooling:** Active cooling modification is **MANDATORY**. Sustained high-speed inference (1725MHz) will overheat a stock MI50 without a custom fan mod.
* **Docker Access:** Ensure the user is in the `video` and `render` groups to allow Docker access to `/dev/kfd` and `/dev/dri`.

## 🏗️ System Architecture (Distributed Hybrid)

The system operates in a Master-Worker-Worker configuration (Multi-Node RPC):

* **Master (NVIDIA RTX 4070):** Manages the HTTP API, KV Cache, and executes layers optimized for CUDA.
* **Worker 1 (AMD MI50):** Offloads heavy matrix multiplications via RPC, utilizing the 32GB HBM2 memory of the Instinct MI50.
* **Worker 2 (NVIDIA RTX 3050 Laptop):** Additional distributed node, providing the missing 4GB VRAM required for extremely large context windows.

## 📊 Performance Benchmarks (Certified Results 2026)

Measurements taken using **Qwen2.5-Coder-32B-Instruct (Q5_K_M)** on the Hybrid RPC Setup.

### 🧪 Power Limit & Network Topology vs Speed

All MI50 tests performed using the **Power Overdrive 160W** profile (optimized for acoustics and temperatures).

| Network Configuration | Devices | Context | Generation Speed | Status |
| --- | --- | --- | --- | --- |
| **Local + MI50 RPC** | 4070 + MI50 | 32k | **54.28 tokens/s** | **Optimal** |
| **Hybrid (WiFi)** | 4070 + MI50 + Laptop | 32k | **44.53 tokens/s** | **Bottlenecked** |
| **Local Only** | RTX 4070 (RAM Spill) | 32k | **15.87 tokens/s** | **Slow (System RAM)** |

> **⚠️ Bottleneck Analysis (WiFi vs PCIe):**
> Adding a third node via WiFi results in a performance drop of **~18%** (from 54 to 44 tok/s). Despite the increased total VRAM, wireless network latency becomes the primary limiter for sequential token inference.

## 🛠️ Master Node Configuration (RPC Settings)

In the `docker-compose-hybrid.yml` file, the command line defining connections to external nodes is critical.

### 📝 RPC Command Line Example:

```yaml
command: "-m /models/Qwen2.5-Coder-32B-Instruct-Q5_K_M.gguf --ctx-size 32768 --parallel 1 --rpc 192.168.0.220:50052,mi50-rpc:50052 --n-gpu-layers 100"

```

### ⚖️ Justification and Network Configuration:

* **Precise IP Addressing:** The Master must have the exact IP addresses (or DNS names within the Docker network) for all Slaves. The RPC protocol performs direct memory allocation on remote GPUs, making route stability critical.
* **Open Ports:** Communication occurs on port **50052**. This port must be open on the firewall (e.g., `ufw allow 50052`) on every Slave node.
* **Node Resilience:** A unique feature of this setup is the Master's stability. If a Slave (e.g., the laptop) is offline during server startup, the Master **does not crash**. The logs will simply report:
> `Failed to connect to 192.168.0.220:50052 (connect error)`
> The server will continue to operate, utilizing available local resources and any other active RPC nodes.



## 🧠 VRAM & Context Management

| Feature | Optimized (Current) | Default (Llama.cpp) | Difference |
| --- | --- | --- | --- |
| **Total Cluster VRAM** | **48 GB** | - | **NVIDIA + AMD + Mobile** |
| **VRAM Usage (Qwen 32B)** | **~31 GB** | **~40+ GB** | **Offloading Optimization** |
| **Context Window** | **32,768 tokens** | - | **3-node distribution** |

## 🛠️ Hardware Compatibility Matrix

### NVIDIA Master & Slave (CUDA)

| Device | Architecture | VRAM | Role |
| --- | --- | --- | --- |
| **RTX 4070** | `sm_89` | 12GB | **Master (Default)** |
| **RTX 3050 (Laptop)** | `sm_86` | 4GB | **Distributed Slave** |

### AMD Worker (ROCm)

* **Target Arch:** `gfx906` (Instinct MI50).
* **Software Stack:** **ROCm 7.1** (Latest Tested).
* **Performance Mod:** 160W Power Limit + Active Cooling.

## 🚀 Quick Start (Hybrid WiFi Setup)

1. **Master Node (PC):**
```bash
docker compose -f docker-compose-hybrid.yml up -d

```


2. **Slave Node (Laptop):**
```bash
docker compose -f docker-compose-slave.yml up -d

```


3. **Verify Connection:**
Check Master logs: `docker compose logs -f combo-nvidia-master`. Look for `RPC0` and `RPC1` sections confirming tensor distribution.

---

Developed by **xxdoman** | AI Master of Disaster | Tomorrow: Gigabit Ethernet Flight Test 🚀

