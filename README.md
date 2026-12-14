# GameNews: consolidated editorial test

Replaces the old RSS/Gemini test code. No auto-publishing. The pipeline retrieves full article text when available, generates an English draft with a fact checklist, and makes the draft downloadable.

## Install in your existing repository
1. Replace root `agent.py` and `requirements.txt` with these files.
2. Replace `.github/workflows/gamenews.yml` with the included file.
3. Remove the obsolete `test_gemini.py` and any duplicate workflow YAML files.
4. Keep your GitHub secret named `GAMENEWS_API_KEY`. Never share the key.
5. GitHub Actions > GameNews Editorial Test > Run workflow > choose `test`.
6. Download artifact `GameNews-draft` and read `gamenews-draft.md`.

`rss` makes no AI calls. `test` makes one Gemini request and never calls WordPress. It requires a Gemini model accessible to your project. Free quotas and model availability vary.

## Editorial limitations
The article is a draft and must be checked against the source. The system does not independently corroborate facts with a second source, does not acquire image rights, and does not auto-publish. Respect publisher robots.txt, terms and copyright before production crawling. No scheduled jobs or recurring API charges are enabled by this workflow.
