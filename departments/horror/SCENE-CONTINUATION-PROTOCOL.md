# Horror Department — Scene Continuation Protocol

## Purpose

A creator must be able to generate Scene 01 now and request Scene 02 later—even in a different chat or with a different AI—without losing story continuity. The repository is the source of truth; chat history is not the source of truth.

## Stable ID format

- Story: `H001` … `H150`
- Scene: `H001-S01` … `H001-S05`
- Optional provider shot split: `H001-S03-A`, `H001-S03-B`
- Render file example: `H001_S02_gemini_take01.mp4`
- Audio file example: `H001_S02_DX_hi.wav`

Never renumber an existing scene without updating the index and all references.

## Repository lookup

Each story has its own canonical file under `departments/horror/STORIES/`. Use `departments/horror/STORY-INDEX.md` to map the Story ID to its exact filename. Open that one story file and read its canon lock plus five scene blocks (`H###-S01` through `H###-S05`). The combined `HORROR-50-STORIES.md` file is only a collection overview for all 150 stories; do not treat it as the source of truth for scene prompts.

## Required continuity record

The scene blocks include:
- `CONTINUITY IN`: exact starting frame, character positions, screen direction, costume, prop positions, location and sound state.
- `CONTINUITY OUT`: exact ending frame/state handed to the next scene.
- `NEXT SCENE MUST BEGIN WITH`: required opening composition/action for the next scene.
- `DO NOT CHANGE`: protected character, voice, prop, location and story facts.

After a render, an agent may create a separate private production note outside the canonical story only if authorized. It must not silently change story facts. Canon corrections require an explicit edit to the canonical file and a changelog entry.

## Request handling

### “Make H012 Scene 03”
Open the canonical H012 story file located through `STORY-INDEX.md`, then read Scene 02 continuity out, Scene 03 block and Scene 04 opening requirement. Generate only `H012-S03`.

### “Make the next scene”
Ask or infer from explicit project/render metadata which story and last-completed scene ID is active. If there is no reliable ID, ask one direct question. Do not assume the most recent story from another conversation.

### “Make the whole H012 story”
Read all five scenes in the individual H012 canonical story file and produce them in canonical order. A model may render one clip per call; that still counts as the full-story workflow only after all five clips have been assembled and checked.

### “Continue H012 after Scene 02”
Generate `H012-S03`, not an improvised continuation and not Scene 04. If Scene 02 is missing, stop and report the missing asset.

## Scene-generation state

Use this external hand-off record when transferring between agents or chats:

| Field | Value |
|---|---|
| Story ID | H___ |
| Canonical file | departments/horror/STORIES/H###-*.md (resolve via STORY-INDEX.md) |
| Last completed scene | H___-S__ |
| Next scene | H___-S__ |
| Last render filename | [filename] |
| Last frame/reference asset | [filename or provider reference] |
| Character reference IDs | [IDs or filenames] |
| Voice profile IDs | [IDs or names] |
| Audio tracks present | [DX / VO / MX / AMB / SFX] |
| Known continuity notes | [only observed facts] |

Do not invent missing filenames, reference IDs or provider state. The creator can paste this hand-off into any compatible agent.

## Clip join checklist

1. Check previous clip's final frame and next clip's first frame.
2. Match subject scale, screen side, eye line, camera height and lighting direction.
3. Match wardrobe, hair, props, location geometry, time, weather and color grade.
4. Continue ambience and musical phrase or use the exact planned transition.
5. Check dialogue overlap, room tone and sound-effect timing.
6. Remove any clip that contains accidental on-screen text, captions, logos or watermarks.
7. Watch the complete sequence, not only isolated clips.

## Canon governance

The story file wins over model improvisation. If a creator approves a story change, update the canon first, record the reason in `docs/12_DECISION_LOG.md`, record affected files in `docs/13_CHANGELOG.md`, then regenerate affected downstream scenes. Never modify unrelated departments or MARK projects.
