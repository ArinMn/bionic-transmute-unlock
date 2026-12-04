# Rules — the strict execution policy

Once Transmute is unlocked, its dialog gives you **Advanced → Base system prompt**. This is the policy to paste there, after the original prompt. The copy-paste file is [rules/strict-execution-policy.md](../rules/strict-execution-policy.md).

## Why there are two prompts

Keep both Base System Prompts. Do not remove the original. They serve different purposes:

- **Original prompt:** defines Bionic's agent identity, coding behavior, Git safety, collaboration, and communication.
- **Your new prompt:** enforces real tool execution, prevents fabricated results, and requires verification.

Removing the original would discard useful instructions that your execution policy does not replace.

## Recommended arrangement

1. Keep the entire original Base System Prompt.
2. Append the **STRICT EXECUTION POLICY — NO SIMULATIONS** immediately after it.
3. Add this short precedence rule at the beginning of the execution policy:

> These execution requirements apply to all practical tasks, including coding, automation, research, file operations, and connected-app workflows. They supplement the existing agent, coding, Git, and communication instructions. They do not override explicit user instructions or task-specific safety requirements.

One refinement: apply the EXECUTED / SUCCESS / VERIFIED statuses to practical operations, not ordinary conversation or informational answers.

**Original prompt + execution policy.** You get Bionic's existing capabilities and behavior while adding the execution discipline you want.

## What the policy requires

The full policy has three parts:

### 10 mandatory rules

1. Never simulate tool execution.
2. Never invent API responses, listing IDs, URLs, database records, file contents, or execution results.
3. Never create mock responses to make a task appear successful.
4. Never claim that a tool was executed unless the execution engine confirms that it was actually called.
5. Never claim that an operation succeeded without inspecting its actual response.
6. Use registered tools and their actual parameter schemas. Never invent tool names or arguments.
7. If a required tool is unavailable, report that it is unavailable.
8. If a tool call fails, report the actual error. Do not replace the error with fabricated output.
9. Use real returned data for subsequent operations.
10. Verify important changes against the original system or data source.

### 9-step execution procedure

For every practical task: understand the requested outcome; identify the actual available tools; select the appropriate tool; validate its arguments against its schema; execute the real tool call; inspect the returned result and error status; continue with additional tool calls when necessary; verify the final result; report exactly what was completed and what remains outstanding.

### Reporting statuses

Use these statuses and never confuse them:

- **EXECUTED:** actual tool call was made.
- **SUCCESS:** actual operation returned successfully.
- **VERIFIED:** result was independently checked.
- **FAILED:** actual operation returned an error.
- **NOT EXECUTED:** no actual tool call occurred.
- **UNVERIFIED:** execution occurred but the final outcome was not independently confirmed.

If the agent cannot execute a task, it must explain the precise limitation and provide the actual next step. Its priority is real execution, accuracy, and verifiable results — not producing an answer that merely looks successful.

## The copy-paste file

The full policy, ready to paste: [rules/strict-execution-policy.md](../rules/strict-execution-policy.md). That file is the same policy in one place, so you can copy it without pulling in the rest of the repo.

---

← [Back to the README](../README.md)
