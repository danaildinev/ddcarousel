# Modules

ddcarousel includes optional modules that are loaded only when needed.
Each module has a unique ID that can be used to get module instance, load or unload it.

Modules are exported as TypeScript types only, keeping optional module implementations out of the core bundle until they are needed.

You can access a loaded module using `carousel.module()`. In TypeScript, specify the module type for full type checking and autocompletion.

```ts
import type { Autoplay } from "ddcarousel";

const autoplay = carousel.module<Autoplay>("autoplay");

autoplay.start();
autoplay.stop();
```

You can also load or unload modules manually:
```ts
await carousel.loadModule("autoplay");
await carousel.unloadModule("autoplay");
```

Note: `carousel.module()` returns an existing module instance and throws an error if the module is not loaded.
It does not load modules automatically. Use `loadModule()` to load a module at runtime.

Modules enabled through configuration are loaded automatically (for example: `nav: true`). They may also be loaded or destroyed automatically when related configuration changes, for example responsive breakpoint changes on page resize.

Module-specific configuration options use the module ID as a prefix, for example `autoplaySpeed`, `lazyLoadPreload` and `navPrevContent`.

## Navigation

Shows previous and next navigation buttons.
Module ID: `nav`

- `nav` - Enable navigation (boolean, default: `false`)

- `navPrevContent` - Previous button content (string, default: svg icon)

- `navNextContent` - Next button content (string, default: svg icon)

## Pagination

Page navigation indicators.
Module ID: `pagination`

- `pagination` - Enable pagination (boolean, default: `false`)

## Autoplay

Automatically changes pages.
Module ID: `autoplay`

- `autoplay` - Enable autoplay (boolean, default: `false`)

- `autoplaySpeed` - Autoplay interval in milliseconds (number, default: `5000`)

- `autoplayProgress` - Show autoplay progress bar (boolean, default: `true`)

- `autoplayPauseOnTabHidden` - Pause when the browser tab is hidden (boolean, default: `true`)

- `autoplayPauseHover` - Pause on hover or touch (boolean, default: `false`)

### Methods

- `start()` - Start autoplay

- `stop()` - Stop autoplay

### Events
`import { EVENTS_AUTOPLAY } from "ddcarousel";`

- `EVENTS_AUTOPLAY.STARTED` (`module:autoplay:started`) - Emitted when autoplay starts

- `EVENTS_AUTOPLAY.STOPPED` (`module:autoplay:stopped`) - Emitted when autoplay stops

## Lazy Load

Lazy loads images in visible and upcoming/neighbour slides.
Module ID: `lazyLoad`

- `lazyLoad` - Enable lazy loading (boolean, default: `false`)

- `lazyLoadPreload` - Preload upcoming slides (boolean, default: `false`)

- `lazyLoadPreloadSlides` - Number of slides to preload (number, default: `1`)

## URL Navigation

Creates navigation based on slide IDs and titles.
Module ID: `urlNav`

- `urlNav` - Enable URL navigation (boolean, default: `false`)

- `urlNavContainer` - Custom URL navigation container

Slides used with URL Navigation must include `data-id` and `data-title`.

```html
<div data-id="slide-1" data-title="Slide 1">...</div>
```

### Methods

- `goToUrl(name, enableAnim)` - Change the current page to the slide matching the specified name.

## Loop

Enables loop/infinite scrolling
Module ID: `loop`

* `loop` - Enable loop mode (boolean, default: `false`)

## Mouse wheel

Navigate between carousel pages using the mouse wheel or trackpad.

- `mouseWheel` - Enables page navigation using the mouse wheel or trackpad. (boolean, default: `false`)

- `mouseWheelThreshold` - Minimum wheel movement required before changing page. (number, default: `40`)

- `mouseWheelDelay` - Additional cooldown after the page transition finishes before another wheel navigation is allowed. The current slide transition must also finish first. Set to `0` to unlock immediately after the transition ends. (numberm, default: `0`)
