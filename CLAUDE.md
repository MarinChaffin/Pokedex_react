# CLAUDE.md — Pokedex React

This file provides context for AI assistants (Claude Code and others) working on this codebase.

---

## Project Overview

A simple React-based Pokédex app that fetches and displays data from [PokeAPI v2](https://pokeapi.co/api/v2/). It shows a grid of the first 10 Pokémon and allows navigating to a detail view for each one.

Built with **Create React App**, using React 16, React Router 5, Axios, and Material-UI v4.

---

## Development Commands

```bash
npm start       # Start dev server at http://localhost:3000
npm test        # Run tests in interactive watch mode
npm run build   # Create production build in /build
```

> `npm run eject` is irreversible — do not use it without explicit instruction.

---

## Repository Structure

```
Pokedex_react/
├── public/
│   ├── index.html          # HTML shell; body has wheat background color
│   └── manifest.json       # PWA manifest (unused in practice)
├── src/
│   ├── index.js            # React entry point; mounts app inside <Router>
│   ├── App.js              # Route definitions only
│   ├── Pokedex.jsx         # List view: grid of 10 Pokémon cards
│   ├── Pokemon.jsx         # Detail view: stats for a single Pokémon
│   ├── constants.js        # Shared utility functions
│   └── serviceWorker.js    # CRA service worker boilerplate (unregistered)
├── package.json
└── README.md               # Default CRA readme (not project-specific)
```

---

## Routing

Routing is set up in `src/index.js` with a manually created `history` object passed to `<Router>`:

```
/             → Pokedex component (list view)
/:pokemonId   → Pokemon component (detail view)
```

Both routes use render props (`render={(props) => <Component {...props} />`), so `history`, `match`, and `location` are passed as props — **not** via hooks like `useHistory`.

---

## Components

### `src/App.js`
Thin wrapper. Only defines `<Switch>` with two `<Route>` entries. No logic here.

### `src/Pokedex.jsx`
- Fetches `GET /pokemon?limit=10` on mount via axios
- Builds a `pokemonData` object keyed by 1-based index: `{ 1: { id, name, sprite }, ... }`
- Sprite URLs are sourced from the PokeAPI GitHub sprites repo (not the API response itself):
  `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/${id}.png`
- Renders a 3-column `<Grid>` of clickable `<Card>` components
- Clicking a card navigates to `/{id}` via `history.push`
- Has an unused `filter` state (no setter exposed — search UI is scaffolded but not implemented)
- The `<AppBar>` has an empty `searchContainer` div placeholder

### `src/Pokemon.jsx`
- Reads `pokemonId` from `match.params`
- Fetches `GET /pokemon/{pokemonId}/` on mount; re-fetches if `pokemonId` changes
- Three-state loading pattern:
  - `undefined` → loading (shows `<CircularProgress>`)
  - `false` → error (shows "Pokemon not found")
  - object → success (renders stats)
- Displays: ID, name, species (as a link to its PokeAPI URL), height, weight, types
- "Back to Pokedex" button uses `history.push("/")`

### `src/constants.js`
Single utility function:
```js
export const toFirstCharUppercase = name =>
  name.charAt(0).toUpperCase() + name.slice(1);
```
Used to capitalize Pokémon names throughout.

---

## State Management

- **No Redux, no Context API.** All state is local component state via `useState`.
- Each component fetches its own data independently.
- No shared state, no caching, no global store.

---

## Styling

- **Material-UI v4** with `makeStyles` (CSS-in-JS). No separate `.css` files.
- Global background (`wheat`) is set directly on `<body>` in `public/index.html`.
- Inline styles are used sparingly (e.g., fixed `width`/`height` on card images).
- `Pokemon.jsx` uses no custom styles — relies entirely on MUI Typography variants.

---

## API

All data comes from the public [PokeAPI v2](https://pokeapi.co/api/v2/). No API key required.

| Endpoint | Used in | Purpose |
|---|---|---|
| `GET /pokemon?limit=10` | `Pokedex.jsx` | Fetch first 10 Pokémon names |
| `GET /pokemon/{id}/` | `Pokemon.jsx` | Fetch single Pokémon detail |

Sprites are fetched from the separate GitHub-hosted sprites repository, not from the API response.

---

## Known Issues / Incomplete Features

- **Search is not implemented.** The `filter` state exists in `Pokedex.jsx` and is used in the render filter (`name.includes(filter)`), but there is no input to change `filter`. The AppBar has a `searchContainer` div as a placeholder.
- **No error handling in Pokedex.** If the list fetch fails, the component silently shows nothing (no error message, no retry).
- **No request cleanup on unmount.** Axios requests are not cancelled when a component unmounts, which can cause state updates on unmounted components.
- **Hardcoded limit of 10.** The list always shows exactly 10 Pokémon with no pagination.

---

## Tests

Testing libraries are installed (`@testing-library/react`, `jest-dom`, `user-event`) but **no test files exist**. When writing tests, place them as `src/*.test.js` or `src/*.test.jsx` alongside the component files.

---

## Key Conventions

- **File naming:** Components use `.jsx`, utility/config files use `.js`. Component filenames match the exported component name (PascalCase).
- **No barrel exports.** Import components directly by file path.
- **Hooks over class components.** All components are functional with hooks.
- **Router props pattern.** Components receive `history`, `match`, `location` as props (render-prop routing style), not via `useHistory`/`useMatch` hooks.
- **No TypeScript.** Plain JavaScript throughout.
- **No environment variables.** All API URLs are hardcoded.

---

## Dependencies Summary

| Package | Version | Role |
|---|---|---|
| react | ^16.13.1 | UI library |
| react-dom | ^16.13.1 | DOM renderer |
| react-router-dom | ^5.1.2 | Client-side routing |
| axios | ^0.19.2 | HTTP client |
| @material-ui/core | ^4.9.10 | UI components and styling |
| @material-ui/icons | ^4.9.1 | Icon set |
| history | (peer dep) | Browser history for Router |
