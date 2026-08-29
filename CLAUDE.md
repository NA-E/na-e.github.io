# yt2x — viral YouTube videos → viral X threads

## Status

**Pre-implementation.** No code has been written yet. This file is the spec and
decision log from the design conversation. Read it before proposing an approach —
several plausible-sounding designs were already ruled out for concrete reasons
recorded below.

The repo currently contains only `index.html`, an unrelated redirect to
`na-e.github.io/nourins-vision-app/`. Leave it alone.

## The idea

Find YouTube videos that are going viral, pull what was actually said in them,
and turn that into X threads worth reading.

Pipeline:

```
discover → fetch transcript → generate thread → review → post (manual)
```

## Decisions made

**Local CLI, not a web app.** The deciding constraint is transcript fetching (see
Technical findings). A browser can't fetch transcripts — CORS blocks it — so a
static page on GitHub Pages could only ever accept transcripts pasted in by hand,
which removes the automation that makes the idea worth building. Running locally
also sidesteps YouTube's datacenter-IP blocking for free.

**Drafts, not auto-posting.** Output is thread text to files; posting is manual.
Posting via the X API requires a paid developer tier, and auto-posting means a bad
draft can go live unreviewed. Revisit only if volume makes manual posting the
bottleneck.

**Transcript fetching goes behind an interface.** One function, two
implementations (local scraper, hosted API). ~30 lines of indirection that makes
"move this to a server" a config change instead of a rewrite. This is the single
most important structural decision in the project — see why below.

## Open decisions

These need input before or during implementation. Don't silently pick one.

- **Language.** Not yet chosen. Leaning Python: `yt-dlp` is a Python package, and
  the `anthropic` Python SDK is first-class. Node works too (shell out to the
  `yt-dlp` binary). No code exists yet, so this is still free.
- **Discovery heuristic.** "Viral" needs a definition — probably view velocity
  (views ÷ hours since publish) rather than raw view count, so it surfaces videos
  on the way up rather than ones that already peaked. Needs tuning against real
  data.
- **Niche / topic scope.** Whether this targets specific channels and subjects or
  runs broad. Affects discovery design significantly.
- **Thread voice.** No style reference captured yet. Worth collecting a handful of
  threads whose voice is the target before tuning prompts.

## Technical findings

Researched 2026-08-29. This section exists so the research isn't repeated.

### Transcript acquisition — the hard part

**There is no official path.** The YouTube Data API's `captions.download`
requires an OAuth token from the channel that *owns* the video. You can only pull
transcripts for your own videos; third-party videos return a permissions error,
always. Every working option — yours or a vendor's — is scraping. You are choosing
who does the scraping, not whether it happens.

**Residential vs datacenter IP decides everything.** YouTube blocks datacenter IP
ranges (AWS, GCP, Azure, Vercel, CI runners). The 2026 pattern reported
consistently by developers: *works perfectly on a local machine, fails on cloud
infrastructure.*

| Where it runs | Self-hosted scraping | Consequence |
|---|---|---|
| Local machine (residential IP) | Works, free | The reason this project is a local CLI |
| Any cloud / server / cron | Blocked — "sign in to confirm you're not a bot" | Needs paid residential proxies or a hosted API |

**Use `yt-dlp`.** Most actively maintained of the options; it's in a live arms race
with YouTube and generally wins within days. `--write-auto-subs --skip-download`
gets auto-captions. Keep it updated; add `--sleep-interval` so requests aren't
hammered. `youtube-transcript-api` is lighter but more fragile.

**If a hosted API is ever needed:** go direct to a provider, not via RapidAPI —
RapidAPI is a marketplace of resellers with widely varying reliability plus a
markup layer. Supadata is the option that shows up in real developer threads as
working, and is the only one with an ASR fallback for videos that have no caption
track at all. Note that most "best transcript API 2026" comparison posts are vendor
blogs ranking themselves; weight developer discussion over them.

**Quality is a smaller worry than it looks.** The goal is extracting *ideas* for a
thread, not producing accurate subtitles. Auto-captions are more than good enough.

### Discovery — YouTube Data API v3

Official, free, fine for this. Watch the quota: 10,000 units/day, where
`search.list` costs **100 units per call** (so ~100 searches/day) and
`videos.list` costs **1 unit**. Design accordingly: few searches, then batch the
video metadata lookups.

### Thread generation — Claude API

Verified against the current API, 2026-08-29. Training priors on several of these
are stale — trust this section over recall.

- **Model: `claude-opus-5`** — $5/1M input, $25/1M output, 1M context.
- **Thinking:** `thinking: {type: "adaptive"}`. `budget_tokens` is **removed** and
  returns a 400 on Opus 5. Thinking is on by default on this model.
- **Cost tuning is `output_config.effort`** (`low`→`max`), not a model downgrade.
  Start at `high`; measure before changing.
- **Refusal handling:** check `stop_reason` before reading `content`. Enable
  server-side fallbacks by default: `betas: ["server-side-fallback-2026-07-01"]`
  plus `fallbacks: "default"`.
- **No assistant prefill** — returns 400. Use `output_config.format` (structured
  outputs) or system-prompt instructions to shape output instead.
- **Stream** anything with long input or high `max_tokens`; use
  `.get_final_message()` / `.finalMessage()`.
- Use the official SDK (`anthropic` / `@anthropic-ai/sdk`), never raw HTTP or an
  OpenAI-compatible shim.

## Proposed architecture

```
discover/     YouTube Data API — rank candidates by view velocity
transcript/   interface + yt-dlp implementation (+ hosted-API impl later)
generate/     transcript → thread, via Claude
drafts/       dated markdown output, gitignored
```

Keep `transcript/` behind one function signature. Everything else can be
restructured cheaply; that boundary is what protects against the IP-blocking
problem if this ever moves off a laptop.

## Working agreements

- Secrets go in `.env`, never committed. Needs a YouTube Data API key and an
  Anthropic API key.
- Generated drafts are gitignored — this repo holds the tool, not its output.
- Branch for this work: `claude/youtube-to-x-threads-1gilvx`.
- Don't add a web UI, a database, or a scheduler without asking. The design is
  deliberately small.

## Decision log

1. **Idea raised** — take viral YouTube videos, make viral X threads from them.
2. **Form factor questioned** — CLI vs. static web app vs. both vs. playbook-only.
   Left open at the time; resolved by the transcript research below.
3. **Transcript reliability researched** — asked whether a self-hosted CLI is
   reliable or whether RapidAPI / youtubetotranscript should be used instead.
   Findings: no official API exists for third-party videos; self-hosted scraping
   is reliable *locally* and blocked *in the cloud*; RapidAPI is a reseller
   marketplace, not a provider. This settled the CLI decision — running locally is
   what makes the free path viable.
4. **Spec written** (this file). Implementation not started.

## Note on repo choice

This lives in `na-e.github.io`, the GitHub Pages personal site repo, which is
otherwise just a redirect page. It works, but a dedicated repo would be a cleaner
home for a CLI tool — worth moving before there's much code to move.
