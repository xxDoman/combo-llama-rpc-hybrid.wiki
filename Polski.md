

# 🚀 Combo-Llama: Hybrid NVIDIA + AMD (MI50) + Laptop VRAM Cluster

### Performance-Optimized Distributed Inference (RTX 40-Series, GFX906 & Mobile RTX)

**Combo-Llama** to wysokowydajny klaster LLM zaprojektowany w celu zatarcia granic między ekosystemami NVIDIA i AMD. Wykorzystując protokół **llama.cpp RPC**, projekt agreguje VRAM z **NVIDIA RTX 4070 (12GB)**, profesjonalnego akceleratora **AMD Instinct MI50 (32GB)** oraz dodatkowego węzła mobilnego **RTX 3050 (4GB)**, tworząc spójną jednostkę obliczeniową o łącznej pojemności **48GB VRAM**.

## ⚙️ Point 0: Host & Hardware Prerequisites

Przed wdrożeniem kontenerów system hosta musi zostać skonfigurowany zgodnie ze specyfikacją **ROCm 7.1**. Jest to fundament stabilnej komunikacji między sprzętem a Dockerem.

* **Host Driver Stack:** Upewnij się, że sterowniki **Linux Kernel KFD** są poprawnie zainstalowane na hoście.
* **ROCm Version:** Setup zoptymalizowany i przetestowany pod **ROCm 7.1**. Śledź macierz firmware w [[Project Wiki](https://github.com/xxDoman/ollama-amd-rocm71-vl/wiki)](https://github.com/xxDoman/ollama-amd-rocm71-vl/wiki).
* **MI50 Firmware:** Wymagany specyficzny firmware dla odblokowania potencjału **1725MHz SCLK**.
* **Cooling:** Aktywna modyfikacja chłodzenia jest **OBOWIĄZKOWA**. Ciągła inferencja przy 1725MHz przegrzeje fabryczne MI50 bez customowego fan-moda.
* **Docker Access:** Użytkownik musi należeć do grup `video` i `render`, aby umożliwić dostęp do `/dev/kfd` i `/dev/dri`.

## 🏗️ System Architecture (Distributed Hybrid)

System operuje w konfiguracji Master-Worker-Worker (Multi-Node RPC):

* **Master (NVIDIA RTX 4070):** Zarządza HTTP API, KV Cache i obsługuje warstwy CUDA.
* **Worker 1 (AMD MI50):** Przejmuje główne obliczenia macierzowe (HBM2 32GB) via RPC.
* **Worker 2 (NVIDIA RTX 3050 Laptop):** Dodatkowy węzeł rozproszony, dostarczający brakujące 4GB VRAM dla ekstremalnie dużych kontekstów.

## 📊 Performance Benchmarks (Certified Results 2026)

Pomiary wykonane na modelu **Qwen2.5-Coder-32B-Instruct (Q5_K_M)**.

### 🧪 Power Limit & Network Topology vs Speed

Wszystkie testy MI50 wykonane na profilu **Power Overdrive 160W** (optymalizacja kultury pracy i temperatur).

| Konfiguracja Sieciowa | Urządzenia | Context | Generation Speed | Status |
| --- | --- | --- | --- | --- |
| **Local + MI50 RPC** | 4070 + MI50 | 32k | **54.28 tokens/s** | **Optimal** |
| **Hybrid (WiFi)** | 4070 + MI50 + Laptop | 32k | **44.53 tokens/s** | **Bottlenecked** |
| **Local Only** | RTX 4070 (RAM Spill) | 32k | **15.87 tokens/s** | **Slow (System RAM)** |

> **⚠️ Analiza Wąskiego Gardła (WiFi vs PCIe):**
> Dodanie trzeciego węzła via WiFi powoduje spadek wydajności o **~18%** (z 54 na 44 tok/s). Mimo zwiększenia łącznego VRAM, latencja sieci bezprzewodowej staje się głównym limiterem dla sekwencyjnej inferencji tokenów.

## 🛠️ Master Node Configuration (RPC Settings)

W pliku `docker-compose-hybrid.yml` kluczowa jest linia definiująca połączenia z węzłami zewnętrznymi.

### 📝 RPC Command Line:

```yaml
command: "-m /models/Qwen2.5-Coder-32B-Instruct-Q5_K_M.gguf --ctx-size 32768 --parallel 1 --rpc 192.168.0.220:50052,mi50-rpc:50052 --n-gpu-layers 100"

```

### ⚖️ Uzasadnienie i Konfiguracja Sieciowa:

* **Precyzyjne adresowanie IP:** Master musi posiadać dokładne adresy IP (lub nazwy DNS wewnątrz sieci Dockera) wszystkich Slave-ów. Protokół RPC dokonuje bezpośredniej alokacji pamięci na zdalnych GPU, dlatego stabilność trasy pakietów jest krytyczna.
* **Odblokowane Porty:** Komunikacja odbywa się na porcie **50052**. Musi on być otwarty na firewallu (np. `ufw allow 50052`) na każdym węźle Slave.
* **Odporność na brak węzła (Resilience):** Unikalną cechą tego setupu jest stabilność Mastera. W przypadku, gdy Slave (np. laptop) jest wyłączony w momencie startu serwera, Master **nie ulega awarii**. W logach pojawia się jedynie komunikat:
> `Failed to connect to 192.168.0.220:50052 (connect error)`
> Server kontynuuje pracę, wykorzystując dostępne zasoby lokalne oraz pozostałe aktywne węzły RPC.



## 🧠 VRAM & Context Management

| Feature | Optimized (Current) | Default (Llama.cpp) | Difference |
| --- | --- | --- | --- |
| **Total Cluster VRAM** | **48 GB** | - | **NVIDIA + AMD + Mobile** |
| **VRAM Usage (Qwen 32B)** | **~31 GB** | **~40+ GB** | **Offloading Optimization** |
| **Context Window** | **32,768 tokens** | - | **3-node distribution** |

## 🛠️ Hardware Compatibility Matrix

### NVIDIA Master & Slave (CUDA)

| Urządzenie | Architektura | VRAM | Rola |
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
Sprawdź logi Mastera: `docker compose logs -f combo-nvidia-master`. Szukaj sekcji `RPC0` oraz `RPC1` potwierdzającej podział tensorów.

---

Developed by **xxdoman** | AI Master of Disaster | Tomorrow: Gigabit Ethernet Flight Test 🚀

