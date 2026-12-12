# Syndicating a published article

Run this only after the article is live at `tech.anujsadani.in/<slug>/` and registered in `data/articles.json`, and only when Anuj asks for a cross-post. Every copy points back to the site with `canonical_url`, so the site stays the source of truth.

Tool: [`blog-syndicate`](https://github.com/asadani/blog-syndicate) (`syndicate.py`; find the local checkout with the project registry's `repo-path.sh blog-syndicate`). Run it with `~/.venvs/explainer-video/bin/python`, which has Pillow for cover cards; `pandoc` must be on PATH. The site's settings (catalog, tag rules, Medium topics, AI disclosure, cover brand, Asia/Kolkata timezone) live in the local config `~/.config/blog-syndicate/tech-site.toml`, not in this public repo.

```
S="$(repo-path.sh blog-syndicate)/syndicate.py"; C=~/.config/blog-syndicate/tech-site.toml
python $S --config $C prepare <slug>               # build the package
python $S --config $C render <slug>                # re-render medium.html after editing medium.md
python $S --config $C slot                         # next free four-hour slot
python $S --config $C schedule <slug> --dry-run    # show the DEV.to payload, no network
python $S --config $C schedule <slug> [--at ISO]   # schedule on DEV.to
```

## Where things live
- Packages: `~/.local/share/blog-syndicate/tech-site/articles/<slug>/` (`devto.md`, `medium.md`, `medium.html`, `metadata.json`, `cover.png`, `devto-state.json`), plus `schedule.csv` for the slot plan. Local only.
- The October 2026 backfill campaign (the old `tech-site-syndication` folder) is archived; it is not needed for new posts.
- External articles (`external: true`, e.g. the MCP courses) live in their own repos: pass `--source <path-to-index.html>`.

## Rules
- **Essays and analyses** keep their section text with a tailored lead. **Tutorials and interactive guides** (`tutorial`/`interactive` tags) become a short learning map linking each section on the site.
- **Review before scheduling.** `prepare` writes default DEV.to tags (max four) and Medium topics (max five). Edit `metadata.json`, `devto.md` and `medium.md` by hand, and do not rerun `prepare --refresh` afterwards, because it overwrites hand edits.
- **AI disclosure:** the config sets the Medium disclosure line and DEV.to `ai_disclosure_level: some_ai`. Do not remove either.
- **Medium is manual.** Medium's rules ban automated posting. The package is a hand-off for the Medium editor; see the `medium-publish` skill. Never script Medium.
- **DEV.to:** the key lives in `~/.config/devto/api-key` and never in a repo or output. `schedule` refuses to modify an article that is already live, checks the readback time and canonical URL, and stops on any 401 or suspension notice. If DEV.to restricts the account, stop and tell Anuj; do not retry.
- **Approval:** `--dry-run` is free. A live `schedule` is a remote mutation, so get explicit approval for that slug and time first (see Publishing safety in SKILL.md).
