# arabic-fp4

4-bit (FP4) quantized checkpoints of Arabic-capable LLMs, published on Hugging Face under
[HeshamSA](https://huggingface.co/HeshamSA). This repository is a landing page and index; the
weights live on Hugging Face. It is for anyone who wants to run these models on smaller hardware.

## Demo

There is no hosted demo. All checkpoints are grouped in the
[ArabicFP4 collection](https://huggingface.co/collections/HeshamSA/arabicfp4-6b29bb66f71e17886f65e4ba),
and each model page on Hugging Face lists its files.

## How it works

Each checkpoint is an existing instruction-tuned model quantized to a 4-bit floating-point
format. The model id names the base model, the format, and a calibration suffix. The files on
each model page include `hf_quant_config.json`, which records the producer as NVIDIA
TensorRT Model Optimizer (`modelopt` 0.45.0), the quantization algorithm, and that `lm_head`
and the token embeddings were left unquantized.

The suffixes (`msa`, `gulf`, `mixed`) are shown exactly as they appear in the ids. Two ids still
end in an underscore, because the id without it is taken by another repository.

## Models (31 distinct checkpoints in 48 repositories)

The 48 model ids below hold 31 distinct sets of weights. Within each family the three MXFP4
ids (`msa`, `gulf`, `mixed`) hold byte-identical files, and a few Qwen ids repeat the same
files; the ids are listed as published.

### ALLaM 7B Instruct (preview)

| Model | Format | Suffix in the id |
| :-- | :-- | :-- |
| [allam-7b-instruct-preview-mxfp4-gulf](https://huggingface.co/HeshamSA/allam-7b-instruct-preview-mxfp4-gulf) | MXFP4 | `gulf` |
| [allam-7b-instruct-preview-mxfp4-mixed](https://huggingface.co/HeshamSA/allam-7b-instruct-preview-mxfp4-mixed) | MXFP4 | `mixed` |
| [allam-7b-instruct-preview-mxfp4-msa](https://huggingface.co/HeshamSA/allam-7b-instruct-preview-mxfp4-msa) | MXFP4 | `msa` |
| [allam-7b-instruct-preview-nvfp4_awq_lite-gulf](https://huggingface.co/HeshamSA/allam-7b-instruct-preview-nvfp4_awq_lite-gulf) | NVFP4, AWQ (`awq_lite`) | `gulf` |
| [allam-7b-instruct-preview-nvfp4_awq_lite-mixed](https://huggingface.co/HeshamSA/allam-7b-instruct-preview-nvfp4_awq_lite-mixed) | NVFP4, AWQ (`awq_lite`) | `mixed` |
| [allam-7b-instruct-preview-nvfp4_awq_lite-msa](https://huggingface.co/HeshamSA/allam-7b-instruct-preview-nvfp4_awq_lite-msa) | NVFP4, AWQ (`awq_lite`) | `msa` |

### Aya 23 8B

| Model | Format | Suffix in the id |
| :-- | :-- | :-- |
| [aya-23-8b-mxfp4-gulf](https://huggingface.co/HeshamSA/aya-23-8b-mxfp4-gulf) | MXFP4 | `gulf` |
| [aya-23-8b-mxfp4-mixed](https://huggingface.co/HeshamSA/aya-23-8b-mxfp4-mixed) | MXFP4 | `mixed` |
| [aya-23-8b-mxfp4-msa](https://huggingface.co/HeshamSA/aya-23-8b-mxfp4-msa) | MXFP4 | `msa` |
| [aya-23-8b-nvfp4_awq_lite-gulf](https://huggingface.co/HeshamSA/aya-23-8b-nvfp4_awq_lite-gulf) | NVFP4, AWQ (`awq_lite`) | `gulf` |
| [aya-23-8b-nvfp4_awq_lite-mixed](https://huggingface.co/HeshamSA/aya-23-8b-nvfp4_awq_lite-mixed) | NVFP4, AWQ (`awq_lite`) | `mixed` |
| [aya-23-8b-nvfp4_awq_lite-msa](https://huggingface.co/HeshamSA/aya-23-8b-nvfp4_awq_lite-msa) | NVFP4, AWQ (`awq_lite`) | `msa` |

### Fanar 1 9B Instruct

| Model | Format | Suffix in the id |
| :-- | :-- | :-- |
| [fanar-1-9b-instruct-mxfp4-gulf](https://huggingface.co/HeshamSA/fanar-1-9b-instruct-mxfp4-gulf) | MXFP4 | `gulf` |
| [fanar-1-9b-instruct-mxfp4-mixed](https://huggingface.co/HeshamSA/fanar-1-9b-instruct-mxfp4-mixed) | MXFP4 | `mixed` |
| [fanar-1-9b-instruct-mxfp4-msa](https://huggingface.co/HeshamSA/fanar-1-9b-instruct-mxfp4-msa) | MXFP4 | `msa` |
| [fanar-1-9b-instruct-nvfp4_awq_lite-gulf](https://huggingface.co/HeshamSA/fanar-1-9b-instruct-nvfp4_awq_lite-gulf) | NVFP4, AWQ (`awq_lite`) | `gulf` |
| [fanar-1-9b-instruct-nvfp4_awq_lite-mixed](https://huggingface.co/HeshamSA/fanar-1-9b-instruct-nvfp4_awq_lite-mixed) | NVFP4, AWQ (`awq_lite`) | `mixed` |
| [fanar-1-9b-instruct-nvfp4_awq_lite-msa](https://huggingface.co/HeshamSA/fanar-1-9b-instruct-nvfp4_awq_lite-msa) | NVFP4, AWQ (`awq_lite`) | `msa` |

### Gemma 2 9B IT

| Model | Format | Suffix in the id |
| :-- | :-- | :-- |
| [gemma-2-9b-it-mxfp4-gulf](https://huggingface.co/HeshamSA/gemma-2-9b-it-mxfp4-gulf) | MXFP4 | `gulf` |
| [gemma-2-9b-it-mxfp4-mixed](https://huggingface.co/HeshamSA/gemma-2-9b-it-mxfp4-mixed) | MXFP4 | `mixed` |
| [gemma-2-9b-it-mxfp4-msa](https://huggingface.co/HeshamSA/gemma-2-9b-it-mxfp4-msa) | MXFP4 | `msa` |
| [gemma-2-9b-it-nvfp4-mixed](https://huggingface.co/HeshamSA/gemma-2-9b-it-nvfp4-mixed) | NVFP4 | `mixed` |
| [gemma-2-9b-it-nvfp4-msa](https://huggingface.co/HeshamSA/gemma-2-9b-it-nvfp4-msa) | NVFP4 | `msa` |
| [gemma-2-9b-it-nvfp4_awq_clip-mixed](https://huggingface.co/HeshamSA/gemma-2-9b-it-nvfp4_awq_clip-mixed) | NVFP4, AWQ (`awq_clip`) | `mixed` |
| [gemma-2-9b-it-nvfp4_awq_lite-gulf](https://huggingface.co/HeshamSA/gemma-2-9b-it-nvfp4_awq_lite-gulf) | NVFP4, AWQ (`awq_lite`) | `gulf` |
| [gemma-2-9b-it-nvfp4_awq_lite-mixed](https://huggingface.co/HeshamSA/gemma-2-9b-it-nvfp4_awq_lite-mixed) | NVFP4, AWQ (`awq_lite`) | `mixed` |
| [gemma-2-9b-it-nvfp4_awq_lite-mixed_](https://huggingface.co/HeshamSA/gemma-2-9b-it-nvfp4_awq_lite-mixed_) | NVFP4, AWQ (`awq_lite`) | `mixed_` |
| [gemma-2-9b-it-nvfp4_awq_lite-msa](https://huggingface.co/HeshamSA/gemma-2-9b-it-nvfp4_awq_lite-msa) | NVFP4, AWQ (`awq_lite`) | `msa` |

### Jais 2 8B Chat

| Model | Format | Suffix in the id |
| :-- | :-- | :-- |
| [jais-2-8b-chat-mxfp4-gulf](https://huggingface.co/HeshamSA/jais-2-8b-chat-mxfp4-gulf) | MXFP4 | `gulf` |
| [jais-2-8b-chat-mxfp4-mixed](https://huggingface.co/HeshamSA/jais-2-8b-chat-mxfp4-mixed) | MXFP4 | `mixed` |
| [jais-2-8b-chat-mxfp4-msa](https://huggingface.co/HeshamSA/jais-2-8b-chat-mxfp4-msa) | MXFP4 | `msa` |
| [jais-2-8b-chat-nvfp4_awq_lite-gulf](https://huggingface.co/HeshamSA/jais-2-8b-chat-nvfp4_awq_lite-gulf) | NVFP4, AWQ (`awq_lite`) | `gulf` |
| [jais-2-8b-chat-nvfp4_awq_lite-mixed](https://huggingface.co/HeshamSA/jais-2-8b-chat-nvfp4_awq_lite-mixed) | NVFP4, AWQ (`awq_lite`) | `mixed` |
| [jais-2-8b-chat-nvfp4_awq_lite-msa](https://huggingface.co/HeshamSA/jais-2-8b-chat-nvfp4_awq_lite-msa) | NVFP4, AWQ (`awq_lite`) | `msa` |

### Llama 3.1 8B Instruct

| Model | Format | Suffix in the id |
| :-- | :-- | :-- |
| [llama-3.1-8b-instruct-mxfp4-gulf](https://huggingface.co/HeshamSA/llama-3.1-8b-instruct-mxfp4-gulf) | MXFP4 | `gulf` |
| [llama-3.1-8b-instruct-mxfp4-mixed](https://huggingface.co/HeshamSA/llama-3.1-8b-instruct-mxfp4-mixed) | MXFP4 | `mixed` |
| [llama-3.1-8b-instruct-mxfp4-msa](https://huggingface.co/HeshamSA/llama-3.1-8b-instruct-mxfp4-msa) | MXFP4 | `msa` |
| [llama-3.1-8b-instruct-nvfp4_awq_lite-gulf](https://huggingface.co/HeshamSA/llama-3.1-8b-instruct-nvfp4_awq_lite-gulf) | NVFP4, AWQ (`awq_lite`) | `gulf` |
| [llama-3.1-8b-instruct-nvfp4_awq_lite-mixed](https://huggingface.co/HeshamSA/llama-3.1-8b-instruct-nvfp4_awq_lite-mixed) | NVFP4, AWQ (`awq_lite`) | `mixed` |
| [llama-3.1-8b-instruct-nvfp4_awq_lite-msa](https://huggingface.co/HeshamSA/llama-3.1-8b-instruct-nvfp4_awq_lite-msa) | NVFP4, AWQ (`awq_lite`) | `msa` |

### Qwen2.5 7B Instruct

| Model | Format | Suffix in the id |
| :-- | :-- | :-- |
| [qwen2.5-7b-instruct-mxfp4](https://huggingface.co/HeshamSA/qwen2.5-7b-instruct-mxfp4) | MXFP4 | (none) |
| [qwen2.5-7b-instruct-mxfp4-gulf](https://huggingface.co/HeshamSA/qwen2.5-7b-instruct-mxfp4-gulf) | MXFP4 | `gulf` |
| [qwen2.5-7b-instruct-mxfp4-mixed](https://huggingface.co/HeshamSA/qwen2.5-7b-instruct-mxfp4-mixed) | MXFP4 | `mixed` |
| [qwen2.5-7b-instruct-mxfp4-msa](https://huggingface.co/HeshamSA/qwen2.5-7b-instruct-mxfp4-msa) | MXFP4 | `msa` |
| [qwen2.5-7b-instruct-mxfp4-msa_](https://huggingface.co/HeshamSA/qwen2.5-7b-instruct-mxfp4-msa_) | MXFP4 | `msa_` |
| [qwen2.5-7b-instruct-nvfp4_awq_lite-gulf](https://huggingface.co/HeshamSA/qwen2.5-7b-instruct-nvfp4_awq_lite-gulf) | NVFP4, AWQ (`awq_lite`) | `gulf` |
| [qwen2.5-7b-instruct-nvfp4_awq_lite-mixed](https://huggingface.co/HeshamSA/qwen2.5-7b-instruct-nvfp4_awq_lite-mixed) | NVFP4, AWQ (`awq_lite`) | `mixed` |
| [qwen2.5-7b-instruct-nvfp4_awq_lite-msa](https://huggingface.co/HeshamSA/qwen2.5-7b-instruct-nvfp4_awq_lite-msa) | NVFP4, AWQ (`awq_lite`) | `msa` |

## Stack

NVIDIA TensorRT Model Optimizer (`modelopt` 0.45.0), safetensors, Hugging Face Hub.

## Run it locally

Download any checkpoint with the Hugging Face CLI:

```bash
pip install -U "huggingface_hub[cli]"
huggingface-cli download HeshamSA/gemma-2-9b-it-nvfp4-msa --local-dir gemma-2-9b-it-nvfp4-msa
```

Loading them needs an inference runtime with NVFP4 / MXFP4 support for checkpoints exported by
Model Optimizer.

## Project context

The models were published on Hugging Face in August 2026.

## Links

- Models: https://huggingface.co/HeshamSA
- Site: https://hesham-sa.github.io
