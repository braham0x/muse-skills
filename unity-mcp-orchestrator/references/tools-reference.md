# Unity-MCP Tools Reference

Every built-in MCP tool: group, actions, key parameters, traps. Exact examples/tables: detail files at the end. Generated page: `https://coplaydev.github.io/unity-mcp/reference/tools/<group>/<tool>` (groupless tools such as `manage_tools` are under `core`).

Non-`core` tools can be hidden (HTTP starts with only `core`); enable with `manage_tools(action="activate", group="<group>")`. Groups: `core`, `animation`, `asset_gen`, `docs`, `probuilder`, `profiling`, `scripting_ext`, `testing`, `ui`, `vfx`.

> **Template warning:** Examples are templates; validate against your tool schema and runtime.

## Project Info Resource

Read `mcpforunity://project/info` before assuming UI/input/rendering setup. Returns `projectRoot`, `projectName`, `unityVersion`, `platform`, `assetsPath`, `renderPipeline` (`BuiltIn`/`Universal`/`HighDefinition`/`Custom`), `activeInputHandler` (`Old`/`New`/`Both`), and `packages.ugui`/`textmeshpro`/`inputsystem`/`uiToolkit` (always true, Unity 2021.3+)/`screenCapture`.

- **UI**: UI Toolkit → `manage_ui` (UXML/USS), preferred for new UI; uGUI → Canvas + components via `batch_execute`. **Text**: TMP present → `TextMeshProUGUI`, not legacy `Text`.
- **Input**: handler picks EventSystem module, `StandaloneInputModule` (Old) vs `InputSystemUIInputModule` (New); see [workflows.md](workflows.md#input-system-old-vs-new).
- **Shaders**: pipeline picks names — `Standard` (BuiltIn), `Universal Render Pipeline/Lit` (URP), `HDRP/Lit` (HDRP).

## Infrastructure Tools

- `batch_execute(commands=[{"tool":..., "params":{...}}], parallel, fail_fast, max_parallelism)` — max 25, 10–100x faster. `parallel` is advisory; not transactional (no rollback on failure).
- `set_active_instance(instance="ProjectName@abc123")` — route to one instance (name@hash or hash prefix).
- `refresh_unity(mode="if_dirty"|"force", scope="assets"|"scripts"|"all", compile="none"|"request", wait_for_ready=True)`.
- `manage_tools(action="list_groups"|"activate"|"deactivate"|"sync"|"reset", group)` — show/enable/hide groups; `sync` re-reads editor toggles. Always visible; `mcpforunity://tool-groups` is the read-only catalog.
- `debug_request_context()` — client/session IDs, meta, active instance, server version. Always visible.

## Scene Tools

`manage_scene` — CRUD, hierarchy, multi-scene, validation, scene view. Screenshots are `manage_camera`; build-settings scenes are `manage_build(action="scenes")`. Actions: `get_hierarchy` (`page_size` 50 default/500 max, `cursor`, `parent`, `include_transform`), `get_active`, `get_build_settings`, `get_loaded_scenes`; `create` (`name`, `path`, `template` empty/default/3d_basic/2d_basic), `load` (`path`, `additive` keeps current), `save`, `set_active_scene`/`close_scene` (`scene_name`; `remove_scene=False` only unloads), `move_to_scene` (root `target`, `scene_name`); `scene_view_frame` (`scene_view_target`); `validate` (missing scripts, broken prefabs; `auto_repair=True` removes missing scripts, undoable).

`find_gameobjects(search_term, search_method="by_name"|"by_tag"|"by_layer"|"by_component"|"by_path"|"by_id", include_inactive, page_size=50, cursor)` — instance IDs only, `{ids, next_cursor}`.

## GameObject Tools

`manage_gameobject` (targets: name, path, or ID): `create` (`name`, `primitive_type` Cube/Sphere/Capsule/Cylinder/Plane/Quad, `position`/`rotation` euler/`scale` as lists or JSON strings, `components_to_add`, `save_as_prefab`+`prefab_path`, `parent`; with `prefab_path` it instantiates that prefab, bare prefab name works); `modify` (`search_method`, transform, `set_active`, `layer`, `components_to_add`/`remove`, `component_properties` nested dict); `delete`; `duplicate` (`new_name`, `offset`); `move_relative` (`reference_object`, `direction` left/right/up/down/forward/back, `distance`, `world_space`); `look_at` (`look_at_target` name/path or `[x,y,z]`, `look_at_up` default `[0,1,0]`).

`manage_components`: `add`/`remove` (`target` ID preferred, `component_type`, `search_method`), `set_property` (single `property`+`value` or `properties` dict). Object references accept `{"name":...}`, `{"instanceID":...}`, `{"guid":...}`, `{"path":"Assets/..."}`, bare asset path, bare scene name, bare integer ID, and `{"guid":..., "spriteName":...}`/`{"fileID":...}` for a sliced-sheet sprite sub-asset (single-sprite textures resolve from guid/path alone).

## Script Tools

- `create_script(path, contents, script_type, namespace)`.
- `script_apply_edits(name, path, edits)` — structured, safer than raw text. Ops: `replace_method`, `insert_method` (`afterMethod`), `delete_method`, `anchor_insert` (`anchor`, before/after), `regex_replace`, `prepend`, `append`.
- `apply_text_edits(uri="mcpforunity://path/Assets/...", edits=[{startLine,startCol,endLine,endCol,newText}], precondition_sha256, strict)` — 1-indexed, character-precise.
- `validate_script(uri, level="basic"|"standard", include_diagnostics)`; `get_sha(uri)` → `{sha256, lengthBytes}`; `delete_script(uri)`.
- `manage_script(action="create"|"read"|"delete", name, path)` — legacy whole-file router, `name` without `.cs`; no update action, edit via the two edit tools.
- `manage_script_capabilities()` — supported ops, max payload, guards. Always visible.

## Asset Tools

`manage_asset`: `search` (`path`, `search_pattern` glob or `t:MonoScript`, `filter_type`, `page_size` keep ~25, `page_number`, `generate_preview=False` avoids base64 bloat), `get_info`, `create` (`asset_type`, `properties`), `duplicate`/`move`/`rename` (`destination`), `create_folder`, `delete`.

`manage_prefabs`: `get_info`, `get_hierarchy`, `create_from_gameobject` (`target`, `prefab_path`, `allow_overwrite`); headless `modify_contents` (`target` child, `position`, `components_to_add`, `component_properties`, `delete_child` string/list, `create_child` dict/list — `primitive_type`, or `source_prefab_path` to nest a prefab); stage flow `open_prefab_stage` → edit with GameObject/component tools → `save_prefab_stage` → `close_prefab_stage`.

## Material & Shader Tools

`manage_material`: `create` (`material_path`, `shader`, `properties`), `get_material_info`, `set_material_shader_property`, `set_material_color` (e.g. `_BaseColor`, RGBA), `assign_material_to_renderer` (`target`, `slot`), `set_renderer_color` (`mode`): `create_unique` = persistent `.mat` per object; `property_block` (default) and `instance` not persistent; `shared` mutates the shared material, avoid for primitives.

`manage_texture` (`vfx`): `create` (`path`, `width`, `height`, `fill_color` 0–255 or 0–1), `apply_pattern` (checkerboard/stripes/dots/grid/brick, `palette`, `pattern_size`), `apply_gradient` (linear/radial, `gradient_angle`, `palette`).

`manage_shader` (`vfx`): create/read/update/delete `.shader`; `name` without extension, `path` under `Assets/`. Use it via the name in its `Shader "..."` line passed to `manage_material`.

## UI Tools

`manage_ui` (`ui`): `create`/`read`/`update` UXML+USS (`path`, `contents`); `attach_ui_document` (`target`, `source_asset`, optional `panel_settings` auto-created, `sort_order`); `create_panel_settings` (`scale_mode` ConstantPixelSize/ConstantPhysicalSize/ScaleWithScreenSize, `reference_resolution`); `get_visual_tree` (`target`, `max_depth` 10). Workflow: UXML+USS → PanelSettings → attach UIDocument to empty GameObject → inspect. Always `<ui:Style>` with prefix, never bare `<Style>` (UI Builder fails to open it).

## Editor Control Tools

`manage_editor`: `play`/`pause`/`stop`, `set_active_tool`, `add_tag`/`remove_tag`, `add_layer`/`remove_layer`, `undo` (returns step name)/`redo`; `deploy_package`/`restore_package` (no confirmation dialog; set source path in MCP for Unity Advanced Settings first, deploy backs up + refreshes — follow with `refresh_unity(wait_for_ready=True)`). Prefab stages are `manage_prefabs`.

`execute_menu_item(menu_path)` — any menu item. `read_console(action="get", types=["error","warning","log"]|["all"], count, filter_text, page_size, cursor, format="plain"|"detailed"|"json", include_stacktrace)` (`count` ignored when paging); `action="clear"`.

## Build Tools

`manage_build`: `build`, `status`, `platform`, `settings`, `scenes`, `profiles`, `batch`, `cancel`. `build`/`batch` return `job_id` (poll `status`, stop `cancel`). `platform`, `settings` (with `property`), `scenes` read when value omitted, write when given (`scenes` = JSON list string, replaces). `profiles`/`profile` need Unity 6+. Targets: `windows64`, `osx`, `linux64`, `android`, `ios`, `webgl`, `uwp`, `tvos`, `visionos`; switching `platform` reimports assets.

## Testing, Search, Custom Tools

Group `testing`: `run_tests(mode="EditMode"|"PlayMode", test_names, group_names regex, category_names, assembly_names, include_failed_tests, include_details)` → async `{job_id}`; `get_test_job(job_id, wait_timeout, ...)` → `{status, results}`.

`find_in_file(uri, pattern regex, max_results=200, ignore_case)` → lines, excerpts, positions. `execute_custom_tool(tool_name, parameters)`; discover via `mcpforunity://custom-tools`.

## Camera Tools

`manage_camera(action, target, search_method, properties)` — Camera + Cinemachine; `ping` checks availability. Read `mcpforunity://scene/cameras` first. Actions: `ensure_brain`, `get_brain_status`; `create_camera` (`preset` follow/third_person/freelook/dolly/static/top_down/side_scroller, `follow`, `lookAt`, `priority`, `fieldOfView`; basic-Camera fallback); `set_target`, `set_priority`, `set_lens` (fov/near/far/orthoSize/dutch), `set_body`/`set_aim` (`bodyType`/`aimType` swap + properties), `set_noise` (amplitude/frequency gain), `add_extension`/`remove_extension` (`extensionType`); `list_cameras`, `set_blend` (`style`, `duration`), `force_camera`, `release_override`; `screenshot`, `screenshot_multiview` (surround + inline).

Screenshot params: `capture_source` `game_view` (default) or `scene_view` (viewport/gizmos); `view_target` GO or `[x,y,z]` (aims camera / frames viewport); `camera` (default main, game_view only); `include_image` inline base64 (default false); `max_resolution` cap (640); `batch` `surround` (6 angles) or `orbit` (`orbit_angles` 8/36 max, `orbit_elevations` `[0,30,-15]`, `orbit_distance` auto-fit, `orbit_fov`), game_view only; `view_position`/`view_rotation` temp camera (rotation overrides aim).

Tier 1 (ping, create, target, lens, priority, list, screenshots) works without Cinemachine; Tier 2 (brain, body/aim/noise, extensions, blend, force/release) needs `com.unity.cinemachine`, else errors with a fallback suggestion.

## Graphics Tools

`manage_graphics(action, target, effect, properties, parameters, settings, name, profile_path, path, position)`; `ping` checks pipeline/features. Volume/feature actions need URP/HDRP. Resources: `mcpforunity://scene/volumes`, `mcpforunity://rendering/stats`, `mcpforunity://pipeline/renderer-features`.

- Volume: `volume_create` (`is_global`, `weight`, `priority`, `profile_path`, `effects=[{type,parameters}]`), `volume_add_effect`/`remove_effect`/`set_effect` (`effect` e.g. Bloom, `parameters`), `volume_get_info`, `volume_set_properties`, `volume_list_effects`, `volume_create_profile`.
- Bake (Edit mode): `bake_start` (`async_bake`), `bake_cancel`/`status`/`clear`, `bake_reflection_probe`, `bake_get_settings`/`set_settings`, `bake_create_light_probe_group` (`grid_size`, `spacing`), `bake_create_reflection_probe` (`size`, `resolution`, `hdr`, `box_projection`), `bake_set_probe_positions`.
- Stats: `stats_get`, `stats_list_counters`, `stats_set_scene_debug`, `stats_get_memory`. Pipeline: `pipeline_get_info`, `pipeline_set_quality`, `pipeline_get_settings`/`set_settings`.
- Features (URP): `feature_list`, `feature_add` (`feature_type`, `name`, `material`), `feature_remove`/`configure`/`toggle` (`index` or `name`), `feature_reorder` (`order`).

## Package Tools

`manage_packages` (install/remove trigger domain reload). Query: `list_packages`/`search_packages` async → `job_id`, poll `status` (job_id optional for add/remove/embed = latest); `get_package_info`, `list_registries` (immediate), `ping`. Mutating: `add_package` (name, name@version, git URL, `file:` path), `remove_package` (blocked by dependents unless `force=True`), `embed_package`, `resolve_packages`, `add_registry` (`name`, `url`, `scopes`), `remove_registry`. IDs like `com.unity.cinemachine@3.1.6`; git/`file:` allowed with trusted-source warning; uppercase/dotless rejected.

## Physics Tools

`manage_physics(action, dimension="3d"|"2d", ...)` — full parameter table in detail file. Settings: `ping`, `get_settings`, `set_settings` (e.g. gravity), `get_collision_matrix`, `set_collision_matrix` (`layer_a`/`layer_b`/`collide`). Materials: `create_physics_material` (`name`, friction/bounciness 0–1, combine modes Average/Minimum/Multiply/Maximum), `configure_physics_material`, `assign_physics_material`. Joints: `add_joint`/`configure_joint` (`motor`/`limits`/`spring`/`drive`)/`remove_joint`; 3D fixed/hinge/spring/character/configurable, 2D distance/fixed/friction/hinge/relative/slider/spring/target/wheel. Queries: `raycast`, `raycast_all` (sorted), `linecast`, `shapecast` (sphere/box/capsule; 2D circle/box/capsule, `angle`), `overlap` (`shape`, `position`, `size` radius or half-extents, `layer_mask`). `apply_force` (`force_mode` Force/Impulse/Acceleration/VelocityChange 3D, Force/Impulse 2D; `torque`; explosion 3D-only), `get_rigidbody`, `configure_rigidbody`, `validate` (scene or `target`), `simulate_step` (`steps` 1–100, edit-mode preview with `apply_force`).

## ProBuilder Tools

`manage_probuilder(action, target, search_method, properties)` (`probuilder`, needs `com.unity.probuilder`); prefer over primitives for editable/multi-material/complex geometry. See [probuilder-guide.md](probuilder-guide.md). Create: `create_shape` (Cube/Cylinder/Sphere/Plane/Cone/Torus/Pipe/Arch/Stair/CurvedStair/Door/Prism), `create_poly_shape` (`points`, `extrudeHeight`). Edit: `extrude_faces`/`extrude_edges`, `bevel_edges`, `subdivide`, `delete_faces`, `bridge_edges`, `connect_elements`, `detach_faces`, `flip_normals`, `merge_faces`, `combine_meshes`, `merge_objects`, `duplicate_and_flip` (double-sided interiors), `create_polygon`. Vertices: `merge_vertices`, `weld_vertices`, `split_vertices`, `move_vertices`, `insert_vertex`, `append_vertices_to_edge`. `select_faces` (direction+tolerance or grow), `set_face_material`/`set_face_color`/`set_face_uvs`, `get_mesh_info` (`include` summary/faces≤100/edges≤200/all), `ping`, `set_smoothing` (0 hard, 1+ smooth), `auto_smooth` (30°), `center_pivot`, `freeze_transform`, `validate_mesh`, `repair_mesh`. Known bugs: `set_pivot` doesn't persist (use `center_pivot`/Transform); `convert_to_probuilder` throws (create natively).

## Profiler Tools

`manage_profiler` (`profiling`): `profiler_start` (`log_file`, `enable_callstacks`), `profiler_stop`/`status`, `profiler_set_areas`; `get_frame_timing`, `get_counters` (`category`, optional `counters`), `get_object_memory`; memory snapshots need `com.unity.memoryprofiler` (`memory_take_snapshot`/`list_snapshots`/`compare_snapshots`); `frame_debugger_enable`/`get_events` (paged)/`disable`; `ping`.

## Docs Tools

Group `docs`. `unity_reflect(action="search"|"get_type"|"get_member", query, class_name, member_name, scope="unity"|"packages"|"project"|"all")` — live reflection; **always use before writing C# against Unity APIs** (training data hallucinates them). Needs Unity connection.

`unity_docs(action="get_doc"|"get_manual"|"get_package_doc"|"lookup", class_name, member_name, version, slug, package, page, pkg_version, query, queries)` — docs.unity3d.com, after reflect confirms the type. No connection needed except asset-related `lookup` (also searches project assets). `lookup` is parallel, batch via comma-separated `queries`; package docs need `package`+`pkg_version`.

## Animation Tools

Group `animation`. `manage_animation`: prefixes `animator_*` (get_info/get_parameter/play/crossfade/set_parameter/set_speed/set_enabled), `controller_*` (create/get_info/assign/add_state/add_transition/add_parameter/add_layer/remove_layer/set_layer_weight/create_blend_tree_1d/create_blend_tree_2d/add_blend_tree_child), `clip_*` (create/get_info/add_curve/set_curve/set_vector_curve/create_preset/assign/add_event/remove_event). Top-level `target`, `search_method`, `clip_path`, `controller_path`; rest in `properties` (camelCase or snake_case).

`manage_sprite`: `get_info` (settings, slices, and PNG/JPEG sheet as image — count grid from it first), `slice_sheet` (`cols`/`rows` or frame size; replaces slices; `filter_mode` point), `setup_clips`, `setup_controller`, `full_setup` (clip names decide states: `idle` default, `walk`/`run` Speed blend tree, jump/attack/hurt-type triggers). Without `overwrite=True` existing clips are skipped, existing controller fails.

## VFX Tools

`manage_vfx` (`vfx`): `particle_*`, `vfx_*` (needs `com.unity.visualeffectgraph`), `line_*` (incl. `line_create_circle`), `trail_*`, `ping`. Settings in `properties`; `component_index` disambiguates same-type components; `particle_create` creates the GameObject if missing.

## Scripting Extension Tools

Group `scripting_ext`. `execute_code`: C# method body compiled in memory; `System`, Collections.Generic, Linq, Reflection, `UnityEngine`, `UnityEditor` imported; `return` gives a value. Actions `execute`/`get_history`/`replay`/`clear_history`; `safety_checks` default on but not a sandbox; `compiler` auto (Roslyn else CodeDom C# 6)/roslyn/codedom.

`manage_scriptable_object`: `create` (`type_name` qualified, `folder_path`, `asset_name`, `overwrite`), `modify` (`target` path/guid dict, `dry_run`); `patches` = `{propertyPath, op: set|array_resize, value}`, object refs via `"ref": {"guid":...}`.

## Asset Generation Tools

Group `asset_gen`. Keys are entered in the editor (Generative tab), never cross the bridge; `list_providers` shows configured ones. Async: `generate`/`import` → `job_id`, `status` → progress then `assetPath`, `cancel` stops.

- `generate_image` (fal/OpenRouter → texture/sprite): `provider`, `mode` text/image, `prompt` or `image_path`/`image_url`, `model`, `width`, `height`, `transparent`, `name`, `output_folder`; `remove_background` unsupported yet. Also `list_models`/`refresh_models`.
- `generate_model` (Tripo/Meshy/fal; fal = GLB; same actions as `generate_image`): `format` glb/fbx/obj/usdz, `target_size` meters, `texture`, `tier`, `model`.
- `generate_audio` (fal; same actions): `prompt`, `model`, `duration` (clamped per model).
- `import_model` (Sketchfab): `search`, `preview` (license/faces/thumbnails), `import` (`uid`, `target_size`).
- `import_model_file(source_path, animation_type, target_size)`: on-disk fbx/obj/glb/gltf/zip, no action/key; rigged FBX/OBJ needs `generic`/`humanoid` or no clips; glTF needs glTFast.
- `blender_bridge`: running Blender + BlenderMCP addon (default `127.0.0.1:9876`); `status`, `scene_info`, `object_info`, `screenshot`, `run_python`, `import_model` (`object_names`, glb, `position`, `target_size`), `compare_screenshot`, `setup_bloom`, `check_updates`, `sync_addon`.

## Detail Files

Open with `muse.read` for exact payloads:

- `~/workspace/custom-skills/unity-mcp-orchestrator/references/tools-core.md` — project info; infrastructure, scene, GameObject, script, asset/prefab examples.
- `~/workspace/custom-skills/unity-mcp-orchestrator/references/tools-visual-editor.md` — material/UI/editor/build/testing/search/custom examples.
- `~/workspace/custom-skills/unity-mcp-orchestrator/references/tools-camera-graphics-packages.md` — camera/graphics/packages tables and examples.
- `~/workspace/custom-skills/unity-mcp-orchestrator/references/tools-physics-probuilder-profiler.md` — physics parameter table, ProBuilder/profiler examples.
- `~/workspace/custom-skills/unity-mcp-orchestrator/references/tools-docs-animation-generation.md` — docs, animation, sprite, VFX, scripting, generation examples.
