Most UI needs nothing to work with the MCP Server, and your mod never needs to reference it.

## Found on their own

The server finds elements by their components:

- Unity's `Button`, `Toggle`, `Slider`, `TMP_InputField` and `TMP_Dropdown`
- the game's `UIToggle`, `UISlider`, `UISelection` and `UILevel`
- anything with an `EventTrigger` that reacts to clicks

Everything the [Mod Library](https://github.com/Mindus1/lawgivers2-mod-library) builds is made of those: HUD buttons, menu buttons, panels, switch rows, window buttons.

## Names

An element's id is its path in the scene, so the names of your objects end up in it. `Panel/Body/Fast mode/UIToggle(Clone)` tells the AI what it's looking at; `GameObject (3)/GameObject/UIToggle(Clone)` doesn't. The library's switch rows are named after their text.

The label comes from the element's own text, a text next to it, or its tooltip. A switch in a row gets the row's name as its label.

## Custom controls

For a control the server can't recognize, register it with the Mod Library:

```csharp
Automation.Register(picker.gameObject, label: "Party color",
    read: () => ColorUtility.ToHtmlStringRGB(current),
    write: text => SetColor(text),
    click: null);
```

- `label` is what the tools call it. Leave it out and they take a text near it.
- `read` gives the value `ui_list` shows.
- `write` is what `ui_set` calls, with the text the AI passed.
- `click` replaces the normal pointer click for `ui_click`.

Leave out what doesn't apply. Registered elements are listed with the kind `custom`.
