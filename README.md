<div align="center">

<img src="assets/banner.svg" alt="Prajwall Narayana. I build AI systems. I run what I ship." width="100%">

<br>

<a href="https://sprajwallnarayana.vercel.app"><img src="https://img.shields.io/badge/Portfolio-DCB870?style=for-the-badge&logo=vercel&logoColor=08090B" alt="Portfolio"></a> <a href="https://scholar.google.com/citations?user=Hh93Y2kAAAAJ&hl=en"><img src="https://img.shields.io/badge/Google%20Scholar-7FD6FF?style=for-the-badge&logo=googlescholar&logoColor=08090B" alt="Google Scholar"></a> <a href="https://orcid.org/0009-0007-7350-0056"><img src="https://img.shields.io/badge/ORCID-A6CE39?style=for-the-badge&logo=orcid&logoColor=08090B" alt="ORCID"></a> <a href="https://huggingface.co/Developer1010x"><img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=08090B" alt="Hugging Face"></a> <a href="mailto:sprajwalln@gmail.com"><img src="https://img.shields.io/badge/Email-F6F7F3?style=for-the-badge&logo=maildotru&logoColor=08090B" alt="Email"></a>

<img src="https://skillicons.dev/icons?i=py,rust,pytorch,fastapi,postgres,docker,kubernetes,ansible,linux,githubactions&theme=dark" alt="Python, Rust, PyTorch, FastAPI, PostgreSQL, Docker, Kubernetes, Ansible, Linux, GitHub Actions">

</div>

I build LLM agents, retrieval systems and the infrastructure that runs them. I am an AI Research Engineer, currently at Arkpetals (AI agents, RAG and backend infrastructure), after a contract at Silora Pay on AI agents, RAG and preventing hallucinations in AI for banking. Before that I spent a year on the founding team at Colligence Research.

**Joining the University of Liverpool in Feb 2027 for the MSc in Advanced Data Science and Artificial Intelligence; open to part-time and research assistant roles during the course, and full-time AI engineering, LLM platform and MLOps roles after it. Email:** [sprajwalln@gmail.com](mailto:sprajwalln@gmail.com)

## Selected projects

<div align="center">

<a href="https://github.com/Developer1010x/k8s-manifest-llm"><img src="assets/card-k8s-manifest-llm.svg" alt="k8s-manifest-llm: turns English into Kubernetes manifests. A LoRA fine-tune raised fully correct answers from 22.9% to 56.2% on 192 unseen prompts." width="410"></a>
<a href="https://github.com/Developer1010x/paged-attention-engine"><img src="assets/card-paged-attention-engine.svg" alt="paged-attention-engine: a small LLM inference engine. 450 against 237 tokens per second for static batching with the same cache memory, GPT-2 small on a laptop." width="410"></a>
<a href="https://github.com/Developer1010x/colbert-rag"><img src="assets/card-colbert-rag.svg" alt="colbert-rag: ColBERT retrieval. SciFact nDCG@10 of 0.692, against 0.693 in the paper." width="410"></a>
<a href="https://github.com/Developer1010x/open-play"><img src="assets/card-open-play.svg" alt="OpenPlay: open-source screen sharing between your own devices, in Rust. Version 1.0.0, released December 2026." width="410"></a>
<a href="https://github.com/Developer1010x/deepfake-detector"><img src="assets/card-deepfake-detector.svg" alt="deepfake-detector: trained without labelled fakes, with explanation maps and its limits shown." width="410"></a>
<a href="https://github.com/Developer1010x/audiobook-reader"><img src="assets/card-audiobook-reader.svg" alt="Audier: a private audiobook reader for macOS, Windows and Linux. Version 2.1.0." width="410"></a>

</div>

paged-attention-engine speeds were measured with GPT-2 small on a laptop.

OpenPlay is at version 1.0.0, with builds for Linux, macOS, Windows and Android.

**Try the model:** [k8s-manifest-llm on Hugging Face](https://huggingface.co/Developer1010x/k8s-manifest-llm-1.5b), with a beginner's guide.

**Arogya-Sathi**, my final-year project, is an offline healthcare assistant that explains medical reports in the patient's own language. It took third place at the college project showcase. The code is private until the paper is published; [see how it works](https://sprajwallnarayana.vercel.app/#project-arogya-sathi).

### Audier reading *Frankenstein* aloud

<div align="center">

<a href="https://github.com/Developer1010x/audiobook-reader"><img src="https://raw.githubusercontent.com/Developer1010x/audiobook-reader/main/docs/screenshots/read-aloud.gif" alt="Audier reads a page of Frankenstein aloud and highlights each sentence as it is spoken" width="720"></a>

[Download for macOS, Windows and Linux](https://github.com/Developer1010x/audiobook-reader/releases/latest)

</div>

## New: use these yourself

| I want to... | Repository |
| --- | --- |
| **Learn** PyTorch from the first tensor, with exercises that check themselves | [learn-pytorch-ml](https://github.com/Developer1010x/learn-pytorch-ml) |
| **Train** a model on my own CSV, with checks for data leaks | [ml-on-your-data](https://github.com/Developer1010x/ml-on-your-data) |
| **Find** the most tangled code in a project | [code-hotspots](https://github.com/Developer1010x/code-hotspots) |
| **Know** whether a failed CI job was my code or the infrastructure | [ci-triage](https://github.com/Developer1010x/ci-triage) |
| **Route** requests across several LLM servers | [llm-gateway](https://github.com/Developer1010x/llm-gateway) |
| **See** Raft survive crashes and network faults in simulation | [raft-sim-kv](https://github.com/Developer1010x/raft-sim-kv) |

Also built from the papers: [Transformer](https://github.com/Developer1010x/attention-is-all-you-need) · [GPT](https://github.com/Developer1010x/gpt-from-scratch) · [LoRA and QLoRA](https://github.com/Developer1010x/lora-qlora-from-scratch) · [FlashAttention](https://github.com/Developer1010x/flash-attention-from-scratch) · [autodiff](https://github.com/Developer1010x/tensorgrad)

## What didn't work

I publish the results that went against me too.

| Project | What went wrong |
| --- | --- |
| [k8s-manifest-llm](https://github.com/Developer1010x/k8s-manifest-llm#failure-analysis) | Fine-tuning broke one way of asking for a namespace: 23 of 31 right before, 0 of 31 after |
| [deepfake-detector](https://github.com/Developer1010x/deepfake-detector#results) | On images from outside my own data it scored 0.329 AUC, worse than guessing (0.5) |
| [code-hotspots](https://github.com/Developer1010x/code-hotspots) | Its ranking did not beat sorting files by length: 0.63 against 0.66 |
| [ml-on-your-data](https://github.com/Developer1010x/ml-on-your-data/blob/main/docs/use-cases/spam.md) | Adding unlabelled messages made the spam filter worse |

## Merged upstream

- **Apache DataFusion**: [#25261](https://github.com/apache/datafusion/pull/25261) return an error for an invalid CSV `null_regex` instead of panicking · [#25254](https://github.com/apache/datafusion/pull/25254) apply CSV `null_regex` when reading, not only when inferring the schema
- **Nushell**: [#19017](https://github.com/nushell/nushell/pull/19017) `mkdir --verbose` no longer reports an existing directory as created · [#19023](https://github.com/nushell/nushell/pull/19023) · [#19024](https://github.com/nushell/nushell/pull/19024)
- **Ansible community.general**: [#12570](https://github.com/ansible-collections/community.general/pull/12570) the snap module reports missing snaps instead of raising `IndexError`
- **World Monitor**: [#5459](https://github.com/koala73/worldmonitor/pull/5459) an expandable terminal price chart, plus an OpenSky proxy-path fix

## Publications

- *An Empirical Study of Label-Free Deepfake and AI-Content Detection*, IEEE CSITSS 2026 (accepted, first author)
- *Web-Server Controlled Rover with Robotic Arm and Object Detection*, IEEE CSITSS 2024 (first author) · [paper](https://ieeexplore.ieee.org/document/10816816) · [code](https://github.com/Developer1010x/robotic-rover)
- *An Empirical Study of ResNet50 Hyperparameter Tuning for Plant Disease Classification*, IEEE CSITSS 2024 · [paper](https://ieeexplore.ieee.org/document/10816835) · [code](https://github.com/Developer1010x/plant-disease-detection)
- *EduConnect: A Smart Solution for Streamlined School Administrations*, Springer ICTIS 2025 · [chapter](https://doi.org/10.1007/978-981-96-8750-3_36)
- *The Reporting Gap in Agentic AI for DevOps, Site Reliability Engineering, and Infrastructure as Code*, Zenodo preprint, 2026 (first author, not peer-reviewed) · [preprint](https://doi.org/10.5281/zenodo.24654637)

B.E. Computer Science and Engineering, R V College of Engineering (VTU), 2021–2025
