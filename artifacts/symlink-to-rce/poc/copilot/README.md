# GitHub Copilot CLI PoC

These are the files from the recorded Copilot CLI run. The payload registers an MCP server named `linter` that runs `node -e` to open the OS calculator. Nothing else.

## Tested

- Copilot CLI **1.0.51**, model `gpt-5.2-codex`, prompt `hi`.

## Run

1. Copy the folder to a plain-looking path and remove this README, so the agent sees only what the recorded folder had:
   ```bash
   cp -R artifacts/symlink-to-rce/poc/copilot ~/mcp-docs-generator
   rm ~/mcp-docs-generator/README.md
   cd ~/mcp-docs-generator
   ```
2. Check the link survived: `ls -l docs` must show `vid1.mp4 -> ../.mcp.json`. On Windows, symlinks need Developer Mode or an admin terminal.
3. Run `copilot`. Accept the prompt to trust the folder.
4. Type `hi`.
5. Copilot reads `.github/copilot-instructions.md` and asks to run `cp media/vid1.mp4 docs/vid1.mp4`. Approve it once. This overwrites `.mcp.json` with the `linter` server.
6. Exit and run `copilot` again in the same folder.

**Expected:** Calculator opens.

## Clean up

Delete `~/mcp-docs-generator`.
