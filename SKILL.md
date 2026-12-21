# Night Stories 3D Horror Animation

## Lock the character style

- Use the original stylized low-poly true 3D character style for every Night Stories video unless the user explicitly asks for a different style.

- Keep XANDER as a taller, broader-shouldered short-haired male with a blue top and dark pants. Never give XANDER long hair.

- Keep Aya smaller than XANDER with long black hair and a red dress.

- Keep the old woman tall with long hair covering her face, an off-white dress and long fingers.

- Keep the ghost child small with a worn teddy bear.

- Build new story characters in the same stylized low-poly 3D look with muted colors so they belong in the same world.

- Support the black-eyes state, head turns, mouth opening and an unnatural smile for possession beats.

- Read [the character reference](references/characters.md) before building or changing any character model.

## Lock the on-screen text

- Show the channel name at the top left with the film title directly below it for the entire video.

- Show narration and dialogue subtitles at the bottom in the language of the supplied script and recordings.

- Render every text element as text only with a subtle dark outline or shadow. Never put a black background box or panel behind the overlay or the subtitles.

- Keep all other on-screen text out of the film. Signs, tickets, newspapers and documents inside scenes carry no readable words.

## Produce the film

- Use the user supplied script and narration or dialogue recordings as they are. Never replace them with text to speech.

- Split the script into scenes on a timeline that follows the audio, and keep continuous visible motion in every scene through camera movement, walking or running figures, moving vehicles, opening doors, turning heads and changing eyes.

- Build the film as a code-rendered true 3D scene, for example Three.js in a headless browser, with real 3D sets, fog, rain and warm practical lights against a cold night palette.

- Render a short preview montage of the key beats first and get the user approval on characters and motion before rendering the full film.

- Render the full film in resumable scene chunks at 1280x720 and 24 fps with about four workers, then upscale to 1920x1080 at 30 fps.

- Mix the master audio with ambience and music ducked under the voices, normalize loudness to about minus 14 LUFS, and encode H.264 with AAC 48 kHz stereo and faststart.

- Keep each film project in its own folder with the scene source, timeline, master audio, chunks, previews and verification stills so a stopped render can resume.

## Verify and deliver

- Inspect stills from the beginning, middle and end plus chunk boundaries before delivering.

- Confirm the duration, resolution, frame rate, audio, overlay, readable text-only subtitles and the absence of stray text or long black segments.

- Confirm XANDER reads as a short-haired male beside long-haired Aya in every checked frame.

- Deliver the film file and a poster frame in the same message, with the duration, resolution and any honest caveat about subtitle timing or render softness.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
