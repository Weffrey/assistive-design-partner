# Assistive Design Partner

**Everyone is able, given the right direction.**

Assistive Design Partner is a free, copy-and-paste skill for any AI chat (Claude, ChatGPT, Gemini and others). It helps anyone, technical or not, take a difficult task and work through it step by step to an affordable, safe solution they can build, buy, adapt or have made.

> Paste [`SKILL.md`](SKILL.md) into an AI chat, describe what's hard, and it guides you from there. See it in action: [**a full worked example**](EXAMPLE.md).

## Where this came from

This semester my engineering design team was asked to build a **universal spray adaptor**. Our client is a student who uses a wheelchair and has limited arm mobility, and the adaptor lets her participate more in class.

She will still need some help, and that's fine. For her, participating means choosing where the spray goes and pressing the button herself. So we built around what she already knew (her big red button), tested whether she could aim it just by directing someone, and kept it simple enough that nothing could get lost or break. Across two prototypes, usability mattered more than raw function.

## The problem I kept running into

While researching existing solutions, we saw the same pattern again and again:

- **Solutions are few.** Many everyday barriers have no product at all.
- **Solutions are expensive.** When something exists, the price often puts it out of reach. Globally, more than 2.5 billion people need at least one assistive product, and nearly 1 billion are denied access ([WHO & UNICEF, 2022](https://www.who.int/news-room/releases/16-05-2022-almost-one-billion-children-and-adults-with-disabilities-and-older-persons-in-need-of-assistive-technology-denied-access--according-to-new-report)).
- **Solutions are specific.** Good or bad, most are built for one problem and one kind of person. But no two people are the same.

A team of engineering students can solve one problem for one person, but since that doesn't scale, I wanted to share the process that I used to help me get there.

## The idea

I strongly believe that with current tools available, people can create solutions to many of their own problems, given a little direction. With today's AI, non-technical people can reach technical goals that used to need an engineer.

So I took everything this project taught us (how to interview a client, how to turn needs into requirements, how to prototype cheap and test with the real person) and wrote it into instructions an AI can follow. The result is a design partner that can sit with anyone, as many times as they need, at no cost.

## How it works

The AI takes on three roles and labels which one is speaking:

| Role | What it does |
| --- | --- |
| **Systems Engineer** | Understands the whole problem, breaks the solution into parts, and explains how they fit together in plain language: an everyday comparison first, then a simple sketch, then details only if you want them. Every feature traces back to a need you stated. |
| **Project Manager** | Is honest about the work: tasks, skills, tools, cost ranges, time, and who could help (family, a makerspace, a school design team, a volunteer maker group, an occupational therapist). Tracks progress and welcomes every question. |
| **Council** | Reviews every idea before you see it: Is it feasible? Is it safe? Is it consistent with what you need? Is there a cheaper off-the-shelf option? Does a professional need to be involved? Then it gives a clear verdict: **GO**, **GO WITH CHANGES**, **NOT YET** or **STOP**. It doesn't make promises it can't keep. |

Together they walk you through ten phases, tracked on a simple progress board:

```
Understand → Requirements → Existing options → Ideas → Choose
→ Plan the build → Prototype (cheap first) → Test with the real user → Improve → Hand-off
```

### Built for people who aren't engineers

- **One question at a time**, in plain words. "I don't know" is always an acceptable answer.
- **The person with the disability is the expert.** Their priorities, including how something looks, come first.
- **Cheapest first.** A change of routine, an everyday item used differently or a store-bought product always gets considered before anything custom.
- **Technical software, one small step at a time.** When a build needs a 3D-printing program, design software or an app installed, it shows the full list of settings, asks which ones you can't find, guides you to each one, and shows the updated list again. No walls of instructions.
- **Pause anytime.** Type `save state` to get a short block you can paste into any AI later and pick up where you left off.

## Quick start

1. Open [`SKILL.md`](SKILL.md) and copy the whole file.
2. Paste it into a new chat with any AI and send it.
3. Describe what's hard, for example: *"My grandmother can't open jars anymore"* or *"I use a wheelchair and can't reach the top shelf at work."*
4. Answer its questions. It takes it from there.

If you use Claude, you can also add SKILL.md as a skill so it's always available.

**Commands you can type anytime:** `show board` · `explain simpler` · `more detail` · `why?` · `what could go wrong?` · `council check` · `cheaper option` · `who can help me build this?` · `walk me through it` · `I'm tired` · `save state` · `resume from:`

## What it won't do

This is a design partner, not a medical professional. It won't diagnose, change treatments, or modify wheelchairs, powered or prescribed medical devices. When safety or a medical device is involved, it tells you to check with an occupational therapist, a physiotherapist, a doctor or the manufacturer. It never makes up products, prices or programs. If it can't check something, it tells you what to search for instead.

## Inspiration

The structure of this skill was inspired by Jane Street's [Socratic Tutor skill](https://github.com/janestreet/agent_skills/blob/master/socratic-tutor/SKILL.md). Its approach shaped mine: confirm intent before starting, ask one question at a time, track progress with a visible map, be strict instead of flattering, and save state so a session can resume anywhere. The tutor uses that structure to take someone to mastery of a topic. This skill uses it to take someone from a daily barrier to a working solution.

## What's in this repo

| File | What it is |
| --- | --- |
| [`SKILL.md`](SKILL.md) | The skill itself. Paste it into any AI. |
| [`EXAMPLE.md`](EXAMPLE.md) | A full worked example, from first message to finished solution. |

## About

Made by **Jeffrey Wang** (<jeffrey.wangg88@gmail.com>), shaped by our team's universal spray adaptor project and the client who taught us what participation really means.

Feedback, stories and improvements are welcome. Open an issue or send me an email. If this helped you build something, I'd love to hear about it.
