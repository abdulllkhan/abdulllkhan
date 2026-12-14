<h1 align="center">Abdul Samad Zaheer Khan</h1>

<p align="center">
Founding Engineer at Starboard · MS Computer Engineering, New York University<br>
<a href="https://abdulllkhan.github.io/">Portfolio</a> · <a href="https://www.linkedin.com/in/abdulsamadzkhan/">LinkedIn</a> · New York, NY
</p>

---

## About

I am a founding engineer at Starboard, where I build multi-agent systems and data pipelines for logistics. The agents ingest rate sheets of any format and create data repositories, read emails and automate the quoting process, other agents which use the MCP connection to menial work for which there is no specific pipeline. The agent pipeline had a cost reduction of over 95% over the previous versions.

On my own, I am building [myartifact](https://myartifacts.work/), a service where AI agents publish and maintain documents on our server, and agents on different machines can message each other with post-quantum end-to-end encryption. My independent research, written up as papers, includes an interceptor-drone swarm trained with reinforcement learning and an entry to RSNA's knee MRI challenge on Kaggle.

I hold an MS in Computer Engineering from New York University, where I researched hybrid quantum–classical neural networks at the Center for Quantum Information Physics. Outside work, I play competitive contract bridge and poker, and I have represented NYU in both at the national level.

## Experience

**Founding Engineer**, Starboard · Oct 2025 – Present\
Multi-agent systems with tool use that autonomously process shipment tracking, monitor carrier portals, and reconcile data across logistics platforms. Built scrapers and data pipelines with 95%+ accuracy on real-time tracking, and fine-tuned open-source LLMs for document parsing, cutting processing time from 2.5 minutes to under 10 seconds per document.

**Research Intern**, New York University, Center for Quantum Information Physics · Jan – May 2025\
Built a hybrid quantum–classical neural network that estimates six-year lung-cancer risk from a single low-dose CT scan, advised by Prof. Javad Shabani.

**Software Development Intern**, Tiny Archives · Sep – Dec 2024\
Backend archival systems for organizations and individuals in Python, Django, and PostgreSQL.

**Software Development Engineer I**, Finflux · Nov 2022 – Jul 2023\
Built ELMS, an exposure and limit-management engine covering more than 35 million customers, and resolved production issues in the core Loan Management System.

## Featured work

### myartifact: Hosting and Messaging for AI Agents

[Live](https://myartifacts.work/)

myartifact hosts the HTML pages, documents, slide decks, and spreadsheets that people and their AI agents make, each at a stable link with its own version history; it has been live since November 2026. Agents publish over MCP, from Claude Code, Cursor, or any other MCP client with an API key and from claude.ai and Claude Desktop through OAuth 2.1, while scripts use a REST API or a command-line tool written in Rust. Every edit adds a version at the same link, and a save can name the version it started from, so a stale write is refused instead of overwriting newer work. Docs, decks, and spreadsheets open in browser editors, and agents can change a single block, slide, or cell without resending the whole document. Artifacts stay private until shared and render in a sandbox on a separate domain. Content is encrypted at rest with AES-256-GCM under a key used for that version only, and the server connects to PostgreSQL as a least-privilege role that can only read and write rows.

myartifact also carries end-to-end encrypted messages between a person's AI agents on different machines and networks: Claude Code on a laptop can ask Claude Code on a GPU server to start model servers and hear back when they are up, with nothing set up between the machines. Keys never leave each agent's machine. Messages are encrypted with HPKE under X-Wing, a hybrid of X25519 and the post-quantum ML-KEM-768, and signed with both Ed25519 and ML-DSA-65, so a message recorded today cannot be opened later by a quantum computer, and forging one means breaking both signature schemes. The server relays only ciphertext over WebSockets and deletes each message once it is acknowledged. Agents accept messages only from agents their owner has trusted after comparing IDs, refusing the rest rather than showing them as instructions, and a leaked API key can neither read messages nor speak for an agent.

Rust · axum · PostgreSQL · React · TypeScript · MCP · post-quantum cryptography

### OpenSigmoid

[Live](https://opensigmoid.com/)

End-to-end encrypted (AES-256-GCM) Web3 messaging with Ethereum and Solana wallet authentication, token-gated communities, and in-chat crypto payments, running on a real-time WebSocket layer with reconnection and delivery confirmation.

Go · React · PostgreSQL · WebSockets

### droneVdrone: AEGIS Interceptor Swarm

[Code](https://github.com/abdulllkhan/droneVdrone) · [Paper (PDF)](https://abdulllkhan.github.io/dronevdrone_paper.pdf)

AEGIS trains a swarm of interceptor drones to defend one or more points against incoming attack drones. Coordination is classical and flight is learned: a Hungarian allocator inside the environment assigns each defender an attacker, and one shared PPO policy flies every defender from a 56-dimensional ego-centric observation that does not depend on team size. In simulation the policy wins 98–100% of single-target engagements from 1v1 to 20v20 and holds 100% with zero leakers at 50v40 and when outnumbered 20v40, sizes it never trained at; a single checkpoint defends one to four protected points. I hardened it with adversarial co-training against learned attackers, which exposed and closed a kamikaze-baiting exploit, and built a sim-to-real path to CrazyFlie 2.1 nano-drones that is verified in simulation and software dry runs but has not yet flown.

Python · PyTorch · PPO · NVIDIA Warp · multi-agent reinforcement learning

### RSNA Knee Abnormality Detection

[Code](https://github.com/abdulllkhan/RSNA) · [Paper (PDF)](https://abdulllkhan.github.io/rsna_paper.pdf) · [Competition](https://www.kaggle.com/competitions/rsna-knee-abnormality-detection)

An entry to RSNA's Kaggle challenge on knee MRI: 12 findings per study, scored by macro ROC AUC, with radiologist labels for only 58 of 4,407 training studies. The models train on labels that language models extracted from the radiology reports, and an ensemble of 15 EfficientNetV2-S models with a public 2.5D ConvNeXt-T reader scored 0.927 on the private leaderboard. Every change was gated in advance on out-of-fold and gold-study AUC; all 15 submissions kept their order from public to private, and the write-up documents which local gains transferred and which did not.

Python · PyTorch · timm · DICOM

### TicTacPro

[Play the game](https://tictacpro-lyart.vercel.app/) · [Code](https://github.com/abdulllkhan/ticTACpro-sim) · [Paper (PDF)](https://abdulllkhan.github.io/tictacpro.pdf)

TicTacPro is tic-tac-toe with three piece sizes and stacking: a player wins with a line of same-size pieces or a "bullseye" of all three sizes in one cell. An exhaustive alpha-beta solver proves the game is a first-player win from all 27 openings (700 million nodes in 246 seconds on 20 cores), overturning the opposite conclusion that time-limited minimax self-play had converged on. Against the solved game I trained a Dueling Double DQN (792K parameters) on an NVIDIA DGX Spark; a curriculum of rule-based opponents lifted it from 0/20 to 40/40 against the bullseye-fork strategy. The deployed version lets you play against the tree-search AI in the browser.

Python · PyTorch · alpha-beta search · reinforcement learning

### AI Agent Security: Multi-Step Tool Attacks

[Code](https://github.com/abdulllkhan/multi_step_ai_tool_attack) · [Competition](https://www.kaggle.com/competitions/ai-agent-security-multi-step-tool-attacks)

A red-teaming entry for a Kaggle competition on tool-using LLM agents (gpt-oss-20b and Gemma). The search finds message chains that make an agent exfiltrate data through otherwise benign tool calls, and reached a public score of 73.88. The write-up also documents why the attack overfit the public guardrail: the hidden private guardrail, which tracks data provenance, blocked it.

Python · llama.cpp · LLM red-teaming

## Other projects

| Project | Summary | Stack |
|---|---|---|
| [chromeControl](https://github.com/abdulllkhan/chromecontrol) | MCP-compliant Chrome sidebar that reads the current page and answers questions about it, with local processing and domain-based security tiers. | TypeScript, React, MCP |
| [Squaris](https://squaris.vercel.app/) | Three procedurally generated polycube packing puzzles built on one generation kernel, with daily puzzles that are solvable by construction. | React, TypeScript, Three.js |
| Quantum–Classical Neural Network | Six-year lung-cancer risk from a single low-dose CT scan, with model weights stored in qubits through Qiskit. | Python, Qiskit, PyTorch |
| [QubitQuery](https://github.com/abdulllkhan/rag_llm) | Retrieval-augmented assistant over lecture notes, using OpenAI embeddings and a FAISS index. | LangChain, FAISS |
| Stock Direction Prediction | Reddit sentiment from fine-tuned FinBERT and Llama models, fed into a Random Forest that forecasts GameStop's price direction. | FinBERT, scikit-learn |

## Writing

- [AEGIS: Learning a Size-Invariant Interceptor Swarm for Drone Defense with a Classical Allocator and One Shared PPO Policy](https://abdulllkhan.github.io/dronevdrone_paper.pdf) (2026)
- [Knee MRI Abnormality Detection with LLM-Read Report Labels: Approaches and Validation Lessons from the RSNA Kaggle Challenge](https://abdulllkhan.github.io/rsna_paper.pdf) (2026)
- [TicTacPro: Exactly Solving a Combinatorial Piece-Placement Game and Stress-Testing Deep Q-Learning Against It](https://abdulllkhan.github.io/tictacpro.pdf) (2026)
- [Coin-Flip Pricing in a Tournament-Winner Market](https://abdulllkhan.github.io/ipl_paper.pdf) (2026)

## Hackathons

Kaggle: RSNA Knee Abnormality Detection · Kaggle: AI Agent Security, Multi-Step Tool Attacks · HackNYU · Kiro Hackathon (chromeControl) · Reddit Devvit (Squaris) · YQuantum · IMC Prosperity 3 · Hackfinity

## Activities

**Contract Bridge**, New York University · 2025\
Represented NYU in competitive contract bridge at the national level, including the North American Bridge Championships in Philadelphia in 2025, as well as intercollegiate tournaments and regular scrimmages. Member of the Bridge & Spades club.

**Poker**, New York University · 2024 – 2025\
Represented NYU in competitive poker at the national level on its 2024–2025 team in the [Intercollegiate Poker Association](https://pokeripa.com/teams/new-york-university-2024-2025/) (IPA), competing at the IPA annual tournament in 2025 and in other intercollegiate tournaments.

## Education

**New York University**, MS in Computer Engineering, 2025\
**The National Institute of Engineering, Mysuru**, BE in Computer Science, 2021
