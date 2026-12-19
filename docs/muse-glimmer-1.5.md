# Muse Glimmer 1.5 on Splash

Splash runs [Muse Glimmer 1.5 30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)
with Meta's trained INT4 target weights and DFlash2 assistant. Glimmer 1.0 and
1.5 use the same kernels; the descriptor reads each release's declared native
context (131,072 and 1,048,576 tokens respectively).

## Support status

| Feature | Status |
| --- | --- |
| GGUF target + DFlash2 on Apple silicon | Validated on M5 Pro 48 GB |
| 256K text context | Validated: 255,503-token prompt, 3/3 retrieval and two cached follow-ups |
| OpenAI-compatible chat and reasoning efforts | Validated |
| ATEM tool calls, including preceding commentary | Validated; regression tests cover every chunk size |
| 1M allocation | Accepted by the model descriptor; not retrieval-validated |
| Glimmer 1.5 vision | Not yet validated; use `--language-only` |
| MLX checkpoint | Supported by the loader, but the measurements below used GGUF |

## Prepare the official files

Download the target and assistant without re-quantizing either:

```bash
hf download meta-models/Muse-Glimmer-1.5-30B-GGUF \
  --include '*INT4-Q4_K.gguf'
hf download meta-models/Muse-Glimmer-1.5-30B-assistant
```

The assistant release omits two logit fields Splash needs. Add the values from
the target model to its `config.json`; this changes metadata, not trained
weights:

```json
{
  "output_multiplier": 0.19611613513818404,
  "final_logit_softcapping": 20.0
}
```

The [Hugging Face recipe](https://huggingface.co/baytizzel/Muse-Glimmer-1.5-30B-Splash-M5Pro-48gb)
automates this patch and pins the tested engine revision.

## Serve

Point Splash at the GGUF and the patched assistant directory:

```bash
splash serve \
  --model local/glimmer-1.5 \
  --model-dir /path/to/Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf \
  --draft-model /path/to/Muse-Glimmer-1.5-30B-assistant \
  --language-only \
  --max-context 262144
```

The validated sampling defaults are temperature `1.0`, top-p `0.95`, and top-k
`64`. Requests can select `reasoning_effort` from `low` through `xhigh`; use
`medium` as the general starting point and allow enough output tokens for the
model to finish its answer.

## Measured on M5 Pro 48 GB

The measurements used AC power, high-power mode, one request at a time, greedy
decoding, the INT4-Q4_K target, DFlash2, INT8 KV, and a 256K server window. They
are HTTP harness results, not claims about other Macs or every workload.

| Measurement | llama.cpp baseline | llama.cpp DFlash7 | Splash adaptive |
| --- | ---: | ---: | ---: |
| Short-panel decode | 15.22 tok/s | 23.34 tok/s | 30.52–34.03 tok/s |
| 4K prefill | 268.3 tok/s | 264.0 tok/s | 449.0–451.2 tok/s |
| 32K prefill | 244.8 tok/s | 240.0 tok/s | 426.7–433.8 tok/s |
| Cached follow-up TTFT | 0.71 s | 0.60 s | 0.32 s |

Long-context gates used low reasoning effort so the model could answer within
the output budget:

| Actual prompt | Retrieval | Cold prefill | Prose decode | Cached follow-ups |
| ---: | ---: | ---: | ---: | ---: |
| 128,175 tokens | 3/3 | 353.4 tok/s | 19.32 tok/s | 2/2, 0.50 / 0.41 s |
| 255,503 tokens through the router | 3/3 | 291.5 tok/s | 17.86 tok/s | 2/2, 0.70 / 0.53 s |

Memory pressure stayed normal, with 46% minimum free memory at 256K. Decode is
workload-dependent: short coding and chat measured roughly 30–40 tok/s, while
long prose was slower. Splash's full-row verifier repeated all six short-panel
greedy outputs exactly; adaptive verification is faster but can change a
near-tie continuation.

## Provenance

The underlying Muse Glimmer architecture port is from
[Tunguska2K/splash](https://github.com/Tunguska2K/splash), built on
[incoai/splash](https://github.com/incoai/splash). The 1.5 work adds
version-aware context and sampling, draft-metadata preparation, and the ATEM
commentary regression fix. Splash and the model weights retain their respective
licenses.
