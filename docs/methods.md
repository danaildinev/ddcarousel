# Methods

- `init(config)` - Initialize the carousel with the default config or user configuration provided as a parameter. It returns a promise, so it can be awaited with `await carousel.init(config)` when you need to wait for initialization and module loading to complete.

- `destroy(restoreSlides)` - Destroy the carousel. Slides are restored by default. Use `false` to skip restoring the original slides. A destroyed instance cannot be initialized again. Create a new instance instead.

- `prevPage()` - Go to the previous page

- `nextPage()` - Go to the next page

- `changePage(id, animate);` - Go to a specified zero-based page index. The optional second parameter controls whether the page change is animated.

- `on(event, callback)` - Register an event listener. Supports built-in, legacy and custom event names.

- `module(moduleId)` - Get an initialized module instance by its ID.

- `loadModule(moduleId)` - Manually load and initialize a module.

- `unloadModule(moduleId)` - Manually unload a module.

- `getStatus()` - Get detailed information about the current carousel state. See [Events](./events.md#available-events) section for a full `CarouselStatus` breakdown

- `getCurrentPage()` - Get the current zero-based page index (`0` is the first page).

- `getTotalPages()` - Get the total number of pages (not the last page index).

- `getTotalSlides()` - Get the total number of slides

**Info about page indexing:** Page indexes are zero-based, while `totalPages` represents the actual page count. For example, if a carousel with 8 pages has valid page indexes from `0` to `7`, then `getTotalPages()` returns `8`.

## Ready promise

- `ready` - Promise that resolves when carousel initialization and module loading are complete.
```ts
const carousel = ddcarousel({
    container: ".my-carousel"
});

await carousel.ready;
```

You can also initialize a carousel async:
```ts
const carousel = new Carousel();

await carousel.init({
    container: ".my-carousel"
});
```
