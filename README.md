# first-slider-hw

Browser demo source: [entry page](index.html).

## Keep image resizing from making controls disappear

The `[Previous]` and `[Next]` controls are siblings inside `#button-container`, itself beside the image in [index.html](index.html). [main.css](main.css) makes the button container a flex row without wrapping and sets horizontal button margins. When making the image fluid, separately check the total control-row width at 320px so buttons remain reachable.
