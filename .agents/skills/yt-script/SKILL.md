---
name: yt-script
description: >-
  Write a YouTube video script from a raw idea - hook options off 21
  formulas, scored, then the full spoken script with the retention beats
  marked. Use whenever the user wants a video script, a hook, an opening
  line, "what should I say", "write my next video", or is about to record
  and does not have the first fifteen seconds yet.
---

# yt-script

## Project context (Codex)

Run the examples from the repository root. Use Brazilian Portuguese when requested or implied by the project. Keep the output adapted to the actual video format and length (including Shorts and TikTok). The original utilities use English-language lexical heuristics where applicable; for PT-BR, treat such scores and keyword matches as directional only, and do not translate them into predicted performance. Nothing is published automatically.

One idea into a script somebody finishes.

Two tools live in this folder and both actually run. Use them. Do not eyeball the hook.

```bash
python3 .agents/skills/yt-script/hookscore.py hooks.txt              # rank your hook options
python3 .agents/skills/yt-script/hookscore.py --hook "one line"      # score a single one
```

## Before you write

1. Read `.agents/youtube/voice.md` from the project root if it exists. It is the user's approved voice profile. If absent, use the current briefing for a first draft, or ask for up to three of their own video examples when a faithful voice match matters. See `.agents/youtube/voice.example.md`; only save or update the project profile when the user requests it.
2. Never invent a number, a result or a source. If a figure would strengthen it and you do not have
   one, ask for it or write the line without it.

## The shape

**The first 15 seconds is the whole job.** It does three things or the video leaks: confirm the
click the title promised, open a question the viewer cannot close, and prove the payoff exists.

1. **Hook.** Write FIVE against [the 21 formulas](hooks.json), run them through `hookscore.py`,
   keep the top two, and show the user both with their scores. Never hand over one hook.
2. **The turn** (0:15-0:45). Say what the video is going to do, in one sentence, and start doing it.
   No channel intro, no "before we get started", no subscribe pitch. Those are the single most
   common cause of the 0:30 cliff.
3. **The body.** One idea per beat. Mark each beat with what is ON SCREEN, not just what is said -
   a talking head with nothing to look at is a podcast.
4. **The payoff.** Deliver the thing the hook promised, explicitly, and say that you are delivering
   it: "that is the prompt, it is in the description".
5. **The close.** One ask. Not three.

## What to hand back

- the two best hooks with their scored panels
- the script, beat by beat, with `[ON SCREEN: ...]` on every beat
- the runtime estimate at 150 words per minute
- one line naming which formula the winning hook used and why it fits this idea

## The gate

Nothing here publishes. This skill writes and you publish. Every output ends in a block the user
copies, and the last line of every run is the question: **ship it, or change it?**
