# CLAUDE.md — YouTube Channel Corpus

Local Flask app that copies YouTube caption tracks for a video or a whole channel into a readable,
resumable transcript corpus. No API key needed. Area: **builds**. Dormant since 2026-08-27.

1. **Read `STATUS.md` first** and update it before you finish. It holds operational state only.
2. **Durable record** (why it exists, decisions): Mike OS → `projects/youtube-channel-corpus/`
   (`~/mike-os/archive-and-files/archives`, `alien-lifestyles/mike-os`). Don't copy that here.
3. **Run:** `./start.sh` (or double-click `Open UI`), then http://localhost:3000.
   The folder on Mike's Mac is `~/mike-os/builds/youtube-scraper`; the GitHub repo is
   `alien-lifestyles/youtube-channel-corpus` (public).
4. **`data/` holds scraped transcripts.** It's Mike's data: never delete from it.
5. **Work on a branch and open a PR.** Mike is new to git: explain git steps in plain words.
