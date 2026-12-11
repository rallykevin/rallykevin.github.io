---
layout: homepage
---

<h1 id="about-me"></h1>

I am an Assistant Professor in the Department of Computer Engineering at Kyung Hee University, where I lead the <a href="https://spicslab.github.io">Secure and Private Intelligence Computing Systems Lab (SPICS Lab)</a>. I received my Ph.D. from Seoul National University, advised by <a href="http://sor.snu.ac.kr/document/professors">Yunheung Paek</a> of <a href="http://sor.snu.ac.kr/">SORLab</a>.

AI services sit between untrusted inputs and sensitive data, so my lab secures them in both directions: keeping attacks out of AI systems and keeping data from leaking out of them. Our research spans four threads:

* **Secure AI systems (main focus).** Agentic AI is only as safe as the harness around it. We defend against jailbreaks, prompt injection, RAG poisoning and unsafe tool use (e.g., via MCP) with prompt sanitization, AI data-loss prevention (AI-DLP), evasion-resistant guardrails and isolated AI workloads, and extend this to AI data-center security: asset monitoring, anomaly detection and resilience under attack.
* **Privacy-preserving AI.** Privacy-Enhancing Technologies (PETs) such as FHE, MPC, ZKP, differential privacy and TEEs let LLM, RAG and on-device AI services compute on data they never see in the clear. We make them practical through hardware acceleration, compiler support and algorithm–system co-design.
* **Next-generation cryptography.** The post-quantum transition now has deadlines (NIST deprecates RSA and ECC after 2030; Korea targets 2035), but adoption is uneven: hybrid post-quantum key exchange already covers most browser traffic, while servers, certificates, embedded devices and certified modules lag behind. We close those gaps with efficient, side-channel-hardened PQC and FHE implementations, accelerators and validated modules (e.g., KCMVP) to bring the quantum-safe transition forward.
* **AI for security.** We also turn AI on security itself: AI agents that discover vulnerabilities, and red-teaming of AI-driven software engineering, finding and exploiting the flaws that automated code generation and agentic development pipelines introduce.

Alongside research, I advise and co-develop with a number of companies and research institutes on these topics. My long-term goal is to make secure and privacy-preserving computation as conventional as everyday computing. See my <a href="https://rallykevin.github.io/assets/files/kvnamcv.pdf">CV</a> and <a href="https://rallykevin.github.io/publications/">publications</a>, and feel free to contact me if you are interested in collaboration or in joining the lab.

{% include_relative _includes/news.md %}

{% include_relative _includes/contact.md %}
