# Blender Add-ons: Boredom Collective Internship

Four small Python add-ons for **Blender 4.3** that I wrote during my internship at **Boredom Collective** (Kigali, May–Sept 2025). They removed repetitive clicks from the studio's still-image workflow and were used and tested in-house by the team.

Each add-on adds a tab to the 3D Viewport sidebar (press **N**).

| Add-on | File | What it does |
|---|---|---|
| **RenderBuddy** | `Renderbuddy.py` | **Multi-Size Render:** renders the current shot at several resolutions in one click (default 1920×1080, 1080×1080 and 800×600, i.e. widescreen, square and small), saving each as `<output>_<W>x<H>` and restoring the original settings afterwards. **Reframe Shot:** fits the camera to the selected objects with adjustable padding. |
| **LightManager** | `LightManager.py` | **Solo Selected Light:** hides every other light in the viewport and the render, to check one light's contribution. |
| **ObjectIsolator** | `ObjectIsolator.py` | **Isolate Selected** hides everything except the selection; **Unhide All** brings it all back. |
| **SceneTracker** | `Scenetracker.py` | Live counts of objects, vertices and polygons in the scene, to keep scenes light enough to render quickly. |

## Install

In Blender: **Edit → Preferences → Add-ons → Install from Disk…**, choose the `.py` file, then tick the add-on to enable it. The tools appear in the sidebar tab of the same name.

## What I learned

- Blender's Python API (`bpy`): operators, sidebar panels, custom properties and add-on registration.
- Saving and restoring user settings around a batch job, so a tool never leaves the scene in a different state from how it found it.
- Writing tools for non-programmers: one button per task, with clear success and error messages in Blender's status bar.

## Known issues in this copy

These files were pushed to GitHub for safekeeping at the end of the internship. Reading them again now, this copy has bugs that I'm fixing in the next version:

- [ ] **SceneTracker won't load:** leftover lines from another script at the end of the file cause an indentation error.
- [ ] **Reframe Shot fails:** `Vector` is used without `from mathutils import Vector`, and the framing maths treats camera-space units as lens and shift values. The fix is to use Blender's own `camera_fit_coords`.
- [ ] `bl_info["version"]` is written as `(4)` instead of a tuple such as `(1, 0, 0)`.
- [ ] LightManager has no "un-solo", and its description promises renaming and adjusting lights that it doesn't do yet.
- [ ] ObjectIsolator still has `"author": "Your Name"`.
- [ ] Planned: package all four as one add-on with a single sidebar tab and a proper Extensions manifest.

---
By [Olayinka Ajao](https://github.com/YinkaAjao)
