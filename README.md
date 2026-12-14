# GameNews: stable editorial pipeline, access-safe

This is a complete replacement for the previous GameNews agent files. The source lists, important-game and indie scoring, duplicate headline filtering, evidence checks, and original writing instructions remain in place.

## What was fixed
- A 403 from GameSpot or another publisher is treated as an access restriction, never bypassed.
- The agent continues across **up to 20** qualified stories rather than stopping after three.
- It may use the publisher's own RSS full-content field only when it contains at least 650 characters. It will **not** fabricate an article from a short RSS excerpt.
- If no qualifying accessible story exists, the workflow succeeds with a downloadable `run-status.md` explaining that nothing was produced. This is an honest, safe outcome, not a fake article.
- A genuine Gemini API error still fails visibly, rather than being mistaken for missing news.
- No WordPress calls or automatic publication.

## Installation in GitHub
1. Extract ZIP and open `gamenews-stable`.
2. Replace `agent.py`, `editorial.json`, `requirements.txt`, and `.github/workflows/gamenews.yml` in your existing repository. Keep the exact `.github` folder path.
3. Keep your GitHub secret `GAMENEWS_API_KEY` unchanged. The workflow maps it to `GEMINI_API_KEY`.
4. Remove obsolete `test_gemini.py` and old duplicate workflows if any.
5. GitHub Actions > GameNews Quality Gate > Run workflow > select `rss`, then `test`.
6. Download `GameNews-review` artifact. Read `gamenews-review.md` if a draft was generated, or `run-status.md` for the reason nothing was written.

## Editorial limits
The agent prioritizes major franchises, significant announcements and curated indie games. The draft includes source evidence, but presence of evidence is not a guarantee of factual accuracy. Editorial approval remains required. Respect each publisher's robots.txt, RSS license, and terms before scaling; do not reuse copyrighted images. A 403 cannot be 'fixed' on the publisher's side by this code. If publishers block article retrieval and RSS lacks sufficient text, the correct result is to skip. No automated schedule or WordPress posting is enabled.
