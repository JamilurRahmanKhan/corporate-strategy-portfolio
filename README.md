# Adrian Mercer — Strategy & M&A Portfolio

A responsive one-page executive portfolio built from the approved corporate Strategy & M&A UI direction.

For a quick preview, you can open `index.html` directly. All styling, imagery and core interactions use portable relative paths.

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite.

## Production build

```bash
npm run build
npm run preview
```

The production output is written to `dist/` and can be deployed directly to Vercel.

## Structure

- `index.html` — semantic page content and metadata
- `src/styles.css` — complete visual system and responsive layouts
- Inline script in `index.html` — navigation, header state and restrained reveal behavior
- `assets/` — local portfolio photography
- `.ui-craft/` — durable design brief and token decisions
