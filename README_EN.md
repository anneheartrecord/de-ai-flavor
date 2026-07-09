# de-ai-flavor

[中文](./README.md)

![License](https://img.shields.io/badge/License-MIT-blue.svg)
![Language](https://img.shields.io/badge/Language-Markdown-lightgrey.svg)

An agent skill that removes the "AI flavor" from Chinese writing. Give it an AI-generated or AI-assisted article, and it rewrites the text toward an authentic human voice.

## Core design: two opposite tracks

"AI flavor" means opposite things in different genres, so the skill classifies the text first and then picks a rewrite direction:

| Genre | What AI flavor looks like | Rewrite direction |
|---|---|---|
| Opinion writing (tweets, essays) | Too symmetric, too abstract, no human imperfections | More colloquial, more human |
| Technical retelling (translations, tech blogs) | Translationese, Europeanized syntax, sloppy colloquial metaphors, terminology drift | More formal, more precise |

The two tracks must never be mixed: adding hesitation to a technical retelling, or adding jargon-dense lists to an opinion piece, moves the text in the wrong direction.

## Track A: opinion writing

1. Diagnose 6 problem types: transition-word glue, antithesis triads, aphorism endings, uniform abstraction level, structuralism obsession, over-dense paragraphs
2. Rewrite with 5 mandatory moves: open with a concrete scene, break symmetric structures, add human imperfections to each paragraph, end without an aphorism, delete transition words
3. Check abstract-concrete alternation

## Track B: technical retelling

1. Diagnose 8 problem types: Europeanized syntax, colloquial metaphors, dangling pronouns, terminology drift, spelled-out numbers, points buried in prose, vague judgments, intros without a value statement
2. Rewrite with 12 elements: value-first intro, framing sentence + lists, concrete subjects, natural Chinese word order, unified terminology, precise formal wording, Arabic numerals, parenthetical annotations, bolded key sentences, explicit causality, short noun-phrase headings, restrained endings
3. Final check: pronouns, numbers, headings, terminology anchors

## Output convention

- Always produce a before/after comparison first; only overwrite the original file after user confirmation
- Prefer deleting over adding; the goal is authenticity, not verbosity

## Usage

Drop this repository into your agent skills directory (e.g. `~/.claude/skills/de-ai-flavor/`) and say "remove the AI flavor" or "polish this piece" to trigger it. Replace the personal style-guide paths referenced in the skill with your own style files.

## License

MIT
