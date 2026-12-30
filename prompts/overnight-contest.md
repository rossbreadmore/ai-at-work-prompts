# Run an overnight story contest

Wake up to openings you’d never have written, and find out what you really like.

**Where:** Claude Code  
**Time:** An evening to set up, a morning to choose

## Answer these first

- What’s the one thing the audience should feel?
- Which opening would you write if you had five minutes?
- What’s off limits?

**For example:** A talk about a project that failed. By morning there are 60 openings: one told by the cancelled meeting room, one as a museum label, one that starts with the apology.

## Then do this

1. Write your answers and the true facts of the story in story.md. Add your own opening too.
2. Paste the prompt and watch the first round. Let Claude Code edit files in that folder without asking, or it will stop and wait for you. Then leave the computer awake and go to bed.
3. In the morning, read the final ten without the scores. Choose one with your gut.
4. Then read the scores and the ten strangest losers. Rewrite your favourite by hand.

## The prompt

```text
Run a story contest while I’m away. story.md holds the facts, the feeling I want, what’s off limits and my own opening. Work only in this folder. Run six rounds of ten openings, each under 80 words. Each round must use a way in that no earlier round used, such as an object, a mistake, a place, an ending or an unlikely narrator. Use only facts from story.md. After each round, have a separate agent that hasn’t seen the writer’s notes score them for surprise, truth to the facts and wanting to hear more. Keep the best three, and tell the next round what to avoid, not what to copy. Save every opening, score and reason in log.md. Put my own opening in the last round without telling the judge. At the end, write morning.md: ten finalists in random order with no scores. Put the scores and the ten strangest losers in a separate file. Stop after six rounds.
```

Leave out names, clients, figures and unreleased plans.

## Push it further

Tell it which one you chose and why. Run it again with the judge rewritten to disagree with you.

## In a locked-down work chat

In a plain chat, ask for three rounds of ten. Use a new chat as the judge.

## Where this comes from

It borrows from Andrej Karpathy’s autoresearch, where an agent runs experiment after experiment and keeps what scores best. That needs a number you can trust. A story has no such number, so you make the final choice.

- [How the loop works](https://productivetechtalk.com/2026/03/16/autoresearch-claude-code-self-improving-systems-guide/)

---

[All the prompts](../README.md) · [See this card on my site](https://rossbreadmore.com/createmore/#work-overnight-contest)
