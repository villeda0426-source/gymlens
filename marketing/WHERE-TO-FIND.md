# Where to find SpotLift marketing files

Start here if you need a marketing file. All paths start at the project root.

- Repo: `villeda0426-source/gymlens`, branch `release/next`
- Project folder on the owner's Mac: `/Users/villedajr/SpotLift`
- **GitHub** = in the repo. **Mac only** = not in the repo, so a cloud agent or fresh clone will not have it. Ask the owner for it; do not regenerate it, because that costs credits.

## Finished content

| What | Path | Where |
|---|---|---|
| Prison treadmill short: video (38 s, 1080x1920) | `marketing/prison-treadmill/prison-treadmill.mp4` | Mac only (124 MB) |
| Its captions: Reels, TikTok, Shorts, pinned comment, posting notes | `marketing/prison-treadmill/captions.md` | GitHub |
| Its preview: frames from the video | `marketing/prison-treadmill/contact-sheet.jpg` | GitHub |
| Its script and shot list (copy) | `marketing/prison-treadmill/story.json` | GitHub |
| Static ad images (10; numbers 5 and 10 are in Spanish) | `clients/spotlift/ads/*.png` | Mac only |

## Working files

| What | Path | Where |
|---|---|---|
| Static ad prompts | `clients/spotlift/ads/*.req.json` | GitHub |
| Short's original script; edit this one, then re-render | `clients/spotlift/shorts/prison-treadmill/story.json` | GitHub |
| Short's clips, stills, character sheets, audio | `clients/spotlift/shorts/prison-treadmill/` | Mac only |

## Read before writing anything new

| What | Path | Where |
|---|---|---|
| Ad style guide: colors, voice, claims to avoid | `clients/spotlift/ad-style-guide.md` | GitHub |
| Market research: audience, barriers, sources | `docs/research/2026-11-08-market/README.md` | Mac only (not committed) |

## Adding new content

1. Make a folder: `marketing/<short-name>/`.
2. Put the finished file and a `captions.md` in it.
3. Add a row to "Finished content" above and say whether it is on GitHub or Mac only. MP4 files under `marketing/` are kept out of Git.
4. Never put passwords, keys or customer data in these folders.
