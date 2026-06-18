<div align="center">
  
  <img src="assets/banner.png" alt="Awesome Agentic Coding Prompts" width="100%">
  
  <h1>Awesome Agentic Coding Prompts</h1>
  
  <p><strong>The Largest AI Prompts Directory for Software Engineers</strong></p>
  
  [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
  [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
  [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
  [![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://github.com/Dziqha/awesome-agentic-coding-prompts/graphs/commit-activity)
  [![Prompts](https://img.shields.io/badge/Prompts-20+-blue.svg)](prompts/)
  
  <p>A comprehensive collection of elite-tier prompts for <strong>Vibe Coding</strong> and <strong>Agentic Engineering</strong>. These prompts transform AI agents into specialized engineering experts capable of autonomous, production-grade software development.</p>
  
</div>

---

## Table of Contents

- [What is Agentic Coding?](#what-is-agentic-coding)
- [Prompt Categories](#prompt-categories)
  - [01. Architecture Design](#01-architecture-design)
  - [02. Backend Engineering](#02-backend-engineering)
  - [03. Frontend & UI/UX](#03-frontend--uiux)
  - [04. Mobile Development](#04-mobile-development)
  - [05. DevOps, SRE & Cloud](#05-devops-sre--cloud)
  - [06. Database & Data Engineering](#06-database--data-engineering)
  - [07. Security & Cryptography](#07-security--cryptography)
  - [08. AI & Machine Learning](#08-ai--machine-learning)
  - [09. Bot & Automation](#09-bot--automation)
- [Usage Guidelines](#usage-guidelines)
- [Contributing](#contributing)
- [License](#license)

---

## What is Agentic Coding?

Agentic Coding is a paradigm where AI agents act as autonomous engineering partners, capable of:

- Architecting scalable systems from high-level requirements
- Implementing production-grade code with minimal human intervention
- Enforcing strict engineering standards and best practices
- Automating infrastructure provisioning and deployment pipelines
- Optimizing performance and security at every layer

This repository contains **master prompts** that transform AI agents into specialized engineering experts across the entire software development lifecycle.

---

## Prompt Categories

### 01. Architecture Design

System design and architectural patterns for scalable applications.

- **[Event-Driven Microservices](prompts/01-architecture-design/event-driven-microservices.md)** - Master prompt for designing event-driven architectures with Kafka/RabbitMQ, Saga pattern, event sourcing, and CQRS. Includes idempotency, distributed tracing, and compensation flows.

- **[Serverless AWS CDK](prompts/01-architecture-design/serverless-aws-cdk.md)** - Comprehensive prompt for building serverless applications with AWS Lambda, API Gateway, DynamoDB, and EventBridge using Infrastructure as Code (CDK). Includes Step Functions orchestration and cost optimization.

### 02. Backend Engineering

High-performance backend services and APIs.

- **[Go High-Performance API](prompts/02-backend-engineering/go-high-performance-api.md)** - Ultra-optimized Golang API using fasthttp, pgx connection pooling, zero-allocation patterns, and graceful shutdown. Targets 50,000+ req/s with p99 latency under 10ms.

- **[Rust gRPC Services](prompts/02-backend-engineering/rust-grpc-services.md)** - Production-grade gRPC microservices in Rust with Tonic, sqlx, async/await, and compile-time query verification. Includes unary and streaming RPCs.

- **[GraphQL Federation Node.js](prompts/02-backend-engineering/graphql-federation-node.md)** - Apollo GraphQL Federation for breaking down monoliths into federated microservices with schema stitching and distributed queries.

- **[Go + PostgreSQL Microservices](prompts/02-backend-engineering/go-postgres.md)** - Enterprise-grade microservices with Golang, GORM, and PostgreSQL. Clean architecture, database optimization, and horizontal scaling.

### 03. Frontend & UI/UX

Modern frontend frameworks and UI optimization.

- **[Next.js 14+ App Router](prompts/03-frontend-ui-ux/nextjs-app-router-scalable.md)** - Scalable Next.js architecture with Server Actions, Server Components, streaming SSR, and global state management. Includes performance optimization and SEO.

- **[SvelteKit Lightweight UI](prompts/03-frontend-ui-ux/sveltekit-lightweight-ui.md)** - Ultra-lightweight reactive UI components with SvelteKit and Tailwind CSS. Minimal bundle size and instant page loads.

- **[Three.js WebGL Optimization](prompts/03-frontend-ui-ux/threejs-webgl-optimization.md)** - High-performance 3D rendering in the browser with Three.js. Includes geometry optimization, texture compression, and memory management.

### 04. Mobile Development

Native and cross-platform mobile applications.

- **[Flutter Clean BLoC](prompts/04-mobile-development/flutter-clean-bloc.md)** - Flutter architecture using BLoC pattern, dependency injection, and clean architecture principles. Includes state management and testing strategies.

- **[React Native Bridging](prompts/04-mobile-development/react-native-bridging.md)** - Native module development for React Native with Swift (iOS) and Kotlin (Android). Includes performance optimization and memory management.

### 05. DevOps, SRE & Cloud

Infrastructure automation and cloud deployment.

- **[Terraform Kubernetes Cluster](prompts/05-devops-sre-cloud/terraform-k8s-cluster.md)** - Production-grade Kubernetes cluster provisioning with Terraform. Includes auto-scaling, monitoring, and disaster recovery.

- **[GitHub Actions CI/CD Pipeline](prompts/05-devops-sre-cloud/github-actions-cicd-pipeline.md)** - Complete CI/CD pipeline with linting, testing, Docker builds, security scanning, and multi-environment deployments.

- **[Observability: Grafana + Prometheus](prompts/05-devops-sre-cloud/observability-grafana-prometheus.md)** - Custom metrics, dashboards, and alerting with Prometheus and Grafana. Includes SLO/SLI tracking and incident response.

- **[K3s VPS Deployment](prompts/05-devops-sre-cloud/k3s-deployment.md)** - Automated Kubernetes deployment on VPS with K3s and Docker. Security hardening, zero-downtime deployments, and monitoring.

### 06. Database & Data Engineering

Database optimization and data pipeline design.

- **[PostgreSQL Advanced Tuning](prompts/06-database-data-eng/postgres-advanced-tuning.md)** - Deadlock analysis, slow query optimization, indexing strategies, and connection pooling. Includes query plan analysis and vacuum tuning.

- **[Redis Caching Strategies](prompts/06-database-data-eng/redis-caching-strategies.md)** - Redis implementation for session management, query caching, and cache invalidation patterns. Includes pub/sub and distributed locking.

### 07. Security & Cryptography

Security hardening and cryptographic implementations.

- **[End-to-End Encryption Chat](prompts/07-security-cryptography/e2ee-chat-implementation.md)** - E2EE architecture for chat applications using Signal Protocol, IndexedDB for key storage, and recovery code mechanisms.

- **[OAuth2 + JWT Security](prompts/07-security-cryptography/oauth2-jwt-security.md)** - Secure OAuth2 implementation with JWT tokens, refresh token rotation, and XSS/CSRF prevention. Includes token revocation and audit logging.

- **[API Key Management](prompts/07-security-cryptography/api-key-management.md)** - Secure API key system with bcrypt hashing, rate limiting, scope-based authorization, and automatic rotation. **CRITICAL**: Uses consistent camelCase naming (`apiKey`) to prevent parsing errors.

### 08. AI & Machine Learning

AI/ML pipelines and model deployment.

- **[RAG Pipeline with LangChain](prompts/08-ai-machine-learning/rag-pipeline-langchain.md)** - Retrieval-Augmented Generation architecture with vector databases (Pinecone/Milvus), embedding models, and context retrieval optimization.

- **[LLM Fine-tuning Scripts](prompts/08-ai-machine-learning/llm-finetuning-scripts.md)** - Fine-tuning setup for open-source LLMs (Llama/Mistral) using PyTorch, LoRA, and quantization. Includes dataset preparation and evaluation.

### 09. Bot & Automation

Intelligent bots and automation systems.

- **[Clean Telegram Bot (Telethon)](prompts/09-bot-and-automation/clean-telegram-bot-telethon.md)** - Professional Telegram bot with Telethon (MTProto). **STRICT RULES**: Zero emojis, inline buttons only, auto-delete messages, loading animations (NO ghost messages).

- **[Clean Telegram Bot UI](prompts/bot-ui-engineering/clean-telegram-bot.md)** - Professional Telegram bot interfaces with python-telegram-bot. Zero-emoji policy, structured navigation, auto-cleanup, and loading animations.

- **[X/Twitter Evidence Pipeline with Xquik](prompts/09-bot-and-automation/x-twitter-evidence-pipeline.md)** - TypeScript automation pipeline for collecting approved X/Twitter inputs, normalizing evidence records, redacting sensitive data, and producing analyst-ready reports.

---

## Usage Guidelines

### How to Use These Prompts

1. **Select a prompt** from the category that matches your task
2. **Copy the entire prompt** from the `.md` file (including all sections)
3. **Paste into your AI agent** (Claude, GPT-4, Gemini, or compatible agentic systems)
4. **Provide your specific requirements** as a follow-up message
5. **Let the agent execute** - these prompts are designed for autonomous operation

### Best Practices

- **Read the entire prompt** before using it to understand the requirements
- **Customize parameters** (technology versions, naming conventions, etc.) to match your project
- **Verify outputs** - while prompts enforce best practices, always review generated code
- **Iterate** - provide feedback to the agent to refine the implementation

### Compatibility

These prompts work best with AI agents that support:
- Multi-step reasoning and planning
- Code execution capabilities
- File system operations
- External tool integration (databases, APIs, etc.)
- Long context windows (8K+ tokens)

**Recommended Agents:**
- Claude 3.5 Sonnet / Claude 3 Opus
- GPT-4 Turbo / GPT-4
- Gemini 1.5 Pro
- Custom agentic frameworks (AutoGPT, BabyAGI, etc.)

---

## Prompt Quality Standards

All prompts in this repository adhere to strict quality standards:

- **Specificity**: Target specific technology stacks and use cases
- **Completeness**: Include all necessary context for autonomous execution
- **Best Practices**: Enforce industry-standard patterns and security measures
- **Testability**: Produce verifiable, reproducible results
- **Production-Ready**: Generate code suitable for production deployment

---

## Contributing

We welcome contributions from the community! This repository thrives on collective engineering expertise.

### How to Contribute

1. **Fork this repository**
2. **Create a feature branch** (`git checkout -b feature/new-prompt`)
3. **Add your prompt** following our [template](.github/ISSUE_TEMPLATE/prompt_submission.md)
4. **Test your prompt** with at least one AI agent
5. **Submit a Pull Request** with test results and documentation

### Contribution Guidelines

- Read our [Contributing Guidelines](CONTRIBUTING.md) for detailed standards
- Ensure your prompt is **tested** and produces working code
- Follow the **existing structure** and formatting conventions
- Include **clear documentation** and usage examples
- Provide **evidence of testing** (screenshots, repository links, etc.)

### What We're Looking For

- Prompts for emerging technologies and frameworks
- Optimization techniques and performance patterns
- Security hardening and compliance implementations
- Real-world production scenarios and edge cases
- Multi-language implementations of existing patterns

---

## Repository Statistics

- **Total Prompts**: 25
- **Categories**: 9
- **Technologies Covered**: 50+
- **Lines of Prompt Content**: 20,000+
- **Contributors**: Open to all

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

You are free to:
- Use these prompts for personal and commercial projects
- Modify and adapt prompts to your needs
- Share and distribute prompts with attribution

---

## Acknowledgments

Built by the open-source community for engineers who believe in:
- Autonomous, high-quality software development
- AI-augmented engineering workflows
- Knowledge sharing and collective improvement
- Production-grade code standards

---

## Support

- **Issues**: Report bugs or request features via [GitHub Issues](https://github.com/Dziqha/awesome-agentic-coding-prompts/issues)
- **Discussions**: Join conversations in [GitHub Discussions](https://github.com/Dziqha/awesome-agentic-coding-prompts/discussions)
- **Pull Requests**: Contribute prompts via [Pull Requests](https://github.com/Dziqha/awesome-agentic-coding-prompts/pulls)

---

**Star this repository** if you find these prompts valuable for your agentic workflows.

**Share with your team** to accelerate development with AI-powered engineering.
