# Linked Words Concept - Technical Documentation

## Concept Overview

This is an interactive "trail of ideas" visualization where **highlighted words within text excerpts are visually connected to related words in subsequent excerpts** using bezier curves. The design shows how concepts from one book/source lead to related concepts in another, creating a visible thread of connected thinking.

### Core Idea
- Display a vertical list of text excerpts (quotes from books)
- Certain words/phrases are highlighted as **source words** (pale yellow)
- Related words in the next excerpt are highlighted as **target words** (pale green)
- **SVG bezier curves** connect each source word to its target word
- The curves use a gradient stroke transitioning from yellow to green
- Hovering a source word highlights both the curve and its target

---

## Visual Design Specifications

### Color Palette
```
Background:        #fafaf9 (warm off-white)
Text primary:      #44403c (dark warm gray)
Text secondary:    #78716c (medium warm gray)
Text muted:        #a8a29e (light warm gray)

Source word bg:    #fef3c7 (pale cream/yellow)
Source word text:  #92400e (amber brown)
Source hover:      #fde68a (slightly darker cream)

Target word bg:    #d1fae5 (pale mint green)
Target word text:  #065f46 (dark green)
Target hover:      #a7f3d0 (slightly darker mint)

Line gradient:     #fde68a → #a7f3d0 (cream to mint)
```

### Typography
- Font: Inter (Google Fonts) with system fallbacks
- Body text: 16px, line-height 1.8
- Headings: 32px, font-weight 600

### Layout
- Max-width: 720px, centered
- Excerpts in vertical stack with 32px padding
- Each excerpt: 80px book thumbnail + quote content in CSS grid

---

## Technical Implementation

### HTML Structure

```html
<!-- Fixed SVG overlay for bezier lines -->
<svg class="connections-svg" id="connectionsSvg">
  <defs>
    <linearGradient id="grad1" x1="0%" y1="0%" x2="0%" y2="100%">
      <stop offset="0%" style="stop-color:#fde68a" />
      <stop offset="100%" style="stop-color:#a7f3d0" />
    </linearGradient>
  </defs>
</svg>

<!-- Excerpt with linked words -->
<article class="excerpt">
  <div class="book-cover">...</div>
  <div class="quote-content">
    <p class="quote-text">
      "Text with a <span class="link-word" data-target="target-1">source phrase</span> that connects..."
    </p>
  </div>
</article>

<article class="excerpt">
  <div class="book-cover">...</div>
  <div class="quote-content">
    <p class="quote-text">
      "Text with the <span class="target-word" id="target-1">target phrase</span> it connects to..."
    </p>
  </div>
</article>
```

### Key HTML Elements

1. **`.link-word`** - Source word (yellow). Has `data-target` attribute pointing to target ID
2. **`.target-word`** - Target word (green). Has `id` matching the source's `data-target`
3. **`#connectionsSvg`** - Fixed-position SVG overlay covering the viewport
4. **`linearGradient`** - SVG gradient definition for the bezier stroke

### CSS Requirements

```css
/* SVG must be fixed to viewport */
.connections-svg {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;  /* Allow clicking through */
  z-index: 1000;
}

/* Bezier path styling */
.connection-path {
  fill: none;
  stroke-width: 3;
  stroke-linecap: round;
  opacity: 0.6;
}

.connection-path.highlighted {
  opacity: 0.9;
  stroke-width: 4;
}

/* Source and target words must be inline-block for accurate positioning */
.link-word, .target-word {
  display: inline-block;
}
```

### JavaScript - Drawing Bezier Connections

```javascript
const svg = document.getElementById('connectionsSvg');
const linkWords = document.querySelectorAll('.link-word');

function drawConnections() {
  // Clear existing paths
  svg.querySelectorAll('path').forEach(p => p.remove());

  linkWords.forEach(link => {
    const targetId = link.dataset.target;
    const target = document.getElementById(targetId);
    if (!target) return;

    // Get viewport coordinates
    const linkRect = link.getBoundingClientRect();
    const targetRect = target.getBoundingClientRect();

    // Start: bottom center of source word
    const startX = linkRect.left + linkRect.width / 2;
    const startY = linkRect.bottom;

    // End: top center of target word
    const endX = targetRect.left + targetRect.width / 2;
    const endY = targetRect.top;

    // Control point offset for smooth curve
    const deltaY = endY - startY;
    const controlOffset = Math.min(deltaY * 0.4, 80);

    // Create cubic bezier path
    const path = document.createElementNS('http://www.w3.org/2000/svg', 'path');
    const d = `M ${startX} ${startY}
               C ${startX} ${startY + controlOffset},
                 ${endX} ${endY - controlOffset},
                 ${endX} ${endY}`;

    path.setAttribute('d', d);
    path.setAttribute('stroke', 'url(#grad1)');
    path.classList.add('connection-path');
    path.dataset.source = targetId;
    svg.appendChild(path);
  });
}

// Redraw on scroll and resize (lines follow elements)
drawConnections();
window.addEventListener('resize', drawConnections);
window.addEventListener('scroll', drawConnections);
```

### JavaScript - Hover Interactions

```javascript
linkWords.forEach(link => {
  link.addEventListener('mouseenter', () => {
    link.classList.add('active');
    const targetId = link.dataset.target;
    const target = document.getElementById(targetId);
    const path = svg.querySelector(`[data-source="${targetId}"]`);

    if (target) target.classList.add('highlighted');
    if (path) path.classList.add('highlighted');
  });

  link.addEventListener('mouseleave', () => {
    link.classList.remove('active');
    const targetId = link.dataset.target;
    const target = document.getElementById(targetId);
    const path = svg.querySelector(`[data-source="${targetId}"]`);

    if (target) target.classList.remove('highlighted');
    if (path) path.classList.remove('highlighted');
  });

  // Click to scroll to target
  link.addEventListener('click', () => {
    const target = document.getElementById(link.dataset.target);
    if (target) {
      target.scrollIntoView({ behavior: 'smooth', block: 'center' });
    }
  });
});
```

---

## Bezier Curve Math

The connection uses a **cubic bezier curve** (`C` command in SVG path):

```
M startX startY                          // Move to start point
C startX (startY + offset),              // First control point (straight down)
  endX (endY - offset),                  // Second control point (straight up)
  endX endY                              // End point
```

This creates an S-curve that:
1. Exits the source word going **downward**
2. Enters the target word coming from **above**
3. Has smooth, natural curvature

The `controlOffset` is calculated as 40% of the vertical distance, capped at 80px to prevent overly dramatic curves on long distances.

---

## Critical Implementation Notes

1. **SVG must be `position: fixed`** - This ensures coordinates from `getBoundingClientRect()` align correctly with the SVG coordinate system

2. **Redraw on scroll** - Since the SVG is fixed but content scrolls, paths must be redrawn on every scroll event to stay connected to their words

3. **Use `pointer-events: none`** - The SVG overlay must not block mouse events on the content below

4. **`inline-block` on highlighted words** - Required for accurate bounding box calculations

5. **Gradient defined in `<defs>`** - The linear gradient must be defined once in SVG defs and referenced by URL

---

## File Structure

```
web-links/
├── links-concept.html   # Complete self-contained demo
└── PROCESS.md           # This documentation
```

The HTML file is fully self-contained with embedded CSS and JavaScript - no external dependencies except Google Fonts.
