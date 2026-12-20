# Contract Bridge Auctioneer

A browser-only auction explainer and practice tool. It loads one of six v1.0 bidding systems and explains each call, including the current system state, shape, control bids, RKCB/queen/king asks, and suggestions.

This repository contains the **runtime/use application** only. The system authoring tools (SystemBuilder, Quick Customization, expression documentation, source-system tests and build tools) live in the separate authoring repository:

- [Universal-Bidding-Engine](https://github.com/SpecGao/Universal-Bidding-Engine)

## Run locally

Open `index.html` directly in a browser. No server or build step is required.

## Systems

- Personal FG 2/1 v1.0
- Standard Natural v1.0
- 2/1 Game Forcing v1.0
- Symmetric Relay Precision v1.0
- Standard Precision v1.0
- ACOL v1.0

The legacy baseline systems remain in the authoring repository but are not exposed in this application.

## GitHub Pages

The repository is intended to be served from the repository root with GitHub Pages:

- Settings → Pages → Build and deployment
- Source: GitHub Actions

The included workflow deploys the static site on every push to `main`.

URL:

<https://specgao.github.io/contract-bridge-auctioneer/>

## Notes

- This is a static, client-side application. No account or backend is required.
- The app does not contain SystemBuilder or a system-file import UI.
- `system-data.js` is generated from the six v1.0 systems; the raw editable source systems are kept in the authoring repository.
- Some advanced relay and slam continuations are not fully modeled. See the authoring repository's system notes for current coverage.

## License

See [LICENSE](LICENSE).
