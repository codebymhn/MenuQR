# Dionys

A quiet, interactive map of your semester. Modules sit at the centre of their own maps and every course branches off them with a pipeline, so what is **done**, **in progress** and **untouched** is visible at a glance — before the panic sets in.

> **Status: front-end MVP.** Everything is clickable and persisted in the browser's `localStorage`; there is no account or backend yet.

## The map

- **Modules are nodes.** Each module is a dark hub: its name, how far it has progressed, and a shortcut to add courses.
- **Courses are branches.** Every course is a card connected to its module by an SVG pipeline. Pipelines inherit the course's state, and the endpoint dot sits on the card edge. Geometry is measured live with `ResizeObserver`, so lines stay attached at every screen size and while panels reflow.
- **Three states, three shapes.** Status is never conveyed by colour alone:
  - **Untouched** — dashed hollow ring, dashed pipeline
  - **In progress** — half-filled ring and an olive pipeline
  - **Done** — filled ring with a check, solid ink pipeline
- **Filters keep the map stable.** Choose All, Untouched, In progress or Done. Non-matching courses fade to ghosts, their pipelines almost disappear, and modules with no matches dim. The layout does not jump, so you keep your spatial memory of the map.
- **Live progress.** Each hub has its own 0–100% readout; the header bar stacks done / in-progress / untouched for the whole semester.

## Features

| Area | What you can do |
| --- | --- |
| **Status** | Click a course's status marker to cycle untouched → in progress → done → untouched. Tooltip and screen-reader labels say what the next click will do. |
| **Filter** | Filter by status with the chips (or keys `1`–`4`). Counts update live. A banner appears if nothing matches the current filter. |
| **Add** | **New module** opens a dialog where you can also paste a list of courses (one per line or comma-separated). **Add course** inside a module works the same way; several course names separated by commas become several cards. |
| **Rename** | Click a module name or a course name to edit it inline. `Enter` commits, `Esc` cancels. |
| **Delete** | Delete a course with its row button, or a whole module from the hub. Deletions are confirmed by an **Undo** toast (module deletion also removes its courses). |
| **Recover** | The map menu can restore the sample map or clear everything, both undoable. |
| **Persistence** | Your map is saved on this device automatically; there is no login. |
| **Responsive** | Three clusters per row on large screens, two on laptops/tablets, one on phones. Below 680px the hub moves above its branches and pipelines fan downwards; hover-only actions become visible on touch. |
| **Keyboard** | `1`–`4` switch filters, `N` opens the new-module dialog, `Esc` closes dialogs/composers, `Enter` commits inline edits. |

## Interface notes

The brief asked for efficiency rather than spectacle, so the palette is warm paper, ink and one muted olive accent. There are no gradients or colour-coded statuses; hierarchy comes from the dark hubs, hairline borders, a faint dot grid, and typography (Cormorant Garamond for names, Inter for UI, JetBrains Mono for small labels). Actions sit where they are needed: status on each card, add inside the hub, filters in the header, delete on hover (or always on touch).

## Tech stack

- [Vite](https://vite.dev) + React 19 + TypeScript
- Tailwind CSS v4 (tokens in `src/index.css`)
- [Zustand](https://zustand.docs.pmnd.rs) stores, persisted to `localStorage`
- Lucide icons, self-hosted Fontsource fonts

## Getting started

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # type-check + production build
npm run preview
```

The first visit loads a sample five-module semester so the map is not empty. Restore or clear it from the **⋯** menu in the header.

## Project structure

```
src/
  App.tsx                  layout, filters, shortcuts, undo actions
  index.css                design tokens, cluster geometry, pipelines, motion
  types.ts                 Module / Course / status types and labels
  lib/
    seed.ts                sample semester
    utils.ts               ids, text splitting, class helper
  store/
    mapStore.ts            persisted map data + all mutations (with restore helpers)
    toastStore.ts          undo toast
  components/
    TopBar.tsx             brand, progress, filters, new module, map menu
    ModuleCluster.tsx      hub, measured SVG pipelines, add-course composer
    CourseCard.tsx         status marker, inline rename, delete
    StatusGlyph.tsx        the three status marks
    NewModuleDialog.tsx    add a module (+ optional courses)
    EmptyMap.tsx           first-run / cleared state
    Toaster.tsx            undo toast
```

## Next steps

- Per-course notes, deadlines and a lightweight weekly focus view
- Search across modules and courses
- Drag to reorder courses, and reorder modules
- Optional sync so the map follows you between devices
