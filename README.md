# Output Length Probe

> Prefill, raw power traces, and a universal inter token latency curve for **Llama 3.3 70B Instruct AWQ** on a single H100.

[![Live Report](https://img.shields.io/badge/Live%20Report-GitHub%20Pages-2ea44f?style=flat-square)](https://eve123xy.github.io/output-length-probe/)
![GPU](https://img.shields.io/badge/GPU-NVIDIA%20H100-76B900?style=flat-square&logo=nvidia&logoColor=white)
![Model](https://img.shields.io/badge/Model-Llama%203.3%2070B%20AWQ-orange?style=flat-square)

## Overview

A 100 run sweep that sends one request at a time and forces every generation to hit its target length exactly. Per token arrival times are captured by driving the inference engine's decode loop one step at a time.

## Setup

| Item | Value |
| :--- | :--- |
| Model | meta-llama/Llama-3.3-70B-Instruct (AWQ Marlin) |
| Hardware | 1x H100, tensor parallel 1, batch size 1 |
| Input length | 62 tokens (fixed) |
| Output lengths | 16, 32, 64, 128, 256, 512, 1024, 2048, 4096, 8192 |
| Repeats | 10 per length, 100 runs total |
| Sampling | temperature 0.8 |
| Power sensor | 10 ms cadence |

## Key Findings

* **Decode power is very stable.** Short generations (128 tokens) stay almost flat and prefill is barely visible. Long generations (2048 tokens) rise slowly as the KV cache grows.
* **Latency depends on position, not on target length.** Token 500 costs about the same whether it sits in the middle of a 1,024 token answer or early in an 8,192 token one, so all ten lengths fall onto one inter token latency curve.

## View the Report

Open the [live report](https://eve123xy.github.io/output-length-probe/), or clone the repo and open `index.html` locally.

## Related

* [model-size-ladder](https://github.com/eve123xy/model-size-ladder): the same protocol extended to 1B, 3B and 8B models

## Author

**Eve Li**, New York University · [GitHub](https://github.com/eve123xy)
