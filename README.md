# 🖋️ FLUX.2 Klein 4B Comic Illustration — High-Fidelity Diffusion Suite

[![Hugging Face Models](https://img.shields.io/badge/🤗%20Models-Hugging%20Face%20Hub-orange.svg?style=for-the-badge&logo=huggingface)](https://huggingface.co/models?search=itslenoid%2Fflux2-klein-4b-comic)
[![Base Model: FLUX.2-klein-4B](https://img.shields.io/badge/Base%20Model-FLUX.2--klein--4B-FF6B6B.svg?style=for-the-badge)](https://huggingface.co/black-forest-labs/FLUX.2-klein-4B)
[![Engine: Imaginator](https://img.shields.io/badge/Trained%20With-Imaginator-007AFF.svg?style=for-the-badge&logo=github)](https://github.com/project-kingmaker/imaginator)
[![Hardware: Apple Silicon](https://img.shields.io/badge/Apple%20Silicon-MLX%20%7C%20mflux-000000.svg?style=for-the-badge&logo=apple)](https://github.com/filipstrand/mflux)
[![Framework: PyTorch](https://img.shields.io/badge/PyTorch-Diffusers-ee4c2c.svg?style=for-the-badge&logo=pytorch)](https://github.com/huggingface/diffusers)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg?style=for-the-badge)](https://opensource.org/licenses/Apache-2.0)

> **A hardware-conscious, production-grade diffusion adaptation series engineered for high-contrast pen-and-ink comic illustration, dense crosshatching, and technical schematics — trained natively on Apple Silicon with [Imaginator](https://github.com/project-kingmaker/imaginator).**

---

## 🎯 Executive Summary

Modern 4B-parameter rectified flow transformer diffusion models — notably Black Forest Labs' **FLUX.2 Klein 4B** — have set new standards for prompt following and visual coherence. However, fine-tuning these architectures has traditionally remained locked behind prohibitive cloud GPU infrastructure (requiring 24 GB+ to 80 GB VRAM per accelerator). On local consumer hardware, developers face two severe bottlenecks:
1. **Vision-Language Auto-Captioning OOMs**: Multimodal vision encoders (e.g., SmolVLM, CLIP, SigLIP) cause sudden memory spikes (>8 GB) during dataset ingestion when handling standard-resolution training images.
2. **Diffusion Memory Pressure**: Full transformer fine-tuning easily exceeds consumer unified memory limits.

**`flux2-klein-4b-comic`** is an end-to-end demonstration of **hardware-conscious diffusion model adaptation and multi-scale weight distribution**:
- **Trained Natively on Apple Silicon**: Engineered end-to-end using [**`imaginator`**](https://github.com/project-kingmaker/imaginator) via Apple MLX and [**`mflux`**](https://github.com/filipstrand/mflux), running entirely within a 16 GB unified RAM budget.
- **The Token-Reduction Breakthrough**: Implemented a memory-engineered VLM auto-captioning pipeline that compresses visual tokens by **90%** (~1,000 → ~100 tokens), shrinking captioning peak VRAM from **>8 GB down to 1.2 GB** with zero out-of-memory crashes.
- **8-Bit Quantized Low-Rank Adaptation (QLoRA)**: Injected rank-16 LoRA adapters ($r=16, \alpha=16.0$) across single and double transformer blocks (cross-attention, self-attention, and MLP feedforward layers) with active gradient checkpointing on 8-bit quantized weights.
- **Multi-Scale Weight Synthesis**: Distributed as both a modular dynamic LoRA adapter (~99 MB) and three pre-fused standalone models ($1.0\times, 1.5\times, 2.0\times$ baked weights), providing zero-overhead inference across Apple MLX and CUDA `diffusers`.

---

## 📦 Model Family & Artifact Matrix

All model artifacts are open and hosted on the Hugging Face Hub:

| Model Variant | Hugging Face Repository | Format & Size | Adaptation Scale ($\alpha$) | Architectural Characteristics | Recommended Use Case |
|---|---|---|---|---|---|
| **📦 Dynamic LoRA** | [`itslenoid/flux2-klein-4b-comic-lora`](https://huggingface.co/itslenoid/flux2-klein-4b-comic-lora) | Safetensors / **~99 MB** | Configurable ($0.0 \le s \le 2.0$) | **Full Prompt Flexibility**: Preserves base model text comprehension; enables dynamic scale sweeping and multi-adapter stacking. | Custom adapter pipelines, runtime weight modulation, storage-constrained workflows. |
| **⚡ Standalone Fused 1.0x** | [`itslenoid/flux2-klein-4b-comic-fused-1x`](https://huggingface.co/itslenoid/flux2-klein-4b-comic-fused-1x) | Standalone Checkpoint / **~4B** | Baked $1.0\times$ baseline | **High Prompt Fidelity**: Strict adherence to complex compositional instructions. Clean contour lines, restrained crosshatching, neutral tonal balance. | Engineering schematics, technical diagrams, clean line art requiring strict prompt adherence. |
| **⚡ Standalone Fused 1.5x** | [`itslenoid/flux2-klein-4b-comic-fused-1.5x`](https://huggingface.co/itslenoid/flux2-klein-4b-comic-fused-1.5x) | Standalone Checkpoint / **~4B** | Baked $1.5\times$ amplified | **Balanced Style Saturation**: Pronounced pen-and-ink aesthetics, distinct crosshatching gradients, and stylized background blueprints while retaining subject clarity. | Graphic novel panels, character illustrations, developer & hacker workspace art. |
| **⚡ Standalone Fused 2.0x** | [`itslenoid/flux2-klein-4b-comic-fused-2x`](https://huggingface.co/itslenoid/flux2-klein-4b-comic-fused-2x) | Standalone Checkpoint / **~4B** | Baked $2.0\times$ heavy saturation | **Aggressive Style Dominance**: Maximum ink density, forceful conversion of mid-tones into binary hatching patterns, stark woodcut/engraving texture. | High-contrast noir comics, retro pulp graphic novels, heavy black-and-white ink drawings. |

---

## ⚔️ Stylistic & Behavioral Transformation: Base Model vs. Fine-Tuned Suite

| Prompt Motif | Base FLUX.2 Klein 4B | `flux2-klein-4b-comic` (Fine-Tuned Suite) |
|---|---|---|
| **Technical Workstation & Schematics**<br>_`"a software engineer at a multi-monitor workstation, detailed line art, crosshatching, technical schematics on the wall, high contrast"`_ | Renders a clean 3D digital illustration or photograph with soft shadows, smooth gradients, and colored interface elements. Background diagrams appear as blurred decorative rectangles without structural linework. | **Sharp Architectural Linework.** Generates dense, crisp pen-and-ink crosshatching across shadows and midtones. Replaces blurred backgrounds with sharp, legible circuit schematics, blueprints, and terminal windows. |
| **Hardware Lab / Soldering Bench**<br>_`"an engineer at a soldering bench, intricate technical blueprints, fine ink crosshatching"`_ | Produces photorealistic textures with plastic sheen, soft ambient occlusion, and subtle depth-of-field blur on tools. | **Graphic Novel Aesthetic.** Crisp binary ink contours, hand-drawn stippling, and stark chiaroscuro lighting. Soldering equipment and breadboards are rendered with technical drafting precision. |
| **Cyberpunk Character Portrait**<br>_`"a hacker wearing a headset in a server room, dramatic shadows, deep blacks, comic panel"`_ | Generates cinematic lighting with bloom, ambient neon color casts, and photorealistic skin textures. | **High-Contrast Noir Comic.** Eliminates color contamination; translates volumetric lighting into dense directional ink hatching, dramatic rim lighting, and graphic novel panel framing. |

---

## 🔬 Engineering Deep Dive: The Imaginator Engine & Pipeline

The entire training lifecycle — from raw, uncurated images to multi-scale quantized fused checkpoints — was orchestrated natively on Apple Silicon using [**`imaginator`**](https://github.com/project-kingmaker/imaginator).

```
┌────────────────────────────────────────────────────────────────────────┐
│                      Raw Image Curation Layer                          │
│            (Multi-source technical drawings & ink art)                │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│             Stage 1: Dataset Normalization Engine                      │
│   - Center-crop to 1:1 aspect ratio                                    │
│   - Lanczos anti-aliasing resampling to 512×512                        │
│   - Grayscale conversion for consistent tonal distribution             │
│   - Collision-free atomic staging (`image1.jpeg`, `image2.jpeg`...)    │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│             Stage 2: Token-Optimized VLM Captioning                    │
│   - SmolVLM-256M 4-bit vision-language inference on Apple Metal        │
│   - Pre-scaling constraint: 224px input dimension                      │
│   - Visual token compression: ~1,000 tokens → ~100 tokens              │
│   - Peak VRAM footprint: >8 GB → 1.2 GB (Zero OOM on 16 GB UMA)        │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│             Stage 3: 8-Bit QLoRA Fine-Tuning (mflux)                   │
│   - Base: FLUX.2 Klein 4B quantized to 8-bit                           │
│   - Low-Rank Adaptation: Rank r = 16, Scale α = 16.0                   │
│   - Targeted: Single & Double Transformer Blocks (Cross/Self/MLP)     │
│   - Gradient checkpointing + Low-RAM MLX execution                     │
│   - AdamW (η = 1e-4), Timestep Range [4, 45], Steps = 500              │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│             Stage 4: Mathematical LoRA Fusion & Packaging              │
│                 W_fused = W_0 + (α · s / r) * (B × A)                  │
└───────────────┬───────────────────┬───────────────────┬────────────────┘
                │                   │                   │
                ▼                   ▼                   ▼
        ┌───────────────┐   ┌───────────────┐   ┌───────────────┐
        │  Fused 1.0x   │   │  Fused 1.5x   │   │  Fused 2.0x   │
        │ Standalone 4B │   │ Standalone 4B │   │ Standalone 4B │
        │ (High Prompt) │   │ (Balanced)    │   │ (Heavy Noir)  │
        └───────────────┘   └───────────────┘   └───────────────┘
```

### The Token-Reduction Breakthrough

When running vision-language models (such as SmolVLM, Qwen2-VL, or LLaVA) on Apple Silicon unified memory via MLX, standard high-resolution image inputs trigger an exponential token expansion in the vision transformer encoder:

$$\text{Tokens}_{\text{visual}} = \left(\frac{H_{\text{img}}}{P}\right) \times \left(\frac{W_{\text{img}}}{P}\right)$$

Where $P$ is the patch size (typically 14 or 16 pixels). For an unconstrained image, this produces over 1,000 visual tokens, leading to quadratic attention memory allocations ($\mathcal{O}(N^2)$) that spike VRAM beyond 8 GB and instantly trigger kernel panics or process termination on 16 GB machines.

**Imaginator's Mitigation Strategy:**
1. **Geometric Pre-Scaling**: Downscales images to an optimal 224px envelope before passing them to the SmolVLM vision encoder.
2. **Token Clamping**: Limits generated visual tokens to $\le 100$ tokens while retaining complete semantic awareness of pen-and-ink linework, technical schematics, and character postures.
3. **Memory Profile**: Peak VRAM remains capped at **1.2 GB**, enabling stable, unattended batch captioning across hundreds of dataset images.

### Mathematical Weight Fusion Mechanics

While dynamic LoRA adapters allow runtime flexibility, injecting adapter tensors at inference incurs non-trivial computation overhead:

$$h = W_0 x + \Delta W x = W_0 x + \frac{\alpha \cdot s}{r} (B A) x$$

To achieve zero-overhead inference in production, Imaginator bakes the learned low-rank matrices directly into the base model weights at specific scaling multipliers ($s \in \{1.0, 1.5, 2.0\}$):

$$W_{\text{fused}} = W_0 + \left(\frac{\alpha \cdot s}{r}\right) (B \times A)$$

Where:
- $W_0 \in \mathbb{R}^{d \times k}$: Base transformer weights (FLUX.2 Klein 4B).
- $B \in \mathbb{R}^{d \times r}, A \in \mathbb{R}^{r \times k}$: Learned low-rank matrices ($r = 16$).
- $\alpha = 16.0$: LoRA alpha scaling factor.
- $s$: Target style intensity multiplier ($1.0\times, 1.5\times, 2.0\times$).

The fused checkpoints are saved as self-contained Safetensors, requiring zero secondary weights or custom merge code at runtime.

### Technical Hyperparameters & Specifications

| Hyperparameter / Dimension | Specification | Notes |
|---|---|---|
| **Base Architecture** | `black-forest-labs/FLUX.2-klein-4B` | 4B Rectified Flow Transformer |
| **Quantization Scheme** | 8-bit (`quantize: 8`) | Keeps training within 16 GB UMA |
| **LoRA Rank ($r$)** | `16` | Captures intricate crosshatching detail |
| **LoRA Scaling Factor ($\alpha$)** | `16.0` | Balanced ratio ($\alpha / r = 1.0$) |
| **Target Projections** | Single & Double Transformer Blocks | Self-attention, cross-attention, MLP feedforward |
| **Dataset Resolution** | $512 \times 512$ (Lanczos Resampled) | Square 1:1 training resolution |
| **Optimizer & Learning Rate** | AdamW, $\eta = 1\times 10^{-4}$ | Decayed across training trajectory |
| **Training Steps** | $500$ Steps (Batch Size = 1) | Optimal loss plateau reached at step 450 |
| **Guidance Scale (Training)** | `4.0` | Enforces strong text alignment |
| **Diffusion Timestep Range** | $t \in [4, 45]$ | Focuses learning on structural and texture steps |
| **Memory Optimization** | Gradient Checkpointing + Low-RAM flag | Stabilizes unified memory consumption |

---

## 🚀 Quickstart & Inference Guide

### 1. Apple Silicon Native Inference via `mflux`

Install `mflux`:

```bash
pip install -U mflux
```

#### Option A: Running Standalone Fused Weights (Fastest, Zero Merge Overhead)

Point directly to any of the pre-fused checkpoints:

```bash
# Baseline 1.0x
mflux-generate-flux2 \
  --model itslenoid/flux2-klein-4b-comic-fused-1x \
  --prompt "a black and white comic illustration of a software engineer at a multi-monitor workstation, detailed line art, crosshatching, technical schematics on the wall, high contrast" \
  --steps 30 \
  --guidance 1.0 \
  --low-ram \
  --output comic_1x.png \
  --seed 42

# Amplified 1.5x (Rich ink shading)
mflux-generate-flux2 \
  --model itslenoid/flux2-klein-4b-comic-fused-1.5x \
  --prompt "a black and white comic illustration of an engineer soldering a custom PCB, detailed linework, circuit diagrams, dramatic shadows" \
  --steps 30 \
  --guidance 1.0 \
  --low-ram \
  --output comic_1.5x.png \
  --seed 42
```

#### Option B: Running Dynamic LoRA Adapter with Custom Scale

Inject the standalone LoRA adapter onto the base model at runtime:

```bash
mflux-generate-flux2 \
  --model black-forest-labs/FLUX.2-klein-4B \
  --lora-paths itslenoid/flux2-klein-4b-comic-lora/comic-illustration-lora.safetensors \
  --lora-scales 1.25 \
  --prompt "a black and white comic illustration of a robotics laboratory, blueprints on the wall, dense crosshatching, ink stippling" \
  --steps 30 \
  --guidance 1.0 \
  --low-ram \
  --output comic_dynamic_lora.png \
  --seed 42
```

---

### 2. Linux / CUDA Inference via PyTorch `diffusers`

Install `diffusers` and PyTorch:

```bash
pip install -U torch diffusers transformers accelerate
```

#### Option A: Standalone Fused Checkpoint

```python
import torch
from diffusers import FluxPipeline

# Load standalone fused checkpoint directly
pipe = FluxPipeline.from_pretrained(
    "itslenoid/flux2-klein-4b-comic-fused-1.5x",
    torch_dtype=torch.bfloat16
).to("cuda")

prompt = (
    "a black and white comic illustration of an engineer at a soldering workstation, "
    "surrounded by retro electronic hardware, intricate technical blueprints pinned to the wall, "
    "detailed ink linework, fine crosshatching, dramatic chiaroscuro lighting"
)

image = pipe(
    prompt=prompt,
    num_inference_steps=30,
    guidance_scale=3.5,
    height=1024,
    width=1024,
).images[0]

image.save("comic_soldering_fused.png")
```

#### Option B: Dynamic LoRA Merging at Runtime

```python
import torch
from diffusers import FluxPipeline

# Load base model
pipe = FluxPipeline.from_pretrained(
    "black-forest-labs/FLUX.2-klein-4B",
    torch_dtype=torch.bfloat16
).to("cuda")

# Attach and fuse LoRA adapter dynamically
pipe.load_lora_weights(
    "itslenoid/flux2-klein-4b-comic-lora",
    weight_name="comic-illustration-lora.safetensors"
)
pipe.fuse_lora(lora_scale=1.2)

prompt = (
    "a black and white comic illustration of a developer working late, "
    "mechanical keyboards, wire schematics, fine crosshatching, sharp ink lines"
)

image = pipe(
    prompt=prompt,
    num_inference_steps=30,
    guidance_scale=3.5,
    height=1024,
    width=1024,
).images[0]

image.save("comic_developer_lora.png")
```

---

## 🎨 Prompt Engineering & Style Trigger Lexicon

To activate the dense hatching and schematic elements encoded within the weights, structure prompts using the following keyword taxonomy:

### 1. Primary Style Anchors (Required)
- `black and white comic illustration`
- `pen and ink`, `comic panel`, `graphic novel style`

### 2. Linework & Shading Modifiers
- `detailed line art`, `dense crosshatching`, `fine ink linework`
- `stippling`, `dramatic shadows`, `deep blacks`, `chiaroscuro lighting`
- `woodcut texture`, `engraving lines`, `ink wash shading`

### 3. Technical Background Modifiers
- `technical schematics on the wall`, `intricate circuit diagrams`
- `architectural blueprints in background`, `flowcharts and code listings`
- `server racks`, `soldering station`, `multi-monitor workstation`

### Recommended Hyperparameters

| Runtime | Guidance Scale | Inference Steps | Target Resolutions |
|---|---|---|---|
| **Apple MLX (`mflux`)** | `1.0` (Default rectified flow) | `25` – `35` steps | `1024×1024`, `1024×768`, `768×1024` |
| **PyTorch (`diffusers`)** | `3.0` – `3.5` | `30` – `40` steps | `1024×1024`, `1024×768`, `768×1024` |

---

## 💼 Technical Competencies Demonstrated

This project demonstrates core competencies across modern generative AI, diffusion architectures, and hardware-constrained systems engineering:

- **Hardware-Conscious Diffusion Fine-Tuning**: Eliminating datacenter cloud GPU dependencies by executing end-to-end 4B diffusion fine-tuning natively on consumer Apple Silicon (16 GB UMA).
- **Vision-Language Memory Optimization**: Resolving attention memory explosions in multimodal vision encoders via geometric pre-scaling and token reduction ($\sim 90\%$ token compression, $>8\text{ GB} \to 1.2\text{ GB}$ VRAM).
- **Parameter-Efficient Adaptation (QLoRA)**: Designing rank-16 projection injection across single and double transformer blocks of rectified flow models under 8-bit quantization.
- **Multi-Scale Weight Synthesis & Packaging**: Direct mathematical baking of learned low-rank adapters into base transformer weights across multiple scale benchmarks ($1.0\times, 1.5\times, 2.0\times$) for zero-overhead inference.
- **Cross-Framework Ecosystem Support**: Producing production-ready distribution artifacts verified across Apple Metal (`mflux`) and Linux CUDA (`diffusers`).

---

## 📁 Repository Structure

```
.
└── README.md                 # Technical overview, engineering deep dive & showcase
```

### Upstream Ecosystem Repositories
- **Training Engine**: [`project-kingmaker/imaginator`](https://github.com/project-kingmaker/imaginator)
- **Reference LLMOps Showcase**: [`project-kingmaker/llama3.2-3b-ninjutsu`](https://github.com/project-kingmaker/llama3.2-3b-ninjutsu)
- **Dataset**: [`itslenoid/comic-illustration-dataset`](https://huggingface.co/datasets/itslenoid/comic-illustration-dataset)

---

## 📚 References & Acknowledgments

- **Training & Data Pipeline**: [project-kingmaker/imaginator](https://github.com/project-kingmaker/imaginator)
- **Base Architecture**: [black-forest-labs/FLUX.2-klein-4B](https://huggingface.co/black-forest-labs/FLUX.2-klein-4B)
- **Apple Silicon Diffusion Engine**: [filipstrand/mflux](https://github.com/filipstrand/mflux)
- **Apple ML Framework**: [Apple Machine Learning Research (MLX)](https://github.com/ml-explore/mlx)
- **Vision Model**: [HuggingFaceTB/SmolVLM-256M-Instruct](https://huggingface.co/HuggingFaceTB/SmolVLM-256M-Instruct)
- **Diffusion Ecosystem**: [Hugging Face Diffusers](https://github.com/huggingface/diffusers)

---

## 📄 License

The code and documentation in this repository are licensed under the **[Apache 2.0 License](https://opensource.org/licenses/Apache-2.0)**.
The underlying model weights inherit the license terms of [FLUX.2-klein-4B](https://huggingface.co/black-forest-labs/FLUX.2-klein-4B).
