---
name: "plain-native-ui"
description: "Use when building desktop (especially Linux and Windows) or web app UIs, to keep them plain and functional, built from native platform controls with no custom design."
disable-model-invocation: true
---

# Plain Native UI

Function over form, always. Do not apply design or frontend-design skills to an app UI built under this skill.

Choose the toolkit before writing code (see Desktop and Complex apps) and stay with it.

Working examples of everything below are listed under Starting points at the end. Copy from the closest one instead of starting empty.

## Correct by construction

Write the UI so that reading the code is enough to know the layout and wiring work.

- Use the toolkit's documented, conventional patterns only. No clever tricks or undocumented behavior.
- Use automatic layout containers. No absolute positioning, hard-coded pixel sizes or manual coordinate math in layouts. Where a size is needed (a custom-drawn widget, a sensible initial dialog size), implement the toolkit's size hint and derive it from font metrics.
- A widget that shows content at a zoom level (image, page, map) is the exception: its size is the content size times the zoom, and a stock scroll area around it does the scrolling and centering (the pattern of Qt's Image Viewer example).
- Windows must resize cleanly with no overlap or clipping.
- Build each window in one place, in on-screen order where dependencies allow, with no more nesting than the layout needs.
- One command object per command (QAction, GAction, ICommand), wired to one named handler. Menu, toolbar and shortcut all use that same object.

## Verify what code cannot prove

- Smoke run: after building, start the app once headless (offscreen/virtual display). Give the app a flag that makes it run a few commands and quit by itself, and switch it to a throwaway settings location (Qt: QStandardPaths::setTestModeEnabled) so it never reads or writes the user's real settings. The run fails if the app logged a warning.
- A warning that comes from the app's own code is a bug: fix the cause. A warning that the headless platform prints about itself (Qt offscreen: "This plugin does not support propagateSizeHints()", no GPU, no accessibility bus) is still printed, marked as such and not counted; list those by exact text in one place. Never silence warnings, and never remove a feature to make one go away.
- Custom-drawn areas and custom colors cannot be judged from code. Look at them once, in light and in dark mode, with something selected (a headless screenshot is enough). A headless platform has no theme, so the screenshot flag may stand in a dark palette; that palette never ships as the app's look.
- A stock-widget layout needs no screenshot, but check the first screenshot you do take for clipped columns or labels at the default window size. Take one without an icon theme (headless) and one with the desktop's: toolbars show text in the first and icons in the second, and only the text one shows cut-off labels.
- Take the screenshot only once the window is active; before that the theme draws its inactive look.
- A diagnostic run clears its throwaway settings first. Otherwise a window layout saved by an earlier build decides what the picture shows.
- A widget grab on the real desktop can draw the style's own header area (menu bar and top toolbar under KDE Breeze) wrongly although the screen is fine. If only that area looks wrong, capture another app the same way before changing code; judge it on the real screen.
- A message box can be tested: start a timer that closes the active modal widget, then call the code that shows it.
- In tests, pick input values well away from rounding halves (a drag to 40 on a 16 grid can land either side).
- When a test fails, find out which side is wrong before changing code. Several failures in these projects were the test: an expectation on a rounding half, a threshold that let a zero-area triangle through. Print the failing case; do not flip the code until it passes.
- Never configure the build with empty placeholder source files and fill them in later: Qt's moc keeps its scan of the placeholders, and linking then fails with "undefined reference to vtable". If it happens, delete the build's `*_autogen` folders and configure again.
- Test the inputs a user produces by accident: a click without a drag, a drag that ends outside the widget, a zero-size shape, an action that changes nothing, a key pressed while the mouse button is down, a mouse release that never arrives.
- Test the logic module and any custom item model without the UI. Run the toolkit's model checker (QAbstractItemModelTester) over every custom model in the tests.

## Desktop (primary: Linux and Windows)

- Use only the platform's native toolkit and stock widgets: GTK or Qt on Linux, WinUI/WPF/WinForms (or Qt) on Windows. An app for both platforms uses Qt.
- Inherit the system theme, fonts, icons and dark mode, and use the system colors by default.
- No custom styling: no custom stylesheets, themes, fonts, icons, animations or owner-drawn controls.
- Follow the platform's standard conventions: native menus, dialogs, file pickers, toolbars, shortcuts and window chrome.
- Layout only as much as usability needs, using the toolkit's standard layout containers and default spacing.

### Commands

- Disable commands that don't apply right now; don't hide them. One function sets the enabled state of every command, and it runs after every change that can affect it (selection, document, undo state, model reset).
- A handler still checks its own preconditions and returns quietly if they don't hold. A disabled command can still be reached by a shortcut or from code.
- An operation that can fail at run time (file I/O, parsing, network) reports the failure in a standard message dialog that names what failed and why. Never fail silently.
- Text with a count uses two plain strings ("1 brush", "%1 brushes"). tr("%n brush(es)") shows "(es)" as written unless a translation file is loaded.
- Icons come from the system icon theme or the toolkit's standard icons. Whether an icon exists depends on the user's theme, so ask the toolkit at run time; a command without one shows its text. Never draw your own.
- Within one group of buttons (a tool palette) use icons only if every command in the group has one; otherwise all of them show text.
- A command whose menu text changes ("Undo Pen Stroke") gets a short fixed toolbar text (Qt: setIconText), or a text button is cut off.
- A set of exclusive choices (tools, modes) is one checkable command each in an exclusive group (QActionGroup). Connect to the group's user-only signal (triggered), not to toggled.
- Use the platform's standard shortcuts (New, Open, Save, Undo, Zoom…). Give Zoom In both Ctrl++ and Ctrl+=; on many keyboard layouts plus needs Shift. Only shortcuts with a modifier may be bound for the whole window. Plain keys (Delete, Backspace, Enter, Escape, Space, Insert, arrows, Home/End, letters) are bound only on the view that owns the command, so text fields and other controls keep them.

### Window state

- Remember window size and panel layout between runs with the toolkit's own save/restore calls (Qt: saveGeometry/restoreGeometry, saveState/restoreState with a version number) and the platform's settings store. Never store x/y/width/height yourself. Position is best effort; Wayland does not allow it.
- Every panel and toolbar has a stable identifier, an entry in a View menu to show it again, and the View menu has a Reset Layout command.

### Documents

- The title shows the file name and an unsaved-changes marker. The marker follows the undo history's saved point, not a separate flag.
- One gate function asks to save unsaved changes. Every path that discards the document goes through it: New, Open, recent files, a dropped file, closing the window, Quit. If the user cancels, or the save fails, or the save dialog is cancelled, the action is aborted.
- Save with the toolkit's atomic writer (QSaveFile, g_file_replace, File.Replace) and check its result. Don't hand-roll temp file + rename.
- If a file holds more than the app can represent, say what was left out and open it as an untitled copy, so a plain Save cannot overwrite the original with less.

### Colors and custom-drawn areas

- Custom colors are allowed when they add real usability (status, severity, categories, diffs, roles in a visualization). Apply them to content (text, indicators, drawn data), never to the chrome of stock widgets (button, panel or window backgrounds).
- Read colors from the widget's current palette at paint time, in one function that maps element type to style. Never cache colors at startup; the theme can change while the app runs.
- Use palette roles in their pairs (text on base, window text on window, highlighted text on highlight). A color you derive (a blend of two palette colors, a status hue) must stay readable on the background it is drawn on in light and dark.
- Never rely on color alone: tell elements apart by size, shape, fill or line width as well. Dashed lines are for a few elements only; they are slow in bulk.
- The user's content is not themed. A picture, a page or a color the user picked keeps its own colors in light and dark mode; only what surrounds it (backdrop, rulers, selection marks) comes from the palette.
- A swatch that shows a color from the data (current color, layer color, category) is content, not a hand-drawn icon: fill a pixmap at the style's icon size, outline it in the palette's text color, and make it again when the palette changes.

## Data and state

- Keep the app's logic in a separate module with no UI code, and test it there. "No UI code" means no widgets, windows or events; value types such as images, colors and a painter that draws into an image are fine. Enforce it in the build: the module does not link the widget library (Qt: it may link Qt Gui, never Qt Widgets).
- One owner per piece of state: a model object, never a view. Views show the model and request changes; they never change data directly.
- Every change to the user's data is an undo command. With an undo framework (QUndoStack) the command is the change: do and undo both call the model's private mutators, the mutators notify the views, and nothing else calls them. Undo and redo never record a new entry.
- A request that changes nothing is a no-op: no undo entry, no notification. This stops model-to-widget updates from looping back as edits.
- When code writes a model value into a widget, it must not count as a user edit: connect to user-only signals (textEdited, activated) or block the widget's signals while refreshing it.
- A form that edits the current item (an inspector) has one refresh function that fills every editor with signals blocked, and one handler per editor that requests that single field. Do not combine QDataWidgetMapper with submit-on-change: submit writes every mapped editor, so while the mapper is filling the form for a newly selected item, the first change signal writes the previous item's remaining values into the new one. Number editors report a value when it is complete (QSpinBox: setKeyboardTracking(false)), not per typed digit.
- A continuous edit (drag, slider, typing) is one undo step. If each step is a small complete change (moving an item), push commands that merge. If the edit must show live and is costly to redo step by step (a brush stroke, a dragged shape), the model offers an open edit instead: begin, apply (any number of times), revert, then commit or cancel. The data changes live inside the model, so the view needs no preview copy and what is on screen is exactly what commit keeps. Commit records one undo command; cancel restores the data.
- Something that does not exist in the data yet (the rubber band of a shape being dragged out) is state of the view that draws it; one command adds the real item on release, and Escape just drops the rubber band.
- While an edit is open, the data is in an in-between state. The function that sets command states disables everything that undoes, saves, replaces or closes the document until the edit ends, and the model itself refuses undo and redo. The undo framework's ready-made undo/redo actions do not know about open edits; make your own. Replacing the document cancels an open edit.
- The view that drives an open edit fixes the tool at mouse-down, connects each mouse position to the previous one (moves arrive far apart), cancels on Escape, and on the next mouse-down first closes an edit whose release never arrived.
- An undo step for bulk data (pixels, samples, large tables) stores only the part that changed, before and after, and the history has a limit.
- State that several views show (a selection) lives in a shared model (QItemSelectionModel), and all of them mirror it.
- Data that is not a list or tree (an image, a signal, a map) gets its own change signal that carries the changed region, and views repaint only that region. Test it with a mirror that copies only the reported regions and must end up equal to the data.
- For a single-item change, send the precise notification (inserted, removed, changed) so selection, scroll position and expansion survive. For replacing the whole data set (load, new, rerun), reset the model and restore the selection by stable ID.
- Give every item a stable ID. Commands and selections refer to items by ID, not by row.
- Views must not depend on the order in which they are updated: each one draws only from the model. If an order is truly needed (zoom: content size, then scroll position, then status), one coordinator function handles the change and updates them in that order.
- Tool and view settings shared by several widgets (current tool, color, line width) live in their own small state object, like document data.
- Work that can take longer than a moment runs off the UI thread and hands its result back through a queued signal. Worker code never touches widgets. The simple form: QtConcurrent::run on a copy of the input, a QFutureWatcher for the result, one job at a time, and wait for the job in the destructor and before the input is replaced.
- Where rounding would decide an outcome, move the grid, not the tolerance. A mesh whose faces lie exactly on voxel cell borders gave a different shell on every side until the grid was shifted by half a cell.

## Complex apps (editors, tools)

For an app beyond forms and lists (3D viewports, timelines, node graphs, think the Source 2 editor), use modern Qt 6 Widgets on both Linux and Windows from the start.

- Shell: QMainWindow, menus, toolbars and QDockWidget panels. Use a third-party docking library (KDDockWidgets, Qt Advanced Docking System) only when QDockWidget cannot do the layout, and check its license and whether it brings its own stylesheets first.
- Panels stay native and model/view: outliner as QTreeView, asset browser as QListView, inspector from a model and standard editors, undo with QUndoStack. Stock models (QStringListModel, QStandardItemModel) are fine for small static lists; a custom QAbstractItemModel goes through the model checker.
- A list in a side panel is narrow. Give it a few summary columns ("16, 32, 0", "64 × 64 × 128"), hide the per-field columns (the inspector edits those), turn word wrap off so long names are cut where you choose (setTextElideMode), and set the panel's starting width from font metrics (resizeDocks).
- 2D canvases (timeline, node graph, curve editor, plots): a QWidget painted with QPainter, or QGraphicsView when items need their own interaction. No GPU API for 2D.
- 3D viewports: prefer an existing renderer. Otherwise QRhiWidget (Qt 6.7+), with one graphics API for all widgets in a window. QWidget::createWindowContainer is a last resort; it breaks stacking, focus and docking.
- QRhiWidget in practice: link Qt GuiPrivate (QRhi headers) and ShaderTools; write shaders as Vulkan-style GLSL and compile them with qt_add_shaders, naming GLSL targets new enough for what the shader uses (`GLSL "330,300es"` for shadow samplers; the default targets are older and the build fails). Ask the QRhi about clip space (clipSpaceCorrMatrix, isYUpInNDC, isYUpInFramebuffer, isClipDepthZeroToOne) instead of assuming OpenGL conventions. Shadow mapping, multisampling (setSampleCount) and outlines computed in the fragment shader all work this way.
- A viewport that cannot get a GPU shows a message in its place and the rest of the app keeps working: put the viewport and a label in a QStackedWidget and switch on QRhiWidget::renderFailed. The headless platform has no GPU, so the smoke run and the window tests exercise exactly this path; list its two messages ("QRhiWidget: QRhi is not supported on this platform.", "QRhiWidget: No QRhi") with the headless-platform warnings.
- Because the 3D picture cannot be rendered headless, keep everything that can be wrong without a GPU out of the widget: mesh building, camera and light matrices are pure functions with tests (every corner of the scene inside the light's view volume, the camera target in the middle of the screen). Then look at the result once on a real session; QRhiWidget::grabFramebuffer saves it.
- Custom-drawn canvases are the only exception to the no-custom-drawing rule. Draw them only from the model, and keep coordinate math (zoom, pan, hit testing, time to pixel) in small pure functions in the logic module, with tests. Round down (floor), never truncate, so positions left of or above the origin map correctly, and step zoom through fixed levels so it cannot drift. Repaint only the exposed part of large content.
- Use Qt's built-in styles only (system or Fusion with the system palette). No custom stylesheets.

## Real-time 3D apps (viewers, engine-style tools)

For an app that redraws every frame: a mesh or map viewer, a simulation, a game-like tool. Everything above still applies; the panels, menus and dialogs stay stock widgets around one QRhiWidget.

### Structure

- Three layers. A logic module (geometry, culling, console, profiler; no widgets). One module per third-party engine (physics), whose header shows none of the engine's types. The app: one Scene object that owns all state, and views that read it.
- A frame clock drives the app: connect QRhiWidget::frameSubmitted to a tick that advances the scene (camera, physics) and then calls update(). The render function only reads.
- Add a watchdog timer that runs the same tick when none has happened for 100 ms. Frames stop arriving in two cases: no GPU (renderFailed, headless), and a desktop that stops asking for pictures because the window is covered or the screen is off. Without the watchdog the whole app freezes then, and any diagnostic run that waits for frames hangs. With it, console, tools and physics keep working and stay testable.
- A diagnostic run that waits for something (frames drawn, a job finished) also has a time limit and says what it was waiting for when it gives up.
- Default the build type to RelWithDebInfo when none is given. A renderer and a physics engine are unusable unoptimized.
- Simulate in fixed steps (1/60 s) with leftover time carried over and a cap on steps per frame, so one slow frame cannot snowball.
- Camera keys: keep a set of keys that are down, ignore auto-repeat, and clear the set when the view loses focus (a key released elsewhere would stay down).

### Drawing a large scene cheaply

Measured on integrated graphics (Intel Iris Xe, 1280x800, 4x multisampling): a 4 km terrain with 120,000 trees and grass took about 2.3 ms per frame in under 30 draw calls. What made it so:

- Decide what to draw in pure functions in the logic module (view-volume test per chunk, detail level by distance) that return plain draw lists. The renderer only turns lists into draw calls. All of it is then tested without a GPU, which matters because the picture cannot be.
- Terrain: one flat grid mesh shared by all chunks, heights in a float texture read by the vertex shader, one instance per visible chunk. Detail levels are index ranges of the same grid (every 2nd, 4th, 8th line): one draw call per level. A skirt hanging from each chunk's border hides the gaps between levels. Take normals from a texture so lighting does not change with the level.
- Many copies of a mesh (trees): one instance list sorted by chunk, uploaded once. Visible chunks that follow one another in the list are one draw call. Far chunks use a simpler mesh.
- Ground cover (grass): one patch of blades as a single mesh, drawn once per visible tile near the camera; each blade finds the ground in the height texture. Build the patch in random order, so drawing only the first third of its indices thins it evenly for far tiles. Shrink blades towards the draw distance instead of cutting them off.
- Keep lighting to as few systems as the app needs. Here: sun plus sky light for the lowest quality level, and one shadow-map pass around the camera for the others. Baking static shadows into terrain textures was tried and removed: it added a second shadow system, extra texture channels and shader branches to keep the two from darkening twice.
- The shadow pass: one box around the eye, seen from the sun, fading out at its edge. Move the box in whole shadow-map texels, or shadows shimmer as the camera moves. Choose casters with the sun's view volume, not the camera's: a tree behind the camera still shades what is in front. The pass needs its own resource bindings without the shadow map, which cannot be read while it is drawn.
- All shaders share one uniform block, and the shader compiler has no include: adding a field means the same edit in every shader file. Keep the block text identical everywhere and change it with one search-and-replace.
- Anything that changes per frame goes into a few small dynamic buffers (instance lists, debug lines, one uniform block shared by all shaders).
- Give CPU structs that are copied to the GPU a static_assert on their size, and use the same struct for the vertex layout.
- Count draw calls and triangles in the one helper that issues draws.

### Measuring

- On a desktop compositor the frame rate is capped at the display rate and cannot be uncapped from the app (Mesa's vblank_mode=0 had no effect under Wayland). "60 fps" therefore says nothing about how much room is left. Add a variable that draws the scene N times per frame and raise it until the rate drops; frame cost is then frame time divided by N. Use depth test "less or equal" so the repeats are shaded in full.
- A benchmark command that flies a fixed camera path for a set time and reports average rate and slowest frame makes runs comparable. Skip the first second (loading). Let it be started from the command line and quit when done.
- A profiler is small: scoped timers and counters that add up per frame, a smoothed value of each, a ring of frame times for a graph. Show the engine's own timings (physics step, collide, solve) next to yours. Refresh the panel a few times a second, not per frame.
- GPU time per pass is not available: QRhi reports it only when created with its timestamps flag, and QRhiWidget gives no access to that flag. This is a Qt limitation. Do not work around it by waiting for the GPU after each pass (QRhi::finish); that distorts what it measures and adds code. Say in the README that the profiler covers CPU sections and counts, and use the repeat variable for headroom.
- QRhiWidget::grabFramebuffer draws a frame on demand, whether or not the desktop asks for one. Screenshots therefore work with the window covered or the screen off; frame-rate measurements do not.

### Developer tools

Plan these in from the start; each is a few lines once the console exists.

- A console with named number variables and commands is the single path for switching and triggering things. Menu entries and buttons run console lines too, so every action is logged, scriptable and available from the command line (`--exec "line"`). Hot code reads variables through pointers handed out at registration. Give the input line a history and name completion.
- A checkable menu entry bound to a variable: the user-only signal (triggered) runs "name 0/1"; one function sets all check marks when any variable changes. A preset (quality low to ultra) is a table of variable values run through the same console.
- Worth having: statistics overlay; wireframe; freeze culling (keep drawing what was in view while flying away to look at it); bounds outlined and colored by detail level; physics labels, outlines and velocity lines; pause, single step and time scale for the simulation; the benchmark and repeat tools above.
- Text over the 3D picture: a plain transparent child widget on top of the QRhiWidget, painted with QPainter, with WA_TransparentForMouseEvents. It is composited correctly. Palette pairs do not apply over a picture, so each text gets its own dark plate and light letters. Label only the nearest few objects and leave out a label that would cover one already drawn. Repaint it only while something is shown.
- Quality options: scale distances, densities and sample counts through variables; ask the device which sample counts it supports; rebuild a static buffer when the variable it was built from changes.

### Third-party engines

- Fetch at configure time pinned to a release tag (CMake FetchContent with GIT_TAG), not a moving branch.
- For a library you do not know well, read its headers and one of its samples before designing around it. Note which inputs it copies and which it keeps a pointer to (Box3D keeps the height field; it must outlive the shape).
- Prove the coordinate conventions with a test before building on them: a ground plane that slopes differently along each axis, and rays cast down at several points, showed that the physics ground and the drawn terrain agree.

## Starting points

Four sample apps built with this skill, each with tests and a headless smoke run:

- `plain-native-ui-sample`: list-and-form document editor. Model/view, undo, save gate, window state.
- `plain-paint`: raster paint. Open edits for live drawing, content-sized canvas, zoom coordinator.
- `plain-mapedit`: brush map editor. Several views on one model, inspector, QRhiWidget with shadow mapping.
- `plain-meshview`: real-time viewer. Large terrain, instancing, physics (Box3D), console, profiler, quality presets.

`references/samples.md` (next to this file) maps each rule to the file, function and test that show it, and says how to get that one file: from `~/dev/<repo>` if it is there, otherwise from the private GitHub repo at tag `skill-2026-11-19`. Look the rule up there and read only the files you need.

If a sample can't be reached, the rules still stand; the samples only save time.

## Web (secondary)

- Use semantic native HTML elements.
- A single off-the-shelf CSS component library (for example Pico.css or Bootstrap) is fine so it isn't ugly. Use it with its default theme, including its light/dark handling.
- No custom design on top: no custom themes, brand colors, fonts, gradients, shadows or animations.
- The Data and state rules apply here too.
