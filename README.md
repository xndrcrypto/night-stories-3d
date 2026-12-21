# Cerita Malam 3D

A production skill for 3D horror animated films on the **Cerita Malam** channel by **XANDER** — locked characters, clean text with no black boxes, and a render workflow you can stop and resume at any time.

![Cerita Malam 3D cover](assets/cover.jpg)

`Version 1.0` · `English` · `1920x1080 output` · `Buyer license`

---

## What is this?

**Cerita Malam 3D** is a skill for the Muse AI agent that locks in the production style of the Cerita Malam horror animation channel. Once installed, every new video — including ones started in a brand-new chat — automatically uses the same characters, text rules, and production workflow. You bring the script and the voice recordings, and the rest follows the recipe in this skill.

Films are built as real 3D scenes rendered from code: true 3D sets, fog, rain, warm lamps against a cold night palette, a moving camera, and characters who walk, run, turn their heads, and whose eyes turn black.

## Character gallery

| Inside the carriage | The train departs |
|---|---|
| ![Inside the carriage](assets/gallery-carriage.jpg) | ![The train departs](assets/gallery-train.jpg) |

The images above use the actual characters from the film, taken from render frames and brightened for showcase purposes.

## Features

- **Locked characters** — the same designs in every video, never drifting between episodes.
- **Clean text** — the overlay and subtitles are text only, with no black background.
- **Preview first** — a montage of the key scenes is rendered and approved before the full render starts.
- **Resumable renders** — the film renders in scene chunks, so a stopped process can continue instead of starting over.
- **Your own voice** — narration and dialogue use your own recordings, never replaced by a robot voice.
- **Upload-ready** — 1920x1080 output, audio at about -14 LUFS, H.264 + AAC format.

## Locked style rules

- **XANDER** is male, taller, broader-shouldered, with **short hair**, a blue top, and dark pants.
- **Aya** is his younger sister, smaller, with **long hair** and a red dress.
- **The old woman** is tall, with long hair covering her face, an off-white dress, and long fingers.
- **The ghost child** is small and carries a worn teddy bear.
- The channel name and film title appear at the top left for the entire video.
- Narrator and dialogue subtitles appear at the bottom as **text only, with no black background**, just a subtle shadow or outline so they stay readable.
- No other readable text appears inside scenes — signs, tickets, newspapers, and documents carry no words.
- Motion must be clearly visible. The film must never feel like a photo or a slideshow.

Full details are in [references/characters.md](references/characters.md).

## Production workflow

```text
Script + voice recordings
        |
        v
Scene timeline follows the audio
        |
        v
Key-scene preview montage  -->  approve characters & motion
        |
        v
Full render in scene chunks (1280x720, 24 fps)
        |
        v
Upscale to 1920x1080, 30 fps + audio at -14 LUFS
        |
        v
Check beginning / middle / end  -->  film + poster, ready to upload
```

Honest note: rendering a full film of about 10 minutes can take **hours**, depending on the computer and render quality. That is why the workflow starts with a preview, and the full render runs in chunks so it can stop and resume.

## Installation

### Option 1 — copy the skill folder

Copy this skill folder into the Muse custom skills folder:

```text
~/workspace/custom-skills/cerita_malam_3d/
```

It must contain at least `SKILL.md`, `skill.yaml`, and the `references/` folder. After that, the skill is picked up in later chats, including new ones.

### Option 2 — send the zip to Muse

Send this package's zip file to Muse in chat and ask for it to be installed as a skill. Muse will extract it and save it to the custom skills folder.

## Example usage

Once the skill is installed, just ask like this:

> Make a new Cerita Malam video from this script and these voice recordings. Use the locked characters, text with no black background, and show me a preview before the full render.

> Continue yesterday's film render from the last chunk, do not redo what is already finished.

> Make a poster and thumbnail from the finished film, using the same characters.

More ready-to-use prompts are in [project-template/ready-to-use-prompts.md](project-template/ready-to-use-prompts.md).

## Folder structure

```text
cerita-malam-3d/
├── README.md                       <- this page
├── SKILL.md                        <- main skill instructions
├── skill.yaml                      <- skill description
├── LICENSE.txt                     <- buyer license
├── references/
│   └── characters.md               <- character design reference & text rules
├── assets/
│   ├── cover.jpg
│   ├── original-characters.jpg
│   ├── gallery-carriage.jpg
│   └── gallery-train.jpg
├── docs/
│   ├── buyer-guide.md              <- step-by-step buyer guide
│   ├── product-description.md      <- product page copy
│   └── pricing-and-strategy.md     <- price tiers & selling strategy
└── project-template/
    ├── example-script.md
    ├── example-timeline.json
    ├── ready-to-use-prompts.md
    └── render-checklist.md
```

## Pricing

| Package | Price | Contents |
|---|---|---|
| Basic | IDR 99,000 (approx. USD 6) | Skill + character reference |
| **Pro** | **IDR 200,000 (approx. USD 12)** | Skill + buyer guide + project templates + ready-to-use prompts + render checklist |
| Bundle | IDR 299,000 (approx. USD 18) | Everything in Pro + future updates |

## License

Buyers may use this package for their own video production, including monetized videos. Buyers may not resell, redistribute, or share this package, in whole or in part, without written permission from the owner, **XANDER**. Details are in [LICENSE.txt](LICENSE.txt).

This package contains original instructions, style references, templates, and example images. It does not contain any third-party render runtime, film files, audio, or story scripts.

## FAQ

**Do the characters stay the same if I start a new chat?**
Yes. The skill is saved in the custom skills folder and picked up in later chats, so the characters and text rules stay the same.

**Do I need to know how to code?**
No. You prepare the script and voice recordings, then ask Muse to make the film. This skill keeps the style and workflow on track.

**How long does one film take to render?**
A preview montage is much faster. A full render of a roughly 10-minute film can take hours, so always approve the preview before the full render.

**Can I use it for a monetized channel?**
Yes, under the buyer license. What you cannot do is resell or redistribute the skill package itself.

**Is the final result guaranteed to match the examples exactly?**
Results depend on the script, voice recordings, and the computer used for rendering. This skill locks in the style, characters, text rules, and workflow.

---

Created by **XANDER** for the **Cerita Malam** channel. Happy creating — and be careful: never board the last train if your sister is already gone.
