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
    A[User / Web Application] --> B[FastAPI Server]
    B --> C{Request Type}

    C -->|Generate| D[LLM Inference Engine]
    D <--> E[(KV Cache)]
    D --> F[Generated Response]

    C -->|Forget| G[Identify Sensitive Information]
    G --> H[Analyze Cache Dependencies]
    E --> H
    H --> I[Selective Cache Repair]
    I --> J{Leakage Test Passed?}

    J -->|Yes| L[Update KV Cache]
    J -->|No| K[Full Suffix Recomputation]
    K --> L
    L --> E
```

### Workflow

1. **User Request:** Accepts text generation or selective forgetting requests.
2. **LLM Inference:** Generates responses using cached representations.
3. **Dependency Analysis:** Identifies potentially affected KV-cache entries.
4. **Selective Repair:** Recomputes affected representations while preserving unrelated context.
5. **Leakage Verification:** Tests for residual sensitive information.
6. **Automatic Fallback:** Performs full affected-context recomputation if verification fails.
7. **Cache Update:** Continues inference using the updated KV cache.

This architecture aims to minimize unnecessary computation while improving privacy and preserving contextual information.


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


