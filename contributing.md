# Contributing Guidelines

Thanks for helping make this list better. A few rules to keep the bar high.

## Inclusion Criteria

A resource belongs here if it meets **all** of:

1. **It exists and works.** The link resolves and the page is what the entry says it is. Open it before you submit it.
2. **It's current.** Published or updated within the last 24 months, or clearly still maintained by its publisher. Regulatory and policy material must name its date.
3. **It's for non-engineering staff.** Material aimed at developers belongs elsewhere, unless it is a provider's own prompting reference that staff commonly use (mark it as technical).
4. **It's practical.** It teaches a skill, supplies something staff can use (a prompt, a template, a policy, a workshop plan), or helps a team design training. It is not a news item or opinion piece.
5. **It's distinguishable.** Not a thin copy of something already listed.

## How to Submit

1. Fork this repo.
2. Add your entry to the appropriate section in `README.md`, keeping alphabetical order within each section (official provider courses first in their section).
3. Use this format:
   ```markdown
   - [Resource Name](https://link) 🆓 🎓 — One sentence describing what it is and who it is for.
   ```
4. Use the existing legend (🆓 free, 💰 paid, 🎓 certificate, ⏱️ under 2 hours, ⭐ editor's pick). Only add a badge the page itself supports. Leave out price and duration if the page does not state them.
5. In your PR, add a line to `SOURCES.md` with the URL, the HTTP status you got, and what you checked on the page.

## Style

- **One sentence** per resource. Be specific and neutral. Avoid marketing language ("revolutionary", "game-changing").
- Describe only what the page itself says. Do not invent durations, prices, certificates or outcomes.
- Link to the publisher's canonical page, not a reseller, aggregator or blog summary.
- No affiliate links and no UTM or other tracking parameters.
- No duplicates across sections. If a resource fits several roles, list it once in the best fit.
- Disclose affiliation: if you or your company publishes the resource, say so in the PR and in the entry.
- ⭐ is reserved for maintainers.

## What Will Get Rejected

- Links that do not resolve, or pages that no longer match the description.
- Resources that require unlisted payment, or whose "free" status is only a short trial, unless marked 💰.
- Course listings from resellers or lead-generation sites.
- Content that is mainly a pitch for the author's services.
- Lists of resources (link those in "Related Lists" instead, and only real GitHub awesome lists).
- Generic AI news, hype pieces and tool roundups.
- Anything that asks staff to put confidential data into a tool without discussing data handling.

## Removal Policy

Entries may be removed if they:
- Stop resolving or are replaced by a different page that no longer matches.
- Are withdrawn or marked deprecated by the publisher.
- Change price or access so that the badges are wrong and nobody fixes them.
- Have not been updated for 24 months and the topic has moved on (for example, policy that has been superseded).

If you spot a stale entry, open an issue.

## Code of Conduct

Be respectful. Disagree on substance, not people. Maintainers reserve the right to close PRs and lock discussions that violate this.
