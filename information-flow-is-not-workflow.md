# Information Flow Is Not Workflow

Jayal Yadav · December 2026

Information flow tells you what happened. Workflow begins when that news comes back and changes the next step.

## “Make it feel more premium.”

That was the whole brief.

Version one went out on Tuesday. “Close.”

Version two went out on Friday. “Not quite what I had in mind.”

Version five, three weeks later. “Can we see the first one again?”

The designer opened the first file and looked at it for a while. Then she typed the question she should have asked on day one, and deleted it, because by now it sounded rude.

*What would you have to see to stop asking?*

Nobody had lied. Every version was delivered. Every message was read. Everyone knew the status.

Nobody had said what finished would look like.

Now give the same brief to an AI agent. It won’t open the first file and stare at it. It won’t sound rude, because it won’t ask.

It will say *done*.

*(The scene is made up. The brief isn’t. You have probably sent it.)*

## A feeling can start work. It can’t end it.

The first question comes before the yes: **what will be true when this is done, and who will look?**

It sounds obvious. Read your last ten requests and count how many answer it.

| The feeling | The finish line | Who looks |
| --- | --- | --- |
| Make it premium | One typeface, no stock photos, approved next to these three examples | You, on Friday, once |
| The site should be fast | Page opens in two seconds on your own phone, on mobile data | You, holding the phone |
| Set up backups | One deleted file comes back within thirty minutes | You, watching it come back |
| Tighten the access | A person who left last month cannot log in | Someone who tries |

The left column is honest. It is what the person wants. But no one can finish it, because only a mood can say it is finished, and moods move.

The middle column costs ten minutes of slightly awkward conversation. Skipping it is how three weeks go missing.

An operator is often just the person in the room willing to have that conversation early.

## Delivered is not done

Most companies are very good at sending news forward. The approval goes out, the ticket moves, the message shows two blue ticks, the dashboard turns green.

Every one of those says the news arrived. None of them says the work did.

<img src="./return-path.svg" alt="The same yes, first without a return path, then with one." width="100%">

The first time, everybody did their part and passed it on. The founder learns the ending last, from the customer.

The second time, the answer returns to the person who said yes, and that person’s next step depends on it.

The people who built computer networks met this early. On the ARPANET, the network sent back a small packet each time it delivered a message. Applications found it of little help. Knowing that a message arrived is not knowing that anyone did what it said. Only the program at the far end can tell you that. Jerome Saltzer, David Reed and David Clark explained why in [a paper from 1984](https://web.mit.edu/Saltzer/www/publications/endtoend/endtoend.txt).

Forty years later we rebuilt the same gap in offices, and called it visibility.

> A yes that never comes back isn’t trust. It’s traffic.

## Then the worker became software

In 1992, Raul Medina-Mora, Terry Winograd, Rodrigo Flores and Fernando Flores [described work as a loop](https://perso.lisn.upsaclay.fr/mbl/ENS/CSCW/material/papers/MedinaMora-CSCW92.pdf) with four parts. One side asks, or offers. Both sides agree what will count as satisfied. The performer does the work and says it is complete. The customer says whether they are satisfied.

They were already arguing against software that treated work as forms moving between desks. The title of this essay is my short way of saying what they saw.

Their loop has a detail that is easy to miss. It takes **two voices** to close. The one who did it says *complete*. The one who asked says *satisfied*.

Give the work to an agent and the second voice goes missing. The agent acts, the agent reports, and the same system stores the report and turns the light green. One voice, heard three times, sounds like agreement.

The other thing that changes is what happens between the yes and the act.

- **09:00.** A controller approves twelve supplier payments. No open alerts.
- **09:15.** A fraud alert opens on one of the suppliers.
- **09:20.** The agent reaches that payment.

The approval is real. The signature is right. The amount matches. What the controller was relying on is gone.

A person walking the invoice down the corridor might have heard about the alert. An agent hears only what someone thought to connect.

Now the harder part. At 09:45 the alert clears. Is the 09:00 approval alive again? Most policies don’t say. If yours doesn’t, somebody’s software is about to decide it for you, quietly, and it will look like a rule.

*(This is a synthetic case. You can run it: [Open Decision Receipt](https://github.com/lumirosh/open-decision-receipt), `python scripts/missing-decision-demo.py`. At 09:45 it stops and says which decision is missing, and which role can settle this one case.)*

## Five questions for any yes

Once the finish line is agreed, five questions tell you whether you have a workflow or only news. Pick one approval that matters and ask them in order.

| Ask | If nobody can answer | A good answer sounds like |
| --- | --- | --- |
| 1. What was the yes for? | People argue later about what was agreed | “This payment, this supplier, this amount” |
| 2. Is it still true? | An old yes keeps working after its reason has gone | “We check for alerts again just before paying” |
| 3. Who did it? | “The system” did it, so no one did | “This agent, on this machine, with this key” |
| 4. Who saw it, apart from the one who did it? | The worker marks their own homework | “The bank confirms, not the payment tool” |
| 5. Did the answer change the next step? | Reports get filed and nothing moves | “No confirmation, so the next payment waits” |

I’d expect most teams to do well on the first and stumble by the fourth. That isn’t carelessness. The first question has a form. The fourth has only an assumption.

The fifth is the return path. Without it, the other four are a very good archive.

## I asked my own code first

The fourth answer made me stop.

**Who saw it, apart from the one who did it?** I build an open-source receipt engine. It exists to record why an action was allowed. An agent sends a payment, the bank never answers, and my engine wrote *confirmed*.

It hadn’t found the money. The code had simply reached its last line, and the last line said confirmed.

It now writes *indeterminate*, because the only voice it has heard belongs to the one who paid. [The fix is public](https://github.com/lumirosh/open-decision-receipt/pull/19). It was one line in the engine.

That line had been there for four months. It went in eight minutes after I’d fixed a different bug, while I was busy being careful. The tests passed that evening. They still passed this week, all 271 of them, and one had been checking all along that the word was there.

No dashboard showed it, because the dashboard was asking the same code. It showed up when the question was put to something other than my own system.

## The done sheet

One page, one piece of work ([blank copy](./done-sheet.md)). Fill it in before the work starts, with the person who will do it.

| Line | Example: nightly backup | Yours |
| --- | --- | --- |
| When it’s done, this will be true | A file deleted on Monday can be back within thirty minutes |  |
| Who looks, and how | The founder picks a file, deletes it, and watches it return |  |
| What the yes covers | This server, these folders, every night |  |
| What ends the yes | We move servers, or start storing customer payment data |  |
| Who or what does it | The backup job, with its own key that can write but not delete |  |
| Who sees the result separately | A restore test on another machine, first Monday of the month |  |
| Who hears when something changes | The founder and whoever is on call, the same day |  |
| If the answer is no, or no answer comes | Releases stop until one restore has worked |  |

The last line is the one people leave blank. It is also the only one that turns the other seven into a workflow.

If you can fill every line for the work your business depends on, you don’t need me. Use the sheet.

If you get stuck near the bottom, good. You have found the place where news stops and work should have continued. That is a real thing to fix, and it is usually smaller than people fear.

**Bring me one yes.** Who gave it, why, until when, and who hears about it when that changes. [lumirosh.com](https://lumirosh.com)

## Whose shoulders, and where this stops

The loop belongs to Medina-Mora, Winograd, Flores and Flores. The argument that only the far end can confirm belongs to Saltzer, Reed and Clark. What I add is the two joined, with one case you can run: an approval followed out and back, in questions anyone can ask and code that stops when the answer isn’t there. It matters more now that the worker can be software.

This is a working method, not a study. I have used it on my own code and I am not claiming numbers from anyone else’s.

It also isn’t for everything. Nobody needs five questions to order lunch. Use it where a wrong *done* costs money, access or someone’s trust.

And a second witness can be wrong too. The point was never a perfect record. It is that when something changes, the person who said yes finds out before the customer does.

**Sources**

- R. Medina-Mora, T. Winograd, R. Flores and F. Flores, [The Action Workflow Approach to Workflow Management Technology](https://perso.lisn.upsaclay.fr/mbl/ENS/CSCW/material/papers/MedinaMora-CSCW92.pdf), CSCW 1992
- J. H. Saltzer, D. P. Reed and D. D. Clark, [End-to-End Arguments in System Design](https://web.mit.edu/Saltzer/www/publications/endtoend/endtoend.txt), ACM Transactions on Computer Systems, 1984
- [Open Decision Receipt](https://github.com/lumirosh/open-decision-receipt), the reference code behind the payment example

*The paper [Decision Receipts](https://github.com/lumirosh/open-decision-receipt/blob/main/docs/decision-receipts.md) goes into how the record itself is built. This essay needs none of it.*

*Jayal Yadav is a systems security architect and the founder of LumiRosh, an independent practice in Vadodara, India.*
