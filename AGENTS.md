# AGENTS.md

A single-page [Quarto](https://quarto.org/) presentation rendered to
[RevealJS](https://revealjs.com/) slides and deployed as a static site via
GitHub Pages.

## Checks

`just render` must succeed after every change; CI builds the deck on every
pull request.

## Key conventions

- **Single-file deck.** All slides live in `index.qmd`; do not split it.
- **Design specification.** The visual design follows [DESIGN.md](DESIGN.md),
  a light look modelled on the Claude Code docs site. Respect it when creating
  or modifying slides, components, styling, colours, and typography. Keep the
  base theme `black` and the format `revealjs`; restyle through `style.css`.
  Lay out content with the classes in `style.css` rather than inline styles:
  cards (`.card-green`, `.card-blue`, `.card-amber`, `.card-purple`,
  `.card-red`, `.card-subtle`, plus `.card-compact`), `.terminal-box`,
  `.compare`, `.tiles`, `.retired`, `.symptom`, `.link-list`, `.lead`,
  `.source`, and the
  slide-level `.fill-tiles`, `.fill-compare`, and `.closing`. New widgets
  follow the naming patterns already in `style.css`.
- **No empty bands.** Every slide fills the 1280×720 frame: diagrams grow into
  free height and fill widgets stretch. Check new slides in a browser; cut or
  split rather than leaving large blank areas or shrinking text.
- **Advice over reference.** Slides give practical advice, not a tour of the
  docs. Prefer a visual (diagram, comparison, tiles, short code) over prose,
  and leave out reference material the docs already cover.
- **Docs illustrations first.** If the Claude Code docs already illustrate an
  idea, reuse that image as `media/docs-*.svg` and credit it in the slide's
  source line (`Illustration: [Claude Code docs, <page>](url)`) instead of
  drawing a new diagram.
- **Diagrams and text must not restate each other.** If a diagram already
  shows a concept, do not repeat its labels as cards or bullets below it.
  Text below a diagram is for what the diagram does not show: quantitative
  data, actionable guidance, caveats, or decision criteria. If removing the
  text loses no information, remove it.
- **Sources.** Every factual claim has a source citation at the bottom of its
  slide in a `.source` div. Keep this pattern.
- **Spelling and punctuation.** Use British spelling in prose (colour, licence,
  catalogue, artefact) and the Oxford comma in lists of three or more. Leave
  code, identifiers, file names, URLs, quotations, and proper names (such as
  `license` in YAML) as they are.
- **Monospace for Claude Code names.** On slides and in diagrams, set
  commands (`/clear`, `claude -p`), CLI flags (`--max-turns`), keys and
  shortcuts (`Esc`, `Shift+Tab`), model names and aliases (`haiku`), setting
  keys and values (`autoMode`, `dontAsk`, `medium`), hook events (`Stop`), and
  config files and paths (`CLAUDE.md`, `.claude/settings.json`) in monospace:
  backticks in Markdown, `mono=True` in `media/generate_diagrams.py`. Keep
  `.notes` plain, since they are read aloud.
- **Spoken notes.** The read-aloud control speaks the `.notes` content. Write
  complete, audience-facing narration; keep staging cues, private reminders,
  and delivery checklists outside these blocks.
- **Accessibility.** Images must have `fig-alt` text; raw HTML widgets use
  `role="img"` and `aria-label`. Never override what the accessibility
  extension enforces (such as link underlines); design around it.
- **Icons.** Icons are HTML spans backed by only the required SVG path data in
  `style.css`; no icon font or Quarto icon extension. When adding one, add only
  its mask data, preserve the source licence attribution, and keep an
  accessible label where the icon conveys meaning.
- **No code execution.** The front matter sets `execute: eval: false`; code
  blocks are display-only. Do not enable `eval: true` unless the deck genuinely
  needs computed output.
- **Python dependencies.** The deck declares `jupyter: python3`; the virtualenv
  only satisfies Quarto's engine. Depend only on `ipykernel`, `nbclient` and
  `pyyaml`. Do not add the `jupyter` metapackage: it pulls in JupyterLab and
  Notebook and only attracts irrelevant security alerts.
- **Discoverability files.** Update `meta-tags.html` when the title,
  description, or social card changes. Keep `llms-full.txt` in sync with the
  deck's content in the same change, without asking: add, rewrite, or remove
  its claims whenever a slide's claims change. Update `llms.txt` when the
  topics change. Each `.well-known/` mirror stays identical to its root file.
- **No new top-level files** without a clear reason; the structure is flat.

## Learn from mistakes

When a check fails, a reviewer raises a finding, or you notice a mistake in
your own work, fix it, then ask what led you to it. If `AGENTS.md`, a skill,
its scripts or templates, a prompt, or a doc gave missing, ambiguous, or
wrong guidance, correct that guidance in the same pull request, stating the
general rule rather than the incident. Never weaken a quality gate instead.

## Pull requests

Follow these rules without relying on any instructions outside this
repository:

- Write every commit message and PR title as a Conventional Commit,
  `type(scope): description`, lowercase and imperative, with an allowed type
  (`build`, `chore`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`,
  `revert`, `style`, `test`). Keep the PR title and body in sync with the
  net diff.

- Open every PR ready for review with `gh pr create`, never as a draft.

- Never add agent or tool attribution to commits, PRs, or comments.

- When a PR needs visual evidence (such as slide layout or styling changes),
  use the shared `pr-screenshot` skill to post verified screenshots. Verify the
  uploaded images render in the comment.

- After opening or pushing, wait for hosted CI to finish. Inspect failed jobs,
  fix the cause, run the local checks, push, and repeat. Skipped, queued, or
  failing required checks are not success.

- If an automatic AI review (Codex, for the owner) runs on the PR, wait for
  its result instead of requesting one. Fix merited findings, reply to and
  resolve addressed threads, and continue until the review approves the
  current head with no unresolved findings; if Codex chooses not to re-review
  a small follow-up push, an earlier Codex thumbs-up with no findings still
  counts. Never write `@codex` anywhere in a PR, even in backticks: it cancels
  the automatic review. Say "a Codex review request" instead.

- If Codex reports exhausted usage, take no workaround action: leave the PR
  open, do not merge, and report the review limit. CI work can still finish.
  Once usage refreshes, comment `@codex review` once; this is the only case
  that needs the comment.

- Once CI is green and the review gate is met, squash-merge with the owner's
  authenticated `gh` credentials, then verify the merged state. Recheck the
  head, threads, and checks immediately before merging, and never bypass
  branch protections.

- Update a PR branch from `main` only to resolve conflicts or pick up a change
  the PR depends on, never just to bring it up to date.

- Report local validation, hosted CI, review, and merge state separately. If
  an external blocker stops completion, leave the PR open and say so.

# CI/CD

- `.github/workflows/build-presentation.yaml` calls a reusable workflow from
  `IndrajeetPatil/workflows`. Do not inline or modify that workflow here.

- Reference `IndrajeetPatil/workflows` reusable workflows as `@main`, never a
  commit SHA. The owner maintains them and is the only person who can
  contribute to this repository, so there is no external-contributor risk, and
  `@main` keeps it on the latest version. Code scanners (CodeQL
  `actions/unpinned-tag`, zizmor `unpinned-uses`) flag this by design: do not
  report it or propose a pin; dismiss such alerts as "won't fix" with this
  reason.

- `check-link-rot.yaml` checks external links; list false positives in
  `lychee.toml`.

## Agent skills

Skills live in `.agents/skills/<name>/SKILL.md`. Load one before its task:

| Skill                         | Load before                                                                                          |
| ----------------------------- | ---------------------------------------------------------------------------------------------------- |
| `generate-diagrams`           | Adding or changing a diagram in `media/generate_diagrams.py`                                         |
| `documentation-illustrations` | Generating or drawing any new diagram or illustration in the Claude Code docs or anthropic.com style |
