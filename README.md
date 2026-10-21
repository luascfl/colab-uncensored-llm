# Run an uncensored LLM on free Google Colab

Two notebooks that download an "abliterated" (refusals removed) Llama 3.1 8B to your Google Drive, then chat with it on Colab's free T4 GPU. No local GPU, no API key, no Hugging Face account.

| Step | Notebook | Open |
|---|---|---|
| 1. Download the model into your Drive (once) | `01_download_to_drive.ipynb` | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/oyekamal/colab-uncensored-llm/blob/main/notebooks/01_download_to_drive.ipynb) |
| 2. Chat with it from Drive | `02_chat.ipynb` | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/oyekamal/colab-uncensored-llm/blob/main/notebooks/02_chat.ipynb) |

## Quick start

1. Open notebook 1, run all cells, and approve the Google Drive prompt. The default file is about 5.7 GB and lands in `My Drive/models/`.
2. Open notebook 2. Set **Runtime → Change runtime type → T4 GPU**, run all cells, and type into the `You:` box. Type `quit` to stop.

## What you get

- Model: [`mlabonne/Meta-Llama-3.1-8B-Instruct-abliterated-GGUF`](https://huggingface.co/mlabonne/Meta-Llama-3.1-8B-Instruct-abliterated-GGUF), quant `Q5_K_M` (5.73 GB).
- Runtime: [`llama-cpp-python`](https://github.com/abetlen/llama-cpp-python) with all layers on the GPU.
- Abliteration finds the direction in the model's activations that drives refusals and removes it from the weights. No retraining. The model keeps its general ability but stops declining many requests.

## Use a different model

Edit two lines in notebook 1:

```python
REPO  = "mlabonne/Meta-Llama-3.1-8B-Instruct-abliterated-GGUF"  # any GGUF repo on Hugging Face
QUANT = "q5_k_m"                                                  # q4_k_m is smaller, q8_0 is bigger
```

Sizes to expect on the free tier (T4, 16 GB VRAM, 15 GB Drive):

| Model size | Quant | File | Fits T4? |
|---|---|---|---|
| 8B | Q4_K_M | ~4.9 GB | yes |
| 8B | Q5_K_M | ~5.7 GB | yes (default) |
| 8B | Q8_0 | ~8.5 GB | yes, tight on Drive |
| 70B | any | 25 GB+ | no. Needs Colab Pro with an A100 and more Drive space |

Notebook 2 loads the first `.gguf` it finds in `My Drive/models/`. Set `MODEL` to a path if you keep several.

## Known problems

- **`libcudart.so.12: cannot open shared object file`**: Colab's current image ships CUDA 13, and the prebuilt `llama-cpp-python` wheel wants CUDA 12. Notebook 2 installs `nvidia-cuda-runtime-cu12` and `nvidia-cublas-cu12` and preloads them before importing. If you build your own cell, keep that step.
- **No GPU available**: free-tier T4s are not guaranteed. Try again later, or switch runtime type and back.
- **Drive full**: free Drive is 15 GB. Delete old files or pick a smaller quant.
- **Session ends**: Colab disconnects after idle time. Your model stays in Drive. Rerun notebook 2.

## Driving Colab from Claude Code (optional)

You can run the same steps from [Claude Code](https://claude.com/claude-code) with the `mcp-colab-gpu` MCP server. It allocates a Colab GPU, runs Python on it, and can copy files to and from Drive. Things we hit:

- The package does not pin its `mcp` dependency, and `mcp` 2.x breaks it on start. Register it with the pin:
  ```
  claude mcp add --scope user colab-gpu -- uvx --with 'mcp<2' mcp-colab-gpu
  ```
  The first call opens a browser window for Google OAuth.
- Its `drive_save` / `drive_fetch` options time out on a single 5.7 GB file ("Timed out waiting for kernel execution to finish"). Splitting the file into 1 GB parts (`split -b 1000M`) and saving the parts worked. Rejoin with `cat part* > model.gguf`.
- Free Colab allows one runtime at a time. A new request returns HTTP 412 until the previous job has finished and released its runtime.
- Background jobs cannot use `drive_save`.

## What was tested

Tested on 2026-10-21 on a free Colab T4 (driver 580, CUDA 13.0, Python 3.13, `llama-cpp-python` 0.3.36):

- Downloading the 5.73 GB `Q5_K_M` file from Hugging Face (about 80 seconds) and saving it to Drive: worked, file size matched the listing.
- Loading it with the CUDA fix above and getting a chat reply: worked.

Not tested: generation speed, how much VRAM it uses, and refusal behaviour. The two notebooks in this repo are tidied versions of the steps above. They have not been run end to end as published, so if one breaks, please open an issue.

## Responsible use

An uncensored model will answer things a standard assistant declines. You are responsible for what you do with its output. Do not use it to harm people, to break the law, or to produce content that exploits anyone. This repo is for testing and research.

## Licences

- Notebooks and README: MIT (see `LICENSE`).
- The model is **not** part of this repo. Llama 3.1 weights are under the [Llama 3.1 Community License](https://github.com/meta-llama/llama-models/blob/main/models/llama3_1/LICENSE). The abliterated version is a derivative by [mlabonne](https://huggingface.co/mlabonne). Read both before using it in a product.
