# Yousef Aldali

I build software around language models. Much of the work below is about the part where they get things wrong: catching it, measuring it, and deciding what the model shouldn't be trusted with.

I graduated from the University of Birmingham in 2026 with a BSc in Artificial Intelligence and Computer Science. I work in Arabic and English, and so do two of the projects below.

[LinkedIn](https://linkedin.com/in/yousef-aldali) · [yousef13aldali@gmail.com](mailto:yousef13aldali@gmail.com)

## Selected work

### [AgentMedic](https://github.com/YousefAldali/AgentMedic)

<a href="https://github.com/YousefAldali/AgentMedic"><img src="images/agentmedic.png" alt="AgentMedic dashboard during an incident: two agents are failing and a rollback is waiting for approval"></a>

An agent that looks after other agents. It notices when one starts failing or quietly giving wrong answers, works out why, and applies the fix. Anything risky waits for a person to approve it. I built it for the HUMAIN Future AI Builders Hackathon.

In a scripted benchmark of 11 failure scenarios it recovered from all of them, in 34.5 seconds on average. A retry-and-restart baseline recovered from none.

Python, Streamlit

### [Educational Code Analyser](https://github.com/YousefAldali/AI-Powered-Educational-Code-Analyzer)

My final-year project. Students paste in Python, Java or C# and get an explanation of what's wrong and why, not only a flagged line. Static analysis runs first, then a CodeBERT classifier I fine-tuned for each language, then Qwen2.5-Coder writes the explanation.

Macro-F1 was 0.82 on C# and 0.66 on both Python and Java. In a study with 30 participants it scored 71.8 on the System Usability Scale.

PyTorch, Hugging Face, Flask, React

### [Care-home guidance robot](https://github.com/YousefAldali/FY_Robotics)

<a href="https://github.com/YousefAldali/FY_Robotics"><img src="images/care-home.jpg" width="420" alt="Top-down view of the simulated care home in Webots"></a>

A simulated robot that guides people with dementia around a care home without crowding them. It maps the building with LiDAR, then plans routes using a version of A* that treats personal space as a cost. Built with [FK-75](https://github.com/FK-75).

Over 48 trials, the most cautious setting also took the shorter route: 34.6 m on average, against 42.0 m for the baseline. It received the highest grade in the module.

Python, Webots, BreezySLAM

### [Omni-Ops](https://github.com/YousefAldali/Capstone_Project-)

A fares and refunds assistant for a fictional transit authority, in Arabic, English and Arabizi. The model reads the message, but ordinary code decides the refund. When we let the model run the process itself, it got the refund flag right in 7 of 22 cases. The fixed workflow got all 22.

This was a six-person capstone at SDAIA Academy.

Python, FastAPI, Ollama

### [Service Monitor](https://github.com/YousefAldali/service-monitor)

A small uptime dashboard that checks a list of sites every 30 seconds. It runs in Docker containers on a local Kubernetes cluster.

Node, React, Docker, Kubernetes

## Before and alongside the code

- **Cybersecurity awareness trainer, 2026.** Ran sessions for more than 1,500 employees at organisations including Alinma Bank, KAFD and NADEC.
- **Saudi Telecom Company, 2022–23.** Volunteer assistant project manager on a digital literacy campaign that taught 200+ older people to use government apps.
- **Mbeta, 2022–23.** Co-founded a medical scrubs brand and handled the product design, website and supply chain.
- **Afya Medical Group, 2019–21.** Ran online sales on Amazon and Noon.

Certifications: CompTIA Security+ (2021), McKinsey Forward (2024), Power BI from Tuwaiq Academy (2025), Cloud Security Fundamentals from Misk (2025).
