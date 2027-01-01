<p align="center">
  <img src="assets/banner.svg" alt="Awesome AI Runtime Security — Inline LLM Firewalls, MLDR, Agentic Guardrails & eBPF Protection" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome AI Runtime Security

## 🚀 Top AI Runtime Security Ecosystem: LLM Firewalls, MLDR & Agentic Guardrails



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on AI Runtime Security, Inline LLM Firewalls, ML Detection & Response (MLDR), Agentic Tool-Call Interception & Kernel/Container Runtime Protection*  

**Last updated: January 2027**



This repository tracks notable **SaaS platforms** and **open-source projects** for **AI Runtime Security**. These tools inspect prompts, model inferences, embeddings, and autonomous agent tool/MCP calls in real time—blocking prompt injections, jailbreaks, PII/secret exfiltration, model tampering, and unauthorized code execution while monitoring runtime behavior across cloud and GPU workloads.



**Examples** include Palo Alto Networks Prisma AIRS (AI Runtime Security), Protect AI, HiddenLayer, Lakera Guard, Aporia, Fiddler AI, Arthur AI, CalypsoAI, NVIDIA NeMo Guardrails, and Noma Security (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, inline LLM gateways and firewalls, programmable inference guardrails, agentic runtime sandboxing, and eBPF runtime threat detection — ideal for AI security engineers, DevSecOps teams, platform architects, and SOC defenders.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [⚠️ Disclaimer](#️-disclaimer)
- [💖 Support](#-support)



## 📊 Sector Overview & Market Dynamics

The global AI runtime security and guardrails market is estimated at **$1.5B–$2.5B+ in 2026–2027**, driven by rapid enterprise adoption of production LLMs, RAG pipelines, and autonomous AI agents. The sector is **moderately fragmented with rapid consolidation**, as hyperscalers and cybersecurity incumbents (such as Palo Alto Networks acquiring Protect AI and F5 acquiring CalypsoAI) integrate specialized runtime startups into broader CNAPP and AI security suites alongside fast-growing independent vendors.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Cisco AI Defense](https://cisco.com)** | Network- and application-integrated AI runtime security solution enforcing continuous safety, security, and data-loss guardrails across multi-model enterprise AI traffic. | `$1,500/mo (est. enterprise tier)` | 30-day enterprise PoC trial | `$53.8B+ annual rev (Cisco)` |
| **[Palo Alto Networks Prisma AIRS](https://paloaltonetworks.com)** | Inline AI runtime security platform inspecting prompts, model responses, RAG data, and agent tool calls in real time to block prompt injections, data leaks, and malicious payloads. | `$1,200/mo (est. enterprise tier)` | 30-day free trial via cloud marketplace | `$8.0B+ ARR (Palo Alto Networks)` |
| **[Protect AI (Layer)](https://protectai.com)** | Real-time AI runtime security solution providing continuous inference monitoring, prompt/response threat detection, and policy enforcement across enterprise LLM and ML deployments. | `$500/mo (Team tier)` | 14-day free trial; open-source LLM Guard free forever | `$700M acquisition (Palo Alto Networks)` |
| **[HiddenLayer (MLDR)](https://hiddenlayer.com)** | Machine Learning Detection and Response (MLDR) platform protecting production AI models and inference pipelines against adversarial inputs, evasion, model extraction, and runtime tampering. | `$1,000/mo (est. Pro tier)` | 14-day guided PoC trial | `$500M–$1B valuation` |
| **[Noma Security](https://noma.security)** | Unified AI lifecycle security platform delivering AI Detection and Response (AIDR), runtime agentic access enforcement, and real-time protection against prompt and tool-call attacks. | `$1,000/mo (est. Starter tier)` | 14-day free trial, full platform access | `$400M valuation` |
| **[CalypsoAI](https://calypsoai.com)** | Enterprise AI security and governance platform offering model-agnostic runtime inference guardrails, real-time threat blocking, and centralized compliance audit trails. | `$500/mo (est. Team tier)` | 14-day free trial, sandbox access | `$180M acquisition (F5)` |
| **[Fiddler AI (Fiddler Guardrails)](https://fiddler.ai)** | Enterprise AI observability and low-latency runtime guardrail suite detecting hallucinations, toxic outputs, PII leakage, and behavioral drift in production LLM pipelines. | `$0.002/trace (Developer tier)` | Free tier: sub-80ms Centor Guardrails (10k traces/mo) | `$68M+ funding (~$150M+ est. val)` |
| **[Arthur AI (Arthur Shield)](https://arthur.ai)** | Real-time LLM firewall and runtime monitoring layer blocking prompt attacks, PII exposure, and policy violations while tracking model performance and drift. | `$49/mo (est. Team tier)` | Free forever: unlimited seats, 4 use cases, 12k inferences/mo | `$60M+ funding (~$150M+ est. val)` |
| **[Lakera Guard](https://lakera.ai)** | Sub-millisecond AI runtime firewall safeguarding LLM applications and autonomous agents against prompt injections, jailbreaks, system prompt leaks, and sensitive data exposure. | `$99/mo (est. Pro tier)` | Community Plan: 10,000 requests/mo, 8,000-token limit | `$30M+ funding (~$100M+ est. val)` |
| **[Aporia](https://aporia.com)** | Real-time AI guardrails and runtime observability platform enabling organizations to enforce custom safety, hallucination, and privacy policies inline before responses reach end users. | `$299/mo (est. Starter tier)` | 14-day free trial, Sandy sandbox access | `$30M+ funding (~$100M+ est. val)` |



## 🔓 Open-Source GitHub Projects

- **[LiteLLM Proxy (Guardrail Hooks)](https://github.com/BerriAI/litellm)** [![GitHub stars](https://img.shields.io/github/stars/BerriAI/litellm?style=social&color=white)](https://github.com/BerriAI/litellm/stargazers)  
  Centralized open-source LLM gateway routing with pluggable pre/post-call security guardrails, PII masking, and budget controls across 100+ model providers.

- **[gVisor (Google)](https://github.com/google/gvisor)** [![GitHub stars](https://img.shields.io/github/stars/google/gvisor?style=social&color=white)](https://github.com/google/gvisor/stargazers)  
  User-space kernel sandboxing providing strong runtime workload isolation for untrusted AI inference, agentic code execution, and container workloads.

- **[Falco (CNCF)](https://github.com/falcosecurity/falco)** [![GitHub stars](https://img.shields.io/github/stars/falcosecurity/falco?style=social&color=white)](https://github.com/falcosecurity/falco/stargazers)  
  Cloud-native runtime security engine using eBPF and kernel syscalls to detect anomalous process execution, unauthorized file reads, and container escapes inside AI inference and agent pods.

- **[NVIDIA NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails)** [![GitHub stars](https://img.shields.io/github/stars/NVIDIA/NeMo-Guardrails?style=social&color=white)](https://github.com/NVIDIA/NeMo-Guardrails/stargazers)  
  Programmable open-source runtime toolkit for adding topical, safety, and security rails to conversational and tool-using LLM agents via Colang policies.

- **[Guardrails AI](https://github.com/guardrails-ai/guardrails)** [![GitHub stars](https://img.shields.io/github/stars/guardrails-ai/guardrails?style=social&color=white)](https://github.com/guardrails-ai/guardrails/stargazers)  
  Open-source Python runtime validation framework wrapping LLM calls with composable input/output guards to enforce structural integrity, safety, and compliance.

- **[Tetragon (Cilium)](https://github.com/cilium/tetragon)** [![GitHub stars](https://img.shields.io/github/stars/cilium/tetragon?style=social&color=white)](https://github.com/cilium/tetragon/stargazers)  
  eBPF-based security observability and runtime enforcement tool capable of blocking unauthorized network egress, shell spawns, and credential access by AI workloads at the kernel level.

- **[Meta Llama Guard & Prompt Guard (Purple Llama)](https://github.com/meta-llama/PurpleLlama)** [![GitHub stars](https://img.shields.io/github/stars/meta-llama/PurpleLlama?style=social&color=white)](https://github.com/meta-llama/PurpleLlama/stargazers)  
  Open-source runtime safety classifiers and lightweight injection detectors designed to inspect user prompts, tool outputs, and model responses inline.

- **[LLM Guard (Protect AI)](https://github.com/protectai/llm-guard)** [![GitHub stars](https://img.shields.io/github/stars/protectai/llm-guard?style=social&color=white)](https://github.com/protectai/llm-guard/stargazers)  
  Comprehensive open-source security toolkit offering modular pre- and post-inference scanners for prompt injection, PII anonymization, secrets detection, and toxicity filtering.

- **[OpenLit](https://github.com/openlit/openlit)** [![GitHub stars](https://img.shields.io/github/stars/openlit/openlit?style=social&color=white)](https://github.com/openlit/openlit/stargazers)  
  OpenTelemetry-native AI runtime observability and guardrail platform offering real-time tracing, prompt/response evaluation, and inline security checks.

- **[Alibi Detect (Seldon)](https://github.com/SeldonIO/alibi-detect)** [![GitHub stars](https://img.shields.io/github/stars/SeldonIO/alibi-detect?style=social&color=white)](https://github.com/SeldonIO/alibi-detect/stargazers)  
  Open-source Python library focused on real-time outlier, adversarial input, and concept-drift detection for production ML and deep learning inference endpoints.

- **[Rebuff](https://github.com/protectai/rebuff)** [![GitHub stars](https://img.shields.io/github/stars/protectai/rebuff?style=social&color=white)](https://github.com/protectai/rebuff/stargazers)  
  Multi-layered self-hardening prompt-injection detector combining heuristics, LLM-based checks, vector similarity, and canary token leakage alerts.

- **[Trail of Bits Fickling (Runtime Hook)](https://github.com/trailofbits/fickling)** [![GitHub stars](https://img.shields.io/github/stars/trailofbits/fickling?style=social&color=white)](https://github.com/trailofbits/fickling/stargazers)  
  Open-source pickle bytecode analyzer and runtime safety hook that intercepts and blocks unsafe deserialization operations when ML models are loaded in production.

- **[Vigil LLM](https://github.com/deadbits/vigil-llm)** [![GitHub stars](https://img.shields.io/github/stars/deadbits/vigil-llm?style=social&color=white)](https://github.com/deadbits/vigil-llm/stargazers)  
  Open-source runtime security scanner combining transformer classifiers, vector similarity, and heuristics to detect prompt injections and jailbreak attempts in real time.

> **💡 Defense-in-Depth Architecture:** Combine **LiteLLM + LLM Guard** (inline prompt/response firewall) with **NVIDIA NeMo Guardrails** (programmable agent policies), **Falco / Tetragon** (eBPF workload runtime enforcement), and **gVisor** (execution isolation) for end-to-end open-source AI runtime security.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-AI-Runtime-Security&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-AI-Runtime-Security&type=date&legend=top-left)

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.

## 💖 Support

Thank you for exploring **Awesome AI Runtime Security**! If you found this curated list helpful, please **star**, **fork**, and **share** this repository with your team and the broader AI security community.

[![Sponsor](https://img.shields.io/badge/Sponsor-Buy%20Me%20a%20Coffee-ea4aaa?style=for-the-badge&logo=github-sponsors)](https://github.com/sponsors/ishandutta2007)

- AI runtime security tools add critical inline defense-in-depth, but organizations must pair runtime guardrails with least-privilege IAM, network micro-segmentation, and deterministic authorization outside the LLM context.

- Self-hosted open-source solutions require proper latency budgeting, high-availability failover, and continuous threat-rule updates.



---



**Made for AI security engineers, DevSecOps teams, platform architects, and open-source builders.**  

Let's make production AI models and autonomous agents safer, observable, and resilient at runtime.
