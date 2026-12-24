# Agent Pricing Check

A one-page decision record for pricing AI agents: pick a meter, answer five entitlement questions, test the numbers, and copy the result into your pricing review.

**[Live demo →](https://ianklassen.github.io/agent-pricing-check/)**

---

## The problem

When an AI agent acts, who pays: the user, the customer, or the outcome? AI agents are starting to use products on their own, and the seat assumed a person sat behind it. On December 2, 2026, Salesforce published how outside agents will be charged on its platform: a person's own agent rides on their seat with a pooled allowance, and an unattended agent is metered per action, on a meter separate from API limits. The same customer now has three meters.

Every product with an API will need its own answer in 2027. The hard part is not the price. It is the definition: what counts as an agent, what counts as one unit, and what happens when the allowance runs out. Teams that skip those questions find out the answers from their first billing dispute.

The good news is that this is an old problem. Credits, free tiers and subscriptions are all entitlement design with different decrement rules. Entitlement defines what a customer can consume; metering defines how consumption is measured. Pricing connects the two.

## What it does

| Step | What happens |
| --- | --- |
| 01 Pick the meter | Five quick questions, including what customers see as value, suggest seat, action, outcome or mixed metering, with the reason and what to watch for |
| 02 Answer five questions | One sentence each: what counts as an agent, the unit, what is included, the limit and who controls it, usage visibility, plus existing limits. Mark each answer decided or validated with customers |
| 03 Test the numbers | Compare the monthly bill under seat, action and mixed metering, and see what happens when agent usage doubles |
| 04 Your recommendation | A suggested pricing model, the risks your answers and numbers expose, and the decisions still open or not yet validated, copyable as Markdown or YAML |

**Load the Salesforce example first.** It fills every answer from Salesforce's published page, so you can see what a complete record looks like before writing your own.

## Important

**Answer the questions in order.** The definition and the unit shape everything after them. The page points to the first open question, not just the count.

**One sentence is the test.** If an answer needs two sentences, the decision probably is not made yet, and the page says so.

**Set the allowance above normal use.** Salesforce says its typical MCP beta user takes fewer than 200 agent actions a month, and its Enterprise allowance is 500. In the calculator, keep people inside the pool and watch the mixed meter touch only the work that scales.

## Limitations

The calculator is illustrative. Only the per-action defaults ($0.01 standard, $0.10 advanced) come from Salesforce's page; the seat price and usage numbers are examples, and none of it is a claim about any real business. Cost to serve is not modeled, so the margin side of each meter is left to you.

The meter suggestion is a rule of thumb from four answers, not a pricing study. It is a starting point for the conversation, not the end of it.

Salesforce details are as published on December 2, 2026 and read on December 23, 2026. Check the source before relying on them.

## Running it locally

Open `index.html` in a browser. There is no build step and no install. Nothing you type leaves the page.

## Stack

One HTML file. Hand-written CSS and JavaScript, no framework, no runtime dependencies. The only external request is a font.

## Source

- Salesforce, "Agents pricing and packaging update," December 2, 2026: https://www.salesforce.com/news/stories/agents-pricing-packaging-update

---

Built by [Ian Klassen](https://github.com/ianklassen). Full write-up at [ihk.ca/agent-pricing-check](https://ihk.ca/agent-pricing-check).
