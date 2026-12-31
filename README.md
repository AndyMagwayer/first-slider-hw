# first-slider-hw

Browser demo source: [entry page](index.html).

## Expose the current image position

[script.js](script.js) stores `currentIndex` and logs the current URL to the console after assigning the image source, but [index.html](index.html) has no visible position indicator. For a gallery adaptation, derive a concise status such as `2 / 3` from `currentIndex + 1` and the array length in the same update function. Test that the displayed number wraps from the last image to the first and back with both navigation controls.
