# Works with

askwright is a page for questions. Any plugin that would otherwise stop and wait for you can write a question set instead, carry on, and read the answers later. That makes it the most widely used partner in this family.

## grindwright

**Handoff.** When [grindwright](https://github.com/m4bwav/grindwright) meets a decision it can't make (which art direction, whether to cut a feature), it writes the question into an askwright set and records the set's id in its ledger next to the waiting item. Then it switches to a lane that needs no one. At the start of the next session it runs `ask.py read` on every set it knows, acts on what you answered, and closes those items.

**Example.** An overnight grind on a game leaves three sets: art (two style picks with images), sound (keep or redo a footstep set) and design (a balance question with a recommended answer). In the morning you open one page, answer all of them in a few minutes, and the next session uses your answers.

**Use both when** work should continue without you and you'd rather answer in batches than be interrupted.

## Media plugins: musicwright, sfxwright, pixelwright, voicewright, cinewright

**Handoff.** These plugins make candidates (takes, variations, sprites, voices, shots) and put them on an askwright page as a pick question with the media inline. The answer, and any note you write, goes back as JSON, which they read to keep the chosen file and drop the rest.

**Example.** [musicwright](https://github.com/m4bwav/musicwright) renders four takes of a combat loop, loudness-matched, and asks "which one?" with a player for each. You choose take 3 with the note "less brass". The next pass starts from take 3 and uses your note.

**Use both when** the choice is about how something looks or sounds. Chat can only show you a list of filenames.

## tokenwright

**Handoff.** [tokenwright](https://github.com/m4bwav/tokenwright)'s `tw.py` sizes askwright's skill and reference files. Because askwright loads in many sessions, every line it drops saves tokens across all of them.

**Use both when** you change askwright's skill text and want to see whether it grew.

## fractalwright

[fractalwright](https://github.com/m4bwav/fractalwright): fractalwright puts candidate fractal renders on an askwright page so the pick is made side by side.
