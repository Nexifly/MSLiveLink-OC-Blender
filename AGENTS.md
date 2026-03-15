# AGENTS.md

## Cursor Cloud specific instructions

### Project overview
This is **MSLiveLink-OC-Blender**, a single-file Blender add-on (`MSLiveLink_Octane/__init__.py`) that connects Quixel Megascans Bridge to Blender's Octane Render Edition. The project is archived (folded into [Octane Helper](https://github.com/Yichen-Dou/OC-Blender-Helper-Addon)).

### Key constraints
- The addon **cannot run outside Blender** — it imports `bpy` (Blender's Python API) which is only available inside Blender's embedded Python runtime.
- There are **no automated tests**, no CI/CD, no `requirements.txt`, and no build system.
- The only external dependency is Blender (Octane Edition) with the OctaneRender engine plugin, plus Quixel Megascans Bridge for the live-link socket communication.

### What you CAN do in this environment
- **Syntax check**: `python3 -c "import py_compile; py_compile.compile('MSLiveLink_Octane/__init__.py', doraise=True)"`
- **Lint**: `~/.local/bin/flake8 MSLiveLink_Octane/__init__.py --max-line-length=150 --select=E,W --ignore=E501,W503,W504`
  - Note: `pyflakes` and `flake8` report many false positives (F721/F722/F821) from Blender's property annotation syntax (`EnumProperty`, `BoolProperty`, etc.). These are **not real errors**; use `--select=E,W` to filter to style-only warnings.
- **Validate addon structure**: Parse with `ast` and check for `bl_info`, `register()`, `unregister()`.
- **Test socket/JSON logic**: The addon listens on `localhost:28888` for JSON from Megascans Bridge. The socket server and JSON parsing code can be tested independently without `bpy`.

### What you CANNOT do in this environment
- Run the addon (requires Blender + OctaneRender).
- Perform GUI-based manual testing.
- Install Blender or OctaneRender in the cloud VM.
