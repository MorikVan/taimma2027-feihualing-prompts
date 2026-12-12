# Feihualing Prompts (TAIMMA 2027)

Supplementary materials for *Semantic Linking under Lexical Constraints: Sequencing Tang Poetry with Large Language Models*.

| Prompt | Purpose |
| --- | --- |
| [`link_assessment.txt`](prompts/link_assessment.txt) | Semantic link assessment |
| [`tie_comparison.txt`](prompts/tie_comparison.txt) | Tie-breaking |
| [`direct_selection.txt`](prompts/direct_selection.txt) | Direct selection baseline |

## Placeholders

Filled by plain string replacement (the templates contain JSON braces).

- `{ling}`, `{sense}`: designated character and its intended sense
- `{a_*}`, `{b_*}`, `{prev_*}`: title, author, full text, and designated line of the current poem (`a`, `prev`) or the candidate (`b`)
- `{cards_block}`: imagery, allusion, theme, and emotion entries of both poem cards, empty when cards are not used
- `{candidates}`: numbered candidates, each with title, author, full text, and designated line

## Environment

See [`ENVIRONMENT.md`](ENVIRONMENT.md) and [`requirements.txt`](requirements.txt). Poem cards and commentaries are not included because they derive from copyrighted material.
