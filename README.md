# Daily LinkedIn posts pipeline

An automation workspace that produces a day of LinkedIn content for the Founders Wing brand - 16 posts (4 Reddit-based, 7 AI news, 5 report-driven), carousels rendered as PDFs, stats rendered as infographic PNGs - delivers them to Slack, and schedules them through the `agent-browser` CLI.

## Where the code is

Everything is in **`download/daily-linkedin-posts-pipeline/`**. The repo root holds only `download/` and `tool-results/` (scratch output from the sessions that built it).

Start with that folder's `README.md`: it is the real documentation. `content-doctrine.md` is the editorial rulebook, and it overrides older topic guidance in any skill file. `voice-profile.md` holds the writing voice.

## What is in it

- **Generation and fetching (Python)**: `generate_ai_news.py`, `fetch_reddit_fallback.py`, `fetch_carousel_image.py`, `aigen_image.py`, `cap_infographic.py`, plus a pile of `convert_*.py` helpers for base64 and PDF handling.
- **Carousels (Node + Puppeteer)**: `build_carousel_core.cjs`, `build_all_carousels.cjs`, `build_carousel_today.cjs`, `cap_infographic_today.cjs`.
- **Scheduling**: `schedule_post3.cjs`, `schedule_post4.cjs`, `post_all_platforms.cjs`, `cross-platform-schedule.json`, driven through the `agent-browser` CLI.
- **Slack**: `check_slack_for_posts.py`.
- **Folders**: `carousel-routine/`, `commands/`, `daily-linkedin-posts/` (with a `SKILL.md`), `platform-content/`, `platform-content-v2/`, `posts/`, `sample-outputs/`.
- **One real day in `sample-outputs/`**: `linkedin_posts_20260612.pdf`, `.html`, `.txt` and `linkedin-infographic-20260612.png`.

## Run it

Node 18+ and Python 3.10+, plus the `agent-browser` CLI and `puppeteer-core`. Keys go in `.env`: `OPENROUTER_API_KEY`, `ANTHROPIC_TOKEN`, `SLACK_BOT_TOKEN`, `SLACK_CHANNEL_ID`, `SCRAPINGDOG_API_KEY`, `APIFY_API_KEY`, `GEMINI_API_KEY`.

## Read this first

The `.env` inside `download/daily-linkedin-posts-pipeline/` is committed, with those keys in it. Rotate every key in that file and remove it from the tree; a public repo is not a place for them.

## What it does not do

- It is one brand's pipeline. The voice, the doctrine and the topic mix belong to Founders Wing, so it is not a general-purpose poster.
- The posts are generated text, and nothing in the pipeline fact-checks them before they go out.
- No tests, no CI, and no package manifest at the root: the scripts are run by hand in order, and several are dated one-offs (`cap_infographic_20260601.cjs`, `correct_posts.py`).
- The sample day in `sample-outputs/` is 12 June 2026.
- No license file, so the default is all rights reserved.
