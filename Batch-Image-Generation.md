# Batch Image Generation

The Batch Image Generation tool is an advanced feature designed to quickly create images for many scenes at once. It automates the process of generating and saving images based on scene prompts or text.

To access the tool, **right-click** the **Render AI Image** button (the purple sparkle button) in the Scene Editor.

### How It Works

The batch tool iterates through every scene in your project and can perform AI actions based on your settings.

### Controls and Settings

*   **Prompt Suffix:** Text that will be appended to every prompt before it is sent to the AI. This is useful for maintaining a consistent style.
    *   *Example:* `, digital art, vibrant colors, 4k`

*   **Cooldown:** The number of seconds to wait between generating each image. This is important to avoid overloading the AI service. A value of 10-15 seconds is recommended.

*   **AI Rewrite Text to Prompt:** If checked, the tool will first send the *text of the scene* to the text AI to generate an image prompt. This new prompt will then be used to generate the image. The generated prompt will be saved in the scene's "Image Prompt" field.

*   **Overwrite:** If checked, the tool will generate new images even for scenes that already have one. If "AI Rewrite" is also checked, it will also overwrite any existing image prompts. **Use this with caution.**

*   **Generate Button:** Starts the process. While running, this button becomes an **Abort** button.

*   **Delete All Images / Prompts:** These buttons are utilities to clear all image paths or all image prompts from every scene in the project. **These actions are irreversible.**

### Log Window

The log window provides real-time feedback on the process, telling you which scene is being processed, what prompt is being used, and whether the generation was successful.