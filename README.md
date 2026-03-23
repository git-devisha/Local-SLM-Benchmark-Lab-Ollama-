# 🧠 Local SLM Benchmark Lab (Ollama)

> Evaluate real-world performance of local small language models (SLMs)  
> Focus: **privacy · latency · cost · system-level tradeoffs**
---
## ⚡ Why This Matters

Most AI projects optimize for accuracy.
But in production, companies care about:
- 🔒 **Privacy** — keeping data on-device (no API calls)
- ⚡ **Latency** — fast response for real users
- 💰 **Cost** — avoiding per-token API pricing
- 🧠 **Efficiency** — running on constrained hardware
This project benchmarks **local LLM inference** — something most candidates never explore.

---
## 🧪 Models Benchmarked
Using **Ollama (local inference engine)**:

| Model | Tag | Params | Vendor |
|------|-----|--------|--------|
| Llama 3.2 | `llama3.2:3b` | 3B | Meta |
| Phi-3 Mini | `phi3:mini` | 3.8B | Microsoft |
---

## 📊 Metrics (Rigorous)

Unlike naive benchmarks, this system uses **low-level runtime signals**:
- ⚡ **Tokens/sec**
  - Uses Ollama's `eval_count / eval_duration` (nanosecond precision)
- ⏱ **TTFT (Time to First Token)**
  - Measures perceived latency (first streamed token)
- 🧱 **Total Latency**
  - End-to-end wall-clock time
- 💾 **Memory (RSS Delta)**
  - Process-level memory change during inference

---

## 🧠 System Design
- Streaming inference via `/api/generate`
- Precise timing using `time.perf_counter()`
- Memory tracking via `psutil`
- Multi-run aggregation + standard deviation
- Composite scoring system: 0.4 * tok/s + 0.35 * (1 / TTFT) + 0.25 * (1 / memory)

---

## 🖥 Hardware

- CPU: 2 cores @ 2.2 GHz  
- RAM: ~12.7 GB  
- Environment: Google Colab (CPU-only)

---

## 📈 Results

| Model        | Tok/s | TTFT (ms) | Total (s) | Memory Δ (MB) | Score |
|-------------|------|----------|----------|---------------|------|
| Llama 3.2   | 2.7  | 17453    | 113.8    | +0.1          | 47.3 |
| Phi-3 Mini  | 1.9  | **675**  | 137.9    | **+0.0**      | **87.9 ⭐** |

---

### 🔍 Key Insights

- ⚡ **Phi-3 Mini dominates latency**
  - ~25x faster TTFT than Llama
- 🧠 **Llama 3.2 has higher throughput**
  - Better tokens/sec
- 💾 **Phi-3 is more memory efficient**
- 🏆 **Winner: Phi-3 Mini**
  - Best real-world usability due to low latency

---

## 🧾 Sample Output

### Llama 3.2
- Structured, detailed output
- Slower initial response

### Phi-3 Mini
- Faster response
- Slightly less verbose
