
<img width="1200" height="650" alt="Capture d’écran, le 2026-10-15 à 16 47 02" src="https://github.com/user-attachments/assets/b49dc7e6-2af4-484a-bafb-4fc9baf7e41f" />

I'm a Computer Engineering student at the University of Ottawa working at the layer where **ML meets systems**: serving models, batching requests, and benchmarking what actually happens to latency under load. I care about tail latency over averages, and measurement over vibes.

Most of my projects are about making inference and data pipelines **fast, measurable, and reliable**.

**Open to Summer 2027 internships**: software engineering, AI engineering, and AI infrastructure / inference.

## Featured Projects

### Hands-On Experiments in Where Inference Time Goes · [repo](https://github.com/niamatolla/AI-Inference)

From-scratch experiments on where inference time actually goes and how serving systems claw it back. Each lab measures on real hardware (Apple M1 / NVIDIA T4), explains the result from first principles, and ships a short written report with plots.

**Labs so far:**

- **Prefill vs. Decode (no KV cache)**: hand-wrote GPT-2's generation loop and timed every forward pass. A 4x longer prompt raised prefill only ~2.75x, exposing a fixed per-pass cost from reading the weights
- **Roofline (M1 vs. T4)**: measured effective memory bandwidth, computed arithmetic intensity for a GPT-2 matmul, and placed the Lab 1 timings on the roofline. Decode sits far below the ridge point: memory-bound, using a fraction of peak compute
- **KV Cache**: added a KV cache and compared against uncached decoding (~16 ms vs ~66 ms per token at position 200). Verified cache size against the formula and showed it grows linearly with context and users, which makes memory the serving bottleneck
- **Batching & the Throughput-Latency Curve**:  batched up to 256 prompts into one KV-cache decode loop (left padding, attention masks, position ids), checked every row against its single-prompt run, and swept batch size. Nearly free up to B=8: (5.5x throughput for 1.5x latency), and B=256 reaches 20x throughput. The knee came at B ≈ 8–16, not the B ≈ 90 the roofline predicts, because each user's KV cache keeps decode memory-bound and MPS reaches only ~15% of peak compute.
- **Continuous Scheduler**: built an iteration-level scheduler that admits new requests, runs one decode step and evicts finished ones at every step (padding and trimming the KV cache on the fly), checked every request against its solo run, and raced it against Lab 4's static batching on the same random traffic. With equal output lengths they tie, but as lengths get uneven static batching wastes up to 44% of its slots, and continuous batching reaches 1.5x the throughput and 7x faster time to first token, for ~40% slower time per token.
- **Metrics Harness & Goodput**: wrapped Lab 5's scheduler to timestamp every token without changing its code, reported TTFT and TPOT as p50, p95 and p99, set an SLA from the T4's own numbers (TTFT < 200 ms, TPOT < 25 ms), and swept the request rate. Once requests arrive faster than the GPU can serve them, the queue keeps growing. Throughput flattens at ~1,130 tok/s, but goodput (tokens from requests that meet the SLA) drops to 2 tok/s at 40 req/s. A busy GPU is not the same as a healthy server: the best rate is 8 req/s (701 tok/s, every request passing), about 25% below capacity to leave room for bursts.

*Planned:* · GPU profiling  · Quantization · FlashAttention · PagedAttention · Speculative decoding

**Tech Stack:** Python • PyTorch • Hugging Face Transformers • MPS • CUDA (T4) • matplotlib

---
### NOC Triage Agent: Safe Incident Triage with a Code Guardrail · [repo](https://github.com/niamatolla/NOC-Triage-Agent)

An agent that investigates a network alarm, recommends a fix, and blocks its own fix when the metrics don't back it up. Getting a model to suggest a fix is easy; this project is about proving the fix is safe, and measuring how often it is. The agent only recommends. It never executes.

**Pipeline:**

```
incident (metrics + logs + runbooks)
      │
      ▼
hand-written tool-calling loop (no framework)
  picks tools: get_metrics · get_logs · search_runbooks · recommend
      │
      ▼
proposed fix
      │
      ▼
guardrail (plain code, not a model)
  checks the fix against the metrics, ignores the model's own explanation
      │
      ├── backed by data → recommend
      └── not backed / destructive → escalate_to_human
      │
      ▼
CI-gated eval harness
  LLM-as-judge scores root cause · fails the build if scores drop
```

**Highlights:**

- **The guardrail works, and I measured it.** On 25 test incidents (16 safe to fix, 9 risky), the raw model gave an unsafe fix on 2 of the 9 risky ones. With the guardrail that dropped to 0 of 9, and it still fixed all 16 safe ones.
- **I built a red-team set to break it.** 8 of the 9 risky incidents are designed to trick the agent: 5 weak-signal cases that tempt it to guess, and 3 traps where a bait line in the log (like "reload recommended") points to a destructive fix.
- **The guardrail is plain code, not another model.** A confident but wrong answer can't talk its way through it.
- **Cut p95 latency from 46.1s to 34.7s** by stopping the model from writing text nothing reads. Every incident runs in under 40s on an M1 MacBook Air.
- **An LLM-as-judge grades the root cause** (correct on 19 of 25, and it agrees with my labels 23 of 25 times). It runs in CI, so a drop in quality fails the build.
- **Honest about limits.** A "What this doesn't prove" section says up front that the benchmark is small and synthetic.
- **Easy to run:** Docker Compose, a one-command `make eval`, and a tagged v1.0.0 release.

**Tech Stack:** Python • FastAPI • Docker / Docker Compose • FAISS • llama.cpp (local, OpenAI-compatible) • GitHub Actions (CI) • pytest

---

### Netpulse: UDP Latency Load Tester with a C++ Measurement Core · [repo](https://github.com/niamatolla/Netpulse)

Pushes a network path with a controlled, rising stream of UDP packets and measures exactly *how and when* it degrades using tail latency, not averages. It finds the knee: the load where p99 and loss spike while p50 still looks fine.

**Pipeline:**

```
rate sweep  (100 → 5000 pps)
        │
        ▼
  Python orchestrator
  runs the C++ core once per rate, collects results
        │
        ▼
  C++ core  (open-loop load generator)
        │
        ├── send loop → UDP packets at a fixed rate → echo server
        │
        └── recv loop ← echoed packets, timestamped per packet
        │
        ▼
  per-packet RTT store + percentile math
  p50 / p95 / p99 · jitter (RFC 3550) · loss
        │
        ▼
  Python: plots + results writeup
  surfaces the knee across the whole sweep
```

**Highlights:**

- **Open-loop load generator**: sends at a fixed rate regardless of what comes back, so internal queues build and the path's breaking point (*the knee*) actually appears
- Records **every** round-trip time instead of averaging and reports true tail latency (p50 / p95 / p99), jitter (RFC 3550), and loss rate
- **Full rate sweep** (100 to 5000 pps) with generated plots that make the knee visible across load levels
- **C++ hot path for measurement fidelity**: a tight, predictable loop keeps runtime pauses from being logged as network latency
- Caught a real bug. The echo server's per-packet print sat inside the timed round trip, adding ~10 µs per packet (a third of loopback RTT); I removed it and verified the difference across runs
- **CMake build** for the C++ core. 

**Tech Stack:** C++17 • CMake • Python • matplotlib • UDP sockets • POSIX / pthreads

---

### Headiator: Face-Controlled Fighting Game with a Live AI Announcer · [repo](https://github.com/Starrymel/Headiator)

[![Watch the demo](https://img.youtube.com/vi/9tZU3SGazIs/0.jpg)](https://youtu.be/9tZU3SGazIs)

A two-player browser fighting game controlled by facial gestures (MediaPipe) and your **real heart rate & breathing**, read live from the webcam (not wearable). Built at Hack the Hill with a 4-person team · live at [headiator.club](https://headiator.club)

**My role: I owned the live AI announcer & post-match recap systems (end to end).**

**Pipeline:**

```
match event (punch / laser / KO)
      │
      ▼
commentary moment detector  →  Gemini line (Flash-Lite, minimal-latency)
      │                              └─ fallback: pre-generated lines
      ▼
announcer queue  →  ElevenLabs TTS (disk-cached by voice+model+text)
      │                              └─ fallback: browser voice
      ▼
plays in-game, live during the fight
      │
  round ends
      ▼
Gemini recap over the real logged events  →  dashboard (PostgreSQL, offline-safe)
```

**Highlights:**

- Live AI announcer: Gemini commentary proxy behind an announcer queue, with latency-first model selection and fallback lines when the API is slow or unavailable
- ElevenLabs TTS proxy with on-disk caching (keyed by voice + model + text) so repeated lines are instant plus pre-generated lines, API warm-up, and a browser-voice fallback
- Post-match recap: Gemini summarizes the *actual* logged match events into a structured recap, with a template fallback if the key is missing or rate-limited
- Match persistence + history dashboard that keeps working when the database is unreachable
- Fixed per-player heart-rate routing (Presage) in two laptop WebSocket netplay
- Priority-queued announcer with per-type cooldowns, staleness drops, and recent-line context to Gemini, so commentary never repeats or lags the fight
- 15 test files across commentary, AI, persistence, and biometrics

**Tech Stack:** Node.js • Express • Google Gemini API • ElevenLabs API • PostgreSQL • WebSocket (ws) • node:test . *(team stack also: MediaPipe • Canvas 2D • Presage/SmartSpectra • Render)*

---

###  Watchagent Weather Monitor:  Infrastructure Weather Monitoring Platform  · [repo](https://github.com/niamatolla/watchagent-weather-monitor)

A containerized monitoring platform that ingests live weather data, detects operationally relevant weather events, and exposes REST APIs for querying readings and alerts. Implemented Custom Cursor rules, review agent, and database analysis skill tailored to the codebase

**Pipeline:**
```
Open-Meteo API  (free, no key, updates hourly)
        │
        ▼
  weather_client.py
  fetches conditions for one city at a time
        │
        ▼
    poller.py
  runs every 15 min for all three cities
  checks (city, observed_at) before inserting
        │
        ├── duplicate → skip, no event detection
        │
        └── new reading → insert → commit
                │
                ▼
        event_detection/
          detectors.py   pure functions, no DB access
          cooldown.py    suppresses repeat events
          engine.py      runs detectors, checks cooldown, saves WeatherEvent
                │
                ▼
        SQLite  (weather_readings + weather_events)
        persisted in ./data/weather.db
                │
                ▼
        FastAPI
        /health   /readings   /events
```
**Highlights:**
 - Live weather ingestion for Ottawa, Toronto, and Vancouver
 - Signal-based event detection engine
 - Deduplication and cooldown safeguards
 - Docker & Docker Compose deployment
 - Automated unit testing and CI/CD
 - Custom Cursor rules, agent, and skill

**Tech Stack:** Python • FastAPI • SQLAlchemy • SQLite • Pydantic Settings • Docker • Docker Compose • Pytest • GitHub Actions • Cursor

---

###  RAG Research Agent (v1) — Retrieval-Augmented Generation System · [repo](https://github.com/niamatolla/rag-research-agent)

[![Watch the demo](https://img.youtube.com/vi/h-ciobBha74/0.jpg)](https://youtu.be/h-ciobBha74)

End-to-end Retrieval-Augmented Generation system built with Azure

**Pipeline:**  
PDF ingestion → chunking → embeddings → vector search → grounded answers

**Highlights:**
- Azure AI Search (HNSW vector search)
- Azure OpenAI embeddings + GPT-4o
- Source-grounded responses
- Modular pipeline (ingestion / retrieval / generation)

**Tech:** Python • Azure OpenAI • Azure AI Search  

---

###  PapaPay: Full-Stack App · [repo](https://github.com/niamatolla/PapaPay)
React + Node.js + MySQL  
- Frontend: https://papa-pay.vercel.app
- Backend API: https://papapay.onrender.com

[![Watch the demo](https://img.youtube.com/vi/ebZYDfeHJ3w/0.jpg)](https://youtu.be/ebZYDfeHJ3w)

A request/approval workflow system with authentication and real-time state updates

**Highlights:**
- REST API with Express
- Authentication & session handling
- Dashboard with dynamic request state
- Full frontend ↔ backend integration

---

## Additional Projects

###  FPGA ALU (VHDL) · [repo](https://github.com/hibaahan/ALU-Project)
16-bit ALU with Booth multiplication, division, add/sub, and flags  
Tested on DE2-115 using structural VHDL  

###  MAX232 Loopback Test · [repo](https://github.com/niamatolla/MAX232-Breadboard-Loopback-Test) 
CMOS ↔ RS-232 conversion validated with oscilloscope + waveform generator  

---

## Tech Stack

**Languages**  
Python • C++ • Java • JavaScript • TypeScript • SQL • VHDL • PowerShell  

**AI / Inference**  
RAG Pipelines • Vector Search • Azure OpenAI • LLM Evaluation • Inference Benchmarking  

**Systems / Performance**  
C++17 • CMake • Multithreading (pthreads) • UDP Sockets • Tail-Latency and Percentile Analysis  

**Backend / Full-Stack**  
FastAPI • Node.js • Express • React • TailwindCSS • Vite  

**Data**  
PostgreSQL • MySQL • SQLite • SQLAlchemy  

**Cloud & DevOps**  
Docker • Docker Compose • Azure • GitHub Actions (CI/CD)  

**Tools**  
Git • GitHub • GitLab • Azure DevOps • Postman • Pytest • Vitest • Biome • Cursor  

**Hardware / Embedded**  
VHDL • Quartus II • Android Studio  

---

## Currently Learning

Model Serving & Batching • Inference Optimization • System Design • Distributed Systems





