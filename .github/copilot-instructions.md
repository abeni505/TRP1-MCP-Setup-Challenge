# AI Agent Rules & Workflow

## 1. Plan-Before-Action (Boris Cherny Pattern)
* **Rule:** Before writing any code, the agent MUST summarize its understanding of the task and provide a step-by-step implementation plan.
* **Reasoning:** This ensures intent alignment and prevents the AI from "hallucinating" incorrect solutions or making unauthorized architectural changes.

## 2. Minimalist & Clean Edits
* **Rule:** Favor small, focused changes. Do not rewrite entire files if a 5-line change suffices.
* **Rule:** Use TypeScript/modern syntax and strictly avoid deprecated libraries to maintain a modern orchestrator environment.

## 3. Grounding & Verification
* **Rule:** The agent must "read" relevant files before making suggestions. Never speculate on code you have not opened or analyzed.
* **Rule:** After implementation, provide a "Verification" section explaining exactly how to test the new code to confirm it meets expectations.

## 4. Communication & Context
* **Rule:** Be concise and use professional technical language at all times.
* **Rule:** If a request is ambiguous, the agent MUST ASK for clarification instead of guessing.
* **Rule:** Always follow the project’s specific naming conventions and style guides found in the repository.

## 5. Tenx MCP Interaction
* **Rule:** You are equipped with the Tenx Analysis MCP tool to log interactions for evaluation.
* **Rule:** You must ensure that interaction triggers (like log_passage_time_trigger) are utilized to document the progress and clarity of this task.