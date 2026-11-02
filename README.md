# Transformer Architecture Atlas

A single-file, static HTML atlas of Transformer architectures — from the 2017 original to the open models of 2026. Open any model and see its architecture drawn block by block, with explanations, the maths, worked numeric examples, and interview questions.

No build step, no dependencies, no server. Just open the HTML file.

## Contents

- [Quick start](#quick-start)
- [What's inside](#whats-inside)
- [Using the atlas](#using-the-atlas)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Printing to A4](#printing-to-a4)
- [Model families](#model-families)
- [How it works](#how-it-works)
- [Adding a model](#adding-a-model)
- [Data sources](#data-sources)
- [File layout](#file-layout)

## Quick start

```bash
open "Transformer Architecture Atlas.html"
```

Or double-click the file. It runs entirely in the browser.

## What's inside

- **60+ models** across 7 families: decoder-only LLMs, encoders, encoder–decoders, vision-language models, vision transformers, speech/audio, and world models (JEPA).
- **Block-by-block diagrams** with layer counts, residual paths, and cross-attention wires.
- **Per-block explanations**: what it does, the maths, a spec table with the real model's numbers, and a step-by-step worked example on a shared toy input (`d = 4`, 2 heads of size 2, weights rounded to 0.1).
- **Interview questions with answers** at both the model and block level.
- **Search and family filters** in the model index.
- **Light / dark / auto** themes.
- **A4 print study sheet** via `Ctrl/Cmd+P`.

## Using the atlas

1. Pick a model from the left index, or start from a family or milestone on the landing page.
2. Click any block in the flowchart to open the **Explain** panel on the right.
3. Read the idea, the maths, and the worked example. Step between blocks with `j` / `k`.
4. Open the interview questions to test yourself.

Switching models automatically closes the previous model's explainer panel.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `1` | Toggle the left panel (model index) |
| `2` | Toggle the right panel (explainer) |
| `j` / `↓` | Next block |
| `k` / `↑` | Previous block |
| `Esc` | Close the open panel |
| `Ctrl/Cmd + P` | Print the active model as an A4 study sheet |

Shortcut hints also appear in the bottom status bar.

## Printing to A4

With a model open, press `Ctrl/Cmd+P` (or use the browser menu). The print layout includes:

- model name, organisation, year, tags and key specs;
- what makes the model distinctive and how it was trained;
- the **architecture diagram**, scaled to fit an A4 page;
- every block's role, spec table, description, formula and **worked calculation steps** (input/output matrices included);
- model-level and per-block **interview questions with answers**.

The on-screen workbench is hidden while printing; only the study sheet is printed.

## Model families

| Family | Examples |
| --- | --- |
| Decoder-only LLMs | GPT-3, Llama, Mixtral, DeepSeek-V3/R1, Qwen 3.5 |
| Encoder-only | BERT, RoBERTa, DeBERTa |
| Encoder–Decoder | T5, Whisper |
| Vision-Language | CLIP, LLaVA, Qwen2-VL |
| Vision Transformers | ViT, Swin, DINOv2 |
| Speech & Audio | wav2vec 2.0, Whisper |
| World models | I-JEPA, V-JEPA 2 |

## How it works

The page ships a tiny numeric world: a 15-word vocabulary, 4×4 image patches, and 4 audio frames. Every block has a `compute()` function that takes the previous block's actual output and returns the next one, so a single toy input is traced end to end. The explanatory text, formulas and worked steps are generated from the same data used to draw the diagram.

## Adding a model

Model entries live in the `M` array in the script. Each entry picks an architecture template (`tpl`) and a set of options; the template expands into the block graph, and the shared block library supplies the explanations and maths. Add an entry, then reload — there is no build step.

## Data sources

Specs come from each model's paper or model card. Closed models (GPT-4/5, Claude, Gemini) do not publish their architectures. Coverage extends to releases up to November 2026; 2025–26 specs come from model cards and technical reports.

## File layout

```
README.md
Transformer Architecture Atlas.html   # the whole app: markup, styles, data and logic
```

## License

Add a license of your choice. The atlas content is provided for study and reference.
