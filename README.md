# DDCarousel

![GitHub package.json version](https://img.shields.io/github/package-json/v/danaildinev/ddcarousel) ![GitHub](https://img.shields.io/github/license/danaildinev/ddcarousel)
[![Tests & Build](https://github.com/danaildinev/ddcarousel/actions/workflows/test.yml/badge.svg)](https://github.com/danaildinev/ddcarousel/actions/workflows/test.yml)

Lightweight, dependency-free carousel written in TypeScript and built for the modern web.

See it in action on [ddcarousel showcase page](https://danaildinev.github.io/ddcarousel/) or [ddcarousel demos](https://danaildinev.github.io/ddcarousel/demos.html)

**Browser compatibility**: Modern browsers with ES2022 support.

## Features
- Lightweight and dependency-free
- Multiple items per page and one-slide-per-page modes
- Horizontal, vertical and centered layouts
- Infinite / loop scrolling
- Mouse, touch and pen dragging with configurable snapping and swipe behavior
- Navigation, pagination, keyboard ad mouse wheel controls
- Autoplay with pause controls and progress indicator
- Lazy image loading with configurable preloading
- URL-based slide navigation
- Automatic height adjustment and configurable slide spacing
- Breakpoint-specific configuration
- Dynamically loaded optional modules
- Public module API for accessing and controlling features
- Namespaced event system with typed event payloads
- Detailed runtime state
- Full TypeScript support with bundled declarations
- Customizable styling through CSS variables
- ESM and UMD builds with CDN support
- Designed for modern browsers and frameworks such as React and Vue
- And more ... :)

## Getting started

This package can be installed using [npm](https://www.npmjs.com/package/ddcarousel):

```bash
npm i ddcarousel
```

Or download the [latest release](https://github.com/danaildinev/ddcarousel/releases).

You can also use ddcarousel directly from a CDN:

- [unpkg](https://unpkg.com/ddcarousel/) JS: `https://unpkg.com/ddcarousel/dist/ddcarousel.umd.min.js`
- [unpkg](https://unpkg.com/ddcarousel/) CSS: `https://unpkg.com/ddcarousel/dist/ddcarousel.min.css`
- [jsDelivr](https://www.jsdelivr.com/package/npm/ddcarousel) JS: `https://cdn.jsdelivr.net/npm/ddcarousel/dist/ddcarousel.umd.min.js`
- [jsDelivr](https://www.jsdelivr.com/package/npm/ddcarousel) CSS: `https://cdn.jsdelivr.net/npm/ddcarousel/dist/ddcarousel.min.css`

## Builds

ddcarousel provides separate builds for modern applications and direct browser usage.

See [Production output](#production-output) category for detailed builds information.

### ESM

The ESM build is recommended for npm users:

```text
dist/ddcarousel.esm.js
```

It is optimized for a smaller initial payload - optional modules are downloaded only when needed. They are split into separate files:

```text
ddcarousel-autoplay.esm.js
ddcarousel-lazyLoad.esm.js
ddcarousel-loop.esm.js
ddcarousel-mouseWheel.esm.js
ddcarousel-nav.esm.js
ddcarousel-pagination.esm.js
ddcarousel-urlNav.esm.js
```

These files are loaded automatically when their modules are required. You don't need to import them directly. If you manually host or copy the ESM distribution file, keep all module chunks alongside `ddcarousel.esm.js`.

### UMD

For traditional browser `<script>` usage, you can use the UMD build. It is self-contained and doesn't require the separate ESM module chunks. It includes the complete library in a single JavaScript file.

### Source Maps

Source maps are included only for the minified production browser assets:

```text
ddcarousel.umd.min.js.map
ddcarousel.min.css.map
```

Readable non-minified builds and ESM files do not include source maps.


### Performance

The new version 2 of ddcarousel delivers significant performance improvements over the v1.x, particularly when handling large numbers of slides. The rewritten architecture scales more efficiently, reducing execution times by **up to 92%** in benchmarks with 500 slides.

**Performance improvements compared to v1.x:**

| Benchmark | 20 slides | 50 slides | 100 slides | 200 slides | 500 slides |
|---|---:|---:|---:|---:|---:|
| Initialize with default configuration | 40.7% | 56.9% | 68.4% | 80.8% | 91.5% |
| Initialize with all modules enabled | 19.5% | 41.2% | 57.4% | 73.2% | 85.8% |
| Changing slides | -19.8% | 12.2% | 16.3% | 33.8% | 59.4% |
| Resize-triggered updates | -3.0% | 32.6% | 52.5% | 71.5% | 87.1% |

*Percentages represent reductions in average execution time. Negative values indicate slower execution. Benchmarks used 5 warmups and 40 measured iterations per scenario. Results may vary depending on the environment and configuration.*

[View full benchmark results](./bench/results/v1-vs-v2.txt)

## Usage

### HTML structure

Create a container with `ddcarousel` class and place your slides directly inside it:

```html
<div class="ddcarousel my-carousel">
    <div>Slide 1</div>
    <div>Slide 2</div>
    <div>Slide 3</div>
    <div>Slide 4</div>
    <div>Slide 5</div>
</div>
```

The carousel will use the elements inside the container as slides.

### ESM / Modern bundler

When using ddcarousel through npm or a modern bundler:

```ts
import ddcarousel from "ddcarousel";

const carousel = ddcarousel({
    container: ".my-carousel",
    items: 3,
});
```

You can also import and create the `Carousel` class directly:

```ts
import { Carousel } from "ddcarousel";

const carousel = new Carousel({
    container: ".my-carousel",
    items: 3,
});
```

Import the stylesheet as well:

```ts
import "ddcarousel/ddcarousel.css";
// ... or use the minified stylesheet
import "ddcarousel/ddcarousel.min.css";
```

The previous `ddcarousel/dist/ddcarousel.css` and `ddcarousel/dist/ddcarousel.min.css` paths are also supported for compatibility.

### UMD

For direct browser usage, include the CSS and UMD JavaScript build. You can use CDN or self-hosted files:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/ddcarousel/dist/ddcarousel.min.css">

<script src="https://cdn.jsdelivr.net/npm/ddcarousel/dist/ddcarousel.umd.min.js"></script>
```

Then initialize the carousel:

```html
<script>
    const carousel = ddcarousel({
        container: ".my-carousel",
        items: 3,
    });

    carousel.ready.catch(console.error);
</script>
```

### Direct ESM

The ESM build can also be used directly in modern browsers without a bundler.

This is useful when you want to self-host ddcarousel, quickly test it in the browser, or use native JavaScript modules in a simple project without npm, Vite, Webpack or another bundler. I also use this approach for quick development testing with the built-in dev server and custom HTML files inside the `testing` directory.

```html
<link rel="stylesheet" href="./ddcarousel.css">

<script type="module">
    import ddcarousel from "./ddcarousel.esm.js";

    const carousel = ddcarousel({
        container: ".my-carousel",
    });

    await carousel.ready;
</script>
```
When using the ESM build directly, keep `ddcarousel.esm.js` and all generated `ddcarousel-*.esm.js` module chunks in the same directory. Optional modules are loaded dynamically when needed. The page must also be served through a web server rather than opened directly with `file://`.

### Initialize later

A carousel instance can be created without configuration and initialized later:

```ts
import { Carousel } from "ddcarousel";

const carousel = new Carousel();
carousel.init({
    container: ".my-carousel",
    items: 3,
});
```

This is also useful when you need to register events before initialization, such as `carousel:initialize`:

```ts
import { Carousel, EVENTS } from "ddcarousel";

const carousel = new Carousel();

carousel.on(EVENTS.INITIALIZE, () => {
    console.log("Initializing...");
});

carousel.init({
    container: ".my-carousel",
    items: 3,
});
```

### Wait for initialization

Optional modules may be loaded asynchronously. Use `carousel.ready` when you need to wait until the carousel and its modules are fully initialized:

```ts
const carousel = ddcarousel({
    container: ".my-carousel",
    items: 3,
    autoplay: true,
});

await carousel.ready;

console.log("Carousel is ready");
```

### TypeScript

ddcarousel includes bundled TypeScript declarations and exports public types for configuration, state, events, event payloads, and modules.

```ts
import type {
    // Carousel
    CarouselConfig,
    CarouselStatus,
    CarouselState,
    CarouselStatusConfig,
    ClosestSlideIndexes,
    ClosestSlideDirection,

    // Events
    CarouselEvents,
    CarouselOnEvents,
    LegacyCarouselEvents,
    PageChangePayload,
    PageChangeScrollPayload,
    ModuleEventPayload,
    PriorityPayload,

    // Core
    Config,
    Events,
    Module,
    ModuleContext,
    ModuleStyle,
    BaseModule,
    ModuleId,
    CarouselModuleMap,

    // Modules
    Autoplay,
    AutoplayConfig,
    MouseWheel,
    MouseWheelConfig,
    Nav,
    Pagination,
    LazyLoad,
    LazyLoadConfig,
    Loop,
    UrlNav
} from "ddcarousel";
```

This provides type-safe configuration, event callbacks, carousel state, and module APIs when using TypeScript.

Module classes are exported as types only. Their implementations are loaded dynamically when needed, preserving the lightweight core bundle. 

Runtime constants and classes can be imported separately:
```ts
import ddcarousel, {
    Carousel,
    EVENTS,
    EVENTS_AUTOPLAY,
    LEGACY_EVENT_MAP,
    PRIORITY,
    DragSnapMode
} from "ddcarousel";
```


## API reference

- [Configuration](https://github.com/danaildinev/ddcarousel/blob/master/docs/config.md#config)
- [Modules](https://github.com/danaildinev/ddcarousel/blob/master/docs/modules.md#modules)
- [Methods](https://github.com/danaildinev/ddcarousel/blob/master/docs/methods.md#methods)
- [Events](https://github.com/danaildinev/ddcarousel/blob/master/docs/events.md#events)

## Styling

ddcarousel includes default styles and can be customized using CSS variables without modifying the library files. Override the variables on `:root` to apply styles globally:

```css
:root {
    --ddcarousel-dot-size: 10px;
    --ddcarousel-dot-radius: 50%;
}
```
Or scope them to a specific carousel. This allows multiple carousel instances on the same page to use different styles:

```css
.my-carousel {
    --ddcarousel-nav-color: #fff;
    --ddcarousel-dot-color-active: #4f46e5;
}
```

Available customization options:
- `--ddcarousel-bg-color` - Carousel background.
- `--ddcarousel-nav-color` - Navigation button/icon color.
- `--ddcarousel-nav-font-size` - Navigation text size when using custom text instead of the default SVG icons.
- `--ddcarousel-nav-margin` - Navigation left and right buttons margin
- `--ddcarousel-url-nav-color` - Default URL navigation text color.
- `--ddcarousel-url-nav-color-active` - Active URL navigation text color.
- `--ddcarousel-pagination-bottom` - Vertical position of pagination dots from the bottom of the stage.
- `--ddcarousel-dot-size` - Pagination dot size.
- `--ddcarousel-dot-spacing` - Space between pagination dots.
- `--ddcarousel-dot-color` - Inactive pagination dot color.
- `--ddcarousel-dot-color-active` - Active pagination dot color.
- `--ddcarousel-dot-radius` - Pagination dot border radius.
- `--ddcarousel-autoplay-animation` - CSS animation used by the autoplay progress indicator.
- `--ddcarousel-autoplay-bar-color` - Autoplay progress bar color.
- `--ddcarousel-autoplay-bar-height` - Autoplay progress bar height.
- `--ddcarousel-autoplay-speed` - Autoplay progress animation duration. This value is controlled internally based on the configured autoplay speed.
- `--ddcarousel-transition-easing` - Controls the easing function used by slide transitions.
- `--ddcarousel-auto-height-duration` -  Duration of auto-height transitions
- `--ddcarousel-auto-height-easing` - Easing function used for auto-height transitions

### Fullscreen layouts

ddcarousel can power more than traditional content sliders. Enable `fullPage` to make the carousel occupy the entire viewport and use each item as a full-page section.

## Building

1. Install dependencies
```bash
npm install
```
2. Use available npm scripts:

    Build & Development: 
    - `npm run build:all` - Create the full production build, generate and bundle TypeScript declarations, then clean up temporary type files
    - `npm run build:prod` - Create the production JavaScript and CSS builds with Webpack
    - `npm run build:dev` - Start the development server and watcher using the testing directory
    - `npm run build:types` - Generate TypeScript declaration files
    - `npm run type-check` - Run TypeScript type checking without emitting files
    - `npm run bundle:types` - Bundle TypeScript declarations using API Extractor
    - `npm run clean:types` - Remove temporary generated type files

    Production builds are generated in the `dist` directory.

    Showcase:
    - `npm run site:watch:css` - Watch and compile showcase and demos SCSS files
    - `npm run site:build` - Build production assets and prepare the showcase website

    Testing:
    - `npm test` - Run the Vitest test suite
    - `npm run check:size` - Check generated build file sizes


### Bundle size

DDCarousel keeps its ESM core lightweight and loads optional modules dynamically when needed at roughly **~30 KB raw / ~10 KB gzip** for the ESM core + minified CSS. 

The UMD build includes all features in a single browser-ready bundle. Optional ESM module chunks are loaded only when needed about **1–4 KB each**.

*Sizes are approximate and may vary slightly between releases.*

### Development build

`npm run build:dev` uses the `src/testing` directory as a local testing playground and builds the development ESM module and CSS there.

You can manually create an `index.html` file inside `src/testing`, add your own carousel HTML structure and use it to test the ESM build directly in the browser while developing.

The development server watches for source changes and rebuilds and reloads the page automatically.

### Production output

The final production package includes:

| File                    | Information                | Source Map |
| ----------------------- | -------------------------- | ---------- |
| `ddcarousel.esm.js`     | Modern ESM core            | ❌         |
| `ddcarousel-*.esm.js`   | Optional ESM modules       | ❌         |
| `ddcarousel.umd.js`     | Readable UMD browser build | ❌         |
| `ddcarousel.umd.min.js` | Minified UMD browser build | ✔️        |
| `ddcarousel.css`        | Readable CSS               | ❌         |
| `ddcarousel.min.css`    | Minified CSS               | ✔️        |
| `ddcarousel.d.ts`       | TypeScript declarations    | —          |

## Migrating from v1.x

v2.0 includes several breaking API changes, including renamed configuration options, a new namespaced event system, async initialization, a new module API,
updated browser build filenames and lifecycle changes.

Legacy event names remain temporarily supported, but use the new v2 event payloads.

See [CHANGELOG.md](./CHANGELOG.md) for all breaking changes.

## Contributing

Contributions are welcome! If you would like to report a bug, suggest a feature, improve the documentation, or contribute code, please read the [Contributing Guide](./CONTRIBUTING.md).

Following the contribution guidelines helps keep the project consistent and makes changes easier to review, test, and maintain.

Thank you in advance for taking the time to follow these guidelines and, most importantly, for choosing to contribute to the project. Any help is greatly appreciated! :)

## ❤️ Support

If you like **ddcarousel** and find it useful, consider supporting its development and maintenance! Every contribution is greatly appreciated and helps keep my project growing. 😊

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/C1W52AD0X6)

*Please mention **ddcarousel** in your donation message so I know which project you're supporting. If you'd like to be publicly acknowledged as a supporter, include your GitHub username and permission to list it in your donation message.*

## License

The code is released under the [MIT License](https://github.com/danaildinev/ddcarousel/blob/master/LICENSE).

:)
