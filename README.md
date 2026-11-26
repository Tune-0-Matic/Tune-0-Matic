## Gavin Mordecai: Manual & White-Box QA Engineer

I test software the way it breaks in the field: boundary and negative inputs, regression coverage, and root-cause isolation down to the line. Most of my work is real-time audio and video tooling in Python, C++ and Godot.

### Featured: [PR-Sentinel](https://github.com/Tune-0-Matic/pr-sentinel)

A CLI and GitHub Action that runs every Python function a pull request changes in both its old and new versions, on hundreds of boundary and negative inputs. It flags crashes, hangs and behaviour changes, shrinks each failing input to a minimal reproducer, and posts the result as a PR comment.

- AST-driven boundary values (n-1 / n / n+1, `len()` limits, None, NaN/Infinity, wrong types)
- Delta-debugging shrinker: a 500-item crashing list comes back as `[0]`
- Each input runs in an isolated subprocess with a 1-second timeout, so infinite loops and interpreter crashes become reported regressions instead of hung CI
- 10/10 seeded regressions caught, 0 false positives on refactors; 30-test self-suite

### Other public projects

| Project | What it is |
|---|---|
| [tune-o-viewer](https://github.com/Tune-0-Matic/tune-o-viewer) | Media browser and dual-FFmpeg video player, shipped with a 30-case manual test plan and a deviation/risk log |
| [tune-o-clip](https://github.com/Tune-0-Matic/tune-o-clip) | Twitch/YouTube clip bot: Whisper + local Ollama judge + 9:16 shorts editor |
| [SOUNDSCAPE-CURRENT](https://github.com/Tune-0-Matic/SOUNDSCAPE-CURRENT) | Real-time audio and streaming DSP workstation (C++ GDExtension + GDScript) with headless regression harnesses |
| [tune-o-keys](https://github.com/Tune-0-Matic/tune-o-keys) | Godot 4 MIDI piano visualizer with SoundFont playback and live MIDI input |

**Skills:** manual and white-box testing · boundary and negative testing · regression testing · headless test harnesses · Python · C++ · GDScript · FFmpeg · Git/GitHub

Games: [zfactorpsx.itch.io](https://zfactorpsx.itch.io)
