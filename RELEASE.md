# Lucid Sheep v0.1.0

**Share the lesson. Keep the source material private.**

Start a private circle for reviewing short idea cards. The starter kit includes a fictional exchange so you can see what crosses the boundary before inviting anyone.

## In this release

- Bundle public starter protocol 1.0, a quick start, card templates and a fictional exchange.
- Include the card linter, outbound scrubber, self-test, index builder and a workflow for new flocks.
- Keep the private scrub list out of Git when the starter kit becomes its own repository.

## Try it

Extract `Lucid-Sheep-Skill-v0.1.0.zip` and open a terminal inside `Lucid-Sheep-Skill`.
Run `python -X utf8 starter-kit/tools/selftest.py` and `python -X utf8 starter-kit/tools/lint_cards.py`. Read [the fictional exchange](starter-kit/examples) and [the quick start](starter-kit/QUICKSTART.md) before creating a private flock.

## What the checks cover

[Release checks](https://github.com/BrinShadewater/Lucid-Sheep-Skill/actions/workflows/release-checks.yml) run on Windows and Linux with Python 3.10 and 3.12. The self-test, empty-flock lint, outbound checks on examples and templates, and index regeneration run on the extracted starter kit.

The ZIP version is separate from the protocol version. The scrubber can miss sensitive details. A human still reviews every outbound card.

[Full guide](README.md) · [Changelog](CHANGELOG.md) · [MIT licence](LICENSE)
