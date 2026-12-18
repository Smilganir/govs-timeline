# Government timeline release, 2026-12-18

Promotes the reviewed cumulative timeline from preview revision `373c7d8292abfcb6caabb828b15fe8d04114ae2f` in `Smilganir/Smilganir.github.io`. This release includes the timeline chart controls, labels, masthead and in-page government comparison. It does not promote the standalone comparison drafts.

- `restore-point-2026-12-18-before-completed-government-comparison-live` marks previous production commit `9c81f35cfff75d7c17f73cea9c688095d8737399`.
- Live paths remain `/govs-timeline/` and `/govs-timeline/en/`. Production metadata, analytics, timeline source payload, vote records and existing portrait paths are retained. Runtime dependencies of the popup live in `comparison/`; it does not need preview assets.
- The comparison covers any two completed terms (1–37); 37/38 still uses the first-week pilot and separate Govt. 37 benchmark. The 34/35 preset keeps its first-year view and offers a completed-term view. Rates show their source periods and denominators, and benchmark colors are based on the comparison gap. Data limitations and links appear in the popup.
- To roll back the release, revert the production release commit and push the revert. Do not reset or force-push main. The restore tag identifies the exact prior tree.
