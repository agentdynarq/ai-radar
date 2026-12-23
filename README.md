# ai-radar

[![tests](https://github.com/agentdynarq/ai-radar/actions/workflows/tests.yml/badge.svg)](https://github.com/agentdynarq/ai-radar/actions/workflows/tests.yml)
[![daily digest](https://github.com/agentdynarq/ai-radar/actions/workflows/digest.yml/badge.svg)](https://github.com/agentdynarq/ai-radar/actions/workflows/digest.yml)
![python](https://img.shields.io/badge/python-3.10%2B-blue)
![license](https://img.shields.io/badge/license-MIT-green)
![dependencies](https://img.shields.io/badge/runtime%20deps-none-e8ff00)

A daily, self-updating **radar for AI research and model releases**. Once a day a scheduled GitHub Action fetches the newest [arXiv](https://arxiv.org/) AI papers (cs.AI, cs.CL, cs.LG) and the newest models on the [Hugging Face](https://huggingface.co/) Hub, renders a dated digest, and commits it. The section below is regenerated automatically, so this page always shows what landed most recently.

Pure Python standard library. No API keys, no servers, no dependencies.

Part of [Dynarq](https://www.dynarq.com).

## Latest digest

<!-- LATEST:START -->
## 2026-12-23

### New AI research · arXiv

- **[Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE](http://arxiv.org/abs/2612.37744v1)** — Chongjun Tu et al. · 2026-12-22
  <br/>Mixture-of-experts (MoE) models activate few experts per token yet keep all routed experts in memory, so one fixed checkpoint cannot serve diverse memory budgets. Training separate checkpoints per ti…
- **[Demographic Bias in Text-to-Image Generation: A Cross-Model Assessment of Occupational Stereotypes and Mitigation Strategies](http://arxiv.org/abs/2612.37735v1)** — Adnan Faisal et al. · 2026-12-22
  <br/>Text-to-image (T2I) generative models are increasingly used in education, advertising, and digital communication, raising concerns about demographic representation. These models can reproduce occupat…
- **[FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU Co-Allocation](http://arxiv.org/abs/2612.37731v1)** — Zhiyang Chen et al. · 2026-12-22
  <br/>LLM coding agents excel at compiler wrong-code testing, where a deterministic C program free of undefined behavior prints different outputs at -O0 and -O3. Yet scaling these agents exposes a sharp th…
- **[Is Holm Correction the New "Delve"? Tracing AI Influence on Research Design in ICLR Submissions](http://arxiv.org/abs/2612.37726v1)** — Mona Schirmer et al. · 2026-12-22
  <br/>LLMs now assist with every stage of AI research, from ideation and implementation to literature search and writing, and fully automated AI scientists seem within reach. But to what extent do LLMs alr…
- **[DReg: Distributional Registration for Dynamic Risk Prediction with an Unknown Time Origin](http://arxiv.org/abs/2612.37718v1)** — Mehrdad Mohammadi et al. · 2026-12-22
  <br/>Dynamic prediction in longitudinal studies often conditions on age or disease duration measured from an estimated rather than observed origin, leading to systematic timing errors. We propose distribu…
- **[FuseSpec: Draft and Verify in Parallel with a Unified Model for Efficient Self-Speculative Decoding](http://arxiv.org/abs/2612.37709v1)** — Marianne Arriola et al. · 2026-12-22
  <br/>Standard speculative decoding methods typically rely on lightweight auxiliary drafters whose limited capacity can constrain proposal quality. We introduce FuseSpec, a speculative decoding framework t…
- **[VoxWM: A Self-Evolving Voxel World Model](http://arxiv.org/abs/2612.37697v1)** — Xingjian Tian et al. · 2026-12-22
  <br/>Interactive world models struggle to combine unbounded spatial persistence, faithful editing, autonomous dynamics, and drift-free observation because existing video and coupled 3D-state pipelines ent…
- **[Learning Conditional and Joint Transmitter Placement from City Maps](http://arxiv.org/abs/2612.37681v1)** — Çağkan Yapar · 2026-12-22
  <br/>Transmitter placement is usually solved by search, from classical optimization to reinforcement learning, which evaluates a propagation model for many candidate deployments of every new map. We inste…

### New model releases · Hugging Face

- **[rkcth/Muse-Glimmer-1.5-30B-Radiance-Omni](https://huggingface.co/rkcth/Muse-Glimmer-1.5-30B-Radiance-Omni)**
- **[moltherm4/eco-1](https://huggingface.co/moltherm4/eco-1)**
- **[daydreamwarrior/Spark-X2.6-4B-Q6_K-OPT-GGUF](https://huggingface.co/daydreamwarrior/Spark-X2.6-4B-Q6_K-OPT-GGUF)**
- **[aydinozturk/Orgu-1B-Instruct-v0.1](https://huggingface.co/aydinozturk/Orgu-1B-Instruct-v0.1)**
- **[Le-Labs/Muse-Glimmer-1.5-30B-Uncensored-Basalt-MXFP8](https://huggingface.co/Le-Labs/Muse-Glimmer-1.5-30B-Uncensored-Basalt-MXFP8)**
- **[ruslanmv/autoteach-rps-bot](https://huggingface.co/ruslanmv/autoteach-rps-bot)**
- **[parsaest/LABQ](https://huggingface.co/parsaest/LABQ)**
- **[daanvdweijden/qwen2.5-7b-xsum_summary_nonpol_judged_mix70-economic_right-s2](https://huggingface.co/daanvdweijden/qwen2.5-7b-xsum_summary_nonpol_judged_mix70-economic_right-s2)**

<!-- LATEST:END -->

## Archive

<!-- ARCHIVE:START -->
- [2026-12-23](archive/2026-12-23.md)
- [2026-12-22](archive/2026-12-22.md)
- [2026-12-21](archive/2026-12-21.md)
- [2026-12-20](archive/2026-12-20.md)
- [2026-12-19](archive/2026-12-19.md)
- [2026-12-18](archive/2026-12-18.md)
- [2026-12-17](archive/2026-12-17.md)
- [2026-12-16](archive/2026-12-16.md)
- [2026-12-15](archive/2026-12-15.md)
- [2026-12-13](archive/2026-12-13.md)
- [2026-12-12](archive/2026-12-12.md)
- [2026-12-11](archive/2026-12-11.md)
- [2026-12-10](archive/2026-12-10.md)
- [2026-12-09](archive/2026-12-09.md)
- [2026-12-08](archive/2026-12-08.md)
- [2026-12-07](archive/2026-12-07.md)
- [2026-12-06](archive/2026-12-06.md)
- [2026-12-05](archive/2026-12-05.md)
- [2026-12-04](archive/2026-12-04.md)
- [2026-12-03](archive/2026-12-03.md)
- [2026-12-02](archive/2026-12-02.md)
- [2026-11-30](archive/2026-11-30.md)
- [2026-11-29](archive/2026-11-29.md)
- [2026-11-28](archive/2026-11-28.md)
- [2026-11-27](archive/2026-11-27.md)
- [2026-11-26](archive/2026-11-26.md)
- [2026-11-24](archive/2026-11-24.md)
- [2026-11-22](archive/2026-11-22.md)
- [2026-11-21](archive/2026-11-21.md)
- [2026-11-20](archive/2026-11-20.md)
- [2026-11-19](archive/2026-11-19.md)
- [2026-11-18](archive/2026-11-18.md)
- [2026-11-16](archive/2026-11-16.md)
- [2026-11-15](archive/2026-11-15.md)
- [2026-11-14](archive/2026-11-14.md)
- [2026-11-13](archive/2026-11-13.md)
- [2026-11-12](archive/2026-11-12.md)
- [2026-11-11](archive/2026-11-11.md)
- [2026-11-10](archive/2026-11-10.md)
- [2026-11-08](archive/2026-11-08.md)
- [2026-11-07](archive/2026-11-07.md)
- [2026-11-06](archive/2026-11-06.md)
- [2026-11-05](archive/2026-11-05.md)
- [2026-11-03](archive/2026-11-03.md)
- [2026-11-02](archive/2026-11-02.md)
- [2026-11-01](archive/2026-11-01.md)
- [2026-10-31](archive/2026-10-31.md)
- [2026-10-30](archive/2026-10-30.md)
- [2026-10-29](archive/2026-10-29.md)
- [2026-10-28](archive/2026-10-28.md)
- [2026-10-27](archive/2026-10-27.md)
- [2026-10-26](archive/2026-10-26.md)
- [2026-10-25](archive/2026-10-25.md)
- [2026-10-24](archive/2026-10-24.md)
- [2026-10-23](archive/2026-10-23.md)
- [2026-10-21](archive/2026-10-21.md)
- [2026-10-20](archive/2026-10-20.md)
- [2026-10-19](archive/2026-10-19.md)
- [2026-10-18](archive/2026-10-18.md)
- [2026-10-17](archive/2026-10-17.md)
<!-- ARCHIVE:END -->

## How it works

```
 cron (daily)
     │
     ▼
 python -m radar
     │
     ├─ fetch arXiv cs.AI/cs.CL/cs.LG   (open Atom API, no key)
     ├─ fetch Hugging Face new models   (open JSON API, no key)
     ├─ render a dated markdown digest
     ├─ write archive/YYYY-MM-DD.md
     └─ refresh the README's Latest + Archive sections
     │
     ▼
 commit the real diff and push
```

The network fetch and the parsing are separate, so the parsers are unit-tested offline against fixtures. A source being briefly unreachable never breaks the job: the digest just notes that nothing was fetched that day.

## Run locally

```bash
python -m radar
```

That regenerates today's `archive/` entry and updates this README in place.

## Project structure

```
ai-radar/
  radar/
    sources/
      arxiv.py          fetch + parse arXiv Atom feed
      huggingface.py    fetch + parse Hugging Face model list
    render.py           digest markdown + README section updates
    build.py            orchestrate fetch -> render -> write
  archive/              one markdown file per day
  tests/                offline parser and renderer tests
  .github/workflows/
    digest.yml          the daily scheduled build
    tests.yml           unit tests on push / PR
```

## Tests

```bash
python -m unittest discover -s tests -v
```

## License

MIT
