
# KORCORE

### Independent C++20 AI Inference Engine

KORCORE is an independently developed AI inference engine built from scratch in C++20, designed to run large language models locally with efficient CPU, GPU, RAM, and storage resource utilization.

The project focuses on building an independent inference architecture without relying on llama.cpp as its underlying execution engine.

---

## Core Features

- **Independent Engine:** Native C++20 inference architecture.
- **GGUF Support:** Loading and processing GGUF model files.
- **CPU Execution:** Native CPU inference with AVX2 support.
- **GPU Acceleration:** Hardware acceleration and GPU resource utilization.
- **Memory Management:** Optimized memory allocation and resource handling.
- **MoE Architecture:** Support and optimization work for Mixture of Experts models.
- **Large Models:** Research and development focused on running large models on consumer hardware.
- **Local Execution:** Run models locally without mandatory cloud services.

## Architecture

KORCORE is designed around its own inference execution pipeline.

| Component | Technology |
|---|---|
| Core Engine | C++20 |
| Model Format | GGUF |
| Platform | Windows x64 |
| CPU Optimization | AVX2 |
| Execution Architecture | Independent |
| Model Types | Dense / MoE |

## Resource Management

KORCORE focuses on utilizing multiple hardware resources to improve model execution.

- CPU processing
- GPU memory utilization
- System RAM management
- Storage-based model handling

The goal is to reduce hardware limitations and make larger models more accessible on systems with limited resources.

## MoE Optimization

Mixture of Experts models are a major development focus.

KORCORE explores efficient expert execution, memory handling, and resource utilization for MoE architectures.

## Benchmarks

Performance comparisons and test records are available in the repository.

### Benchmark Results

| Test | Result |
|---|---|
| Benchmark 01 | ![Benchmark 1](benchmark1.png) |
| Benchmark 02 | ![Benchmark 2](benchmark2.png) |
| Benchmark 03 | ![Benchmark 3](benchmark3.png) |
| Benchmark 04 | ![Benchmark 4](benchmark4.png) |

Benchmark results depend on hardware configuration, model architecture, quantization, context size, and execution settings.

## Project Goals

- Expand compatibility with different LLM architectures.
- Improve inference performance.
- Develop a common execution engine for different model families.
- Improve CPU/GPU resource coordination.
- Optimize MoE model execution.
- Improve memory efficiency.
- Expand hardware compatibility.

## Technology

- C++20
- GGUF
- AVX2
- Native inference architecture
- CPU and GPU computing

## Repository

**GitHub:** https://github.com/bydurmus/KorCore

## Commercial Licensing & Technology Transfer

KORCORE is an independently developed software technology.

The project is open to commercial evaluation, source code licensing, technology transfer, strategic partnerships, and potential acquisition discussions.

For commercial inquiries, source code evaluation, or business cooperation, please contact the developer.

**Developer:** Yusuf Barış Durmuş

---

*KORCORE — Independent Inference Technology.*
