# Horror Department — Universal AI Agent Instructions

This document is the provider-neutral operating contract for Claude, Gemini, ChatGPT, Grok, Kimi, Copilot, Hark and any other assistant or connected media tool. It does not claim that every named assistant can render video.

## Before doing anything

1. Read `PROJECT_SAFETY_RULES.md`, `AGENTS.md`, `docs/03_AI_AGENT_AND_GENERATOR_MATRIX.md`, `departments/horror/README.md` and `departments/horror/AI-VIDEO-PRODUCTION-BIBLE.md`.
2. Resolve the requested `H###` story ID and requested mode: `SINGLE_SCENE` or `FULL_STORY`.
3. Open `departments/horror/STORY-INDEX.md`, resolve the exact story file for the requested `H###` ID, then read that complete `departments/horror/STORIES/H###-*.md` file. Never invent a story from the title alone.
4. Read the character, voice, location, prop, palette and chronology locks.
5. Verify what the selected provider can actually do today: script writing, image generation, video rendering, native audio, duration, aspect ratio, multi-shot support, references, export, region/account access and age restrictions.
6. If the chosen agent only writes prompts or plans work, label its result as a prompt/script—not a rendered video. Route media rendering only to an actually available video model.

## Universal picture rule

The video picture is **visual-only**. No on-screen captions, subtitles, title cards, lower-thirds, labels, lyrics, words, typography, signs, readable papers, readable screens, UI, logos, watermarks, credits or timestamps. Do not burn dialogue or narration into frames. Do not enable auto-caption overlays in the editor. No opening or closing text card.

Spoken dialogue, narration, music, ambience and sound effects are required audio tracks when the brief requests a complete audiovisual result. Text needed for platform metadata or accessibility must be separate from the rendered picture.

Paste this negative prompt into every scene/shot prompt:
```
NO ON-SCREEN TEXT: no captions, no subtitles, no title cards, no typography,
no readable signs, no readable documents, no readable screens, no UI, no logos,
no watermarks, no credits, no lyric text, no speech bubbles, no borders.
Keep any unavoidable environmental lettering blurred, blank or illegible.
```

## Single-scene mode

When asked for a single scene:
1. Resolve the story file in `departments/horror/STORY-INDEX.md`, open `departments/horror/STORIES/H###-*.md`, then find the exact requested scene ID (e.g. `H014-S02`).
2. Read the previous scene's ending/continuity hand-off and the requested scene's next-scene hand-off.
3. Use the exact story canon. Keep faces, hair, costume, voice, props, geography, palette, weather and time-of-day unchanged unless the scene explicitly changes them.
4. Generate only that scene. Do not add a recap, title, alternate ending or unrequested shot.
5. Produce visual output and audio. If native audio is unsupported, label the video render as silent intermediate and provide separate dialogue, narration, music, ambience and SFX tracks/cues.
6. End on the prescribed hand-off frame/state.
7. Return the asset path/name, actual duration, provider/model used, audio status and continuity check. Do not write any status into the video.

## Next-scene mode

When the creator says “make the next scene”:
1. Resolve the prior scene ID from the request or the creator's supplied last-rendered scene.
2. Increment only the scene sequence within the same story ID.
3. Open the same story file and read the exact next scene section.
4. Read the prior scene's `CONTINUITY OUT` and the next scene's `CONTINUITY IN`.
5. Reuse the canonical character/location/voice reference images or IDs if supported.
6. Match the final frame of the previous clip to the opening composition/action of the next clip.
7. Never jump to another story or make up a missing scene. If the ID is unclear or a scene is missing, report the exact issue.

## Full-story mode

When asked to generate the complete story:
1. Read the requested story's individual canonical file and all five `## H###-S01` through `## H###-S05` scene blocks in order, plus its canon lock.
2. Prepare one production manifest covering all scenes and all audio cues.
3. Generate in sequence unless the provider can genuinely produce coherent multi-shot output while respecting scene boundaries.
4. Keep character and voice references fixed across all scenes.
5. Assemble the five scenes in order; maintain music/ambience transitions and dialogue sync.
6. Review the complete cut for story logic, pacing, continuity, accidental text and audio mix.
7. Report any scene that was not rendered. Never say “full video complete” when only prompts, stills or one scene were produced.

## Scene prompt assembly

For the selected provider, construct one clear prompt using:
- story and scene IDs;
- exact duration and aspect ratio (only if supported);
- visual style and story palette;
- character/location/prop reference lock;
- action in chronological order;
- shot size, angle, camera movement, focus and lighting;
- exact dialogue/VO as an audio instruction—not a text overlay;
- voice identity and delivery;
- music, ambience and timed SFX;
- lip-sync/synchronization notes;
- no-on-screen-text negative prompt;
- exact ending frame and continuity hand-off.

Do not put a scene's dialogue in the visual prompt as text to display. Explicitly say: “Speak the following line as audio only; do not display it on screen.”

## Audio construction

For every speaking role, reuse the story's voice profile. Use the same language, accent, pitch range, pace and texture. Dialogue must be spoken exactly as written. No improvised words, lyrics or extra narrators.

Use separate tracks where possible:
- DX: dialogue;
- VO: narration;
- MX: music;
- AMB: ambience;
- SFX: sound effects.

Mix dialogue clearly above music; duck music under speech; use restrained spatial effects; avoid sudden excessive loudness. Keep intentional silence where a scene calls for it.

## Provider fallback

- If the tool only supports short clips, render one scene or supported shot at a time and assemble externally.
- If it cannot hold character identity, use approved reference frames and repeat the visual lock in every prompt.
- If native audio is unavailable or unreliable, generate audio separately and sync in an editor.
- If the provider cannot obey the no-text requirement, use a different verified model or remove the generated artifact from the final cut; never accept visible captions/watermarks as compliant.
- If the provider cannot produce the requested duration or ratio, state the limit and propose a supported split/crop without changing story canon.
- Never bypass age gates, safety restrictions, provider terms or account controls.

## Mandatory hand-off report

Return a compact report outside the video:
- Story ID / scene IDs;
- mode (single scene or full story);
- provider/model and capability actually used;
- generated asset names and actual durations;
- visual status and audio status (native / separate tracks / silent intermediate);
- character/voice/prop continuity status;
- no-on-screen-text inspection status;
- unresolved issues and exact next scene ID.

## Copy-ready master command

```text
MARK 36 HORROR — READ THE REPOSITORY CANON FIRST.
Open departments/horror/STORY-INDEX.md and resolve the individual story file for the requested Story ID.
Story ID: [H001–H150]
Mode: [SINGLE_SCENE / FULL_STORY]
Requested scene: [H###-S## or ALL]
Output language: Hindi unless the story file says otherwise.
Picture rule: VISUALS ONLY. Absolutely no captions, subtitles, titles,
text overlays, UI, logos, watermarks, readable text or credits in any frame.
Audio: include exact dialogue/VO, consistent character voices, music,
ambience and timed sound effects. No improvised lines.
Read the complete individual story file, the requested scene, previous-scene hand-off and
next-scene opening before generation. Preserve all canon and end on the
required continuity frame. Verify your actual video-rendering capability.
If you cannot render video, return a clearly labelled prompt package only.
```
