# Sample projects: where each rule is shown

Four Qt 6 Widgets apps (C++20, Qt 6.8+) built with this skill. Each one
builds, passes its tests and passes a headless smoke run. Find the rule
below, then read only the file it names. Don't clone a whole sample just
to read one pattern.

## Getting a file

1. Local copy first: `~/dev/<repo>/<path>`. It may be newer than the tag;
   either is fine to copy from.
2. Otherwise fetch one file at the tagged version:
   `gh api -H 'Accept: application/vnd.github.raw' 'repos/glaciyan/<repo>/contents/<path>?ref=skill-2026-11-19'`
3. To build and run a sample:
   `git clone --depth 1 --branch skill-2026-11-19 git@github.com:glaciyan/<repo>.git`

The repos are private, so steps 2 and 3 need `gh`/ssh access as glaciyan.
Without access, the tables still name the pattern, the file and the
function; write it from the rule.

| Repo | App | Shows most clearly |
|---|---|---|
| `plain-native-ui-sample` | Waypoints: list-and-form document editor | model/view, undo, commands, save gate, window state, smoke run |
| `plain-paint` | raster paint | open edits, pixel undo, region change signal, content-sized canvas, zoom coordinator |
| `plain-mapedit` | brush map editor, 2D views + 3D | several views on one model, inspector, rubber band, lossy load, QRhiWidget + fallback |
| `plain-meshview` | real-time viewer with terrain and physics | frame clock + watchdog, culling as pure functions, instancing, console, profiler, third-party engine |

All four share the same layout: `src/core/` (logic, no Qt Widgets),
`src/app/` (`main.cpp` with the diagnostic flags, `MainWindow`, models,
views) and `tests/`. Each `CMakeLists.txt` registers the smoke run as a
ctest.

## plain-native-ui-sample

| Rule | Where | Test |
|---|---|---|
| Logic module without UI code | `CMakeLists.txt` (`src/core` links Qt Core only) | the build |
| One owner; views only request changes | `src/app/PointsModel.h`: public `request*()`, private `apply*()` | compiler |
| The command is the change; undo records nothing new | `src/app/PointsModel.cpp` (command classes) | `tests/test_model.cpp` `addUndoRedo` |
| A request that changes nothing is a no-op | `PointsModel::requestEdit` | `test_model` `unchangedEditIsANoOp`, `editThroughSetData` |
| A drag is one undo step (merging commands) | `PointsModel.cpp` `EditCommand::mergeWith`; `src/app/Canvas.cpp` `mousePressEvent` | `test_model` `oneDragIsOneUndoStep`; `tests/test_mainwindow.cpp` `dragOnCanvasMovesPointAsOneUndoStep` |
| Precise notifications; reset on whole-data load | `PointsModel.cpp` `apply*()`, `load` | `QAbstractItemModelTester` in every `test_model` test |
| Stable item IDs | `src/core/Document.h` `WaypointId`, used by all commands | `test_model` `removeSeveralAndUndoRestoresOrder` |
| Shared selection model | `src/app/MainWindow.cpp` `createWidgets` | `test_mainwindow` `canvasAndTableShareTheSelection` |
| One command object per command | `MainWindow.cpp` `createActions` | by construction |
| One function sets enabled states | `MainWindow.cpp` `updateActions` | `test_mainwindow` `commandStatesFollowTheDocument` |
| Handlers check their preconditions | `MainWindow.cpp` `deleteSelected` | `test_mainwindow` `deleteHandlerChecksItsPrecondition` |
| Plain keys only on the owning view | `MainWindow.cpp` `createActions` (Insert, Delete) | `test_mainwindow` `deleteKeyInsideCellEditorEditsText` |
| Theme icons asked for at run time, text otherwise | `MainWindow.cpp` `themeIcon()` | screenshots |
| Failures reported in a dialog | `MainWindow.cpp` `loadPath`, `saveToPath` | `tests/test_core.cpp` `failedSave…`, `failedLoad…`, `badJson…` |
| One save gate for every discard path | `MainWindow.cpp` `maybeSave` (New, Open, drop, close, Quit) | by reading (modal) |
| Atomic save with the toolkit's writer | `src/core/DocumentFile.cpp` `saveDocument` (`QSaveFile`) | `test_core` `failedSaveReportsErrorAndLeavesNothing` |
| Unsaved marker follows the undo history | `MainWindow.cpp` `updateActions` + `QUndoStack` clean state | `test_model` `savedPointFollowsUndoHistory` |
| Window state via toolkit calls, versioned | `MainWindow.cpp` `restoreWindowState`, `saveWindowState`, `kLayoutVersion` | smoke run |
| Panel IDs, View menu, Reset Layout | `MainWindow.cpp` `createWidgets`, `createMenus`, `resetLayout` | `test_mainwindow` `panelsHaveIdsAndCanBeRestored` |
| Size hints from font metrics | `Canvas.cpp` `sizeHint`, `minimumSizeHint`, `pointRadius` | `test_mainwindow` `canvasHasAUsableSizeWithoutFixedPixels` |
| Palette colors at paint time, one mapping | `src/app/CanvasStyle.cpp` `canvasStyle()`, called in `Canvas::paintEvent` | `test_model` `canvasColorsReadableInLightAndDark` |
| Not color alone | `Canvas::paintEvent` (selected point larger and outlined) | screenshots |
| Coordinate math in pure functions | `src/core/ViewTransform.cpp` | `test_core` transform and hit-test tests |
| Smoke run with throwaway settings | `src/app/main.cpp` `--smoke-test`; `smoke` test in `CMakeLists.txt` | ctest |
| Headless-platform warnings marked, not hidden | `main.cpp` `kHeadlessPlatformMessages` | smoke run output |

Not shown: background work, recent files.

## plain-paint

| Rule | Where | Test |
|---|---|---|
| Logic module may link Qt Gui (images, painter), never Qt Widgets | `CMakeLists.txt`; `src/core/Raster.cpp`, `ViewGeometry.cpp`, `ImageFile.cpp` | the build |
| Open edit: begin, apply, revert, commit or cancel | `src/app/ImageDocument.h/.cpp` | `tests/test_document.cpp` |
| No preview copy: revert and redraw in the real data | `src/app/Canvas.cpp` `drawTo` | `tests/test_mainwindow.cpp` `shapeDragKeepsOnlyTheFinalShape` |
| Commands blocked while an edit is open; own undo/redo actions | `src/app/MainWindow.cpp` `updateActions` | `test_mainwindow` `commandsAreBlockedWhileTheMouseIsDown` |
| Tool fixed at mouse-down; Escape cancels; lost release closed at next press | `Canvas.cpp` mouse handlers | `test_mainwindow` `lostReleaseDoesNotBreakTheNextStroke`, `escapeCancelsTheStroke` |
| Bulk undo stores only the changed region; history limit | `ImageDocument.cpp` `RegionCommand` | `test_document` `undoStepsStoreOnlyTheChangedRegionAndAreBounded` |
| Change signal carries the region; mirror test | `ImageDocument::changed` | `test_document` `changeSignalCoversEveryChangedPixel` |
| Content-sized canvas in a stock scroll area | `Canvas.cpp` `fitToImage`; `MainWindow.cpp` `createWidgets` | — |
| Zoom coordinator: size, then scroll, then status | `MainWindow.cpp` `setZoom` | `test_mainwindow` `zoomKeepsTheViewCenter` |
| Tool settings in their own state object | `src/app/ToolSettings.h/.cpp` | — |
| User content not themed; data swatch is content | `Canvas::paintEvent`; `MainWindow.cpp` `refreshToolWidgets` | screenshots |
| Icons for a tool group only if every tool has one | `MainWindow.cpp` `createActions` | screenshots |
| Accidental input: click without drag still draws | `src/core/Raster.cpp` `drawShape` | `tests/test_core.cpp` `degenerateShapesStillDrawSomething` |
| Fixed short toolbar text for changing menu text | `MainWindow.cpp` `updateActions` (`setIconText`) | headless screenshot |
| Screenshot only once the window is active | `src/app/main.cpp` (`isActiveWindow`) | — |

## plain-mapedit

| Rule | Where | Test |
|---|---|---|
| Several views on one model and one selection model | `src/app/BrushModel.cpp`, `PlaneView.cpp`, `MainWindow.cpp` | `tests/test_model.cpp`, `tests/test_mainwindow.cpp` |
| Inspector: one refresh with blocked signals, one request per field | `src/app/InspectorPanel.cpp` | `test_mainwindow` `inspectorEditsTheCurrentBrushOnly` |
| Move/resize as merged commands (no open edit needed) | `src/app/PlaneView.cpp` `mouseMoveEvent` | `test_model` `undoInTheMiddleOfADragStaysConsistent` |
| Rubber band is view state; one command on release | `PlaneView.cpp` | `test_mainwindow` `accidentalInputCreatesNothing` |
| Lossy load opens as an untitled copy, with a warning | `MainWindow.cpp` `loadPath` | `test_mainwindow` `aFileWithMoreThanBoxesOpensAsAnUntitledCopy` |
| Testing a message box with a timer | same test | — |
| Plural text as two strings | `MainWindow.cpp` `updateStatus` | — |
| Narrow side-panel list: summary columns, elide, width from font | `MainWindow.cpp` `createWidgets` (`setTextElideMode`, `resizeDocks`) | — |
| Diagnostic run clears throwaway settings first | `src/app/main.cpp` (`QSettings().clear()`) | — |
| Test inputs away from rounding halves | `tests/test_mainwindow.cpp` | — |
| Palette-based view colors, one mapping | `src/app/ViewStyle.cpp` | — |
| QRhiWidget: GuiPrivate + ShaderTools, GLSL targets, clip space | `CMakeLists.txt`; `src/app/Viewport3D.cpp` (`clipSpaceCorrMatrix`, `setSampleCount`); `shaders/` | — |
| Shadow map pass + soft lookup + outlines in fragment shader | `Viewport3D.cpp`; `shaders/shadow.*`, `shaders/scene.*` | by eye |
| No GPU: message in place, app keeps working | `MainWindow.cpp` `show3DUnavailable` (`QStackedWidget`) | `test_mainwindow` `windowWorksWithoutA3DDevice` |
| Mesh, camera and sun matrices as tested pure functions | `src/app/Scene3D.cpp` | `test_model` `meshHasSixOutlinedFacesPerBrush`, `cameraLooksAtItsTargetWithZUp`, `sunSeesTheWholeMap` |
| 2D view math, picking and handles in pure functions | `src/core/OrthoView.cpp` | `tests/test_core.cpp` |

## plain-meshview

Read in this order: `src/app/Scene.h`, `src/core/Culling.h`,
`src/app/Viewport.h` (its header comment explains how a frame stays
cheap), then `shaders/`. Ignore `src/voxphys*`, `src/voxquery` and
`tools/`: that is a later physics experiment, not part of the sample.

| Rule | Where | Test |
|---|---|---|
| Three layers; physics header shows no engine types | `src/core/`, `src/physics/PhysicsWorld.h`, `src/app/Scene.h` | `tests/test_physics.cpp` |
| Frame clock + watchdog | `src/app/MainWindow.cpp` constructor (`frameSubmitted` → `tick`, `QTimer`) | smoke run and `tests/test_app.cpp` (offscreen: no GPU, so only the watchdog ticks) |
| No GPU: message in place | `MainWindow.cpp` `show3DUnavailable` (`QStackedWidget`) | smoke run |
| Fixed 1/60 s steps, leftover carried, capped | `PhysicsWorld.h/.cpp` | `test_physics` `stepsAreFixedAndCapped` |
| Default build type RelWithDebInfo | `CMakeLists.txt` | — |
| Third-party engine pinned to a tag | `CMakeLists.txt` (`FetchContent`, `GIT_TAG v0.1.0`) | — |
| Coordinate conventions proven by a test | `PhysicsWorld.cpp` | `test_physics` `groundIsWhereTheHeightGridSaysItIs` |
| Camera keys: key set, no auto-repeat, cleared on focus out | `src/app/Viewport.cpp` key handlers, `focusOutEvent` | — |
| What to draw decided in pure functions returning draw lists | `src/core/Culling.h/.cpp` (`selectChunks`, `selectTrees`, `selectGrassTiles`, `terrainLod`) | `tests/test_core.cpp` `frustumKeepsWhatIsInView`, `chunkSelectionDropsWhatIsBehind`, `treeRunsJoinNeighbouringChunks` |
| Terrain: one shared grid, height texture, LOD index ranges, skirts | `src/core/Terrain.cpp`; `shaders/terrain.vert` | `test_core` `terrainGridLevelsAndSkirts` |
| Instanced trees, grass patch in random order | `Viewport.cpp`; `shaders/instanced.vert`, `shaders/grass.vert` | `test_core` `grassTileBladesStayInTheTile` |
| Shadow box moved in whole texels | `Culling.cpp` `shadowViewProjection` | `test_core` `shadowViewCoversTheSurroundingsAndMovesInTexels` |
| GPU structs size-asserted | `src/core/Mesh.h`, `src/core/Terrain.h` (`static_assert`) | the build |
| Draw calls counted in one helper | `Viewport.cpp` (`drawCalls`, profiler count) | — |
| Ask the device for sample counts | `Viewport.cpp` (`supportedSampleCounts`) | — |
| Repeat variable for headroom; "less or equal" depth | `src/app/Scene.cpp` `r_repeat`; `Viewport.cpp` | — |
| Benchmark command | `Scene.cpp` `timedemo` | `test_app` `cameraStaysOnTheLandAndTheDemoReports` |
| Profiler: scoped timers, smoothing, frame ring | `src/core/Profiler.h/.cpp` | `test_core` `profilerSumsSmoothsAndKeepsHistory` |
| Console as the single command path; `--exec` | `src/core/Console.h/.cpp`; `main.cpp` (`execOption`) | `test_core` `consoleVariables`, `consoleCommands` |
| Console input history | `src/app/Panels.cpp` | `test_app` `consolePanelRunsLinesAndRemembersThem` |
| Checkable menu entries bound to variables | `MainWindow.cpp` (`triggered` → console line, `updateActions`) | `test_app` `menuTogglesMirrorVariables` |
| Quality presets are variable tables | `Scene.cpp` | `test_app` `qualityPresetsAreJustVariables` |
| Text over the 3D picture | `src/app/Overlay.cpp` (`WA_TransparentForMouseEvents`) | `test_app` `physicsLabelsOnlyForBodiesInView` |
| Background work with a watcher, one job at a time | `Scene.cpp` (voxelize) | `test_app` `voxelizeRunsInTheBackgroundAndReplacesTheDisplay` |
| Move the grid, not the tolerance | `src/core/Voxelizer.cpp` | `test_core` `voxelizedCubeIsAShellOrABlock` |
| Smoke run, throwaway settings, headless warnings | `src/app/main.cpp` (`setTestModeEnabled`, `kHeadlessPlatformMessages`) | ctest |
