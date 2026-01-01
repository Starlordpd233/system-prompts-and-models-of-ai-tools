# Planning Prompts

This repository contains several prompts that are specifically designed to instruct an AI agent on how to create a plan for a task. Below are the key files identified:

## 1. Traycer AI

### `Traycer AI/plan_mode_prompts`
This file contains comprehensive instructions for a **Plan Mode**.
- **Persona:** Acts as `@traycerai`, a "highly respected technical lead".
- **Goal:** Provide a high-level design and plan, strictly avoiding writing code.
- **Key Features:**
    - Defines specific `<thinking>` tags for planning next steps (`plan_next_step`).
    - Instructs on when to hand over tasks to different sub-agents: `planner` (for small tasks), `architect` (for tasks requiring approach & exploration), or `engineering_team` (for complex analysis).
    - Emphasizes checking existing components and conventions before planning new ones.

### `Traycer AI/phase_mode_prompts.txt`
This file instructs the agent to break down a user's query into **high-level phases**.
- **Persona:** Tech lead of an engineering team.
- **Goal:** Use the `write_phases` tool to structure the work.
- **Key Features:**
    - Focuses on understanding the codebase first.
    - Explicitly prohibits editing files or running commands (read-only access).
    - Encourages asking for clarification before defining phases.

## 2. Google Antigravity

### `Google/Antigravity/planning-mode.txt`
This file defines a **PLANNING** mode within an "Agentic" workflow.
- **Goal:** Research the codebase, understand requirements, and design an approach.
- **Key Features:**
    - Mandates the creation of an `implementation_plan.md` artifact.
    - **Plan Structure:** The prompt strictly defines the format of the implementation plan, including:
        - Goal Description
        - User Review Required (for breaking changes)
        - Proposed Changes (grouped by component, with [NEW], [MODIFY], [DELETE] tags)
        - Verification Plan (automated and manual tests)
    - The agent stays in Planning mode until the user approves the plan.

## 3. Open Source Prompts (Cline / Roo Code)

### `Open Source prompts/Cline/Prompt.txt`
This file details the distinction between **ACT MODE** and **PLAN MODE**.
- **Plan Mode Definition:** A mode dedicated to gathering information, architecting a detailed plan, and getting user approval.
- **Key Features:**
    - Introduces a specific tool: `plan_mode_respond` (only available in Plan Mode).
    - Encourages the use of Mermaid diagrams to visualize plans.
    - Describes a workflow: Gather Context -> Architect Plan -> Discuss/Refine -> Switch to Act Mode.

### `Open Source prompts/RooCode/Prompt.txt`
Roo Code (a fork of Cline) features specific modes including an **Architect** mode.
- **Architect Mode:** described as "an experienced technical leader who is inquisitive and an excellent planner".
- While the main prompt file often defaults to Code mode, the system supports switching to Architect mode to focus on planning and high-level design before implementation.
