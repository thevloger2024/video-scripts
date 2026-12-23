# Horror Department — AI Video Production Bible

**Department:** Horror  
**Library:** 150 original, scene-structured stories (H001–H150)  
**Default language:** Hindi dialogue/narration; visual prompts may use clear English for model adherence.  
**Default cut:** Five scenes per story; target 60–90 seconds unless a brief selects another duration.  
**Safety tone:** Atmospheric, suspenseful, mystery-led and non-graphic.

## 1. Non-negotiable picture rule: visuals only, no on-screen text

The finished video picture must contain **no captions, subtitles, title cards, lower thirds, lyrics, labels, UI, logos, watermarks, credits, timestamps, readable signs, readable phone screens, or any other text**. Do not burn narration or dialogue into the image. Do not add auto-captions during editing. No opening title or ending card.

The story may contain spoken words, narration, dialogue, music, ambience and sound effects. These belong in the audio track only. Any title, description, transcript or accessibility captions required for a platform must be delivered as separate metadata, never composited into the video frames. Keep signs, screens, papers, books and labels out of focus, turned away, blank, or visually illegible.

**Required negative prompt for every generated shot:**  
`no text, no captions, no subtitles, no title cards, no typography, no readable signs, no readable screens, no UI, no logos, no watermark, no credits, no lyric text, no speech bubbles, no borders`.

## 2. Visual treatment

- Default look: cinematic supernatural mystery; realistic environments; controlled, motivated camera movement; detailed but uncluttered compositions.
- Establish a visual identity per story and keep it fixed: character face, age presentation, hair, clothing, body proportions, accessories, location layout, time of day, weather, palette and recurring props.
- Prefer suspense through framing, negative space, shadows, reflections, sound and off-screen implication. Do not rely on graphic imagery.
- Use one clear primary action per shot. Avoid changing camera position, lens, costume or location mid-shot unless the scene explicitly calls for it.
- Preserve screen direction and geography across consecutive shots. Do not invent a new character, prop, doorway, room or event.
- Avoid accidental visual text: generated letters, numbers, logos, UI, license plates, clock digits and book covers must not be legible.

## 3. Audio is mandatory and separate from picture

Every scene must specify:
1. Dialogue and/or narration, exactly as spoken, in the requested language.
2. Voice identity: fictional speaker, language/accent, pitch range, pace, texture and emotional delivery. Keep the same profile across all scenes.
3. Music: mood, texture, entry/exit, intensity and transition.
4. Ambience: room tone and environmental bed.
5. Sound effects: individually timed and synchronized with visible events.
6. Silence: intentional pauses where useful.
7. Mix: dialogue intelligibility, music ducking, effect balance and stereo position.
8. Sync: cue timing and lip-sync requirement when a character is visible speaking.

Do not add extra ad-lib dialogue. Do not let the audio model invent lyrics or words. If a video model cannot produce dependable speech/audio, generate the visuals without audio, then create dialogue/narration, music, ambience and effects as separate tracks and sync in an editor. A silent render is an intermediate asset, not the final audiovisual deliverable.

## 4. Canonical files and scene lookup

Each story has one canonical Markdown file under `STORIES/`. It contains:
- story ID, title, logline, synopsis and ending;
- character/voice, location, wardrobe, prop and palette locks;
- a scene index with stable IDs;
- five separately addressable scene blocks: `Hxxx-S01` through `Hxxx-S05`;
- visual prompt, action, camera, dialogue/VO, sound, transition and next-scene continuity for each block.

When asked to make one scene, read the story's canonical file and the requested scene block. Also read the immediately previous scene's continuity hand-off (if any) and the next scene's opening requirement. Do not rewrite or improvise the rest of the story.

When asked for the next scene, resolve the story ID and scene ID first. Read the canonical file again; locate the exact next scene block. Never rely only on chat memory, a guessed sequence, or a prompt from another story.

## 5. Single-scene and full-story modes

**Single-scene mode**
- Render only the requested scene.
- Use the canonical character/location references and prior-scene hand-off.
- Match the target scene's exact action, duration, framing and audio cues.
- End on the exact visual state needed by the next scene.
- Return the output file/asset name and a brief continuity note; do not add text into the video.

**Full-story mode**
- Read all five scenes and the full continuity lock before generation.
- Build a scene/shot manifest and audio cue sheet first.
- Generate scenes in story order, using the same references and voice profiles.
- Assemble scenes in sequence, preserve audio transitions, inspect the whole cut and check the final runtime.
- Do not compress, omit or reorder scenes without recording the change and preserving the canonical story.

If a provider can render only one short clip per request, call it once per scene (or per supported shot) and assemble the output in an editor. If the provider supports multi-shot/full-story generation, still pass the scene manifest and continuity locks; ask it to respect scene boundaries and audio timing. Do not assume that a writing assistant can render video.

## 6. AI role and capability honesty

- Writing/reasoning assistants (for example Claude or ChatGPT) may create, critique and format scripts/prompts; do not describe them as video renderers unless a currently available, verified feature actually renders the required video.
- A provider such as Gemini, Grok, or another listed product may have separate image/video features. Verify the exact model, region, account access, duration, audio support, aspect ratio and export limits at the time of use.
- An orchestrator or browser/computer-use agent is not automatically a media generator.
- Never claim a provider is connected to MARK 36. Manual copy/paste hand-off is the default.
- Before generation, confirm that the selected model accepts the requested inputs. Convert prompts to its supported syntax without changing story canon.
- Do not buy credits, start paid generation, upload private media or publish content without explicit authorization.

## 7. Model-agnostic prompt envelope

For every scene, the hand-off prompt must state:
- project/department/story/scene IDs and mode;
- target duration, aspect ratio, frame rate and resolution (only where supported);
- exact scene purpose, location, time, weather and action;
- character/reference lock and costume/prop continuity;
- shot-by-shot camera, composition, motion, focus and lighting;
- exact spoken dialogue/VO plus voice profile;
- music, ambience and timed sound effects;
- lip-sync and audio-visual synchronization;
- the no-on-screen-text rule and complete negative prompt;
- the ending frame/state that must hand off to the next scene;
- fallback steps if native audio, long duration, references or multi-shot output are unavailable.

## 8. Scene duration and assembly

Five-scene default is a planning structure, not a hard model limit. Each story block includes an estimated duration; the producer may adjust it to the requested runtime. Do not stretch a short shot with unrelated footage. If one scene exceeds the provider's clip limit, split it into numbered sub-shots (e.g. H001-S03-A/B) and keep the same scene canon, voice and audio timeline.

## 9. Final quality gate

Before delivery, verify:
- all five scenes exist and are in order;
- the visual identity and story facts match the canonical file;
- no captions, subtitles, title cards, overlays, text, logos or watermark appear in any frame;
- dialogue is audible, correctly pronounced and consistent;
- music, ambience and effects are present, timed and balanced;
- lip-sync and scene transitions are checked;
- there are no accidental extra people, props, limbs, location changes or story events;
- age suitability, originality, rights and provider terms are checked;
- duration, aspect ratio, export and audio tracks match the brief.

**Completion status must be honest:** PASS, PASS WITH NOTES, BLOCKED or NOT TESTED. A prompt being written is not proof that a video has been rendered or reviewed.
