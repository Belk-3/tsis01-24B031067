# Testing, security and quality

## Automated checks

Test run T6 on 2026-12-06 against https://bekzhanm.freedev.app (commit `86309bf`, assets `?v=2026-12-06.1`). The results are in `docs/tests.csv`, and the raw output of every check is in `docs/evidence/test-run.md`.

**How the checks ran**
- **Repository checks.** Shell and Python commands on `main` at `86309bf`, the same commands as in `AGENTS.md`: language key parity, the private-data grep, a history search, `http://`, `innerHTML`, `<img>` and the link attributes.
- **Live-site checks.** Scripts run in a Chromium browser on the deployed site. Every page was opened with its own query string (`?t=…`), so the browser cache was not used. Clicks and Tab presses were real input events. Viewports 375 × 812, 768 × 900 and 1280 × 800 were emulated.
- **External links.** Each was checked with `curl -sL`.

| Area | What was checked | Result |
| --- | --- | --- |
| Languages (AC-01, AC-02, AC-03) | All visible text, `html lang`, title, description and menu label in KK, RU and EN; language kept after a reload | PASS |
| Content (AC-04, AC-05) | Education section from the menu; 11 subjects with descriptions, no grades | PASS |
| Navigation | All 11 in-page links reach an existing section; menu at 375 px closes after a choice (AC-07) | PASS |
| Responsive (NFR-01) | 375, 768 and 1280 px in all three languages: no horizontal scroll, no element past the right edge | PASS |
| Links (AC-06) | 8 distinct external URLs return 200; all `https`, `target="_blank"`, `rel="noopener noreferrer"`; no `http://` assets | PASS |
| Form (AC-08, AC-09) | Empty and invalid input: errors in the current language, nothing sent; valid input: encoded `mailto:` link, only `lang` stored | PASS |
| Accessibility (AC-10, NFR-03) | Tab order and visible focus ring; labels; no images; contrast at least 5.32:1 on all text; landmarks | PASS |
| Error handling (FR-13) | 404 status and custom page at any depth; recovery after InfinityFree's check (one reload, no loop) | PASS |
| Deployed site | HTTPS; UTF-8 and Kazakh letters; meta tags and favicon; `data-testid` and `data-section` markers | PASS |
| Privacy text (AC-11) | Text is accurate, but it names the host's `__test` cookie, so the AC wording "no cookies" is not met | FAIL |
| Stale cache (T-18) | A browser that opened `/` before `86309bf` still uses its old cached page and scripts | FAIL |
| Repository | No secrets or private data in files or history; language files have the same 115 keys | PASS |

**Not covered automatically:**
- Firefox and a real phone: these are the manual rows T-26 and T-27 in `docs/tests.csv`.
- Opening a real email app: the `mailto:` click was intercepted.
- The GitHub page in a new tab: the test browser blocks new tabs from automated clicks, so the link attributes and the curl status are the evidence.
- The fade-in on scroll: the test browser asks for reduced motion.
- Lighthouse and page weight (NFR-06).

## Manual user testing

## Defects and corrections

## HTTPS, input validation, secrets, authentication, failure handling, backup

**HTTPS**
- The site is served over HTTPS at https://bekzhanm.freedev.app.
- `src/.htaccess` redirects plain HTTP to HTTPS with the rules from InfinityFree's knowledge base. A request that already came over HTTPS is never redirected again.
- Every link and asset in `src/` uses `https://` or a relative path. The only `http://` text is the SVG namespace in `favicon.svg`, which is not a request.
- Test result: an `http://` address ended on `https://` with no mixed content (T-19). The test could not show whether the server or the browser did the upgrade, because InfinityFree gives curl an empty reply.

**Input validation**
- The only input is the contact form in `assets/js/main.js`.
- Name and message are required. The email must match `something@something.something` without spaces. Values are trimmed before the check.
- Errors appear next to the field in the current language. They use `aria-invalid` and `aria-describedby`, and focus moves to the first invalid field.
- Valid input is never inserted into the page. It is only put into a `mailto:` link, with `encodeURIComponent` for the subject and body and CRLF line breaks.
- The form has no `action`, so nothing is sent to a server. Translated text is always set with `textContent`, never `innerHTML`.
- Test result: T-08 and T-09.

**Secrets**
- The site has no API keys, tokens or passwords, because it has no backend.
- Hosting and FTP passwords stay in a password manager and never go into the repository (`docs/02_content_privacy.md`).
- Before a release, run the private-data grep from `AGENTS.md`.
- Test result: in T-23 the grep, a search of the full commit history and a list of tracked files found no secrets and no private data. The only matches were rule text.

**Authentication**
- None. The site has no login, accounts, backend or database (out of scope in `AGENTS.md`).
- The only accounts are the owner's GitHub and InfinityFree accounts, protected as described in `docs/02_content_privacy.md`.

**Failure handling**
- **Hosting security check.** InfinityFree's check can answer a dictionary request with an HTML page.
  - `i18n.js` then reloads the page once with `?i18n-retry=1`, so the check runs in the browser.
  - If `i18n-retry` or InfinityFree's `i` is already in the address, it does not reload again. It shows a notice and keeps the current language.
  - Test result: T-17.
- **Other failures.** A failed dictionary load (network error, missing file) shows the same notice. The English text in the HTML stays as the fallback.
- **Missing page.** A missing URL at any depth gets the custom `404.html` with status 404 (T-16).
- **Without JavaScript.** The content is shown in English and the header is not sticky. The contact form is hidden, because it needs JavaScript; the email address and links stay visible.
- **Stale cache.**
  - HTML is sent with `Cache-Control: no-cache`, and CSS and JS load with a version (`?v=`) that is bumped before every upload.
  - Browsers that cached the page before this was deployed keep their old copy until it expires (T-18, FAIL). A hard reload fixes it at once.

**Backup**
- The Git repository is the backup: https://github.com/Belk-3/tsis01-24B031067, with a local clone on the owner's computer.
- `src/` is uploaded to `htdocs` unchanged. To restore the site, check out the wanted commit, bump the asset version, and upload `src/` again with the File Manager or FTP (`AGENTS.md`, Deploy).
- No data on the server needs a backup: the site stores nothing on the server, and the language choice lives only in the visitor's browser.

