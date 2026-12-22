# Muse Glimmer 1.5-30B Splash offline kit

A mirror of everything needed to bring up [Splash](https://github.com/incoai/splash)
with **Muse Glimmer 1.5-30B** on a Mac that cannot reach `huggingface.co`, reassembled
from GitHub release assets.

Upstream sources (versions of record):

| Component | Source | SHA-256 |
| --- | --- | --- |
| Packed INT4 DFlash2 draft | [`meta-models/Muse-Glimmer-1.5-30B-INT4-assistant`](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-INT4-assistant) → `model.safetensors` | `65247c973f2469b9766c89d3792a57f58977aef0231b0509dab86810ba5d962e` |
| Target, INT4 Q4_K | [`meta-models/Muse-Glimmer-1.5-30B-GGUF`](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF) → `Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf` | `ded20b3bb3e98b9872a53e6e4c59b4b2e4c77d793c9559ac5c534d415addeb91` |
| Vision projector | same repo → `mmproj-Muse-Glimmer-1.5-30B-INT4.gguf` | `7b7ccaf0d05732d42c6c41add16616086cffdf426c7c55b9460db82429da2827` |

GitHub caps a release asset at 2 GiB, so the 15.7 GB target is split into
1,992,294,400-byte parts (last part shorter). The mmproj (1.66 GB) and the
draft (1.75 GB) ship unsplit. `config.json` for the draft (plus its
`packed_quant_config.json`) and for the base model live in this repository
at the paths shown below.

## 1. Get the parts

```sh
mkdir -p ~/splash-kit/Muse-Glimmer-1.5-30B-INT4-assistant ~/splash-kit/Muse-Glimmer-1.5-30B-GGUF
cd ~/splash-kit
gh release download v1 --repo jeffreylunt/muse-glimmer-1.5-30b-splash-offline-kit
```

No `gh`? Every file is also a plain URL:

    https://github.com/jeffreylunt/muse-glimmer-1.5-30b-splash-offline-kit/releases/download/v1/<part-name>

## 2. Reassemble and verify

```sh
cd ~/splash-kit
cat Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf.part-* > Muse-Glimmer-1.5-30B-GGUF/Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf
mv mmproj-Muse-Glimmer-1.5-30B-INT4.gguf Muse-Glimmer-1.5-30B-GGUF/
mv Muse-Glimmer-1.5-30B-INT4-assistant-model.safetensors Muse-Glimmer-1.5-30B-INT4-assistant/model.safetensors

# config.json for each model (from the repo, not the release)
curl -fsSL -o Muse-Glimmer-1.5-30B-INT4-assistant/config.json \
  https://raw.githubusercontent.com/jeffreylunt/muse-glimmer-1.5-30b-splash-offline-kit/main/Muse-Glimmer-1.5-30B-INT4-assistant/config.json
curl -fsSL -o Muse-Glimmer-1.5-30B-INT4-assistant/packed_quant_config.json \
  https://raw.githubusercontent.com/jeffreylunt/muse-glimmer-1.5-30b-splash-offline-kit/main/Muse-Glimmer-1.5-30B-INT4-assistant/packed_quant_config.json
curl -fsSL -o Muse-Glimmer-1.5-30B-GGUF/config.json \
  https://raw.githubusercontent.com/jeffreylunt/muse-glimmer-1.5-30b-splash-offline-kit/main/Muse-Glimmer-1.5-30B-GGUF/config.json

shasum -a 256 Muse-Glimmer-1.5-30B-GGUF/Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf \
  Muse-Glimmer-1.5-30B-GGUF/mmproj-Muse-Glimmer-1.5-30B-INT4.gguf \
  Muse-Glimmer-1.5-30B-INT4-assistant/model.safetensors
```

The 3 hashes must match the table above. Do not continue if they do not.

## 3. Install Splash (Homebrew, from GitHub — no Hugging Face involved)

```sh
brew install incoai/tap/splash
```

Muse Glimmer 1.5 needs Splash **1.9.0 or newer** (first version with the
family; 1.9.1 adds the 4-bit KV cache and the packed INT4 draft support used
here). Apple silicon M3 or newer (M4 works with the official build), macOS
26.4+. The target + draft + mmproj total ~19.1 GB of weights, so a 32 GB+
Mac is recommended; 24 GB is tight and may need a smaller context. The
model and draft together exceed the memory of a 16 GB Mac.

## 4. Prepare the model offline

`splash serve --model` takes Hub repo IDs, so local files go through the
installer's public entry point (`splash serve` would otherwise ask the Hub):

```sh
ROOT="$(brew --prefix splash)/libexec"
cd ~/splash-kit
PYTHONPATH="$ROOT" "$ROOT/python/bin/python3" -P -c '
from install.local import prepare_local_model
print(prepare_local_model(
    "Muse-Glimmer-1.5-30B-GGUF/Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf",
    draft="Muse-Glimmer-1.5-30B-INT4-assistant",
    mmproj="Muse-Glimmer-1.5-30B-GGUF/mmproj-Muse-Glimmer-1.5-30B-INT4.gguf",
))'
```

It prints the prepared model directory. For text only, drop `mmproj=` and
add `language_only=True`.

## 5. Serve

```sh
ROOT="$(brew --prefix splash)/libexec"
PYTHONPATH="$ROOT" "$ROOT/python/bin/python3" -P -m server.server \
    "<prepared directory from step 4>" \
    --model meta-models/Muse-Glimmer-1.5-30B-GGUF:INT4-Q4_K --binary "$ROOT/engine/splash" --port 8000
```

Open <http://127.0.0.1:8000>, or `splash opencode` / `splash hermes` / `splash claude`.

## Notes

- The draft directory must hold `config.json` and the `model.safetensors`
  together — that is the layout above.
- Splash refuses whole-BF16/F16/F32 GGUFs; the INT4 Q4_K target is Meta's
  own quantized GGUF checkpoint, matching what production serves.
- M1/M2 Macs: official Splash never runs there. Use the `paperniuk/splash` m1
  port (<https://github.com/paperniuk/splash>) and the same prepare/serve
  flow with that build's `ROOT`.
- If the Mac can reach the Hub even once, none of this is needed:
  `splash serve --model meta-models/Muse-Glimmer-1.5-30B-GGUF:INT4-Q4_K`
  downloads the same files itself.
- Upstream engine docs: <https://github.com/incoai/splash> — DEVELOPMENT.md,
  sections "Local model files" and "Drafts".
