### 🤖 Self-Healing Autonomous DevOps Agent
**Java 21 · Spring Boot · Docker · LangChain4j · Gemini · GitHub Webhooks**

Built an AI-powered DevOps agent that detects failing tests, diagnoses failures using Gemini, generates code fixes, validates patches, and automatically pushes verified repairs to GitHub.

- Implemented event-driven automation using GitHub push webhooks and HMAC-SHA256 signature verification.
- Executed Maven tests in isolated Docker containers.
- Integrated Gemini through LangChain4j for failure analysis and automated patch generation.
- Added patch validation, independent test verification, and bounded retry handling.
- Automated Git commit and push only after successful verification.

**[View Source Code](https://github.com/GauriKansal6533/self-healing-devops-agent)**
