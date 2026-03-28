# CLAUDE.md — DavidNotik.com_2

Guidance for AI assistants working in this repository.

## Project Overview

Personal blog/portfolio site for David Notik. Built as a universal (server-side rendered) React application backed by Firebase/Firestore, using an RxJS-based reactive architecture via the `@baseloop` framework.

## Tech Stack

| Layer | Technology |
|---|---|
| UI | React 16.8 + styled-components 4 |
| Reactivity | RxJS 6 + @baseloop/core, @baseloop/ui, @baseloop/router |
| Functional utils | Ramda |
| Server | Express 4 (SSR with styled-components extraction) |
| Database | Firebase Firestore |
| Build | Webpack 4 + Babel 7 |
| Styling | styled-components (primary), static CSS (legacy) |

## Repository Structure

```
src/
  client/           # Browser-only code
    app/            # AppView (react-router-dom based), Header
    blog/           # BlogListView, BlogPost, blog-model
    nuggets/        # NuggetListView, Nugget, nuggets-model
    skeleton/       # SkeletonBlock loading placeholder
    util/           # rx-util.js, firebase-util.js
    index.js        # Client entry — hydrates React, subscribes to AppController
  common/           # Isomorphic code (runs on both client and server)
    app/            # app-controller.js (routing + analytics), app-view.js (baseloop view)
    home/           # home-view.js
    styles/         # colors.js, GlobalStyle
  server/
    index.js        # Express server, SSR, static file serving
  static/
    app.css         # Legacy CSS
    index.html      # HTML shell template
config/
  webpack/          # Separate client/server × dev/prod configs
  config.example.js # Firebase config template (config.js is gitignored)
scripts/
  copy-website-files.js  # Copies dist to ../../website (Netlify deploy target)
```

## Architecture: Reactive MVC

Data flows in one direction through RxJS observables:

```
Firestore → Model (Observable<data>) → combineTemplate() → Controller → View (React)
```

1. **Models** (`*-model.js`) — fetch Firestore data, return `Observable<ReactElement>` or raw data
2. **Controllers** (`app-controller.js`) — orchestrate routing and combine models via `combineTemplate()`
3. **Views** (`*View.js`, `*-view.js`) — pure React components; receive combined props from observables
4. **Client entry** (`src/client/index.js`) — subscribes to AppController observable and calls `ReactDOM.hydrate()`
5. **Server** (`src/server/index.js`) — calls `ReactDOM.renderToString()` + extracts styled-components for SSR

### Key Utility: `combineTemplate()`

Located in `src/client/util/rx-util.js`. Recursively finds all `Observable` values inside a nested object/array template and combines them with `combineLatest`, emitting a plain object with resolved values. Use this whenever composing multiple observables into a props object.

```js
// Example usage
combineTemplate({
  posts: blogModel(),
  nuggets: nuggetsModel(),
}).subscribe(props => render(<AppView {...props} />))
```

### Firestore utility: `snapshotToObjectList()`

Located in `src/client/util/firebase-util.js`. Converts a Firestore `QuerySnapshot` to a plain array of objects with `id` included.

## Naming Conventions

| Type | Convention | Example |
|---|---|---|
| Files (non-component) | kebab-case | `app-controller.js`, `blog-model.js` |
| React component files | PascalCase | `BlogPost.js`, `AppView.js` |
| Functions / variables | camelCase | `combineTemplate`, `snapshotToObjectList` |
| Constants | UPPER_CASE | colors in `colors.js` |

## Development Scripts

```bash
# Start dev server (client + server hot reload via @baseloop/dev)
npm run website:server

# Build production client bundle
npm run website:build:client

# Build client + copy to ../../website (Netlify deploy)
npm run website:create
```

Dev server runs at `http://localhost:8080`.

## Webpack Configuration

Configs are composed with Ramda's `mergeDeepLeft`:

- `config/webpack/common.js` — loaders shared by all builds
- `config/webpack/client-base.js` — client entry, output, HtmlWebpackPlugin
- `config/webpack/server-base.js` — server entry, target: node
- `*-dev.js` — adds `eval-cheap-module-source-map` sourcemaps
- `*-prod.js` — sets `mode: 'production'` (minification)

## Firebase Configuration

Copy `config/config.example.js` to `config/config.js` and fill in Firebase credentials. `config.js` is gitignored — never commit it.

```js
// config/config.js (gitignored)
module.exports = {
  apiKey: "...",
  authDomain: "...",
  databaseURL: "...",
  projectId: "...",
  storageBucket: "...",
  messagingSenderId: "..."
}
```

## Styling Guidelines

- Use **styled-components** for all new component styles
- Global styles live in `src/common/styles/` (use `createGlobalStyle`)
- Colors are centralized in `src/common/styles/colors.js` — add new colors there, never hardcode hex values inline
- The legacy `src/static/app.css` exists for older components; prefer styled-components for new work

## Universal Rendering (SSR)

The server renders the full React tree to a string and injects:
1. The rendered HTML
2. Extracted styled-components `<style>` tags (via `ServerStyleSheet`)
3. The client bundle script tag

The client then hydrates the server-rendered markup. Avoid browser-only APIs (`window`, `document`) in `src/common/` code — guard them with existence checks when needed.

## Content Sections

- **Blog** — long-form posts fetched from Firestore `blog` collection
- **Nuggets** — short-form content fetched from Firestore `nuggets` collection

Both sections follow the same pattern: model → observable → list view + detail view.

## Deployment

- Deploy target is Netlify via the `../../website` directory
- `copy-website-files.js` copies the compiled client bundle there, preserving Netlify-specific files: `_headers`, `CNAME`, `_redirects`
- The Express server is separate from the static site (used for SSR in non-static hosting scenarios)

## What Does Not Exist (don't assume otherwise)

- No TypeScript — all files are `.js`
- No test suite — no Jest, Mocha, or any testing framework
- No ESLint or Prettier config
- No CI/CD pipeline
- No README.md

## Branch Conventions

- `master` — stable/production branch
- Feature and AI-assisted work branches use descriptive prefixes (e.g., `claude/...`)
