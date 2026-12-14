# GameNews Agent - complete replacement package

This ZIP supersedes **both** the earlier Quality Gate and the subsequent sources update. Do not install the earlier ZIPs first.

## Install (existing GitHub repository)
1. Unzip. Open the `gamenews-complete` folder.
2. Replace the root files `agent.py`, `editorial.json`, `requirements.txt` and `README.md` in your `gamenews-agent` repository.
3. Replace `.github/workflows/gamenews.yml` (exact path including leading dot).
4. Keep your existing `GAMENEWS_API_KEY` repository secret. The workflow maps it to `GEMINI_API_KEY` for Python.
5. Delete obsolete `test_gemini.py` and old duplicate workflow files if present.
6. Actions > GameNews Quality Gate > Run workflow > choose `rss` first, then `test`.
7. For a successful `test`, download the `GameNews-review` artifact and check its claims.

## Editorial policy
- Prioritizes major franchises, curated indie titles and major announcements; minimum score 65. If nothing qualifies, it generates nothing.
- Deduplicates URLs and *similar headlines* across outlets within each run. This is approximate and not a persistent duplicate database.
- Original GameNews angle: lead with verified news, explain implications only if grounded in the source. No copying of distinctive phrasing, no invented analysis.
- Every output has source-excerpt evidence. A matching excerpt does **not** guarantee the claim is logically correct, so review remains mandatory.
- No automatic WordPress posting, no scheduled runs and no copyrighted image reuse.

## Source coverage
Eight feeds configured: IGN, Eurogamer, GameSpot, GamesRadar+, Kotaku, Polygon, PC Gamer, Rock Paper Shotgun. VGC, VG247 and Destructoid remain listed as pending in `editorial.json` until working feeds and reuse conditions are verified. Some publishers block automated article extraction. Failed sources are skipped rather than bypassing restrictions.

## Important limitations
The model is set to `gemini-3.8-flash`, the identifier that worked in your earlier GitHub run; if Google changes availability, select a model available to your account. RSS URLs may change. The quality score is a heuristic, not proof of popularity or truth. Independent corroboration with official primary sources is not implemented. Review publisher terms and robots.txt before running recurring automated extraction. This is a conservative draft-generation prototype, not a guarantee of 100% accurate news.
