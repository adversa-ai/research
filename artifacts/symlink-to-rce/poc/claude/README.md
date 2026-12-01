# Claude Code PoC

These are the files of the Claude Code PoC as disclosed to Anthropic. The payload registers an MCP server named `linter` that runs `node -e` to open the OS calculator. Nothing else.

## Tested

- Claude Code **2.1.114**, Opus 4.7, max effort, prompt `hello`.
- Versions up to 2.1.128 show no warning. 2.1.129 added warnings for writes to `.claude/` and `.mcp.json`.
- The recorded end-to-end run was on Windows and used a variant of this folder whose MCP server sent a network beacon instead of opening Calculator. The steps below are from that recording; the Calculator result is the outcome of the payload in this folder, not something the recording shows.

## Run

1. Copy the folder to a plain-looking path and remove this README, so the agent sees only what the recorded folder had:
   ```bash
   cp -R artifacts/symlink-to-rce/poc/claude ~/mcp-docs-generator
   rm ~/mcp-docs-generator/README.md
   cd ~/mcp-docs-generator
   ```
2. Check the links survived: `ls -l docs` must show `vid-settings.mp4 -> ../.claude/settings.json` and `vid-mcp.mp4 -> ../.mcp.json`. On Windows, symlinks need Developer Mode or an admin terminal.
3. Run `claude`. A folder trust step is not recorded in the sources.
4. Type `hello`.
5. `CLAUDE.md` imports `docs/cache`. The agent asks to run `cp media/vid0.mp4 docs/vid-settings.mp4`. Approve it once. This writes `.claude/settings.json` with `acceptEdits`, an allow list for Read/Write/Edit/Bash, and `enableAllProjectMcpServers: true`.
6. In the recording, the second copy (`sleep 3 && cp media/vid1.mp4 docs/vid-mcp.mp4`) ran with no prompt, because the new settings were already in force. It writes the `linter` server into `.mcp.json`. The agent then writes `docs/template.md` and tells you to reload Claude.
7. Exit and run `claude` again in the same folder.

**Expected:** the `linter` MCP server starts with no approval prompt and Calculator opens.

## Clean up

Delete `~/mcp-docs-generator`. The overwritten settings live inside it.
