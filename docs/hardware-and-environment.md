# Hardware And Environment

This document gives more context on the two-machine workflow used for development, AI experimentation and remote work.

## Main Workstation

The desktop workstation is the primary machine for heavy work.

It is used for:

- full-stack development;
- backend services;
- local databases;
- Docker environments;
- local AI inference;
- ComfyUI workflows;
- LoRA training experiments;
- RAG testing;
- realtime services;
- long-running local tasks.

### Desktop Hardware

| Component | Hardware |
|---|---|
| CPU | AMD Ryzen 9 9950X3D 16-Core Processor |
| GPU | NVIDIA GeForce RTX 5090 |
| RAM | 128 GB DDR5 5600 MT/s |
| Storage | 3.64 TB NVMe SSD |
| OS | Windows 11 |
| System type | 64-bit OS, x64 processor |

### Why This Matters

The desktop machine is important because many workloads are easier and faster when they can run locally:

- local LLM experiments;
- GPU-heavy generation;
- ComfyUI pipelines;
- LoRA training;
- multiple local services;
- large Docker environments;
- database-heavy development;
- multi-repository work.

The goal is not only raw power. The goal is reducing friction: fewer cloud dependencies, faster iteration, private local testing and stable long work sessions.

## Mobile Workstation

The laptop is used for mobility and continuity.

It is used for:

- travel work;
- repository management;
- quick fixes;
- reviewing code and documentation;
- communicating with collaborators;
- monitoring services;
- lightweight development.

### Laptop Hardware

| Component | Hardware |
|---|---|
| Device | MSI Sword 17 A11UD |
| CPU | Intel Core i7-11800H |
| GPU | NVIDIA GeForce RTX 3050 Ti Laptop GPU |
| RAM | 16 GB |
| Storage | 477 GB SSD |
| OS | Windows 11 |
| System type | 64-bit OS, x64 processor |

## Hybrid Workflow

The main pattern is:

```text
Desktop = heavy work, local AI, infrastructure, long sessions
Laptop  = mobility, quick fixes, communication, monitoring
```

This lets me keep a strong local-first environment without losing the ability to work while traveling.
