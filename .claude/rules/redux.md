---
paths:
  - "client/actions/**/*.js"
  - "client/reducers/**/*.js"
  - "client/index.js"
---
# Redux

- Never mutate state: reducers return updated copies (today `Object.assign` and `concat`; Immer through Redux Toolkit
  after the revamp).
  Source: https://redux.js.org/style-guide/ (checked 2026-12-01)
- Reducers have no side effects: no API calls, timers, random values or ids generated inside them. Generate an
  event's id in the action creator.
  Source: https://redux.js.org/style-guide/ (checked 2026-12-01)
- Only serializable values in state and actions: no Dates as objects, Promises, functions or class instances. Store
  a day as an ISO date string.
  Source: https://redux.js.org/style-guide/ (checked 2026-12-01)
- One store per app, created in `client/index.js` and passed through `Provider`.
  Source: https://redux.js.org/style-guide/ (checked 2026-12-01)
- Keep state minimal and normalized: events once, keyed by id, with the week view derived by selectors, rather than
  copies grouped by weekday name.
  Source: https://redux.js.org/style-guide/ (checked 2026-12-01)
- Model actions as events with meaningful names (`eventAdded`, `eventDeleted`), and keep form-only UI state (the
  edit panel's draft fields) in the component.
  Source: https://redux.js.org/style-guide/ (checked 2026-12-01)
- The revamp uses Redux Toolkit (`createSlice`, one file per feature) and the React-Redux hooks
  (`useSelector`, `useDispatch`) instead of passing `store` as a prop.
  Source: https://redux.js.org/style-guide/ (checked 2026-12-01)
