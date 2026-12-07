# SwissNest content skill

From one guide on swissnest-relocation.ch to a LinkedIn post and a short faceless video, in your tone of voice and colours, with tracking so you know which topic to write next.

```
research → idea → guide article → LinkedIn post + 9:16 video → tracking → next idea
```

The worked example in `examples/2026-12-self-employed/` is the guide [How to rent in Zurich if you're self-employed](https://www.swissnest-relocation.ch/zurich-relocation-blog/moving-to-zurich-self-employed) turned into a post and a 45-second video (`examples/2026-12-self-employed/video.mp4`).

## How we go from one article to both formats

**1. Pull the facts out of the guide.** Not a summary: the guide's answer sentence, 4 to 8 usable facts, one client case, the best «SwissNest tip» and one caveat (who decides, what is separate). Only what is on this sheet may appear in the post or the video. That keeps every claim checkable and the content true to the guide.

**2. Pick one angle.** One sentence: «This tells [self-employed people moving to Zurich] that [they can rent without Swiss payslips if they show how they'll pay].» The hook is the reader's question in their words, not the guide's heading.

**3. Write the post from the template** (`templates/linkedin-post.md`): hook, answer, ✓ list, the catch, one client case, the tip, the link with UTM. 180 to 320 words. A second post from the same guide tells the client story a week or two later.

**4. Cut the same facts into eight video frames** (`templates/video-script.md`): hook, answer, list, number, catch, tip, caveat, close. 100 to 130 spoken words, about 45 to 55 seconds, 9:16. The words appear as they are spoken; big serif type and simple shapes in your colours do the work, no faces or stock photos.

**5. Render, check on a phone, post.** The video renders on your own computer (free, see below). Post the video natively with Post A; put the alt text in.

**6. Track.** Every link carries `?utm_source=linkedin&utm_medium=social&utm_campaign=guide-<slug>`. One row per post in `tracking/log.csv`; numbers after 24 hours and 7 days, including calls booked.

**7. Next idea.** The topics that bring visits and calls, and the questions people ask in comments and on your calls, go into `ideas.md`. The best one becomes the next guide.

## Use it with Claude

1. Install [Claude Code](https://claude.com/claude-code) (or use the Claude desktop app's Code tab).
2. Put the skill where Claude finds it:
   ```bash
   git clone https://github.com/Benjaminamos11/swissnest-content-skill ~/.claude/skills/swissnest-content
   ```
3. For the video, install the free HyperFrames plugin (open source, renders on your computer with a free local voice):
   ```bash
   claude plugin marketplace add heygen-com/hyperframes
   claude plugin install hyperframes@hyperframes
   ```
   The free local voice needs Python 3.10+ and `pip install kokoro-onnx soundfile` once; Claude can set that up for you.
4. Ask: «Turn this guide into a LinkedIn post and a video: <guide URL>». Claude follows `SKILL.md` step by step and saves everything under `content/<slug>/`.

Without Claude: `templates/` works as a checklist on its own. The video script and storyboard are also a brief for CapCut or Canva (one text card per frame, your colours, your own voice).

## What's inside

| Path | What |
|---|---|
| `SKILL.md` | The skill: the seven steps Claude follows |
| `brand/tone-of-voice.md` | How SwissNest writes (from your guides and pages) |
| `brand/tokens.json` | Colours, fonts and logo rules from your website |
| `brand/swissnest-logo.png`, `brand/swissnest-mark.png` | Your logo and the nest mark |
| `templates/linkedin-post.md` | Post structure and checks |
| `templates/video-script.md` | The eight-frame video structure |
| `tracking/README.md`, `tracking/log.csv` | UTM rule and the results log |
| `ideas.md` | Backlog for the next guides and posts |
| `examples/2026-12-self-employed/` | The worked example: post, video, script, storyboard and the full video project |

## Credits

Fonts in the example project: Playfair Display and PT Serif (SIL Open Font License). Video built with HyperFrames (Apache 2.0) and the Kokoro voice (Apache 2.0), all running locally.
