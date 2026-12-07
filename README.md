# Standalone Path Editor

Open `Path_Editor.html` directly in a current browser supporting WebGL2 and native popovers (current Chrome, Edge, Firefox or Safari). No server, installation or internet connection is required. The original combined app is independent of this folder.

## User manual

See [the Visual User Manual](Path_Editor_Pro_Visual_User_Manual.pdf) (Edition 1.0, about 97 pages) for a picture-first guide: 129 numbered figures with annotated screenshots, workflow diagrams, a 10-step quick start, an eight-stage illustrated tutorial, menu and shortcut references, and troubleshooting flowcharts. Its final page lists the technology stack. All screenshots come from an isolated synthetic curved-panel demonstration; no production project is shown. 

## Video tutorial

The [detailed live tutorial](Video%20Tutorial/Robot_Path_Editor_Pro_Detailed_Live_Tutorial.mp4) is a 31 min 40 s, 24-part, full-screen capture of the real editor with captions, highlights and background music (no voiceover). It covers every menu, tool, dialog and panel, from the interface, 3D view, instruction editing and path tools through CAD snapping, code, validation, simulation, recipes, the Robot lab, custom tools, checkpoints and checked export. Nothing is saved or exported in the video.

## Editing and navigation

- Search the active path's instructions or filter by move type, I/O, waits, comments, raw code or validation issues. Original instruction numbers are retained.
- Selecting a table row selects the same target in the viewport. Selecting a filtered-out target in the viewport reveals it by clearing the filter. **Reveal selection** clears filters manually.
- Double-click a cell to edit it. Use Ctrl/Shift-click for selection, Up/Down in the table for keyboard navigation, and Ctrl+Z/Ctrl+Y for undo/redo.
- Click or keyboard-activate a validation message to reveal its path, instruction, inspector and viewport target. Instruction numbers are marked red/amber for errors/warnings.
- Open **Panels** beside the save status to toggle **Station**, **Inspector** and **Dock**, reset the layout or reopen the guide. Drag splitters to resize; saved dimensions and visibility preferences are retained.
- The main toolbar keeps file actions, undo/redo, transform tools and validation visible. **Edit** contains copy/paste/delete; **Insert** contains L/J/C moves, spray and I/O. **Station** in the header holds controller/reach choices, station setup and settings. The project name remains editable in the header.
- **Camera** in the viewport contains orientation and projection controls; **Fit** stays visible. **Display** groups grid/labels/frames/arrows/reach, path/CAD colours, visibility, view presets and path statistics.
- Playback keeps previous/play/next, scrubbing and time visible. Its settings button contains stop/reset, loop, speed and simulation details. Existing keyboard shortcuts are unchanged.
- Switching the active path stops the previous path's playback. Rapid pause/resume does not create multiple playback loops.
- Path/group editing locks protect insertion, deletion, reordering, direct target edits, jogging, gizmos and applying source code. Unlock a path before changing it; target-level locks specifically protect gizmos/path tools.
- Grouped controls use native buttons and popovers: Enter/Space opens them, Tab navigates, and Escape or an outside click dismisses them. Escape closes an open popover before affecting selection or an operation preview.
- The bottom-right footer attribution is decoded locally from Base64. It does not change project data or exported robot programs; encoding is not tamper protection.

## Engineering workbench

The same toolbar groups offline workbench tools: **Process** contains Raster, Recipes, Timeline, Surface maps and Surface strategies; **Robot lab** stays directly accessible; **Project** contains Checkpoints and Project bundle. **Commands** in the header (Ctrl+K) searches all major actions. Robot-check status remains visible beside the save status. Nothing is sent to a server.

### Productivity and presentation

- The graphite/cyan theme reserves amber/red for diagnostics. Target labels default to selection/hover; inactive path names no longer blanket the viewport. **Paths** switches between all, faded inactive (not pickable) and isolated active paths.
- Search paths/groups in the station tree. Tick path checkboxes, then **Group selected paths**; group headers collapse and toggle visibility/edit locks for all members. Blank group names ungroup paths.
- **Preview changes** runs path tools against an independent project copy. Cyan ghosts, changed/added/removed instruction counts and maximum world-TCP displacement appear before **Apply changes**. Cancel/Escape does not edit the project; Apply is undoable. Changed project/CAD data invalidates the preview. Pending previews also appear in the command palette.
- **Ctrl+K** opens a searchable, keyboard-operated command palette. **View presets** saves named camera/layout combinations locally.
- Instruction IDs and headers stay pinned; position/speed/angle units are shown. Paths above 500 instructions use a bounded, scrolling row window; search, original indices, selection reveal and editing still operate on the complete path.
- Jog/tool-CAD inspector sections appear when targets are selected instead of occupying the empty inspector.

### Process planning and analysis

- **Recipes** stores reusable project-local tool, speed, stand-off, footprint, overlap and process-output settings. Preview before applying to the active path. Spray trigger sequences are retained; CAD projection must succeed before positions are applied. Without CAD, desired stand-off is stored but positions are not adjusted.
- **Timeline** displays motion, process signals and waits, jumps to events, and sets a playback loop. Trailing waits and paint-on stationary dwells are included in playback and material estimates. Dense tracks cluster markers into at most 1,000 time bins per lane; the paged event list retains all instructions.
- Time is nominal distance/speed plus waits, **not controller cycle time**: acceleration, blending, robot dynamics and controller scheduling are absent. Flow integration assumes the configured output is **mL/min**; unmetered spray is explicitly excluded. Calibrate process units, transfer efficiency and material behaviour separately.
- **Surface maps** samples tool +Z rays against visible CAD for stand-off/incidence and approximate circular-footprint coverage/relative dwell exposure, including known stationary spray. Initial waits before the first known TCP have no located surface exposure. Maps are invalidated by project/CAD changes.
- Coverage is a **sampled centroid approximation**, not a whole-part coverage guarantee or calibrated film thickness. It omits back-face sidedness, footprint-sample occlusion, transfer physics and small features between samples. Blue/cyan/amber mark untouched/lower/higher exposure, not safety.
- **Surface strategies** projects raster/contour strokes onto CAD inside a world-plane boundary, with excluded polygons. Use selected targets as a boundary, or enter `[[u,v], ...]`; planes map to XY, XZ or YZ coordinates. Exclusions split strokes even when narrower than the sample step; CAD misses also break strokes. Approach/retract connectors need inspection.
- Base pass spacing is footprint width times `(1 - overlap/100)`. Optional adaptive spacing samples nine surface normals per row and reduces projected spacing for cross-pass slope, down to 10% of the base spacing. This is a geometric heuristic, not automatic feature recognition or a coverage guarantee.
- Generation parameters stay on the path; reopen **Surface strategies** on that path to preview regeneration. No automatic collision-avoiding planner is supplied.
- Long analyses yield to the browser. Closing the surface dialog cancels its pending run; Robot lab provides cancellation. Edits invalidate in-flight results. Limits are 20,000 strategy samples, 4,000 spray/dwell samples, 1,200 sampled triangle centroids (approximately), and 2,000 robot poses. Increase spacing/period or narrow the path if a limit is reported.

### Nominal robot simulation

**Robot lab** imports an expanded URDF or `RPE-Robot-1` JSON serial chain, provides articulated skeleton visualization/joint jogging, selected-TCP inverse kinematics, and sampled path diagnostics.

- Forward/inverse kinematics use the station base and each target's tool/work-object transforms. Numerical IK is joint-limited and seed-dependent; **non-convergence is not proof of unreachability**. Stored joint seeds are not vendor configuration bits.
- URDF positions/prismatic limits/velocities convert metres to mm; rotations remain radians internally. Origins follow URDF RPY conventions. Select the intended zero-tool/end flange reference, consistent with editor tool data; do not apply a TCP offset twice.
- Serial fixed/revolute/prismatic chains are supported, including a prismatic external rail. Branches require an explicit tip link. Xacro, entities/DTD, mimic/floating/planar joints and continuous joints without explicit limits are rejected rather than silently approximated. Expand Xacro outside the editor before importing.
- Custom JSON has `format: "RPE-Robot-1"`, `name`, and `joints`. Each joint needs unique `name`, `type`, `xyz` (mm), `rpy` (radians), and nonzero `axis`; moving joints also require finite `lower`, `upper`, and positive `velocity` (rad/s or mm/s). Optional `spheres` contain `{link, center, radius}` in link-local mm; `link: -1` means root. `collisionComplete` and descriptive `warnings` record source limitations.
- Diagnostics include joint limits, normalized Jacobian rank/conditioning, estimated joint speeds and conservative collision-bound overlaps. Translation is scaled by 100 mm for conditioning; warnings use minimum singular value below 0.01 or condition above 1,000. These thresholds are engineering indicators, not safety limits.
- Every target is checked, including distinct orientations at identical timestamps, plus intermediate time samples. Joint moves use sampled Cartesian interpolation, **not the target controller's joint planner**. The arm displays the nearest current solved sample; unsolved/stale playback is labelled as the stored seed, not a solved robot pose.
- URDF spheres/boxes/cylinders become conservative enclosing spheres. Mesh collision/visual geometry is not imported. Bounds are tested against non-adjacent links and the loaded CAD world AABB. Overlaps mean **potential** collision, not exact contact. Missing geometry is explicitly not evaluated.
- Tool/hoses, other fixtures/robots, continuous swept motion, calibration, acceleration, dynamic positioner coordination, multi-robot scheduling and controller-certified execution are **not implemented/evaluated**. A zero-warning result is never a robot-safety certificate.
- Checked export displays missing/stale/partial robot checks, controller-validation limitations and existing sampled failures. Current IK non-convergences block robot-code export; approximate bounding overlaps remain warnings for inspection. Checks cover the active path, not every path in a multi-path export.

#### Importing robot models

No robot models are bundled. Robot lab imports expanded URDF files or `RPE-Robot-1` JSON serial chains. Obtain models from a source you are authorized to use, check each file's licence and limitations, and verify joint order, units, limits, reference frames and calibration against the installed robot. Importing a model does not change the reach-envelope preset or controller selection.

Other researched sources are [Universal Robots' official descriptions](https://github.com/UniversalRobots/Universal_Robots_ROS2_Description), [ROS-Industrial ABB](https://github.com/ros-industrial/abb) and [universal_robot](https://github.com/ros-industrial/universal_robot). Licences vary by file; some UR meshes have special graphical-documentation terms. Do not assume a public repository grants unrestricted mesh redistribution. Online source links are optional; runtime imports and all calculations stay offline.

### Portable projects and revisions

- **Project bundle** downloads/opens `.rpebundle` JSON envelopes containing the project, model/recipes, current CAD/tool meshes and transforms. Stored Float32 mesh positions use little-endian base64; normals/BVHs are rebuilt on import. Existing decimation is preserved.
- Imports stage/validate records, finite coordinates, unit quaternions, references, transforms and asset sizes before confirmation/replacement. A rejected bundle does not replace the live project. Opening a bundle replaces project/undo history/assets; make a backup first.
- Bundle limits: 200 MB file, 1.5 million triangles per mesh, 3 million combined triangles, 100 tool assets and 100,000 project instructions. Bundles do not contain browser preferences/checkpoints or unapplied code.
- **Checkpoints** persists up to 40 named project-only revisions in browser IndexedDB, with comparison, previewed/undoable restore and explicit deletion. They exclude meshes and do not replace file backups. Storage failure is reported; private browsing/file-origin policies may prevent persistence. Compare reports stored-coordinate displacement; operation previews report world-TCP displacement.

## Save and recovery

- The workspace bar distinguishes pending autosave, timestamped autosave, JSON download requests, out-of-date JSON and unapplied code edits.
- Autosave runs after edits and flushes on hiding/leaving the page. A valid last session is restored automatically, including intentionally empty projects. **File > Restore autosave** explicitly restores the latest recovery copy.
- Autosave and view/layout preferences use standalone `rpe3.editor.*` storage keys. Existing legacy autosaves/preferences can be read without modifying the combined application's storage.
- Browser storage is not a permanent file backup. **Save project** downloads JSON; the app can confirm the request, not that the browser wrote the file. Browser storage failures are reported. Unreadable recovery data is not overwritten without explicit confirmation; download it through the recovery dialog if needed.
- CAD meshes, custom tool CAD and unapplied code-pane edits are not included in JSON/autosave. Use **Project bundle** for meshes, or reimport CAD after recovery. Robot descriptions, recipes and strategy parameters are project data and are included in JSON/autosave. Apply code-pane edits to the project before saving/exporting them. Leaving with unapplied code or failed autosave requests the browser's unsaved-changes warning.
- Unapplied source text survives dock-tab changes. Apply it or explicitly confirm **Regenerate** before changing its format/scope. Applying code is blocked if the project or active-path scope has changed since generation; copy your edits before regenerating against the new project.
- Project JSON/recovery is structurally checked before replacement, including finite poses, usable frames and unique IDs. Missing nested defaults are restored; a valid empty project receives an empty path. Invalid recovery data remains protected from overwrite.
- CSV import preserves quoted multiline fields and per-path spray states, including interleaved path records. Coordinates must be finite; supplied quaternions must be complete/nonzero, speeds positive and zones non-negative. RAPID declarations retain distinct external-axis data and the precision actually emitted.
- CAD loading accepts indented/tab-separated OBJ records and inline comments. Invalid face references and non-finite/Float32-overflow mesh coordinates are rejected before replacing the scene; failed opens report an error rather than leaving a permanent loading status.

## Guide and checked export

The first-run **Quick tour** prompt starts a six-step walkthrough. Reopen it with **Panels > Guide** or **Help > Getting started**.

**Export** and **Program code > Copy / checked export** share a controller-specific preview and preflight:

- Invalid motion data, missing tool/frame data, malformed arcs, invalid I/O and out-of-envelope targets block controller export.
- Export reach checks run even when the editor's reach checkbox is off. Active-path export checks only that path; JSON always includes the full project.
- Cross-controller approximations, generic DURR/KRL output, raw instructions, estimated joint percentages and required FANUC controller tool/frame setup are flagged.
- FANUC/DURR I/O requires explicit positive channel numbers; symbolic signal names are not silently guessed.
- Review the preview and acknowledge the limitations before copying/downloading controller code. Changing format, scope, name or project data invalidates the acknowledgement. Errors clear stale output and disable both actions. CSV/JSON remain available as non-executable data exports.

Data preflight and optional Robot lab diagnostics have different scopes. Neither constitutes complete controller-syntax validation, exact collision checking or safety certification. Confirm calibration, signal assignments and programs in the vendor simulator before any robot use.

## Regression checks

The focused browser suites are `tests/editor.tests.js` and `tests/engineering.tests.js`. On the standalone page, load them sequentially in browser developer tools, then run:

```js
for (const name of ['editor', 'engineering']) {
  const script = document.createElement('script');
  script.src = new URL(`tests/${name}.tests.js`, location.href).href;
  await new Promise((resolve, reject) => {
    script.onload = resolve;
    script.onerror = reject;
    document.head.append(script);
  });
}
await runEditorTests();
await runEngineeringTests();
```

The suites use in-memory localStorage and intercepted downloads, restoring the original project/view. Engineering tests also verify original project/storage equality, numerical FK/IK/Jacobian/conditioning, URDF rejection/units, known-plane coverage/dwells, thin exclusion clipping, adaptive passes, preview/undo/staleness, bundle roundtrip/corruption, cancellation and virtualized selection. The checkpoint test creates and removes only its own uniquely identified temporary IndexedDB record. Expected quota, corrupt-data, generation and invalid-CAD errors are deliberately logged by negative tests; these are handled failures, not uncaught runtime errors.
