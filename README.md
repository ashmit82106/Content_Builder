# Dynamic Content Builder

A React web application that lets users visually build and customize a personal content page using draggable, configurable blocks.

## Live Demo

> Deploy to Vercel / Netlify — see deployment section below.

---

## Features

- **Block Palette** — 5 block types: Header, Rich Text, Markdown (with live preview), Image, Divider
- **Drag-and-drop reordering** — powered by `@dnd-kit/sortable` with vertical axis constraint
- **Per-block configuration** — inline editing for every block type
- **Persistence** — full page state saved to `localStorage`; survives browser refresh
- **Duplicate blocks** — clone any block with one click
- **Export** — copy entire page state as JSON to clipboard
- **Responsive** — works on desktop and tablet

---

## Tech Stack

| Concern | Choice |
|---|---|
| Framework | React 18 |
| Drag-and-drop | @dnd-kit/core + @dnd-kit/sortable |
| Markdown rendering | react-markdown |
| Styling | CSS Modules |
| ID generation | uuid |
| Persistence | localStorage |

---

## State Management

All block state is managed in the `useBlocks` custom hook (`src/hooks/useBlocks.js`). It exposes:

- `blocks` — current array of block objects
- `addBlock(type)` — appends a new block with defaults
- `removeBlock(id)` — removes by ID
- `updateBlock(id, updates)` — shallow-merges updates into a block
- `reorderBlocks(newArray)` — replaces the full array (used after DnD)
- `duplicateBlock(id)` — inserts a copy after the original
- `clearAll()` — clears with confirmation

A `useEffect` syncs `blocks` to `localStorage` on every change under key `dcb_blocks_v1`.

---

## Block Data Structure

Each block is a plain object:

```json
{
  "id": "uuid-v4",
  "type": "header | richtext | markdown | image | divider",

  // header
  "level": "h1 | h2 | h3",
  "text": "...",

  // richtext
  "text": "...",

  // markdown
  "text": "...",

  // image
  "url": "https://...",
  "alt": "...",
  "caption": "..."
}
```

---

## Getting Started

```bash
git clone https://github.com/YOUR_USERNAME/dynamic-content-builder
cd dynamic-content-builder
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000).

---

## Deployment

### Vercel (recommended)

```bash
npm install -g vercel
vercel --prod
```

### Netlify

```bash
npm run build
# drag the build/ folder to netlify.com/drop
```

---

## Project Structure

```
src/
├── components/
│   ├── Blocks.jsx          # HeaderBlock, RichTextBlock, MarkdownBlock, ImageBlock, DividerBlock
│   ├── Blocks.module.css
│   ├── BlockCard.jsx       # Sortable wrapper with drag handle + action buttons
│   ├── BlockCard.module.css
│   ├── Canvas.jsx          # DndContext + SortableContext drop zone
│   ├── Canvas.module.css
│   ├── Palette.jsx         # Block type picker sidebar
│   ├── Palette.module.css
│   ├── Topbar.jsx          # Header bar with brand, count, clear, export
│   └── Topbar.module.css
├── hooks/
│   └── useBlocks.js        # All state + localStorage persistence
├── App.js
├── App.module.css
├── index.js
└── index.css               # CSS variables + reset
```

---

## Design Decisions

- **Dark editorial aesthetic** — dark navy/charcoal background, `Syne` display font, `DM Mono` for UI labels, `Lora` for body content. Accent yellow (`#e8c547`) and purple (`#7c6af5`) create hierarchy.
- **CSS Modules** — scoped styles per component; no global class conflicts.
- **`@dnd-kit` over `react-beautiful-dnd`** — actively maintained, better accessibility, and supports pointer + keyboard sensors out of the box.
- **Double-click to edit** — non-editing state is clean and distraction-free; editing reveals the form inline inside the same card.
- **No external UI library** — every UI element is custom-built for full design control and minimal bundle size.

---

## License

MIT
