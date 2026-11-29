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

Kit is published on npm. This repository develops against Kit `0.1.0` from the
registry; no sibling clone or Git dependency is needed for `npm ci`. Embeds is
not published yet. To install its extracted version in a host:

```sh
npm install '@plusplusoneplusplus/tiptap-kit@^0.1.0' 'git+https://github.com/plusplusoneplusplus/tiptap-embeds.git#37cf1e5'
```

Git installation builds Embeds and requires Node.js 24+, npm, and Git.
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
npm run test:release
npm run check:package
npm run pack:release
npm run check:consumer
```

`npm ci` builds through `prepare`. Builds clean `dist/`, emit JavaScript and
declarations without dangling source maps, and copy CSS. `npm run test` starts
Vitest in watch mode. `test:release` checks release guards and package rules.
`check:package` verifies exports, CSS, documentation, and npm dependency
specifications. `pack:release` writes a tarball and `package-artifact.json` with
its integrity and Git commit. `check:consumer` installs that archive outside the
checkout, checks peer resolution, types, browser bundles, and CSS with React
18.3.1 and 19.0.0, with and without optional peers and without `tiptap-react`.
Host Tiptap packages are pinned to the same tested version. None of these
commands publishes. `npm pack` remains available and builds through `prepack`.

GitHub Actions runs builds, tests, and packed-consumer checks on Linux, macOS,
and Windows using Node.js 24. Each job uploads its archive and integrity metadata. Pull requests
into `main` require all three platform checks and an up-to-date branch. These
rules also apply to administrators. Reviewer approval is optional.

## Releasing

Embeds versions independently from Kit and React. Update `package.json`,
`package-lock.json`, and [CHANGELOG.md](CHANGELOG.md) in a release PR. Until 1.0,
use minor bumps for breaking APIs: Kit `^0.1.0` does not accept `0.2.0`. When
requiring a new Kit version, publish Kit first, update its exact development
version and peer range, and rerun consumer checks. Embeds does not require the
sibling `tiptap-react` package; either downstream repo can release first.

Configure a GitHub environment named `npm` with required maintainer approval and
release-tag restrictions. Protect `v*` tags from unauthorized creation, updates,
and deletion. The workflow's environment name alone does not configure approval.

For the first publication, confirm npm scope access and account 2FA, run the
Development commands from a clean merged release commit, then authenticate and
publish the checked archive:

```sh
npm login --registry=https://registry.npmjs.org
npm publish ./plusplusoneplusplus-tiptap-embeds-0.1.0.tgz --ignore-scripts --access public --registry=https://registry.npmjs.org --tag latest
```

The initial local publication has no GitHub Actions provenance. Once the package
exists, configure its npm trusted publisher: GitHub user `plusplusoneplusplus`,
repository `tiptap-embeds`, workflow filename `publish.yml`, environment `npm`,
and **Allow npm publish**. Configure it near the next actual release; a new trust
configuration must publish successfully within two days or be recreated. After
OIDC succeeds, disallow token publishing and revoke any bootstrap tokens. Normal
releases need no `NPM_TOKEN` secret. If first-version provenance is required, use
a separately approved one-time CI bootstrap; no token fallback is implemented.

Push a version tag matching the merged manifest, such as `v0.1.1`. The `Publish`
workflow checks main ancestry and published Kit compatibility, runs three-platform
CI, waits for environment approval, and publishes the exact checked Ubuntu archive
using Node 24 and npm 11.19.1. Stable releases use `latest`; previews
(`v0.2.0-alpha.1`, `-beta.1`, or `-rc.1`) use `next`. OIDC automatically generates
provenance. A GitHub Release for an existing tag does not trigger publication.

Manual `Publish` runs require an existing tag and default to validation only.
Set `publish` true for a controlled retry. Changed tags, conflicting archive
integrity, and stable releases that would move `latest` backwards fail. An
existing identical version is skipped, but its dist-tag is still verified.
npm versions cannot be overwritten. Inspect registry state before retrying an
uncertain publish; dist-tag repair is a separate maintainer action.

After the initial release, replace the Git installation above with
`npm install @plusplusoneplusplus/tiptap-kit @plusplusoneplusplus/tiptap-embeds`.
Keep PDF worker and viewer stylesheet setup in the host as described above.
See [npm trusted publishing](https://docs.npmjs.com/trusted-publishers/).

## License

MIT. See [LICENSE](LICENSE).
