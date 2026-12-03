# web-design-avoid

An agent skill that keeps 20 overused website design and copy patterns out of web work: arrows on every button, cream backgrounds, one italic word in the headline, three icon cards in a row, made-up stats, and so on. The agent checks its design direction against the list, audits the rendered page on desktop and mobile, and reports a score.

It is a preference checklist, not an AI-authorship detector.

## Install

```sh
npx skills add dirghayu101/web-design-avoid
```

## What is in it

- [SKILL.md](SKILL.md): how to apply the checklist, the scoring rule and the audit format.
- [references/checklist.md](references/checklist.md): the 20 rules (WD-01 to WD-20), each with a preferred alternative and the functional uses that do not count.
- [references/source-notes.md](references/source-notes.md): where the list came from.

## Scoring

Each rule scores 0 (absent), 1 (appears once) or 2 (repeated or dominant). The pattern score is `100 × points / 40`; lower is better. The target is zero unresolved matches.

## License

[MIT](LICENSE)
