# ShopExplorer — Frontend Developer Intern Assignment 2

A responsive, single-page product browsing app built with React that lets users search, filter, and sort products fetched from the Fake Store API.

## Live Demo

> _Deploy link goes here (Vercel / Netlify / GitHub Pages)_

## Repository

> _GitHub repo link goes here_

---

## Features

- **Product grid** — displays all products with image, title, price, star rating, and category badge
- **Search** — live filtering across product title, category, and description
- **Category filter** — dynamically populated from API data
- **Sort** — by price (low→high, high→low) or top rated
- **Skeleton loading** — animated placeholder cards shown during API fetch
- **Error state** — user-friendly message with a retry button if the request fails
- **Empty state** — shown when search/filter returns no results
- **Product detail modal** — click any card to see full description and details
- **Fully responsive** — adapts cleanly to mobile, tablet, and desktop layouts

---

## Tech Stack

| Tool | Why I chose it |
|------|----------------|
| **React 18** (via CDN) | Component-based architecture, good for splitting UI into reusable pieces |
| **Vanilla CSS** | Kept it lightweight — no CSS framework needed for this scale |
| **Fake Store API** | Free, no auth required, returns realistic product data with images |
| **Google Fonts (Inter)** | Clean, readable UI font |

No build tool (Webpack/Vite) was used intentionally — React is loaded via Babel standalone + CDN, so the project is a single HTML file that runs without any setup.

---

## Getting Started

**Option 1 — Open directly in browser:**
```
Just open index.html in Chrome/Firefox/Edge. That's it.
```

**Option 2 — Serve locally (avoids any CORS issues):**
```bash
npx serve .
# or
python -m http.server 8000
```
Then visit `http://localhost:8000`

---

## Project Structure

```
index.html
├── <style>          — All CSS (CSS custom properties for theming)
├── App              — Root component, manages all state
├── ProductCard      — Individual product card (image, title, price, rating)
├── ProductModal     — Detail overlay shown on card click
└── SkeletonCard     — Loading placeholder card
```

## State Management

All state lives in the `App` component using React's built-in `useState` and `useMemo` hooks:

- `products` — raw data from the API
- `loading` / `error` — controls which UI state is shown
- `search`, `category`, `sortBy` — filter/sort controls
- `selectedProduct` — drives the modal

`useMemo` is used to derive `filteredProducts` so the filtering logic doesn't re-run on every keystroke unnecessarily.

`useCallback` wraps `fetchProducts` so it can be safely called on retry without creating a new function reference each render.

---

## API

**Fake Store API** — `https://fakestoreapi.com/products`

Returns an array of 20 products, each with:
- `id`, `title`, `description`, `price`, `image`, `category`
- `rating: { rate, count }`

No API key required.

---

## Deployment

**Netlify (easiest):**
1. Go to netlify.com → "Add new site" → "Deploy manually"
2. Drag and drop the project folder
3. Done — live URL generated instantly

**GitHub Pages:**
1. Push to a GitHub repository
2. Go to Settings → Pages → set source to `main` branch
3. Visit `https://yourusername.github.io/repo-name`

---

## Known Limitations

- No pagination (Fake Store API only returns 20 products, so it's fine for now)
- No actual cart functionality — "Add" button shows an alert as a placeholder
- Uses Babel standalone for JSX transpilation in the browser — not ideal for production but fine for a demo

---

Made for Frontend Developer Intern Assignment 2
