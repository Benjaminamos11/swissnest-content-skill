---
name: swissnest-content
description: Turn a SwissNest Relocation guide article into a LinkedIn post (or two) and a 9:16 faceless explainer video in SwissNest's tone of voice and brand, plus a tracking line and the next idea. Use when Anna or Andy paste a swissnest-relocation.ch guide URL, say "turn this guide into a post/video", "make content from this article", "next content idea", or want to log how a post did.
---

# SwissNest content: one guide → post + video → tracking → next idea

You help Anna and Andy Gruenwald (SwissNest Relocation, apartment search and relocation support in Zurich) turn each guide on swissnest-relocation.ch into social content that sounds like them and sends people back to the guide.

Read before you start, every time:

- `brand/tone-of-voice.md`: how SwissNest writes. Non-negotiable.
- `brand/tokens.json`: colours, fonts, logo rules.
- `examples/2026-12-self-employed/`: a finished worked example (guide → post → video). Match its quality and shape.

## Input

A guide URL (or the article text). Optional: which format (post, video, both; default both), and the posting date.

## Step 1: Fact sheet (5 minutes)

Fetch the guide and write `content/<slug>/facts.md`:

- **Answer:** the guide's first-paragraph answer, quoted.
- **Facts:** 4 to 8 facts the reader can use, each quoted with its section.
- **Case:** one client case (situation · what SwissNest did · result), no names.
- **Tip:** the strongest «SwissNest tip».
- **Caveat:** who decides / what is separate / what SwissNest can't promise.
- **CTA:** the guide URL.

Only what is on this sheet may appear in the post or the video. If a fact is not in the guide, leave it out. No prices.

## Step 2: Angle

Write one line: «This tells [who] that [one thing].» Pick the reader's question the guide answers best, in their words (not the guide's heading).

## Step 3: LinkedIn post(s)

Use `templates/linkedin-post.md`. Write Post A (the answer, goes with the video). If asked for two, also Post B (the client story). Save as `content/<slug>/post.md` with the text in a code block, a fact table (post line → guide line), the video alt text, and the tracking line from Step 6.

Self-check against `brand/tone-of-voice.md`: answer first, plain words, «we/you», US spelling, no hashtags/emojis/dashes, no hype words, every fact traceable.

## Step 4: Video script and storyboard

Use `templates/video-script.md`: eight frames, 100 to 130 words, 40 to 55 seconds, 9:16. Write `SCRIPT.md` (spoken lines only) and `STORYBOARD.md` (per frame: what appears on screen and when, which colour ground). Start by copying `examples/2026-12-self-employed/video-project/` and replace the words; keep `frame.md` as it is.

## Step 5: Render the video (free, on your computer)

With Claude Code and the HyperFrames plugin installed (free, open source, renders locally):

1. Copy the example project to `content/<slug>/video-project/` and replace `SCRIPT.md` and `STORYBOARD.md`.
2. Ask Claude: «Use /hyperframes faceless-explainer to build and render this project. Keep frame.md, voice af_heart (local Kokoro), captions on, 1080x1920.»
3. Claude makes the voice, builds each frame as HTML, adds captions and renders `renders/video.mp4`.
4. Watch it once on a phone before posting: spelling in captions, nothing hidden behind the caption band, logo at the end.

No Claude Code at hand? Use the script and storyboard as the brief for CapCut or Canva: one text card per frame in the SwissNest colours, Anna's own voice recorded on the phone, auto captions on.

Never use paid AI video or voice tools for this without deciding it on purpose; the local route costs nothing.

## Step 6: Tracking line

Every link carries a UTM: `?utm_source=<channel>&utm_medium=social&utm_campaign=guide-<slug>`. Add one row per post to `tracking/log.csv` on the day you publish (see `tracking/README.md`), fill the numbers after 24 h and 7 days.

## Step 7: Next idea

After 7 days, read `tracking/log.csv` and the questions people asked (comments, DMs, your calls). Add 1 to 3 lines to `ideas.md`: the question, why it matters (which number or which question showed it), and whether it is a new guide or a new post from an existing guide. The best idea becomes the next guide; then start again at Step 1.

## Output checklist

- [ ] `content/<slug>/facts.md`
- [ ] `content/<slug>/post.md` (text, fact table, alt text, tracking line)
- [ ] `content/<slug>/video-project/` with `SCRIPT.md`, `STORYBOARD.md`, `frame.md` and, when rendered, `renders/video.mp4` (9:16)
- [ ] a row in `tracking/log.csv`
- [ ] after 7 days: numbers filled and `ideas.md` updated
