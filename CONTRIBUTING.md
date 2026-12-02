# Contributing

Thanks for helping build hands-on Physical AI courses on AMD GPUs. Read the [README](README.md) first: its design
principles decide whether a course or a change is accepted.
Participation is governed by [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md); AI use by [`AI_POLICY.md`](AI_POLICY.md).

## What a course must be

A course is accepted when an entry-level attendee can finish it in 40–60 minutes and see a result they made:

- one moment worth showing in the first 10 minutes;
- at most 10 minutes of live compute; everything heavier is pre-computed and loaded;
- every step has three fallbacks: run live, load a cached result, play a recorded video;
- it ends with an evaluation whose success comes from the environment, not from a model's own claim;
- it names its hardware route (CDNA3 notebook or RDNA local docker) and runs end to end on it.

Training-only content is accepted only as a before/after comparison the attendee runs.

## Layout

```text
courses/<NN>-<slug>/
  README.md        # follows docs/course-template.md
  *.ipynb          # numbered: <PREFIX>01_<Title>.ipynb, ...
  docker/          # Dockerfile(s) and build script; fetch upstream at build time
  helpers/         # small Python helpers imported by the notebooks
  assets/          # figures used by the README and notebooks
```

A course that lives in another repository gets a folder with only a `README.md` that links to it and states the
same dependencies and limits.

## Course README

Copy [`docs/course-template.md`](docs/course-template.md). These sections are required, because an instructor reads
them before booking hardware:

- **Dependencies**: hardware route, GPU or CPU, VRAM, image, disk and download size, network access.
- **API**: whether the course calls a hosted model. Courses that need an LLM or decision model use
  [vLLM Semantic Router · System Duo](https://app.vllm-sr.ai/) (`vllm-sr/auto` and `/v1/systemone`) unless the README
  explains why another endpoint is required. State the key setup and the rate limits that matter for a room.
- **Limits**: what does not work, on which route, and the measured numbers behind it.
- **Third-party dependencies**: source, license, and which image bakes it. Mark non-open licenses explicitly.
- **References**: every work, repository, model or number the course uses, with a link.

## Figures

Each course README opens with one figure that shows what the attendee will see. Use real outputs (simulator
renders, rollout GIFs, plots, screenshots) or authored diagrams (Mermaid, hand- or code-drawn SVG). AI-generated
images are not accepted. Keep each file under 5 MB; longer videos go to a release asset or a linked host.

## Pull requests

`main` changes through pull requests. A pull request contains:

- what attendees can now do, or what was broken and is fixed;
- the hardware route you ran it on and the result (cells executed, success rate, wall time);
- updates to the course README when dependencies or limits change;
- the AI disclosure from [`AI_POLICY.md`](AI_POLICY.md).

Before pushing, clear notebook outputs except the ones the README relies on, and check that no key, hostname or
local path is left:

```shell
git diff --check
```

Commit subjects state the resulting state. Keep unrelated changes in separate commits.

## Reporting problems

Open an issue with the course, the hardware route, the cell that failed and its output. For credentials or
security problems follow [`SECURITY.md`](SECURITY.md).
