# The story.json File Format

The `story.json` file is the heart of every Kinexus project. It is a single JSON file that contains all the data for your story. Understanding its structure is essential for debugging, scripting, or contributing to the project.

### Root Object

The root of the file is a JSON object with two main keys: `meta` and `scenes`.

```json
{
  "meta": { ... },
  "scenes": { ... }
}
```

---

### The `meta` Object

The `meta` object contains global information and settings for the project.

```json
"meta": {
  "title": "My Kinexus Adventure",
  "startSceneId": "introduction",
  "creatorName": "An Author",
  "aboutText": "A short description of the story.",
  "variables": [
    "has_key",
    "is_friendly_with_guard"
  ],
  "styles": {
    "--bg-color": "#212529",
    "--font-family": "'Lato', sans-serif",
    "--music-path": "sounds/theme.mp3"
  },
  "layout": "layout-panel-bottom"
}
```

| Key | Type | Description |
|---|---|---|
| `title` | String | The title of the story. |
| `startSceneId`| String | The ID of the scene where the game begins. |
| `creatorName` | String | The author's name, displayed in the player's "About" menu. |
| `aboutText` | String | A description of the story, displayed in the player's "About" menu. |
| `variables` | Array of Strings | A list of all global boolean variables defined for the story. |
| `styles` | Object | An object containing key-value pairs of CSS variables for styling the game. |
| `layout` | String | The global layout setting (e.g., `layout-top-down`, `layout-panel-bottom`). |

---

### The `scenes` Object

The `scenes` object is a dictionary where each key is a `sceneId` (String) and each value is a Scene Object.

```json
"scenes": {
  "introduction": { ... Scene Object ... },
  "castle_gate": { ... Scene Object ... }
}
```

---

### The Scene Object

Each scene object represents a single node in the story.

```json
"castle_gate": {
  "id": "castle_gate",
  "text": "You stand before the imposing castle gate. A guard eyes you suspiciously.",
  "image": "images/gate.jpg",
  "imagePrompt": "A massive medieval castle gate, overcast day, digital painting",
  "videoLoop": true,
  "videoMuted": true,
  "ambienceSound": "sounds/wind.mp3",
  "ambienceLoop": true,
  "choices": [
    { ... Choice Object ... },
    { ... Choice Object ... }
  ],
  "visited": false,
  "lastModified": 1677611193000
}
```
| Key | Type | Description |
|---|---|---|
| `id` | String | The unique identifier for the scene. |
| `text` | String | The main story text for the scene, which supports Markdown. |
| `image`| String | The relative path to an image or video file. |
| `imagePrompt`| String | The prompt used to generate the AI image for this scene. |
| `videoLoop`| Boolean | If the media is a video, determines if it loops. |
| `videoMuted`| Boolean | If the media is a video, determines if it is muted by default. |
| `ambienceSound` | String | The relative path to a background audio file. |
| `ambienceLoop` | Boolean | Determines if the `ambienceSound` should loop. |
| `choices`| Array of Objects | An array of Choice Objects for this scene. |
| `visited`| Boolean | (Legacy) No longer actively used by the game engine. |
| `lastModified`| Number | A timestamp (milliseconds) of when the scene was last saved. |

---

### The Choice Object

Each choice object defines an interactive option and its optional condition.

```json
{
  "condition": {
    "variable": "var_is_friendly_with_guard",
    "value": true
  },
  "action": {
    "text": "Greet the guard warmly.",
    "target": "friendly_guard_dialogue",
    "set_variable": null,
    "set_value": false
  }
}
```

#### The `condition` Object
If this object is `null`, the choice is always available. Otherwise, it must be satisfied for the choice to be visible.

| Key | Type | Description |
|---|---|---|
| `variable` | String | The item to check. Uses a prefix: `var_` for a global variable (e.g., `var_has_key`), or `visited_scene_` to check if a scene has been visited (e.g., `visited_scene_throne_room`). |
| `value`| Boolean | The required state (`true` or `false`) for the condition to pass. |

#### The `action` Object
This object defines what happens when the choice is selected.

| Key | Type | Description |
|---|---|---|
| `text` | String | The text displayed on the choice button. If empty, it's a "silent action". |
| `target`| String / Null | The `sceneId` to navigate to. Is `null` if the action sets a variable. |
| `set_variable`| String / Null | The name of the variable to modify. Is `null` if the action is navigational. |
| `set_value`| Boolean | The value to assign to the `set_variable`. |