# The story.json File Format

The `story.json` file is the heart of every Kinexus project. It is a single JSON file that contains all the data for your story. Understanding its structure is essential for debugging, scripting, or contributing to the project.

### Root Object

The root of the file is a JSON object with two main keys: `meta` and `scenes`.

```json
{
  "meta": { ... },
  "scenes": { ... }
}