# Maintainer Guidelines

These are working notes on how we've actually handled submissions and the existing list, based on our PR/commit history. They're meant to speed up judgment calls — they don't replace the automated PR template check, which already enforces: has a `## Description`, has a `## Checklist`, all checklist boxes ticked, "uses AI" box ticked, and description style matches other entries. Don't re-litigate those here.

## Accepting

Accept a new-entry PR when, beyond passing the template bot:

- The tool is genuinely **developer-focused AI tooling** — not a general-purpose assistant, a general-purpose framework, or a data-analysis tool (these are explicitly out of scope per the PR template).
- It clearly fits the **specific category** it's filed under, by that category's narrow definition, not just the broad section. E.g. "Documentation Generation" means generating docs *from source code* — a tool that edits/translates existing docs doesn't qualify even though it's AI-powered and dev-adjacent (see HumanPen, rejected for this).
- The description is a single factual sentence or two, in the same voice/format as neighboring entries (what it does, standout features, notable integrations) — no marketing language, no "Free/Open source/#1" framing.
- The project is live and maintained (see Deleting criteria below — don't accept something that would be removed as stale on day one). A linked GitHub repo with a commit in the last ~30 days is a reasonable bar; an unreachable site is disqualifying on its own.
- It isn't a duplicate of an existing entry or of another open/recent PR for the same tool.

## Rejecting

Reject (beyond bot-caught template issues) when:

- **Not actually AI** — the "uses AI" checklist box is unchecked or the tool's AI usage is incidental/marketing-only rather than core to the product.
- **Category mismatch** — the tool is real and AI-powered but doesn't do what the target category is for (see HumanPen example above). Don't force-fit; ask the contributor to pick the right category or close if none fits.
- **Out of scope per the template's explicit exclusions** — general-purpose AI agents/assistants, general-purpose AI frameworks, data analysis tools.
- **Off-topic / not a dev tool at all** — e.g. a financial news/trading tool got pulled for being irrelevant to AI dev tools despite being otherwise fine.
- **Scope changed since submission** — if you check the live product and it's pivoted away from what was described (e.g. a "sandbox" tool that's now a feedback/preview tool), close it; it no longer belongs where it was filed.
- **Duplicate** — same tool already listed, or a cleaner/earlier PR already covers the same change. Close the redundant one with a pointer to the surviving PR/entry.

## Deleting (existing entries)

Prune existing entries on a recurring basis for:

- **Dead or unreachable links** — 404s, parked domains, connection timeouts, 5xx errors. Verify by hitting the URL; if it's down, remove the entry rather than letting it rot.
- **Stale/abandoned projects** — GitHub-hosted tools with no commits in the last ~30 days are candidates for removal (we've cut dozens in one pass using this exact threshold). Note actual staleness (days since last commit) in the removal commit for traceability.
- **No longer fits** — the product pivoted and is no longer an AI dev tool, or no longer fits the section it's filed under (e.g. "Marblism is no longer a devtool").
- **Duplicates** — the same tool listed twice, or listed under a category where it's already covered elsewhere (e.g. Replit's chat feature removed because Replit is already listed under AI-Native IDEs).
- **Broken or inappropriate inline content** — a dead source link inside an otherwise-fine entry, or content that shouldn't have been there (financial trading tool, irrelevant links) — fix/remove just that part rather than the whole entry when the tool itself is still valid.
- Batch these as periodic cleanup commits (link-check pass, staleness pass) rather than one-off — that's the pattern in the history (e.g. "Remove 26 stale repos...", "Remove 14 dead/unreachable website links...").

## Updating (existing entries)

Accept/perform update PRs for:

- **URL corrections** — tool moved domains, old link 404s, etc.
- **Name changes** — tool rebranded (update display name and link together).
- **Description refreshes** — model/provider support changed, features added/removed, so the existing description is stale or inaccurate.
- **Style/formatting conformance** — tightening a description to match the voice of other entries, removing promotional language, fixing typos.

These are low-risk, high-acceptance-rate changes (our actual merge history is almost entirely this category) — default to merging them as long as the claim is verifiable (the new URL/description matches the tool's real current state) and still fits the category it's already filed under.
