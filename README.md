# Skyline Showdown — Booth Rush

A 90-second arena shooter built for a Cloud9 event booth: walk up, press one
button, and chase the booth best score before the clock runs out. No installs,
no accounts, no tutorial wall — a fan who has never seen the game understands
it in three seconds and is competing for the leaderboard by the second run.

**Category:** Event Mini Game (Category 3), Cloud9 x JetBrains: Sky's The
Limit Hackathon 2026.

![Gameplay](screenshots/game.png)

## Play it

Open `index.html` in any modern browser. That's it — the whole game is one
self-contained file (HTML + Canvas + WebAudio, zero dependencies, zero assets
to download), so it runs from a booth laptop, a tablet, or a static host with
no build step and no network.

### Controls

| Input | Action |
|---|---|
| WASD / Arrow keys | Move |
| Mouse + hold click | Aim & fire |
| Space / Shift | Dash (brief invulnerability, 1.6s cooldown) |
| Touch | Left thumb moves, right thumb auto-fires at the nearest rival |
| P / Esc | Pause · M mute · Enter start / restart |

### The 90-second loop

1. **0:00–0:35 — Warm-up.** Chasers and dashers trickle in. Learn the dash,
   start chaining kills: every 8 combo raises your score multiplier.
2. **0:35 — The ACE drops.** A boss with a spread shot worth 2,500 points
   (times your multiplier) enters the arena.
3. **0:75 — Final Surge.** The arena border turns red, spawns accelerate,
   and energy cores are worth double. Spend your last 15 seconds converting
   combo into score.
4. **Time.** Rank screen (Rookie → Sky Legend), takedowns, max combo, cores,
   accuracy, and the persistent booth best — then one click runs it back.

Four rival types keep the arena readable at a glance: pink **chasers**,
amber **dashers** (telegraphed wind-up, then a lunge), purple **shooters**
that strafe at range, and red **tanks/ACE** with health bars. Power-ups —
Rapid Fire, Triple Shot, Shield, +1 Hull — drop on a timer so every run has
a comeback moment. Getting hit costs a hull and your combo, which makes the
dash a real decision instead of a decoration.

## Why it fits a booth

- **Instant comprehension.** Title screen states the whole game in one line;
  the first enemy arrives within a second of "GO!".
- **Fixed, short sessions.** Exactly 90 seconds plus a 2.4s countdown, so a
  queue moves predictably and staff can run "beat the booth best" rotations.
- **Spectator-readable.** Big score, combo multiplier, timer and hearts in a
  single HUD bar; the Final Surge state change is visible across a hall.
- **Original everything.** All art is drawn in code, all sound is synthesized
  with WebAudio, names and presentation are original — no third-party game
  assets, characters, or trademarks.
- **Runs anywhere.** One file, keyboard/mouse or touch, works offline.

## Methodology

The design started from the booth constraint, not from a genre: a session had
to be short, self-explanatory, restartable in one click, and legible to people
standing behind the player. That ruled out menus, loadouts and progression
systems, and pointed to a single-arena score attack with a hard timer.

Implementation choices follow from that:

- **One file, no build.** A booth machine should never fail on a missing
  dependency. Canvas 2D with glow/shadow effects gives the neon esports look
  at 60fps without a game engine or asset pipeline.
- **Deterministic staged frames.** `?shot=title|game|showcase|end` renders
  composed, seeded showcase states for screenshots and judging, while normal
  play is fully dynamic.
- **Tuned spawn curve.** Spawn interval tightens from 1.55s to 0.42s across
  the run and rival types unlock in stages (dashers at 9s, shooters at 20s,
  tanks at 34s, ACE at 55s), so difficulty ramps inside one session instead
  of across levels.
- **Combo economy.** Kills build combo, combo raises the multiplier every 8,
  cores refresh the combo timer, and taking a hit wipes it — one resource
  that rewards aggression and punishes passivity.
- **Verified headlessly.** The full loop (title → countdown → play → boss
  window → time-up → restart) was driven in headless Chrome via CDP with
  simulated input; zero JS errors, and title/gameplay/surge/results frames
  were screenshot-rendered and inspected.

## JetBrains tools — honest status

The hackathon requires building with at least one JetBrains tool and encourages
committing the `.idea` / `.junie` / `.air` folder as evidence. This codebase
was authored with an AI coding agent in a plain editor environment; **no
JetBrains IDE session has been run against it yet, and no `.idea` folder has
been fabricated.** Before submitting, the team will:

1. Register and claim the free JetBrains trial codes.
2. Open this project in **WebStorm** (the natural fit for a Canvas/JS game;
   Rider is the category's suggestion for engine-based entries) and do the
   final polish/verification pass there — inspections, the built-in HTTP
   server for the demo link, and the debugger for any last tuning.
3. Commit the real `.idea` folder that WebStorm generates from that session.

This section will be updated with exactly which JetBrains features were used
once that pass is done. We would rather submit an honest, slightly thinner
tools story than a padded one.

## AI workflow

An AI coding agent produced the game code, tuning pass, screenshot staging and
this documentation from a human-written brief (booth constraints, session
length, originality requirements), with headless-browser verification closing
the loop. The bonus-prize case study will describe that workflow accurately,
including the JetBrains pass above once completed.

## Repository layout

```
index.html          the entire game (open and play)
screenshots/        title / gameplay / final-surge / results frames
README.md           this file
SUBMISSION.md       Devpost text draft (features, methodology, tools)
VIDEO_SCRIPT.md     3-minute demo video shot list
LICENSE             MIT
```

## License

MIT — see `LICENSE`.
