# react-redux-calendar — working agreements

A five-day week calendar in React 0.14 and Redux 3: an unfinished 2016 course exercise, slated for a full
revamp into a static demo. `server.js` (Express 4) serves it on **port 3000** (`PORT`), bundles the client with
webpack-dev-middleware and stores events in MongoDB. README.md is the original course handout: read the step for the
area you're touching before changing it.

## Commands

```bash
npm start                                  # nodemon server.js on :3000; needs MongoDB, SECRET and MONGODB_URI (the dev runs it, never Claude)
node node_modules/webpack/bin/webpack.js   # client bundle to dist/bundle.js; needs a .babelrc first (see Gotchas)
```
- **No tests and no CI.** `npm run lint` is broken: it lints `src/`, which doesn't exist (the code is in `client/`).
- **Never `npm install`:** `node_modules/` is committed (2016 versions, about 15,400 files) and an install would
  rewrite thousands of tracked files. Removing it from git is part of the revamp.

<!-- init-project:git-workflow v3 — managed by /init-project; re-sync replaces everything up to the end marker, so put project notes below it -->
## Git workflow

The full rules are in `.claude/rules/git-workflow.md`, which loads in every session; CONTRIBUTING.md describes the
same workflow for people. A hook (`.claude/hooks/git-guard.py`) blocks the commands the workflow never allows.

| Branch | Holds | Rules for Claude |
|---|---|---|
| `main` (or `master`) | Production | Never branch from it, open a PR into it, merge into it or push to it. The dev deploys by merging `develop` in a PR titled exactly `[ production deploy ]`. |
| `develop` | Reviewed work waiting for production; the base for all work | Cut every branch from an up-to-date `origin/develop` and open every PR into it. Never merge into it, commit on it or push to it. |
| `beta` (or `deploy`) | Features in review, merged together for QA | Merge a branch into it only when the dev asks. Never branch from it, merge it anywhere, or open a PR from or into it. |

- **Ask first:** show the exact command and wait for the dev's yes before any git or gh command that changes
  something (commit, push, pull, merge, switch, branches, worktrees, issues, PRs). Read-only commands run freely.
- **Issues:** every feature and fix has one; always ask before creating an issue or linking work to one.
- **Branches:** `feature/<issue>-<short-description>` or `fix/<issue>-<short-description>` from `origin/develop`;
  sub-branches `<branch>--<part>`. Catch up by merging `origin/develop` in; never rebase or force-push pushed work.
- **Pull requests:** into `develop`, body starting `Closes #<issue>`; run the project agents first. No changelog
  bullet: the dev writes the release notes with `/update-changelog`. The dev reviews and merges.
- **Always:** never stash, discard or reset uncommitted work; delete a branch only when the dev approves; never
  commit secrets; in a public repo keep personal and sensitive data out of files, commits, issues and PRs.
<!-- /init-project:git-workflow -->

### Branches in this project

- Production is `master`, QA is `beta`, and `develop` is the default branch. Nothing runs from `beta`, so there's
  nothing to restart after a QA merge.
- Worktrees need no setup (`node_modules/` is committed). Never start the server in a worktree.
- History: two "Initial commit"s on `master` (2019-03-05); `develop` and `beta` were cut from it during the Claude
  Code setup.
- A checkout whose `node_modules/` folder is missing on disk shows about 15,400 deletions: leave them alone (never
  restore, stash or commit them).

<!-- init-project:changelog v2 — managed by /init-project; re-sync replaces everything up to the end marker, so put project notes below it -->
## Changelog

`CHANGELOG.md` follows Keep a Changelog: `## [Unreleased]`, then releases `## [YYYY-MM-DD]` (the day the
`[ production deploy ]` merge reached production), newest first, each with `### Added`, `### Changed`, `### Removed`,
`### Fixed`, `### Security` in that order, only the ones that have bullets.
- **Only the dev writes it**, with `/update-changelog` before a production deploy: it cuts `changelog/<date>` from
  an up-to-date develop, writes a bullet for everything merged since the last release under `## [<date>]`, and opens
  a PR into develop. Claude never edits CHANGELOG.md or runs that skill on its own, and pull requests need no
  bullet. A hook blocks edits and commits of CHANGELOG.md outside a `changelog/` branch, so it is never changed on a
  feature branch, develop, production or the QA branch.
- One user-visible change per bullet, the reason in the wording, the issue at the end: "Export file names include
  the date, so exports from different days don't overwrite each other (#5)". Never invent a reason: ask the dev, and
  if there is none, state just the change. A correction to a release is a new bullet in the next one.
- Check it with `python3 .claude/skills/update-changelog/scripts/changelog.py lint CHANGELOG.md` from the repo root
  (`normalize --write` tidies it).
<!-- /init-project:changelog -->

## Architecture

- `server.js`: Express app. Throws on start without `SECRET` and `MONGODB_URI`; sessions in MongoDB (connect-mongo);
  webpack-dev-middleware and webpack-hot-middleware serve the bundle at `/static/bundle.js`; static files from
  `public/`; REST under `/api` from `routes/api.js`; `/` redirects to `index.html`.
- `routes/api.js`: `GET /api/event` lists events; `PUT`, `POST` and `DELETE /api/event` are empty stubs.
- `models/event.js`: Mongoose `Event` (`title`, `day` as a Date, `startTime` and `endTime` as Numbers, `location`).
- `client/index.js`: creates the one Redux store from `client/reducers/index.js` and re-renders `<App>` on every
  store change (`store.subscribe(render)`).
- State: `{ title, Monday: [], Tuesday: [], …, Friday: [] }`, events grouped by weekday name. The only action is
  `ADD_EVENT` (`client/actions/index.js`).
- `client/components/`: `app` renders `calendar` (five `day` columns) and `editpanel` (a form with its own component
  state that dispatches `addEvent`); `event` is never imported. Components get `store` as a prop and call
  `getState()` and `dispatch` directly instead of `connect`.
- The client never calls the API yet: events live only in memory.
- Styles: Bootstrap 3.3.6 plus the calendar's own rules, appended to the end of `public/bootstrap.min.css`.

## Recipes

### Add a calendar action (edit, delete, move)
1. Add the type constant and action creator in `client/actions/index.js` and export both.
2. Handle it in `client/reducers/index.js`, returning new objects and arrays (`Object.assign({}, state, update)`,
   `concat`); never mutate a day's array.
3. Dispatch it from the component with `this.props.store.dispatch(...)`, as `client/components/editpanel.js` does.
4. If it should persist, fill the matching stub in `routes/api.js` against `models/event.js`.

### Change a design element
1. Layout rules (`#cal`, `#cal-day`, `#edit`, `p`) are at the end of `public/bootstrap.min.css`; the markup is in
   `client/components/`.
2. New styles go in their own stylesheet linked from `public/index.html`, with BEM classes (see the conventions block),
   not ids.
3. Check the week at phone width: the layout has no responsive rules today.

<!-- init-project:conventions v1 — managed by /init-project; re-sync replaces everything up to the end marker, so put project notes below it -->
## Code conventions and accessibility

These apply to new and changed code; existing code is brought in line through its refactor issue, not in passing.
Stack-specific practice from the official docs is in `.claude/rules/`, which loads with the files it covers.
- **Names:** descriptive, not verbose. No single-letter names, loop counters and callback parameters included
  (`index`, `event`, `error`).
- **CSS:** BEM with descriptive block names (`savings-card__total--negative`); never style by id. Style state through
  its semantic attribute when one exists (`[aria-expanded="true"]`, `[aria-current]`, `:disabled`), else a modifier.
- **JS hooks:** prefer the framework's refs. When a script has to find an element, use a `js-` prefixed class
  (`js-period-toggle`) that is never styled; never hook onto a styling class.
- **Accessibility (WCAG 2.2 AA):** native elements first; everything works by keyboard alone, in a logical order,
  with a visible focus indicator and no traps; every control has an accessible name; text contrast 4.5:1 (3:1 for
  large text and UI parts); colour is never the only signal; respect `prefers-reduced-motion`; targets ≥ 24×24 px.
- **Legibility:** body text 16px or more, set in `rem`; line-height 1.5 or more; lines of about 80 characters at
  most; layouts survive 200% zoom and a 320px-wide viewport.
- **Helpers:** reuse the project's accessibility helpers (listed below). When a pattern repeats (visually hidden
  text, skip link, focus management, live announcements), add a helper instead of a one-off.
<!-- /init-project:conventions -->

### Conventions in this project

- **React 0.14 idioms:** `React.createClass`, CommonJS `require` and `module.exports`, JSX through babel 6; the
  revamp moves to function components. Rules from the official docs: `.claude/rules/react.md` (`client/**/*.js`),
  `.claude/rules/redux.md` (`client/actions/`, `client/reducers/`), `.claude/rules/accessibility.md` (components and
  `public/*.html`).
- **Immutable updates:** the reducer copies with `Object.assign({}, state, update)` and `concat`.
- **Dependencies:** committed in `node_modules/`, with no lockfile; nothing is installed until the revamp replaces them.

### Accessibility in this project

- No helpers exist yet: no skip link, focus-visible style, reduced-motion rule, live region or dialog. Bootstrap's
  `.sr-only` is defined but unused.
- Bootstrap 3 removes focus outlines in places without a `:focus-visible` replacement.
- The edit panel's `<label>`s aren't tied to their inputs (no `htmlFor`/`id` pairs), and every day column repeats
  `id="cal-day"`.
- No contrast check exists.

<!-- init-project:agents v2 — managed by /init-project; re-sync replaces everything up to the end marker, so put project notes below it -->
## Agents

Project agents live in `.claude/agents/`. Before opening or updating a PR, run the ones this project has that apply,
giving each the absolute path of the checkout or worktree. `test-engineer` goes first, alone; then the rest in one
message, except `design-reviewer`, which starts after `accessibility-auditor` returns (they share the browser).
- `test-engineer`: logic changed without matching tests. `code-reviewer`: always.
- `security-auditor`: the diff touches an area its "This project" section lists, or adds dependencies, endpoints,
  file or network access, or secret handling.
- `accessibility-auditor`, then `design-reviewer`: UI files changed.
- `docs-reviewer`: behaviour, commands, config, env vars or ports changed; it also checks CONTRIBUTING.md, the README's
  Claude section, that the PR body gives the reason and that CHANGELOG.md is untouched. `workstream-builder`: one
  sub-branch, in a worktree Claude made.
Fix each finding or list it as deferred in the PR body. Prefer these agents over the built-in `/code-review` and
`/security-review`: they know this project.
<!-- /init-project:agents -->

## Deployment

None yet: no deploy scripts, hosting or CI. After the revamp the plan is a static demo at `calendar.isabaez.com`.

## Gotchas

- **No `.babelrc` is committed:** webpack fails on the first JSX line of `client/index.js`. With
  `{"presets":["es2015","react","stage-0"]}` the committed toolchain builds on current Node.
- **`client/components/day.js` renders no events:** it calls `concat` on a string and throws the result away, and
  it never imports `Event`.
- **`client/components/event.js` doesn't compile** (unclosed `<br>` tags); it only goes unnoticed because nothing
  imports it.
- **"Create Event" reloads the page:** the button is `type="submit"` inside a `<form>` with no `preventDefault`,
  which wipes the in-memory store. `editpanel.js` also passes id `0` for every event.
- **The time selects end with a second `12pm`** where `12am` belongs (`editpanel.js`).
- **`day` differs by side:** a weekday name in the client, a Date in `models/event.js`.
- **`webpack.config.js` is a dev config** (`devtool: 'eval'`, the hot-reload plugin and loader); there's no production
  build.
