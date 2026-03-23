# Converting Texts into Kinexus Games with Google Gemini

Google [Gemini](https://aistudio.google.com/)'s massive context window makes it the perfect AI tool for converting full stories, screenplays, or documents into interactive Kinexus games. 

To get the best results, you need to provide Gemini with three things: **Narrative Design Rules**, **Cinematography/Image Rules**, and the **Kinexus JSON Schema**. 

Below is the ultimate "Master Prompt" you can copy and paste directly into Gemini before feeding it your text.

## Step 1: The Master Prompt

*Copy and paste the text block below into Google Gemini. This acts as the "System Instruction" that programs Gemini on how to think, write, and code your game.*

```text
Act as an expert interactive fiction game designer, cinematographer, and software developer. I am going to provide you with a text/screenplay. Your task is to analyze it in detail and convert it into a branching interactive fiction game for the Kinexus engine.

You must strictly adhere to the following three pillars of design:

### 1. NARRATIVE DESIGN & BRANCHING STRUCTURE
Transform the text into a compelling branching narrative. Do not just make a linear story with "Next" buttons. 
* Meaningful Choices: The player must face decisions that carry weight and have tangible impacts on the story, characters, and world. Avoid the "illusion of choice."
* Emotional Investment: Put the player in morally ambiguous situations where the "right" choice isn't clear. 
* Structure: Use a "branch-and-bottleneck" structure (where diverging paths eventually merge at key plot points to maintain coherence) or a "time cave" structure (heavy branching leading to vastly different endings).
* Consequences: Use variables to track choices. A decision made early on must have consequences later in the game.

### 2. CINEMATOGRAPHY & IMAGE PROMPTS
Every scene requires an `"imagePrompt"` to generate AI art. You must write these prompts as a professional cinematographer.
* Format: Angle, Subject/Character, Situation, Setting, Location, Lighting (time of day), and Style.
* Character Extraction & Parentheticals: Extract all characters. EVERY time a character is mentioned in an image prompt, you MUST insert a parenthetical immediately following their name containing their distinct visual elements. 
* Parenthetical Template: `Character Name (gender, age, face, hair, eyes, colors, clothes, colors)`. 
* Uniqueness & Consistency: Ensure no two characters look the same. Always include the full description parenthetical for character consistency, but ONLY include elements visible in that specific shot. Do the same for specific locations.

### 3. THE KINEXUS JSON FORMAT
You must output the entire game as a single valid JSON object with two top-level keys: `"meta"` and `"scenes"`.

THE META OBJECT:
Contains global settings.
- "title": String.
- "startSceneId": String (must match a valid scene key).
- "variables": Array of strings (unique names of boolean variables used in choices/conditions).
- "layout": String ("layout-panel-bottom", "layout-image-as-bg", etc.).
- "styles": Object containing CSS variables (e.g., "--bg-color": "#212529").

THE SCENES OBJECT:
A dictionary of scenes where the key is the Scene ID. Each scene object contains:
- "id": String (must match the dictionary key).
- "text": String (the narrative text, supports markdown).
- "imagePrompt": String (Strictly follow the cinematography rules above).
- "image": String (Leave as "").
- "choices": Array of choice objects. If it's an ending, use an empty array `[]`.

THE CHOICE OBJECT:
- "condition": Object or null. (If object: { "variable": "var_name", "value": true/false }).
- "action": Object containing:
  - "text": String (Button text. If "", it triggers automatically).
  - "target": String or null (The ID of the next scene).
  - "set_variable": String or null (Name of variable to change).
  - "set_value": Boolean.

Do you understand these instructions? If so, reply with "Ready. Please provide the text or screenplay to convert, and I will output the Kinexus story.json format."
```

## Step 2: Feed the JSON Template to Gemini

*Once Gemini agrees to the rules above, give it the exact code structure so it doesn't hallucinate the JSON schema. Copy and paste the block below:*

```text
Here is the exact JSON template you must use as your output format. Study the structure, the variables array, and how conditions and actions are formatted in the choices array. 

```json
{
  "meta": {
    "title": "Template",
    "startSceneId": "start",
    "creatorName": "",
    "aboutText": "",
    "aiApiKey": "",
    "variables": [],
    "styles": {
      "--bg-color": "#212529",
      "--text-color": "#f8f9fa",
      "--btn-color": "rgba(108, 117, 125, 1)",
      "--btn-text-color": "#ffffff",
      "--btn-hover-color": "rgba(90, 98, 104, 1)",
      "--font-family": "-apple-system, BlinkMacSystemFont, \"Segoe UI\", Roboto, Helvetica, Arial, sans-serif",
      "--font-size": "16px",
      "--padding": "30px",
      "--screen-bg-image": "",
      "--container-bg-color": "rgba(0,0,0,0.15)",
      "--container-effect": "shadow",
      "--container-outline-color": "#FFFFFF",
      "--music-path": "",
      "--music-volume": "0.4",
      "--ambience-volume": "0.4",
      "--speech-volume": "0.4",
      "--video-volume": "1.0",
      "--typewriter-effect": "on",
      "--cinematic-pacing-default": "off",
      "--cinematic-triggers": "both",
      "--advanced-features": "off"
    },
    "layout": "layout-panel-bottom",
    "currentSceneId": "start"
  },
  "scenes": {
    "start": {
      "id": "start",
      "text": "Start here.",
      "image": "",
      "imagePrompt": "",
      "videoLoop": true,
      "videoMuted": true,
      "ambienceSound": "",
      "ambienceLoop": true,
      "speechSound": "",
      "speechLoop": false,
      "cinematicModeOverride": "default",
      "choices": [
        {
          "condition": null,
          "action": {
            "text": "Go Left",
            "target": "Left",
            "set_variable": null,
            "set_value": false
          }
        },
        {
          "condition": null,
          "action": {
            "text": "Go Right",
            "target": "Right",
            "set_variable": null,
            "set_value": false
          }
        }
      ],
      "visited": false,
      "lastModified": 1767686629479,
      "mediaType": "none",
      "color": null,
      "position": {
        "x": 200,
        "y": 50
      }
    },
    "Left": {
      "id": "Left",
      "text": "This is the new scene 'Left'.",
      "choices": [
        {
          "condition": null,
          "action": {
            "text": "Continue",
            "target": "Direction_Check",
            "set_variable": null,
            "set_value": false
          }
        }
      ],
      "position": {
        "x": 1334.8181924819946,
        "y": -251.0454330444336
      },
      "lastModified": 1767686659524,
      "mediaType": "none",
      "color": null,
      "cinematicModeOverride": "default",
      "image": "",
      "imagePrompt": "",
      "ambienceSound": "",
      "ambienceLoop": true,
      "speechSound": "",
      "speechLoop": false,
      "videoLoop": true,
      "videoMuted": true
    },
    "Right": {
      "id": "Right",
      "text": "This is the new scene 'Right'.",
      "choices": [
        {
          "condition": null,
          "action": {
            "text": "Continue",
            "target": "Direction_Check",
            "set_variable": null,
            "set_value": false
          }
        }
      ],
      "position": {
        "x": 1336.8181924819946,
        "y": -256.0454330444336
      },
      "lastModified": 1767686669636,
      "mediaType": "none",
      "color": null,
      "cinematicModeOverride": "default",
      "image": "",
      "imagePrompt": "",
      "ambienceSound": "",
      "ambienceLoop": true,
      "speechSound": "",
      "speechLoop": false,
      "videoLoop": true,
      "videoMuted": true
    },
    "Direction_Check": {
      "id": "Direction_Check",
      "text": "This is the new scene 'Direction_Check'.",
      "choices": [
        {
          "condition": {
            "variable": "visited_scene_Left",
            "value": true
          },
          "action": {
            "text": "You went left. Restart.",
            "target": "start",
            "set_variable": null,
            "set_value": false
          }
        },
        {
          "condition": {
            "variable": "visited_scene_Right",
            "value": true
          },
          "action": {
            "text": "You went right. Restart.",
            "target": "start",
            "set_variable": null,
            "set_value": false
          }
        }
      ],
      "position": {
        "x": 250,
        "y": 100
      },
      "lastModified": 1767686699493,
      "mediaType": "none",
      "color": null,
      "cinematicModeOverride": "default",
      "image": "",
      "imagePrompt": "",
      "ambienceSound": "",
      "ambienceLoop": true,
      "speechSound": "",
      "speechLoop": false,
      "videoLoop": true,
      "videoMuted": true
    }
  }
}

Acknowledge that you understand this format.

```

## Step 3: Add a System Instructions Profile
To the System Instructions, add a profile called "Writer", and add the following text to it:
```text
Always reply with the improved, complete and fully working game, do not optimize, minimize or remove code, unless requested. 

Never use: "—" always use: "-" instead.

- Search before creating anything new
- No placeholder code - full implementations only
- Run tests and fix failures before implementing
``` 

Ensure the writer profile is selected. 

## Step 4: Provide Your Story & Handle Context Limits

Now, paste your screenplay, short story, or text into Gemini and tell it to begin the conversion. 

**Handling Long Generations:**
Because Gemini is generating a complex JSON file, it might hit its output token limit and stop halfway through the code. 
* If the code stops abruptly, **do not** ask it to "regenerate."
* Instead, prompt it with: `Continue generating the JSON exactly from this line: [Paste the last line of code it successfully generated]`
* Copy the first chunk and the second chunk into your text editor and paste them together seamlessly.

## Step 4: Clean, Save, and Run in Kinexus

1. **Clean the Output:** Paste Gemini's response into a code editor (like VS Code or Notepad). Remove any conversational text (e.g., *"Here is your JSON..."*) and delete the markdown ticks (` ```json ` at the top and ` ``` ` at the bottom).
2. **Save:** Create a folder for your game. Save the text file inside as `story.json`. *(Ensure it is not saved as story.json.txt).*
3. **Load:** Open Google Chrome, launch Kinexus, and open your `story.json` file. If it fails to load, hit: ctrl+alt+d - this will start debug mode, then import the folder containing the story.json file. Copy/paste the error message in the end into Gemini, and let it fix the error. 
4. **Generate Images:** 
    * Go to the **Style** tab and turn on **Advanced Features**.
    * Get your free API token from Pollinations (via the *Get API Tokens* button) and paste it at the bottom.
    * Go to the **File** tab, open **Batch Image**, add any overarching style prompts (e.g., *"Studio Ghibli style, 2d animation"*), and hit **Batch**. 
5. **Refine:** Playtest your game. If an image looks wrong, tweak the text in the image prompt entry, delete the broken image path, uncheck "Overwrite," and hit Batch again to fix it!
