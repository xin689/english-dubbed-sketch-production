# English-Dubbed Sketch Production

An agent skill for producing English-dubbed versions of dialogue comedy
sketches: verified voice sourcing per character, line-by-line fitting to the
original timing windows, take-level quality checks, versioned segment and
long-form assembly, and read-back-verified uploads.

## 中文简介

英配小品制作技能：把中文对白小品做成英文配音版的完整流水线——
逐个角色核实声音素材来源、台词按原片时间窗做文化转译而非直译、
逐句验收配音、竖版分段与横版长视频分别组装、上传后逐条回读核验。
核心纪律：客观毛病先修再送人工耳检，耳检只判品味与相似度。

## Features

- **Voice sourcing before verdicts** — verify character and performer names
  against cast information first; search across platforms before declaring
  a voice unavailable; separate total dialogue from clean solo speech when
  judging cloning material; log source, time range, noise, overlap and
  usable duration for every candidate sample.
- **Fit each line to its window** — anchor dubbed lines to the original
  onset and speaking order; translate the joke's effect, not its wording;
  shorten over-window lines by rewriting before touching speed; rewrite
  weak opening words that cloned voices tend to swallow; dub genuinely
  overlapping lines as overlaps.
- **Take-level verification** — fix missing, swallowed or misattributed
  words before any human ear check; reserve ear checks for likeness and
  delivery judgment; verify review clips start before the first word and
  end after the last word decays; confirm stereo separation and loudness
  on the exact delivered file.
- **Versioned assembly** — plan segment and long-form titles before
  rendering to avoid redundant re-encodes; combine title and full-frame
  changes into one planned encode; decode-verify joins, duration, aspect
  ratio and channel layout; keep the previous version until the new one
  passes; distinct versioned filenames for every batch.
- **Checked publishing** — apply approved custom covers at upload; read
  back title, visibility, order, duration and cover before reporting done;
  report per platform and segment range; partial results are reported as
  partial, never rounded up to success.

## Install / Usage

This is an agent skill (a `SKILL.md` playbook), meant to be loaded by an
AI agent that drives your media tools (voice cloning, ffmpeg-style
assembly, platform uploaders).

1. Copy `SKILL.md` (and `skill.yaml` if your skill system uses it) into
   your agent's skills directory.
2. Give the agent a source sketch and ask it to follow the playbook:
   source voices → fit lines → verify takes → assemble segments and the
   long version → upload with read-back checks.
3. Build one representative segment first when a new voice, subtitle
   placement or cover style needs approval before a batch render.

## Repository structure

```
.
├── SKILL.md      # the full production playbook
├── skill.yaml    # skill metadata (name, title, description, category)
├── LICENSE
└── .gitignore
```

## Roadmap

- Worked example: one segment from voice sourcing to verified upload.
- Subtitle placement and cover-format checklists per platform.
- A take-scoring sheet template (duration, intelligibility, attribution).

## Contributing

Issues and pull requests are welcome — especially failure modes from real
productions (swallowed words, overlap handling, title re-encode traps) and
the checks that would have caught them earlier.

## License

MIT — see [LICENSE](LICENSE).
