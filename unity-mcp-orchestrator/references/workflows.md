# Unity-MCP Workflow Patterns

Common workflows for Unity-MCP. Examples are reusable templates, not a
guaranteed source of truth: they may be inaccurate across Unity versions,
package setups (uGUI/TMP/Input System) and project conventions. Validate
component/property names and numeric enum values against the current project,
prefer targeting by instance ID or full path over generic names, and verify
with the console, compilation state or a screenshot after implementing.

Three rules recur in every workflow below:

- **Before any operation**, read `mcpforunity://editor/state`: proceed only
  when `ready_for_tools` is true (otherwise check `blocking_reasons` and wait
  `recommended_retry_after_ms`), and wait while `is_compiling` is true. The
  same resource gives `active_scene`; `mcpforunity://instances` lists
  instances in multi-instance setups.
- **After creating or editing a script**, the tool auto-triggers import +
  compile: wait until `is_compiling` is false, then
  `read_console(types=["error"], count=10)` before attaching or proceeding.
- **Verify visually** with `manage_camera(action="screenshot")` after scene,
  material, UI, camera or graphics changes.

## Scene Generator Build Workflow

**Always start a generated scene build with `manage_scene(action="create")`**
(name + `path="Assets/Scenes/"`) to get a clean empty scene. Existing default
objects (Camera, Light) otherwise cause "already exists" errors when the plan
creates its own. Then build in phases: environment (camera, lights), objects,
materials, wiring.

Wire cross-references between GameObjects with `set_property`, referencing
scene objects by name as `{"name": "ObjectName"}` (lists work too):

```python
manage_components(action="set_property", target="BeeManager",
    component_type="BeeManagerScript", property="targetObjects",
    value=[{"name": "Flower_1"}, {"name": "Flower_2"}, {"name": "Flower_3"}])
```

Reference by ID instead with `value={"instanceID": result["ids"][0]}`.

**Triggers:** `OnTriggerEnter/Stay/Exit` only fire if at least one of the two
colliding objects has a `Rigidbody`. Moving objects (bees, players) get one
with `useGravity: false, isKinematic: true`, added and set via `batch_execute`
`manage_components` add + set_property.

**Rewriting a generated script:** use `script_apply_edits` with
`{"op": "replace_class", "className": ..., "replacement": ...}` to replace the
class in place. Deleting and recreating the file gives it a new GUID, so
components already using it lose their reference; `create_script` refuses to
overwrite an existing file and `manage_script` has no update action.

## Scene Creation Workflows

Complete scene from scratch: `manage_scene(action="create", name="GameLevel",
path="Assets/Scenes/")`, batch-create primitives with `manage_gameobject`
(e.g. Ground Plane scaled `[10,1,10]`, Player Capsule at `[0,1,0]`), position
the camera with `manage_gameobject(action="modify", target="Main Camera",
position=[0,5,-10], rotation=[30,0,0])`, screenshot, `manage_scene(action="save")`.
For a light, create an empty/Cube object, remove `MeshRenderer`, `MeshFilter`
and `BoxCollider`, add a `Light` component and set its `type` to
`"Directional"`.

Grids and mass creation: build the command list in a loop and
`batch_execute` in batches of 25 (`parallel=True`). Cloning: find the template
with `find_gameobjects(search_term="Template", search_method="by_name")`, then
`manage_gameobject(action="duplicate", target=template_id, new_name=f"Instance_{i}",
offset=[i*2,0,0])` per copy.

## Script Development Workflows

Create and attach: `create_script(path="Assets/Scripts/EnemyAI.cs",
contents=...)`, wait for compilation, check console errors, attach with
`manage_gameobject(action="modify", target="Enemy", components_to_add=["EnemyAI"])`,
then `manage_components(action="set_property", target="Enemy",
component_type="EnemyAI", properties={"speed": 10.0})`.

Edit safely: `get_sha(uri="mcpforunity://path/Assets/Scripts/PlayerController.cs")`,
locate code with `find_in_file(uri=..., pattern="void Update\\(\\)")`, apply a
structured edit (`script_apply_edits` name/path/edits, e.g.
`{"op": "replace_method", "methodName": "Update", "replacement": ...}`),
`validate_script(uri=..., level="standard")`, wait for compilation, check
console. Add a method plus its `using` in one call with `insert_method`
(`afterMethod`) and `anchor_insert` (anchor `"using UnityEngine;"`,
`position: "after"`).

## Asset Management Workflows

Material: `manage_material(action="create",
material_path="Assets/Materials/PlayerMaterial.mat", shader="Standard",
properties={"_Color": [0.2,0.5,1.0,1.0], "_Metallic": 0.5, "_Glossiness": 0.8})`,
then `manage_material(action="assign_material_to_renderer", target="Player",
material_path=..., slot=0)` and screenshot.

Procedural texture: `manage_texture(action="create",
path="Assets/Textures/Checkerboard.png", width=256, height=256,
fill_color=[255,255,255,255])`, then `action="apply_pattern",
pattern="checkerboard", palette=[[0,0,0,255],[255,255,255,255]],
pattern_size=32`; create a material and assign the texture via
`manage_material` `set_material_shader_property`.

Organize: batch `manage_asset(action="create_folder", path="Assets/Prefabs")`
(and Materials/Scripts/Textures), then `manage_asset(action="move", path=...,
destination=...)`. Search and process: `manage_asset(action="search",
path="Assets", search_pattern="*.prefab", page_size=50,
generate_preview=False)`, then `manage_prefabs(action="get_info",
prefab_path=...)` per asset (`childCount`).

**Instantiating a prefab** uses `manage_gameobject`, not `manage_prefabs`:
`manage_gameobject(action="create", name="Enemy_1",
prefab_path="Assets/Prefabs/Enemy.prefab", position=[5,0,3], parent="Enemies")`.
A bare prefab name (`prefab_path="Enemy"`) also works via smart lookup, and
instances batch-spawn well. `manage_prefabs` is only for headless prefab
editing (inspect, modify contents, create from GameObject).

## Testing Workflows

List tests via `mcpforunity://tests/EditMode`. Run with
`run_tests(mode="EditMode", test_names=["MyTests.TestPlayerMovement"],
include_failed_tests=True)` or by `category_names=["Unit"]`; both return a
`job_id`. Poll `get_test_job(job_id=job_id, wait_timeout=60,
include_failed_tests=True)` until `status` is `"complete"` or `"failed"`, then
read `failed_tests` (name + message). TDD pattern: `create_script` the NUnit
test under `Assets/Tests/Editor/`, wait for compilation, run that one test.

## Debugging Workflows

Compilation errors: `read_console(types=["error"], count=20,
include_stacktrace=True, format="detailed")`, locate each file:line (with
`find_in_file`), fix, then `refresh_unity(mode="force", scope="scripts",
compile="request", wait_for_ready=True)` and re-check the console.

Missing references: `find_gameobjects(search_term="Player",
search_method="by_name")`, read `mcpforunity://scene/gameobject/{id}/components`
for null serialized fields, find the intended target, and set the reference
by `{"instanceID": ...}` or `{"name": ...}`.

Scene state: `manage_scene(action="get_hierarchy", page_size=100,
include_transform=True)` to spot objects at unexpected positions (e.g.
`position[1] < -100`, fell through the floor), plus a screenshot.

## UI Creation Workflows

Unity has two UI systems: **UI Toolkit** (modern, preferred; `manage_ui`,
UXML structure + USS styling) and **uGUI** (Canvas-based, legacy;
`batch_execute` with `manage_gameobject` + `manage_components`).

**Before creating any UI, read `mcpforunity://project/info`** — it returns
`renderPipeline`, `activeInputHandler` (`"Old" | "New" | "Both"`) and
`packages` flags (`ugui`, `textmeshpro`, `inputsystem`, `uiToolkit` — always
true on Unity 2021.3+ — and `screenCapture`). Decide from it: UI Toolkit is
preferred for new UI; uGUI needs `ugui` and suits existing Canvas projects; text is `TextMeshProUGUI` if `textmeshpro` else
legacy `UnityEngine.UI.Text`; the EventSystem input module follows
`activeInputHandler` (next section).

Key rules; full templates are in `workflows-ui-input.md`:

- In UXML always use `<ui:Style src="...">` with the `ui:` prefix — bare
  `<Style>` makes UI Builder fail to open the file. Create UXML/USS with
  `manage_ui(action="create", path=..., contents=...)`, attach with
  `action="attach_ui_document"` (PanelSettings auto-created if omitted;
  `action="create_panel_settings"` for `ScaleWithScreenSize` at 1920×1080),
  inspect with `action="get_visual_tree"`, edit with `read`/`update`.
- Every uGUI child gets a `RectTransform`; **without anchor/size it defaults
  to zero size and is invisible**. Set `anchorMin`/`anchorMax`/`sizeDelta`/
  `anchoredPosition` via `set_property` (stretch `[0,0]`–`[1,1]` with
  `sizeDelta [0,0]`; fixed centered `[0.5,0.5]` anchors with pixel
  `sizeDelta`). Vector2 accepts `[x, y]` or `{"x": ..., "y": ...}`.
- A Canvas needs `Canvas` + `CanvasScaler` + `GraphicRaycaster`
  (`renderMode` 0=ScreenSpaceOverlay, 1=ScreenSpaceCamera, 2=WorldSpace;
  `uiScaleMode` 1=ScaleWithScreenSize, `referenceResolution [1920,1080]`).
  One EventSystem per scene, or interactive UI won't respond.
- Button = `Image` + `Button` + child `TextMeshProUGUI` label stretched to
  fill. TextMeshPro alignment: 257/258/260 top L/C/R, 513/514/516 middle,
  1025/1026/1028 bottom.
- Slider, TMP_InputField and Toggle **do not function until their references
  are wired** with `set_property` `{"name": ...}`: Slider `fillRect` +
  `handleRect`; input field `textViewport` + `textComponent` + `placeholder`;
  Toggle `graphic` (the checkmark Image).
- Layout groups (`VerticalLayoutGroup` etc.) auto-arrange children, skipping
  manual RectTransforms: `childAlignment` 0–8 (UpperLeft…LowerRight),
  `ContentSizeFitter` fit 0=Unconstrained, 1=MinSize, 2=PreferredSize.
- `batch_execute` defaults to a 25-command limit per batch (configurable in
  the Unity MCP Tools window up to 100); a full main menu takes two batches
  with `fail_fast=True`.

## Input System: Old vs New

**Always check `project_info.activeInputHandler` before creating an
EventSystem or writing input code** (and `packages.inputsystem` for whether
`com.unity.inputsystem` is installed).

- `"Old"`: EventSystem gets `UnityEngine.EventSystems.StandaloneInputModule`;
  scripts use `Input.GetAxis` / `Input.GetKeyDown` / `Input.GetMouseButtonDown`.
- `"New"`: EventSystem gets
  `UnityEngine.InputSystem.UI.InputSystemUIInputModule`; gameplay scripts use
  a `PlayerInput` component calling `OnMove(InputValue)` / `OnJump(InputValue)`.
- `"Both"`: use the new module for UI; for gameplay either approach works —
  `Input.GetAxis()` still functions — but prefer the new Input System for
  consistency.

Gotcha: adding `StandaloneInputModule` when `activeInputHandler` is `"New"`
causes a runtime error. Full EventSystem and script templates are in
`workflows-ui-input.md`.

## Camera & Cinemachine Workflows

Check availability with `manage_camera(action="ping")`, then
`action="ensure_brain"` on the main camera. Create cameras with presets
(`create_camera` properties: `name`, `preset` `"third_person" | "follow" |
"dolly"`, `follow`, `lookAt`, `priority` — highest priority is active);
fine-tune with `set_body` (`cameraDistance`, `shoulderOffset`), shake with
`set_noise` (`amplitudeGain`, `frequencyGain`), blend with `set_blend`
(`style: "EaseInOut"`, `duration`), override with `force_camera` /
`release_override`. Without Cinemachine, tier-1 actions still work on a plain
Camera: `create_camera` with `fieldOfView`, `set_lens`, `set_target`
(`lookAt`). Inspect via `mcpforunity://scene/cameras`, `get_brain_status`,
`list_cameras`, and `screenshot_multiview`.

Scene View capture: `manage_camera(action="screenshot",
capture_source="scene_view", view_target="Player", include_image=True)` shows
gizmos/wireframes/grid and supports RectTransform bounds, but not batch,
`view_position`, `view_rotation` or camera selection — use the default
`capture_source="game_view"` for those. Full templates in
`workflows-camera-probuilder-graphics.md`.

## ProBuilder Workflows

When `com.unity.probuilder` is installed (`manage_probuilder(action="ping")`),
prefer ProBuilder for editable geometry, per-face materials and non-trivial
shapes (L-rooms, arches); primitives suit simple placeholders. Create with
`create_shape` (`shape_type`, dimensions, `position`, batched), apply
`set_face_material` (`faceIndices`, `materialPath`), smooth with `auto_smooth`
(`angleThreshold: 45`).

**Face indices change after every edit** — always re-query
`get_mesh_info(target=..., properties={"include": "faces"})` and find the face
by direction/center before the next edit; never assume an index survived.
Known limitations: `set_pivot` is broken (use `center_pivot` or Transform
positioning), `convert_to_probuilder` is broken (create shapes natively), and
`subdivide` connects face midpoints (`ConnectElements.Connect`), not quad
subdivision. See `probuilder-guide.md` and
`workflows-camera-probuilder-graphics.md`.

## Graphics & Rendering Workflows

Post-processing (URP/HDRP only — Volumes do nothing on Built-in RP):
`manage_graphics(action="ping")`, `volume_list_effects` for the active
pipeline's effects, `volume_create(name="GlobalPostProcess", is_global=True,
effects=[Bloom, Vignette, Tonemapping, ColorAdjustments...])`, verify via
`mcpforunity://scene/volumes`, tune with `volume_set_effect` after
`volume_get_info`; `volume_create_profile` makes a reusable profile referenced
via `profile_path`.

Renderer Features are URP-only (`feature_*` errors on HDRP/Built-in): create
the effect material, `feature_list`, `feature_add`
(`FullScreenPassRendererFeature`, name, material), `feature_toggle` to compare
screenshots, `feature_reorder` because execution order matters; inspect via
`mcpforunity://pipeline/renderer-features`.

Light baking (Edit mode only; `bake_start` fails in Play mode): set lights
`lightmapBakeType: 1` (Mixed), mark statics `StaticFlags: "ContributeGI"`,
`bake_get_settings` / `bake_set_settings` (`lightmapper: 1` = Progressive GPU,
sample counts, `maxBounces`, `lightmapResolution`), place
`bake_create_light_probe_group` and `bake_create_reflection_probe`, then
`bake_start(async_bake=True)` and poll `bake_status`; `bake_reflection_probe`
separately, `stats_get` after. `bake_cancel` aborts; `bake_clear` removes all
baked data before a from-scratch re-bake. Full templates in
`workflows-camera-probuilder-graphics.md`.

## Package Management & Deployment Workflows

`manage_packages`: `ping`, `list_packages`, `add_package(package="com.unity.inputsystem")`,
`get_package_info`, `remove_package` (blocked while dependents exist;
`force=True` only if sure). Listing, installing and removing return a job —
poll `action="status", job_id=...` until domain reload completes, then check
console errors. Scoped registries: `add_registry(name="OpenUPM",
url="https://package.openupm.com", scopes=["com.cysharp"])`, then
`resolve_packages` before installing. Git URL packages trigger a security
warning — only install from trusted sources.

Deploying local MCPForUnity changes: set the source path in Advanced Settings
first, edit code, `manage_editor(action="deploy_package")` (copies source into
the installed package, creates a backup, recompiles), `refresh_unity(mode="force",
compile="request", wait_for_ready=True)`, check console, `run_tests(mode="EditMode")`.
Roll back with `manage_editor(action="restore_package")` + refresh. Full
templates in `workflows-packages-api.md`.

## API Verification Workflows

These tools are in the opt-in `docs` group — activate first:
`manage_tools(action="activate", group="docs")`. Verify Unity APIs before
writing C# to avoid hallucinated references. Trust hierarchy: reflection (live
runtime) > project assets > official docs.

Flow: `unity_reflect(action="search", query="NavMesh")` → `get_type`
(`class_name="UnityEngine.AI.NavMeshAgent"`, member names) → `get_member`
(full signature/overloads) → `unity_docs(action="get_doc", ...)` for usage.
`unity_docs(action="lookup", queries="Physics.Raycast,NavMeshAgent,Light2D")`
searches several APIs at once (ScriptReference + Manual, plus package docs with
`package`/`pkg_version`, plus project assets for shader/material queries).
Also `get_manual` (slug), `get_package_doc`, version-specific `get_doc`
(`version="6000.0.38f1"`), and `unity_reflect` with `scope="packages"`. Full
templates in `workflows-packages-api.md`.

## Batch Operations

Use `batch_execute` instead of repeated single calls: batch discovery (several
`find_gameobjects` by component/tag/name in one call), mass property updates
(find by tag, one `set_property` command per ID, execute in batches of 25 with
`parallel=True`), mass creation with variations (randomized position/scale),
and cleanup (find `Temp_` objects, batch `delete` with `fail_fast=False` so one
failure doesn't stop the rest). Use `fail_fast=True` for ordered construction
(UI, hierarchies) where later commands depend on earlier ones.

## Error Recovery Patterns

- **Stale file:** on a `stale_file` error from `apply_text_edits`, re-fetch
  with `get_sha` and retry with the new `precondition_sha256`.
- **Domain reload:** the connection may drop; retry reading
  `mcpforunity://editor/state` with exponential backoff (up to 5 attempts)
  until `ready_for_tools`.
- **Compilation block:** read console errors, fix the scripts,
  `refresh_unity(mode="force", scope="scripts", compile="request",
  wait_for_ready=True)`, and proceed only when the console is clean.

## Detail Files

- `~/workspace/custom-skills/unity-mcp-orchestrator/references/workflows-ui-input.md`
  — full UI Toolkit (UXML/USS, PanelSettings), uGUI (Canvas, EventSystem,
  Panel, Text, Button, Slider, Input Field, Toggle, layout groups, complete
  main-menu example, component quick reference) and Input System old/new
  templates. Open with `muse.read` before building any UI or EventSystem.
- `~/workspace/custom-skills/unity-mcp-orchestrator/references/workflows-camera-probuilder-graphics.md`
  — full third-person/multi-camera, plain-camera, inspection and Scene View
  screenshot templates; ProBuilder scene build and edit-verify loop; post-
  processing volumes, URP renderer features and light baking. Open with
  `muse.read` when setting up cameras, ProBuilder geometry or rendering.
- `~/workspace/custom-skills/unity-mcp-orchestrator/references/workflows-packages-api.md`
  — full package install/OpenUPM/removal/Git-URL, deploy/rollback and API
  verification (`unity_reflect`/`unity_docs`) templates. Open with `muse.read`
  when managing packages, deploying MCPForUnity, or verifying APIs.
- `~/workspace/custom-skills/unity-mcp-orchestrator/references/probuilder-guide.md`
  — ProBuilder reference with complex object examples. Open with `muse.read`
  for non-trivial ProBuilder geometry.
