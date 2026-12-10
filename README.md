# Hi, I'm Himmat Rai 👋

**CS undergrad & chronic thinker building understanding from first principles - from hardware physics and OS kernels to cryptography and distributed systems.**

I'm fascinated by how computing works across the entire vertical stack: how physical laws and registers store state, how kernels orchestrate hardware, and how we can optimize complexity or encode information beyond classical paradigms.

Alongside my systems curiosity, I build production backend and infrastructure software. I recently completed a year long Software Developer placement at NEXT, where I engineered supply chain logistics systems using C#, ASP.NET Core, SQL Server, Azure, and REST APIs working across backend architecture, database design, secure service migrations, CI/CD pipelines, and production debugging.

## What excites me?

- **Systems & Hardware Fundamentals**: Silicon-to-software architecture, OS kernels, hardware-aware optimization, and non-binary / physics-based computing models
- **Security & Cryptography**: Post-Quantum Cryptography (PQC) and Fully Homomorphic Encryption (FHE)
- **Private & Edge AI**: Privacy-preserving inference and low-footprint local execution
- **Theoretical CS**: Computational complexity (P vs. NP) and algorithmic efficiency

## Projects

- **[Local LLM Inference Service Infrastructure](https://github.com/himmat12/Local-LLM-Inferense-Service-Infra)**  
  Docker Compose-based Ollama inference service deployed on a Linux homelab server, with container isolation, persistent model storage, a Python client, Tailscale-based private access, and GitHub Actions deployment automation.

- **[No-ORM Tenant Scoped PostgreSQL API Layer Architecture](https://github.com/himmat12/No-ORM-Tenant-Scoped-PostgreSQL-API-Layer-Architecture.git)**  
  Designed a least-privilege, no-ORM data layer: the app role can only execute SECURITY DEFINER functions owned by a NOLOGIN worker role, tenant tables use forced row-level security keyed to a per-transaction tenant setting, and passwords are bcrypt-hashed in the database with pgcrypto. Provisioned with Docker Compose; called from Python via asyncpg.

- **[Medical AI Triage - Realtime Conversational Voice Bot POC](https://github.com/himmat12/medical-ai-triage-poc.git)**  
  A real-time conversational medical voicebot prototype powered by Infremedica Engine API and built with Python, FastAPI, SQLite, Pipecat, Daily, and STT, LLM, and TTS audio processing pipeline for structured patient-intake workflows and triage.

## Connect

- LinkedIn: [/in/himmat1241](https://www.linkedin.com/in/himmat1241)
- Portfolio: [/himmat.dev](https://himmat.dev)
- Email: himmatrai20@gmail.com
