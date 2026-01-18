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

