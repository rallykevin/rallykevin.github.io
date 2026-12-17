## About Me

I am an Assistant Professor in the Department of Computer Engineering at Kyung Hee University (KHU), where I lead the <a href="https://spicslab.github.io">Secure and Private Intelligence Computing Systems Lab (SPICS Lab)</a>. I received my B.S. and Ph.D. in Electrical and Computer Engineering from Seoul National University (SNU), advised by <a href="http://sor.snu.ac.kr/document/professors">Yunheung Paek</a> of <a href="http://sor.snu.ac.kr/">SORLab</a>. I served my mandatory military service in the ROK Air Force, where I first got hands-on with computer security.

My research began with hardware security, including monitoring mechanisms and trusted execution environments (TEEs). I later studied how to make machine learning efficient on data encrypted with fully homomorphic encryption (FHE). Today I draw on both areas to secure AI systems and protect the data they process.

AI services sit between untrusted inputs and sensitive data, so my lab secures them in both directions: keeping attacks out of AI systems and keeping data from leaking out of them.

* **Secure AI systems.** We study how a TEE can isolate the prompt sanitizer in an AI data loss prevention (AI-DLP) gateway. The sanitizer reads a prompt and removes sensitive details before the gateway sends it to an external model. Our work on agent guardrails addresses jailbreaks, prompt injection, poisoned retrieval results and unsafe tool calls through the Model Context Protocol (MCP). At the data-center level, we study asset monitoring, anomaly detection and resilience under attack.
* **Privacy-preserving AI.** We study which parts of retrieval and inference need to run inside a TEE to protect user queries and model weights. With FHE, a server can evaluate a model directly on encrypted inputs. Other privacy-enhancing technologies we study include secure multiparty computation (MPC), zero-knowledge proofs (ZKPs) and differential privacy. We use hardware acceleration, compiler support and algorithm–system co-design to make these techniques practical for language models, retrieval-augmented generation (RAG) and on-device AI.
* **Next-generation cryptography.** The post-quantum transition now has deadlines (NIST deprecates RSA and ECC after 2030; Korea targets 2035), but adoption is uneven: hybrid post-quantum key exchange already covers most browser traffic, while servers, certificates, embedded devices and certified modules lag behind. We close those gaps with efficient, side-channel-hardened PQC and FHE implementations, accelerators and validated modules (e.g., KCMVP) to bring the quantum-safe transition forward.
* **AI for security.** We also turn AI on security itself: AI agents that discover vulnerabilities, and red-teaming of AI-driven software engineering, finding and exploiting the flaws that automated code generation and agentic development pipelines introduce.

You can find most of the info. in my <a href="https://rallykevin.github.io/assets/files/kvnamcv.pdf">Curriculum Vitae (CV)</a>, if you prefer accessing via PDF.

### At a Glance
* <strong>2026 – present:</strong> Assistant Professor, Department of Computer Engineering, Kyung Hee University, and PI of <a href="https://spicslab.github.io">SPICS Lab</a>.
* <strong>2020 – 2026:</strong> Ph.D. in Electrical and Computer Engineering, Seoul National University (<a href="http://sor.snu.ac.kr/">SORLab</a>, advisor: <a href="http://sor.snu.ac.kr/document/professors">Yunheung Paek</a>). Dissertation: <em>Optimizations for Fast and Precise Privacy-Preserving Machine Learning as a Service over Encrypted Data</em>.
* <strong>2014 – 2020:</strong> B.S. in Electrical and Computer Engineering, Seoul National University.
* <strong>2017 – 2019:</strong> Mandatory military service, Republic of Korea Air Force.

### Honors & Awards
* Excellence Paper Award, Annual Conference of KIPS (ACK 2024)
* Award for Excellence in Teaching Assistant, Seoul National University (2024)
* NIPA Director Award, Annual Symposium of KIPS (ASK 2023)
* <strong>Undang Academic Award</strong> (Best Graduate Student Paper Award), KIPS (2021)
* Best Paper Award, Annual Symposium of KIPS (ASK 2021)
* Scholarships: BK21+ Scholarship by the Ministry of Education of Korea (2020 – 2021, 2023 – 2026); Seoul National University graduate student scholarship (2022 – 2024)

### Join the Lab
SPICS Lab is looking for graduate students (M.S., Ph.D., and combined), undergraduate interns, and participants in our company and research-institute internship programs. You do not need a security background to start: internships are tailored to where you are, from a first taste of research to joining ongoing graduate-level projects. Please read the lab's <a href="https://spicslab.github.io/contact/">contact page</a> first, then email me with your CV and a short note on what you would like to work on. Current openings and internship topics are posted on the <a href="https://spicslab.github.io">lab website</a>.

### Collaboration
I work closely with companies and research institutes on the topics above, from technical advising and joint development to evaluation and planning committees, and I serve on program committees and working groups of academic societies. If your organization is facing a problem in AI security, data privacy, or the post-quantum migration, I am happy to talk.

### Beyond Research
I grew up in Sèvres and Paris, so I speak French (DELF B2) alongside Korean and English. I played a lot of baseball as a shortstop during my undergraduate years and really wanted to be a pitcher, but my elbow had other plans. I like building gadgets I suddenly get interested in, such as an electric wheel for a bicycle, and I got my first hands-on experience with computer security during my military service. I watch Formula 1 as a Red Bull Racing fan, and sometimes leave WEC races on as white noise while coding.
