# Translating FatQat documentation

Use this shared workflow for both languages, including case studies. Translate
directly from the canonical English for each requested locale.

| Language | Database | Translation field | CLI option |
| --- | --- | --- | --- |
| Simplified Chinese | [translations-zh](../translations-zh/STYLE.md) | `zh` | `--locale zh` |
| Korean | [translations-ko](../translations-ko/STYLE.md) | `ko` | `--locale ko` |

Read the selected directory's `STYLE.md` and `glossary.yml` for local usage.
Use the database path configured by the target branch's tooling if it differs
from the table.

## Editorial standard

Write as a developer with a physics and quantum computing background explaining
the work to peers. Keep the English paragraph boundaries, order of reasoning
and level of detail. Within a segment, reorder clauses or split long sentences
to fit the language. Preserve the physical meaning, assumptions, qualifications,
error cases, units, numerical claims, API behavior and examples.

Keep headings concise and faithful to the subject. Retain established editorial
choices when the subject is unchanged. Avoid literal English syntax, formulaic
introductions and transitions, inflated claims, unnecessary passive voice and
conversational asides. Do not add questions, analogies, instructions or
explanations absent from the English. If the source needs a structural or
technical correction, flag it for an upstream edit and subsequent extraction.
Never hide content in HTML comments.

For examples of tone, see the [Chinese](https://github.com/spaceqat/fatqat-doc-translator/blob/a91f39a8c0d2071587df1790d6392f365fb15289/translations-zh/tutorial-sources/circuits-and-entanglement/zoned-atom-processor.yml)
and [Korean](https://github.com/spaceqat/fatqat-doc-translator/blob/a91f39a8c0d2071587df1790d6392f365fb15289/translations-ko/tutorial-sources/circuits-and-entanglement/zoned-atom-processor.yml)
zoned neutral-atom case study. Adapt the phrasing to each topic.

## Translation workflow

1. For routine extraction updates, translate every `pending` entry in the
   selected database. Use its `en` field and reuse matching wording from
   earlier entries, including retired versions, where the meaning still fits.
   Leave non-pending entries unchanged during extraction updates. Never
   change IDs, English text, order or retirement.
2. Translate authored prose, navigation, headings, captions, image descriptions
   and prose metadata. Keep each translation on one line. Mark newly translated
   entries `machine`. Only human reviewers may assign `reviewed` status.
3. Preserve executable code, code comments, generated API docstrings, figure
   labels, identifiers, product and algorithm names, and mathematical expressions.
   Keep Markdown structure, code spans, emphasis, icons, attributes, HTML,
   anchors and cross-references intact. Translate only the label in
   `[text](destination)`. Keep every table row in one entry with the same pipes
   and cell order.

## Review and validation

Review each changed translation in three passes.

1. Compare the meaning with the English and relevant implementation.
2. Check terminology against the locale glossary and verify protected syntax.
3. Read the rendered passage in context for natural wording, tone and flow.

Run `python tools/translate.py --locale <locale> check --require-complete`
and `python tools/translate.py --locale <locale> extract --dry-run` for each
requested locale. Fix errors and inspect advisory warnings before finishing.
