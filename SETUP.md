# Setup

1. Push this repo to `amm10090/amm10090`.
2. Repo → **Settings → Actions → General → Workflow permissions** → pick **Read and write**.
3. Repo → **Actions → Redraw profile → Run workflow**. It also redraws automatically every night.

## Show private work too (optional)
Your profile → **Contribution settings** → turn on **Private contributions**.
If private contributions are still missing from the cards, create a fine-grained or classic token with `read:user` scope and save it as repo secret `PROFILE_TOKEN`.

## Change anything
Edit `config.json` only. Pushing changes to `config.json` automatically regenerates the SVG cards and `README.md`.
- `links` with an empty `url` are hidden (fill in Email / X / Blog whenever ready).
- `status` is the tilted badge in the top right.
- `terminal.now` is the `cat now.txt` section — keep it fresh.
- Optional `role` and `featured` sections can be added back to `config.json` anytime.

Preview locally with fake data: `npm install && npm run demo`
Draw locally with live data: `GH_TOKEN=$(gh auth token) npm run draw`

The title font is Unbounded Black (SIL Open Font License, in `fonts/`).
