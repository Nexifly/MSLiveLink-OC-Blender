# AGENTS.md

## Cursor Cloud specific instructions

### Product overview

This is **MSLiveLink-OC-Blender**, an archived Blender add-on (single Python file: `MSLiveLink_Octane/__init__.py`) that connects Quixel Megascans Bridge to OctaneRender for Blender. The project has been folded into the [Octane Helper addon](https://github.com/Yichen-Dou/OC-Blender-Helper-Addon).

### Codebase structure

- The entire addon is a single file: `MSLiveLink_Octane/__init__.py`
- No external Python dependencies — uses only stdlib + Blender's `bpy` module
- No `package.json`, `requirements.txt`, `Makefile`, `Dockerfile`, or test suite
- Distributed as a zip of the `MSLiveLink_Octane/` folder, installed via Blender's addon preferences

### Running and testing

- **Cannot run or GUI-test in a headless Cloud VM** — the addon requires Blender 2.81+ with the OctaneRender commercial plugin and Quixel Megascans Bridge, all of which are GUI desktop applications.
- **Lint**: `flake8 --max-line-length=150 MSLiveLink_Octane/__init__.py` (many pre-existing style warnings; F821/F722 errors are false positives from Blender `bpy.props` annotations that flake8 cannot parse).
- **Syntax check**: `python3 -m py_compile MSLiveLink_Octane/__init__.py`
- **Module validation**: Parse with `ast.parse()` and verify `bl_info`, `register()`, and `unregister()` are present.
- **Socket layer**: The addon's TCP socket server (port 28888) can be tested in isolation with plain Python `socket` calls — see the repo's setup PR for an example.
