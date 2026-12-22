# Backward search playbook

Adapt queries to the user's language and available tools. Search both X and general web; use authorized X access if present, otherwise use public indexing and user-provided material. Do not assume any specific API or paid plan exists.

| Signal | Query approach |
|---|---|
| Distinctive phrase | Search a short uncommon fragment in quotes, then remove punctuation or vary wording. |
| Project list | Combine two uncommon repository names or the pair of unusual categories; look for the same order and examples. |
| Dates | Use date-limited results or X before/until filtering if supported; open result and verify actual publication date, not crawl date. Normalize timezones. |
| Translation | Translate specific claims and search both languages; compare facts and uncommon examples rather than literal wording. |
| Quote/repost | Follow quoted/reposted status and outgoing citations; normalize multiple mirrors of a single status ID. |
| Research/launch | Search exact release tag, DOI, paper title, product name or organization plus domain. |
| Author's work | Search handle plus project, demo, portfolio, workflow, sponsorship, partner, consultation or pricing. Check public first-party pages. |

For a candidate antecedent, capture a timestamp and the strongest identifiable overlap. Look for differences as well: a common popular repository and broad category have low specificity; an uncommon example plus multiple common ordered items is stronger. An earlier post can still derive from a common third source. Explicit attribution is stronger than inferred textual similarity.

Use 2–4 focused search rounds by default, not a fixed quota. Extend when a specific promising lead could materially change the result. When snippets contradict the opened page or timestamps vary, mark the discrepancy and find the original or another capture. A failed search is not evidence of nonexistence.

## Platform-agnostic operation

- Grok Bot: if it can search X natively, search original statuses, quotes, replies and date-bounded matches, then use web sources for primary technical facts and commercial disclosures.
- Codex / Dot: use available read-only X/browser/search connectors or public web search. If X is inaccessible, use indexed text or ask for the full post if material; GitHub/documents establish technical evidence independently.
- Muse: use whatever authorized X/web tools are actually present. If it has only a pasted screenshot, start there and mark unsupported fields. If it cannot browse, provide a bounded artifact analysis and actionable search queries.

No platform should claim a capability merely because it is named here.
