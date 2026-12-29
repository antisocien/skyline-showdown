# Devpost submission draft — Skyline Showdown: Booth Rush

Category: **Category 3 (Event Mini Game)**
Deadline: 2027-01-12 14:00 ET (2027-01-13 03:00 AWST)

## Tagline (one line)

90 seconds, one arena, one booth best score — a walk-up arena shooter any fan
can play, understand, and immediately want to run back.

## Inspiration

Booth games live or die on three seconds: a fan walking past has to get it,
want it, and finish it before the queue behind them gets restless. We designed
backwards from that moment — a hard 90-second clock, one-button start,
spectator-readable HUD, and a persistent booth best that turns every run into
a small public rivalry.

## What it does

You pilot a sky-blue ship in a neon arena above a city skyline. Rival ships
pour in from the edges in four readable types — chasers, telegraphed dashers,
strafing shooters, and armored tanks. Kills build a combo; every 8 combo
raises your score multiplier. Destroyed rivals drop energy cores that magnet
to you and refresh your combo timer. At 35 seconds remaining, the ACE — a boss
with a spread shot worth 2,500 × multiplier — enters. At 15 seconds, the
arena flips into Final Surge: red border, faster spawns, double-value cores.
Time-up brings a rank screen (Rookie to Sky Legend) with takedowns, max
combo, cores and accuracy, plus the booth best to beat on the next run.

Controls are booth-simple: WASD + mouse, or two thumbs on touch (left moves,
right auto-fires). Space dashes with brief invulnerability. Power-ups (Rapid
Fire, Triple Shot, Shield, +1 Hull) keep comebacks alive. All art is drawn in
code and all sound is synthesized — fully original, no third-party assets or
trademarks.

## How we built it

A single self-contained HTML file: Canvas 2D rendering with glow effects, a
fixed-timestep-friendly update loop, WebAudio-synthesized SFX, and zero
dependencies so it runs offline on any booth laptop or tablet. The spawn curve
and rival unlock schedule (dashers 9s, shooters 20s, tanks 34s, ACE 55s) were
tuned so one session contains a full difficulty arc. A seeded
`?shot=title|game|showcase|end` mode renders deterministic showcase frames for
screenshots. The full loop was verified by driving headless Chrome over CDP
with simulated input — title, countdown, combat, boss window, time-up and
restart all pass with zero JS errors.

## JetBrains tools used

[TO COMPLETE AFTER THE REAL WEBSTORM PASS — do not submit placeholder claims.
Planned: open the project in WebStorm with the hackathon trial, run
inspections and the final tuning/verification pass there, serve the demo from
the IDE, and commit the genuine `.idea` folder. Replace this section with the
specific features actually used.]

## Challenges

Making 90 seconds feel like a complete arc — warm-up, escalation, boss,
climax, payoff — without menus or progression. The combo economy was the key:
one resource that rewards aggression (multiplier), sustains itself through
cores, and resets on a hit, so every second has a decision in it. Keeping the
frame spectator-readable at hall distance drove the oversized HUD and the
unmistakable Final Surge state change.

## Accomplishments

A complete, original, zero-dependency booth game in one file: four enemy AIs,
a boss, power-ups, combo scoring, ranks, persistent booth best, touch
controls, synthesized audio, and headless-verified stability.

## What's next

Booth leaderboard with initials entry, a 2-player versus mode on one keyboard,
and difficulty presets for staff-run tournaments.

## Built with

JavaScript, HTML5 Canvas, WebAudio. [Add JetBrains WebStorm once the pass is
done.]

## Try it

[Demo link — static host or repo `index.html`.]
[Repo link — public GitHub/GitLab/Bitbucket with LICENSE at root.]
[YouTube demo video, ≤3 minutes — see VIDEO_SCRIPT.md.]
