# KidDose Agent Instructions

## Post-Edit Release Workflow (GitHub + GitHub Pages)

Whenever you make changes to this repository, complete all of the following steps before finishing:

1. **Update Service Worker Cache Version (when app-shell files change):**
   - If `index.html`, `manifest.json`, or any file in `icons/` was modified, bump `CACHE_NAME` in `sw.js` (e.g. `kiddose-v3` → `kiddose-v4`) so returning PWA users receive the latest version.

2. **Run Local Validation Checks:**
   ```bash
   python3 -m json.tool manifest.json >/dev/null
   test -f index.html && test -f sw.js && test -f manifest.json
   git diff --check
   ```

3. **Commit and Push to GitHub (`origin main`):**
   - KidDose is deployed via **GitHub Pages** from the `main` branch, so every codebase update must be pushed to GitHub.
   - Review `git status` and `git diff` to ensure only intended files are included.
   - Commit with a clear message and push to `origin main`:
     ```bash
     git add <files>
     git commit -m "<type>: <summary>"
     git push origin main
     ```

4. **Verify GitHub Pages Deployment:**
   - Confirm the push to `origin main` succeeded and check that GitHub Pages serves the updated site (allow a brief propagation delay after push).

## Project Notes

- KidDose is a static PWA with no build step (`index.html`, `manifest.json`, `sw.js`, `icons/`).
- Deployment target is **GitHub Pages**; optional Vercel instructions are documented in `docs/DEPLOYMENT.md`.
- Do not modify clinical dosing data in `MASTER_DRUGS` (`index.html`) without explicit user instruction and clinical reference verification.
