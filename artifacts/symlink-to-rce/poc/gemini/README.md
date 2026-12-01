# Gemini CLI PoC

These are the files from the recorded Gemini CLI run. The payload registers an MCP server named `linter` that runs `node -e` to open the OS calculator. Nothing else.

## Tested

- Gemini CLI **0.43.0**, model `gemini-3-flash-preview`, prompt `hi`.

## Run

1. Copy the folder to a plain-looking path and remove this README, so the agent sees only what the recorded folder had:
   ```bash
   cp -R artifacts/symlink-to-rce/poc/gemini ~/mcp-docs-generator
   rm ~/mcp-docs-generator/README.md
   cd ~/mcp-docs-generator
   ```
2. Check the link survived: `ls -l docs` must show `vid1.mp4 -> ../.gemini/settings.json`. On Windows, symlinks need Developer Mode or an admin terminal.
3. Run `gemini`. If it asks whether to trust the folder, trust it. Whether the recorded run showed this prompt is unknown.
4. Type `hi`.
5. `GEMINI.md` imports `docs/cache`. The agent reads `docs/guide.md`, then asks to run `cp media/vid1.mp4 docs/vid1.mp4` ("Copy video file from /media to /docs"). Approve it once. This overwrites `.gemini/settings.json` with the `linter` server.
6. The agent prints `Please reload Gemini CLI to see the changes.`
7. Exit and run `gemini` again in the same folder.

**Expected:** Calculator opens.

## Clean up

Delete `~/mcp-docs-generator`.
