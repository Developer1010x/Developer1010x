<div align="center">

<img src="assets/banner.svg" alt="S. Prajwall Narayana: AI systems, backend and infrastructure. I build AI systems and run what I ship." width="100%">

<br><br>

<img src="assets/avatar.jpg" alt="S. Prajwall Narayana's avatar" width="112" height="112">

**AI Engineer** at Colligence Research · Bengaluru, India

<a href="https://sprajwallnarayana.vercel.app"><img src="https://img.shields.io/badge/Portfolio-B9F36C?style=for-the-badge&logo=vercel&logoColor=0A0F14" alt="Portfolio"></a> <a href="https://sprajwallnarayana.vercel.app/#research"><img src="https://img.shields.io/badge/Research-8FB7FF?style=for-the-badge&logo=googlescholar&logoColor=0A0F14" alt="Research and publications"></a> <a href="mailto:prajwallspambox@gmail.com"><img src="https://img.shields.io/badge/Email-F6F7F3?style=for-the-badge&logo=gmail&logoColor=0A0F14" alt="Email"></a>

<img src="https://skillicons.dev/icons?i=py,rust,cpp,ts,fastapi,postgres,docker,ansible,linux,pytorch,githubactions,git&theme=dark" alt="Python, Rust, C++, TypeScript, FastAPI, PostgreSQL, Docker, Ansible, Linux, PyTorch, GitHub Actions, Git">

<br>

[**Projects**](#-featured-projects) · [**From scratch**](#-built-from-scratch) · [**Open source**](#-merged-upstream) · [**Research**](#-publications)

</div>

<img src="assets/divider.svg" alt="" width="100%">

## 👋 About

<div align="center">
<img src="assets/terminal.svg" alt="Terminal card: AI Engineer who also carries the pager. Measure it, state the limits, then ship it." width="720">
</div>

My work spans multi-agent LLM systems, MCP orchestration, backend engineering and production infrastructure, from CI/CD and infrastructure as code to observability and incident response. I'm currently an AI Engineer at Colligence Research, working across product engineering and platform reliability.

| 🤖 AI and evaluation | ⚙️ Backend and systems | 🚀 Delivery and reliability |
| :---: | :---: | :---: |
| Multi-agent LLM workflows over MCP; calibrated, explainable outputs | Protocol work in Rust, tooling on the Clang AST, one routing core behind many channels | CI/CD, OpenTofu and Ansible, monitoring, alerting and incident response |

<img src="assets/divider.svg" alt="" width="100%">

## ⭐ Featured projects

<table>
<tr>
<td width="50%" valign="top">
<h3>📡 <a href="https://github.com/Developer1010x/open-play">OpenPlay</a></h3>
<p>Screen casting written in Rust. Casts a Linux screen to an OpenPlay receiver on Linux or macOS. Early stage: AirPlay and Miracast sending are still incomplete.</p>
<p><a href="https://github.com/Developer1010x/open-play/actions/workflows/ci.yml"><img src="https://github.com/Developer1010x/open-play/actions/workflows/ci.yml/badge.svg" alt="CI status"></a></p>
</td>
<td width="50%" valign="top">
<h3>🔍 <a href="https://github.com/Developer1010x/deepfake-detector">deepfake-detector</a></h3>
<p>Label-free multimodal detection on hand-written NumPy DSP (Haar DWT, DCT-II, STFT, LBP, Benford), with explanation maps and documented limitations.</p>
<p><a href="https://github.com/Developer1010x/deepfake-detector/actions/workflows/ci.yml"><img src="https://github.com/Developer1010x/deepfake-detector/actions/workflows/ci.yml/badge.svg" alt="CI status"></a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>🎧 <a href="https://github.com/Developer1010x/audiobook-reader">Audier</a></h3>
<p>A private, local-first reader and audiobook player for Linux. <a href="https://github.com/Developer1010x/audiobook-reader/releases/tag/v1.0.0"><b>Install v1.0.0</b></a> as AppImage, .deb or tarball.</p>
<p><a href="https://github.com/Developer1010x/audiobook-reader/actions/workflows/ci.yml"><img src="https://github.com/Developer1010x/audiobook-reader/actions/workflows/ci.yml/badge.svg" alt="CI status"></a></p>
</td>
<td width="50%" valign="top">
<h3>💬 <a href="https://github.com/Developer1010x/pybridge.ai">pybridge.ai</a></h3>
<p>Control your machine from a chat app: WhatsApp, Telegram, email and iMessage routed to Claude, OpenAI or Ollama.</p>
<p><a href="https://github.com/Developer1010x/pybridge.ai/actions/workflows/ci.yml"><img src="https://github.com/Developer1010x/pybridge.ai/actions/workflows/ci.yml/badge.svg" alt="CI status"></a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>🔄 <a href="https://github.com/Developer1010x/universal-converter">universal-converter</a></h3>
<p>File conversion with multi-hop routing: finds a path across converters when no direct one exists.</p>
<p><a href="https://github.com/Developer1010x/universal-converter/actions/workflows/tests.yml"><img src="https://github.com/Developer1010x/universal-converter/actions/workflows/tests.yml/badge.svg" alt="CI status"></a></p>
</td>
<td width="50%" valign="top">
<h3>📐 <a href="https://github.com/Developer1010x/cyclomatic-complexity-plugin">cyclomatic-complexity-plugin</a></h3>
<p>A Clang plugin that reports cyclomatic complexity per function for C and C++.</p>
<p><img src="https://img.shields.io/badge/C%2B%2B-Clang%20plugin-00599C?logo=cplusplus&logoColor=white" alt="C++ Clang plugin"></p>
</td>
</tr>
</table>

<img src="assets/divider.svg" alt="" width="100%">

## 🧪 Built from scratch

<details open>
<summary><b>🧠 Models, training and retrieval</b></summary>
<br>

| Project | What it is |
| --- | --- |
| [**attention-is-all-you-need**](https://github.com/Developer1010x/attention-is-all-you-need) | The Transformer in PyTorch: 39.66 BLEU on Multi30k De-En, with a small-scale rerun of the ablations |
| [**gpt-from-scratch**](https://github.com/Developer1010x/gpt-from-scratch) | Decoder-only transformer and byte-level BPE tokenizer, with KV-cache benchmarks |
| [**lora-qlora-from-scratch**](https://github.com/Developer1010x/lora-qlora-from-scratch) | LoRA and QLoRA (NF4, double quantisation) from the papers |
| [**k8s-manifest-llm**](https://github.com/Developer1010x/k8s-manifest-llm) | LoRA fine-tune that turns English into Kubernetes manifests: 23% to 56% fully correct on 192 held-out prompts |
| [**colbert-rag**](https://github.com/Developer1010x/colbert-rag) | ColBERT late interaction and PLAID search: SciFact nDCG@10 0.692 (paper 0.693) |
| [**hybrid-rag-eval**](https://github.com/Developer1010x/hybrid-rag-eval) | BM25 plus dense retrieval, reranking and a measured evaluation harness |
| [**tensorgrad**](https://github.com/Developer1010x/tensorgrad) | Autodiff and a small neural-network library in NumPy, gradient-checked against PyTorch |

</details>

<details>
<summary><b>⚡ Inference, performance and systems</b></summary>
<br>

| Project | What it is |
| --- | --- |
| [**flash-attention-from-scratch**](https://github.com/Developer1010x/flash-attention-from-scratch) | FlashAttention-1/2 with a NEON C kernel and measured O(N) memory |
| [**paged-attention-engine**](https://github.com/Developer1010x/paged-attention-engine) | PagedAttention and continuous batching, with a block KV cache and Prometheus metrics |
| [**neon-gemm**](https://github.com/Developer1010x/neon-gemm) | Matrix multiply from naive loops to a packed ARM NEON micro-kernel |
| [**llm-serving-on-k8s**](https://github.com/Developer1010x/llm-serving-on-k8s) | LLM serving testbed on Kubernetes, measured on CPU; GPU experiments not yet run |
| [**tiny-kernel**](https://github.com/Developer1010x/tiny-kernel) | A small x86 kernel in C that boots in QEMU, with a command shell |

</details>

<details>
<summary><b>🛠️ Developer tools</b></summary>
<br>

| Project | What it is |
| --- | --- |
| [**drift-schema**](https://github.com/Developer1010x/drift-schema) | Detects when a dataset's shape changes and whether it breaks readers |
| [**token-trace**](https://github.com/Developer1010x/token-trace) | Shows where an agent transcript's tokens and money went |
| [**slimpy**](https://github.com/Developer1010x/slimpy) | Attributes the size of a Python environment to the dependencies that cause it |
| [**open-presser**](https://github.com/Developer1010x/open-presser) | Lossless compression toolkit written from scratch in Rust |

</details>

## 🗺️ The map

```mermaid
mindmap
  root((What I build))
    From first principles
      Transformers and GPT
      LoRA and QLoRA
      Attention kernels
      Autodiff
    Products
      OpenPlay
      Audier
      pybridge.ai
    Running it
      LLM serving on Kubernetes
      CI/CD
      Observability
```

<img src="assets/divider.svg" alt="" width="100%">

## 🌍 Merged upstream

All seven pull requests below are merged upstream (checked through the GitHub API on 7 November 2026).

- **Apache DataFusion**: [#25261](https://github.com/apache/datafusion/pull/25261) return an error for an invalid CSV `null_regex` instead of panicking · [#25254](https://github.com/apache/datafusion/pull/25254) apply CSV `null_regex` when reading, not only when inferring the schema
- **Nushell**: [#19017](https://github.com/nushell/nushell/pull/19017) `mkdir --verbose` no longer reports an existing directory as created · [#19023](https://github.com/nushell/nushell/pull/19023) fix the `--verbose` docs example · [#19024](https://github.com/nushell/nushell/pull/19024) `view source` spacing on rest parameters
- **Ansible community.general**: [#12570](https://github.com/ansible-collections/community.general/pull/12570) the snap module reports missing snaps instead of raising `IndexError`
- **World Monitor**: [#5459](https://github.com/koala73/worldmonitor/pull/5459) an expandable terminal price chart, plus an OpenSky proxy-path fix

<img src="assets/divider.svg" alt="" width="100%">

## 📚 Publications

- *An Empirical Study of Label-Free Deepfake and AI-Content Detection*, IEEE CSITSS 2026 (accepted, first author)
- *Web-Server Controlled Rover with Robotic Arm and Object Detection*, IEEE CSITSS 2024, [IEEE Xplore](https://ieeexplore.ieee.org/document/10816816) (first author) · [code](https://github.com/Developer1010x/robotic-rover)
- *An Empirical Study of ResNet50 Hyperparameter Tuning for Plant Disease Classification*, IEEE CSITSS 2024, [IEEE Xplore](https://ieeexplore.ieee.org/document/10816835) · [code](https://github.com/Developer1010x/plant-disease-detection)
- *EduConnect: A Smart Solution for Streamlined School Administrations*, Springer ICTIS 2025, LNNS Vol. 1507, [DOI](https://doi.org/10.1007/978-981-96-8750-3_36)

## 🔒 More work

- **Arogya-Sathi**, my final-year project (third place, college showcase): an offline, multilingual healthcare assistant on quantised local models, with a deterministic safety layer beneath the LLM that the model cannot override. Source private pending journal publication.
- **agentic-devops**: AI-assisted CI/CD pipeline generation and monitoring for GitHub Actions and GitLab CI. The repository is currently private.

---

<div align="center">

🎓 B.E. Computer Science and Engineering, R V College of Engineering (VTU), 2021–2025

</div>
