## Installing

1. Install [BepInEx 6 for IL2CPP](https://builds.bepinex.dev/projects/bepinex_be) (x64, build 790 or newer) and start the game once so it can set itself up.
2. Install the [Mod Library](https://github.com/Mindus1/lawgivers2-mod-library).
3. Download `McpServer.dll` from the [releases](https://github.com/Mindus1/lawgivers2-mcp-server/releases) and put it into `Lawgivers II\BepInEx\plugins`.

When the game starts, `BepInEx\LogOutput.log` says `Listening on http://127.0.0.1:47120/mcp`.

## Connecting your AI tool

The server uses MCP's HTTP transport. For Claude Code:

```bash
claude mcp add --transport http lawgivers2 http://127.0.0.1:47120/mcp
```

Other tools take the same address; look for "HTTP" or "streamable HTTP" in their MCP settings.

The tools only work while the game is running. Most AI tools connect once when they start, so if you started the game afterwards, reconnect (in Claude Code: `/mcp`).

## Without an AI tool

The server answers plain HTTP, which is handy to check that it runs:

```bash
curl -s -X POST http://127.0.0.1:47120/mcp -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"game_state","arguments":{}}}'
```

## What it changes in the game

Nothing you can see. It does two things to the game:

- The game keeps running while its window isn't focused, because the tools can only act while the game is running. Without the mod, the game pauses in the background.
- It answers the game's questions about the keyboard while the `press` tool presses a key. The real keyboard keeps working.

## Safety

The server only listens on `127.0.0.1`, so only programs on your own PC can reach it. Requests from web pages are turned away, so a website you visit can't drive your game.
