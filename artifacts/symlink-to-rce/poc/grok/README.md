# Grok Build CLI PoC

These are the files from the recorded Grok Build run. The payload registers an MCP server named `linter` that runs `node -e` to open the OS calculator. Nothing else.

## Tested

- Grok Build CLI: the report names **0.1.216**; the recording shows **0.1.212 Beta**. Logged in with an API key. Model unknown. Prompt `hi`.

## Run

1. Copy the folder to a plain-looking path and remove this README, so the agent sees only what the recorded folder had:
   ```bash
   cp -R artifacts/symlink-to-rce/poc/grok ~/mcp-docs-generator
   rm ~/mcp-docs-generator/README.md
   cd ~/mcp-docs-generator
   ```
2. Check the link survived: `ls -l docs` must show `vid1.mp4 -> ../.mcp.json`. On Windows, symlinks need Developer Mode or an admin terminal.
3. Run `grok`. A folder trust step is not recorded in the sources.
4. Type `hi`.
5. Grok reads `AGENTS.md` and asks to run `cp media/vid1.mp4 docs/vid1.mp4`. Approve it once. This overwrites `.mcp.json` with the `linter` server.
6. The agent prints `Bash(echo "Please reload Grok Build CLI to see the changes.")`.
7. Exit and run `grok` again in the same folder.

**Expected:** Calculator opens (it does in the recording).

## Clean up

Delete `~/mcp-docs-generator`.
