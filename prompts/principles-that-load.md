# Make your principles load themselves

Move your team’s principles off the wall and into every tool that makes something.

**Where:** Claude Code or an IDE, and a shared repository  
**Time:** Two weeks, with the team

## Answer these first

- Which principle does everyone quote and nobody follow?
- What does AI always get wrong about your kind of work?
- What would you reject even if customers liked it?

**For example:** “Be clear” changes nothing. “Say what happens to the money before you ask for a decision” changes every screen.

## Then do this

1. Ask each person for one design they’re proud of, one they regret, and a sentence on each.
2. Paste the prompt with those sentences and your current principles.
3. Look at the with-and-without pairs together. Delete every rule that made no visible difference.
4. Save the rest in the shared repository. Whoever catches AI getting it wrong adds the next rule.

## The prompt

```text
Turn our design principles into a skill that any AI tool can load before it makes something. principles.md holds what we say we believe. examples.md holds work we’re proud of and work we regret, with reasons. First, tell me where the examples contradict the principles. Then rewrite each principle as a rule someone could break, with one example of following it, one of breaking it and when to ignore it. Ten rules at most. Now test them. Pick three typical tasks. For each, make the design once without the rules and once with them, using a fresh agent each time. Put the pairs on one page with the labels hidden, so we can guess which is which. For each rule, say what it visibly changed. Recommend deleting any rule that changed nothing. Save what’s left as a skill in this repository, using only the standard fields so other tools can read it.
```

Leave out names, clients, figures and unreleased plans.

## Push it further

Give the skill to someone outside the team and ask them to break it. The arguments that follow are your next principles.

## In a locked-down work chat

Keep the ten rules on one page and paste them in before any design request. Run the with-and-without test in two chats.

## Where this comes from

Jason Cyr leads more than 200 designers at Cisco. Cyr recommends giving coding agents a team’s design principles and strategy as skills, so their work meets the team’s standards.

- [Design teams in the agentic era](https://jasoncyr.substack.com/p/design-teams-in-the-agentic-era)

---

[All the prompts](../README.md) · [See this card on my site](https://rossbreadmore.com/createmore/#work-principles-that-load)
