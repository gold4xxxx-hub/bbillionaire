# Bbillionaire site

This static page is published with GitHub Pages from `contract/web`. It is configured for the BNB Smart Chain contract `0x7Da1BA505be5Bb6C9F045fBf181e00aCB3E9DC59`.

The contract address, ABI, and network are set directly in the page.

`special-users.html` provides read-only user lookup and wallet-gated admin registration/status controls for the same contract.

## GitHub Pages deployment

The repository includes `.github/workflows/deploy-pages.yml`, which publishes `contract/web` when changes are pushed to `main` or when manually run from GitHub Actions. The repository root `index.html` is a copy of the same page.

No private key, wallet seed phrase, or server-side secret is required. GitHub Pages serves the site over HTTPS.
