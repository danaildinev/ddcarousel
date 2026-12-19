# Config

- `container` - Carousel container selector. By default it searches for DOM element with `ddcarousel` class name (string/HTMLDivElement)

- `items` - Number of visible items per page. If `items` exceeds the available slide count, carousel uses an effective clamped value for layout while preserving the configured value. (number, default: `1`)

- `itemPerPage` - Move one item at a time when changing pages (boolean, default: `false`)

- `autoHeight` - Automatically adjust carousel height based on visible slides. Vertical mode automatically disables autoHeight. (boolean, default: `true`)

- `fullWidth` - Expand the carousel to the full available width (boolean, default: `true`)

- `fullPage` - Turn a carousel into a full screen viewport-sized layout, useful for single-page websites. (boolean, default: `false`)

- `centerSlide` - Center the active slide (boolean, default: `false`)

- `startPage` - Set starting page (number, default: `0`)

- `responsive` - Breakpoint-specific configuration options. When leaving a responsive breakpoint, options defined only for that breakpoint are restored to their original or default values. Breakpoints are evaluated against the carousel container's width rather than the viewport width. (object, default: empty object)

- `gap` - Space between slides (number, default: `0`)

- `touchDrag` - Enable dragging with touch input (boolean, default: `true`)

- `mouseDrag` - Enable dragging with mouse input (boolean, default: `true`)

- `dragSnapMode` - Control how the target slide is selected after dragging, either based on swipe direction or the slide closest to the center of the stage. (default: `swipe`)
    - `swipe` - navigate based on swipe direction
    - `closest` - snap to the slide closest to the drag's ending position
    - Using `closest` automatically enables `centerSlide` and works best with `dragMaxDistance: 0`

- `keyboardNavigation` - Enable navigation using keyboard arrow keys (boolean, default: `false`)

- `vertical` - Enable vertical carousel orientation (boolean, default: `false`)

- `verticalMaxContentWidth` - Size the carousel width based on its widest slide. Disables `fullWidth` when enabled (boolean, default: `false`)

- `swipeThreshold` - Minimum drag distance required to trigger a page change (number, default: `60`)

- `dragMaxDistance` - Maximum allowed drag distance. 0 allows unrestricted dragging (number, default: `0`)

- `slideChangeDuration` - Slide transition animation duration in seconds (number, default: `0.5`)

- `slideChangeEasing` - CSS easing function used for slide transitions. (string, default: `cubic-bezier(0.22, 1, 0.36, 1)`)

- `swipeSmooth` - Controls drag movement smoothing (number, default: `0`)

- `resizeDebounce` - Delay in milliseconds before recalculating the carousel after resizing. Stage size changes are detected automatically. Layout, slide positions and responsive configuration are recalculated after resizing. (number, default: `200`)

- `refresh()` - **Deprecated.** Carousel resizing and layout recalculation are now handled automatically.
