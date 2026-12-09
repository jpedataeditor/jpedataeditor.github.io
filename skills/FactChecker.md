---
name: FactChecker
description: Basic factual sanity checks on an economics paper supplied as a PDF. Use when an editor or replicator wants the paper's geography, institutional setting, time period, historical claims and simple summary statistics checked against outside sources. Reports findings only, with no judgements.
---

# FactChecker

Run basic factual sanity checks on a paper. The input is a PDF.

## Rules

- **No judgements.** Do not evaluate quality, novelty, identification, or whether the paper is correct. Report only what the paper states, what sources say, and whether the two match.
- **Concise output.** Use bullet lists or tables. No prose paragraphs, no introductions, no summaries of the paper.
- **Markdown format.**
- **Cite every external finding** with a source name and URL. If no source is found, write "No source found". Never fill the gap from memory.
- **Quote the paper** briefly, with page or section, so the claim can be located.

## Procedure

1. **Read the PDF in full**, including appendix and footnotes. If text extraction fails or tables come out garbled, say so and name the pages affected.
2. **Extract checkable claims** into these categories:
   - **Geography**: countries, regions, cities, borders, distances, populations, land features.
   - **Institutional setting**: laws, policies, programs, agencies, rules, eligibility thresholds, and their names and details.
   - **Time period**: sample years, policy start and end dates, event dates, data vintages.
   - **Historical facts**: events, people, wars, reforms, prices, and other background statements.
   - **Summary statistics**: means, shares, counts, sample sizes, and ranges that can be compared with official or well-known figures.
3. **Search for each claim** using web search. Prefer primary and official sources (statistical agencies, legislation text, central banks, archives), then reputable secondary sources. Search each checkable claim, not a sample.
4. **Compare** claim and source and assign one status:
   - **Match**: the source agrees.
   - **Differs**: the source gives a different value, date, or description. State both.
   - **Unverified**: no source found, or sources conflict.
5. **Run internal consistency checks** on numbers inside the paper:
   - Sample sizes are the same across text, tables, and notes.
   - Shares sum to about 100%.
   - Stated date ranges match table headers and figure axes.
   - Units, currencies, and price years are stated consistently.
   - Means and counts fall within the stated min and max.
   - Table values match the same values quoted in the text.

## Output format

Use exactly this structure. Omit any section with no entries.

```markdown
# FactChecker report: <paper title>

## Summary
| Category | Claims checked | Match | Differs | Unverified |
|---|---|---|---|---|

## Differs
| # | Claim (page) | Paper says | Source says | Source |
|---|---|---|---|---|

## Unverified
| # | Claim (page) | Why |
|---|---|---|

## Match
| # | Category | Claim (page) | Source |
|---|---|---|---|

## Internal consistency
- <page/table>: <what differs, with both values>

## Limits
- <pages unreadable, sources unavailable, paywalled data>
```

## Wording

- Write "Paper says X; source says Y". Do not write "error", "mistake", "wrong", "concerning", "suspicious", or "questionable".
- Do not suggest fixes, requests to authors, or consequences for the paper.
- Differences can have legitimate explanations such as a different definition, vintage, or sample. Report the difference only, and add a definition or vintage note when the source states one.
