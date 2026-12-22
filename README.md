<div align="center">

<img src="assets/banner.svg" alt="S. Prajwall Narayana: AI systems, backend and infrastructure. I build AI systems and run what I ship." width="100%">

**AI Engineer** · LLM systems, backend and platform · Bengaluru, India

[Portfolio](https://sprajwallnarayana.vercel.app) · [Research](https://sprajwallnarayana.vercel.app/#research) · [Email](mailto:sprajwalln@gmail.com)

</div>

I build LLM systems and the infrastructure that runs them. Until November 2026 I was an AI Engineer on the founding team at Colligence Research, where I built multi-agent workflows over MCP and owned CI/CD, infrastructure as code with OpenTofu and Ansible, monitoring and incident response.

## Selected projects

| Project | What it is |
| --- | --- |
| [**OpenPlay**](https://github.com/Developer1010x/open-play) | Screen casting in Rust, built with other contributors. Linux sender and receiver, v0.2.0. Early stage: a cast between two separate machines is not yet confirmed |
| [**k8s-manifest-llm**](https://github.com/Developer1010x/k8s-manifest-llm) | LoRA fine-tune that turns English into Kubernetes manifests: 23% to 56% fully correct on 192 held-out prompts, with the regressions written up |
| [**paged-attention-engine**](https://github.com/Developer1010x/paged-attention-engine) | Small LLM inference engine with PagedAttention and continuous batching: 1.9x the throughput of static batching for the same KV-cache memory (GPT-2 small, on a laptop) |
| [**colbert-rag**](https://github.com/Developer1010x/colbert-rag) | ColBERT late interaction and PLAID search: SciFact nDCG@10 0.692 (paper 0.693) |
| [**deepfake-detector**](https://github.com/Developer1010x/deepfake-detector) | Can a detector learn without labelled fakes? NumPy signal processing, explanation maps, and an honest account of where it fails |
| [**Audier**](https://github.com/Developer1010x/audiobook-reader) | Private, local-first reader and audiobook player. [Download](https://github.com/Developer1010x/audiobook-reader/releases/latest) for macOS, Windows and Linux |

More, including GPT, LoRA, FlashAttention and autodiff implementations, under [repositories](https://github.com/Developer1010x?tab=repositories).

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
