# MARK 36 — Requirements

## Functional requirements
- FR-01: Organize work by primary creative department and optional secondary genre.
- FR-02: Support Hindi, Hinglish and English.
- FR-03: Support micro, short, mid-form, long-form and extended planning profiles.
- FR-04: Provide briefs, outlines, scripts, screenplays, storyboards and shot lists.
- FR-05: Provide character, world, location, wardrobe, prop and continuity records.
- FR-06: Provide image/video prompts specific to a verified provider/model.
- FR-07: Include audio direction for dialogue, narration, music, ambience, sound effects and synchronization.
- FR-08: Distinguish assistants, generators, editors and orchestrators.
- FR-09: Provide reusable templates and department checklists.
- FR-10: Maintain source, rights, safety, decision and change records.
- FR-11: Support manual tool hand-off without requiring an API integration.
- FR-12: Provide a clear fallback when a provider/model is unavailable.

## Non-functional requirements
- NFR-01: Preserve existing content and project boundaries.
- NFR-02: Keep documentation readable and navigable.
- NFR-03: Never store secrets or credentials in the repository.
- NFR-04: Record provider verification dates and official source links.
- NFR-05: Prefer reversible, reviewable changes.
- NFR-06: Apply safety, privacy, consent, copyright and age-suitability checks.
- NFR-07: Do not promise free access or unsupported output limits.
- NFR-08: Final packages must be usable by a human editor without requiring a specific AI provider.

## Out of scope for this foundation
No autonomous paid generation; no automatic uploads/publishing; no assumed integration with any AI provider; no API keys or account credentials in Git; no merge with MARK 35 / Video4AI.
