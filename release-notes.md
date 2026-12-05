# Release notes

0.9.8 - not yet released (WIP) <i class="fa-square-1">:square-1:</i> <i class="fa-square-2">:square-2:</i>

* NEW : "Save/Load last scene settings" option — settings that differ from defaults are stored in the scene file and restored when the UI opens; remove or rename the VmBaker\_Settings node to reset; Blender support in progress (issue #7)
* FIX : Maya UI (PySide) — decimal number input accepts both comma and dot; typing a second separator is rejected (issue #12)
* FIX : Maya UI (PySide) — sliders now trigger dependent settings updates and preset saves when their value changes; previously only the paired number field did (issue #15)
* FIX : Maya UI (PySide) — applying a group preset affects only the tab that owns it instead of all tabs (issue #14)

0.9.7

* NEW : option to sample normalmap textures linked in the shader graph (supporting multiple UV sets and basic UV transforms)
* NEW : asynchronous / Non-blocking Rendering
* NEW : global presets system for individual inputs and tab groups
* FIX : general AO rendering improvements
* FIX : Blender mesh processing memory leak
* IMPROVEMENT : Maya mesh extraction is now significantly faster
* FIX : Eliminated shading seams on non-uniformly scaled objects
* FIX : Fixed object selection in Blender's Local View

0.9.6

* NEW : added loading of texture settings of existing textures

0.9.5

* FIX : transfer projection fixes

0.9.4

* FIX : AO dilation fixes
