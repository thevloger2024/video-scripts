# Agent Routing and Prompt Protocol

## 1. Virtual creative team
These roles are responsibilities, not claims that separate software agents are already connected.

| Role | Responsibility | Required output |
|---|---|---|
| Producer | Scope the request | Approved creative brief |
| Research editor | Verify factual claims | Source notes and fact status |
| Story architect | Build premise, structure and arcs | Logline, synopsis, outline and beats |
| Genre editor | Apply department conventions | Genre and tone notes |
| Scriptwriter | Write scenes, narration and dialogue | Numbered script |
| Visual director | Plan visual identity and camera language | Character/world bible |
| Prompt engineer | Convert shots into model-specific prompts | Separate prompt pack per model |
| Audio director | Specify voices, music and effects | Audio cue sheet |
| Continuity editor | Track characters, props, locations and chronology | Continuity sheet |
| Safety/rights reviewer | Review safety, consent, privacy, copyright and claims | Review checklist |
| Final editor | Check format, timing and export | Final delivery checklist |

## 2. Provider routing
- Use a writing/reasoning assistant for research synthesis, outlines, script drafts and critique.
- Use an image tool for still assets, character references, backgrounds, posters and storyboard frames.
- Use a video model for motion, image-to-video, text-to-video and shot generation.
- Use audio tools for narration, dialogue, ambience, sound effects and music where permitted.
- Use orchestration agents only for permitted browser/computer tasks with explicit authorization.
- If a provider cannot do a required job, prepare a hand-off prompt for a suitable provider rather than claiming unsupported capability.

## 3. Model selection scorecard
Score candidates from 1–5: task fit; character/scene consistency; prompt adherence; quality; control over camera/motion/timing; duration and aspect ratio; cost and stop-spend control; regional/account access; safety/rights; export compatibility. Pick the highest suitable option, not automatically the newest or most expensive.

## 4. Prompt packet schema
Include:
1. Project ID, scene ID and shot ID.
2. Output type: image, video, audio or edit.
3. Subject and action.
4. Setting, era and time of day.
5. Composition, camera position and camera movement.
6. Lighting, palette, atmosphere and visual treatment.
7. Character references and details that must remain unchanged.
8. Duration, aspect ratio, frame rate and resolution if supported.
9. Audio requirements or explicit silent-output instruction.
10. Negative constraints: unwanted text/logos, artifacts, identity drift and unsafe elements.
11. Provider-specific format and known limitations.
12. Human review criteria.

## 5. Multi-agent review
For high-value or long-form scripts, request independent structure/pacing, continuity, genre/audience, factual/source, and safety/rights reviews. Do not blindly combine contradictory outputs. The project owner selects the canon version and records important decisions.

## 6. Access and cost
No agent may assume access to another provider's account. Do not share credentials between providers. Manual copy/paste is the default until a tested official integration exists. Stop and ask before paid generation, subscriptions, public posting or uploading sensitive media.

## 7. Fallback
Keep the approved script and shot description stable. Convert only unsupported prompt syntax/parameters, choose a verified fallback, test a small shot, and re-check character, palette, timing and audio continuity.
