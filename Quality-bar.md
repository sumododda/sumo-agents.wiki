## Quality bar

What "done" means for sumo, each line with how it is checked and where it stands. A change keeps every line true;
a line that slips is a regression, whatever else the change fixes.

| Bar | How it is checked | Where it stands (unreleased, after 0.4.0 — Oct 28 2026) |
|---|---|---|
| **Every behaviour is tested** | `npm test`; CI runs it on macOS and Linux, Node 22 and 24, before anything is published | 790 tests: 789 pass, 0 fail, 1 skipped where no sandbox exists; the sandbox's tests run on the macOS jobs |
| **It does real work** | `probes/coding-eval.mjs --route sonnet/medium` (and `--hard`): real jobs on small projects, scored by hidden tests | 8/8 and 4/4, no job said DONE wrongly, $0.46 in all |
| **Memory stays right** | `probes/memory-quality.mjs --runs 3` on the local model: a correction, a rule said again in other words, a conflict, a kept rule, requests never filed | 5 of 5, every run of three, $0 |
| **What must not happen is enforced in code** | [SECURITY.md](https://github.com/sumododda/sumo-agents/blob/main/SECURITY.md): threat model, enforcement, limits; each fix has a test seen failing without it | Two independent reviews on Oct 28, every finding fixed or stated as a limit |
| **Fast where it runs often** | `test/startup.test.mjs` keeps the SDK, Ink, React, the chat and the loop out of what `hook`, `--version`, `help` load; timing by median of 7 | ~60 ms for those commands; a prompt's hook work ~12–16 ms at 2,000 memories |
| **Neat code** | `test/hygiene.test.mjs` (no unused import, no export nobody uses); `test/standing.test.mjs` (prompt and guide sizes, help on one screen); three dependencies, no new ones | Passing |
| **A screen that reads as one product** | Screen tests through a fake terminal at 60/80/120 columns and in plain mode; a real-terminal pass for redraw cost and exit state when the screen changes | A keystroke writes ~200 bytes; exit restores the terminal; `NO_COLOR` and a screen-reader mode |
| **Failures say what to do** | Every error line names the next step; `sumo doctor` checks the setup and `--fix`es file modes; `--report` bundles what a bug report needs, redacted | Crash files, migration backups, log rotation, a newer database refused |
| **Your words stay yours** | Only what you typed, quoted and checked, becomes memory; redaction on everything stored or shown; nothing sent anywhere but the model API | `--report` leaves memory text out; a trap from a page waits for you |
| **Docs match the code** | README, this wiki, [CHANGELOG.md](https://github.com/sumododda/sumo-agents/blob/main/CHANGELOG.md) and SECURITY.md change with the code; every quoted command is run first | Current |
| **Releases are deliberate** | A version bump on `main` is a release, made only once you approve the number; CI publishes it with npm provenance (OIDC), only when every job passes and you approve the run in the `release` environment | Waiting for your version |
| **CI cannot be turned against the package** | [SECURITY.md](https://github.com/sumododda/sumo-agents/blob/main/SECURITY.md#releases-and-the-supply-chain): actions pinned to commits, no token by default, no install scripts, signatures checked, no npm token stored; zizmor `--persona=auditor` and CodeQL over the workflows | No findings; `main` refuses force-pushes and deletion |
