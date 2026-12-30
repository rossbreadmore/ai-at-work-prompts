# Build a crowd of difficult customers

Find where a design abandons people, before any real person is abandoned.

**Where:** Claude Code and a prototype  
**Time:** A few days

## Answer these first

- Who did you have in mind when you designed this?
- Who would find it hardest on the worst day of their year?
- What must never happen to them here?

**For example:** Thirty invented people try to report a lost card. One is on a bus with 4% battery. One has just been bereaved. One reads every word and trusts none of it.

## Then do this

1. Pick a prototype with one clear task. Use invented data and a made-up company.
2. Paste the prompt. Read the thirty people first, and cut any who feel like a stereotype.
3. Let them loose, and watch a few of the recordings all the way through.
4. Fix the worst failure, then send the same thirty through again.

## The prompt

```text
Test this prototype with a crowd of invented customers: [folder or test link]. Never use a live service. The task: [what they need to do]. Create 30 people who differ in circumstances, not just age and job: rushed, bereaved, in debt, using a screen reader, reading in a second language, suspicious, on a cracked phone. For each, write what they know, what they fear and what makes them give up. Show me the list before you start. Then have each one use the real prototype in a browser, one step at a time, seeing only what’s on screen. Limit each to what that person could do: keyboard only, large text, or 60 seconds. Record every step and screenshot. Group the people who hit the same fault, so that one bad button doesn’t look like ten findings. Report where they stopped and quote the words on the screen that caused it. Keep faults you can prove, such as a button the keyboard can’t reach, apart from guesses about feelings. Don’t give me percentages: these aren’t real people.
```

Leave out names, clients, figures and unreleased plans.

## Push it further

Take the three biggest guesses to real customers. Keep score of which ones the crowd got right.

## In a locked-down work chat

In a plain chat, paste in the words from each screen in order. Ask for six people, and where each would stop.

## I've started this one

Eight invented people have tried The Relay, old and new. One worked by keyboard alone, and one got called away for two minutes. The card asks for thirty, so there are 22 to go. [Meet the eight](https://rossbreadmore.com/lab/in-the-open/the-relay/)

## Where this comes from

Aveni, which sells testing to UK finance firms, describes testing AI agents against signs of vulnerability before launch. A 2026 study is a useful warning: 1,171 of 1,198 differently described AI personas gave exactly the same answer to one question.

- [Aveni on stress testing](https://aveni.ai/blog/ai-agent-stress-testing-financial-services/)
- [Synthetic personas study](https://uebernickel.com/papers/Uebernickel_2026_Synthetic-personas.pdf)

---

[All the prompts](../README.md) · [See this card on my site](https://rossbreadmore.com/createmore/#work-difficult-customers)
