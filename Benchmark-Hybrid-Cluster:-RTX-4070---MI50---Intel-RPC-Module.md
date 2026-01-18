# 🚀 LianLi Hybrid Cluster: RTX 4070 + MI50 + Intel RPC Module

A high-performance hybrid LLM cluster leveraging **NVIDIA (Master)**, **AMD (Worker)**, and **Intel (Worker/RAM Expansion)** via a high-speed Docker RPC bridge. This setup is optimized for the **"LianLi - Compile Test Maker Machine"**.

## 📊 1. Host Benchmark Record (Raw Data)

The following data reflects the system state during a peak inference session, captured on **Sunday, Jan 18, 19:58:35 2026**.

```bash
========================================================================
          PROFESSIONAL HYBRID CLUSTER MONITOR - LIANLI          
========================================================================

PROCESOR (i5-12400F):        +49.0°C              | 20.73 W
SYSTEM RAM (Usage):          11.1Gi / 31Gi        | 25.00%

------------------------------------------------------------------------
GPU 0 (RTX 4070):            47°C                 | 45.50 W
VRAM NVIDIA:                 6831 / 12282 MiB     | 55.00%

GPU 1 (AMD MI50) EDGE:       +61.0°C              | 180.00 W (Est.)
AMD JUNCTION / MEM:          +74.0°C / +62.0°C    | (Hotspot / VRAM)
VRAM AMD MI50:               17009 / 32752 MiB    | 51.00%

------------------------------------------------------------------------
ŚREDNIA PAMIĘCI KLASTRA: 44.66% | MOC: 171.23 W
------------------------------------------------------------------------

RPC NETWORK TRAFFIC (Docker Bridge):
  DOWNLOAD (IN):     47.19 MB/s
  UPLOAD (OUT):      767.60 MB/s  <-- PEAK THROUGHPUT REACHED

WENT. AMD (FAN #4):          1860 RPM
========================================================================

```

## 🧠 2. Performance Summary & "The 767 MB/s Threshold"

* **Extreme Throughput**: The cluster achieved a record **767.60 MB/s UPLOAD** speed on the Docker Bridge, demonstrating the massive data transfer between the Master and RPC Workers.
* **Inference Speed**: Sustained speeds of **30.7 tokens/sec** recorded during long-thread generation.
* **Dynamic Power**: While the average load stays around **171 W**, the cluster has been observed spiking up to **277.00 W** during maximum tensor offloading.
* **Thermal Control**: The AMD MI50 Junction (Hotspot) reaches **74.0°C** under load, safely handled by the fan system at **1860 RPM**.

## ⚠️ 3. Known Stability Limits (Long Threads)

Despite the high performance, the following behaviors were observed during deep context sessions:

* **Context Saturation**: At **15,741 / 32,768 tokens (48%)**, the system may occasionally "hang" or freeze.
* **RPC Latency**: The massive volume of generated output (**15,390+ tokens**) combined with the high-speed RPC flow can lead to synchronization delays in the hybrid bus.

## 🛠️ 4. Monitoring & Diagnostics

To replicate these results on the reference host, use the provided `monitor.sh` script, which integrates:

* **Full AMD Thermals**: Edge, Junction, and Memory HBM2 tracking.
* **Network Split**: Real-time bi-directional (IN/OUT) traffic monitoring.
* **Background Logging**: `monitor_log.sh` for continuous state capture into `monitor_log.txt`.

---
