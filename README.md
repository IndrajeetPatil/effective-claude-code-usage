# Effective Claude Code Usage

[![Build and Deploy Presentation](https://github.com/IndrajeetPatil/effective-claude-code-usage/actions/workflows/build-presentation-python.yaml/badge.svg)](https://github.com/IndrajeetPatil/effective-claude-code-usage/actions/workflows/build-presentation-python.yaml)

Slides with practical advice for getting reliable work out of [Claude Code](https://code.claude.com/docs/en/overview): tell it what it can't see, give it a check to run, enforce the rules that can't bend, and change a default only when it costs too much. The deck then covers steering a session, unattended runs, and advice you can stop following.

The slides can be seen here:<br>
<https://www.indrapatil.com/effective-claude-code-usage/>

[![Effective Claude Code Usage, with the Claude spark mark](media/social-media-card.png)](https://www.indrapatil.com/effective-claude-code-usage/)

## Running locally

Install [uv](https://docs.astral.sh/uv/), [Quarto](https://quarto.org/), and [just](https://github.com/casey/just) (`brew install just` on macOS), then install the dependencies and preview the slides locally:

```bash
just install
just preview
```

## Acknowledgements

The visual design is modelled on the [Claude Code documentation site](https://code.claude.com/docs/en/overview) (see [DESIGN.md](DESIGN.md)), and a few slides reuse illustrations and the Claude spark mark (`media/claude-spark.svg`) from Anthropic's documentation with attribution.

## Licence

Repository-authored material is released under the [CC0 1.0 Universal](LICENSE) licence. Third-party illustrations and brand marks remain under their original terms.

## Feedback

Feedback and suggestions are welcome in [the issue tracker](https://github.com/IndrajeetPatil/effective-claude-code-usage/issues).
