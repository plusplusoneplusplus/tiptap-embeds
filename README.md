# Tiptap Embeds

Media extensions and React viewers for Tiptap: Google Maps, YouTube, PDFs, and
paper links. Built on [Tiptap Kit](https://github.com/plusplusoneplusplus/tiptap-kit),
with no dependency on CoC. It can be used with your own Tiptap React editor or
[Tiptap React](https://github.com/plusplusoneplusplus/tiptap-react).

## Install

```sh
npm install @plusplusoneplusplus/tiptap-kit @plusplusoneplusplus/tiptap-embeds
```

Needs an ESM-capable browser bundler with CSS support, and React 18.3.1 or 19.
Tiptap is a peer dependency; keep all `@tiptap/*` packages on one compatible
version (tested with 3.31.3).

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

```sh
npm ci                   # also builds
npm run test:run
npm run test:release     # release guards and package rules
npm run check:package    # exported files and docs
npm run pack:release     # writes the archive
npm run check:consumer   # installs that archive in a temporary project and checks it
```

CI runs all of these on Linux, macOS and Windows with Node.js 24, and `main` requires all three.

## Releasing

Each Tiptap package is versioned on its own. Until 1.0, a minor bump may break the API, and `^0.1.0` does not accept `0.2.0`. When a new Kit version is needed, publish Kit first and update the Kit version and peer range here.

1. Merge a PR that bumps `package.json`, `package-lock.json` and [CHANGELOG.md](CHANGELOG.md).
2. Tag that commit on `main` with `v<version>` and push the tag. Stable versions get the `latest` dist-tag; `-alpha.n`, `-beta.n` and `-rc.n` get `next`.
3. The `Publish` workflow validates the tag on all platforms, waits for approval in the `npm` environment, and publishes the checked archive with npm trusted publishing (no token).

To validate without publishing, run `Publish` by hand on an existing tag. Set `publish` to true to retry a failed publish. npm versions can't be overwritten, so check the registry before retrying.

## License

MIT. See [LICENSE](LICENSE).
