---
description: Manage directory paths and naming conventions for baked textures.
---

# File Output

Configure where and how your baked textures are saved.

* **Output Path:** The base folder where textures are saved.
* **Output Filename:** The core name of the file without suffix or extension. VmBaker manages the file format (e.g., `.png`) and mode-specific suffixes (e.g., `_normal`) automatically.
* **Save to history:** When enabled, VmBaker saves each bake result to a numbered history folder based on the texture name, preventing accidental data loss.
* **Append to texture:** Instead of overwriting the entire image, this overlays the newly baked UV islands on top of the existing texture.
* **Save/Load last scene settings:** When enabled, VmBaker stores settings that differ from the defaults directly in the scene file and restores them the next time the VmBaker window opens. To reset to defaults, remove or rename the `VmBaker_Settings` object in the scene. Blender support is in development.

  > **Available from 0.9.8.** WIP note: this feature has not shipped yet — remove this note after the 0.9.8 release.

![Screenshot of File Output settings](../../.gitbook/assets/file_output.png)
