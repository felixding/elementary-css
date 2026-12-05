# Elementary CSS

Shared web styles for buttons, text fields, and tags. They use the existing `.elementary-btn`, `.elementary-text-field`, and `.elementary-tag` classes.

Load the stylesheet before your project's overrides.

```html
<link rel="stylesheet" href="https://felixding.github.io/elementary-css/v1/elementary.css" referrerpolicy="no-referrer">
```

Edit `src/` and push to `master`. GitHub Actions compiles the stylesheet and deploys it to the same URL. Keep existing classes working on `v1` so deployed sites can pick up updates safely.

To build locally, run `npm ci` and `npm run build`. The output is `dist/v1/elementary.css`.
