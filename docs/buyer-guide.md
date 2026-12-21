# Buyer Guide — Cerita Malam 3D PRO Skill

Thank you for buying this package. This guide helps you use the Cerita Malam 3D skill to make 3D horror animated films with a consistent character style.

## What this package is, and is not

This package is a **skill for the Muse AI agent**, plus production templates and a guide. It locks in the character style, the on-screen text rules, and the production workflow for 3D horror animated films.

This package is **not**:

- A finished film file
- Audio files, story scripts, or voice assets
- Render software or a third-party runtime
- A guarantee of income, views, or going viral

The final result still depends on your script, the quality of your voice recordings, your direction to the AI, and your computer's rendering power.

## The style this skill locks in

- Simple, stylized 3D characters (low-poly)
- XANDER: male, taller, broader shoulders, short black hair, blue top, dark pants
- Aya: smaller, long black hair, red dress
- The old woman: tall, long hair covering her face, off-white dress, long fingers
- The ghost child: small, carrying a worn teddy bear
- Channel name and title overlay at the top left for the entire video
- Narrator and dialogue subtitles **with no black background**, text only with a subtle shadow
- Motion must be clearly visible, never like a photo or a slideshow
- 1920x1080 output, audio loudness around -14 LUFS

## Installing the skill

1. Extract this package's zip file.
2. Copy the `skill/cerita_malam_3d` folder into the Muse custom skills folder on your computer, `~/workspace/custom-skills/`.
3. Make sure the result is `~/workspace/custom-skills/cerita_malam_3d/SKILL.md`.
4. Open a new chat in Muse and ask for a Cerita Malam video. The skill will be picked up as `cerita_malam_3d`.
5. To double-check, ask Muse what character style is used for Cerita Malam videos. The answer should mention XANDER with short hair, Aya with long hair and a red dress, and text with no black background.

## Workflow from script to finished film

### 1. Prepare the script and voices

- Write the full script scene by scene. An example format is in `project-template/example-script.md`.
- Record the narrator and each character separately. This skill uses your original recordings as they are and never replaces them with an AI voice.
- Record in a quiet room, keep a consistent mouth-to-microphone distance, and leave pauses between sentences.

### 2. Ask the AI to build the timeline

- Give Muse the script and the voice files.
- Ask the AI to split the script into scenes following the audio. An example structure is in `project-template/example-timeline.json`.
- Check the scene order, subtitles, and key horror moments before rendering.

### 3. Ask for a preview first

- Ask for a 30 to 60 second preview montage of the key moments.
- Judge three things: the characters are correct, the motion feels alive, and the text is clean with no black background.
- Revisions at the preview stage are far cheaper than revisions after a full render.

### 4. Render the full film

- Once the preview is approved, ask for the full render in scene chunks so it can resume if the process stops midway.
- Rendering at 1280x720 and 24 fps, then upscaling to 1920x1080 at 30 fps, is the setting this style uses.
- **Rendering a 10-minute film can take hours** on an ordinary computer. This is normal for frame-by-frame 3D animation. Let it run in the background and do not close the process.

### 5. Check the result and upload

- Use `project-template/render-checklist.md` before uploading.
- Ask for a poster or thumbnail from the strongest frame, such as the black-eyes moment or the departing train.

## Quality checklist

- [ ] XANDER clearly reads as a short-haired male, not mixed up with Aya
- [ ] Aya is smaller, with long hair and a red dress
- [ ] The channel name and title overlay is at the top left from start to finish
- [ ] Narrator and dialogue subtitles have no black background and stay readable
- [ ] No other readable text inside scenes (signs, tickets, newspapers, documents)
- [ ] Every scene has visible motion: camera, characters, vehicles, doors, or heads
- [ ] Voices are clear, and music and ambience do not cover the dialogue
- [ ] Duration, 1920x1080 resolution, and audio match the plan

## Troubleshooting

### Wrong character, for example XANDER with long hair

Ask the AI to re-read the character reference in the skill, then re-render a short preview of just the wrong scene. State the mixed-up trait clearly, for example: "XANDER is the short-haired male, Aya is the one with long hair."

### Text still has a black background

Ask the AI to remove the background box from the overlay and subtitles, leaving text with a subtle shadow or outline. If part of the film was already rendered with a black background, those chunks need to be re-rendered for consistency.

### Motion feels like a photo

Ask for stronger motion: a moving camera, walking or running characters, a streaming background, opening doors, turning heads, changing eyes. Ask for a new preview before the full render.

### Rendering takes very long

Lower the initial render resolution to 1280x720, render in scene chunks, and let it run in the background. A 10-minute film taking hours is normal for this production style. Never start the full render before the preview is approved.

### Subtitles are out of sync

Check how the timeline is split against the audio. Short sentences drift the most easily. Ask the AI to adjust subtitle start and end times per scene, then check a preview of just that part.

## Honest expectations

- This skill locks in the style and workflow. It does not automatically make your script, voices, or computer good.
- The clearer your script and the cleaner your voice recordings, the better the result.
- 3D animation rendering is heavy. Prepare time and storage space.
- There is no guarantee of views, subscribers, or income from using this package.

Happy creating. Tell the darkest night story in your own way.

— XANDER
