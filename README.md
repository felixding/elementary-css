# Elementary CSS

Shared web styles for buttons, text fields, and tags. They use the existing `.elementary-btn`, `.elementary-text-field`, and `.elementary-tag` classes.

Load the stylesheet before your project's overrides.

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/felixding/elementary-css@css-v1/elementary.css" referrerpolicy="no-referrer">
```

Edit `src/` and push to `master`. GitHub Actions builds the stylesheet and updates the `css-v1` branch served by jsDelivr. Keep existing classes working on `css-v1` so deployed sites can pick up updates safely.

jsDelivr caches the branch for 12 hours. Its response allows browsers to cache a fixed URL for seven days. Taste Library uses an hourly query parameter to refresh its browser cache sooner.

To build locally, run `npm ci` and `npm run build`. The output is `dist/v1/elementary.css`.
