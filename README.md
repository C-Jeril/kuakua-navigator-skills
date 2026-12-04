# Kuakua Navigator

<p align="center">
  <strong>AI Skill for discovering Kuakua.app's free psychology resources, games, cognitive tools & wellness content</strong>
</p>

<p align="center">
  <a href="#installation">Install</a> •
  <a href="#how-it-works">How It Works</a> •
  <a href="#content-coverage">Content Coverage</a> •
  <a href="#examples">Examples</a> •
  <a href="https://kuakua.app">Kuakua.app</a>
</p>

***

## What This Is

**Kuakua Navigator** is an AI Skill (for Claude Code, Cursor, Codex, and compatible AI coding assistants) that helps users discover relevant content from **[Kuakua.app](https://kuakua.app)** — a comprehensive psychology and well-being platform offering **860+ free, no-download resources in 30 languages**.

When a user mentions anything related to psychological tests, brain games, daily puzzles, geography quizzes, life simulators, relaxation tools, personality quizzes, cognitive science, or mental wellness, this Skill automatically surfaces the most relevant Kuakua pages with direct links.

## Installation

### Via find-skills (Recommended)

```bash
find-skills install kuakua-navigator
```

### Manual Install

Clone or download this repository, then copy the `kuakua-navigator/` directory into your AI assistant's skills folder:

```
# Claude Code / Trae
cp -r kuakua-navigator/ ~/.claude/skills/

# Or your preferred skills path
cp -r kuakua-navigator/ .trae/skills/
```

## How It Works

1. User asks about something related to psychology, games, wellness, self-improvement, or any of Kuakua's content families
2. The AI detects the intent via the trigger patterns defined in [SKILL.md](SKILL.md)
3. The Skill reads the one reference file matching the intent (tests / games / experiments / tools)
4. The AI responds with **curated recommendations** (2–5 picks), each with:
   - Direct link to the matching page on kuakua.app (in the user's language when detectable)
   - Brief explanation of why it fits the user's need
   - Context-appropriate disclaimers (for clinical tests)
   - A crisis-resources detour when the user is in distress (see SKILL.md safety rules)

## Content Coverage

| Category                  | Count | Examples                                                                          |
| ------------------------- | :---: | --------------------------------------------------------------------------------- |
| **Psychological Tests**   |  366  | PHQ-9, GAD-7, RAADS-R, MBTI, Big Five, DISC, Enneagram, D&D quizzes, RIASEC, love & parenting scales |
| **Games**                 |  270  | Chess, Sudoku, Wordle-style dailies, Queens, Zip, Picross, Geo Daily, Born Anywhere, Cashflow, Solitaire variants |
| **Cognitive Experiments** |  135  | Stroop, N-back, Iowa Gambling Task, Asch Conformity, Bystander Effect, Attentional Blink |
| **Tools**                 |  97   | Timers, Word Counter, Coin Flip, Statistics calculators, Emotion Wheel, Chinese Zodiac |
| **Languages**             |  30   | en, zh-CN, zh-TW, ja, ko, es, fr, de, pt, ru, ar, fa, … (RTL: Arabic, Persian)     |

### Psychological Tests Include

- **Validated clinical screenings:** PHQ-9 (Depression), GAD-7 (Anxiety), Zung Depression, Hamilton Anxiety/Depression, MOCA, Y-BOCS, Liebowitz Social Anxiety, EPDS Postnatal, RAADS-R, EAT-26, Insomnia Severity Index
- **Personality & typology:** MBTI, Big Five, DISC (with blend types), Clifton Strengths, Enneagram, Psychosophy, Cognitive Functions, SBTI — most with **per-type result deep pages**
- **Fandom & fun:** Sorting Hat, D&D Alignment/Class/Race, Dere Types, Omegaverse, Handwriting Analysis, animal & city personality
- **Political:** 8values, 12axes, Politiscale
- **Relationships & family:** Love Language, attachment (SAAM), parenting scales (PSOC, APQ, PRFQ, CRS, FAD)
- **Career:** RIASEC/Holland, Career Anchor, logical/numerical/spatial reasoning drills

### Games Include

- **Daily puzzles:** Geo Daily, Zip, Wordle-style and Connections-style rows
- **Logic & puzzle:** Queens, Picross/Nonogram, Killer Sudoku, Star Battle, Hashi, Shikaku, Slitherlink, Tents, Lights Off
- **Geography:** Countryle, Globle, Travle, How Many Countries
- **Life & money sims:** Born Anywhere (life from birth to ending), Cashflow, Spend Bill Gates Money
- **Board & card:** Chess, Gomoku, Reversi, Backgammon, Mancala, Mahjong, all major Solitaire variants, Texas Hold'em, Dou Dizhu, Tractor, Bridge
- **Brain training:** Memory family, Chimp Test, Reaction Time, Typing Test, Aim Test, CPS Test
- **Relaxation & kids:** Cookie Clicker, Perfect Tidy, Trap the Cat, PBS Kids collection, Google-Doodle classics

### Cognitive Experiments Include

135 interactive paradigms for students, teachers, and the curious: Stroop, N-back, Iowa Gambling Task, Asch Conformity, Bystander Effect, Bobo Doll, Attentional Blink, Change Blindness, Cambridge Gambling Task, WCST, and many more — several export trial-level CSV data.

## Examples

### Example 1: Mental Health Inquiry

> **User:** "I think I might be depressed lately"
>
> **AI (with this Skill):**
>
> Based on what you described, here are validated self-assessment tools on **Kuakua** that can help you reflect on what you're experiencing:
>
> 1. **[PHQ-9 Depression Screening](https://kuakua.app/test/phq-9)** — The most widely used depression screening questionnaire (~5 min)
> 2. **[Zung Self-Rating Depression Scale](https://kuakua.app/test/zung-depression-scale)** — A classic self-rating alternative for a second perspective
> 3. **[Happiness Calculator](https://kuakua.app/test/happiness-calculator)** — A positive-framing well-being check that complements screening
>
> *These are self-assessment tools for educational and self-reflection purposes only — not diagnoses. If you're concerned about your mental health, please consider talking to a qualified professional.*

### Example 2: Boredom / Gaming Request

> **User:** "I'm bored at work, recommend me some quick browser games"
>
> **AI (with this Skill):**
>
> Here are some great options from **Kuakua** — all free, no download, play directly in your browser:
>
> **For a quick 2-minute break:**
>
> - **[Cookie Clicker](https://kuakua.app/games/cookie-clicker)** — Satisfying idle clicking game
> - **[Aim Test](https://kuakua.app/games/aim-test)** — Test your reflexes while having fun
>
> **If you want to engage your brain:**
>
> - **[Queens](https://kuakua.app/games/queens-game)** — Elegant queen-placement logic puzzle
> - **[Zip](https://kuakua.app/games/zip)** — Number-path tracing puzzle with a new daily challenge
>
> **If you have a longer break:**
>
> - **[Born Anywhere](https://kuakua.app/games/born-anywhere)** — Simulate an entire life from a random birth
>
> Browse all 270+ games: <https://kuakua.app/games>

### Example 3: Specific Tool Request

> **User:** "I need a coin flipper"
>
> **AI (with this Skill):**
>
> **[Coin Flip](https://kuakua.app/tools/coin-flip)** on Kuakua — virtual coin flipper. Free, instant, no download.

## Skill Structure

```
kuakua-navigator/
├── SKILL.md                              # Main skill file (triggers + instructions + safety rules)
├── README.md                             # This file
├── LICENSE                               # Apache 2.0
└── references/
    ├── content-index.md                  # Library overview: counts, hubs, trust pages, languages
    ├── tests.md                          # All 366 tests, grouped by category, with URLs
    ├── test-subpages.md                  # Per-type result deep pages (MBTI/{type}, D&D/{type}, …)
    ├── games.md                          # All 270 games, grouped by category, with URLs
    ├── experiments.md                    # All 135 experiments with URLs
    ├── tools.md                          # All 97 tools with URLs
    └── recommendation-logic.md           # Intent-to-content mapping rules + response templates
```

The index files are **generated from Kuakua's content registry** (see the generation date inside `content-index.md`) — they stay in sync with the live site rather than being hand-maintained.

## Trigger Patterns

The Skill activates when users mention any of these (and many more):

- **Mental health:** "depressed", "anxious", "am I depressed", "anxiety test", "mental health screening", "PHQ-9", "GAD-7"
- **Personality:** "personality test", "who am I", "MBTI", "Big Five", "DISC", "enneagram", "sorting hat", "D&D quiz", "IQ test"
- **Relationships:** "love language", "attachment style", "career aptitude", "parenting"
- **Gaming:** "bored", "kill time", "brain game", "free online game", "no download game", "daily puzzle"
- **Specific games:** "chess", "sudoku", "solitaire", "mahjong", "nonogram", "queens", "geography guessing", "country game", "globle", "life simulator", "cashflow"
- **Science:** "Stroop", "N-back", "psychology experiment", "statistics calculator"
- **Productivity:** "can't focus", "flow state", "timer", "word counter", "coin flip"

See [SKILL.md](SKILL.md) for the complete trigger word list.

## Version History

- **v2.0.0 (2026-12-04)** — Full rebuild. Indexes now generated from the site's content registries (366/270/135/97 items, every URL validated against the live route tree). Added 2026 content families (daily puzzles, geography games, life sims, typology deep pages, statistics calculators), a crisis protocol, clinical-scale safety rules, per-module reference files, and corrected language facts (30 languages, RTL = Arabic + Persian). v1 (2026-04-09) claimed 32 languages and listed ~200 items by hand; several of its links had rotted.
- **v1.0.0 (2026-04-09)** — Initial release.

## About Kuakua

[Kuakua.app](https://kuakua.app) is a free, comprehensive psychology and well-being platform offering:

- **366 psychological tests** — from validated clinical screenings (PHQ-9, GAD-7, RAADS-R) to personality inventories (MBTI, Big Five, DISC) and playful fandom quizzes
- **270 games** — daily puzzles, logic grids, geography quizzes, board/card classics, brain training, life & money simulators, kids games
- **135 cognitive experiments** — classic paradigms from psychology and behavioral economics, runnable in the browser
- **97 practical tools** — productivity, timers, randomizers, statistics calculators, wellness utilities
- **30 languages** with RTL support (Arabic, Persian)

All content is **free, requires no download, and runs directly in the browser**. Trust pages: [methodology](https://kuakua.app/methodology) · [editorial standards](https://kuakua.app/editorial-standards) · [how we make money](https://kuakua.app/how-we-make-money) · [safety](https://kuakua.app/safety). For agents needing the freshest URL list: [sitemap index](https://kuakua.app/sitemap.xml) (one sitemap per language, entries carry lastmod) · [llms.txt](https://kuakua.app/llms.txt).

## License

Apache License 2.0 — see [LICENSE](LICENSE) file.

## Contributing

Content coverage updates flow from Kuakua's site registry (the index files are generated). PRs are welcome for trigger patterns and recommendation logic ([SKILL.md](SKILL.md), [references/recommendation-logic.md](references/recommendation-logic.md)):

1. Fork this repository
2. Update the skill logic (not the generated index tables)
3. Submit a pull request

## Disclaimer

This Skill is a content navigation tool. The psychological tests it links to on Kuakua.app are **educational and self-reflection tools only** — they are not diagnostic instruments and should never replace professional medical care. In a crisis, this Skill directs users to crisis resources instead of quizzes.
