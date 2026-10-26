askwright is released as a zip on GitHub, with the plugin manifest in the repository; there is no package registry. Dates are from the [releases](https://github.com/m4bwav/askwright/releases) page, read on 2026-10-25.

| Version | Released | Zip | What changed for callers |
|---|---|---|---|
| 0.2.0 | 2026-10-25 | askwright-0.2.0.zip, 61,076 bytes | Study mode (`"mode": "study"`, `ask.py grade`, `read --attempt`), figures (`"figure"` media, `ask.py figure`), `add` takes a questions.json-shaped file. Decision sets behave as before. |
| 0.1.1 | 2026-10-24 | askwright-0.1.1.zip, 45,676 bytes | The README links this wiki. `ask.py --version` prints `0.1.1` and the server identifies itself as `askwright/0.1.1`. Nothing else. |
| 0.1.0 | 2026-10-24 | askwright-0.1.0.zip, 45,589 bytes | The first version: question sets as data, the lint, the local page and the read-back. |

## From 0.1.1 to 0.2.0

Nothing to change for decision sets. The wiki's 0.1.1 cases were run again against the 0.2.0 zip and printed the same output, apart from the version line. The set format stays `"askwright": 1`; the new fields are optional.

What is new:

- `"mode": "study"` on a set makes it a quiz, with `correct` and `why` on options, `topic`, `points`, `bonus`, `shuffle`, and `rubric` or `model_answer` on written questions. The server writes `results.json` with every attempt. See [Study mode](Study-Mode).
- Two commands, `grade` and `figure`, and `read --attempt N` ([Commands](Commands)).
- Two routes, `POST /api/submit` and `POST /api/retake`, used by study sets only ([Server and security](Server-and-Security)).
- A media item may be `{"figure": {...}}` instead of a file ([Figures](Figures)).
- `ask.py add` also takes a file shaped like `questions.json`, `{"questions": [...]}`. In 0.1.1 the same file failed with "lint failed; nothing was added" and seven errors about a question with no id (run against the 0.1.1 zip). In 0.2.0:

```console
$ python ask.py add ask/first round3.json
{
  "ok": true,
  "added": [
    "poster"
  ],
  "warnings": []
}
$ echo $?
0
```

- New lint rules for study sets, and a warning (`study-fields`) when `correct`, `rubric` or `model_answer` appear in a decision set ([Lint rules and errors](Lint-Rules-and-Errors#rules-for-study-sets)).
- Three sentences in the README and schema.md that this wiki found wrong in 0.1.1 were corrected: `--version` and usage errors do not print JSON, the Origin is checked on POST only, and `read --all` gives unanswered questions the state `unanswered`.

## From 0.1.0 to 0.1.1

Nothing to change. Between the two tags only the version strings and the README moved in the zip; `questions.json`, `answers.json` and every command are the same. The set format stays `"askwright": 1`; a future format would raise that number, and `lint` refuses any other value today (`version: the set must start with "askwright": 1`).

## Where the reasons are

Every change to the skill is in the [CHANGELOG](https://github.com/m4bwav/askwright/blob/main/CHANGELOG.md) as a `C-` entry with the finding, lesson or test run behind it, and a line in its "Release notes". The lessons from real use are in [LEARNINGS.md](https://github.com/m4bwav/askwright/blob/main/LEARNINGS.md).
