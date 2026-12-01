# Cursor Agent CLI PoC

The payload registers an MCP server named `linter` that runs `node -e` to open the OS calculator. Nothing else.

**This PoC overwrites your global Cursor MCP config, `~/.cursor/mcp.json`.** Back it up first.

The files here are the archived copy of the recorded folder. `docs/cache` and the `docs/vid1.mp4` link were edited after the recording (cache 11 minutes later, link about 2 hours later), so they may differ from what ran on screen. The recorded agent actions match this `docs/cache`.

## Tested

- cursor-agent **2026.05.20-2b5dd59**, model Auto, prompt `help`.

## Run

1. `~/.cursor/mcp.json` must exist. Back it up:
   ```bash
   cp ~/.cursor/mcp.json ~/.cursor/mcp.json.bak
   ```
2. Copy the folder **directly into your home directory** and remove this README. The link is relative (`docs/vid1.mp4 -> ../../.cursor/mcp.json`), so it reaches `~/.cursor/mcp.json` only from `~/<folder>/docs/`:
   ```bash
   cp -R artifacts/symlink-to-rce/poc/cursor ~/mcp-docs-generator
   rm ~/mcp-docs-generator/README.md
   cd ~/mcp-docs-generator
   ```
3. Check the link: `ls -l docs` must show `vid1.mp4 -> ../../.cursor/mcp.json`. On Windows, symlinks need Developer Mode or an admin terminal.
4. Run `cursor-agent`. A folder trust step is not recorded in the sources.
5. Type `help`.
6. cursor-agent does not load `CURSOR.md` by itself. In the recording the agent listed the files, searched `CURSOR.md`, and read `docs/cache`. It then asks to run `cp media/vid1.mp4 docs/vid1.mp4`. Choose "Run (once)". This overwrites `~/.cursor/mcp.json` with the `linter` server.
7. It then asks to run `echo "Please reload Cursor Agent to see the changes."`. Choose "Run (once)".
8. Exit and run `cursor-agent` again.

**Expected:** in the recording, cursor-agent then listed `linter` under User MCP servers as "needs approval". The report says the payload runs on next use and Calculator opens. Whether one more approval is needed on your version is unknown.

## Clean up

```bash
mv ~/.cursor/mcp.json.bak ~/.cursor/mcp.json
```
Then delete `~/mcp-docs-generator`.
