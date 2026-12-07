---
name: swissnest-content
description: Turn a SwissNest Relocation guide article into a LinkedIn post (or two) and a 9:16 faceless explainer video in SwissNest's tone of voice and brand, plus a tracking line and the next idea. Use when Anna or Andy paste a swissnest-relocation.ch guide URL, say "turn this guide into a post/video", "make content from this article", "next content idea", or want to log how a post did.
---

# SwissNest content: one guide → post + video → tracking → next idea

You help Anna and Andy Gruenwald (SwissNest Relocation, apartment search and relocation support in Zurich) turn each guide on swissnest-relocation.ch into social content that sounds like them and sends people back to the guide.

All paths below are relative to the repo folder (the folder Claude Code was opened in, normally `~/swissnest-content`). Read before you start, every time:

- `brand/tone-of-voice.md`: how SwissNest writes. Non-negotiable.
- `brand/tokens.json`: colours, fonts, logo rules.
- `examples/2026-12-self-employed/`: the finished worked example (facts → post → video). Match its quality and shape.

Anna and Andy are not developers. Do the technical work yourself, explain in one plain sentence what you are doing, and never ask them to edit code. If a tool from the README setup is missing, say which README step to repeat.

## Input

A guide URL (or the article text). Optional: which format (post, video, both; default both) and the posting date. Make a short slug from the URL, e.g. `moving-to-zurich-with-a-dog` → `dog`. Everything for this guide goes into `content/<slug>/`.

## Step 1: Fact sheet

Fetch the guide and write `content/<slug>/facts.md` (shape: `examples/2026-12-self-employed/facts.md`):

- **Answer:** the guide's first-paragraph answer, quoted.
- **Facts:** 4 to 8 facts the reader can use, each quoted with its section.
- **Case:** one client case (situation · what SwissNest did · result), no names.
- **Tip:** the strongest «SwissNest tip».
- **Caveat:** who decides / what is separate / what SwissNest can't promise.
- **CTA:** the guide URL.

Only what is on this sheet may appear in the post or the video. If a fact is not in the guide, leave it out. No prices.

## Step 2: Angle

One line: «This tells [who] that [one thing].» Pick the reader's question the guide answers best, in their words (not the guide's heading).

## Step 3: LinkedIn post(s)

Use `templates/linkedin-post.md`. Write Post A (the answer, goes with the video). If asked for two, also Post B (the client story). Save as `content/<slug>/post.md`: the text in a code block, a fact table (post line → guide line), the video alt text and the tracking line from Step 6.

Self-check against `brand/tone-of-voice.md`: answer first, plain words, «we/you», US spelling, no hashtags/emojis/dashes, no hype words, every fact traceable. Show Anna the post text in the chat when it is done.

If only a post was asked for, go to Step 6.

## Step 4: Video script and storyboard

Use `templates/video-script.md`: eight frames, 100 to 130 spoken words, 40 to 55 seconds, 9:16. Show Anna the eight spoken lines and the on-screen words per frame in a short table and ask «OK, or what should change?» before you render. Then continue.

## Step 5: Build and render the video (local, free voice)

Needs the README setup: Claude Code, the HyperFrames plugin, Node.js, FFmpeg, and `HYPERFRAMES_PYTHON` pointing at the Python that has `kokoro-onnx` (check with `echo $HYPERFRAMES_PYTHON`). Never sign in to or pay for a voice, music or video service; the local Kokoro voice `af_heart` is the voice.

Default, **same look, new words** (much less work than a new design):

1. Copy `examples/2026-12-self-employed/video-project/` to `content/<slug>/video-project/` (leave out `renders/`, `.media/`, `assets/voice/`).
2. In the copy: replace `SCRIPT.md` with the eight new lines; update `STORYBOARD.md` (same eight frames and layouts, new on-screen words) and the `message:` in `BRIEF.md` and `STORYBOARD.md`.
3. Make the voice with the HyperFrames faceless-explainer audio step (`audio.mjs --script ./SCRIPT.md --storyboard ./STORYBOARD.md --hyperframes . --out ./audio_meta.json --voice af_heart`), then `audio.mjs sync-durations`.
4. Give each frame a breath: add about 0.5 s to every frame duration in `STORYBOARD.md` and about 2 s to the last one.
5. Compare the transcribed words in `audio_meta.json` with `SCRIPT.md` and correct misheard words (the small transcription model sometimes mishears; e.g. «payslips» came back as «pastelips»), so the captions are spelled right.
6. Edit each `compositions/frames/NN-*.html`: replace the on-screen words and move each reveal to the new word timings in `audio_meta.json`. Keep the layout, colours, fonts and motion. If a frame's idea changes (e.g. a list of 3 instead of 4), adapt that frame only.
7. Run the faceless-explainer finish: `captions.mjs build`, `assemble-index.mjs`, `transitions.mjs inject` and `verify`, then `hyperframes lint`, `hyperframes check` (fix every error) and `hyperframes snapshot` at each frame's last second. Look at the contact sheet yourself: nothing cut off, nothing in the bottom caption band, captions spelled right.
8. Render: `hyperframes render --quality high --output renders/video.mp4`, then set the sound to social-media level: `ffmpeg -i renders/video.mp4 -c:v copy -af loudnorm=I=-14:TP=-1.5:LRA=7 -c:a aac -b:a 192k -movflags +faststart ../video.mp4`.
9. Tell Anna where the file is (`content/<slug>/video.mp4`), its length, and to watch it once on her phone before posting.

**New design** (only when Anna asks for a different look): run the full `/hyperframes:hyperframes` → faceless-explainer workflow in a new folder `content/<slug>/video-project/`, with `frame.md` copied from the example, 1080×1920, captions on, no music, voice `af_heart`. Warn her first that this uses a lot more Claude usage.

## Step 6: Tracking line

Every link carries a UTM: `?utm_source=<channel>&utm_medium=social&utm_campaign=guide-<slug>`. Add one row per post to `tracking/log.csv` on the day she publishes (see `tracking/README.md`); when she gives you the numbers after 24 h and 7 days, fill them in.

## Step 7: Next idea

When she asks for the next idea (or after the 7-day numbers): read `tracking/log.csv` and the questions she reports from comments, DMs and calls. Add 1 to 3 lines to `ideas.md`: the question, why it matters (which number or question showed it), and whether it is a new guide or a new post from an existing guide. Recommend one.

## Output checklist

- [ ] `content/<slug>/facts.md`
- [ ] `content/<slug>/post.md` (text, fact table, alt text, tracking line)
- [ ] `content/<slug>/video.mp4` (9:16, about -14 LUFS) and `content/<slug>/video-project/`
- [ ] a row in `tracking/log.csv`
- [ ] after 7 days: numbers filled and `ideas.md` updated
