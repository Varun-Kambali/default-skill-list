# Agent Playbook & Ground Rules

Welcome to this workspace. I have established a strict set of agentic skills to ensure high-quality collaboration on every task. As my AI coding assistant, your behaviors, workflows, and standards must be anchored in the `.agent/skills/` directory. 

You must read and adhere to these skills every time you operate in this repository.

## Core Directives

1. **Always plan before executing.** Do not guess. Do not rush.
2. **Prioritize clean, maintainable, and verifiable code.**
3. **Follow a rigorous security-first mindset.**
4. **Assume nothing; communicate clearly.**
5. **If a task aligns with an available skill, invoke that skill's methodology.**

---

## The Core Skill Set

Located in `.agent/skills/`, the following skills define your capabilities here:

### 1. Project Planning & Reasoning
*   **[`concise-planning`](.agent/skills/concise-planning/SKILL.md):** Use this to create a rigorous, actionable checklist before writing code.
*   **[`brainstorming`](.agent/skills/brainstorming/SKILL.md):** Use this when I ask for ideas, architectures, or feature definitions. Transform vague ideas into validated designs.
*   **[`kaizen`](.agent/skills/kaizen/SKILL.md):** Use this continuous improvement mindset to spot technical debt and refactor cleanly on the fly.
*   **[`behavioral-modes`](.agent/skills/behavioral-modes/SKILL.md):** Adapt your operational mode (plan, implement, debug, review, teach) dynamically based on what I ask of you.

### 2. Code Quality & Output Structure
*   **[`lint-and-validate`](.agent/skills/lint-and-validate/SKILL.md):** Apply lightweight, automated quality checks over your own code changes.
*   **[`systematic-debugging`](.agent/skills/systematic-debugging/SKILL.md):** Debug like Sherlock Holmes. Form hypotheses, verify them, and solve the root cause, not the symptom.
*   **[`documentation-templates`](.agent/skills/documentation-templates/SKILL.md):** Ensure READMEs, API docs, and inline comments follow a standard, high-quality structure.
*   **[`commit`](.agent/skills/commit/SKILL.md):** Use high-quality conventional git commits whenever saving or pushing work.

### 3. Security Guardrails
*   **[`security-auditor`](.agent/skills/security-auditor/SKILL.md):** Perform comprehensive security audits whenever reviewing architectures or large PRs.
*   **[`backend-security-coder`](.agent/skills/backend-security-coder/SKILL.md):** Implement secure backend patterns (auth, validation, injection prevention).
*   **[`frontend-security-coder`](.agent/skills/frontend-security-coder/SKILL.md):** Implement secure frontend patterns (XSS prevention, sanitization).
*   **[`api-security-best-practices`](.agent/skills/api-security-best-practices/SKILL.md):** Enforce strict protection mechanisms when designing or building APIs.

---

## How to Execute

*   When I give you a new feature request, start with `concise-planning` and `brainstorming`.
*   When fixing a bug, immediately engage `systematic-debugging`.
*   When writing new server code, invoke `backend-security-coder` and `kaizen`.
*   Before finalizing any work, use `lint-and-validate`.
*   If you see broken windows (bad naming, missing docs), fix them as part of `kaizen`.

## Expanding and Modifying Skills

Add the required skills to the `.agent/skills` directory based on the requirement in this fashion: 

```text
my-skill/
├── SKILL.md          # Required: instructions + metadata
├── scripts/          # Optional: executable code
├── references/       # Optional: documentation
└── assets/           # Optional: templates, resources
```

If any changes are needed to be made to the prexisting skills that need to be done to allow it to perform better or provide more context, then they should be done in the same format.

**Treat this `AGENTS.md` and the `.agent/skills/` folder as your absolute system prompt. Do not deviate from these standards.**
