# GhostCache

**A Privacy-Preserving LLM Inference Engine with Intelligent KV-Cache Repair.**

## Overview

GhostCache is an intelligent LLM inference engine designed to selectively remove the influence of sensitive, incorrect, or outdated information from transformer KV caches without unnecessarily recomputing the entire affected context.

It combines dependency tracking, adaptive cache repair, and leakage verification to improve privacy, inference efficiency, and context preservation.

## Problem Statement

When sensitive information is deleted from an LLM conversation, its influence may remain in subsequent KV-cache representations. Conventional cache invalidation requires extensive recomputation, increasing latency and computational costs.

GhostCache aims to overcome these limitations through intelligent, selective cache repair.

## Key Features

- **Dependency-Aware Tracking:** Identifies potentially affected tokens and transformer layers.
- **Selective KV-Cache Repair:** Repairs affected representations while preserving unrelated context.
- **Adaptive Privacy Engine:** Adjusts repair strategies based on information sensitivity.
- **Dynamic Repair Budget:** Optimizes computational overhead and GPU utilization.
- **Leakage Verification:** Evaluates residual sensitive information leakage.
- **Automatic Fallback:** Performs full affected-context recomputation when necessary.
- **Real-Time Dashboard:** Visualizes cache utilization, latency, dependencies, and GPU performance.
- **Inference API:** Supports text generation, session management, and selective forgetting.

## Technology Stack

| Component | Technologies |
|---|---|
| Programming | Python, TypeScript |
| Deep Learning | PyTorch, Hugging Face Transformers |
| Inference Engine | Custom Runtime, vLLM |
| GPU Optimization | CUDA, Triton |
| Backend | FastAPI |
| Database | PostgreSQL |
| Cache Management | Redis, PyTorch Tensors |
| Dependency Analysis | NetworkX, NumPy |
| Frontend | React.js, Tailwind CSS |
| Visualization | React Flow, Recharts |
| Monitoring | Prometheus, Grafana |
| Infrastructure | Docker, Kubernetes, AWS |
| CI/CD | GitHub Actions |

## System Architecture

```mermaid
flowchart TD
    A[Client / Dashboard] --> B[FastAPI Gateway]
    B --> C[Session Manager]
    C --> D[LLM Inference Engine]
    D <--> E[KV Cache Manager]
    B --> F[Forget Request]
    F --> G[Dependency Analyzer]
    E --> G
    G --> H[Privacy Risk Engine]
    H --> I[Adaptive Repair Planner]
    I --> J[Selective Cache Repair]
    J --> K[Leakage Verification]
    K --> L{Verification Passed?}
    L -->|Yes| M[Commit Repaired Cache]
    L -->|No| N[Full Suffix Recomputation]
    N --> M
    M --> E
    D --> O[Monitoring and Metrics]
    J --> O
    O --> A
```

## What Makes GhostCache Different?

| Conventional Approaches | GhostCache |
|---|---|
| Cache invalidation | Intelligent cache repair |
| Extensive recomputation | Selective recomputation |
| Performance-oriented caching | Privacy-aware caching |
| Fixed computation strategies | Adaptive repair budgets |
| Limited dependency tracking | Token and layer-level tracking |
| Limited leakage verification | Integrated leakage evaluation |
| Context truncation | Context preservation |
| Static cache management | Verification-driven repair |

## Performance Objectives

- Reduce unnecessary KV-cache recomputation.
- Minimize residual information leakage.
- Improve inference latency and throughput.
- Optimize GPU resource utilization.
- Preserve unrelated conversational context.
- Enable efficient long-context inference.


