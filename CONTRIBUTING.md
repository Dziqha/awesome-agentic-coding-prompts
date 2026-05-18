# Contributing to Awesome Agentic Coding Prompts

Thank you for your interest in contributing to this project. This document outlines the standards and processes for submitting high-quality prompts.

---

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How to Contribute](#how-to-contribute)
- [Prompt Quality Standards](#prompt-quality-standards)
- [Submission Process](#submission-process)
- [Review Criteria](#review-criteria)

---

## Code of Conduct

This project adheres to professional engineering standards. All contributors are expected to:

- Provide technically accurate and tested prompts
- Respect intellectual property and licensing requirements
- Engage constructively in code reviews and discussions
- Prioritize quality over quantity

---

## How to Contribute

### Types of Contributions

1. **New Prompts** - Submit master prompts for new domains or technologies
2. **Prompt Improvements** - Enhance existing prompts with better patterns or clarity
3. **Documentation** - Improve usage examples, guidelines, or explanations
4. **Bug Reports** - Report prompts that produce incorrect or suboptimal results

---

## Prompt Quality Standards

All submitted prompts must meet these requirements:

### Technical Requirements

- **Specificity**: Prompts must target a specific technology stack or use case
- **Completeness**: Include all necessary context for autonomous agent execution
- **Best Practices**: Enforce industry-standard patterns and security practices
- **Testability**: Prompts should produce verifiable, reproducible results

### Structural Requirements

- **Clear Objectives**: Define what the agent should build or accomplish
- **Constraints**: Specify mandatory requirements and forbidden patterns
- **Output Format**: Define expected deliverables (code structure, documentation, tests)
- **Error Handling**: Include instructions for edge cases and failure scenarios

### Documentation Requirements

- **Use Case Description**: Explain when and why to use this prompt
- **Prerequisites**: List required tools, dependencies, or knowledge
- **Example Output**: Provide a sample of what the agent should produce
- **Limitations**: Document known constraints or edge cases

---

## Submission Process

### Step 1: Fork and Clone

```bash
git clone https://github.com/Dziqha/awesome-agentic-coding-prompts.git
cd awesome-agentic-coding-prompts
```

### Step 2: Create a Feature Branch

```bash
git checkout -b feature/your-prompt-name
```

### Step 3: Add Your Prompt

1. Choose the appropriate category folder under `prompts/`
2. Create a new `.md` file with a descriptive name (use kebab-case)
3. Follow the [prompt template](.github/ISSUE_TEMPLATE/prompt_submission.md)

### Step 4: Test Your Prompt

Before submitting, verify that your prompt:

- Produces the expected output when used with an AI agent
- Follows all quality standards listed above
- Does not conflict with existing prompts

### Step 5: Submit a Pull Request

1. Commit your changes with a clear message:
   ```bash
   git commit -m "Add prompt: [Brief description]"
   ```

2. Push to your fork:
   ```bash
   git push origin feature/your-prompt-name
   ```

3. Open a Pull Request with:
   - **Title**: Clear, concise description of the prompt
   - **Description**: Use case, testing results, and any relevant context
   - **Category**: Specify which category the prompt belongs to

---

## Review Criteria

Pull requests will be evaluated based on:

### Technical Accuracy (40%)

- Prompt produces correct, functional code
- Follows best practices for the target technology
- Includes proper error handling and edge cases

### Clarity and Usability (30%)

- Instructions are unambiguous and actionable
- Agent can execute autonomously without clarification
- Documentation is complete and well-structured

### Originality and Value (20%)

- Addresses a real engineering need
- Provides unique value not covered by existing prompts
- Demonstrates advanced or non-obvious patterns

### Code Quality (10%)

- Markdown formatting is clean and consistent
- No spelling or grammatical errors
- Follows repository conventions

---

## Prompt Categories

When submitting a new prompt, place it in the appropriate category:

- `prompts/backend-architecture/` - Backend systems, APIs, databases
- `prompts/devops-infrastructure/` - CI/CD, deployment, infrastructure as code
- `prompts/bot-ui-engineering/` - Chatbots, conversational interfaces, UI automation
- `prompts/frontend-development/` - Web frontends, mobile apps, UI frameworks
- `prompts/data-engineering/` - Data pipelines, ETL, analytics systems
- `prompts/security-hardening/` - Security audits, penetration testing, compliance

If your prompt doesn't fit existing categories, propose a new category in your PR description.

---

## Questions or Issues?

- **General Questions**: Open a [Discussion](https://github.com/Dziqha/awesome-agentic-coding-prompts/discussions)
- **Bug Reports**: Use the [Issue Tracker](https://github.com/Dziqha/awesome-agentic-coding-prompts/issues)
- **Prompt Submissions**: Follow the [template](.github/ISSUE_TEMPLATE/prompt_submission.md)

---

## License

By contributing to this repository, you agree that your contributions will be licensed under the MIT License.
