# GameNews automated English news, WordPress drafts

## What it does
- Every six hours, reads configured gaming news RSS feeds.
- Prioritizes major games, strong indie titles and concrete announcements.
- Groups near-duplicate headlines within a run.
- Reads accessible publisher articles or sufficiently detailed publisher RSS content. HTTP 403 is respected.
- Gemini writes original English news (180-350 words), with explicit evidence excerpts checked against source text.
- Rejects repeated generic AI prose and unsupported evidence excerpts.
- Creates **WordPress drafts only**, never publishes. Max 2 per run.
- Checks a deterministic slug in WordPress to reduce repeated imports.

## Install into your EXISTING `gamenews-agent` GitHub repository
1. Replace root `agent.py` and `requirements.txt`. Add `config.json`.
2. Replace `.github/workflows/gamenews.yml` with the included workflow. Delete obsolete duplicate workflows.
3. Keep your existing GitHub secret `GAMENEWS_API_KEY` unchanged.
4. In WordPress, use your account with editor/admin permissions, set display name to ASAPxCaesar, and create an **Application Password** under Users > Profile. Use a dedicated account for the agent if preferred.
5. In GitHub repository > Settings > Secrets and variables > Actions > New repository secret, add:
   - `WORDPRESS_URL`: full HTTPS site address, e.g. `https://example.com` (no trailing slash).
   - `WORDPRESS_USERNAME`: WordPress login name (not display name unless same).
   - `WORDPRESS_APP_PASSWORD`: the WordPress Application Password (not login password).
6. Actions > GameNews Automated News > Run workflow > `rss` to test feeds, `test` to create downloadable Gemini previews, `wordpress` to create drafts.
7. The scheduled workflow is **OFF by default**. After checking sample drafts and connecting WordPress, go to Settings > Secrets and variables > Actions > Variables > New repository variable, create `ENABLE_AUTOMATION` with value `true`. It then runs every 6 hours in `wordpress` mode. Set the variable to `false` to pause.
8. WordPress > Posts > Drafts: inspect new posts. They should be categorized News (create the category if missing).

## Important safeguards and limitations
- No system can guarantee that every AI-written fact is correct. Matching source evidence is not proof of logical correctness or publisher accuracy. Review drafts before publishing.
- Source attribution is appended to each WordPress draft; do not republish full source articles or unlicensed photos.
- Source feeds can change or block access; the agent skips unavailable sources rather than bypassing restrictions.
- The duplicate check is a deterministic topic slug. Different headlines about the same event can still lead to duplicates across runs; review drafts periodically.
- The workflow uses your Gemini API quota; monitor usage and Google free-tier limits.
- Scheduled GitHub Actions may run late or be paused by GitHub inactivity policies.
- No featured images, public publishing or auto-approval are enabled.
