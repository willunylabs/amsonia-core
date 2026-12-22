# Amsonia product site

This directory contains the Astro source for the Amsonia product pages.
A Cloudflare Worker serves [amsonia.dev](https://amsonia.dev/). Publishing
is handled separately. The AWS and Cloudflare Pages deployment workflows
in this repository are retired and should stay disabled.

Only the Next page links to the public demo. Before changing the destination
in [public-links.json](config/public-links.json), check anonymous access and
permissions, then describe the preview limits on the page. The static build
runs independently of the demo and checkout services.

## Shared Willuny visual system

Amsonia uses the same production visual language as `amsonia-web`:

- the shared five-petal Amsonia/Willuny mark from the versioned
  `public/amsonia-mark-v2.svg` asset;
- white and slate surfaces with the `#635bff` to `#7a73ff` brand gradient;
- slate typography, indigo technical labels, subtle 56-pixel grid fields, and
  restrained borders and shadows;
- the same button geometry, navigation density, content widths, focus states,
  and responsive breakpoints used by the Willuny company site.

Use the shared palette, mark, and typography. A dark indigo panel can
highlight technical content on the product site.

The SVGs in `public/artwork/affinity-web-v1/` are Affinity exports.
From `site/`, run `shasum -a 256 -c ARTWORK.sha256` to verify them against
[the recorded checksums](ARTWORK.sha256). Use a new versioned directory
when revising artwork.

## Information boundary

- `/` introduces the Amsonia product family with Next as its commercial product.
- `/platform` and its retired descendants redirect to `/next/`.
- `/next` owns the private-source Next.js starter narrative; source availability and
  license terms are confirmed by Willuny inquiry.
- `/docs` is the product-family documentation entry point.
- `/open-source` links the independently useful Core repository and examples.
- product positioning, pricing, and purchase explanations remain indexable on
  `amsonia.dev`; transaction CTAs enter the non-indexable Willuny transaction surface;
- company, publisher, blog, legal, and support content remain on `willuny.com`.
- unreleased Amsonia products do not receive indexable placeholder pages.
- retired `/core/*` and `/releases` site routes redirect to the external GitHub
  repository and are excluded from the sitemap.

## Local checks

Use Node.js 22.23.4 or newer, matching Astro’s engine requirement and CI.
From the repository root, run `make site-check`. It supplies the same test URLs
as CI and works from a fresh checkout.

`npm run check` validates configured public origins, verifies the shared logo
geometry and visual tokens, builds the static site, checks canonical metadata
and internal links, and rejects broken routes. Keep the shared logo, Open Graph
image, global tokens, header, and footer changes in the same pull request so the
production system cannot drift between surfaces.

The [cache rules](public/_headers) give hashed assets and versioned logos a
one-year immutable lifetime. For a logo change, publish a new filename and
update the HTML, favicon, and structured data together. Stable filenames
such as `og-amsonia.svg` must revalidate.
