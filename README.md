# Awesome-AI-Runtime-Security

## Top AI Runtime Security Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on AI Runtime Security, Inline LLM Firewalls, ML Detection & Response (MLDR), Agentic Tool-Call Interception & Kernel/Container Runtime Protection*  

**Last updated: January 2027**



This repository tracks notable **SaaS platforms** and **open-source projects** for **AI Runtime Security**. These tools inspect prompts, model inferences, embeddings, and autonomous agent tool/MCP calls in real time—blocking prompt injections, jailbreaks, PII/secret exfiltration, model tampering, and unauthorized code execution while monitoring runtime behavior across cloud and GPU workloads.



**Examples** include Palo Alto Networks Prisma AIRS (AI Runtime Security), Protect AI, HiddenLayer, Lakera Guard, Aporia, Fiddler AI, Arthur AI, CalypsoAI, NVIDIA NeMo Guardrails, and Noma Security (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, inline LLM gateways and firewalls, programmable inference guardrails, agentic runtime sandboxing, and eBPF runtime threat detection — ideal for AI security engineers, DevSecOps teams, platform architects, and SOC defenders.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## Sector Overview & Market Dynamics

The global AI runtime security and guardrails market is estimated at **$1.5B–$2.5B+ in 2026–2027**, driven by rapid enterprise adoption of production LLMs, RAG pipelines, and autonomous AI agents. The sector is **moderately fragmented with rapid consolidation**, as hyperscalers and cybersecurity incumbents (such as Palo Alto Networks acquiring Protect AI and F5 acquiring CalypsoAI) integrate specialized runtime startups into broader CNAPP and AI security suites alongside fast-growing independent vendors.

## SaaS/Hosted Platforms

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



## Open-Source GitHub Projects



- **[NVIDIA NeMo Guardrails](https://github.com)**  

  Programmable open-source runtime toolkit for adding topical, safety, and security rails to conversational and tool-using LLM agents via Colang policies.



- **[LLM Guard (Protect AI)](https://github.com)**  

  Comprehensive open-source security toolkit offering modular pre- and post-inference scanners for prompt injection, PII anonymization, secrets detection, and toxicity filtering.



- **[Meta Llama Guard & Prompt Guard (Purple Llama)](https://github.com)**  

  Open-source runtime safety classifiers and lightweight injection detectors designed to inspect user prompts, tool outputs, and model responses inline.



- **[OpenGuardrails](https://github.com)**  

  Self-hosted Rust AI gateway and runtime guardrail platform enforcing unified security policies across LLM prompts, MCP servers, tool calls, and agent sandboxes.



- **[Guardrails AI](https://github.com)**  

  Open-source Python runtime validation framework wrapping LLM calls with composable input/output guards to enforce structural integrity, safety, and compliance.



- **[Vigil LLM](https://github.com)**  

  Open-source runtime security scanner combining transformer classifiers, vector similarity, and heuristics to detect prompt injections and jailbreak attempts in real time.



- **[Falco (CNCF)](https://github.com)**  

  Cloud-native runtime security engine using eBPF and kernel syscalls to detect anomalous process execution, unauthorized file reads, and container escapes inside AI inference and agent pods.



- **[Tetragon (Cilium)](https://github.com)**  

  eBPF-based security observability and runtime enforcement tool capable of blocking unauthorized network egress, shell spawns, and credential access by AI workloads at the kernel level.



- **[Trail of Bits Fickling (Runtime Hook)](https://github.com)**  

  Open-source pickle bytecode analyzer and runtime safety hook that intercepts and blocks unsafe deserialization operations when ML models are loaded in production.



- **[Pipelock](https://github.com)**  

  Open-source AI agent runtime egress firewall inspecting mediated HTTP, MCP, and WebSocket traffic to block data exfiltration, SSRF, and unauthorized tool executions.



- **[Occludra AI Security Gateway](https://github.com)**  

  Self-hosted, OpenAI-compatible runtime proxy providing inline PII redaction, credential scrubbing, prompt-injection blocking, and SIEM audit logging.



- **[OpenAI Guardrails Python](https://github.com)**  

  Official open-source runtime wrapper adding configurable input/output safety tripwires and policy checks to OpenAI clients and agentic workflows.



- **[Uber ADR](https://github.com)**  

  Open-source AI Detection and Response framework providing runtime telemetry, prompt-injection threat detection, and security benchmarking for enterprise AI deployments.



- **[Alibi Detect (Seldon)](https://github.com)**  

  Open-source Python library focused on real-time outlier, adversarial input, and concept-drift detection for production ML and deep learning inference endpoints.



- **[OpenLit](https://github.com)**  

  OpenTelemetry-native AI runtime observability and guardrail platform offering real-time tracing, prompt/response evaluation, and inline security checks.



- **[OpenSandbox](https://github.com)**  

  Kubernetes-ready open-source runtime sandbox isolating untrusted AI agent code execution, filesystem mutations, and shell commands.



### Additional Strong Open-Source Options



- **[Rebuff](https://github.com)** for multi-layered self-hardening prompt-injection detection with canary token leakage alerts.

- **[PROMPTPurify](https://github.com)** for ultra-fast CPU-only ONNX prompt-injection filtering with zero external API dependencies.

- **[LiteLLM Proxy (Guardrail Hooks)](https://github.com)** for centralized open-source LLM gateway routing with pluggable pre/post-call security guardrails and budget controls.

- **[SECBLOK Belay](https://github.com)** for lightweight Rust runtime interception of dangerous shell commands and secret leaks in coding agents and MCP servers.

- **[gVisor (Google)](https://github.com)** for user-space kernel sandboxing providing strong runtime workload isolation for untrusted AI inference and code execution.



**Frameworks for building custom systems**: Combine **OpenGuardrails** or **LiteLLM + LLM Guard** (inline prompt/response firewall) with **NVIDIA NeMo Guardrails** (programmable agent policies), **Falco / Tetragon** (eBPF workload runtime enforcement), and **gVisor / OpenSandbox** (execution isolation) for defense-in-depth open-source AI runtime security.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- AI runtime security tools add critical inline defense-in-depth, but organizations must pair runtime guardrails with least-privilege IAM, network micro-segmentation, and deterministic authorization outside the LLM context.

- Self-hosted open-source solutions require proper latency budgeting, high-availability failover, and continuous threat-rule updates.



---



**Made for AI security engineers, DevSecOps teams, platform architects, and open-source builders.**  

Let's make production AI models and autonomous agents safer, observable, and resilient at runtime.
