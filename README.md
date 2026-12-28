# Christmas Shop

A two-page Christmas gift shop built from a Figma design for the [RS School JS/Frontend course](https://github.com/rolling-scopes-school/js-fe-course-en/blob/main/tasks/christmas-shop/christmas-shop.md).
Part 1 is the fixed layout ([task and criteria](https://github.com/rolling-scopes-school/js-fe-course-en/blob/main/tasks/christmas-shop/christmas-shop-part1.md)); parts 2 and 3 add the responsive layout and the interactivity.

## Stack

- HTML, SCSS (compiled with Dart Sass, source maps on)
- [modern-normalize](https://github.com/sindresorhus/modern-normalize)
- No frameworks, no UI libraries, no jQuery

## How to run

1. Clone the repo and open the folder.
2. Install dependencies: `npm i`
3. Compile styles and watch for changes: `npm run watch`
4. Open `index.html` in the browser (or use Live Server in VS Code).

## Structure

- `index.html` – home page
- `gifts.html` – gifts page
- `scss/` – styles: `_normalize`, `_variables` (style guide), `_base` (typography and layout), `_buttons`
- `css/` – compiled CSS and source map (do not edit by hand)
- `assets/` – images and icons (favicon in `assets/favicon/`)

## Deploy

[](https://andriiiladii.github.io/christmas-shop/)
