askwright is released as a zip on GitHub, with the plugin manifest in the repository; there is no package registry. Dates are from the [releases](https://github.com/m4bwav/askwright/releases) page, read on 2026-10-24.

| Version | Released | Zip | What changed for callers |
|---|---|---|---|
| 0.1.1 | 2026-10-24 | askwright-0.1.1.zip, 45,676 bytes | The README links this wiki. `ask.py --version` prints `0.1.1` and the server identifies itself as `askwright/0.1.1`. Nothing else. |
| 0.1.0 | 2026-10-24 | askwright-0.1.0.zip, 45,589 bytes | The first version: question sets as data, the lint, the local page and the read-back. |

## From 0.1.0 to 0.1.1

Nothing to change. Between the two tags only the version strings and the README moved in the zip; `questions.json`, `answers.json` and every command are the same. The set format stays `"askwright": 1`; a future format would raise that number, and `lint` refuses any other value today (`version: the set must start with "askwright": 1`).

## Where the reasons are

Every change to the skill is in the [CHANGELOG](https://github.com/m4bwav/askwright/blob/main/CHANGELOG.md) as a `C-` entry with the finding, lesson or test run behind it, and a line in its "Release notes". The lessons from real use are in [LEARNINGS.md](https://github.com/m4bwav/askwright/blob/main/LEARNINGS.md).
