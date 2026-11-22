# idiomark.org wiki

This repo hosts [idiomark.org](https://idiomark.org) — the Idiomark org site. Static GitHub Pages: plain HTML + CSS, no build step, served from the repo root. The format documentation lives elsewhere; this wiki is intentionally slim.

## Where things live

- **Website:** [idiomark.org](https://idiomark.org) (source: [idiomark/idiomark.github.io](https://github.com/idiomark/idiomark.github.io))
- **Format, spec, and docs:** the [idiomark/idiomark wiki](https://github.com/idiomark/idiomark/wiki) — start at [Home](https://github.com/idiomark/idiomark/wiki/Home)
- **Spec:** [`spec/v1`](https://github.com/idiomark/idiomark/tree/main/spec/v1) (stable) and [`spec/v2`](https://github.com/idiomark/idiomark/tree/main/spec/v2) (draft) in the main repo
- **Issues:** [github.com/idiomark/idiomark/issues](https://github.com/idiomark/idiomark/issues)

## About the site repo

Plain HTML + CSS. Brand assets in `assets/` (Ink `#1C1B19`, Seal `#B8402A`, Paper `#F3EEE4`). Deploy is push-to-`main`; the `ci-gate` workflow checks internal links and brand tokens before merge. See the repo [README](https://github.com/idiomark/idiomark.github.io#readme).

License: [MIT](https://github.com/idiomark/idiomark.github.io/blob/main/LICENSE) © Jordan Newell.
