# MARK 36 — Video Scripts

**Status:** Foundation setup  
**Project type:** Creative scripting, story development, and AI-assisted audiovisual production planning  
**Repository:** [thevloger2024/video-scripts](https://github.com/thevloger2024/video-scripts)

MARK 36 is an independent creative-production workspace for developing original scripts, stories, screenplays, storyboards, shot lists, image prompts, video prompts, narration, dialogue, music direction, ambience, sound effects, and editing plans.

It is designed to support creators working in Hindi, Hinglish, and English across short-form and long-form formats.

## Project departments

Creative work is organized into dedicated genre departments under `departments/`. Initial departments include Horror, Cartoon & Animation, Comedy, Cinematic, Action & Adventure, Mystery & Thriller, Science Fiction & Fantasy, Drama, Romance, Documentary & Biography, Education & Explainers, Mythology & History, Devotional & Spiritual, Music & Dance, Kids & Family, Travel & Lifestyle, Sports, Advertising & Brand Stories, Motivation & Inspiration, and Social Media & Microfiction.

Each department has its own brief, tone, story patterns, character guidance, and quality checklist. Genre folders are independent; a project may combine genres without merging department ownership.

## Production formats

- **Short-form:** vertical/reel/short content, teasers, micro-stories, short explainers, and short ads.
- **Mid-form:** compact episodes, explainers, sketches, and narrative features.
- **Long-form:** full episodes, documentaries, detailed explainers, screenplays, and multi-scene stories.

Exact duration, platform, aspect ratio, language, audience, and delivery format are selected per project. The ranges in `docs/02_FORMATS_AND_DURATIONS.md` are planning defaults, not platform limits.

## AI creative team

MARK 36 separates:
1. **Thinking and writing assistants** — research, idea development, story structure, script review, and prompt design.
2. **Image generators** — character references, concept art, environments, thumbnails, and storyboards.
3. **Video generators/editors** — text-to-video, image-to-video, scene generation, motion, and editing.
4. **Audio tools** — narration, dialogue, music, ambience, sound effects, and voice consistency.
5. **Orchestration agents** — browser/computer-use agents that can move work between tools when explicitly authorized.

The capability matrix is in `docs/03_AI_AGENT_AND_GENERATOR_MATRIX.md`. Capabilities, access tiers, geographic availability, and product names can change; every tool must be rechecked before use. Listing a tool does not mean MARK 36 has an API integration, subscription, or permission to operate the account.

## Production workflow

`Brief → Research → Concept → Outline → Script → Character/World Bible → Storyboard → Shot List → Visual Prompts → Audio Plan → Generation → Edit Plan → Quality Review → Delivery`

Audio is a first-class part of every audiovisual script. A complete production package should include dialogue/narration, voice direction, music, ambience, sound effects, scene timing, transitions, mixing notes, and audio-visual synchronization.

## Start here

- [Master Plan](MARK36-MASTER-PLAN.md)
- [Agent instructions](AGENTS.md)
- [Project safety rules](PROJECT_SAFETY_RULES.md)
- [Department catalogue](docs/01_DEPARTMENT_CATALOG.md)
- [Formats and durations](docs/02_FORMATS_AND_DURATIONS.md)
- [AI agent and generator matrix](docs/03_AI_AGENT_AND_GENERATOR_MATRIX.md)
- [Agent routing and prompt protocol](docs/04_AGENT_ROUTING_AND_PROMPT_PROTOCOL.md)
- [Short-form workflow](docs/05_SHORT_FORM_WORKFLOW.md)
- [Long-form workflow](docs/06_LONG_VIDEO_WORKFLOW.md)
- [Audio-visual production standard](docs/07_AUDIO_VISUAL_PRODUCTION_STANDARD.md)
- [Quality gates](docs/08_QUALITY_GATES.md)
- [Roadmap](docs/09_ROADMAP.md)
- [Requirements](docs/10_REQUIREMENTS.md)
- [Acceptance criteria](docs/11_ACCEPTANCE_CRITERIA.md)
- [Decision log](docs/12_DECISION_LOG.md)
- [Change log](docs/13_CHANGELOG.md)
- [Horror story index — 50 video-ready stories](departments/horror/STORY-INDEX.md)
- [Horror AI video production bible](departments/horror/AI-VIDEO-PRODUCTION-BIBLE.md)
- [Original script library — 50 scripts](scripts/README.md)
- [Script templates](templates/)

## Project boundaries

MARK 36 is standalone. It must not be merged into MARK 35 / Video4AI or any other MARK project. GitHub and GitLab are intended to represent the same MARK 36 project as separate remotes; do not turn either into a different MARK project.

No existing workflow may be removed or silently changed. Inspect project documentation before every change, record decisions and changes, preserve secrets outside the repository, and validate documentation links and structure before declaring a task complete.

## Current setup status

This repository was verified as empty before initialization. The initial foundation is documentation-first. No runtime application, paid API, model account, or automated provider integration is implied by these documents.
