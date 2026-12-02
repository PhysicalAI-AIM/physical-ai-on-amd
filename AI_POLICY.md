# AI-assisted contributions

AI-assisted contributions are allowed. The human contributor remains the author and is responsible for the change.

## Required disclosure

Every pull request that used an AI tool includes:

```text
AI use
- Tool/model:
- Extent: planning / implementation / notebooks / documentation / review
- Human verification: what you ran, on which hardware route, and what you checked by hand
```

"AI-assisted" alone is not sufficient. State what the tool produced and what you verified.

## Contributor responsibilities

- Understand and be able to teach the change without relying on the AI transcript: a workshop instructor will have
  to explain it live.
- Run every notebook you touched end to end on at least one hardware route named in the course README, and report
  the route and the result.
- Review and edit generated text before submission; remove prompt artifacts and speculative comments.

## Not accepted

- AI-generated images, audio or video. Course figures are real outputs (simulator renders, plots, screenshots,
  recorded rollouts) or authored diagrams (Mermaid, SVG drawn by hand or by code).
- Fabricated results, numbers or citations. Every number quoted from another work links to its source.
- Private prompts, chat transcripts, credentials, internal repository names, hostnames, or unpublished baselines.
- AI co-author trailers in commit messages.
