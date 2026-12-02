<!-- title -->

# @kitschpatrol/vite-plugin-tldraw

<!-- /title -->

<!-- badges -->

[![NPM Package @kitschpatrol/vite-plugin-tldraw](https://img.shields.io/npm/v/@kitschpatrol/vite-plugin-tldraw.svg)](https://www.npmjs.com/package/@kitschpatrol/vite-plugin-tldraw)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/license/mit)
[![CI](https://github.com/kitschpatrol/vite-plugin-tldraw/actions/workflows/ci.yml/badge.svg)](https://github.com/kitschpatrol/vite-plugin-tldraw/actions/workflows/ci.yml)

<!-- /badges -->

<!-- description -->

**Vite plugin enabling module-like import of local tldraw .tldr files with automatic conversion to SVG or PNG.**

<!-- /description -->

> [!NOTE]
>
> **This package has been superseded by [@kitschpatrol/unplugin-tldraw](https://github.com/kitschpatrol/unplugin-tldraw)**, which offers similar functionality across a much wider variety of build tools.
>
> The vite-plugin-tldraw package will receive periodic security updates, but the unplugin-tldraw package is recommended for any new users and will be the site of any future feature development.

## Overview

**A [Vite](https://vitejs.dev) plugin to automate the import and conversion of local [tldraw](https://tldraw.dev) `.tldr` files into SVG or PNG image assets.**

This allows `.tldr` files to be imported just like regular `.webp`, `.jpeg` etc. files in Vite-powered projects:

```ts
// Main.ts
import tldrImage from './test/assets/test-sketch.tldr'

const body = document.querySelector<HTMLDivElement>('body')
if (body) {
  body.innerHTML = `<img src="${tldrImage}" />`
}
```

The above transforms `./test/assets/test-sketch.tldr` into `./test/assets/test-sketch-{hash}.svg`, caches the output file, and then returns an SVG URL ready to be passed to an `img` element's `src` attribute.

The plugin provides a global configuration object to customize of several aspects of the conversion process, and also allows overrides on a per-import basis via query parameters on the asset import path, e.g.:

```ts
import tldrImage from './test/assets/test-sketch.tldr?format=png&tldr'
```

_For lower-level processing of `.tldr` files in Node projects or via the command line, please see [@kitschpatrol/tldraw-cli](https://github.com/kitschpatrol/tldraw-cli)._

## Installation

<!-- dependencies -->

### Dependencies

- [Node.js](https://nodejs.org/) 22.22.2 or newer (specifically `^22.22.2 || ^24.0.0 || >=26.0.0`)
- [vite](https://www.npmjs.com/package/vite) `^2.0.0 || ^3.0.0 || ^4.0.0 || ^5.0.0 || ^6.0.0 || ^7.0.0 || ^8.0.0` _(peer dependency)_

<!-- /dependencies -->

### 1. Install the plugin package

Assuming you're starting with a Vite project of some flavor:

<!-- install({ dev: true, heading: false }) -->

Add it to your project as a development dependency:

```sh
npm install --save-dev @kitschpatrol/vite-plugin-tldraw
```

<!-- /install -->

### 2. Add the plugin to your `vite.config` file

```ts
// Vite.config.ts
import tldraw from '@kitschpatrol/vite-plugin-tldraw'
import { defineConfig } from 'vite'

export default defineConfig({
  plugins: [tldraw()],
})
```

### 3. Configure TypeScript

_Skip this step if you're using plain JavaScript._

Add the extension declarations to your [types](https://www.typescriptlang.org/tsconfig#types) in tsconfig.json:

```json
{
  "compilerOptions": {
    "types": ["@kitschpatrol/vite-plugin-tldraw/client"]
  }
}
```

Alternately, you can add a triple-slash package dependency directive to your global types file (e.g. `env.d.ts` or similar):

```ts
/// <reference types="@kitschpatrol/vite-plugin-tldraw/client" />
```

This step should take care of errors like:

```sh
Cannot find module './test/assets/test-sketch.tldr' or its corresponding type declarations.ts(2307)
```

## Usage

Save your tldraw project to a `.tldr` file.

Add it to your project, most likely in an `assets` folder.

Then simply import the `.tldr` file to get a working asset URL:

```ts
// Example.ts
import tldrImage from './test/assets/test-sketch.tldr'

// Logs a working SVG URL
console.log(tldrImage)
```

See the sections below for additional conversion options.

## Plugin Options

`vite-plugin-tldraw` inherits most of the configuration flags available in [@kitschpatrol/tldraw-cli](https://github.com/kitschpatrol/tldraw-cli#command-line-usage).

### `TldrawPluginOptions`

| Key                   | Type                 | Description                                                                                                                                                                                                                                                   | Default             |
| --------------------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- |
| `defaultImageOptions` | `TldrawImageOptions` | Default options object for all the image conversion process. See section below for more detail.                                                                                                                                                               | _See section below_ |
| `cacheEnabled`        | `boolean`            | Caches generated image files. Hashes based on the source `.tldr` content _and_ any TldrawImageOptions or import query parameters ensure the cache regenerates as needed. Cached files are stored in Vite's `config.cacheDir` (usually `/node_modules/.vite`). | `true`              |
| `returnMetadata`      | `boolean`            | Returns an object with some extra details on the image instead of a plain path string. Occasionally useful for integration with other platforms.                                                                                                              | `false`             |
| `verbose`             | `boolean`            | Log information about the conversion process to the console.                                                                                                                                                                                                  | `false`             |

### `TldrawImageOptions`

| Key           | Type             | Description                                                                                                                                      | Default |
| ------------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------- |
| `format`      | `"png" \| "svg"` | Output image format.                                                                                                                             | `"svg"` |
| `transparent` | `boolean`        | Output image with a transparent background.                                                                                                      | `false` |
| `dark`        | `boolean`        | Output a dark theme version of the image.                                                                                                        | `false` |
| `stripStyle`  | `boolean`        | Remove `<style>` elements from SVG output, useful to lighten the load of embedded fonts or if you are providing your own stylesheet for the SVG. | `false` |
| `padding`     | `number`         | Set a specific padding amount around the exported image. Omit to trim to the visual content bounds.                                              | `auto`  |
| `scale`       | `number`         | Set a sampling factor for raster image exports.                                                                                                  | `1`     |

### Plugin options example

Configure the plugin to always generate PNGs with a transparent background, and to log conversion details:

```ts
// Vite.config.ts
import tldraw from '@kitschpatrol/vite-plugin-tldraw'
import { defineConfig } from 'vite'

export default defineConfig({
  plugins: [
    tldraw({
      defaultImageOptions: {
        format: 'png',
        transparent: true,
      },
      verbose: true,
    }),
  ],
})
```

The `@kitschpatrol/vite-plugin-tldraw` also exports `TldrawPluginOptions` and `TldrawImageOptions` types for your convenience.

## Import path options

Import directives may include query parameters to set image conversion options on a per-import basis.

Query parameters take precedence over `TldrawPluginOptions` set at plugin instantiation in your `vite.config.ts`.

_Note: Due to [constraints in TypeScript's module declaration wildcards](https://github.com/microsoft/TypeScript/issues/38638), the import path must be suffixed with `&tldr` or `&tldraw` when query parameters are used._

### Additional query parameter options

In addition to all `TldrawImageOptions`, query parameters also accept additional options for selecting specific parts of a sketch:

| Key     | Type                  | Description                                                                                                                                                                              | Default     |
| ------- | --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| `frame` | `string \| undefined` | When defined, outputs only a specific frame from the `.tldr` file. Provide either the frame name or its shape ID, e.g. `Frame 1`. Slugified frame names will also match, e.g. `frame-1`. | `undefined` |
| `page`  | `string \| undefined` | When defined, outputs only a specific page from the `.tldr` file. Provide either the page name or its page ID, e.g. `Page 1`. Slugified page names will also match, e.g. `page-1`.       | `undefined` |

### Import path query parameter examples

```ts
// Example.ts
import tldrImageFrame from './test/assets/test-sketch-three-frames.tldr?frame=frame-1&tldr'
import tldrImageDark from './test/assets/test-sketch.tldr?dark=true&tldr'
import tldrImagePng from './test/assets/test-sketch.tldr?format=png&tldr'
import tldrImageTransparentPng from './test/assets/test-sketch.tldr?format=png&transparent=true&tldr'

// Logs a PNG URL
console.log(tldrImagePng)

// Logs a dark-mode SVG URL
console.log(tldrImageDark)

// Logs a transparent-background PNG URL
console.log(tldrImageTransparentPng)

// Logs an SVG URL for "Frame 1" in the source `.tldr`
console.log(tldrImageFrame)
```

## Implementation notes

This tool is not a part of the official tldraw project.

Behind the scenes, the plugin calls [@kitschpatrol/tldraw-cli](https://github.com/kitschpatrol/tldraw-cli)'s Node API to generate image files from `.tldr` files, and then passes the resulting URL as the value of the module import.

Because [`tldraw-cli`](https://github.com/kitschpatrol/tldraw-cli) relies on the browser automation tool [Puppeteer](https://pptr.dev) for its output, conversion can be a bit slow (on the order of a second or two), so by default generated image assets are cached to expedite subsequent builds.

The tldraw project evolves very quickly. This plugin is somewhat brittle because tldraw.com, the tldraw library, the `.tldr` file format, and my underlying cli export tool must all be in harmonious alignment for exports to work.

During development, images are served from the cache, and when Vite builds for production the image files are bundled into the output with a hashed filename to simplify cache busting.

## The future

Support across bundlers is now provided by [@kitschpatrol/unplugin-tldraw](https://github.com/kitschpatrol/unplugin-tldraw), built on [unplugin](https://unplugin.unjs.io/).

I'm consciously releasing this tool under the `@kitschpatrol` namespace on NPM to leave the `vite-plugin-tldraw` package name available to the core tldraw project.

## References

Some links and issues from development are retained for my own reference below:

**TypeScript module query parameter compatibility:**

- <https://github.com/microsoft/TypeScript/issues/38638>
- <https://www.typescriptlang.org/docs/handbook/modules/reference.html#ambient-modules>
- <https://github.com/JonasKruckenberg/imagetools/issues/70>
- <https://github.com/JonasKruckenberg/imagetools/issues/160>

**Vite asset plugin approach:**

- <https://github.com/vitejs/vite/discussions/7515>
- <https://liana.one/custom-language-plugin-for-vite>
- <https://github.com/UstymUkhman/vite-plugin-glsl>

**Vite asset Path issues:**

- <https://github.com/vitejs/vite/issues/2394>
- <https://github.com/vitejs/vite/issues/1997>

<!-- development-dependencies({ headingLevel: 2 }) -->

## Development dependencies

- [Node.js](https://nodejs.org/) ^24.16.0 || >=26.3.0
- [pnpm](https://pnpm.io/) 12.25.1

<!-- /development-dependencies -->

## Maintainers

[kitschpatrol](https://github.com/kitschpatrol)

<!-- footer -->

## Contributing

[Issues](https://github.com/kitschpatrol/vite-plugin-tldraw/issues) are welcome and appreciated.

Please open an issue to discuss changes before submitting a pull request. Unsolicited PRs are unlikely to be merged.

This repository uses [ksc](https://github.com/kitschpatrol/shared-config) to handle linting and formatting with the usual tools, plus [mdat](https://github.com/kitschpatrol/mdat) for readme placeholder expansion, and [chagent](https://github.com/kitschpatrol/chagent) to maintain the [changelog](changelog.md).

## License

[MIT](license.txt) © [Eric Mika](https://ericmika.com)

<!-- /footer -->
