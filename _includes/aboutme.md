## About Me

I am an Assistant Professor in the Department of Computer Engineering at Kyung Hee University (KHU), where I lead the <a href="https://spicslab.github.io">Secure and Private Intelligence Computing Systems Lab (SPICS Lab)</a>. I received my B.S. and Ph.D. in Electrical and Computer Engineering from Seoul National University (SNU), advised by <a href="http://sor.snu.ac.kr/document/professors">Yunheung Paek</a> of <a href="http://sor.snu.ac.kr/">SORLab</a>. I served my mandatory military service in the ROK Air Force, where I first got hands-on with computer security.

My research began with hardware security, including monitoring mechanisms and Trusted Execution Environments (TEEs), expanded to privacy-enhancing technologies (PETs) such as efficient machine learning over fully homomorphic encryption (FHE), and now centers on securing AI systems themselves.

AI services sit between untrusted inputs and sensitive data, so my lab secures them in both directions: keeping attacks out of AI systems and keeping data from leaking out of them. Our research spans four threads:

* **Secure AI systems (main focus).** Agentic AI is only as safe as the harness around it. We defend against jailbreaks, prompt injection, RAG poisoning and unsafe tool use (e.g., via MCP) with prompt sanitization, AI data-loss prevention (AI-DLP), evasion-resistant guardrails and isolated AI workloads, and extend this to AI data-center security: asset monitoring, anomaly detection and resilience under attack.
* **Privacy-preserving AI.** Privacy-Enhancing Technologies (PETs) such as FHE, MPC, ZKP, differential privacy and TEEs let LLM, RAG and on-device AI services compute on data they never see in the clear. We make them practical through hardware acceleration, compiler support and algorithm–system co-design.
* **Next-generation cryptography.** The post-quantum transition now has deadlines (NIST deprecates RSA and ECC after 2030; Korea targets 2035), but adoption is uneven: hybrid post-quantum key exchange already covers most browser traffic, while servers, certificates, embedded devices and certified modules lag behind. We close those gaps with efficient, side-channel-hardened PQC and FHE implementations, accelerators and validated modules (e.g., KCMVP) to bring the quantum-safe transition forward.
* **AI for security.** We also turn AI on security itself: AI agents that discover vulnerabilities, and red-teaming of AI-driven software engineering, finding and exploiting the flaws that automated code generation and agentic development pipelines introduce.

My research vision is to <strong>design efficient Security and Privacy Enhancing Computing Systems</strong>. While PETs have achieved significant theoretical and mathematical progress, they are still far from widespread deployment due to their computational complexity. I draw inspiration from the history of Artificial Intelligence: envisioned since the 1970s, AI only became practically deployable with 21st-century hardware and software innovations such as GPUs, distributed systems, and large-scale frameworks. I believe PETs can follow a similar path, becoming practical through retrofitted HW/SW innovations. Ultimately, my goal is to make secure and privacy-preserving computation as conventional and accessible as everyday computing.

Alongside research, I advise and co-develop with a number of companies and research institutes on these topics.

You can find most of the information below on my <a href="https://rallykevin.github.io/assets/files/kvnamcv.pdf">Curriculum Vitae(CV)</a>, if you prefer accessing via PDF.

### Education
* Seoul National University, BS in Electrical and Computer Engineering (Mar. 2014-Feb. 2020). I left for my military service between 2017-2019.
* Seoul National University, MS/Ph.D combined in Electrical and Computer Engineering (Mar. 2020-Feb. 2026). Advised by Yunheung Paek.

### Skills
* <strong>Languages:</strong> I am fluent in Korean, English, and French. I spent my youth in Sevres and Paris, France, and hold a diplomat of DELF B2.
* <strong>Programming Languages:</strong> I mainly use C/C++, Python, HDL verilog, and JAVA. I have been working with Rust for some time.
* <strong>Tools/Frameworks:</strong> Vitis, Vivado, Xcellium, Synopsys DC, Tensorflow, Pytorch, Docker, Git, Linux

### Research Experience
Some projects (with fundings, PI : my advisor, Yunheung Paek) that I have worked on are :
* <strong>Privacy-Preserving Neural Network Inference System</strong> funded by NRF, South Korea (Oct. 2023-present). I am the project leader, designing the overall framework and the FHE transpiler.
* <strong>Secure FHE Key Management System</strong> funded by CryptoLab (Mar. 2023-Apr. 2024). I was the TEE software engineer.
* <strong>Neural Network to FHE Transpiler</strong> funded by ETRI (Oct. 2023-Nov. 2024). I was the FHE transpiler engineer devising FHE dialects and translation rules.
* <strong>PEC Platform Development</strong> funded by the National Intelligence Service of South Korea (Mar. 2022-Nov. 2022). I designed the methodology to weave multiple privacy-preserving techniques together and a methodology that suggests the appropriate privacy-preserving technique for each sub-routines of a given (unencrypted) program.
* <strong>FPGA Accelerator for FHE</strong> funded by the National Intelligence Service of South Korea (Mar. 2021-Nov. 2021). I was the <strong>sole participant</strong>, covering from algorithm analysis to system integration.
* <strong>Designing HW/SW-based Computing Base for Secure Boxes</strong> funded by IITP, South Korea (Sep. 2021-present). I implemented HW/SW-based isolated VMs with TEEs and HE.
* <strong>Designing PQC Accelerators</strong> funded by Samsung Electronics, South Korea (Sep. 2020 - Sep. 2024). Integrated and optimized the HW modules.
* <strong>FPGA-based Trusted Execution Environments</strong> funded by NRF, South Korea (Mar. 2020-July. 2022). I implemented TEE isolation systems on FPGAs.

### Honors and Awards
* Excellence Paper Award from ACK 2024 in May. 2024
* Award for Excellence in TA from Seoul National University in Jan. 2024
* NIPA Director Award from ASK 2023 in Jun. 2023
* <strong>Undang Academic Award</strong> from KIPS, Best Graduate Student Paper Award in Dec. 2021

I also was granted for scholarships
* <strong>BK21+ Scholarship</strong> by the Ministry of Education of Korea (Mar. 2020-present)
* <strong>SNU graduate student schoparship</strong> by Seoul National University (Mar. 2022-Feb. 2024)

### Miscellaneous (rather gibberish)
I used to play baseball a lot as a short-stop position during my undergraduate years. I really wanted to be a pitcher but seems that my elbow is not strong enough even for a university division. I also liked to develop gadgets that I suddenly got interested in such as electric wheel for bicycles. I began having hands-on works on computer security during my military service.

I like watching Formula 1. Great fan of Red Bull Racing. Sometimes I also watch WEC races as white noise during coding.

<!--
<center>
<img 
  src="~@source/../../assets/img/lohen.png"
  width="50%"
  height="50%"
/>
</center>
-->