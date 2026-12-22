<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `ask.py` 0.67.1, printed from the tool's own help.

| command | what it does |
|---|---|
| [`new`](#new) | start a question set: a folder with questions.json |
| [`templates`](#templates) | list question templates from ~/.askwright/templates and installed plugins |
| [`lint`](#lint) | check a set; errors block serving |
| [`serve`](#serve) | check a set and serve its page on this computer |
| [`remote`](#remote) | show, turn on or off the opt-in for answering from other devices |
| [`release`](#release) | the owner lets a held remote answer through |
| [`status`](#status) | counts of a set; --wait-done waits for All done |
| [`claim`](#claim) | take this All done for one continuation |
| [`pending`](#pending) | answered sets no session has picked up, and open sets still waiting |
| [`read`](#read) | print the answers |
| [`sweep`](#sweep) | answer sets nothing records as used, in piles (dry run) |
| [`consume`](#consume) | record that the answers were acted on |
| [`dismiss`](#dismiss) | drop a set from Unprocessed and the week warning for good |
| [`pixels`](#pixels) | write one PNG mask per brush of a pixels answer (white on transparent) |
| [`figure`](#figure) | draw a figure to an SVG file, to look at before you use it |
| [`grade`](#grade) | study sets: list ungraded written answers, or write grades back |
| [`close`](#close) | close questions that are settled, replaced or withdrawn |
| [`add`](#add) | add questions from a file to a set |
| [`inline`](#inline) | print the open questions for the chat, without a page |
| [`stop`](#stop) | stop the set's own server |
| [`register`](#register) | add an existing set to the shared dashboard |
| [`project`](#project) | create or update a project record; with no name, list projects |
| [`picks`](#picks) | pick one image per item from a folder of candidates |
| [`shortcut`](#shortcut) | put an icon on the desktop that starts and opens the dashboard |
| [`gh-post`](#gh-post) | post the questions to a GitHub issue or pull request comment |
| [`gh-pull`](#gh-pull) | make a local set from a GitHub askwright comment |
| [`gh-reply`](#gh-reply) | post this set's answers back to its GitHub comment |
| [`gh-applied`](#gh-applied) | after acting on the answers: say so on GitHub; a held pull request is ready |
| [`gh-answers`](#gh-answers) | read answers posted by gh-reply |
| [`dashboard`](#dashboard) | run the shared server: the inbox and every registered set, on one port |

## new

Start a question set: a folder with questions.json

<details><summary>Usage and options</summary>

```text
usage: ask.py new [-h] --title TITLE [--id ID] [--asked-by ASKED_BY] [--product PRODUCT]
                  [--session SESSION] [--agent-session AGENT_SESSION] [--agent-app {,vscode}]
                  [--project PROJECT] [--project-description PROJECT_DESCRIPTION]
                  [--project-path PROJECT_PATH] [--continue-prompt CONTINUE_PROMPT |
                  --continue-prompt-file FILE] [--back-link URL LABEL] [--template TEMPLATE]
                  [--var NAME=VALUE]
                  dir

positional arguments:
  dir

options:
  -h, --help            show this help message and exit
  --title TITLE
  --id ID
  --asked-by ASKED_BY
  --product PRODUCT
  --session SESSION
  --agent-session AGENT_SESSION
                        Claude Code session id to resume on All done (default:
                        $CLAUDE_CODE_SESSION_ID)
  --agent-app {,vscode}
                        where that session runs: vscode adds Open in VS Code (default: from
                        $CLAUDE_CODE_ENTRYPOINT)
  --project PROJECT     required: the project these questions are for, a placeholder name if need
                        be
  --project-description PROJECT_DESCRIPTION
                        what the project is; required when the project is new
  --project-path PROJECT_PATH
                        the project's folder, shown beside its name
  --continue-prompt CONTINUE_PROMPT
                        text the page's 'Copy continue prompt' button copies
  --continue-prompt-file FILE
                        the same, read from a file
  --back-link URL LABEL
                        link in the page header back to the project's own review page
  --template TEMPLATE   start from a plugin's question template (ask.py templates lists them)
  --var NAME=VALUE      fills {{NAME}} in the template
```

</details>

## templates

List question templates from ~/.askwright/templates and installed plugins

<details><summary>Usage and options</summary>

```text
usage: ask.py templates [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## lint

Check a set; errors block serving

<details><summary>Usage and options</summary>

```text
usage: ask.py lint [-h] [--no-probe] set

positional arguments:
  set

options:
  -h, --help  show this help message and exit
  --no-probe  skip the ffprobe codec check
```

</details>

## serve

Check a set and serve its page on this computer

<details><summary>Usage and options</summary>

```text
usage: ask.py serve [-h] [--no-probe] [--port PORT] [--own] [--open] [--detach] [--force]
                    [--remote] [--for FOR]
                    set

positional arguments:
  set

options:
  -h, --help   show this help message and exit
  --no-probe   skip the ffprobe codec check
  --port PORT  give the set its own server on this port (0: any free one)
  --own        its own server, not the shared one
  --open       open the page in the default browser
  --detach     run in the background and return at once
  --force      serve despite lint errors
  --remote     also reachable over Tailscale; off until a person opts in
  --for FOR    also let this listed person open it (repeatable)
```

</details>

## remote

Show, turn on or off the opt-in for answering from other devices

<details><summary>Usage and options</summary>

```text
usage: ask.py remote [-h] [--enable] [--disable] [--host HOST] [--owner OWNER]
                     [--add-person ADD_PERSON] [--remove-person REMOVE_PERSON]

options:
  -h, --help            show this help message and exit
  --enable
  --disable
  --host HOST           this computer's Tailscale name (found automatically)
  --owner OWNER         the owner's Tailscale login (found automatically)
  --add-person ADD_PERSON
  --remove-person REMOVE_PERSON
```

</details>

## release

The owner lets a held remote answer through

<details><summary>Usage and options</summary>

```text
usage: ask.py release [-h] [--reject] set qid

positional arguments:
  set
  qid

options:
  -h, --help  show this help message and exit
  --reject    drop it instead
```

</details>

## status

Counts of a set; --wait-done waits for All done

<details><summary>Usage and options</summary>

```text
usage: ask.py status [-h] [--wait-done] [--timeout TIMEOUT] [--interval INTERVAL] [--claim] set

positional arguments:
  set

options:
  -h, --help           show this help message and exit
  --wait-done
  --timeout TIMEOUT
  --interval INTERVAL
  --claim              on done, take the one continuation; see claim.claimed
```

</details>

## claim

Take this All done for one continuation

<details><summary>Usage and options</summary>

```text
usage: ask.py claim [-h] [--by BY] set

positional arguments:
  set

options:
  -h, --help  show this help message and exit
  --by BY
```

</details>

## pending

Answered sets no session has picked up, and open sets still waiting

<details><summary>Usage and options</summary>

```text
usage: ask.py pending [-h] [--cwd CWD] [--hook]

options:
  -h, --help  show this help message and exit
  --cwd CWD   only sets for this folder
  --hook      print Claude Code SessionStart output for the current folder
```

</details>

## read

Print the answers

<details><summary>Usage and options</summary>

```text
usage: ask.py read [-h] [--since SINCE] [--all] [--attempt ATTEMPT] [--by BY] [--json] set

positional arguments:
  set

options:
  -h, --help         show this help message and exit
  --since SINCE
  --all              include unanswered questions
  --attempt ATTEMPT  study sets: that attempt instead of the latest submitted one
  --by BY            who read it (shown on the dashboard)
  --json             pixels questions: every marked pixel, not only counts and boxes
```

</details>

## sweep

Answer sets nothing records as used, in piles (dry run)

<details><summary>Usage and options</summary>

```text
usage: ask.py sweep [-h] [--apply] [--prompts PROMPTS] [--by BY] [--min-days MIN_DAYS]

options:
  -h, --help           show this help message and exit
  --apply              mark the used pile consumed, move dead registry entries aside
  --prompts PROMPTS    write one prompt per project for the sets left to this file
  --by BY
  --min-days MIN_DAYS  younger sets go to the fresh pile and are left alone
```

</details>

## consume

Record that the answers were acted on

<details><summary>Usage and options</summary>

```text
usage: ask.py consume [-h] [--by BY] [--note NOTE] set

positional arguments:
  set

options:
  -h, --help   show this help message and exit
  --by BY      the session or agent that used them
  --note NOTE  what the answers were used for
```

</details>

## dismiss

Drop a set from Unprocessed and the week warning for good

<details><summary>Usage and options</summary>

```text
usage: ask.py dismiss [-h] [--by BY] [--note NOTE] set

positional arguments:
  set

options:
  -h, --help   show this help message and exit
  --by BY      who dismissed it
  --note NOTE  why
```

</details>

## pixels

Write one PNG mask per brush of a pixels answer (white on transparent)

<details><summary>Usage and options</summary>

```text
usage: ask.py pixels [-h] --out OUT set qid

positional arguments:
  set
  qid

options:
  -h, --help  show this help message and exit
  --out OUT
```

</details>

## figure

Draw a figure to an SVG file, to look at before you use it

<details><summary>Usage and options</summary>

```text
usage: ask.py figure [-h] spec out

positional arguments:
  spec
  out

options:
  -h, --help  show this help message and exit
```

</details>

## grade

Study sets: list ungraded written answers, or write grades back

<details><summary>Usage and options</summary>

```text
usage: ask.py grade [-h] [--apply FILE] [--attempt ATTEMPT] set

positional arguments:
  set

options:
  -h, --help         show this help message and exit
  --apply FILE       grades to write: {"<qid>": {"points": n, "feedback": "..."}}
  --attempt ATTEMPT  that attempt instead of the latest submitted one
```

</details>

## close

Close questions that are settled, replaced or withdrawn

<details><summary>Usage and options</summary>

```text
usage: ask.py close [-h] [--superseded-by SUPERSEDED_BY | --withdrawn REASON] [--by BY]
                    set qids [qids ...]

positional arguments:
  set
  qids

options:
  -h, --help            show this help message and exit
  --superseded-by SUPERSEDED_BY
  --withdrawn REASON
  --by BY
```

</details>

## add

Add questions from a file to a set

<details><summary>Usage and options</summary>

```text
usage: ask.py add [-h] [--replace] [--force] [--no-probe] set file

positional arguments:
  set
  file

options:
  -h, --help  show this help message and exit
  --replace
  --force
  --no-probe
```

</details>

## inline

Print the open questions for the chat, without a page

<details><summary>Usage and options</summary>

```text
usage: ask.py inline [-h] set

positional arguments:
  set

options:
  -h, --help  show this help message and exit
```

</details>

## stop

Stop the set's own server

<details><summary>Usage and options</summary>

```text
usage: ask.py stop [-h] set

positional arguments:
  set

options:
  -h, --help  show this help message and exit
```

</details>

## register

Add an existing set to the shared dashboard

<details><summary>Usage and options</summary>

```text
usage: ask.py register [-h] set

positional arguments:
  set

options:
  -h, --help  show this help message and exit
```

</details>

## project

Create or update a project record; with no name, list projects

<details><summary>Usage and options</summary>

```text
usage: ask.py project [-h] [--description DESCRIPTION] [--repo REPO] [--dir DIR]
                      [--remove-repo REMOVE_REPO] [--remove-dir REMOVE_DIR] [--goal GOAL]
                      [--remove-goal REMOVE_GOAL] [--status {active,needs-direction,paused,done}]
                      [--needs-direction QUESTION] [--note NOTE] [--prompt-run FILE] [--list]
                      [name]

positional arguments:
  name

options:
  -h, --help            show this help message and exit
  --description DESCRIPTION
  --repo REPO           a repository URL (repeat for more)
  --dir DIR             a local directory (repeat for more)
  --remove-repo REMOVE_REPO
  --remove-dir REMOVE_DIR
  --goal GOAL           a goal of the project (repeat for more)
  --remove-goal REMOVE_GOAL
  --status {active,needs-direction,paused,done}
  --needs-direction QUESTION
                        flag the project as waiting on the owner's call
  --note NOTE           add a dated entry to the project's history
  --prompt-run FILE     record that a continue or session prompt was run
  --list
```

</details>

## picks

Pick one image per item from a folder of candidates

<details><summary>Usage and options</summary>

```text
usage: ask.py picks [-h] {build,export} ...

positional arguments:
  {build,export}
    build         candidate images -> pick sets, one item per screen
    export        answered picks -> picks.json, merged

options:
  -h, --help      show this help message and exit
```

</details>

## shortcut

Put an icon on the desktop that starts and opens the dashboard

<details><summary>Usage and options</summary>

```text
usage: ask.py shortcut [-h] [--dir DIR] [--startup]

options:
  -h, --help  show this help message and exit
  --dir DIR   folder for the shortcut instead of the desktop
  --startup   start the shared server at sign-in instead (Windows)
```

</details>

## gh-post

Post the questions to a GitHub issue or pull request comment

<details><summary>Usage and options</summary>

```text
usage: ask.py gh-post [-h] --repo REPO --issue ISSUE [--no-draft] set

positional arguments:
  set

options:
  -h, --help     show this help message and exit
  --repo REPO
  --issue ISSUE
  --no-draft     leave an open pull request's draft state alone
```

</details>

## gh-pull

Make a local set from a GitHub askwright comment

<details><summary>Usage and options</summary>

```text
usage: ask.py gh-pull [-h] [--out OUT] ref

positional arguments:
  ref         OWNER/REPO#N or a comment URL

options:
  -h, --help  show this help message and exit
  --out OUT
```

</details>

## gh-reply

Post this set's answers back to its GitHub comment

<details><summary>Usage and options</summary>

```text
usage: ask.py gh-reply [-h] set

positional arguments:
  set

options:
  -h, --help  show this help message and exit
```

</details>

## gh-applied

After acting on the answers: say so on GitHub; a held pull request is ready

<details><summary>Usage and options</summary>

```text
usage: ask.py gh-applied [-h] [--commit COMMIT] [--note NOTE] set

positional arguments:
  set

options:
  -h, --help       show this help message and exit
  --commit COMMIT  the commit that applies them
  --note NOTE
```

</details>

## gh-answers

Read answers posted by gh-reply

<details><summary>Usage and options</summary>

```text
usage: ask.py gh-answers [-h] ref

positional arguments:
  ref

options:
  -h, --help  show this help message and exit
```

</details>

## dashboard

Run the shared server: the inbox and every registered set, on one port

<details><summary>Usage and options</summary>

```text
usage: ask.py dashboard [-h] [--port PORT] [--detach] [--open] [--stop] [--remote]

options:
  -h, --help   show this help message and exit
  --port PORT  default 47631, or ASKWRIGHT_PORT
  --detach
  --open
  --stop
  --remote     also reachable over Tailscale, for the owner's login only; off until a person opts
               in
```

</details>

## picks build

Candidate images -> pick sets, one item per screen

<details><summary>Usage and options</summary>

```text
usage: ask.py picks build [-h] --out OUT [--project PROJECT]
                          [--project-description PROJECT_DESCRIPTION] [--group GROUP]
                          [--per-set PER_SET] [--prefix PREFIX] [--title TITLE] [--why WHY]
                          [--look-for LOOK_FOR] [--guesses GUESSES] [--background BACKGROUND]
                          [--background-all BACKGROUND_ALL] [--existing EXISTING] [--skip-picked]
                          [--batch BATCH] [--replace]
                          dir

positional arguments:
  dir

options:
  -h, --help            show this help message and exit
  --out OUT             folder for the sets
  --project PROJECT
  --project-description PROJECT_DESCRIPTION
  --group GROUP         file name regex with groups item and label
  --per-set PER_SET
  --prefix PREFIX       set ids are PREFIX-1, -2, ...
  --title TITLE
  --why WHY
  --look-for LOOK_FOR
  --guesses GUESSES     JSON: {item: {option, why, confidence}}
  --background BACKGROUND
                        JSON: {item: text}; what the item is, where it is used, what led here
  --background-all BACKGROUND_ALL
                        background for items missing from --background; {item} is replaced
  --existing EXISTING   a picks.json: earlier picks become low guesses
  --skip-picked
  --batch BATCH
  --replace
```

</details>

## picks export

Answered picks -> picks.json, merged

<details><summary>Usage and options</summary>

```text
usage: ask.py picks export [-h] --out OUT [--batch BATCH] sets [sets ...]

positional arguments:
  sets

options:
  -h, --help     show this help message and exit
  --out OUT
  --batch BATCH
```

</details>
