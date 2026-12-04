---
status: emergent
scope: company
description: "Ticket 6: the questions every other ticket left open"
last-reviewed: 2026-11-25
tags: [project, onboarding]
related: []
---

# Ticket 6, your-answers

What the public web, the documents, the CRM, the calls and the contacts could not answer, page by page, as questions the operator answers when they want to finish the brain. Every other ticket adds its questions here as it runs, so the list is ready whenever the operator is.

**For Claude.** A ticket that cannot fill a section writes its question here, under the page, the moment it finds the gap. When the operator opens this ticket, run [[.claude/skills/brain-fill/scripts/plan.py]] `--write` first: it lists every page still empty by the ticket that owns it, and a page it lists with no question below gets its questions now. Then ask, one question at a time, with AskUserQuestion.

## How a question is written

- **One fact per question, at most 18 words.**
- **The answer already written in it**, so "yes" is a full answer: "Is the maximum discount a seller can give without approval 15%?", never "What is your discount policy?"
- **The options**: yes, the correction the strategist thinks most likely, and the operator's own. Where the work is ours to offer, a help option worded as [[.claude/skills/brain-fill/prompts/strategist.md]] says.
- **The weakest first**: the questions on pages a skill reads before it runs, then the `[HYPOTHESIS]` sections, then the rest.
- **The answer goes into its page at once**, with the operator as its source, and the question is ticked.

## When the questions are answered

`brain-fill` runs [[.claude/skills/brain-fill/scripts/step-report.py]] `--step 6 --write`, the final report: the pages in the brain by area, with their links, what the prospecting skills can now run on, and the CTA of this ticket. Then one AskUserQuestion, the counts in the preview: run the prospecting chain on the brain now, or have the gaja team run it with you, the help option of [[.claude/skills/brain-fill/prompts/strategist.md]] with the service line of the CTA below.

## The questions

One section per page, in the order above. Each line: `- [ ] {the question}`, ticked `- [x] {the question}: {the answer}` once answered.

### [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]]

- [ ] Is a professional quoted by the day, with no minimum number of days?
- [ ] Is the average day rate of €230 in the 2025 company profile what the client pays?
- [ ] Is the request, the shortlist and the interviews free, with nothing paid before the start?
- [ ] Is the placement fee about 15% to 20% of the first year's gross salary?

### [[01-foundations/01-identity/identity.md]]

- [ ] Is 40,320, the counter on the hire-talent page, the size of the community, over the FAQ's 25,000?

### [[01-foundations/01-identity/leadership-team.md]]

- [ ] Is Simone Tornabene Chief Growth Officer, with the team page still to update from CMO?

### Personas

- [ ] The resource manager of a consultancy is our reading of who buys: is it right, and what would you change?
- [ ] The head of marketing of a large company is our reading of who buys: is it right, and what would you change?
- [ ] The CTO of a scaleup is our reading of who buys: is it right, and what would you change?

### [[01-foundations/02-audience/03-archetypes/buying-committee.md]]

- [ ] Does Cosmico contract each freelancer itself, so the client signs one supply contract with Cosmico?
- [ ] Is a consultancy's subcontracting or procurement centre the one that puts Cosmico on its supplier panel?

### Competitors

- [ ] Beyond Malt, Toptal and LavoriCreativi, should we research Shakers and Outvise, the Spanish networks, by name?

<!-- CTA -->
---

## Want your brain put to work?

The brain now holds what the prospecting skills read before they run. gaja runs them with your team: the lists, the qualification, the research on each account and the first messages, on your own brain. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
