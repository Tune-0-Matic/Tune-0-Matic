## Gavin Mordecai: Manual & White-Box QA Engineer

I test software the way it breaks in the field: boundary and negative inputs, regression coverage, and root-cause isolation down to the line. Most of my work is real-time audio and video tooling in Python, C++ and Godot.

### Featured: [PR-Sentinel](https://github.com/Tune-0-Matic/pr-sentinel)

A CLI and GitHub Action that runs every Python function a pull request changes in both its old and new versions, on hundreds of boundary and negative inputs. It flags crashes, hangs and behaviour changes, shrinks each failing input to a minimal reproducer, and posts the result as a PR comment.

- AST-driven boundary values (n-1 / n / n+1, `len()` limits, None, NaN/Infinity, wrong types)
- Delta-debugging shrinker: a 500-item crashing list comes back as `[0]`
- Each input runs in an isolated subprocess with a 1-second timeout, so infinite loops and interpreter crashes become reported regressions instead of hung CI
- 10/10 seeded regressions caught, 0 false positives on refactors; 30-test self-suite

### Featured: [webhook-doctor](https://github.com/Tune-0-Matic/webhook-doctor)

A CLI for the webhook failures that status codes hide: the receiver answered 200, but the data was wrong. It captures webhooks locally, checks them against a JSON contract, names the exact field that broke, and replays failed deliveries with a curl reproducer ready to paste into a GitHub issue or Jira ticket.

- Pinpoints breakage by JSON path (`$.data.order.total_cents` sent as `"4599"`), plus unexpected nulls, missing fields, and missing or invalid HMAC-SHA256 signatures
- Redacts Authorization, X-Api-Key and Cookie before anything touches disk, and keeps the raw body so signatures can be re-verified
- Replays with exponential backoff, Retry-After handling, timeouts and dry-run, then diffs the original and replay status, latency and response body
- 60-test pytest suite, CI on Ubuntu and Windows with Python 3.11/3.12; Python standard library only, zero runtime dependencies

### Other public projects

| Project | What it is |
|---|---|
| [tune-o-viewer](https://github.com/Tune-0-Matic/tune-o-viewer) | Media browser and dual-FFmpeg video player, shipped with a 30-case manual test plan and a deviation/risk log |
| [tune-o-clip](https://github.com/Tune-0-Matic/tune-o-clip) | Twitch/YouTube clip bot: Whisper + local Ollama judge + 9:16 shorts editor |
| [SOUNDSCAPE-CURRENT](https://github.com/Tune-0-Matic/SOUNDSCAPE-CURRENT) | Real-time audio and streaming DSP workstation (C++ GDExtension + GDScript) with headless regression harnesses |
| [tune-o-keys](https://github.com/Tune-0-Matic/tune-o-keys) | Godot 4 MIDI piano visualizer with SoundFont playback and live MIDI input |

**Skills:** manual and white-box testing · boundary and negative testing · regression testing · API and webhook debugging · headless test harnesses · CI (GitHub Actions) · Python · C++ · GDScript · FFmpeg · Git/GitHub

Games: [zfactorpsx.itch.io](https://zfactorpsx.itch.io)
