# DotMatrix

A fun project for rendering pixel art icons as Web Components.

**[Live Demo](https://emreglnk.github.io/dot-matrix/)**

## What is this?

DotMatrix is an ES6 Web Component that renders dot matrix style icons from compact Base64 encoded data. It supports multiple grid sizes, pixel shapes, and includes tools for creating icons from images or AI prompts.

This is a hobby project, not production software. Use it for fun!

## Features

- Multi-size grids: 8x8, 16x16, 24x24, 32x32
- Three pixel shapes: Square, Circle, Diamond  
- Smart caching for performance
- Shadow DOM for CSS isolation
- Image to matrix converter (drag & drop or Ctrl+V)
- Zero dependencies

## Quick Start

```html
<script type="module" src="DotMatrix.js"></script>

<dot-matrix d="BQAAAA8ADwAPAA==" color="#e0e0e0" size="24px"></dot-matrix>
```

## API

### Component Attributes

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `d` | string | - | Base64 encoded matrix data |
| `color` | string | `currentColor` | Icon color |
| `size` | string | `24px` | Display size |

### Functions

```javascript
import { 
  encodeIcon,           // pixels array -> base64 code
  decodeIcon,           // base64 code -> pixels array
  createIconFromPattern, // string pattern -> base64 code
  pixelsToPattern,      // pixels array -> string pattern
  imageToMatrix,        // image file -> base64 code
  handlePaste,          // clipboard paste handler
  ICONS                 // preset icons
} from './DotMatrix.js';
```

### Create Icon from Pattern

```javascript
// Auto-centering is enabled by default
// You can draw a 10x10 heart in a 16x16 grid - it will be centered automatically
const heart = createIconFromPattern(`
..###..###..
.##########.
############
############
.##########.
..########..
...######...
....####....
.....##.....
`, 1, 16); // shape=circle, gridSize=16, autoCenter=true (default)

// Disable auto-centering if you want exact positioning
const exact = createIconFromPattern(`
#...
.#..
..#.
...#
`, 0, 8, false); // autoCenter=false
```

### Convert Image to Matrix

```javascript
const result = await imageToMatrix(file, {
  gridSize: 16,
  threshold: 128,
  invert: false
});
console.log(result.code);
```

### Preset Icons

```javascript
import { ICONS } from './DotMatrix.js';

// 8x8 Mini: check8, close8, plus8, minus8, arrow8
// Arrows: arrowUp, arrowDown, arrowLeft, arrowRight
// UI: fire, rocket, star, heart, home, search, settings, user, folder, file
// Media: play, pause, stop, music
// Actions: mail, bell, lock, eye, trash, edit, download, upload
```

## Generate Icons with AI

Use this prompt with ChatGPT/Claude:

```
Create a DotMatrix icon pattern. Use '#' for filled pixels, '.' for empty.
Pattern will be auto-centered during render, so exact positioning is not needed.
Tip: Odd-sized patterns (7x7, 11x11, 15x15) center perfectly in even grids.

Example request: "coffee cup icon"
```

## Protocol

```
[1 byte header] + [N bytes bitmap]

Header bits:
- 0-1: Shape (0=square, 1=circle, 2=diamond)
- 2-3: Grid size (0=8x8, 1=16x16, 2=24x24, 3=32x32)
- 4-7: Version (reserved)
```

## License

MIT - Do whatever you want with it.

---

v0.0.1
