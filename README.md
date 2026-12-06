# TSIS #01 personal website

## Student

Bekzhan M, 3rd-year student, KBTU, "Computer Systems and Software". Course: CSCI2208 Software Engineering, TSIS #01 "Vibe-Coded Personal Website".

## Links

- Website: https://bekzhanm.freedev.app
- Repository: https://github.com/Belk-3/tsis01-24B031067
- Release: tag `v1.0`

## Scope

A static personal website in Kazakh, Russian and English: introduction, education, subjects, activities, projects, plans, contact and privacy. It works on desktop and mobile and is hosted on InfinityFree over HTTPS. There is no login, backend, database, cookies or analytics. Details: [`docs/01_requirements.md`](docs/01_requirements.md).

## How to run

The site is plain HTML, CSS and JavaScript with no build step and no dependencies.

1. **Local preview.** The language files are loaded with `fetch`, so open the site through a local server, not `file://`:

   ```
   python -m http.server 8000 --directory src
   ```

   Then open http://localhost:8000.
2. **Deploy.** First bump the asset version: CSS and JS are loaded with `?v=<version>` in `src/index.html` and `src/404.html`, and InfinityFree lets browsers cache them for 30 days, so a changed file needs a new URL. Run the bump command from [`AGENTS.md`](AGENTS.md) (Commands) with a new version, for example `2026-12-06.2`; it must print exactly one version. Then upload the contents of `src/` (including `.htaccess`) to `htdocs` on InfinityFree with the File Manager or FTP.

   After the upload, open https://bekzhanm.freedev.app/ without a query string and reload it once (F5): the server sends HTML with `no-cache`, so a normal reload replaces an older copy the browser may hold. Then check the page source (Ctrl+U): the CSS and JS links must show the new `?v=`.
3. **Check.** Open https://bekzhanm.freedev.app and test all three languages on desktop and mobile ([`docs/06_deployment.md`](docs/06_deployment.md)).

## Repository map

| Path | Contents |
| --- | --- |
| `src/` | Website files, exactly as uploaded to `htdocs` |
| `docs/01_requirements.md` ... `08_checkpoints.md` | Engineering documents for tasks T1 to T8 |
| `docs/requirements.csv`, `docs/tests.csv` | Requirements with IDs; tests and their results |
| `docs/diagrams/` | Sitemap, wireframes, UML (Mermaid and PlantUML sources) |
| `docs/evidence/` | Screenshots, the initial prompt and the first AI output |
| `ai/` | AI exchanges (exact prompts and complete responses) |
| `submission/` | The five submission files |
| `AGENTS.md` | Instructions for AI coding agents |
| `LICENSES.md` | Sources and licenses of reused items |
| `submission.json` | Submission metadata |

> This repository is public. Never commit passwords, tokens, test logins or private data.
> Every hosting platform and public URL used in this project must work over HTTPS.

> In submission.json, `group` must be exactly one of: `Tue, 13 - 16`, `Tue, 16 - 19`, `Thu, 14 - 17`.
