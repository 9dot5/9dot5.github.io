# 9dot5.github.io

Static bilingual (EN/PT) personal portfolio and CV site, built with HTML, Sass, Bootstrap 5, and vanilla JavaScript.

## Prerequisites

- **Node.js**: version pinned in `.node-version` (`22.23.4`) and `npm`
- **Python**: 3.11 or newer (required for Ansible in `deploy/requirements.txt` and site verification scripts)

## Local development

Install dependencies, run tests, and build the publishable `dist/` directory:

```bash
npm ci
npm test
npm run build
```

Preview the built site locally on `http://127.0.0.1:8000`:

```bash
npm run serve
```

`npm run serve` serves `dist/`, so re-run `npm run build` after editing `index.html`, `scss/`, or static assets. For live Sass recompilation while editing styles, use `npm run watch:css` (then run `npm run build` before previewing `dist/`).

## Structure and maintenance

- `index.html` — single-page site with inline bilingual content (`.en` / `.pt`), theme/language persistence, and copy-to-clipboard chips.
- `scss/` — Sass sources (`main.scss`, `_variables.scss`, `_theme.scss`, `_layout.scss`), compiled to `css/main.css`.
- `js/bootstrap.bundle.min.js` — vendored from `node_modules/bootstrap` by `scripts/vendor.js`.
- `img/`, `cv-en.pdf`, `cv-pt.pdf` — static images and downloadable CVs.
- `scripts/package-site.js` — packages only the allowlisted public files into `dist/`, adds `.nojekyll`, validates local references in `index.html`, and generates `SHA256SUMS`.
- `scripts/verify-site.py` — validates artifact allowlists, symlinks, and SHA-256 checksums (locally and against live HTTP URLs).

When adding or removing a public asset, update the allowlist in all three places:
1. `scripts/package-site.js` (`files`)
2. `scripts/verify-site.py` (`FILES`)
3. `deploy/tecnico.yml` (`published_files`)

## Deployment

### GitHub Pages

`.github/workflows/deploy.yml` runs tests, builds `dist/`, executes the isolated deployment integration test on pull requests and pushes to `main`, and deploys `dist/` to GitHub Pages on `main`. GitHub Pages must be configured to use **GitHub Actions** as its source (not legacy branch publication) so that only `dist/` is published.

### Técnico (IST AFS)

To mirror a verified GitHub Actions release artifact to `/afs/.ist.utl.pt/users/3/8/ist178938/web` from an authenticated Sigma session:

1. Set up the local Ansible virtual environment (once):
   ```bash
   python3 -m venv --without-pip --copies .venv
   python3 -m pip --python .venv/bin/python install --no-cache-dir -r deploy/requirements.txt
   ```
2. Find a successful `main` workflow run ID (artifacts are retained for 30 days):
   ```bash
   gh run list --repo 9dot5/9dot5.github.io --workflow deploy.yml --branch main --status success
   ```
3. Ensure a valid Kerberos ticket (`kinit ist178938@IST.UTL.PT` if expired) and deploy:
   ```bash
   npm run deploy:tecnico -- -e run_id=RUN_ID
   ```

The playbook refreshes AFS access with `aklog`, verifies artifact checksums against both `SHA256SUMS` and the live GitHub Pages site before writing, preserves unrelated coursework files in the destination directory (never uses `rsync --delete`), and verifies the published Técnico URLs afterwards.

To validate the Ansible playbook locally in isolation:

```bash
.venv/bin/ansible-playbook -i localhost, deploy/tecnico.yml --syntax-check
.venv/bin/python scripts/integration-deploy.py
```

See `AGENTS.md` for Sigma-specific workarounds (such as temporary `npm_config_cache` on AFS) and operational constraints.
