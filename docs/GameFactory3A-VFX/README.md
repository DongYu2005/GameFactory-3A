# 3AGameFactory-VFX: Recovering Executable Effect Trees from Text and Video

<p align="center">
  <a href="https://arxiv.org/abs/2612.03822"><img src="https://img.shields.io/badge/arXiv-2612.03822-b31b1b?style=flat-square&logo=arxiv" alt="arXiv 2612.03822" /></a>
  <a href="https://huggingface.co/datasets/dongyu2005/Inverse-VFX"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20Dataset-Inverse--VFX-ffd21e?style=flat-square" alt="Inverse-VFX on Hugging Face" /></a>
</p>

## Overview

Real-time visual effects (VFX) are everywhere in games and film, but generating them is still hard. Video generators output pixels that cannot be edited in an engine, and LLMs that write engine code face a vast interface in which errors often pass silently.

We cast effect generation as an inverse problem: given a text description and, optionally, frames sampled from a reference video, recover an **effect tree**. The tree is a closed-vocabulary program, and a deterministic executor compiles it into a native effect in Unreal Engine, Unity, or Godot.

This work has four parts:

- **Effect tree and executors.** The tree describes an effect as elements, each with a role, a temporal envelope, a spawn pattern, a motion and an appearance carrier, whose leaves are engine primitives and asset references. One executor per engine compiles the same tree file and reports unsupported nodes and missing assets instead of failing silently.
- **Data engine.** A render-in-the-loop sampler recombines 384 hand-reproduced tutorial effects into 14,064 paired trees, rendered videos and descriptions, with a quality gate on every render.
- **VFX-Bench.** 486 prompts in five categories (particles, meshes, simulated fluids, compositions, post-processing) with about 6,000 frozen checklist items. Every system delivers a 3 s video on the same stage, and the judges see only that video, so tree-writing models, coding agents, native agent products and video generators are compared on the same footing.
- **A learned tree writer.** An open LLM (Qwen3.5-9B + LoRA) is fine-tuned to write effect trees under a grammar constraint.

The same frontier agent, delivering the same prompts in three forms (VFX-Bench small set, 144 prompts, text condition):

| Agent · form | Checklist accuracy | Prompts delivered | Median minutes per prompt |
|---|---|---|---|
| Opus 5.5 · effect tree | 0.75 | **100%** | **3.5** |
| Opus 5.5 · UE code | 0.74 | 98% | about 12 |
| Opus 5.5 · native agent | **0.77** | **100%** | about 13 |
| gpt-6.1-sol · effect tree | **0.69** | **100%** | **2.4** |
| gpt-6.1-sol · UE code | 0.29 | 68% | about 10 |
| gpt-6.1-sol · native agent | 0.57 | 90% | about 10 |

Writing a tree matches the agent's own native result, or exceeds it, in about a quarter of the model time, and it delivers every prompt.

What fine-tuning adds to a 9B model:

| System | Element F1 on held-out effects | VFX-Bench checklist accuracy |
|---|---|---|
| Qwen3.5-9B without fine-tuning (3 examples, same grammar and assembly) | 0.15 | 0.03 |
| Nearest training tree (retrieval) | 0.50 | 0.08 |
| **Qwen3.5-9B + LoRA (ours)** | **0.67** | **0.17** |

Element F1 is measured on 315 rendered held-out trees; checklist accuracy on the 144-prompt small set. The tree structure is learnable by a small model, which does not yet approach frontier agents (0.75). The same 144 trees compiled by the UE, Unity and Godot executors score 0.19, 0.16 and 0.20 under one judge, with no significant difference between engines.

See the [paper](https://arxiv.org/abs/2612.03822) for the full tables, ablations, cross-engine details and the comparison with effect-video generation.

## Data and benchmark

The benchmark, the schema and the trees are in the **[Inverse-VFX dataset](https://huggingface.co/datasets/dongyu2005/Inverse-VFX)** on Hugging Face. This page introduces the report; the dataset card describes every file and field.

| Resource | Location in the dataset |
| --- | --- |
| VFX-Bench: 486 prompts with frozen checklists, and the ids of the 144-prompt small set | `bench/` |
| Effect-tree schema 4.3, the contract between models and executors | `schema/` |
| 384 seed trees with descriptions and rendered videos | `data/seed_trees/` |
| 727 parameter variants of the seeds with descriptions, rendered videos and the list of edits | `data/variants/` |
| 315 held-out trees with descriptions and rendered videos | `data/holdout/` |
| 148 openly licensed textures, the public part of the asset bank | `assets/textures/` |

A tree lists elements; each element has a role, a temporal envelope (appearance, climax, sustain, dissipation), a spawn pattern, a motion and an appearance carrier, and its leaves are engine primitives and asset references such as `bank:glow_point{edge:soft}`. The executor resolves the references against the asset bank, compiles the tree, and records unsupported nodes and missing assets in its report.

The executors and the benchmark stage are not part of this release yet. Textures, meshes and effect packs obtained from third parties are used only for rendering and are not redistributed.

## Getting started

1. Download the dataset:

   ```bash
   hf download dongyu2005/Inverse-VFX --type dataset --local-dir Inverse-VFX
   ```

2. Read a tree next to its description and video, and check it against the schema:

   ```python
   import json, jsonschema

   schema = json.load(open("Inverse-VFX/schema/effect_tree_schema_4_3.json", encoding="utf-8"))
   row = json.loads(open("Inverse-VFX/data/seed_trees/index.jsonl", encoding="utf-8").readline())
   tree = json.load(open("Inverse-VFX/data/seed_trees/" + row["file"], encoding="utf-8"))
   jsonschema.validate(tree, schema)
   print(row["description"], row["video"])
   ```

3. To score a system on VFX-Bench, render one 3 s video per prompt of `bench/vfx_bench.jsonl` and judge it against the checklist of that prompt. The main comparison in the paper uses the prompts with `eval144 = true`.

## Evaluation

VFX-Bench has 486 prompts in five main categories and 13 appearance groups, each with a frozen checklist of about twelve atomic items. A system delivers a 3 s video under a shared stage and camera. Two judges from different vendors (qwen3.6-plus and MiniMax-M3) first describe the frames without the prompt, then mark each checklist item, and the two scores are averaged. Checklist accuracy counts undelivered prompts as zero, and executability is reported next to it. Held-out structure is measured by element F1 against ground-truth trees. The definitions are in the paper and its supplementary material.

## Citation

```bibtex
@misc{yu2026inversevfx,
  title         = {3AGameFactory-VFX: Recovering Executable Effect Trees from Text and Video},
  author        = {Yu, Dongge and Wang, Yuran and Zeng, Bohan and Zhu, Kaixin and Zhang, Sheng and Yang, Yifan and Liu, Zhou and Hua, Daili and Dai, Yifan and Li, Bozhou and Wu, Zihao and Tong, Chengzhuo and Zeng, Kai and An, Ruichuan and Chen, Xinlong and Shi, Yang and Ding, Yue and Ji, Yiyan and Chang, Heng and Zhang, Yuanxing and Zhang, Wentao},
  year          = {2026},
  eprint        = {2612.03822},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV},
  url           = {https://arxiv.org/abs/2612.03822}
}
```

## License

For the terms of the data, see the dataset card on Hugging Face. Third-party assets used for rendering are not covered and are not redistributed.
