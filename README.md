# 3D Model

AI-generated 3D models, made with **GitHub Copilot** and the **[Sculta](https://github.com/wrong-nebula/sculta)** headless 3D modelling engine. You describe a model in plain language in Copilot Chat. Copilot writes the Sculta-Pipe script, checks that the mesh is watertight, and exports print-ready (`.stl`, `.3mf`) and display-ready (`.glb`, `.png`) files.

## Projects

| Project | Description | Files |
|---|---|---|
| [house_with_garage](3D%20Models/house_with_garage) | Two-storey house with gable roof, chimney and attached garage. Includes a detailed scene version and a support-free 3D-print version (1:80, 181 × 118 × 120 mm). | `.glb` `.stl` `.3mf` `.png` |
| [designsystem_logo](3D%20Models/designsystem_logo) | Design System wordmark in the COMPANY style (rounded lowercase, blue/white/yellow) on a pill-shaped plate (184 × 54 mm). Comes as single-colour and multi-colour print versions. | `.glb` `.stl` `.3mf` `.png` |

<p>
  <img src="3D%20Models/house_with_garage/house_with_garage.png" alt="House with garage" width="320">
  <img src="3D%20Models/designsystem_logo/designsystem_logo.png" alt="Design System logo" width="320">
</p>

## Getting started with GitHub Copilot

### Prerequisites
- [VS Code](https://code.visualstudio.com/) with the **GitHub Copilot** extension (agent mode)
- [Node.js](https://nodejs.org/) 18+ (needed to run the Sculta MCP server through `npx`)

### Setup
1. Clone the repo and open the folder in VS Code:
   ```powershell
   git clone https://github.com/deKoning/3D-Model.git
   code 3D-Model
   ```
2. The Sculta MCP server is already set up in [.vscode/mcp.json](.vscode/mcp.json). Start it from the MCP servers view, or accept the prompt when Copilot first needs it:
   ```json
   "sculta": { "type": "stdio", "command": "npx", "args": ["-y", "-p", "sculta-3d", "sculta-mcp"] }
   ```
3. Open Copilot Chat in **Agent** mode and ask for a model.

### How Copilot is configured in this repo
| File | Purpose |
|---|---|
| [.github/copilot-instructions.md](.github/copilot-instructions.md) | Workspace rules: every project goes in its own folder under `3D Models/` |
| [.agents/skills/sculta/SKILL.md](.agents/skills/sculta/SKILL.md) | Sculta skill: the language reference, modelling workflow and tested recipes Copilot loads for 3D tasks |
| [.vscode/mcp.json](.vscode/mcp.json) | MCP server configuration (Sculta, plus Sitecore servers) |

## Example prompts

```text
Create a 3D model of a house with a garage, using the Sculta skill.
Make it 3D print ready: house and garage only, must fit a 20 x 20 cm print bed.
Make a Design System logo in the style of the COMPANY logo, for both rendering and 3D printing.
Create a parametric phone stand with a 70° angle and a cable slot, as STL.
```

## Folder conventions

```
3D Models/
└── <project_name>/             # snake_case, one folder per project
    ├── <name>.glb              # coloured model for viewers, web and Blender
    ├── <name>.png              # rendered preview
    ├── <name>_print.stl/.3mf   # merged single-body print version
    └── <name>_multicolor.3mf   # optional: separate parts for multi-filament printing
```

## 3D printing notes
- Print files are exported in **millimetres**, as one watertight solid with no non-manifold edges. Sculta's `--strict` mode rejects any mesh that isn't watertight.
- Models are designed to print **without supports** where possible (45° overhangs, short bridges).
- Use `.3mf` when you can. It keeps units and part colours. `.stl` stores geometry only.

## Viewing the models
- **`.glb`**: open it in Windows 3D Viewer or Blender, or drag it onto [gltf-viewer.donmccurdy.com](https://gltf-viewer.donmccurdy.com/). GitHub also previews `.stl` files in the browser.
- **`.stl` / `.3mf`**: open in Bambu Studio, PrusaSlicer, OrcaSlicer or Cura.
