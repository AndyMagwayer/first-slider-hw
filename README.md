# first-slider-hw

Browser demo source: [index.html](index.html).

## Keep container styling separate from slide changes

The `#airplane-div` in [main.css](main.css) uses `display: flex` without a column direction, so the image and the button container participate in the same horizontal flex row. It also uses `flood-color`, an SVG filter property, not a background fill for an HTML div. If the intended arrangement is a colored panel with controls below the image, adjust the container layout and background properties independently of the modulo navigation in [script.js](script.js).
