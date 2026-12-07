# SwissNest content skill

From one guide on swissnest-relocation.ch to a LinkedIn post and a short faceless video, in your tone of voice and colours, with tracking so you know which topic to write next.

```
research → idea → guide article → LinkedIn post + 9:16 video → tracking → next idea
```

The worked example is your guide [How to rent in Zurich if you're self-employed](https://www.swissnest-relocation.ch/zurich-relocation-blog/moving-to-zurich-self-employed), turned into a post and a 45-second video: `examples/2026-12-self-employed/` (`post.md`, `video.mp4`).

---

## What you need

| | |
|---|---|
| **A Mac** | The steps below are for macOS. |
| **A paid Claude plan** | Claude Pro is enough for posts. For videos, Claude Max is the safer choice: building a video uses a lot of Claude, and on Pro you may hit the usage limit in the middle of one. |
| **A GitHub account** | Send Benjamin your GitHub username; you get an invitation by email to this private repository. Accept it before step 4. |
| **About 30 minutes, once** | You type the commands below one by one into the Terminal app. Nothing here costs money except the Claude plan. |

## Setup (once)

Open the **Terminal** app (Spotlight: press ⌘ Space, type «Terminal», press Enter). Copy each grey box, paste it into Terminal, press Enter, and wait until it has finished before the next one. When Terminal asks for a password, it is your Mac login password (you won't see it while typing).

**1. Homebrew** (installs the other tools). Skip this if `brew --version` already shows a version.

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Then make it available in Terminal (Macs with an M1 chip or newer; on older Intel Macs skip this line):

```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile && eval "$(/opt/homebrew/bin/brew shellenv)"
```

**2. The tools for the video** (Node.js, FFmpeg, Python, Git, GitHub):

```bash
brew install node ffmpeg python@3.11 git gh
```

**3. The free voice** (Kokoro, runs on your Mac; about 350 MB is downloaded the first time a voice is made):

```bash
"$(brew --prefix)/bin/python3.11" -m venv ~/.venvs/hyperframes-tts && ~/.venvs/hyperframes-tts/bin/pip install kokoro-onnx soundfile
```

```bash
echo 'export HYPERFRAMES_PYTHON="$HOME/.venvs/hyperframes-tts/bin/python"' >> ~/.zshrc && source ~/.zshrc
```

**4. This repository** on your Mac, in a folder called `swissnest-content`. The first command signs you in to GitHub: choose *GitHub.com*, *HTTPS*, *Yes*, *Login with a web browser*, then follow the browser.

```bash
gh auth login
```

```bash
gh repo clone Benjaminamos11/swissnest-content-skill ~/swissnest-content
```

**5. Claude Code** (Claude in the Terminal, with your Claude plan):

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Close Terminal and open it again, then:

```bash
claude plugin marketplace add heygen-com/hyperframes && claude plugin install hyperframes@hyperframes
```

**6. First start.** This opens Claude in your content folder. The first time it asks you to log in to your Claude account in the browser and whether you trust the folder: answer yes.

```bash
cd ~/swissnest-content && claude
```

To check that everything is in place, type this into Claude and press Enter:

```
Check that my setup for the swissnest-content skill is complete (Node, FFmpeg, HYPERFRAMES_PYTHON with kokoro-onnx, HyperFrames plugin) and tell me in one line what is missing.
```

## Every new guide

Open Terminal and start Claude in your content folder:

```bash
cd ~/swissnest-content && claude
```

Then type what you want, for example:

| You type | You get |
|---|---|
| `Turn this guide into a LinkedIn post and a video: <guide link>` | Fact sheet, the post, then the eight video lines for your OK, then the video |
| `Write the LinkedIn post for this guide: <guide link>` | Post only |
| `Write a second post for this guide, the client story` | Post B, for one or two weeks later |
| `Change frame 3 of the video: …` | That frame changed and the video rendered again |
| `I posted the self-employed post today on LinkedIn` | A row in the tracking log |
| `Numbers after 7 days for self-employed on LinkedIn: 1200 impressions, 31 clicks, 400 video views, 2 calls booked` | Numbers saved |
| `What should our next guide be?` | 1 to 3 ideas from your numbers and questions, one recommended |

Your files land in `~/swissnest-content/content/<guide>/`: `post.md`, `video.mp4` and the video project. To open the folder in Finder, type `open ~/swissnest-content/content` in Terminal.

Before posting: watch the video once on your phone, and post it as a native video with the post text (alt text is in `post.md`).

To get updates of this skill later: `cd ~/swissnest-content && git pull`.

---

## How we go from one article to both formats

**1. Pull the facts out of the guide.** Not a summary: the guide's answer sentence, 4 to 8 usable facts, one client case, the best «SwissNest tip» and one caveat (who decides, what is separate). Only what is on this sheet may appear in the post or the video. That keeps every claim checkable and the content true to the guide.

**2. Pick one angle.** One sentence: «This tells [self-employed people moving to Zurich] that [they can rent without Swiss payslips if they show how they'll pay].» The hook is the reader's question in their words, not the guide's heading.

**3. Write the post from the template** (`templates/linkedin-post.md`): hook, answer, ✓ list, the catch, one client case, the tip, the link with UTM. 180 to 320 words. A second post from the same guide tells the client story a week or two later.

**4. Cut the same facts into eight video frames** (`templates/video-script.md`): hook, answer, list, number, catch, tip, caveat, close. 100 to 130 spoken words, about 45 to 55 seconds, 9:16. The words appear as they are spoken; big serif type and simple shapes in your colours do the work, no faces or stock photos. New videos keep the look of the example and change the words, which keeps them consistent and quicker to make.

**5. Render, check on a phone, post.** The video renders on your own Mac with a free voice.

**6. Track.** Every link carries `?utm_source=linkedin&utm_medium=social&utm_campaign=guide-<slug>`. One row per post in `tracking/log.csv`; numbers after 24 hours and 7 days, including calls booked.

**7. Next idea.** The topics that bring visits and calls, and the questions people ask in comments and on your calls, go into `ideas.md`. The best one becomes the next guide.

## Without the setup

The posts also work in the normal Claude app: start a chat, paste the contents of `brand/tone-of-voice.md` and `templates/linkedin-post.md`, then the guide link. For a video without the setup, use `templates/video-script.md` as the brief in CapCut or Canva: one text card per frame in your colours (`brand/tokens.json`), your own voice recorded on the phone, automatic captions on.

## What's inside

| Path | What |
|---|---|
| `.claude/skills/swissnest-content/SKILL.md` | The skill: the seven steps Claude follows (loads by itself when Claude is started in this folder) |
| `brand/tone-of-voice.md` | How SwissNest writes (from your guides and pages) |
| `brand/tokens.json` | Colours, fonts and logo rules from your website |
| `brand/swissnest-logo.png`, `brand/swissnest-mark.png` | Your logo and the nest mark |
| `templates/linkedin-post.md` | Post structure and checks |
| `templates/video-script.md` | The eight-frame video structure |
| `tracking/README.md`, `tracking/log.csv` | UTM rule and the results log |
| `ideas.md` | Backlog for the next guides and posts |
| `examples/2026-12-self-employed/` | The worked example: facts, post, video and the full video project new videos start from |
| `content/` | Where your new posts and videos go |

## Credits

Fonts in the example project: Playfair Display and PT Serif (SIL Open Font License). Video built with HyperFrames (Apache 2.0) and the Kokoro voice (Apache 2.0), all running locally.
