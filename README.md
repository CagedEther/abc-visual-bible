# The ABC of Agentic AI Visual Bible

Local visual bible for **The ABC of Agentic AI** (formerly Agentic Business School / Agentic Business Schooled), derived from the ABC Branding Guidelines in Notion. It is a brand and marketing bible for ads, article images, diagrams and character illustrations, and (draft) a video bible for narrated 9:16 microdrama episodes: E01 reuses the lead and her four website-crew sub-agents, redrawn in the ABC pixel look. See "Video bible" in visual-bible.md and the drafts in candidates/.

- Read [the visual bible](visual-bible.md) for global rules.
- Read [the brand summary](brand-summary.md) for the sourced palette, type, logo, imagery and voice rules, with Notion citations.
- Use [style.json](style.json) as the pipeline style contract and [registry.json](registry.json) as the entity index once this bible is selected.
- Official styleguide artwork lives in [sources/branding/](sources/branding/). Provisional style boards live in [sources/style-boards/](sources/style-boards/).
- [review-manifest.json](review-manifest.json) lists the assets for an HTML review page. MD Showrunner will write that page to [review/review.html](review/review.html).

This folder is the source of truth for ABC visual values once it is selected in a pipeline config. Until Daryl approves a switch, `/workspace/local-agents/pipeline.json` stays on the current active bible. A sidecar config exists at `/workspace/local-agents/pipeline-abc.json` (no GitHub repo has been created). To aim tools at this bible without changing the active selector, point `PIPELINE_CONFIG` at that sidecar (that also needs Daryl's approval) or pass `--library /workspace/abc-visual-bible` to the keyless plate runner.

From this folder, rebuild the index and check the library:

```sh
python3 scripts/library.py registry
python3 scripts/library.py check
```

`scripts/library.py` is the episode-kit library script, adapted so `VB` points at this repo root. Index colours and plate-template paper wording follow the ABC brand. Command names are unchanged. No plates have been commissioned yet, so the registry has no entities.

Do not push or publish this bible without Daryl's approval. Never print an API key.

Sources: [ABC Branding Guide](https://app.notion.com/p/40f9d41b8dd78130afa0fd220a71687e) and its child pages. Creation steps followed [How to Create a New Visual Bible (LLM Guide)](https://app.notion.com/p/4199d41b8dd781e299a1cdd9ce26bfa5).
