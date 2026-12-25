# first-slider-hw

Browser image-slider exercise. Entry: [index.html](index.html), styles: [main.css](main.css), logic: [script.js](script.js).


## Startup image source

[index.html](index.html) uses `a320.jpg` as the initial image source, but the file is absent in this checkout. [script.js](script.js) immediately calls `updateImage()` with the first remote URL. If JavaScript is unavailable or blocked, the initial markup cannot supply a local fallback image. For a resilient preview, provide a checked-in image with permission or a visible fallback message.
