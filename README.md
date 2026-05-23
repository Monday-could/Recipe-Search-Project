# Recipe Search Project

Recipe Search Project is a React single-page application for searching a small recipe collection by ingredients. Users can search with either exact ingredient matching or fuzzy matching, view recipe details, and save recipes during the current browser session.

## Features

- Search recipes by comma-separated ingredients
- Switch between precise matching and fuzzy matching
- View recipe ingredient lists and instructions
- Save and unsave recipes
- Navigate between search, saved recipes, and detail pages
- GitHub Pages-friendly routing through hash-based routes

## Tech Stack

- React
- Vite
- React Router
- Bootstrap
- React Bootstrap
- ESLint

## Getting Started

### Prerequisites

- Node.js
- npm

### Installation

```bash
npm install
```

### Run Locally

```bash
npm run dev
```

Open the local URL shown in the terminal, usually `http://localhost:5173`.

### Build for Production

```bash
npm run build
```

The production build is generated in the `docs/` directory so it can be served by GitHub Pages.

## GitHub Pages Deployment

This project is configured to build into `docs/`. To deploy it with GitHub Pages:

1. Keep the `base` value in `vite.config.js` aligned with the repository name.
   For this repository, use:

   ```js
   base: '/Recipe-Search-Project/',
   ```

2. Run:

   ```bash
   npm run build
   ```

3. Commit and push the project to GitHub.

4. In the GitHub repository settings, enable GitHub Pages and set the source to the `docs/` folder on the main branch.

## Project Structure

```text
src/
  components/     Reusable UI components
  pages/          Route-level page components
  recipes.js      Local recipe data
  App.jsx         Main router and application state
```

## Notes

- Saved recipes are stored in React state and reset when the page is refreshed.
- The app uses hash routing, which works well for static hosting on GitHub Pages.
