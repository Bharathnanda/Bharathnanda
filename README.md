# Bharath Nanda

Applied robotics training portfolio, running on an NVIDIA GeForce RTX 5090 (Blackwell).

I am documenting reproducible work in robot learning and simulation: dataset QA, policy training (Diffusion / ACT), and reinforcement learning in Isaac Lab. This profile started in December 2026 and is currently in **Phase 1**. Results appear here only after they are measured on this machine.

Day 1 verified measurements (2026-12-02) are below. The single source of truth for logs and machine-readable results is [Bharathnanda/rtx5090-robotics-benchmarks](https://github.com/Bharathnanda/rtx5090-robotics-benchmarks).

## Stack

| Layer | Tools |
| --- | --- |
| Hardware | NVIDIA GeForce RTX 5090 (32 GB VRAM, Blackwell sm_120) |
| Compute | CUDA 13.2 driver, PyTorch cu128 build |
| Robot learning | LeRobot, NVIDIA Isaac GR00T |
| Simulation | NVIDIA Isaac Lab, MuJoCo |

## Current roadmap

**Phase 1 (Days 1–7) — in progress, started December 2026**  
Daily labs, dataset QA tools, Diffusion / ACT training pipelines, Isaac Lab RL configs, and benchmark logs.

**Phase 2 (Days 8–14) — upcoming**  
Three flagship demo repositories, this profile README as a living dashboard, and pilot SOP templates.

**Phase 3 (Day 15+) — upcoming**  
Reusable tooling: QA validators, sim-to-real evaluation harnesses, and reproducible Docker / uv stacks.

## Verified environment (2026-12-02)

| Item | Value |
| --- | --- |
| GPU | NVIDIA GeForce RTX 5090 (32 GB VRAM, Blackwell sm_120) |
| OS | Ubuntu Linux |
| Driver | 595.99.02 |
| CUDA | 13.2 |
| Python | 3.12.13 (uv) |
| PyTorch | 2.11.0+cu128 |
| LeRobot | 0.7.0 |
| gym-pusht | 0.1.8 |

## Hardware baseline (2026-12-02)

| Measurement | Result |
| --- | --- |
| BF16 4096x4096 GEMM | 178.2 TFLOPS (0.77 ms/matmul) |

## RTX 5090 Benchmark Table

| Task | Model | Simulator | Success % | Repo | HF Model |
| --- | --- | --- | --- | --- | --- |
| Lab 1 Dataset QA (`lerobot/pusht`, 206 eps / 25,650 frames @ 10 Hz) | — | — | PASS (0 NaNs, 0.00 ms timestamp jitter) | [rtx5090-robotics-benchmarks](https://github.com/Bharathnanda/rtx5090-robotics-benchmarks) | — |
| PushT | Diffusion | — | Queued | — | — |
| PushT | ACT | — | Queued | — | — |
| ALOHA Transfer Cube | ACT | — | Queued | — | — |
| LIBERO | SmolVLA | — | Queued | — | — |
| Isaac Lab Parallel RL | — | — | Queued | — | — |

## Projects

- [rtx5090-robotics-benchmarks](https://github.com/Bharathnanda/rtx5090-robotics-benchmarks) — central RTX 5090 benchmark log and single source of truth

## Links

- [Hugging Face](https://huggingface.co/Bharath123456789)
- [X](https://x.com/BharathNanda200)

Based in Bengaluru, India.

<!--
## Available for Fixed-Scope 1-Week Paid Pilots

This section is reserved for Phase 2 onward and is intentionally not published yet.
-->
