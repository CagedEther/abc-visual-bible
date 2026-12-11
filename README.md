# The ABC of Agentic AI Visual Bible

Local visual bible for **The ABC of Agentic AI** (formerly Agentic Business School / Agentic Business Schooled), derived from the ABC Branding Guidelines in Notion. It is a brand and marketing bible for ads, article images, diagrams and character illustrations, and (draft) a video bible for narrated 9:16 microdrama episodes: E01 reuses the lead and her four website-crew sub-agents, redrawn in the ABC pixel look. See "Video bible" in visual-bible.md and the drafts in candidates/.

- Read [the visual bible](visual-bible.md) for global rules.
- Read [the brand summary](brand-summary.md) for the sourced palette, type, logo, imagery and voice rules, with Notion citations.
- Use [style.json](style.json) as the pipeline style contract and [registry.json](registry.json) as the entity index once this bible is selected.
- Official styleguide artwork lives in [sources/branding/](sources/branding/). Provisional style boards live in [sources/style-boards/](sources/style-boards/).
- [review-manifest.json](review-manifest.json) lists the assets for the HTML review page, [review/review.html](review/review.html). Open it from a clone (it uses relative paths) and pick or approve items there; notes stay in the browser, so use its "Copy fix list" button to send feedback.
- The zipped copy of the review page (`review/abc-styleguide-review.zip`, about 22 MB) is not in Git. To rebuild it after changing the page or assets, run from this folder (it re-packs the page with the 22 `sources/branding/` files and the E01 candidate PNGs it references):

```sh
python3 -c "import zipfile,glob; z=zipfile.ZipFile('review/abc-styleguide-review.zip','w',zipfile.ZIP_DEFLATED); [z.write(f) for f in ['review/review.html']+sorted(glob.glob('sources/branding/*'))+sorted(glob.glob('candidates/*/candidates/*.png'))]; z.close()"
```

MD Showrunner can also rebuild the zip from `review-manifest.json`.

This folder is the source of truth for ABC visual values once it is selected in a pipeline config. Until Daryl approves a switch, `/workspace/local-agents/pipeline.json` stays on the current active bible. A sidecar config exists at `/workspace/local-agents/pipeline-abc.json`. The GitHub repo is https://github.com/CagedEther/abc-visual-bible. To aim tools at this bible without changing the active selector, point `PIPELINE_CONFIG` at that sidecar (that also needs Daryl's approval) or pass `--library /workspace/abc-visual-bible` to the keyless plate runner.

From this folder, rebuild the index and check the library:

```sh
python3 scripts/library.py registry
python3 scripts/library.py check
```

`scripts/library.py` is the episode-kit library script, adapted so `VB` points at this repo root. Index colours and plate-template paper wording follow the ABC brand. Command names are unchanged. No plates have been commissioned yet, so the registry has no entities.

Daryl approved publishing this bible on Dec 11, 2026. Further pushes still need his approval. Never print an API key.

Sources: [ABC Branding Guide](https://app.notion.com/p/40f9d41b8dd78130afa0fd220a71687e) and its child pages. Creation steps followed [How to Create a New Visual Bible (LLM Guide)](https://app.notion.com/p/4199d41b8dd781e299a1cdd9ce26bfa5).

## Status: drafts awaiting Daryl's picks

The E01 character and scene candidates in `candidates/` (lead, architect, copywriter, designer, evaluator, man-cowlick, apartment, web-page, laptop, crew-folders, site-map) are **drafts awaiting Daryl's picks**. None is promoted; the library registry is still empty. Known flaws: lead B has an extra pink earring, Architect B has both sleeves pink, site-map A has a broken pink path, and the Evaluator drafts use the E05 hat look rather than the later G3 headband look.

The "E01" cast is based on the DSE episode 05, "The Crew", where the lead works with agents to build a website. The DSE bible's own E01 is a different story.

This bible is published for review. It is **not** the active bible; `/workspace/local-agents/pipeline.json` stays on `dse-visual-bible` until Daryl approves a switch.
