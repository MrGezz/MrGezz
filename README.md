<!--
**MrGezz/MrGezz** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->

## 🔭 What I'm working on

**IcZ SuiteTools** — a BIM/MEP automation suite for Revit 2022–2026, running on pyRevit
under IronPython 3, with the heavy engines (routing, cleanup, layout, wall openings, node
clustering) compiled to a `netstandard2.0` assembly so one binary loads on every supported
host year. Around it: a five-server local MCP layer for API knowledge and project memory, a
distribution/obfuscation pipeline, and a binding UI/UX specification everything is patched
against. *(Private repo — happy to talk about the architecture.)*

The public face of it is **[mrgezz.github.io](https://mrgezz.github.io)** — a single-page,
zero-build showcase for the suite: an interactive architecture diagram that traces which `icz`
modules each tool consumes, hand-authored previews of every tool's real interface, a filterable
module explorer, and a light/dark theme that persists. Capabilities and architecture only —
no proprietary implementation, and every client identifier masked.

Running alongside that: **llm-Training**, a pipeline that fine-tunes a small open model into a
tool-calling assistant for the suite above. The constraint that shapes everything is a 12 GB
card — the current base is a 9B distill trained with a 16-bit LoRA at 6k context, which only
fits because gradient checkpointing closes the gap. Its ~30k-record corpus mixes open
instruction data with my own authored Q&A and mined code, plus synthetic tool-call transcripts
generated from the *live* MCP servers' real schemas, so training examples can't drift from the
tools the agent actually drives. Whether a checkpoint is genuinely better is settled by a
deterministic eval harness rather than by vibes — one promising community merge earned its
retirement by measurement. Corpus currently rebuilt around native chain-of-thought; the model
itself is still ahead of me. *(Private repo.)*

Teaching the same subject from the other end: **BIM_AI_GUIDE**, a zero-to-expert path through
Revit, Dynamo, Navisworks coordination and using an AI as the pair-programmer — written for
someone who has never opened Dynamo and has never written a line of code. None of it is
hand-authored: `pptxgenjs` generates 326 slides across seven decks from source, and a second
pass re-emits the published `.pptx` files as reveal.js pages, so the generators stay the single
source of truth and a slide on the web cannot drift from the slide in PowerPoint. It is live at
**[bim-with-ai.ugezz94.workers.dev](https://bim-with-ai.ugezz94.workers.dev/)**, served as a
Cloudflare Workers static-assets site — which publishes the decks from a private repository
without copying them into a public one, and answers every request without a billed invocation.

Away from the day job I keep a couple of forks alive: real GPU acceleration for local Whisper
transcription (whisper.cpp over Vulkan or CUDA, falling back to CPU when the server drops), and
a Papyrus/build-tooling port of Chesko's Skyrim survival mods to Special Edition.

## 📦 Repositories

| Repo | What it is |
|---|---|
| [**ADesk_Cleaner**](https://github.com/MrGezz/ADesk_Cleaner) | PowerShell uninstallers for Revit, AutoCAD, Navisworks and pyRevit. Registry-driven, preview-first, fully logged — they discover what's installed instead of hardcoding GUIDs, call the vendor uninstaller where one exists, and refuse to touch shared components. Also handles the `1603` / `1606` / `2753` failures the official uninstallers leave behind. |
| [**BIM_AI_GUIDE**](https://bim-with-ai.ugezz94.workers.dev/) <br> *private repo, public decks* | Zero-to-expert training on Revit, Dynamo, Navisworks coordination and AI-assisted BIM, for people with no coding background. Seven decks and 326 slides, re-cut into 18 single-hour part decks, plus a 21-prompt library and exercises on a real MEP model. Every slide is generated — `pptxgenjs` builds the `.pptx`, a second pass re-emits them as reveal.js pages — so the web and PowerPoint versions cannot diverge. Decks are CC BY-SA 4.0; the generators are GPL-3.0. |
| **llm-Training** <br> *private* | The pipeline behind the local assistant above: dataset builders that blend open instruction data with authored and mined material, a tool-trace generator that reads its schemas from the live MCP servers rather than vendoring them, LoRA training that fits on one 12 GB card, GGUF export, a deterministic base-vs-tuned eval harness, and an agent loop that hands the tuned model its own tools. |

<h2 align="center">⚡ Tech Stack</h2>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/IronPython_3-2C2255?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=csharp&logoColor=white" />
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/WPF-0C54C2?style=for-the-badge&logo=windows&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Autodesk_Revit-0696D7?style=for-the-badge&logo=autodesk&logoColor=white" />
  <img src="https://img.shields.io/badge/pyRevit-F0912D?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Dynamo-1E88E5?style=for-the-badge&logo=autodesk&logoColor=white" />
  <img src="https://img.shields.io/badge/AutoCAD-A8322D?style=for-the-badge&logo=autodesk&logoColor=white" />
  <img src="https://img.shields.io/badge/Navisworks-006F9E?style=for-the-badge&logo=autodesk&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/GitHub_Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Cloudflare_Workers-F38020?style=for-the-badge&logo=cloudflareworkers&logoColor=white" />
  <img src="https://img.shields.io/badge/reveal.js-F2E142?style=for-the-badge&logo=revealdotjs&logoColor=black" />
  <img src="https://img.shields.io/badge/pptxgenjs-D24726?style=for-the-badge" />
  <img src="https://img.shields.io/badge/npm-CB3837?style=for-the-badge&logo=npm&logoColor=white" />
  <img src="https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" />
  <img src="https://img.shields.io/badge/Unsloth-27AE60?style=for-the-badge" />
  <img src="https://img.shields.io/badge/LoRA-6A1B9A?style=for-the-badge" />
  <img src="https://img.shields.io/badge/WSL2-4D4D4D?style=for-the-badge&logo=linux&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/whisper.cpp-1A1A1A?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Vulkan-AC162C?style=for-the-badge&logo=vulkan&logoColor=white" />
  <img src="https://img.shields.io/badge/CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white" />
  <img src="https://img.shields.io/badge/Papyrus-6E4B2A?style=for-the-badge" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
  <img src="https://img.shields.io/badge/Visual_Studio-5C2D91?style=for-the-badge&logo=visualstudio&logoColor=white" />
  <img src="https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white" />
  <img src="https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white" />
</p>
