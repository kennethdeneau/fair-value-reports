# Fair Value Reports

Unlisted personal podcast feed: spoken versions of the prediction-market desk's multi-model fair-value (FV) research and strategy reviews.

- Feed: https://kennethdeneau.github.io/fair-value-reports/feed.xml (add this URL to a podcast app; feed is `itunes:block`ed and `noindex`)
- Hosted on GitHub Pages (branch `main`, root). Episodes are in `episodes/`, manifest in `episodes.json`.

## Add a run

```
python3 /home/box/agent-data/agents/71d8dafd-0af3-44bb-aab3-0eea54285034/desk/fv_audio.py /workspace/llm-research/runs/<date>-<slug>
```

What it does: reads the run's `md/` files (`Claude-blind-summary.md`, `Claude-R4-summary.md`, `Analyst-{T,C,G}-final.md`, and `factcheck.md` if it holds verdicts), has an xAI model write a listening script (numbers checked against the sources, final FVs and averages inserted by code), audits it, runs xAI text-to-speech (voice helix, same as the Augur Desk briefs), adds the episode to `feed.xml` / `index.html`, and pushes. Each run is one complete episode: never split by length, and there is no time cap. A fair-value episode ends with each model's full final analysis (ChatGPT, then Claude, then Grok), read faithfully after the summary, fair values, disagreements, and fact-check. Every episode has chapter markers: ID3v2 CHAP/CTOC frames in the MP3, and a Podcasting 2.0 chapters JSON (`episodes/<guid>.chapters.json`) linked from the feed. Re-running the same folder skips episodes already in the feed (no new TTS spend); `--force` rebuilds.

Options: `--kind fv|review` (auto: folder name with "review" or "strategy" = review: one complete episode, never split, no length cap), `--script-only`, `--no-publish`, `--dry-run`, `--force`, `--retag` (recompute chapters from the existing script and MP3, no new speech), `--render` (refresh the feed and chapter files).
Add the fact-check later: run with `--force` after `md/factcheck.md` exists to replace the episode.

Working copy: `/workspace/fv-feed/` (scripts and MP3s in `episodes/`, TTS cost log in `tts_cost_log.csv`; cost is an estimate at $0.015 per 1,000 characters). Needs `$XAI_API_KEY` and `gh` logged in as kennethdeneau. No positions or account values are ever put in episodes.
