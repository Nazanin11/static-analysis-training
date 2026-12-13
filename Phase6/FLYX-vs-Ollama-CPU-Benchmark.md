# FLYX vs. Ollama: CPU Benchmark

## 1. Why CPU-Only Testing?

The benchmark was conducted in CPU-only mode because the laptop's NVIDIA Quadro P1000 GPU (compute capability 6.1) is not supported by FLYX's CUDA backend, which requires compute capability 8.0 or higher.

To maintain a consistent hardware environment and avoid comparing different execution devices, both FLYX and Ollama were tested using the CPU.

## 2. Benchmark Environment

| Component | Configuration |
|---|---|
| CPU | Intel Core i7-9850H |
| RAM | 32 GB |
| GPU | NVIDIA Quadro P1000 (not used) |
| OS | Ubuntu 24.04.4 |
| Model | Qwen3-0.6B-Q3_K_M |
| Model Format | GGUF |
| Context Length | 4096 |
| Execution Mode | CPU-only |

The same model, prompt, and output-token limit were used for the main FLYX and Ollama comparison.

## 3. Main Benchmark: FLYX vs. Ollama

Both engines were tested with the same prompt and a generation limit of 512 tokens.

| Metric | FLYX | Ollama |
|---|---:|---:|
| Prompt Processing Time | 14.18 s | 0.0156 s |
| Generation Time | 215.80 s | 8.16 s |
| Generation Speed | 2.4 tok/s | 62.78 tok/s |
| Generated Tokens | 512 | 512 |
| Context Length | 4096 | 4096 |


**Observation:** Ollama achieved approximately 26 times higher generation speed than FLYX in this benchmark.


## 4. FLYX Speculative Decoding Experiments

Two speculative decoding approaches were evaluated to investigate their impact on FLYX performance.

### 4.1 Prompt Lookup

A 128-token generation test was performed with Prompt Lookup enabled and disabled.

| Metric | Lookup Enabled | Lookup Disabled |
|---|---:|---:|
| Prefill Time | 12.78 s | 12.96 s |
| Generation Time | 56.43 s | 51.73 s |
| Generation Speed | 2.3 tok/s | 2.5 tok/s |
| Drafts per Round | 0.1 | 0 |

**Observation:** Prompt Lookup did not improve generation speed in this test. The enabled configuration was slightly slower.

### 4.2 DSpark Speculative Decoding

The `Qwen3-0.6B-DSpark` drafter was loaded successfully and tested with the same main benchmark prompt and a 512-token generation limit.

| Metric | Without Drafter | With DSpark |
|---|---:|---:|
| Prefill Time | 14.18 s | 14.58 s |
| Generation Time | 215.80 s | 240.33 s |
| Generation Speed | 2.4 tok/s | 2.1 tok/s |
| Peak RAM Usage | 7.87 GiB | 9.29 GiB |
| Generated Tokens | 512 | 512 |

**Observation:** DSpark increased memory consumption by approximately 1.42 GiB and reduced generation speed by approximately 12.5%.

#### DSpark Acceptance Analysis

A separate 128-token diagnostic run was performed using the `--rounds` option to inspect draft generation and acceptance.

| Metric | Result |
|---|---:|
| Total Rounds | 127 |
| Rounds with Drafts | 4 |
| Total Draft Tokens | 12 |
| Accepted Tokens | 1 |
| Acceptance Rate | 8.33% |

Only one out of twelve proposed tokens was accepted. This low acceptance rate, combined with the computational overhead of the drafter, helps explain why DSpark did not improve performance in the CPU test.

## 5. Overall Results

The experiments produced the following findings:

- **Ollama vs. FLYX:** Ollama achieved substantially higher generation speed in the main CPU benchmark.
- **Prompt Lookup:** No measurable speed improvement was observed in the tested configuration.
- **DSpark:** The drafter loaded and executed successfully, but increased generation time and memory consumption.
- **Draft Acceptance:** DSpark achieved an 8.33% acceptance rate in the diagnostic run.
- **Response Quality:** The FLYX baseline response was technically incomplete. Ollama's response has not yet been fully evaluated.

## 6. Conclusion

Under the tested CPU-only conditions, Ollama significantly outperformed FLYX in generation speed.

The speculative decoding experiments did not provide a performance benefit for the tested FLYX configuration. Both Prompt Lookup and DSpark introduced no measurable speed improvement, while DSpark increased memory usage and generation time.

These findings are specific to the tested model, hardware, and configurations. Further GPU-based testing and response-quality evaluation would be required before generalizing the results.