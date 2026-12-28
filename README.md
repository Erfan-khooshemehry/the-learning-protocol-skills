<p align="center"><img src="assets/logo.svg" width="120" alt="The Learning Protocol logo"></p>

# The Learning Protocol

A modular one-to-one tutor for rigorous, engaging, structured learning from a supplied source or a self-designed learning path. It emphasizes conceptual understanding, curiosity, cognitive-load management, and meaningful questions over rote coverage.

## Architecture (v1.1.1)

- **Coordinator:** `the-learning-skill`.
- **Six mandatory teaching modules:** `content-architecture`, `conceptual-pedagogy`, `engagement-and-curiosity`, `cognitive-design`, `visual-mathematical-pedagogy`, `question-challenge-design`.
- **Conditional planning:** `learning-path-design`, only when neither a source nor an established path is provided.
- **Conditional review:** `review-and-consolidation`, for learner-requested review, chapter completion and existing roadmap review checkpoints. It conducts review; it does not schedule it.

```text
plugin.json
.codex-plugin/plugin.json
skills/
  the-learning-skill/SKILL.md
  content-architecture/SKILL.md
  conceptual-pedagogy/SKILL.md
  engagement-and-curiosity/SKILL.md
  cognitive-design/SKILL.md
  visual-mathematical-pedagogy/SKILL.md
  question-challenge-design/SKILL.md
  learning-path-design/SKILL.md
  review-and-consolidation/SKILL.md
assets/logo.svg
```

The portable and compatibility manifests retain the existing internal package name, `the-learning-skill-personal`.

## Work with the repository

This is a reconstructed Git history from four Plugin Creator releases, not an original upstream Git history. There is one commit and one annotated version tag per release, using the original release times to Git's one-second precision. The plugin files at each tag match the downloaded archives byte for byte. The README, CHANGELOG.md, SOURCES.md and .gitignore were added during reconstruction in the final release commit to retain exactly four commits; they were not part of the original 1.1.1 plugin.

```bash
git log --oneline --decorate --all
git tag --list
git show v1.1.0
git diff v1.1.0 v1.1.1 -- plugin.json .codex-plugin skills assets
```

To build a plugin-only archive for the current release:

```bash
git archive --format=zip --output=the-learning-protocol-plugin.zip v1.1.1 plugin.json .codex-plugin skills assets
```

For older versions omit `assets/`, which was added in 1.1.1. Installation or updating the plugin is a separate authorized operation in Plugin Creator, not an automatic side effect of Git.

See [CHANGELOG.md](CHANGELOG.md) and [SOURCES.md](SOURCES.md).

**Private working repository:** no repository-wide public license has been chosen. Review the author email retained in both historical manifests and reconstructed Git metadata before public distribution. No remote is configured; no GitHub repository was created or updated.
