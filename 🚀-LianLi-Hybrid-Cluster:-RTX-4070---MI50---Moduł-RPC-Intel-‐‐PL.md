# 🚀 LianLi Hybrid Cluster: RTX 4070 + MI50 + Moduł RPC Intel

Projekt autorskiego klastra hybrydowego do obsługi dużych modeli językowych (LLM), zoptymalizowany pod kątem stabilności przy ekstremalnie dużym kontekście na maszynie **"LianLi - Compile Test Maker Machine"**.

## 🧠 1. Moduł RPC Intel: Satelitarna Ekspansja Pamięci & Stabilność

Moduł [`xxdoman/llama-rpc-intel`](https://www.google.com/search?q=%5Bhttps://hub.docker.com/r/xxdoman/llama-rpc-intel%5D(https://hub.docker.com/r/xxdoman/llama-rpc-intel)) jest kluczowym elementem zarządzającym zasobami hosta.

* **Pamięć Hybrydowa**: Wykorzystuje **31.2 GiB fizycznej pamięci RAM** jako zunifikowane rozszerzenie VRAM klastra.
* **Architektura "No-Crash"**: Eliminuje błędy Out-Of-Memory (OOM) poprzez przejmowanie danych modelu i KV Cache, gdy 12 GB VRAM NVIDIA oraz 32 GB VRAM AMD MI50 zostaną nasycone.
* **Wydajność Sieciowa**: Obsługuje stabilny przepływ danych RPC na poziomie **~39.40 MB/s** w spoczynku i do **765 MB/s** podczas intensywnej wymiany tensorów binarnych.
* **Zarządzanie CPU**: Procesor i5-12400F (4.00 GHz) zarządza logiką RPC przy poborze mocy **25.3 W** pod obciążeniem i rekordowych **3.08 W** w spoczynku.

---

## 📊 2. Wyniki Testów Wydajnościowych (Benchmark: Qwen3-30B)

Pełny zapis przejścia przez okno kontekstowe modelu **Qwen3-VL-30B-A3B-Instruct-Q5_K_M.gguf**.

| Faza Testu | Kontekst (Context) | Wygenerowane Tokeny | Prędkość (Tokens/s) | Status |
| --- | --- | --- | --- | --- |
| **Start** | **1%** | 353 | **50.13 tok/s** | Stabilny |
| **Praca** | **28%** | 9 140 | **32.31 tok/s** | Wysoka wydajność |
| **Środek** | **63%** | 16 099 | **25.34 tok/s** | Nasycenie VRAM |
| **Zakończenie** | **85%** | 23 228 | **22.49 tok/s** | Aktywne RPC Intel |
| **Limit** | **88%** | **24 253** | **22.13 tok/s** | **Sukces "No-Crash"** |

* **Czas testu**: Generowanie 24 253 tokenów trwało **1096.04 s**.
* **Stabilność**: Przy 88% kontekstu system nadal utrzymuje płynność generowania dzięki odciążeniu przez RAM.

---

## ⚡ 3. Specyfikacja Diagnostyczna: `monitor.sh`

Skrypt monitorujący wymaga uprawnień roota (`sudo ./monitor.sh`) do odczytu dżuli z interfejsu `intel-rapl`.

* **Pobór Mocy Procesora**:
* Spoczynek (Idle): **3.08 W**.
* Obciążenie (Load): **25.3 W**.


* **Pobór Mocy Kart Graficznych**:
* **NVIDIA RTX 4070**: **37.40 W** (Idle) do **50.17 W** (Load).
* **AMD MI50**: **95.00 W** (Base) do **230.00 W** (Peak: 155W PPT + 75W PCIe Slot Overwrite).


* **Łączny Pobór Klastra (Peak)**: Estymowany na **~305 W**.

---

## 🌡️ 4. Termika i Chłodzenie (NCT6687)

* **CPU Intel**: Chłodzony przez "satelitę" **SPC (SilentiumPC)**, utrzymuje **35.0°C - 49.0°C**.
* **AMD MI50**: Junction Hotspot stabilizuje się na **71.0°C** przy **1851 RPM** (System Fan #4).
* **Płyta Główna**: Mostek PCH: **55.0°C** / Sekcja VRM: **44.5°C**.

---

## 🛠️ 5. Wdrożenie (Docker & Docker-Compose)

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

### `docker-compose-hybrid-cpu.yml` (Uruchomienie)

```bash
# Komenda do odpalenia całego klastra:
docker-compose -f docker-compose-hybrid-cpu.yml up -d

```

---

## ⚠️ 6. Kompatybilność i Gwarancja Hostera

Pełna diagnostyka i 100% wsparcie sensorów dotyczy wyłącznie hosta:

> **Target Device**: `LianLi - Compile Test Maker Machine`

* Wymaga specyficznej biblioteki **NCT6687** dla monitorowania mostka PCH i VRM.
* Współpraca z obrazem `xxdoman/llama-rpc-intel` gwarantuje stabilność RAM przy modelu 30B.

---

## 🌐 7. Interfejsy Użytkownika

* **Llama Server UI**: `http://localhost:8099` (Diagnostyka Mastera NVIDIA).
* **Open-WebUI**: `http://localhost:8090` (Główny interfejs czatu).

