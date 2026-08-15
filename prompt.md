# Prompt: Build a Modern Shine Line Drawing Web App

Create a **modern interactive web app in a single `index.html` file** where the user can draw glowing/shining lines on a dark digital board using the mouse.

The entire application must be contained in **one self-contained `index.html` file** with HTML, CSS, and JavaScript included directly in the file.

## 1. Core Concept

Build an interactive **“Shine Line Studio”** drawing experience:

* Large dark drawing board as the main workspace.
* User draws lines freely using the mouse.
* Lines should have a beautiful **neon/glowing/shining effect**.
* Drawing should feel smooth and responsive.
* The left side contains a modern control panel.
* Changes to controls should immediately affect newly drawn lines.
* Use a premium futuristic UI inspired by modern creative tools.

## 2. Visual Design

Use a high-quality modern dark interface:

* Full-screen application.
* Background: almost-black / deep navy.
* Drawing canvas: slightly lighter dark surface.
* Glassmorphism control panel.
* Soft borders.
* Subtle shadows.
* Rounded corners.
* Smooth transitions.
* Neon glow around interactive elements.
* Modern typography.
* Minimal but polished interface.
* Avoid excessive visual clutter.

The overall visual style should feel like:

**Futuristic + Creative + Premium + Neon + Professional**

Use CSS gradients, shadows, blur, and glow effects where appropriate.

## 3. Drawing Board

Create a large HTML5 `<canvas>` that fills most of the screen.

Requirements:

* Mouse drawing support.
* Smooth freehand drawing.
* Track mouse movement accurately.
* Draw continuously while the mouse button is pressed.
* Stop drawing when the mouse button is released.
* Prevent accidental page scrolling while drawing.
* Support drawing anywhere inside the canvas.
* Automatically adapt to window resizing.
* Preserve the drawing when the browser window is resized.
* Use high-DPI rendering with `devicePixelRatio` for sharp lines.

The canvas should have a subtle dark grid or atmospheric background.

Example visual:

```text
┌──────────────────────────────────────────────────────────────┐
│                         DRAWING BOARD                         │
│                                                              │
│       ✦───────╮                                              │
│                ╲                                             │
│                 ╲──────✦                                     │
│                                                              │
│            glowing neon lines                                │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

## 4. Shine / Glow Effect

The main visual feature is the glowing line.

Every drawn line should look like a **shining neon light trail**.

Use multiple drawing layers or canvas passes:

1. Large soft outer glow.
2. Medium colored glow.
3. Bright main line.
4. Thin white/light center highlight.

For example:

```text
      soft glow
   ╔══════════════╗
      neon glow
        ─────
       bright core
```

The line should have:

* Smooth edges.
* Soft bloom.
* Bright center.
* Dynamic glow.
* Rounded line caps.
* Rounded joins.

Use Canvas 2D APIs such as:

* `shadowBlur`
* `shadowColor`
* `globalCompositeOperation`
* multiple stroke passes

or another lightweight technique if it produces a better visual result.

Do not rely on external drawing libraries unless absolutely necessary.

## 5. Left Control Panel

Create a fixed modern control panel on the left side.

The panel should contain:

### Brush Controls

**Brush Size**

Use a range slider.

Example:

```text
BRUSH SIZE
━━━━━━━━●━━━━━━
       8 px
```

Allow a useful range such as:

* 1px → 50px

Display the current value.

### Glow Intensity

Range:

* 0 → 100%

Example:

```text
GLOW
━━━━━━━●━━━━━━
      75%
```

This controls the strength of the neon glow.

### Glow Radius

Control how far the light spreads.

Example:

```text
GLOW RADIUS
━━━━●━━━━━━━
   20 px
```

### Line Opacity

Control transparency.

Range:

* 10% → 100%

### Line Color

Add a modern color picker.

Default color:

* Electric cyan / blue.

Also provide several preset colors:

* Cyan
* Blue
* Purple
* Pink
* Green
* Orange
* White

Preset buttons should look like small glowing color circles.

### Drawing Mode

Provide options such as:

* Neon
* Soft Glow
* Laser
* Electric

Each mode should slightly change the visual rendering.

## 6. Control Buttons

Add modern buttons:

### Clear

Clears the entire drawing board.

Include a confirmation-free instant clear action.

### Undo

Undo the latest stroke.

### Redo

Restore the last undone stroke.

Maintain a reasonable drawing history.

### Save

Allow the user to download the canvas drawing as a PNG.

### Reset

Restore all controls to their default values.

## 7. Background Controls

Add a section for the board background.

Options:

* Deep Black
* Dark Blue
* Dark Purple
* Grid
* Starfield

Allow the user to switch backgrounds without affecting existing drawings.

## 8. Interaction

The drawing experience must feel extremely smooth.

Implement:

* `requestAnimationFrame` where useful.
* Interpolated mouse points if needed.
* Smooth line joins.
* Rounded line caps.
* No visible lag.
* No line gaps when the mouse moves quickly.
* Accurate cursor position after canvas resizing.

The user should feel like they are drawing with a **real light pen**.

## 9. Cursor

Create a custom drawing cursor.

When the mouse is over the canvas:

* Show a circular brush preview.
* Circle size should match the current brush size.
* Add a subtle glow around the cursor.
* Show the selected color.
* Hide the normal cursor while inside the canvas if appropriate.

Example:

```text
       ✦
     ◯
```

The cursor should update instantly when brush size or color changes.

## 10. Top Header

Add a small modern header at the top.

Example:

```text
✦ SHINE LINE STUDIO                         3 Strokes
```

Include:

* App logo/icon.
* App name.
* Current stroke count.
* Optional status indicator such as `READY`.

Keep the header minimal.

## 11. Right-Side Information Panel

Add a small floating information area on the right side showing live drawing statistics.

Example:

```text
LIVE STATS

Strokes       12
Points        1,284
Brush         8 px
Glow          82%
Color         CYAN
```

Update these values dynamically.

Also show a small **graph/chart-like visual** representing recent drawing activity.

For example:

* Number of points drawn over time.
* Stroke activity.
* Brush intensity.

The graph should be visually integrated into the dark futuristic interface.

Do not use a static fake chart if live drawing data can be calculated.

## 12. Modern Graph

Include a small live activity graph.

Example:

```text
ACTIVITY

▁▂▃▅▄▆▇▅▃▆▇
```

The graph should react to drawing activity.

Possible metric:

**Mouse movement / drawing intensity over the last few seconds.**

Use Canvas or SVG for the graph.

Keep it lightweight and smooth.

## 13. Keyboard Shortcuts

Implement:

* `Ctrl + Z` → Undo
* `Ctrl + Shift + Z` → Redo
* `Ctrl + S` → Save PNG
* `Delete` → Clear canvas
* `R` → Reset controls

Do not trigger browser defaults when the application handles these shortcuts.

## 14. Responsive Design

The application must work on:

* Desktop
* Laptop
* Tablet

On smaller screens:

* Collapse the control panel.
* Provide a compact toolbar button.
* Keep the drawing canvas as large as possible.
* Ensure controls remain usable.

Desktop should be the primary experience.

## 15. Performance

Prioritize performance.

Requirements:

* Avoid unnecessary DOM updates while drawing.
* Do not create thousands of DOM elements for strokes.
* Use Canvas for the drawing surface.
* Keep animation smooth.
* Handle high-DPI displays.
* Avoid memory leaks.
* Limit undo history to a reasonable number of states.
* Optimize redraw operations.

## 16. No External Backend

The app must work completely locally.

Do not require:

* Backend
* Database
* Login
* API
* Server
* Build process

Everything must run by opening:

```text
index.html
```

in a modern browser.

## 17. Libraries

Prefer:

* Vanilla HTML
* Vanilla CSS
* Vanilla JavaScript
* HTML5 Canvas
* SVG where useful

Avoid unnecessary dependencies.

If an external library is absolutely necessary, use a CDN, but the application should still be as self-contained as possible.

## 18. File Requirement

Output **exactly one file**:

```text
index.html
```

The file must contain:

```html
<!DOCTYPE html>
<html>
<head>
    <!-- CSS -->
</head>

<body>
    <!-- UI -->
    
    <script>
        // Complete application
    </script>
</body>
</html>
```

Do not create separate:

* `style.css`
* `script.js`
* `app.js`
* image files
* configuration files

## 19. Code Quality

Write clean, maintainable JavaScript.

Organize the code into logical sections:

```text
Configuration
State
Canvas Setup
Drawing Engine
Glow Rendering
History / Undo / Redo
Controls
Background
Cursor
Statistics
Activity Graph
Keyboard Shortcuts
Resize Handling
Initialization
```

Use descriptive variable and function names.

Avoid unnecessary comments, but include comments for important drawing/rendering logic.

## 20. Important Visual Details

Make the final result feel like a real polished product rather than a basic HTML demo.

Add:

* Animated subtle background glow.
* Smooth panel hover effects.
* Button press animations.
* Neon active states.
* Soft shadows.
* Subtle grid.
* Atmospheric particles if performance allows.
* Smooth slider styling.
* Glowing color presets.
* Elegant typography.
* Small status indicators.
* Smooth transitions.

Do not overuse animations.

The drawing itself must remain the primary focus.

## 21. Drawing Quality

The most important requirement is the actual drawing experience.

When the user draws:

```text
Mouse movement
      ↓
Smooth point interpolation
      ↓
Outer glow
      ↓
Colored glow
      ↓
Bright core
      ↓
White highlight
      ↓
Beautiful neon light trail
```

The result should look similar to drawing with a **light pen / laser brush in a futuristic dark room**.

## 22. Final UX

When the page opens, show:

* Dark futuristic canvas.
* Control panel on the left.
* Empty drawing board.
* Bright cyan default brush.
* Brush preview cursor.
* Live statistics.
* Activity graph.
* Clear visual hierarchy.

The user should immediately understand:

**“I can draw glowing light lines here.”**

## 23. Final Deliverable

Generate the complete working application as:

```text
index.html
```

Requirements for the final code:

* Fully functional.
* No placeholder functionality.
* No TODO sections.
* No missing functions.
* No broken buttons.
* No console errors.
* All controls must work.
* Mouse drawing must work smoothly.
* Undo/redo must work.
* Save PNG must work.
* Color controls must work.
* Glow controls must work.
* Background controls must work.
* Statistics must update.
* Activity graph must update.
* Responsive layout must work.

**Focus heavily on visual quality, smooth neon rendering, modern UI, and an enjoyable drawing experience.**
