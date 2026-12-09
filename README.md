# GPU Inference Server Simulator

A C++ simulation of a server that runs LLM requests on several GPUs, where GPU memory is the scarce resource. It was a course project for Systems Programming at Ben-Gurion University (Nov 2026).

> **Where's the code?** The course is still running, so the source code is in a private repository. If you're reviewing my application, ask me and I'll add you to the repository.

## What it does

The server runs in discrete cycles. Each cycle does three things:

1. **Arrivals.** Requests whose arrival cycle has come join the waiting queue.
2. **Admission.** A scheduling policy orders the waiting requests. Each request is placed on a GPU that has room for it, and its memory is reserved before it starts.
3. **Execution.** Each active request generates one token, writes the token's data into GPU memory blocks, and releases its blocks when it finishes.

There are two kinds of request: *generative*, which produces text token by token, and *text embedding*, which returns a vector.

```mermaid
flowchart LR
    A[Arrivals] --> W[Waiting queue]
    W -->|policy orders requests| AD[Admission]
    AD -->|pick GPU, reserve blocks,<br/>copy cached prefix if needed| R[Active requests]
    R -->|one token per cycle| R
    R -->|done: release blocks| F[Finished]
```

## Memory management

Each GPU's memory is a fixed array of equal-size blocks.

- **Reservations.** Before a request is admitted, the blocks it will need are reserved, so it can never run out of memory partway through.
- **Reference counting.** Requests share blocks. A block is freed only when no running request still uses it.
- **Eviction.** A block nobody is using stays cached for later reuse. It is evicted only when a new block needs the space.
- **Ownership.** All heap memory is managed by hand. Every class that owns memory implements the Rule of Five (copy and move constructors, copy and move assignment, destructor). The project is checked with AddressSanitizer and UndefinedBehaviorSanitizer and has no leaks.

## KV-cache prefix reuse

Many LLM requests start with the same prompt text, for example a shared system prompt. Once that prefix's blocks are in a GPU's memory, later requests with the same prefix use them instead of computing them again.

- When choosing a GPU, the server prefers the one that already holds the longest matching prefix. A tie goes to the GPU that needs fewer new blocks.
- If another GPU has a longer cached prefix than the chosen GPU, those blocks are **copied across GPUs** before the request starts.

## Scheduling policies

| Policy | Order |
|---|---|
| Arrival order | First come, first served |
| Shortest job | Smallest memory need first |
| Longest prefix | The request with the most cached prompt prefix first |

Results on a generated workload of 40 requests (80% share one of three system prompts) on 3 GPUs:

| Policy | Cycles to finish | Cache hits | Evictions |
|---|---|---|---|
| Arrival order | 25 | 87 | 31 |
| Shortest job | 26 | 89 | 29 |
| Longest prefix | **24** | 87 | 32 |

All 40 requests finished under every policy. The runs are clean under AddressSanitizer and UndefinedBehaviorSanitizer.

## Tech

C++11, g++, Make, and [nlohmann/json](https://github.com/nlohmann/json) for reading the config file.
