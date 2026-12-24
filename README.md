<img src="./return-path.svg" alt="A yes travels six hops and nothing comes back. The second time, it does." width="100%">

# Information flow is not workflow.

**Workflow needs a return path.**

```text
From:         management
To:           everyone
Subject:      Approved
Return-Path:  <>
```

That last line is a real email header. Mail servers leave it empty on bounce messages, so they don't loop. It means: *if this fails, don't tell anyone.*

Good rule for a bounce. Most companies send their yes that way.

```text
$ traceroute yes

 1  founder    "yes, ship it"       Monday
 2  manager    "approved"           Monday
 3  agent      "done"               0.4 ms
 4  * * *
 5  * * *
 6  customer   "it never came"      Thursday
```

Everyone passed it on. Every light was green.

The work was in hops 4 and 5.

> A yes that never comes back isn't trust. It's traffic.

## Same yes, with a return path

```text
 1  founder    "yes, if there's no alert"     09:00
 2  alert      opens                          09:15
 3  agent      asks again. stops.             09:20
 4  founder    looks. "now, yes."             09:55
 5  agent      pays                           09:57
 6  bank       "it arrived."
 1  founder    hears it. next step opens.
```

Look at the last line. It's hop 1 again.

Hops 1 to 5 run on your machine: [open-decision-receipt](https://github.com/lumirosh/open-decision-receipt), `python scripts/missing-decision-demo.py`. Hop 6 has to come from the bank. Never from the one who paid.

## I caught my own code doing it

An agent sends a payment. The answer never comes back.

My receipt engine wrote **confirmed**.

Not because it had found the money. Because the code had reached the end.

Now it writes **indeterminate**. The one who paid doesn't get to say it arrived. [The fix](https://github.com/lumirosh/open-decision-receipt/pull/19)

## One question, other people's repos

*The approval still counts. The answer is still no.*<br>
[AuthZEN #787](https://github.com/openid/authzen/issues/787) · became candidate cases R8 and R8b

*Can't read the order? Then don't send it again.*<br>
[agent-fault-check #9](https://github.com/evhu-dev/agent-fault-check/pull/9) · merged

*The scan came back. Did the old yes come back with it?*<br>
[OWASP AI Exchange #347](https://github.com/OWASP/www-project-ai-security-and-privacy-guide/pull/347) · open

*Suspended. Active again. Nobody looked in between.*<br>
[AP2 #386](https://github.com/google-agentic-commerce/AP2/issues/386) · open

*"Nobody owns this yet" is an answer. A blank isn't.*<br>
[SAFE #13](https://github.com/OpenSecureAIAlliance/wg-safe/issues/13) · open

## Bring me one yes

One your business runs on.

Who gave it? Why? Until when?<br>
**Who hears about it when that changes?**

I started with servers, networks and access for small teams. It was always plumbing. Now the pipe says *done* by itself.

If you got stuck on the last question, that's where I work: [lumirosh.com](https://lumirosh.com)

**Engineering trust.**<br>
Jayal Yadav, LumiRosh
