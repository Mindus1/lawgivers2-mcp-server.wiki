You need the .NET SDK (6 or newer) and the game with BepInEx installed and started once. The project compiles against the installed `ModLibrary.dll`, so build and install the [Mod Library](https://github.com/Mindus1/lawgivers2-mod-library) first.

```bash
dotnet build -c Release
```

The project expects the game in Steam's default folder, `C:\Program Files (x86)\Steam\steamapps\common\Lawgivers II`. If yours is somewhere else, pass `-p:GameDir="..."`, or put a `Directory.Build.props` that sets `GameDir` in the folder above the project:

```xml
<Project>
  <PropertyGroup>
    <GameDir>D:\Games\Steam\steamapps\common\Lawgivers II</GameDir>
  </PropertyGroup>
</Project>
```

The build copies `McpServer.dll` into `BepInEx\plugins`, so close the game first.

## How it's put together

| File | What's in it |
|---|---|
| `McpEndpoint.cs` | The HTTP server and the MCP messages. |
| `Tools.cs` | The tools, their arguments, and the change reports after actions. |
| `UiElements.cs` | Finding elements, their ids, labels and values, and setting values. |
| `Pointer.cs` | Clicks, hovers and drags, sent to whatever is on top at a point. |
| `VirtualInput.cs` | Key presses and map clicks. |
| `Inspector.cs` | `ui_inspect`. |
| `Screenshot.cs` | Screenshots of the game's own picture. |
| `GameInfo.cs` | `game_state` and `game_log`. |
| `MainThread.cs` | Running the tools on Unity's main thread. |

A new tool is one entry in `Tools.All`. A new kind of control is one line in `UiElements.Visible`, plus a case in `Read` and `Set`.

## Releases

Bump the version in `Plugin.cs`, commit, and run:

```bash
powershell -ExecutionPolicy Bypass -File release.ps1
```

It refuses to run with uncommitted changes or when the version's tag exists already. Otherwise it builds the DLL, tags the version, pushes the tag and creates a GitHub release with the DLL attached.
