# Choices, Conditions, and Variables

This is the core logic system that makes your story interactive. Understanding how these three elements work together is key to creating a dynamic, branching narrative.

### Variables
Variables are your story's memory. They are simple boolean (`True`/`False`) flags that you can use to track anything you want.

*   **Examples:** `has_key`, `is_poisoned`, `player_is_trusted`.

**Managing Variables:**
Click the turquoise **`{...}` icon** above the "Add Choice" button to open the Variable Manager. Here you can add new variables to your project and delete existing ones.

---

### Choices
Choices are the options presented to the player. When a player clicks a choice button, it triggers an action (moving to a new scene, changing a variable, or both).

**Adding a Choice:**
Click the round **`+` button** at the bottom of the Choices list in the Scene Editor.

**Configuring a Choice:**
Each choice consists of a few key components:
1.  **Button Text:** The text the player actually reads on the button (e.g., "Open the door").
2.  **Target Scene Dropdown:** What scene the player is taken to when they click the button. 
3.  **Set Variable (Optional):** Click the turquoise **`+` button** on the right side of the choice. This allows you to attach a background action to the choice. Select a variable from the dropdown and choose to set it to `True` or `False`. 

> **⚠️ CRITICAL BEST PRACTICE: Avoid Dead Ends!**
> A scene where a choice *only* sets a variable without navigating anywhere will trap the player in a dead end. **A choice should always target a scene.** 
> *   If you want to set a variable seamlessly, attach the variable change to the choice that moves the player to the *next* room/scene.
> *   Even on "End" or "Game Over" scenes, you must prevent dead ends. Always leave the player with at least one choice (e.g., Button Text: "Play Again") that targets your starting scene.

---

### Conditions
Conditions are rules that determine whether a choice is visible to the player in the first place.

**Adding a Condition:**
Click the **branch/fork icon (`<--`)** on the far left side of a choice editor. This will expand the choice UI to reveal the condition builder.

**Configuring a Condition:**
A condition is a simple "If... Is..." statement that acts as a gatekeeper for that choice.
1.  **`If` Dropdown:** Choose what to check.
    *   **Variable:** Select one of your defined variables.
    *   **Scene (Visited?):** Select a scene ID to check if the player has visited it during their current playthrough.
2.  **`Is` Dropdown:** Choose the required state (`True` or `False`).

### Example Use Cases

**Scenario A: The Locked Door**
A door can only be opened if the player has found a key.
*   **Preparation:** Create a variable called `has_key` (variables default to `False`).
*   **Scene 1 (Finding the key):** 
    *   Button Text: "Pick up the old key." 
    *   Target Scene: `hallway`
    *   Variable Action: Set `has_key` to `True`.
*   **Scene 2 (At the door):** 
    *   Button Text: "Unlock the door with the key." 
    *   Target Scene: `treasure_room`
    *   Condition: `If [has_key] Is [True]`. *(This choice will remain completely hidden until the player has picked up the key).*

**Scenario B: Changing Dialogue**
A character gives different dialogue depending on whether you've snooped around their boss's office.
*   **Scene 1 (Snooping):** 
    *   Button Text: "Sneak into the boss's office." 
    *   Target Scene: `boss_office`.
*   **Scene 2 (Talking to the character - Choice A):** 
    *   Button Text: "I know what your boss is hiding." 
    *   Target Scene: `confrontation`
    *   Condition: `If [boss_office] (Visited?) Is [True]`.
*   **Scene 2 (Talking to the character - Choice B):** 
    *   Button Text: "Who are you?" 
    *   Target Scene: `normal_conversation`
    *   Condition: `If [boss_office] (Visited?) Is [False]`.