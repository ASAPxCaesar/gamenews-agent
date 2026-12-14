# GameNews AI news agent (starter)

**Status:** working starter code, not production-validated. The default is safe: drafts, never automatic publishing. No WordPress access is needed to prepare it.

## What it does
1. Reads configured RSS feeds (initially PlayStation Blog and Xbox Wire; check feed availability).
2. Deduplicates by article URL using `data/processed.json`.
3. Sends the source excerpt to an Google Gemini model to produce an original short English news article.
4. Adds a link to the source and sends the article to WordPress as a **draft** through its REST API.
5. Optionally runs on GitHub Actions every six hours.

## Local setup
1. Install Python 3.11 or newer.
2. `pip install -r requirements.txt`
3. `cp .env.example .env` and fill in credentials.
4. `python agent.py` checks feeds in dry-run mode, without AI or WordPress calls.
5. `python agent.py --run` generates and uploads drafts.

## WordPress connection
- Set your WordPress site URL to `https://yourdomain.com`.
- In WordPress: Users > Profile > Application Passwords. Generate a dedicated password for an account with permission to create posts.
- Use the application password in `WORDPRESS_APP_PASSWORD` (not your login password).
- Ensure HTTPS and `/wp-json/wp/v2/posts` are reachable.
- Keep `AUTO_PUBLISH=false` until you have reviewed output and reliability.

## GitHub Actions setup
- Create a **private** GitHub repository with these files at its root.
- Under Settings > Secrets and variables > Actions, create four repository secrets: `GEMINI_API_KEY`, `WORDPRESS_URL`, `WORDPRESS_USERNAME`, `WORDPRESS_APP_PASSWORD`.
- Allow Actions to write repository contents (Settings > Actions > General > Workflow permissions).
- Start manually via Actions > GameNews RSS to WordPress > Run workflow; scheduled runs follow after that.
- The workflow is configured to create **drafts only**.
- Never upload `.env` or your credentials.

## Limitations before real publishing
- RSS summaries may omit context or contain errors; AI-generated drafts require factual review.
- This starter does not independently fact-check with a second source or check copyright/image rights.
- No featured images, categories, SEO metadata, trending scoring, full-article extraction, or rate budgeting yet.
- Feeds may change, rate-limit, or disallow reuse. Confirm terms and use original reporting.
- Deduplication persists in the GitHub workflow by committing `processed.json`; failures or parallel manual runs can still cause duplicates. WordPress-side duplicate checks should be added.
- GitHub Actions schedules are best-effort and may be delayed. Check usage limits and pricing before running regularly.
- The configured Gemini model must be available to your account and free-tier access is not guaranteed. Check Google AI Studio quotas and billing before running.
