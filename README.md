# Continuous Batching for Efficient Inference

This repository demonstrates how **continuous batching** improves **latency** and **throughput** for sequence generation workloads (e.g., LLM inference), compared to **normal generation** and **static batching**.

The examples assume an autoregressive model (token-by-token generation), but the concepts apply broadly to modern inference systems.

---

## Contents

* [Background](#background)
* [1. Normal (Unbatched) Generation](#1-normal-unbatched-generation)
* [2. Static Batching](#2-static-batching)
* [3. Continuous Batching](#3-continuous-batching)
* [Latency & Throughput Comparison](#latency--throughput-comparison)
* [Key Takeaways](#key-takeaways)

---

## Background

In autoregressive generation, models produce **one token at a time**:

```
token_1 → token_2 → token_3 → ...
```

Each step requires a forward pass through the model. How we **schedule and batch requests** has a major impact on:

* ⏱ **Latency** (time to first token & completion)
* 🚀 **Throughput** (tokens/sec, requests/sec)
* 💻 **Hardware utilization**

---

## 1. Normal (Unbatched) Generation

### How It Works

Each request is processed **independently**:

```
Request A: [A1 → A2 → A3 → A4]
Request B:                [B1 → B2 → B3]
Request C:                            [C1 → C2]
```

* One request per forward pass
* No batching
* GPU often underutilized

### Characteristics

**Pros**

* Simple to implement
* Lowest per-request scheduling complexity

**Cons**

* Poor GPU utilization
* Low throughput
* High overall latency under load

### Timeline Example

```
Time →
A1 A2 A3 A4
   B1 B2 B3
        C1 C2
```

Each request waits for the previous one to finish.

---

## 2. Static Batching

### How It Works

Requests are grouped into a **fixed batch** and processed together:

```
Batch = [Request A, Request B, Request C]
```

At each decoding step:

```
[A1, B1, C1] → [A2, B2, C2] → [A3, B3, PAD] → ...
```

Shorter sequences are padded.

### Characteristics

**Pros**

* Better GPU utilization
* Higher throughput than unbatched

**Cons**

* Padding waste
* Requests must wait for batch to fill
* Batch is fixed; no new requests can join mid-generation

### Timeline Example

```
Time →
[A1 B1 C1]
[A2 B2 C2]
[A3 B3 --]
[A4 -- --]
```

Latency increases for early requests waiting for the batch.

---

## 3. Continuous Batching

### How It Works

Continuous batching dynamically **adds and removes requests** at each decoding step.

At every token step:

* Finished requests are removed
* New requests are added immediately
* No need to wait for batch boundaries

```
Step 1: [A1, B1]
Step 2: [A2, B2, C1]
Step 3: [A3, C2]
Step 4: [A4, D1]
```

### Characteristics

**Pros**

* Minimal padding
* Lower time-to-first-token
* Highest throughput
* Excellent GPU utilization

**Cons**

* More complex scheduling logic
* Requires token-level orchestration

### Timeline Example

```
Time →
[A1 B1]
[A2 B2 C1]
[A3 C2]
[A4 D1]
```

Requests flow continuously without idle gaps.

---

## Latency & Throughput Comparison

| Strategy            | Time to First Token | Completion Latency | Throughput  | GPU Utilization |
| ------------------- | ------------------- | ------------------ | ----------- | --------------- |
| Normal Generation   | Low (single user)   | High (under load)  | Low         | Poor            |
| Static Batching     | Medium              | Medium             | High        | Good            |
| Continuous Batching | **Lowest**          | **Lowest**         | **Highest** | **Excellent**   |

---

## Visual Summary

```
Unbatched:
[A] → [B] → [C]

Static Batch:
[A B C] → [A B -] → [A - -]

Continuous Batch:
[A B] → [A B C] → [A C] → [D]
```

---

## Key Takeaways

* **Normal generation** is simple but inefficient at scale
* **Static batching** improves throughput but increases latency and padding waste
* **Continuous batching**:

  * Maximizes hardware utilization
  * Reduces latency
  * Increases throughput
  * Is the preferred approach for production LLM inference

This is why modern inference engines (e.g., vLLM, TGI, FasterTransformer) rely heavily on **continuous batching**.

