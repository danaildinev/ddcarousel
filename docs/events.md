# Events

ddcarousel provides a namespaced event system for listening to carousel lifecycle, page changes, dragging, stage updates, configuration changes and module events.

## Listening to events

Subscribe using `carousel.on()`:

```ts
import { EVENTS } from "ddcarousel";

carousel.on(EVENTS.PAGE_CHANGED, (event) => {
    console.log(event.currentPage);
});
```

Event names can also be passed directly as strings:

```ts
carousel.on("page:changed", (event) => {
    console.log(event.currentPage);
});
```

## Configuration events

Events can also be registered through the carousel configuration using the `on:` prefix:

```ts
const carousel = ddcarousel({
    container: ".my-carousel",
    "on:page:changed": (event) => {
        console.log(event.currentPage);
    }
});
```

For `carousel:initialize` to work, it must be registered with `on()`, before calling `init()`, because it is emitted before the configuration is initialized.

```ts
const carousel = new Carousel();

carousel.on(EVENTS.INITIALIZE, () => {
    console.log("Initializing...");
});

await carousel.init({
    container: ".carousel"
});
```

## Available events

- `carousel:initialize`
  Emitted immediately before carousel configuration and container initialization.

- `carousel:initialized`
  Emitted after the carousel and all enabled modules have finished initialization.

  **Callback:** Returns the full `CarouselStatus` object:
    - `state` - Current carousel lifecycle state `CarouselState`: `idle`, `initializing`, `ready`, `failed`, `destroying` or `destroyed`
    - `initialized` - Whether initialization has completed successfully
    - `currentPage` - Current zero-based page index, starting at `0`
    - `totalPages` - Total number of pages, starting at `1` when slides are available
    - `slides` - Array of carousel slide elements
    - `totalSlides` - Total number of slides
    - `slidesByPage` - Slide indexes associated with each page
    - `visibleSlides` - Currently visible slide indexes
    - `config.current` - Current active carousel configuration
    - `currentTranslate` - Current stage translate position
    - `modules` - IDs of currently loaded modules
    - `closestSlidesIndexes` - Closest slide indexes relative to the current stage position
    - `created` (deprecated, use `initialized` instead)
    - `activeSlides` (deprecated, use `visibleSlides` instead)

- `carousel:destroy`
  Emitted before the carousel is destroyed.

- `carousel:destroyed`
  Emitted after the carousel has been destroyed.

- `config:applied`
  Emitted when the active configuration changes, including responsive configuration changes.

  **Callback:**

  - `default` - Default carousel configuration
  - `old` - Previous configuration
  - `new` - New active configuration
  - `isInternalOverride` - Whether the change was caused by an internal override

- `stage:created`
  Emitted after the carousel stage is created.

- `stage:changed`
  Emitted when the stage DOM structure changes.

- `stage:resized`
  Emitted when the carousel stage is resized.

- `page:change:request`
  Emitted when a page change is requested.

  **Callback:**

  - `index` - Requested page index or navigation command
  - `animate` - Whether the page change should be animated
  - `emit` - Whether related events should be emitted
  - `force` - Force the page change
  - `handled` - Whether the request has already been handled
  - `priority` - Current override priority
  - `source` - Optional source of the override

- `page:changed`
  Emitted after a page change has completed.

  **Callback:**

  - `currentPage` - Current page index
  - `currentTranslate` - Current stage position
  - `visibleSlides` - Indexes of currently visible slides

- `page:changed:index`
  Emitted before the active page index is changed. Modules can use this event to modify or override the requested page.

  **Callback:**

  - `request` - Original requested page
  - `page` - Resolved page index
  - `currentPage` - Current page index
  - `totalPages` - Total number of pages
  - `handled` - Whether the event has been handled
  - `priority` - Current override priority
  - `source` - Optional override source

- `page:change:scroll:before`
  Emitted immediately before the stage scroll position is applied.

- `page:change:scroll:after`
  Emitted after the stage scroll position has been applied.

  Both events `page:change:scroll:before` and `page:change:scroll:after` provide:

  - `currentPage` - Current page index
  - `slidesCount` - Total number of slides
  - `currentTranslate` - Current stage position
  - `visibleSlides` - Indexes of currently visible slides
  - `isForward` - Whether the carousel is moving forward
  - `handled` - Whether the event has been handled
  - `priority` - Current override priority
  - `source` - Optional override source

- `slide:scroll`
  Emitted when a slide scroll is requested.

  **Callback:**

  * `slide` - Target slide, when available
  * `animate` - Whether scrolling should be animated
  * `specifiedPosition` - Requested stage position
  * `handled` - Whether the event has been handled
  * `priority` - Current override priority
  * `source` - Optional override source

- `drag:start:pre`
  Emitted immediately before dragging starts. Primarily useful for modules that need to adjust drag-related state.

  **Callback:**

  - `currentTranslate` - Current stage position

- `drag:start`
  Emitted when dragging starts.

- `drag:dragging`
  Emitted continuously while dragging.

  **Callback:**

  - `currentTranslate` - Current stage position
  - `delta` - Current drag distance
  - `direction` - Drag direction (`left` or `right`)
  - `slideIndexLeft` - Closest slide to the left, when available
  - `slideIndexCenter` - Closest slide to the center, when available
  - `slideIndexRight` - Closest slide to the right, when available
  - `rebase` - Whether the drag position was rebased

- `drag:end`
  Emitted when dragging ends.

- `transition:end`
  Emitted when a carousel transition finishes.

- `module:loaded`
  Emitted when a module has been loaded.

- `module:initialized`
  Emitted after a module has completed initialization.

- `module:destroyed`
  Emitted after a module has been destroyed.

- `module:unloaded`
  Emitted after a module has been unloaded.

Each module lifecycle callback provides:

- `name` - Module name / ID

## Priority-based internal events

Some internal events support priority-based overrides used by modules. Higher-priority handlers can override lower-priority ones, while equal-priority override attempts are ignored. This is mainly intended for module interoperability.

Supported events:

- `page:change:request`
- `page:changed:index`
- `page:change:scroll:before`
- `page:change:scroll:after`
- `slide:scroll`

## Legacy events

Legacy v1.x event names are still supported for backwards compatibility, but are deprecated and will be removed in the next major version. Legacy events can still be used with `carousel.on()` or configuration keys, except `onInitialize`, which must be registered with `carousel.on()` before calling `init()`.
For new projects, use the v2 namespaced events instead. When upgrading, make sure to check events API for callback changes.

- `onInitialize`    -> `carousel:initialize`
- `onInitialized`   -> `carousel:initialized`
- `onDrag`          -> `drag:start`
- `onDragging`      -> `drag:dragging`
- `onDragged`       -> `drag:end`
- `onTransitionend` -> `transition:end`
- `onChanged`       -> `page:changed`
- `onResized`       -> `stage:resized`
- `onDestroy`       -> `carousel:destroy`
- `onDestroyed`     -> `carousel:destroyed`
