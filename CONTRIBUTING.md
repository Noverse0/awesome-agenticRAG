# Contribution Guidelines

Thanks for helping improve this list. It covers agentic and multi-round RAG, with most of its attention on the components that judge evidence, answers, or documents inside the loop.

## What belongs here

- Papers, benchmarks, and tools about iterative or agentic retrieval, and about the verifiers, critics, judges, reward models, and stopping rules that control it.
- Negative and mixed results are welcome. A paper showing that a verifier did **not** help is as useful as one showing that it did.
- Please do not submit general RAG tooling that has nothing to do with multi-round control; [Awesome RAG](https://github.com/Danielskry/Awesome-RAG#readme) covers that.

## Entry format

```
- **Name** - [Full Paper Title](link) (Venue Year) - What it does; headline number (Table N). Caveat: ... \[[arXiv](https://arxiv.org/abs/XXXX.XXXXX)] \[[code](repo-url)]
```

- Separate the fields with a plain hyphen (` - `), as [awesome-lint](https://github.com/sindresorhus/awesome-lint) requires, and escape the opening bracket of the extra links (`\[[code](...)]`).
- Link the title to the published version: the ACL Anthology page for ACL-family venues, the OpenReview or proceedings page for ICLR, NeurIPS, ICML, and COLM, and the ACM DOI for ACM venues such as WWW, SIGIR, and KDD. Use the arXiv abstract page (`/abs/`, not the PDF) when there is no published version, and add `\[[arXiv](...)]` when the title links elsewhere.
- Use the title of the linked version.
- Use the venue where the paper was accepted, for example `Findings of ACL 2025` or `NeurIPS 2025 Workshop`. If it has none, write `arXiv YYYY`.
- Keep the description to one line. Name what is being judged (evidence, answer, or document) and whether the judge is a separate model.
- **Numbers must come from the primary paper and name their location** (table, figure, or section). Do not copy numbers from another paper's reproduction without saying so. If you could not check a number, leave it out.
- Add a short `Caveat:` when the result is easy to misread. Examples: the ablation also removes query generation, the metric is selective, or the judge sees the gold answer during training.
- Add `\[[code](...)]`, `\[[weights](...)]`, or `\[[data](...)]` only for official links you have opened.

## Ordering

Within each paper section, entries are ordered **by publication year (oldest first), then alphabetically by name** within a year. Tools and related lists are alphabetical. Put a new entry in its place in that order, not at the bottom.

## Pull requests

1. Fork the repository and create a branch.
2. Add or fix one topic per pull request.
3. In the description, name the table or section each number comes from.
4. Check that all links resolve.

By contributing, you agree that your contribution is released under [CC0 1.0](LICENSE).
