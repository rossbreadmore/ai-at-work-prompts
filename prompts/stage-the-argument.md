# Stage the argument before the meeting

Walk into the review having already heard the best case against you.

**Where:** Claude Code in the terminal, then ChatGPT  
**Time:** 30 to 60 minutes

## Answer these first

- Which decision are you least sure of?
- What would make you drop it?
- Whose “no” would hurt most, and what do they care about?

**For example:** A case study you’ve told the same way for years. Swap the critics for a reader with two minutes, a peer who has done the same work, someone who was on the project, and a person who has never heard of it.

## Then do this

1. Write your answers in decision.md, and add the design or a description of it.
2. Ask Claude Code to turn on agent teams in its settings. They’re experimental, off by default and use up your plan faster.
3. Paste the prompt. When the critics start to argue, open one of them and push back yourself.
4. Give the design, but not the verdict, to ChatGPT. Look hardest at what only one side caught.

## The prompt

```text
Create an agent team to argue about the decision in decision.md. Use four teammates: a customer who is struggling and about to give up, a compliance reviewer, the engineer who has to build it, and a rival who hopes we get it wrong. If decision.md names other critics, use those instead. First, each one writes its strongest objection alone, pointing to the exact thing it objects to. Then have them message each other and try to disprove each other’s objections. Drop any objection that doesn’t survive. Don’t average the views or fix the design. Write verdict.md: the objections still standing, what evidence would settle each one, and the one choice only I can make.
```

Leave out names, clients, figures and unreleased plans.

## Push it further

After the real meeting, tell the team what people actually said. Rewrite the critics who got it wrong.

## In a locked-down work chat

In a plain chat, give each critic its own new chat, then paste their objections into one more and have them argued out.

## I've done this one

Four invented objectors, including a head of compliance and the trader being watched, attacked the plan before anything was built. Several ideas didn’t survive. [Read the objections](https://rossbreadmore.com/lab/in-the-open/the-relay/)

## Where this comes from

Claude Code’s own guide suggests having agents try to disprove each other, because one agent tends to settle on its first theory. Using a second AI helps too: in a 2026 test, one review by the same AI and one by a different AI caught 57% of planted mistakes, against 43% for two by the same AI. It’s still a rehearsal, so test with real customers.

- [Claude Code agent teams](https://code.claude.com/docs/en/agent-teams)
- [When does a second model help?](https://arxiv.org/html/2610.01471)

---

[All the prompts](../README.md) · [See this card on my site](https://rossbreadmore.com/createmore/#work-stage-the-argument)
