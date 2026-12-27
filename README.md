# ShunyaVoice v1

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Kshitij2703/Shunya-audio/blob/main/demo_colab.ipynb)
[![Hugging Face](https://img.shields.io/badge/HuggingFace-Kshitij271%2FShunyaVoice--v1-yellow)](https://huggingface.co/Kshitij271/ShunyaVoice-v1)
[![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

**ShunyaVoice v1** is a lightweight (~42M parameters, ~83 MB FP16), 100% clean-room multilingual Text-to-Speech model trained **from scratch** on commercial-safe datasets (`CC-BY-4.0` / `ODbL 1.0`). It runs on **pure CPU** with no GPU required and supports **English, Hindi, and Marathi** (male & female voices) with **inline emotion switching**.

Model weights are hosted on Hugging Face ([Kshitij271/ShunyaVoice-v1](https://huggingface.co/Kshitij271/ShunyaVoice-v1)) and **download automatically** on first run.

## Highlights
- **3 Languages, 6 Voices:** English (`en`), Hindi (`hi`), Marathi (`mr`) — `female` and `male` for each.
- **Inline Emotion & Dialogue Tags:** Mix moods and speakers inside a single line (`[happy]`, `[sad]`, `[angry]`, `[surprised]`, `[worried]`, `[whisper]`, `[breath]`, `[pause]`, `[male]`, `[female]`).
- **Compact & CPU-Friendly:** ~83 MB total weights (`voice.pt` 59 MB + `vocoder.pt` 22 MB + `melody.pt` 4.2 MB), pure PyTorch CPU.
- **100% Clean-Room & Commercial-Safe:** Zero pretrained third-party TTS weights, zero non-commercial (`NC`) datasets. Licensed under **Apache-2.0**.

## Architecture
| Component | Params | Size (FP16) | Role |
| :--- | :---: | :---: | :--- |
| `AcousticFlowV1` (`voice.pt`) | 29.6M | 59.2 MB | Multilingual 79-phoneme conditional flow-matching mel generator |
| `Vocos37V5` (`vocoder.pt`) | 11.3M | 22.6 MB | 24 kHz 4×-COLA ConvNeXt iSTFT vocoder |
| `ProsodyFlowV1` (`melody.pt`) | 2.2M | 4.4 MB | Lightweight flow-matching melody & timing add-on |

## Quickstart

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Command Line
```bash
# Hindi
python3 shunya.py "नमस्ते! आज मौसम बहुत अच्छा है, चलो बाहर घूमने चलते हैं।" --lang hi --voice female --out hi.wav

# Marathi
python3 shunya.py "नमस्कार! आज हवामान खूप छान आहे, चला बाहेर फिरायला जाऊया." --lang mr --voice male --out mr.wav

# English
python3 shunya.py "Hello! The weather is lovely today, let us go out for a walk." --lang en --voice female --out en.wav

# Inline emotion switching
python3 shunya.py "[sad] I thought it was all over... [breath] [very happy] But we actually did it!" --lang en --voice female --out emo.wav

# Fast CPU mode (8 ODE steps)
python3 shunya.py "Our new AI TTS engine runs on a normal CPU." --lang en --voice male --fast --out fast.wav
```

### 3. Python API
```python
import shunya

tts = shunya.Shunya()  # auto-loads weights from current folder (or pass hf_repo="Kshitij271/ShunyaVoice-v1")
wav = tts.say("[happy] अरे वा! तुझी निवड झाली हे ऐकून खूप आनंद झाला!", lang="mr", voice="male")
shunya.save("out.wav", wav)
```

## Supported Inline Tags
- **Emotions:** `[neutral]`, `[happy]`, `[very happy]`, `[excited]`, `[sad]`, `[tearful]`, `[angry]`, `[fearful]`, `[disgusted]`, `[surprised]`, `[worried]`, `[tender]`, `[thoughtful]`, `[curious]`, `[confident]`, `[embarrassed]`, `[nervous]`
- **Delivery & Speakers:** `[whisper]`, `[normal]`, `[breath]`, `[pause]`, `[stammering]`, `[male]`, `[female]`

## Roadmap
- **v1.0 (Current):** Clean-room base release (EN / HI / MR, 6 voices, inline emotions, CPU PyTorch).
- **v1.1 (In Progress):** Fine-tuned `Vocos37V5` vocoder on generated mels to further reduce vocoder sheen.
- **v1.2 (Planned):** 4-step shortcut distillation + INT8 ONNX export for 3×–5× real-time CPU & browser WASM inference.

## License
Apache-2.0 — free for both personal and commercial use.
