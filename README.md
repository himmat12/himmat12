# Hi, I'm Himmat Rai 👋

**CS undergrad & chronic thinker who likes to build understanding from first principles.**

I build backend and infrastructure focused projects, with interests in Cryptography, Machine Learning, privacy-preserving inference, and systems engineering.

I recently completed a Software Engineering placement at **NEXT**, where I contributed to production supply-chain logistics systems using C#, ASP.NET Core, SQL Server, Azure, and REST APIs. My work included backend development, database design, secure service migrations, testing, deployment, and technical documentation.

## Research Interests

- Privacy-preserving inference 
- Post Quantum Cryptography
- Fully Homomorphic Encryption
- Computational Complexity (P vs NP)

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
