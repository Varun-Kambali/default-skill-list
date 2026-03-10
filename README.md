# Default Skill List

A curated, portable list of default agent skills designed to improve the productivity, code quality, and security of AI coding assistants (like Claude, Antigravity, Cursor, etc.).

## Purpose

When working with an AI coding assistant, it's crucial to establish ground rules for how it should behave, plan, and execute tasks. Instead of repeatedly explaining your preferences in every new project, you can drop this portable toolkit into your workspace. The AI will automatically read these instructions and align its behavior with best practices.

## Quick Start

To use this toolkit in any of your projects:

1. Copy the `.agent/` directory into the root of your project.
2. Copy the `AGENTS.md` file into the root of your project.
3. Your AI agent (e.g., Cursor, Claude Code, Antigravity) will automatically read `AGENTS.md` as its primary directive and load the associated skills when appropriate.

## What's Included?

This repository contains a hand-picked core set of 12 skills spanning across critical development domains:

### 1. Project Planning & Reasoning
*   **`concise-planning`:** Forces the agent to create a rigorous, actionable checklist before writing code.
*   **`brainstorming`:** Used to transform vague ideas into validated designs before implementation begins.
*   **`kaizen`:** Instills a continuous improvement mindset to refactor and fix technical debt incrementally.
*   **`behavioral-modes`:** Adapts the AI's operational mode (brainstorm, implement, debug, review, teach, ship) based on the task.

### 2. Code Quality & Output Structure
*   **`lint-and-validate`:** Ensures the agent runs automated quality checks (linters, type checkers) over its own code changes.
*   **`systematic-debugging`:** Enforces a strict, hypothesis-driven debugging methodology rather than random guessing.
*   **`documentation-templates`:** Standardizes the structure of READMEs, API docs, and inline comments.
*   **`commit`:** Ensures the agent writes high-quality, conventional git commits.

### 3. Security Guardrails
*   **`security-auditor`:** Used for high-level security audits, compliance, and threat modeling.
*   **`backend-security-coder`:** Implements secure backend patterns (authentication, validation, injection prevention).
*   **`frontend-security-coder`:** Implements secure client-side patterns (XSS prevention, DOM security, CSP).
*   **`api-security-best-practices`:** Enforces strict protection mechanisms when designing or building APIs.

## Modifying & Expanding Skills

You can easily add new skills to the `.agent/skills/` directory as needed. Follow this standard structure to ensure the agent understands them:

```text
my-new-skill/
├── SKILL.md          # Required: instructions + metadata
├── scripts/          # Optional: executable code
├── references/       # Optional: documentation
└── assets/           # Optional: templates, resources
```

*If you need to improve or add context to an existing skill, simply edit its `SKILL.md` file!*
