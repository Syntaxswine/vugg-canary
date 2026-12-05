# vugg-canary

A nightly, deterministic regression sweep for
[vugg-simulator](../vugg/vugg-simulator). It runs the canonical engine across
many chemistry seeds × every scenario, reduces each scenario to a per-species
**frequency table**, and (Phase 2) diffs that fingerprint version-over-version
to raise an alarm when a new build silently moves what the rocks produce.

> **Why it exists:** a *correct* physics fix (the v196 sphalerite/wurtzite
> redox gate) silently halved an abundant, geologically-correct phase in one
> scenario — supergene mottramite fell from 96% → 47% of seeds via RNG-cascade
> displacement. It was caught only because someone ran a 100-seed sweep *by
> hand*. The canary does that sweep automatically, for every scenario, every
> version. See [PROPOSAL.md](PROPOSAL.md) for the full design.

## Status

- **Phase 1 — the sweep engine** ✅ Runs N chem-seeds × all scenarios, emits
  per-scenario frequency tables + per-seed digests, self-tests its seed-42 row
  against the committed baseline.
- **Phase 2 — the version-diff alarm** ✅ `src/diff.mjs` compares two swept
  versions and flags spawn-% moves past threshold (the mottramite-detector).
  `npm test` covers the alarm logic; a two-identical-sweeps diff confirms zero
  false positives on real engine output.
- **Phase 3a — the no-change short-circuit** ✅ `src/promote.mjs`. A full run
  whose SHA + canary version match the last data-bearing day, on a clean tree,
  is deterministically identical — so it writes a one-file `NO-CHANGE.json`
  (pointing `identical_to` the last real day) and skips the 3–4h sweep. A dirty
  tree never short-circuits (re-core a disturbed layer). `--force` overrides;
  manual `--scenario`/`--seeds` runs bypass it.
- **The alarm wired into the sweep** ✅ a full `--now` run now auto-diffs against
  the last data-bearing day and writes `diff-vs-<ver>_<date>.json` — one run
  both cores AND alarms (the real nightly behavior).
- **Phase 4 — `regenerate`** ✅ `src/regenerate.mjs <date> <scenario> <seed>`
  rebuilds any single run on demand from `(SHA, seed)` — the heavy tier is a
  cache, not lost data. Reproduces & verifies against the stored digest when the
  code matches.
- **Phase 5 — the scheduler** ✅ armed (daily 04:00). `src/schedule.mjs` prints
  what it would arm by default and arms nothing; `--install` (a deliberate
  human step) registers it, `--status` reads the live task back against
  `src/task-spec.mjs`, `--uninstall` removes it. Since 2026-10-28 the task runs
  **headless** (`conhost.exe --headless`): the visible console it used to open
  got closed or Ctrl+C'd mid-sweep, and 67 nightly sweeps in a row (2026-08-16
  → 10-25) died before one finished.
- **Resume** ✅ `src/resume.mjs`. A killed sweep's finished scenarios are reused
  by the next run instead of recomputed, but only under the exact same runtime
  (see [Resume](#resume-a-killed-sweep)).
- **Status glance** ✅ `src/status.mjs`, run by the vugg session-start ritual:
  the last finished observation and its age (⚑ STALE past 2 days), killed runs
  since, a sweep in progress, where the target came from and nights it could
  not be built, the last sweep's self-test and alarm, how many seeds fit one
  night and how busy the box was during that sweep, and any drift between the
  armed task and `src/task-spec.mjs`.
- **Follows main** ✅ `src/target.mjs` (2026-10-28). The canary sweeps its own
  vugg checkout and moves it to the newest `origin/main` before every full run,
  then installs and compiles it before sweeping (see
  [The target](#the-target-its-own-checkout-that-follows-main)). Until then it
  swept the checkout people work in, which sat on a September branch 94
  commits behind main, so it would have reported NO-CHANGE every night.

**3b**, the two-folder `today/`/`tomorrow/` promote, is now covered by the
canary's own checkout: main plays `tomorrow/`, and the canary's worktree is the
frozen `today/` that moves only at 04:00.

## Run it

```sh
node src/sweep.mjs --now                      # full sweep (config.seeds = 30): follow main, compile, sweep
node src/sweep.mjs --now --no-follow          # full sweep of the target where it is
node src/sweep.mjs --now --seeds 5 --scenario mvt,supergene_oxidation --no-publish   # smoke (never moves the target)
node src/sweep.mjs --help

node src/diff.mjs <olderVersionDir> <newerVersionDir>   # standalone regression diff
node src/regenerate.mjs <date> <scenario> <seed>        # rebuild one run on demand
node src/status.mjs                                     # glance: freshness, killed runs, alarm, task drift (session-start)
node src/schedule.mjs                                   # print the 04:00 task cmd (arms nothing)
node src/schedule.mjs --install                         # arm it headless (deliberate, human-only step)
node src/schedule.mjs --status                          # read the live task back, report drift
npm test                                                # alarm, short-circuit, status, creep, resume, target, box load, nightly (116 tests)
```

### The target: its own checkout that follows main

`vuggPath` is `../vugg/vugg-canary-target`, a detached worktree of the vugg
repo that belongs to the canary. Nobody works in it. A full run (the nightly)
does this before anything else:

1. **Follow.** `git fetch origin main`, then check the fetched tip out
   (detached). `meta.json`, `NO-CHANGE.json` and `TARGET-FAILED.json` record
   the move as `follow: {from, to, moved, fast_forward}`. A failed fetch keeps
   the old commit and the night goes on with it. A tracked edit in the checkout
   means someone worked in it: the canary leaves it where it is and records
   why, rather than discard the edit. An untracked file doesn't block the move.
2. **Short-circuit.** Same commit, canary version and seed count as the last
   sweep, on a clean engine: NO-CHANGE, and nothing is installed or built.
3. **Prepare.** `npm ci --ignore-scripts` when `package-lock.json` changed
   since the canary's last install (stamped in
   `node_modules/.canary-install.json`), then the compile step of vugg's
   `tools/build-all.mjs`: clean `dist/`, `tsc -p tsconfig.json`. Not all of
   `npm run build`: that also regenerates the narrative manifest and
   re-splices `index.html`, both tracked, and the harness reads only `dist/`.
   So the canary never edits its own checkout. If the install or the compile
   fails, the day gets a `TARGET-FAILED.json` (stage, commit, the output's
   tail), it is published like a NO-CHANGE day, and status flags it. The next
   night tries again.

Manual runs with `--scenario` or `--seeds` sweep the checkout as it is.
`--no-follow` does a full run without fetching. To recreate the checkout:

```sh
git -C ../vugg/vugg-simulator fetch origin main
git -C ../vugg/vugg-simulator worktree add --detach ../vugg-canary-target FETCH_HEAD
```

The next nightly installs and compiles it.

### Resume a killed sweep

A sweep writes each scenario's `frequency.json` + `seeds.json` the moment it
finishes and `meta.json` only at the end, so a killed sweep leaves its finished
scenarios behind. The next run reuses them instead of starting from scenario
one, first from an earlier attempt into the same day folder, then from the
newest killed run of another day (copied, never moved).

Reuse requires the **same runtime**: target commit, a clean engine tree, the
built `dist/` bytes, canary version, seed count, step rule, shape mode and Node
version hash into one key, stamped beside every finished scenario as a local
`identity.json`. A scenario is reused only when its stamp matches the key the
new run computes; an engine-dirty tree never resumes. The stamp is written last,
so a scenario killed mid-write is recomputed. Leftovers of a different runtime
in today's folder are moved aside to `v<N>.superseded-<UTC stamp>/`, not deleted.
`meta.json` records `runtime_identity` and which scenarios were `resumed`, and
from where. `--force` recomputes everything.

### The alarm (Phase 2)

`diff.mjs` compares two swept versions' frequency tables and flags, per
`(scenario, species)`:

- **abs_move** — both versions present it, `|Δ spawn-%| ≥ absPts` (29 at 55
  seeds; 15 at 200). The blunt, reliable signal; supergene mottramite 96→47 is
  this, and it still alarms at 55 seeds.
- **rel_move** — a rare-but-present species whose spawn-% swung ≥2×, with its
  high side at or above the floor, which the absolute gate would miss on
  low-frequency phases.
- **appeared / disappeared** — a phase crossed the present/absent line and the
  nonzero side clears the floor (below it is sampling noise).

The floor is 3 seeds' worth of the smaller of the two sweeps, never below 2%:
5.5% at 55 seeds, 4.7% at 64, 7.5% at 40, 10% at 30, 2% at 200
(`minSeedsForRel`, `minPctForRel`).

When the two sweeps differ in seed count, the larger is cut back to the
smaller's seeds first, rebuilt from its per-seed `seeds.json`, and the diff
file says so (`compared_on`). Every seed is deterministic, so on the same code
the shared seeds match exactly, while the extra seeds add only their own luck:
on 2026-11-02 the same commit swept with 64 seeds instead of 40 alarmed on
searles_lake/borax, 2/40 → 7/64, although seeds 1–40 were byte-identical in
all 41 scenarios. `seeds.json` stays local (gitignored), so a scenario
without one is compared whole and listed in `uncut_no_seeds_json`.

### Seed budget

Since 2026-11-03 the nightly sweeps **55 seeds**. It dropped from 200 to 30 on
2026-10-28: at v285 a seed cost 9.3 min across the 41 scenarios
(supergene_oxidation, tn457_barite_pulses, reactive_wall and bisbee were 74% of
it), so 200 seeds took 31 h and could not finish in a night. The
wall-dissolution proxy fix (vugg PR #41) brought that down at v286, but the
rate depends on the night: three sweeps of the same commit measured 7.2 min per
seed (2026-10-29), 4.6 (2026-11-01) and 5.3 (2026-11-02). The count went
30 → 40 → 64 as the fast nights came in, and back to 55 when the first 64-seed
sweep overran the window by 48 minutes. `absPts` moves with the seed count:
it is three standard errors of a spawn-% difference at the noisiest frequency,
`300·√(0.5/N)` points, so 15 at 200 seeds, 39 at 30, 34 at 40, 29 at 55 and
27 at 64. `status.mjs` flags a config where the two don't fit.

| seeds | sweep at v285 cost | sweep at v286, 5.3 min/seed | absPts |
|---|---|---|---|
| 200 | ~31 h | ~18 h | 15 |
| 64 | ~10 h | 5.8 h, measured 2026-11-02 | 27 |
| 55 | ~8.7 h | ~5.0 h | 29 |
| 50 | ~7.9 h | ~4.5 h | 30 |
| 40 | ~6.4 h | ~3.6 h (3.1 h measured on a fast night) | 34 |
| 30 | ~4.8 h | ~2.7 h (3.7 h measured on a busy night) | 39 |

Checked on the 10-26 sweep's own per-seed digests (one engine, so every alarm
is false): disjoint 30-seed blocks raise 0.8 false alarms per pair at 39 pts /
3 seeds (mostly rel_move; 0.33 with relMult 3), against 4.4 at 15 pts / 2%.

**Changing the count:** `status.mjs` divides each full, unresumed sweep's wall
time by its seeds plus the seed-42 self-test pass, and when at least a quarter
more seeds fit 04:00–09:00 than are configured it prints
`⚑ seeds: ~N fit 04:00–09:00 … go back up: seeds N, absPts M`. Take them, and
move `absPts` with them. That is how 30 became 40 and 40 became 64. It also
flags a sweep that overruns the night (`⚑ seeds: only ~N fit`), and the count
comes down the same way: that is how 64 became 55. When the seed line ends
`the night was busy, so the estimate reads low`, leave `seeds` and `absPts`
unchanged and tell the owner. At the 2026-11-02 rate 55
seeds fills the window, so a busy night will overrun, which loses nothing: the
sweep just ends late. Contention during the sweep only makes the estimate low. The no-change
short-circuit compares seed counts, so the first night after a change always
sweeps.

**How busy the box was:** a sweep's wall time is the code's cost times the
night's load, and one commit has measured 4.6 to 7.2 min per seed. The
2026-11-16 sweep took 5 h 26 min for 55 seeds (5.8 min per seed, against 4.8
on 2026-11-04) and status flagged `only ~50 fit`. The cause was another
agent's builds, test gates and browser benchmarks, which ran on this machine
all night: all 41 scenarios were 1.12–1.57 times slower, in every hour of the
night, on code whose cost had not changed (the two commits compiled and timed
side by side: 0.99). The scheduled task runs at Task Scheduler priority 7,
below normal, so the sweep yields to everything else. Nothing in the canary's
own record said so, and finding out took an hour in other tools' logs.

So from 2026-11-20 a sweep records the load itself, as `box_load` in
`meta.json` (`src/box-load.mjs`):

- `sweep.load_pct`: the share of all logical CPUs' time that was not idle
  between `started_at` and `generated_at`, from `os.cpus()` deltas. It includes
  the sweep's own thread: one busy thread is 6.25 points on this 8-core,
  16-thread box, so a sweep alone on the machine does not read 0. Windows calls
  this figure "% Processor Time", and the two agree: over one minute on
  2026-11-20, in thirty 2 s intervals, this reading averaged 20.45% and
  `Get-Counter` 20.39%. Task Manager shows a different counter,
  "% Processor Utility", which read 68 where "% Processor Time" read 60 in one
  12 s sample.
- `sweep.own_cpu_s` and `sweep.own_cpu_over_wall`: the sweep process's own CPU
  seconds, and those over its wall seconds. In a sweep of hours: near 1, the
  sweep ran whenever it wanted to, and what slowed it was each CPU-second
  doing less beside busy neighbours; well under 1, it was kept waiting for a
  CPU. (A smoke run of seconds reads low for another reason: most of it is the
  fetch and the compile, which run as child processes and are not counted.) In
  the nine 2026-11-18 timings, run from a shell and not from the below-normal
  task, with 34% to 76% of the box busy, it stayed between 1.01 and 1.18
  (Node's helper threads add to the main thread's time). Own CPU time is not
  a load-free cost: in those timings the same 55 seeds of amethyst_geode took
  159 CPU-seconds with 34% of the box busy and 323 with 76%.
- `scenarios.<name>`: `{ wall_s, load_pct, own_cpu_s }` around that scenario's
  seed loop. `selftest` is the same around the seed-42 pass, and is absent
  when the self-test was skipped. A scenario reused from a killed run was not
  timed and has no entry. A window under one second is too short for the CPU
  counters' 15.6 ms tick: it has its `wall_s` and neither of the other two.

`status.mjs` prints the sweep's figure after the rate in all three forms of
the seed line: `… 5.8 min/seed, box N% busy`. Read it against the sweep's first
scenarios as timed on this box on 2026-11-18, from a shell: with 35% of the
box busy they took 1.06 times as long as in the 2026-11-04 sweep, 1.28 times
at 48%, 1.7 at 56% and 2.0 at 70%. (How busy the box was on 2026-11-04 or on
2026-11-16 was not recorded.) When the overrun flag fires on a sweep whose
load, as printed, is 40% or more, the line ends
`; the night was busy, so the estimate reads low`. The clause reads the mean
of the whole sweep: an hour's burst on an otherwise quiet night shows in the
`scenarios` entries and not on this line. The rule, its thresholds and the
number it prints are what they were. A sweep from before 2026-11-20 has no
block and its line is unchanged. If the load cannot be read, the block is left
out and the sweep goes on.

It writes `diff-vs-<olderVer>.json` and prints a summary. Like the sweep, it's
passive: it *records* alarms and never exits nonzero — surfacing the move is the
job; a human adjudicates expected-churn (e.g. an RNG-derivation rebake lights up
many alarms by design) vs a real regression.

No `npm install` needed — the canary has **zero dependencies**. It dynamically
imports the target repo's `tools/_harness.mjs`, which resolves jsdom and the
built `dist/` bundle from vugg's own `node_modules`. (The target must have been
built once: `npm run build` in the vugg repo.)

## What it is (and isn't)

It's a **passive sediment scanner**, not a CI gate. Each night it cores the
stratum main has laid down (its own checkout, moved to main at 04:00) and
accretes a longitudinal record of what the rocks produce. It does **not** need to be the
newest version, and it never *halts* the gathering when something looks off — it
**annotates the sample honestly and keeps coring**. The value is the accreted
record over time, not catching the latest commit.

That principle shapes the guards below: they're honest *labels on a passive
sample*, not gatekeeping.

- **Same entrypoint as the baselines.** The sweep reuses vugg's
  `tools/_harness.mjs` verbatim and runs `defaultSteps ?? 100` — exactly what
  `gen-js-baseline.mjs` does. So a canary run is the same pure function of
  `(code, chem seed, shape seed)` the calibration tests rely on.
- **Seed-42 calibration note (every run).** Because the canonical shape is held
  at each scenario's authored `shape_seed` (decision A), the canary's `seed-42`
  row *equals* `tests-js/baselines/seed42_v<N>.json` by construction. The sweep
  records whether that equality held — a margin note on the core (did the drill
  read true depth?). A divergence is logged, not fatal.
- **Honest version + dirt labels.** `meta.json` stamps `{sha, dirty,
  dirty_files, dist_matches_source}`. A SHA can't see uncommitted edits or a
  stale `dist/`, so the scan records the disturbed-layer condition rather than
  trusting the SHA blindly. (Phase 3's no-change short-circuit will simply
  re-scan a dirty tree instead of skipping — when in doubt, gather the data.)

## Decisions taken (from the proposal's open list)

| # | Decision | Choice |
|---|----------|--------|
| 1 | Canonical shape seed | **(A)** `(chem=42, shape=scenario-authored)` — one source of truth with the baselines |
| 2 | Sweep axis | vary chemistry 1..N, hold shape (assemblage robustness is chem-driven) |
| 3 | Diff alarm threshold | ±15 spawn-% points, **plus** a >2× relative gate for rare-but-present species; at 30 seeds (2026-10-28) ±39 points and a 3-seed rare-species floor, at 40 seeds (2026-10-31) ±34 points, at 64 seeds (2026-11-02) ±27 points, at 55 seeds (2026-11-03) ±29 points |
| 4 | Commit the spine | yes — `frequency.json`/`meta.json`/diffs are committable; heavy tiers gitignored, regenerable |
| 5 | Seeds per night | 30 (2026-10-28), so a sweep finishes in a night; 40 (2026-10-31) and 64 (2026-11-02), once the wall-dissolution proxy fix was in main (status says when more fit); 55 (2026-11-03) after the first 64-seed sweep overran |
| 6 | What it sweeps | its own vugg worktree, moved to `origin/main` before every full run and compiled before sweeping (2026-10-28) |

## Output layout

```
logs/<date>/
  NO-CHANGE.json                  # instead of v<SIM>/: main unchanged since the last sweep (with the night's fetch)
  TARGET-FAILED.json              # instead of v<SIM>/: the target could not be installed or compiled
logs/<date>/v<SIM>/
  meta.json                       # sha, dirty, sim_version, seed axis, self-test, runtime identity, resumed,
                                  #   follow (where the checkout came from), target_prep, started_at, full_run,
                                  #   box_load (how busy the machine was: the run, the self-test, each seed loop)
  sweep-identity.json             # local: the runtime key + every attempt (pid, start, planned scenarios)
  <scenario>/
    frequency.json                # SPINE: per-species pct_present, mean_count, size dist (committable)
    seeds.json                    # heavy tier: every seed's digest (gitignored, regenerable)
    identity.json                 # local: the runtime key that produced this scenario (resume)
```

Phase 1 stores all per-seed digests in one compact `seeds.json` per scenario
rather than the proposal's `seed-NNN/` folders (6600 folders is filesystem-heavy
on Windows); the data is identical and still per-seed browsable. The folder
explosion can be added later if a use case needs it.
