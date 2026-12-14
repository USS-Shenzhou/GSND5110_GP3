少翻源代码 多去查文档



# GSND5110 GP3

Group project (GP3) for the GSND5110 course. The goal is a small, playable, demo-ready game within limited time. A complete end-to-end play loop comes first; polish comes second.

## Game Design

A reverse "eat-and-evolve" game: when the creature the player controls is eaten by the creature one level up the food chain, the player takes control of the creature that ate it.

| Stage | Player form | Predator (player becomes it after being eaten) |
|-------|-------------|------------------------------------------------|
| 1 | Worm | Chicken |
| 2 | Chicken | Human |
| 3 | Human | TBD |

Open questions (confirm with the user before implementing; do not decide on your own):

- The player's goal and actions in each stage (e.g. seek the predator, avoid the predator, complete a task).
- How "being eaten" is triggered (collision, interaction key, cutscene).
- How the Human stage ends, and the overall win/lose condition.
- Level structure: switch forms within a single level, or one level per stage.

## Tech Stack

- Unreal Engine 5.8, installed at `H:\UE_5.8`.
- Blueprint-only project: no `Source/` directory and no C++ game module.
- Created from the Third Person template; input uses Enhanced Input.
- Levels use One File Per Actor (`Content/__ExternalActors__`, `Content/__ExternalObjects__`): each actor placed in a level is saved as its own file.
- Default map and game mode (`Config/DefaultEngine.ini`):
  - `GameDefaultMap` / `EditorStartupMap` = `/Game/ThirdPerson/Lvl_ThirdPerson`
  - `GlobalDefaultGameMode` = `/Game/ThirdPerson/Blueprints/BP_ThirdPersonGameMode`

## Directory Layout

| Path | Contents |
|------|----------|
| `Content/ThirdPerson/Blueprints/` | Template `BP_ThirdPersonCharacter`, `BP_ThirdPersonGameMode`, `BP_ThirdPersonPlayerController` |
| `Content/ThirdPerson/Lvl_ThirdPerson.umap` | Template level, currently the default map |
| `Content/Input/` | `IA_Move`, `IA_Look`, `IA_MouseLook`, `IA_Jump`, `IMC_Default`, `IMC_MouseLook` |
| `Content/Characters/Mannequins/` | Template humanoid skeletal meshes and animations; usable for the Human stage |
| `Content/LevelPrototyping/` | Template level prototyping props (door, jump pad, target) |
| `Content/worm.uasset` | Worm model, a StaticMesh |
| `Content/WormSkinMaterial.uasset`, `Content/wormTexture.uasset` | Worm material and texture |

## Asset Conventions

- New project assets go under `Content/GP3/`, split by category (`Blueprints/`, `Meshes/`, `Materials/`, `Textures/`, `Maps/`, `UI/`, `Input/`), kept separate from template content.
- New assets use the common UE prefixes: `BP_` (Blueprint), `WBP_` (Widget Blueprint), `SM_` (StaticMesh), `SK_` (SkeletalMesh), `ABP_` (Animation Blueprint), `M_` (Material), `MI_` (Material Instance), `T_` (Texture), `IA_` / `IMC_` (input), `Lvl_` (level).
- Renaming or moving existing assets (e.g. `worm`, `WormSkinMaterial`) requires the user's approval; after a move, run Fix Up Redirectors.
- Do not modify template assets in place. Duplicate them into `Content/GP3/` first, then modify the copy.
- Comments, variable names and function names inside Blueprints are in English.

## Collaboration and Git

- Remote: `https://github.com/USS-Shenzhou/GSND5110_GP3.git`, branch `main`. Git LFS is not used; the largest file is about 21 MB, below GitHub's 50 MB warning and 100 MB hard limit.
- `.uasset` / `.umap` are binary and cannot be merged by Git. Two people must not edit the same asset at the same time; announce edits to the group first.
- `.gitignore` excludes `Binaries/`, `Build/`, `Intermediate/`, `Saved/`, `DerivedDataCache/`, `Plugins/**/Binaries/`, `Plugins/**/Intermediate/`, `*_BuiltData.uasset`, and `**/.claude/settings.local.json`.
- Only commit or push when the user explicitly asks.

## Plugins

Plugins enabled in `GSND5110_GP3.uproject`: `ModelingToolsEditorMode`, `GameplayStateTree`, `ModelContextProtocol`, `AllToolsets`, `Terminal`. All of them ship with UE 5.8, so teammates get them from their own engine install.

### Terminal (local modified copy, not in Git)

- `Terminal` is the engine's experimental in-editor terminal plugin (`H:\UE_5.8\Engine\Plugins\Experimental\Terminal`).
- This machine has a modified copy at `Plugins/Terminal/`. A project plugin overrides the engine plugin of the same name, so the editor loads the copy. The engine original is untouched.
- `Plugins/Terminal/` is excluded through `.git/info/exclude` (local only, never committed); `.gitignore` is unchanged. Teammates do not receive the copy and use the engine version.
- Changes in the copy, mainly in `Plugins/Terminal/Source/Terminal/Private/STerminal.cpp` and `TerminalUtilities`:
  - IME support: `STerminal` implements `ITextInputMethodContext` and registers/activates it with Slate's text input method system, so Chinese IME works while the terminal has focus. Composed text is sent to the shell as UTF-8 after the composition ends.
  - CJK display: a CJK fallback sub-font is added, preferring `SourceHanSansCN-Regular.ttf`; Korean ranges use `malgun.ttf`. Wide characters occupy 2 cells according to the Unicode East Asian Width table, matching ConPTY.
  - Emoji: cells store full UTF-32 codepoints; characters above U+FFFF are drawn with `ShapeBidirectionalText` + `MakeShapedText`; the emoji sub-font range is `0x1F000-0x1FAFF` plus BMP emoji such as ✅ ⭐ ❌.
- When the modified plugin is loaded, the editor log shows `LogTerminal: Display: Using terminal CJK fallback font: ...SourceHanSansCN-Regular.ttf`.
- Rebuilding after editing `Plugins/Terminal/Source`:
  1. Remove or rename the old output folder first; UAT needs an empty package folder.
  2. Build:
     `"H:\UE_5.8\Engine\Build\BatchFiles\RunUAT.bat" BuildPlugin -Plugin="H:\unreal_proj\GSND5110_GP3\Plugins\Terminal\Terminal.uplugin" -Package="H:\unreal_proj\GSND5110_GP3\Saved\TerminalPackage" -TargetPlatforms=Win64`
  3. Copy `Saved/TerminalPackage/Binaries/Win64/*` into `Plugins/Terminal/Binaries/Win64/`. While the editor is running the old DLLs are locked; rename them (`*.old`, `*.old2`) instead of overwriting.
  4. The user restarts the editor manually; MCP cannot restart it.
- To fall back to the engine version, rename `Plugins/Terminal` to `Plugins/Terminal.disabled` and restart the editor.
- Leftovers that can be deleted when the editor is closed: `Plugins/Terminal/Binaries/Win64/*.old*`, `Saved/TerminalPackage*` (about 250 MB each), `Saved/TerminalBuild*.log`.

### ModelContextProtocol (MCP server)

- UE 5.8's built-in `ModelContextProtocol` plugin starts an HTTP MCP server inside the editor. Default port is 8000.
- On this machine port 8000 is taken by the Incredibuild Manager service (`Manager.exe`), so the editor is launched with `-ModelContextProtocolPort=8001`:
  `"H:\UE_5.8\Engine\Binaries\Win64\UnrealEditor.exe" "H:\unreal_proj\GSND5110_GP3\GSND5110_GP3.uproject" -ModelContextProtocolPort=8001`
- `.mcp.json` (committed) points to `http://127.0.0.1:8001/mcp`. A teammate using it must also launch the editor with `-ModelContextProtocolPort=8001`.
- Check the editor log for `LogModelContextProtocol: Starting MCP server on port 8001`. If the port fails to bind, the log shows `LogHttpListener: Error: HttpListener unable to bind`. After the editor restarts, reconnect with `/mcp` in Claude Code.

## How Claude Works in This Project

- Editor operations go through `unreal-mcp`; the user must have the editor open.
  - Discover tools with `list_toolsets` / `describe_toolset`, then call them with `call_tool`. `describe_toolset` output can be very long; search for the tool names you need instead of reading all of it.
  - Blueprint graphs: call `BlueprintTools.get_graph_dsl_docs` for the DSL syntax, read with `read_graph_dsl`, write with `write_graph_dsl` (it compiles the Blueprint after writing).
  - Variables, functions, events and components: use the matching `add_*` / `list_*` tools in `BlueprintTools`. Object properties: `ObjectTools`.
  - Placing and modifying actors in a level: `SceneTools` / `ActorTools`.
  - Editor log: `EditorToolset.LogsToolset`.
- Asset sourcing:
  - `FabToolset` searches Fab and installs free assets or assets the user already owns (`search_fab_listings`, `search_fab_my_library`, `get_fab_listing_details`, `install_fab_listing`). It cannot buy assets or accept new EULAs; the user does that on the Fab website or in the editor's Fab panel.
  - `StaticMeshTools.import_file` imports mesh files (fbx, obj) from disk. Other external files (textures, audio) are dragged into the Content Browser by the user.
- MCP limitations: it cannot restart the editor; simulated Slate key events do not go through the OS IME, so IME behavior can only be tested by the user.
  - No Landscape tools: MCP cannot create or sculpt a landscape. When a task needs something MCP cannot do, say so and give the user the manual steps; do not substitute another approach (e.g. faking hills with meshes) without asking.
  - MCP can create Blueprints, data assets, materials, material instances and material parameter collections. Other asset types (e.g. Landscape Grass Type) are created by the user in the Content Browser; MCP can then edit their properties.
  - No undo tool and no console-command tool.
- Do not read or write `.uasset` / `.umap` with text tools.
- Do not start PIE, take screenshots, or move the editor viewport without asking the user first.

### Level Editing Through MCP (Lessons From Previous Sessions)

- Before editing a level or assets, check `EditorAppToolset.IsPIERunning`; the user often tests in PIE between requests.
- `ActorTools.set_actor_transform` resets every transform field that is not passed (see the Blueprint section below). This already broke all fence rotations and crop scales once in the farm session; it happened again with the wheat. Read the full transform first and always pass location, rotation and scale.
- Meshes imported from FBX get a single convex hull as simple collision, which wraps the whole model (windmill: tower plus blade disk). For buildings and terrain-like meshes set the mesh `BodySetup.CollisionTraceFlag` to `CTF_UseComplexAsSimple`.
- `Lvl_Farm` content (built in earlier sessions):
  - Crops are 90 separate `StaticMeshActor`s (`Corn_1`, `Corn_2`, `Wheat` from `Meshes/NatureUltimate`) using `bUseDefaultCollision`; their collision comes from the meshes, which are set to `NoCollision`.
  - Ground grass is the Landscape Grass Type `GP3/LGT_Grass`, driven by `M_Landscape_Slope`. A PCG grass layer over the whole map was tried and dropped because it dropped the frame rate badly.
  - Prefer the packs already in the project (`Meshes/LowPolyAssets`, `Meshes/LowPolyEnv`, `Meshes/NatureUltimate`, `Meshes/FarmBuildings`) over downloading new ones. The user rejected decals and dirt paths.
  - Grass and crops sway through the world position offset in `M_FoliageWind`; this produced motion blur, so motion blur is disabled project-wide (`r.DefaultFeature.MotionBlur=False`).
- FBX import with Interchange (UE 5.8): low-poly packs need `Recompute Normals` unchecked, otherwise hard edges get smoothed. Blender exports may need `Offset Uniform Scale` 100 or 0.01.
- Git: switching branches with `git switch` while the editor is open deleted hundreds of asset files from disk in the farm session. Commit on `main` directly, or move the branch pointer instead of switching.

### Blueprint Editing Through MCP (Chinese-Localized Editor)

The editor UI language is Chinese, so node type IDs are localized. Findings from building `BP_Worm`:

- Node type IDs are `Category|Name` strings in the editor language. Look them up with `find_node_types` (it requires `context_pins: []`) and read pin names with `get_node_type_pins`. IDs used so far:
  - Events: `添加事件|事件BeginPlay`, `添加事件|事件Tick`, `添加事件|事件Possessed`, `输入|EnhancedActionEvents|IA_Foo`
  - Calls and variables: `调用函数|MyFunction`, `变量|默认|获取Foo`, `变量|默认|设置Foo`
  - Operators: `工具|运算符|添加`, `工具|运算符|减`, `工具|运算符|乘` (DSL `+` / `-` map to `Utilities|Operators|Add`, which does not exist in this editor)
  - Others: `数学|向量|MakeVector`, `数学|向量|BreakVector`, `数学|浮点数|SelectFloat`, `碰撞|LineTraceByChannel`, `工具集|时间|GetWorldDeltaSeconds`, `玩家控制器|本地玩家子系统|获取EnhancedInputLocalPlayerSubsystem`, `输入|AddMappingContext`
- `write_graph_dsl`:
  - `(fn ...)` works. `(event ...)` fails because the DSL looks up `AddEvent|...`. Create event nodes with `create_node` and wire them to function call nodes with `connect_pins`.
  - Data pins get wired, exec pins do not. After writing a function, run a `ProgrammaticToolset.execute_tool_script` script: `find_nodes` + `get_node_infos`, then `connect_pins` from the entry node's `then` through the `execute` pin of every unconnected impure node in creation order (DSL statement order), ending at the `FunctionResult`.
  - Keep functions linear: use `SelectFloat` / `SelectVector` instead of branches, so the exec chain above stays correct. When a real branch is needed (e.g. a call must not run), create `工具|流程控制|分支` with `create_node` after chaining and wire it by hand (pins `execute`, `Condition`, `then`, `else`).
  - Pure nodes are evaluated again for every impure node that uses them, so a value read after a variable is set sees the new value. Read all inputs before the first `设置` node, or store an intermediate result in a member variable first.
  - Function outputs: add them with `add_function_param` (`input_param: false`) and connect the value to the `FunctionResult` pin manually.
- Graph layout used: logic lives in functions; the EventGraph only holds event nodes that call those functions.
- `read_graph_dsl` returns an empty string for these graphs. Inspect graphs with `find_nodes` + `get_node_infos`.
- In `execute_tool_script`, tool results are `_StrictDict`: use `[]` access; `.get(key, default)` raises.
- Engine (C++) properties set on a Blueprint CDO with `set_properties` (e.g. `DefaultPawnClass` on a GameMode) reach runtime instances only after the Blueprint is compiled again. The generated class copies only the engine properties that differed from the parent at the last compile. Blueprint variable defaults set on the CDO this way do not reach actors already placed in levels either; set the same values on each placed actor (only instance-editable variables can be set there).
- Bool variables drop the `b` prefix in node IDs (`变量|默认|获取Gliding` for `bGliding`), but the setter's input pin keeps it (`:bGliding`). Pass setter values as keyword arguments: a positional value goes to the `execute` pin.
- `add_component` on a Blueprint immediately rebuilds instances already placed in levels with the empty template. Template values set afterwards with `set_properties` do not propagate, and the next compile keeps the empty values as instance overrides, which MCP cannot change. Configure components before placing the Blueprint in a level; otherwise remove the placed actor and place it again.
- Collision through `set_properties`: writing `bodyInstance.collisionProfileName` changes only the name; the in-memory `collisionEnabled` and responses stay as they were until the next load. Write `collisionEnabled` in the same call. Static mesh components with `bUseDefaultCollision` (e.g. the crops in `Lvl_Farm`) copy their collision from the mesh's `BodySetup.DefaultInstance` on register, so change it there instead.
- `ActorTools.set_actor_transform` resets every field that is not passed to its default (location 0, rotation 0, scale 1), although its description says unset fields stay unchanged. Always pass location, rotation and scale together. This tool has no undo; recovering means reloading the level without saving.
- While PIE is running, every `AssetTools` call that takes an asset path fails with "Asset does not exist", and the log shows `LogUtils: Error: The Editor is currently in a play mode.` Wait until the user stops PIE.
- `SceneTools.save_actor` and `save_assets` with an `__ExternalActors__` path fail with "Asset does not exist", and saving the level does not write external actor files. Check that no other asset is dirty, then call `save_assets` with an empty list.
- `set_properties` on an `InputMappingContext`'s `DefaultKeyMappings` fails when existing elements change in the same call as the array size ("ArrayAdd: elements changed alongside the size change"). Change the existing mappings first, then append new ones in a second call.
