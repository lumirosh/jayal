<img src="./return-path.svg" alt="A yes travels six hops and nothing comes back. The second time, it does." width="100%">

# Information flow is not workflow.

**Workflow needs a return path.**

I'm Jayal Yadav, founder and systems security architect at [LumiRosh](https://lumirosh.com). I work on the part where the answer comes back.

```text
$ traceroute jayal

1 servers      is it up?
2 networks     who reaches it?
3 access       who gets in?
4 authority    who says yes?
5 return path  who hears back?
```

The first four get a budget. The fifth gets assumed.

Then software learned to say *done* by itself.

> A yes that never comes back isn't trust. It's traffic.

[The long version](./information-flow-is-not-workflow.md), or just [the done sheet](./done-sheet.md): one page, filled in before the work starts.

## I caught my own code doing it

An agent sends a payment. The answer never comes back.

My receipt engine wrote **confirmed**.

Not because it had found the money. Because the code had reached the end.

Now it writes **indeterminate**. The one who paid doesn't get to say it arrived. [The fix](https://github.com/lumirosh/open-decision-receipt/pull/19) · [The paper](https://github.com/lumirosh/open-decision-receipt/blob/main/docs/decision-receipts.md) · [The engine](https://github.com/lumirosh/open-decision-receipt)

## Same question, other people's repos

*The copy and its hash came in the same hand. What did the hash prove?*<br>
[AP2 #386](https://github.com/google-agentic-commerce/AP2/issues/386) · now a proposed row in the January tests

*The approval still counts. The answer is still no.*<br>
[AuthZEN #787](https://github.com/openid/authzen/issues/787) · became candidate cases R8 and R8b

*Can't read the order? Then don't send it again.*<br>
[agent-fault-check #9](https://github.com/evhu-dev/agent-fault-check/pull/9) · merged

*The scan came back. Did the old yes come back with it?*<br>
[OWASP AI Exchange #347](https://github.com/OWASP/www-project-ai-security-and-privacy-guide/pull/347) · credited in the open PR

## Bring me one yes

One your business runs on.

Who gave it? Why? Until when?<br>
**Who hears about it when that changes?**

```text
From: Jayal Yadav, LumiRosh
Subject: Engineering trust
Return-Path:
  <jayal@lumirosh.com>
```

Most approvals leave that last line empty. This one works: [send a note through the form](https://lumirosh.com/contact) · [lumirosh.com](https://lumirosh.com)

LumiRosh does two things: **Infrastructure Architecture** and **AI Authority Review**.
