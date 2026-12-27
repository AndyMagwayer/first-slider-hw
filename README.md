# first-slider-hw

Browser demo source: [index.html](index.html).

## Keep the animated backdrop optional

[main.css](main.css) assigns an externally hosted GIF to `body` and uses `background-size: cover`, independently of the slideshow image URLs in [script.js](script.js). In a low-motion version, replace just that background with a solid color or a static authorized image and verify that the same Previous and Next buttons still change the aircraft slide. This also makes the backdrop independent of its remote host.
