# Changelog

All notable changes to the B2B service blog pipeline template are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> **This is a template.** When you clone it to start a new vertical, reset
> `VERSION` to `1.0.0` and start a fresh changelog for that vertical. The
> entries below track the template itself, not any cloned pipeline.

## [2.5.0] - 2026-12-18

### Added
- Stage 2, "First-Person Facts" (Google's December 2026 rater guidelines): a "we", "our" or "I" line with a number, time span or event needs a source in the brief or inputs, or gets reworded. Self-audit step 6c checks it.

### Changed
- Stage 2 answer-pattern example: the unsourced "25-40% more calls" figure is gone. The example has no number.

## [2.4.0] - 2026-12-17

### Added
- Stage 4, "Look Back Before You Write Titles": list the last 12 article titles, skip a title shape that
  already appears twice, name the default title first, and make the 5 sets different in kind.
- Stage 11, Step 2a: look at the last 12 covers first, and name the default picture.

### Changed
- Stage 11 makes 2 scene ideas with 2 models each, not one prompt for all 4 models. Still 4 images per post.

## [2.3.1] - 2026-11-16

### Changed
- `qc-ai-tells.py`: the lists-of-three warning starts at 1 per 100 words (was 1 per 150). At 150 it fired on
  almost half of the real posts tested, so people stopped reading it.

## [2.3.0] - 2026-11-16

### Added
- `scripts/qc-ai-tells.py`, one file for AI-tell rules. Stage 9 (`qc.sh`) runs it before the other scans:
  - It removes paste leftovers from the draft by itself and lists each fix: hidden characters (zero-width,
    soft hyphen, odd spaces), ChatGPT citation markers (oaicite, contentReference, turn0search) and AI
    `utm_source` tags.
  - Chatbot text a person must rewrite ("Sure! Here's a draft", "I'd be happy to", "let me know if you")
    is a FAIL.
  - "It's not X, it's Y", "The result?", stock headings (Key Takeaways, Final Thoughts), "in this article",
    too many lists of three and too many bold-label bullets are warnings.
- Stages 2 and 3 put the same rules in the writer prompt (`qc-ai-tells.py --rules`), so the writer and the
  QC never disagree. Without the file, both skip it and the run continues.

## [2.2.0] - 2026-10-14

### Removed
- Gemini Deep Research is retired from Stage 0. Across multi-post batches about 30% of its
  unique numeric and named claims failed verification, and it needed a signed-in browser.
  Stage 0 now runs on Exa, Tavily, SearXNG and DuckDuckGo, with Firecrawl for fact-check
  fetches. `instructions/00-deep-research.md` Phase C is a one-line retired note, and the
  Gemini prompt section is gone.
- `scripts/blog-pipeline.sh` has no research mode and no Gemini login gate. The old 2nd
  argument (`all`, `no-gemini`, `yes`, `no`) and `BLOG_RESEARCH_MODE` are still accepted
  and ignored, so old commands keep working.
- The superpowers-chrome and Playwright setup steps, the `CHROME_*` and `GEMINI_*`
  settings, and their `doctor.sh` checks. `scripts/gemini-*` stay in the repo, marked
  retired, for manual use only.

## [2.1.0] - 2026-10-12

### Changed
- Stage 0 Phase B3 runs DuckDuckGo through the bundled CLI wrapper `scripts/ddgs-query.sh` (text, `--news`, `--extract URL`, with backend fallback) instead of the ddgs MCP, and it is required on every job. Install the package with `python3 -m pip install -U ddgs`. The ddgs MCP is no longer needed. `scripts/doctor.sh` checks for the package, and the batch allowlist includes the wrapper.

## [2.0.2] - 2026-10-09

### Changed
- The template moved into the AI Marketing Playbook repo as
  `claude-code/b2b-blog-pipeline/`. The old standalone repo is archived.
- README quick start: clone the playbook, then copy this folder out as your own project.

## [2.0.1] - 2026-10-09

### Fixed
- `services/searxng/searxng/settings.yml`: SearXNG's default engines returned no results from a residential connection (Google silent, DuckDuckGo and Startpage CAPTCHAs). It now ships with a tested engine set (`duckduckgo web`, `yep`, `yandex`, `fynd`) and says how to re-test engines. `docs/TOOLS.md` explains the failure mode.

## [2.0.0] - 2026-10-09

First public release. The template now runs on its own from a fresh clone, on
macOS or Linux, with no files from outside the repo.

### Added
- `scripts/`: the batch runner (`blog-pipeline.sh`), the input router, the Stage 9
  QC suite (`qc.sh` plus three Python checkers), `collect-post.py`, the Gemini
  Deep Research helpers, the SearXNG wrapper, and `doctor.sh`, which checks every
  tool and prints the install command for anything missing.
- `docs/TOOLS.md`: every command-line tool, Python package and MCP server the
  pipeline uses, with what it does, which stage needs it, what it costs, and
  install steps for macOS and Linux.
- `cover-generator/`: Stage 10 template covers. Four layouts, three color
  palettes, two free OFL fonts. Brand it in `theme.json` and `templates/`.
- `reference/image-rules/`: the photo-prompt and alt-text rules Stage 11 reads.
- `services/searxng/`: an optional local SearXNG (docker compose).
- `.env.example`, `requirements.txt`, `LICENSE`.
- `[YOUR_VERTICAL_SLUG]` placeholder for URL paths, so a vertical with a space ("commercial HVAC") still makes valid URLs.
- A warning before a batch when the Exa or Tavily MCP server isn't connected.

### Changed
- **Stage numbers.** Stage 10 is now the scripted template cover. The interactive
  AI cover stage moved to Stage 11 (`instructions/11-ai-cover-image.md`).
  `reference/image-settings.md` has a switch for each: `Template cover` and `AI cover`.
- The batch runner's headless stages now run with an allowlist of tools by
  default. `BLOG_PERMISSION_MODE=bypass` restores `--dangerously-skip-permissions`.
- Models, sleep timers, the per-stage timeout and service URLs are settings
  (`.env` or environment variables).
- Logs, the API usage log and the slug map live in `logs/` inside the project.
- `.gitignore` now keeps `posts/`, `briefs/`, `reports/`, `logs/` and `.env` out of git.
- Em-dash rule unified at 1 per 300 words of body copy, everywhere.
- Covers try the short H1 SEO title first, then the H2, then the H3 image title.

### Fixed
- `collect-post.py` read the slug map from a different place than the batch
  runner wrote it, so research filed under a topic slug never reached the post.
- The Gemini login preflight reported "login confirmed" when the check script
  was missing or not executable.
- An `inputs/` folder with only hidden files ended the run with no message.
- Values from the manifest were pasted into Python source, so a quote in a slug
  or path broke the run.
- The Gemini login check no longer writes the account email to disk.

### Removed
- The Ollama preflight (no stage used it), the Google Drive upload step, and the
  hooks into tools that don't ship with the template.
