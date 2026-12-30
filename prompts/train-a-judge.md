# Train a judge on your taste

Turn “I know it when I see it” into something that can challenge your team when you’re not in the room.

**Where:** Claude Code  
**Time:** A few evenings

## Answer these first

- What do you notice first in a bad design?
- What do other people praise that leaves you cold?
- Where has your taste been wrong?

**For example:** Fifty pairs of sign-up screens. You pick a winner each time and say why in a sentence. The judge learns from 35 pairs and is tested on the 15 it hasn’t seen. It needs 12 right before you can rule out luck.

## Then do this

1. Collect 100 screens of one kind, from public products or your own work. Put them in a folder.
2. Paste the prompt. Claude builds a page that shows you two at a time.
3. Choose quickly, and say why. Do ten of the pairs again the next day, to see how often you agree with yourself.
4. Read where the judge and you disagree. Decide who was right, then change the rules or your mind.

## The prompt

```text
Help me build a judge that predicts my design taste. The folder screens holds images of one kind of screen. Build a page I can open on this computer that shows 50 random pairs, lets me pick the better one and type why, and saves my choices to a file. Repeat ten of those pairs later with the sides swapped, to measure how often I agree with myself. When I’ve finished, set 15 pairs aside and don’t look at my answers to them. From the other 35, write taste.md: my rules, each with two examples and one exception. Then judge the 15 hidden pairs using only taste.md, seeing each pair both ways round. Show me your score, my own consistency and what you’d get by guessing. Show me every disagreement side by side. Don’t improve the score by looking at the hidden answers.
```

Leave out names, clients, figures and unreleased plans.

## Push it further

Ask two people on your team to choose from the same pairs. The interesting rules are the ones you don’t share.

## In a locked-down work chat

In a plain chat that accepts images, do ten pairs by hand. Ask it to write your rules and predict five more.

## Where this comes from

A team at Glif built a design judge that agreed with a panel of five designers 59% of the time. Guessing gets 50%, and a single designer managed 74%. So use it to start arguments, not to settle them.

- [Teaching our agent to judge design](https://glif.app/use-cases/taste)

---

[All the prompts](../README.md) · [See this card on my site](https://rossbreadmore.com/createmore/#work-train-a-judge)
