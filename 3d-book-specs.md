# 3D Interactive Hardcover Book - Technical Specification

## Overview

A realistic 3D hardcover book component with CSS transforms, drag-to-rotate interaction, and authentic material textures. Inspired by Stripe Press aesthetic.

---

## 1. Structure

### HTML Hierarchy

```
.book-card.book-{1|2|3}
  └── .book-container
        └── .book
              ├── .book-cover (front - 3D parallelepiped)
              │     ├── .cover-inner
              │     ├── .cover-edge-top
              │     ├── .cover-edge-right
              │     └── .cover-edge-bottom
              ├── .book-back (back - 3D parallelepiped)
              │     ├── .cover-inner
              │     ├── .cover-edge-top
              │     ├── .cover-edge-left
              │     └── .cover-edge-bottom
              ├── .book-spine
              ├── .book-pages (fore-edge)
              ├── .book-top (head)
              └── .book-bottom (tail)
```

### Book Anatomy

```
        ┌─────────────────────┐
        │    cover-edge-top   │ ← 4px thick
        ├─────────────────────┤
        │                     │
        │     FRONT COVER     │ ← Main surface at Z=30px
        │    (book-cover)     │
        │                     │
        ├─────────────────────┤
        │  cover-edge-bottom  │ ← 4px thick
        └─────────────────────┘
                              │
                        cover-edge-right (4px)
```

---

## 2. Dimensions

| Element | Size | Position |
|---------|------|----------|
| Book container | 280px × 400px | - |
| Spine | 60px width | left edge |
| Hard cover thickness | 4px | Z-axis |
| Soft pages inset | 4px from covers, 6px top/bottom | inside covers |

### Z-Axis Layout (side view)

```
Z=30px   ─── Front cover outer face
Z=26px   ─── Front cover inner face / Pages surface
Z=0      ─── Center
Z=-26px  ─── Back cover inner face
Z=-30px  ─── Back cover outer face
```

---

## 3. Hard Cover 3D (Parallelepiped)

### Front Cover (.book-cover)

```css
.book-cover {
  transform: translateZ(30px);
  transform-style: preserve-3d;
}

.book-cover .cover-inner {
  transform: translateZ(-4px);  /* Inner face */
}

.book-cover .cover-edge-top {
  top: -4px;
  height: 4px;
  transform: rotateX(90deg);
  transform-origin: bottom center;
}

.book-cover .cover-edge-bottom {
  bottom: -4px;
  height: 4px;
  transform: rotateX(-90deg);
  transform-origin: top center;
}

.book-cover .cover-edge-right {
  right: -4px;
  width: 4px;
  transform: rotateY(90deg);
  transform-origin: left center;
}
```

### Back Cover (.book-back)

Mirrored from front. Note: back cover has `rotateY(180deg)` so left/right are flipped.

```css
.book-back {
  transform: translateZ(-30px) rotateY(180deg);
  transform-style: preserve-3d;
}

.book-back .cover-inner {
  transform: translateZ(-4px);
}

/* Top/bottom edges same as front */

.book-back .cover-edge-left {
  left: -4px;
  width: 4px;
  transform: rotateY(-90deg);
  transform-origin: right center;
}
```

---

## 4. Soft Pages (Page Block)

### Fore-edge (.book-pages)

```css
.book-pages {
  width: 60px;
  height: calc(100% - 12px);
  top: 6px;
  right: 4px;
  transform: translateX(30px) rotateY(90deg);
}
```

### Head (.book-top)

```css
.book-top {
  width: calc(100% - 4px);
  height: calc(60px - 4px);
  top: 4px;
  left: 0;
  transform: rotateX(90deg) translateZ(26px);
}
```

### Tail (.book-bottom)

```css
.book-bottom {
  width: calc(100% - 4px);
  height: calc(60px - 4px);
  bottom: 4px;
  left: 0;
  transform: rotateX(-90deg) translateZ(26px);
}
```

---

## 5. Headbands

Decorative striped fabric at spine edge of head/tail.

```css
.book-top::after,
.book-bottom::after {
  left: 0;
  top: 0;
  bottom: 0;
  width: 5px;
  background: repeating-linear-gradient(180deg,
    #color1 0px, #color1 2px,
    #color2 2px, #color2 4px
  );
}
```

---

## 6. Material Textures

### Book 1: Cloth-Bound (Navy/Gold)

- **Base**: `#1e2848 → #151b32 → #0f1424`
- **Weave**: 8×8 checkerboard SVG pattern
- **Noise**: fractalNoise, baseFrequency 0.8, opacity 0.06
- **Title**: Gold foil gradient with background-clip: text
- **Edge color**: `#151b32`

### Book 2: Leather-Bound (Brown)

- **Base**: `#6b3d22 → #4a2a18 → #3d2214`
- **Grain**: feTurbulence + feDiffuseLighting SVG
- **Noise**: fractalNoise, baseFrequency 1.2, opacity 0.08
- **Spine bands**: Horizontal gradient stripes at 15%, 35%, 61%, 81%
- **Title**: Debossed effect with text-shadow
- **Edge color**: `#3d2214`

### Book 3: Dust Jacket (Green/Cream)

- **Jacket**: `#f5f2ed → #e8e4dd` (cream)
- **Board beneath**: `#2d5a47 → #1f4436 → #183328` (green)
- **Noise**: fractalNoise, baseFrequency 0.6, opacity 0.03
- **Edge color**: `#1f4436`

### Page Block (All Books)

```css
/* Cream paper gradient */
background: linear-gradient(90deg,
  #d8d4c8 0%,    /* Spine shadow */
  #faf8f0 50%,   /* Center bright */
  #d8d4c8 100%   /* Edge shadow */
);

/* Page lines */
background: repeating-linear-gradient(90deg,
  transparent 0px, transparent 0.8px,
  rgba(0,0,0,0.04) 0.8px, rgba(0,0,0,0.04) 1px
);
```

---

## 7. 3D Transforms Summary

| Element | Transform |
|---------|-----------|
| Front cover | `translateZ(30px)` |
| Back cover | `translateZ(-30px) rotateY(180deg)` |
| Spine | `rotateY(-90deg) translateZ(30px)` |
| Fore-edge | `translateX(30px) rotateY(90deg)` |
| Head | `rotateX(90deg) translateZ(26px)` |
| Tail | `rotateX(-90deg) translateZ(26px)` |

---

## 8. Interaction

### Drag to Rotate

```javascript
// Sensitivity
rotateY += deltaX * 0.5;  // Horizontal drag
rotateX -= deltaY * 0.3;  // Vertical drag

// Clamp vertical rotation
rotateX = Math.max(-60, Math.min(60, rotateX));
```

### Default Position

```css
transform: rotateY(-25deg) rotateX(8deg);
```

### No Snap-Back

Book stays where user leaves it. Reset button returns to default.

### CSS Transition

```css
.book {
  transition: transform 0.6s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.book.no-transition {
  transition: none;  /* During drag */
}
```

---

## 9. Typography

| Element | Font | Size |
|---------|------|------|
| Cover title | Cormorant Garamond 600 | 1.5rem |
| Cover author | Inter 500 uppercase | 0.8rem |
| Spine text | Cormorant Garamond 600 | 0.85rem |

### Spine Text

```css
writing-mode: vertical-rl;
text-orientation: mixed;
transform: rotate(180deg);
```

---

## 10. Shadows

### Book Shadow (beneath)

```css
.book-shadow {
  width: 260px;
  height: 30px;
  background: radial-gradient(ellipse at center,
    rgba(0,0,0,0.3) 0%, transparent 70%);
  filter: blur(5px);
}
```

### Spine Inner Shadow

```css
box-shadow:
  inset 4px 0 12px rgba(0,0,0,0.25),
  inset -2px 0 8px rgba(0,0,0,0.15);
```

### Page Block Shadow

```css
box-shadow:
  inset 8px 0 15px rgba(0,0,0,0.12),
  2px 0 4px rgba(0,0,0,0.08);
```

---

## 11. Responsive

```css
@media (max-width: 1100px) {
  .books-grid { grid-template-columns: repeat(2, 1fr); }
}

@media (max-width: 700px) {
  .books-grid { grid-template-columns: 1fr; }
}

@media (max-width: 768px) {
  .book { width: 240px; height: 340px; }
}
```

---

## 12. Color Reference

### Book 1 - Navy/Gold
| Part | Color |
|------|-------|
| Cover | #1e2848 → #0f1424 |
| Edges | #151b32 |
| Gold | #d4af37, #f5d675, #c9a43a |
| Headband | #c9a43a / #1e2848 |

### Book 2 - Brown Leather
| Part | Color |
|------|-------|
| Cover | #6b3d22 → #3d2214 |
| Edges | #3d2214 |
| Title | #dcc8b0 |
| Headband | #8b5a3c / #f5e6d3 |

### Book 3 - Green/Cream
| Part | Color |
|------|-------|
| Jacket | #f5f2ed → #e8e4dd |
| Board | #2d5a47 → #183328 |
| Edges | #1f4436 |
| Headband | #2d5a47 / #4a7a67 |

### Pages
| Part | Color |
|------|-------|
| Cream | #faf8f0 |
| Shadow | #d8d4c8 |
| Lines | rgba(0,0,0,0.04) |

---

## 13. File Structure

```
/
├── books.html          # Single-file implementation
└── 3d-book-specs.md    # This specification
```

All CSS and JavaScript embedded in HTML for portability.
