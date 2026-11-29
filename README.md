# Tiptap Embeds

Media extensions and React viewers for Tiptap: Google Maps, YouTube, PDFs, and
paper links. Built on [Tiptap Kit](https://github.com/plusplusoneplusplus/tiptap-kit),
with no dependency on CoC. It can be used with your own Tiptap React editor or
[Tiptap React](https://github.com/plusplusoneplusplus/tiptap-react).

## Get started

```sh
git clone https://github.com/plusplusoneplusplus/tiptap-embeds.git
cd tiptap-embeds
npm ci
```

These packages are not published to npm yet. The development dependency on Kit
is pinned to a GitHub commit; no sibling clone is required. To install in a host:

```sh
npm install 'git+https://github.com/plusplusoneplusplus/tiptap-kit.git#4c92499989e3a1783cbfcdf6ed6d7b94962aec93' 'git+https://github.com/plusplusoneplusplus/tiptap-embeds.git#37cf1e5'
```

Git installation builds the packages and requires Node.js 24+, npm, and Git.
Use an ESM-capable browser bundler with CSS support. React and React DOM support
version 18.3.1 or 19. Keep host `@tiptap/*` packages on one compatible version;
this repository tests with Tiptap 3.31.3 and React 18.3.1.

## Add media extensions

```ts
import { MapBlock } from '@plusplusoneplusplus/tiptap-embeds/map';
import { YouTubeEmbedDecorationExtension } from '@plusplusoneplusplus/tiptap-embeds/youtube';
import '@plusplusoneplusplus/tiptap-embeds/styles.css';

export const mediaExtensions = [MapBlock, YouTubeEmbedDecorationExtension];
```

Add `mediaExtensions` to your Tiptap editor's extensions. With the sibling
`RichEditor`, pass them through its `extensions` prop. Keep `rich-editor` on the
editor's root element so the embed stylesheet applies. `.dark` on an ancestor
enables dark styles. The host owns its editor, layout, document storage, popup
UI, network access, and content security policy for external frames.

## PDF rendering

The `/pdf` subpath requires the optional `pdfjs-dist` peer (compatible range
`^4.10.38`). It exports `PdfBlock`, `createPdfBlock`, `PdfJsRenderer`,
`renderPdfDocument`, URL classification, and sizing helpers.

```tsx
import { createPdfBlock, PdfJsRenderer } from '@plusplusoneplusplus/tiptap-embeds/pdf';

export const HostPdfBlock = createPdfBlock({
  renderViewer: ({ href, label, height, onError }) => (
    <PdfJsRenderer
      url={href}
      label={label}
      height={height}
      workerSrc="/pdf.worker.js"
      onError={onError}
    />
  ),
});
```

Register `HostPdfBlock` in the editor's extensions. Bundle or copy the worker
from the same installed `pdfjs-dist` version and serve it at the supplied
`workerSrc` URL; `/pdf.worker.js` is a host-provided example, not a packaged URL.
The host must provide pdf.js viewer and text-layer styles. The package's
stylesheet covers the editor's map/PDF block shells. Without `renderViewer`,
`PdfBlock` uses an iframe. `createPdfBlock` also accepts URL classification,
desktop detection, overlay, and toolbar-action hooks. Full-window actions are
injected through extension options.

## Import paths

| Subpath | Purpose |
| --- | --- |
| `/urls` | Map, PDF, and YouTube URL helpers |
| `/map` | `MapBlock` |
| `/youtube` | YouTube decoration extension and popup player |
| `/pdf` | PDF extension, pdf.js renderer, URL and size helpers |
| `/paper` | Paper-link decorations and arXiv URL helper |
| `/markdown` | Map and PDF Markdown codec extensions |
| `/styles.css` | Map and PDF block shell styles |

`/pdf` and `/markdown` are excluded from the root exports so optional peers are
loaded only when those subpaths are used. `/markdown` requires `marked` and
`turndown` and supplies `mapMarkdownExtension` and `pdfMarkdownExtension` for
Kit's `createMarkdownCodec({ extensions: [...] })`. Paper detection hooks let
the host provide its own paper service; this package does not ingest papers or
store annotations.

## Development

Use Node.js 24 or later and npm. From this repository:

```sh
npm ci
npm run build
npm run test:run
npm run check:package
npm pack
```

`npm ci` runs the build through `prepare`. Build output and declarations go to
`dist/`. `npm run test` starts Vitest in watch mode. `check:package` checks that
every exported JavaScript, declaration, and stylesheet is included in the npm
archive, along with the license. `npm pack` creates a local package archive;
it does not publish to npm.

GitHub Actions runs builds, tests, and package checks on Linux, macOS, and
Windows using Node.js 24. Each job uploads its package archive. Pull requests
into `main` require all three platform checks and an up-to-date branch. These
rules also apply to administrators. Reviewer approval is optional.

## License

MIT. See [LICENSE](LICENSE).
