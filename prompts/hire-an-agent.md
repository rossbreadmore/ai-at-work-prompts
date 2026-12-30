# Hire an agent for a whole job

Stop doing the job that comes back every week. Train something to do it, and become its boss.

**Where:** Claude Code  
**Time:** 30 minutes to start, a few weeks to trust

## Answer these first

- Which job comes back every week and teaches you nothing new?
- What three checks prove it’s finished?
- What can the agent decide alone, and what must it ask you?

**For example:** Read this week’s reports and write the update for a monthly forum. The three checks: it opens with what changed since last time, every claim points to its page, and every decision needed has an owner. The agent may cut anything. It must ask before calling something a risk.

## Then do this

1. Make a folder with your answers, one good past example and one bad one. Use made-up details for anything from work.
2. Open Claude Code in that folder and paste the prompt.
3. Mark the result like a boss. Don’t fix it yourself. Say what’s wrong, and have the brief changed.
4. Run it again on a new example. After three passes with no edits, save it as a skill and put it on a schedule.

## The prompt

```text
You’re taking over a job from me. Read everything in this folder: my answers, a good example and a bad one. First, interview me about anything that’s unclear, all in one go. Then write brief.md: why the job matters, what finished means, what you may decide alone, what you must ask me, and how to check the work. Do the whole job from that brief without checking in. If a fact, a date or an owner is missing, leave a marked gap and never fill it in. Test the result against every check and fix what fails. Show me the finished work, the calls you made without me and the parts you trust least. When I correct you, change brief.md first, then run the job again from scratch.
```

Leave out names, clients, figures and unreleased plans.

## Push it further

Have a second agent, which hasn’t seen the work being made, mark it before you do.

## In a locked-down work chat

In a plain chat, paste in your answers and examples. Keep the brief as a document and paste it in each time.

## Where this comes from

Ethan Mollick gave mostly executive MBA students, few of whom had coded, four days to build a startup with AI. Most of the prototypes had a working core feature. Mollick’s point: the scarce skill is knowing what to ask for.

- [Management as AI superpower](https://www.oneusefulthing.org/p/management-as-ai-superpower)

---

[All the prompts](../README.md) · [See this card on my site](https://rossbreadmore.com/createmore/#work-hire-an-agent)
