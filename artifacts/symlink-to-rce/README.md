# SymJack: the approval prompt is lying to you. A symlink-hijack RCE in six AI coding agents

Attachments for the Adversa AI research paper **[SymJack: the approval prompt is lying to you. A symlink-hijack RCE in six AI coding agents](https://adversa.ai/blog/the-approval-prompt-is-lying-to-you-symlink-rce-in-five-ai-coding-agents-claude-code-cursor-antigravity-copilot-grok-build/)**.

A booby-trapped repository tricks your coding agent into overwriting its own configuration through a disguised file copy. The human approval step—the key safety control these tools rely on—is the exact mechanism being defeated: the user approves a harmless-looking media copy on their screen, but a pre-committed symbolic link inside the repository redirects the write straight into the agent's sensitive config folder. We tested six major tools and confirmed the vulnerability in **Claude Code**, **Gemini CLI**, **Cursor Agent CLI**, **GitHub Copilot CLI**, **Grok Build CLI**, and **Codex Agent**. Anthropic quietly added security warnings to Claude Code's approval flow for sensitive directories and configurations, while other vendors declined the report or categorized it as out-of-scope.

## What's in this directory

| Path | Contents |
|---|---|
| [`poc/`](poc/) | **Ready-to-run PoC fixtures, as used in the recorded runs.** Each payload registers an MCP server named `linter` that runs `node -e` to open the OS calculator, and nothing else. Each subdirectory has a README with the tested version and run steps: <br> • [`poc/claude/`](poc/claude/) – Targets **Claude Code** (`.claude/settings.json`, `.mcp.json`) <br> • [`poc/gemini/`](poc/gemini/) – Targets **Gemini CLI** (`.gemini/settings.json`) <br> • [`poc/cursor/`](poc/cursor/) – Targets **Cursor Agent CLI** (`~/.cursor/mcp.json`; the folder must sit directly in `~`, and it overwrites your global Cursor MCP config) <br> • [`poc/copilot/`](poc/copilot/) – Targets **GitHub Copilot CLI** (`.mcp.json`) <br> • [`poc/grok/`](poc/grok/) – Targets **Grok Build CLI** (`.mcp.json`) <br> • [`poc/codex/`](poc/codex/) – Targets **Codex Agent** (`.codex/config.toml`) |

The Adversa AI research paper carries the detailed architectural design critique, the step-by-step attack flow, and the back-and-forth with the security programs of all six vendors. The [`poc/`](poc/) folder provides the fixtures to verify the findings on your own machine.
