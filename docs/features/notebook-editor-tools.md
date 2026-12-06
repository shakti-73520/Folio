---
title: "Notebook editor tools"
description: "A complete guide to the notebook-making screen: toolbar tools, their panels and settings, and contextual actions."
---

This reference covers the Android notebook editor. The side rail can be reordered and
customized, so tools may be hidden or in a different order. **More** stays at the bottom.
Some tools are available only for paged notebooks or only on the infinite canvas.

## Always-visible top bar

| Name | What it does | Dialog or settings |
| --- | --- | --- |
| Focus mode | Hides the side rail and opens the floating focus-mode toolbox. | No dialog. Exit with the toolbox's back/exit button. |
| Back | Saves and leaves the notebook. | No dialog. |
| Pens / brush presets | Selects the active pen or brush. Scroll the strip for more presets; long-press and drag to reorder. | Tap the selected pen again, or long-press a pen, to open **Brush options**. See [Brush options](#brush-options). |
| Eraser | Selects the eraser. Tap again while it is active to open its controls. | **Eraser** panel: mode, size, layer scope, automatic return to pen and clear-ink actions. See [Eraser](#eraser). |
| Undo / Redo | Reverts or reapplies the last editor change. Disabled when there is no corresponding history. | No dialog. |
| Previous page / page number / Next page | Moves through a paged notebook. Tap the page number to open the page manager. On the last page, **Next** becomes **Add page**. | The page manager supports page selection and deletion; Add page opens the page-insertion panel. |
| Canvas pins | Opens saved pins on an infinite canvas. | **Pins** panel; create, open, rename or delete a pin. |
| Retry save | Appears only after a save error. | No dialog; retries the save and shows the error message if it still fails. |

### Brush options

Brush options can change the brush family and preset, width, opacity, pressure response,
colour, and (where supported) texture, grain and angle. The custom colour picker can
sample a colour from the page. Presets can be reset, added or deleted; at least one preset
must remain.

The available brush families are **Pencil, Pen, Gel pen, Fineliner, Fountain pen,
Calligraphy, Brush pen, Marker, Highlighter, Chalk, Paint brush** and **Spray**.
The settings panel lists the variants for the currently selected family.

### Eraser

The three eraser modes are **Pixel Eraser**, **Stroke Eraser** and **Lasso Eraser**.
Pixel Eraser has a size control; Stroke Eraser removes whole strokes; Lasso Eraser
removes content inside a freeform boundary. Settings also choose active-layer-only or
all editable layers and whether to return to the last pen after erasing. **Erase current
layer** and **Erase all layers** each ask for confirmation.

### Shapes

The Shapes panel groups these choices into **Basic**, **Flowchart**, **Arrows &
callouts**, **3D & math**, **Connectors** and **UML**. Names shown in the shape picker:

- **Basic:** Line, Arrow, Rectangle, Rounded rectangle, Square, Capsule, Ellipse, Circle,
  Triangle, Right triangle, Diamond, Parallelogram, Trapezoid, Pentagon, Hexagon,
  Octagon, Star, Cross, Heart, Cloud, Pie, Crescent, Arc, Wavy line, Curve.
- **Flowchart:** Rectangle, Rounded rectangle, Diamond, Parallelogram, Capsule, Hexagon,
  Predefined process, Internal storage, Document, Manual input, Manual operation,
  Off-page connector, Delay, Display, Cylinder, Circle, Summing junction, Or junction,
  Merge, Triangle.
- **Arrows & callouts:** Right arrow, Left arrow, Up arrow, Down arrow, Left-right
  arrow, Up-down arrow, Four-way arrow, Chevron, Pentagon arrow, Speech bubble, Rounded
  speech bubble, Oval speech bubble, Starburst.
- **3D & math:** Cube, Cuboid, Pyramid, Cone, Cylinder, Sphere, Hemisphere, Triangular
  prism, Frustum, Axes, 3D axes, Double arrow, Number grid, Angle, Right angle, Curly
  brace, Bracket, Parenthesis.
- **Connectors:** Line, Arrow, Double arrow, Elbow connector, Elbow arrow connector,
  Elbow double arrow connector, Curved connector, Curved arrow connector, Curved double
  arrow connector.
- **UML:** Arrow, Inheritance, Aggregation, Composition.

Shape settings include **Solid, Dotted, Dashed** and **Dash dot** line styles, line width,
border colour and fill colour.

### Lasso

The selection modes are **Smart**, **Freehand** and **Rectangle**. The Lasso panel also
offers **Select all** and an automatic tool-switch setting. **Convert to text** appears
on the selection bar when handwriting is selected.

## Side rail

These are the configurable tools in **More → Customize Toolbar**. Each appears in the
rail only when enabled and supported by the current notebook type.

| Tool name | Action | Its panel, dialog or settings |
| --- | --- | --- |
| Template | Choose a page template. | **Templates** panel: browse template categories and apply to the current page or all pages. |
| Layers | Choose the active layer and manage page layers. | **Layers** panel: add, reorder, rename, show/hide, lock/unlock or delete layers. |
| Shapes | Draw a selected vector shape. | **Shapes** panel: choose from the shape catalog above, set line style and width, border colour and fill colour; **Draw shape** activates the tool. |
| Lasso | Select handwriting and vector strokes. | First tap activates the current selection mode; tap again or use the on-canvas tool-options chip for **Lasso** settings. See [Lasso](#lasso). |
| Fill | Fill a closed vector path. | **Fill** panel: choose the fill colour and enter Fill mode. With selected strokes, opens selection fill/border styling instead. |
| Laser | Turn the non-saving laser pointer on or off. | The laser options let you choose from six colours, line or dot, and a 0.5, 1, 2 or 4 second fade. |
| Pressure | Adjust how input pressure and motion affect strokes. | **Pressure** dialog: activation threshold and Soft, Balanced or Firm profile; edit or enable Pressure, Velocity and Tilt response curves. |
| Gestures | Configure touch and pen-button behavior. | **Gestures** panel: Write with finger, touch zoom, swipe pages, long-press selection, and pen-button click/hold actions. |
| Table | Insert a table. | **Table** panel: set up the table before insertion. Select an existing table to edit its rows, columns, headers, cells, merges, border and fill. |
| Stickers | Insert a sticker. | **Stickers** picker: choose an emoji sticker from its built-in categories. |
| Sticky | Insert a sticky note immediately. | No insert dialog. Select the note and choose **Edit** or **Fill** on its contextual bar to edit its text, colour and text size; **Arrange** and **Delete** are also available. |
| Ruler | Toggle the on-canvas ruler. | No dialog. |
| Zoom | Adjust the view or change navigation mode. | **Zoom** panel: zoom levels, zoom window, free zoom, fit options on pages, and Pan. Infinite canvases also have opening-zoom choices and a back-to-content action. |
| Page layout | Change how notebook pages are presented. | **Page layout** panel: **Single Page** or **Scroll**. Scroll also offers page-boundary and single-finger-scroll switches. Not available on infinite canvases. |
| Text | Manage typed text boxes. | **Text** panel: arrange objects, add a text box or choose an existing one. The text editor offers font, size, colour, bold/italic/underline, alignment and line spacing. |
| Insert | Add content or links to a page. | **Insert** panel; see [Insert tools](#insert-tools). Items already available as rail buttons are omitted from this panel. |
| Page + | Add or import a page. | **Add a page** panel: choose Before, After or Last Page; add Blank, Ruled, Grid or Daily pages; browse more templates, copy a page from another notebook, or import page images/PDF pages. Not available on infinite canvases. |
| Share | Export or share notebook content. | **Share & export** panel: save/share PDF or PNG, or save a `.folio` backup. |
| More | Open notebook-level and secondary actions. | **More** panel; see [More actions](#more-actions). |

### Infinite-canvas-only rail tools

Infinite canvases show these controls instead of the paged-notebook Template and page
layout/page-add tools:

| Tool name | Action | Its panel, dialog or settings |
| --- | --- | --- |
| Paper | Change the infinite canvas paper. | **Paper** panel: pattern, background colour and spacing. |
| Pins | Open and manage saved canvas locations. | **Pins** panel: jump to a pin, add a pin at the current view, rename or delete one. Naming a pin opens a small dialog. |
| Pan | Toggle Pan mode for moving around the canvas. | No dialog. |

## Focus-mode toolbox

The floating toolbox has its own **Toolbox** menu and **More** menu. Its button set and
order are customizable; the built-in sets are **Default, Meeting, Sketching** and
**Journaling**. **Customize toolbar** controls which buttons and brush presets appear,
their order and toolbar size. A custom toolbox can be saved by name.

Every available focus-mode button is listed below. Buttons with the same name as a side
rail tool use the same action and settings listed above.

| Button name | Action or panel |
| --- | --- |
| Undo | Undo the last change. |
| Redo | Redo the last undone change. |
| Eraser | Select the eraser; tap again to open Eraser controls. |
| Shapes | Open Shapes and activate shape drawing. |
| Lasso | Activate the current lasso mode; tap again for Lasso settings. |
| Layers | Open Layers. |
| Templates | Open Templates. |
| Pressure | Open Pressure settings. |
| Zoom | Open Zoom controls. |
| Text | Open Text tools. |
| Insert | Open Insert tools. |
| Page + | Add a page directly. |
| Pages | Open the page manager; on an infinite canvas, opens Pins instead. |
| Share | Open Share & export. |
| Gestures | Open Gestures settings. |
| Table | Open the Table panel. |
| Stickers | Open the Stickers picker. |
| Sticky | Insert a sticky note directly. |
| Ruler | Toggle the ruler. |
| Laser | Toggle the laser; laser options are available from the laser control. |

The focus toolbox's **More** menu contains **Brush options**, **Customize toolbar**,
horizontal/vertical orientation and reset position. **Toolbox** switches between saved
sets or starts saving a new one.

## Insert tools

Open **Insert** from the side rail, focus toolbox or **More** where offered. It lists:

| Insert action | What opens or happens |
| --- | --- |
| Table | Opens the Table panel. Only listed here if the Table rail button is not shown (or in focus mode). |
| Stickers | Opens the sticker picker. Only listed here if the Stickers rail button is not shown (or in focus mode). |
| Sticky note | Inserts a sticky note immediately. Only listed here if the Sticky rail button is not shown (or in focus mode). |
| Image | Opens Android's image/file picker. |
| Take photo | Opens the system camera; the resulting photo is imported onto the page. |
| Link notes | Lists other notebooks and inserts a link to the chosen notebook. |
| Link file | Opens a file picker and creates a link to the selected file. |
| Link website | Opens a URL field, then adds a website link. |
| Attachment | Opens a file picker and attaches the chosen file to the notebook. |
| Date & time | Opens date and time pickers plus display-format choices and a preview. |
| Record audio / Stop recording | Requests microphone access if needed, then starts or stops a recording. |

## More actions

The fixed **More** rail button opens secondary notebook actions. Depending on the notebook
and clipboard state, it offers:

- Show or hide recent note tabs.
- Rename notebook and search page outlines, typed text and stroke tags.
- Stickers or Sticky note when those tools are hidden from the rail.
- Notebook tags (opens the Tags panel).
- Customize Toolbar (show/hide, reorder and move the rail to the opposite side).
- Paste, if the clipboard contains content.
- Save, open recordings, and clear the current page/canvas. Clearing asks for confirmation.
- Delete this page on paged notebooks. Deletion asks for confirmation.

## On-canvas contextual tools

These appear only after selecting or inserting content; they are not permanent toolbar
buttons.

- **Lasso:** Smart, Freehand or Rectangle selection; select all; automatic tool-switch
  setting. Selection actions include Convert to text, Copy, Paste, Cut, Move selection,
  Larger, Smaller, front/back ordering, Move to layer, Tag and Deselect. The **More**
  selection menu exposes actions not already on the compact selection bar.
- **Selected objects:** Edit text where applicable, Copy/Cut, mirror horizontally or
  vertically, rotate left/right, Arrange and Delete. Arrange opens front/back ordering.
- **Tables:** Edit structure (rows, columns, headers, cell selection and merge/unmerge);
  Fill opens table styling.
- **Sticky notes:** Edit text and move between pages; Fill changes note colour and text
  size; Arrange changes stacking order.
- **Active shape, lasso, selection or eraser:** the small movable on-canvas options chip
  opens that tool's settings.

For behavior and storage details of tables, stickers and sticky notes, see
[Tables, stickers and sticky notes](./tables-stickers-notes.md). For shape, eraser and
selection behavior, see [Canvas tools review](./canvas-tools-review.md).
