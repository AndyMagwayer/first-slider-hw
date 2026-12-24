# first-slider-hw

Browser exercise. Source: [index.html](index.html), [main.css](main.css). [script.js](script.js).

## Guard an empty image collection

The navigation handlers in [script.js](script.js) use modulo `images.length` to wrap indexes, and `updateImage()` runs immediately on load. If a future dynamic image collection contains zero entries, modulo zero gives `NaN` and there is no URL to show. Hide or disable both controls and show an empty state before invoking the update function when no entries are available.
