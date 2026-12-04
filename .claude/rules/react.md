---
paths:
  - "client/**/*.js"
---
# React

The code is React 0.14 (`React.createClass`); these rules hold there and in the function components the revamp
brings.

- Rendering is pure: the same props and state give the same output, with no side effects while rendering (no
  `console.log`, no store dispatches, no DOM access in `render`). Side effects go in event handlers.
  Source: https://react.dev/reference/rules (checked 2026-12-01)
- Props and state are read-only snapshots: never mutate them or values already used in JSX; build new objects and
  arrays instead.
  Source: https://react.dev/reference/rules (checked 2026-12-01)
- Use components only in JSX (`<Event … />`); never call a component function directly.
  Source: https://react.dev/reference/rules (checked 2026-12-01)
- Hooks (after the revamp): call them only at the top level of a component or custom hook, never in loops,
  conditions, nested functions or after an early return, and never pass a hook around as a value.
  Source: https://react.dev/reference/rules (checked 2026-12-01)
- Render lists by mapping data to an array of elements, each with a `key` from the data that is unique among
  siblings and stable across renders (an event id; never the index or a random value), since events are added,
  removed and reordered. JSX can't be built by string concatenation (the bug in `client/components/day.js`).
  Source: https://react.dev/learn/rendering-lists (checked 2026-12-01)
