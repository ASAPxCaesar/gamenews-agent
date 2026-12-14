# GameNews reliable automation v1.1

This ZIP replaces the earlier news automation files. It keeps the editorial filters, Gemini evidence validation and WordPress draft-only behavior.

## What changed
- Gemini timeout reduced to 45 seconds per attempt, with up to 3 attempts for 429, 500, 502, 503, 504, timeout or connection error.
- Backoff: about 10 seconds then 30 seconds (with up to 2 seconds jitter).
- Circuit breaker: after 3 transient failures, stop further AI requests in this run. The next scheduled run tries again.
- No story is marked processed when Gemini fails. No article is published automatically.
- Missing WordPress credentials or invalid Gemini key/model remain visible errors.
- No source footer, DRAFT ONLY text or evidence checklist is included in WordPress post content or preview text. Evidence checks remain internal.
- GitHub Actions has a 15-minute job timeout. Scheduled automation is off unless `ENABLE_AUTOMATION=true`.

## Installation
1. Extract the ZIP. Open the `gamenews-reliable` folder.
2. In your existing GitHub `gamenews-agent` repository, replace `agent.py`, `requirements.txt`, `config.json`, `.github/workflows/gamenews.yml` with these versions.
3. Keep existing repository secrets `GAMENEWS_API_KEY`, `WORDPRESS_URL`, `WORDPRESS_USERNAME`, `WORDPRESS_APP_PASSWORD`. Do not put secrets into code or chat.
4. In Actions > GameNews Automated News, manually run `rss`, then `test`, then `wordpress` to verify new WordPress drafts.
5. In GitHub Settings > Secrets and variables > Actions > Variables, set `ENABLE_AUTOMATION=true` after successful WordPress test. It then runs every six hours even when your PC is off.
6. Check Actions logs for `WordPress: created draft` or `WordPress: already exists`. If Gemini is temporarily unavailable, the log says `Circuit breaker` and the workflow completes safely without publishing.

## Limits
- An API outage cannot be fixed by code. The agent retries sensibly and waits for the next run.
- Gemini can still make factual mistakes. Verbatim source evidence is not a guarantee of truth. Human review is recommended before publication.
- News feed URLs and publisher access can change. 403 restrictions are respected.
- Duplicate detection uses a deterministic slug, but differing headlines across runs may still create similar drafts.
- API usage is subject to Google quotas and costs. Monitor the account.
