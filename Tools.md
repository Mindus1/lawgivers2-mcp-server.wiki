## Elements and targets

The server sees the game's UI as elements: everything a player can click, switch, drag or type into. Each one has a kind, a label, often a value, and an id, which is its path in the scene:

```
UI/Game/Windows/Party/Scroll/Relations/Edit relations/Switch/UIToggle(Clone) [switch] "Edit relations" = off
```

| Kind | What it is | Values for `ui_set` |
|---|---|---|
| `button` | Unity buttons and anything that reacts to clicks | |
| `switch` | The game's on/off switches | `on`, `off` |
| `toggle` | Unity's checkboxes | `on`, `off` |
| `slider` | Sliders and bars | a number |
| `input` | Text fields | any text |
| `dropdown` | Dropdowns | an option's text, or its number counting from 0 |
| `choice` | The game's choices with arrows on both sides | an option's text, or its number counting from 0 |
| `level` | The game's rows of five dots | 1 to 5 |
| `custom` | Anything a mod registered, see [[Making your mod testable]] | whatever that mod accepts |
| `text` | Plain text, only with `include_text` | |

Switches, toggles, sliders, dropdowns, choices and levels also take `random`, which is handy for filling in a new world's settings.

Tools that act on one element take a `target`: the full id, the end of it (`Relations/Edit relations`), or the label (`Edit relations`). If several elements match, the tool says which ones, so the AI can pick. They also take `wait_seconds`: while a window slides in or a list fills, the tool keeps trying for that long instead of failing.

An element can be marked as:

- `(disabled)`: the game won't let you use it right now. Its tooltip often says why, like "Cooldown: 24".
- `(covered)`: something lies on top of it, so a click wouldn't reach it.
- `(scrolled out)`: it's in a scrolling list but out of view. Acting on it scrolls it into view first.

## What comes back

Actions answer with what they did and what changed on screen: elements that appeared or show something else now, and how many went away. That usually saves the AI another look at the screen. Before answering, they wait until nothing moves anymore, at most two seconds, since clicks during a window's slide-in get lost.

## The tools

### `ui_list`

Lists the visible elements, window by window. Long rows of look-alikes, like the calendar's weeks, take one line.

- `filter`: only elements whose id or label contains this.
- `under`: only elements whose id starts with this, for example one window.
- `include_text`: also list plain texts, to read what the screen says.

### `ui_click`, `ui_hover`

Click an element at its center, or move the pointer onto it, the way the player would. A click fails if something covers the element. Both also take `x` and `y` instead of a target, in screen pixels from the top left as in a full-size screenshot. Where there's no UI at that point, `ui_click` clicks the map.

The game's tooltips follow the real mouse, so `ui_hover` doesn't show them. Labels and `tooltip:` hints in `ui_list` come from the tooltips directly.

### `ui_drag`

Presses on an element (or at `x` and `y`), moves to `to_x` and `to_y` in small steps and lets go. For sliders, scrolling lists and anything else that takes drags. Unlike `ui_set`, it goes through the same pointer events as a real drag, so it also finds out whether the player can actually grab the thing.

### `ui_set`

Sets an element's value, see the table above.

### `ui_inspect`

Shows how a window or element is built, hidden parts included: each object's size and position, layout groups with their padding, spacing and what they size, images with their sprites and colors, texts with font, size and color, and the game's own components. For fitting new UI into the game's windows:

```
UI/Game/Windows/Person/Scroll/Main/Notes
Notes | 470x60 at 480,-754 | horizontal layout padding 10,10,5,5 spacing 0 MiddleLeft, sizes children: width yes height yes, stretches children: width yes height no | image ActionBox Sliced #FFFFFF50 | layout element min -1x60 preferred -1x60 flexible -1x-1
  Name | 218.74x27.44 at 10,-30 | text "Notes" font Normal 24 #FFFFFFFF Left
  Value | 231.27x32 at 228.74,-30 | horizontal layout padding 0,0,0,0 spacing 5 MiddleRight, sizes children: width yes height yes, stretches children: width no height no | Button | image Alpha Simple #FFFFFFFF catches pointer
    (1 children)
```

- `target`: an element's target, or the full path of any object, like `UI/Game/Windows/Party`. Hidden objects only by full path.
- `depth`: how many levels down, 2 by default.

### `press`

Presses one of the game's actions by name or a key. `Turn` ends the turn, `Close` closes the top window, `Party`, `Person` and `Nation` open those windows, `ZoomIn` zooms. Keys use the names of Unity's input system: `Escape`, `Space`, `A`, `Digit1`, `F5`. The real keyboard isn't touched, and the game sees the press as real.

### `ui_do`

Runs several actions in a row and stops at the first one that fails. Between steps it waits until the screen has settled.

```json
[
  {"do": "click", "target": "TopRight/Pause"},
  {"do": "click", "target": "Mods", "wait_seconds": 3},
  {"do": "set", "target": "Rows/Cheat Menu/UIToggle(Clone)", "value": "off"},
  {"do": "press", "key": "Close"},
  {"do": "wait", "seconds": 1}
]
```

Steps are `click`, `hover`, `set`, `drag`, `press` and `wait`, with the same arguments as their tools.

### `load_save`

Gets from the title screen or the main menu into a saved world and waits until the game is ready, including the camera's flight to your country. `name` is part of the save's name as the list shows it. Without it, the first save loads.

### `screenshot`

Takes a picture of the game itself, not of the desktop, so other windows in front of the game don't matter. The full-size picture is saved to `BepInEx\screenshots`, and a smaller copy goes back to the AI.

- `width`: how wide the copy is, 1280 by default.
- `target`: only this part of the screen, an element or a window's full path.

### `game_state`

Where the game is (title screen, main menu, loading, in game), the open windows, the turn, action points, money, the screen size and the loaded plugins with their versions.

### `game_log`

The end of `BepInEx\LogOutput.log`, where mods write their errors.

- `lines`: how many entries, 50 by default.
- `errors_only`: only errors and warnings.
