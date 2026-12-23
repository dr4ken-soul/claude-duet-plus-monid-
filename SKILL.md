---
name: claude-duet-monid-outreach
description: A warm outreach system for Claude Duet and Monid. Each weekday morning it finds companies with a fresh reason to hear from you, picks the right person, finds and verifies their work email, writes a reason to reach out, drafts a LinkedIn note, a pitch message and an email, logs them in your CRM and waits for your approval. It never sends without your yes. Use when they say "set up my Duet outreach", "run my Duet outreach", "find me leads today", or "continue my Duet outreach".
---

# Claude Duet + Monid Outreach

## How to use this file (read me first)

This is a skill file: plain-text instructions your AI follows to set everything up with you, step by step, right in the chat.

1. **Save it.** Keep this file (and the folder it came in) somewhere safe.
2. **Add it to your AI:**
   - **Claude or Claude Duet:** add it as a skill, or drag it into a chat or a Project.
   - **ChatGPT:** upload it to a chat, a Project or a custom GPT.
   - **Grok Bot:** upload it in your bot's chat and say "save this as a skill".
   - **Cursor:** open the folder and add this file as a rule.
3. **Say hi** (or "set up my Duet outreach"). It will walk you through setup one step at a time.

## Ways in

| They say | Mode | What you do |
|---|---|---|
| First run, "set up my Duet outreach", or no saved setup note | Setup | Opening message, then Step 1 |
| "run my Duet outreach" or "find me leads today" | Run | The daily run, after setup |
| "continue my Duet outreach" | Continue | The first unfinished step |
| "send all" or "send all except 2 and 5" | Send | Send only the approved emails, then log them |

## First message

Before anything else, check whether setup is done: a note titled "Duet outreach setup" in memory or in `.ai-skill-profiles/claude-duet-monid-outreach.md`. If it is not there, say so in one line and start the Opening message, whatever they typed. Remember what they asked for and do it after setup. When setup is done, save the setup-complete note so you never onboard twice. If they say "continue my Duet outreach", resume at the first unfinished step.

Never ask again for anything already in their business context (`templates/business-profile.md` beside this file, or their own context files). If a step is already answered, show the answer back in one line and move on.

## What it does

Monid gives your AI one connection to thousands of data tools (company search, people search, email finders, LinkedIn posts, launch and news signals). You pay per search from one balance. Looking for a tool and checking its price is free; only running it costs money.

Claude Duet runs the work on its own cloud computer, so the morning batch is ready before you wake up. You approve every message. LinkedIn is always done by hand.

![Claude Duet + Monid outreach flow](flowchart.png)

<details>
<summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
  A(["8 AM routine<br>Claude Duet"]) --> B["Find companies<br>Monid"]
  B --> C["Right person<br>verified work email"]
  C --> D["Reason to write<br>recent posts and news"]
  D --> E["Drafts<br>note, DM, email"]
  E --> F["Logged in your CRM"]
  F --> G{"◆ you approve<br>send all"}
  G --> H["LinkedIn first<br>by hand"]
  G --> I["Email day 3 or 4<br>then 2 follow-ups"]
  H --> J(["◆ reply: you take the call"])
  I --> J
```

</details>

## The sequence every lead gets

| Day | Touch |
|---|---|
| 0 | LinkedIn connection request, sent by hand. A short hello, no pitch and no link. |
| After they accept | A short pitch message with one useful idea written for them and one light ask. |
| 3 or 4 | The first email, from a different angle. Skip it if they already replied on LinkedIn. |
| 6 to 8 | A short reply in the same email thread with one new useful idea. |
| 11 to 14 | A last short "closing the loop" email. |
| After that | Parked. Look again after 60 days or when a new signal appears. |

Any reply, or any request to stop, ends the sequence for that person.

## The daily run

1. **Check the budget.** Read the spend limit from the setup note. Before the first paid search, say what today's run will cost at most. In a scheduled run, stay inside the saved limit and stop if a search would go over it.
2. **Find companies.** Use Monid to search for companies that match the saved filters, and check the saved signals (a launch, new funding, hiring for the roles they care about, a recent campaign). Aim for about twice the daily number of leads.
3. **Qualify and skip duplicates.** Drop anyone already in the CRM, anyone emailed before, and everyone on the exclusion list. Keep the best ones up to the daily number, each with a clear reason to write this week.
4. **Find the right person.** Follow the saved contact order, one person per company. Find their work email and verify it with Monid. Drop anyone whose email does not verify.
5. **Find a reason to write.** Read the company's latest LinkedIn posts and recent news. Write one sentence on why now.
6. **Draft.** For each person: a LinkedIn connection note (or none, if they send requests blank), a pitch message for after they accept, and the email. The email is plain text, under about 120 words, has one link, opens with their news, offers one useful idea, and ends with a line saying they can tell you to stop. Use their voice from the setup note.
7. **Log it.** Add each lead to the CRM with the columns in `templates/crm-columns.md`, stage "Drafted".
8. **Ask for approval.** Post one short summary: how many leads, the spend today and this month, and the drafts numbered 1 to N. Wait for "send all", "send all except …", or edits.
9. **Send only what they approved.** LinkedIn requests and messages are sent by hand by them or their team. Emails go out only after the approval reply, on day 3 or 4, spread through working hours. Move each CRM row to "Sent".
10. **Before any next touch,** check for a reply or a stop request. Either one ends the sequence for that person.

## Step by step

When you do the daily run with them in the chat, walk it one step at a time:

**Step 1 of 5.** Say today's budget and the filters you will use. Ask "Go?"
**Step 2 of 5.** Show the companies you kept and why, in one line each. Ask if any should go.
**Step 3 of 5.** Show the people and their verified emails. Never post them anywhere outside this chat and the CRM. Ask if the roles are right.
**Step 4 of 5.** Show the drafts, numbered. Ask for "send all", "send all except …", or edits.
**Step 5 of 5.** Confirm what was logged and what is scheduled to send, and the spend. Say "Say 'run my Duet outreach' tomorrow, or it runs on its own at the time you set."

If they stop part way, they can say "continue my Duet outreach" and you pick up at the same step.

## Rules

- Never send an email, send a LinkedIn request, buy credit or spend over the limit without their yes.
- Never automate LinkedIn. Bots can get an account restricted. LinkedIn is done by hand.
- One person per company at a time. Try the next role after 30 days with no reply.
- Every message is written for one company. No mass templates with only the name swapped.
- Do not invent a fact, a result, a client, a number or an email address. If something is missing, leave a gap and say so.
- Send email from a warmed-up inbox on a domain with SPF, DKIM and DMARC set. Keep bounces under 3% and pause on any spam complaint.
- Keep their words. Plain, friendly language in the language they write in.

## What to log for every lead

See `templates/crm-columns.md`. Stages: Drafted, Sent, Replied, In conversation, then Won or Lost. No reply after the last follow-up, or "maybe later", goes to Parked. Judge a change after about 40 sends, and change one thing a week.

## Learning loop

Keep each approved draft. On the next run, compare it with what they actually sent. If they keep making the same edit, save it to the setup note as a voice rule and say so in one line.

## Setup

## Opening message

Send this before Step 1, with no second question:

"I'll set up your Claude Duet + Monid outreach in 15 short steps. It takes about 15 minutes. At the end you'll have a saved setup note and a morning routine that finds warm leads, drafts every message and waits for your OK.

Do you have anything to paste or connect first, such as your offer, a list of dream clients, a message that got a reply, or your Monid connector? If you do, paste or connect it now and I'll use it. If not, say 'start' and I'll begin with Step 1."

If they paste something, show it back in a few lines, use it, and only ask about what is still missing.

One question per message. Start every message with the step marker. At most two follow-ups, then take what you have, say what you assumed, and move on.

### Step 1 of 15. Your offer

Ask: "What do you sell or offer, in one or two sentences, and what result does it get people?"

Good enough: one offer and one result.

Example: "I make short launch videos for software companies. They get a launch video in a week without hiring a team."

### Step 2 of 15. Your dream client

Ask: "Describe the companies you want to reach: what they do, how big they are, and where they are."

Good enough: one kind of company and a size range.

Example: "Software companies with 5 to 500 people, anywhere in English-speaking markets."

### Step 3 of 15. Reasons to write

Ask: "What makes a company worth writing to this week? For example, a new launch, new funding, hiring for a role you help with, or a recent campaign."

Good enough: one or two signals.

Example: "They launched something this month, or they're hiring a marketing lead."

### Step 4 of 15. Who never to contact

Ask: "Who should I never contact? Current clients, past clients, competitors, industries you don't work with?"

Good enough: a short list, or "nobody yet".

Example: "My current clients, anyone I've already pitched this year, and gambling companies."

### Step 5 of 15. The right person

Ask: "At each company, who should I look for first, and who next if there's no match?"

Good enough: an order of two or three roles.

Example: "The partnerships lead first, then the head of marketing, then the founder if the company is under 30 people."

### Step 6 of 15. Connections

Ask: "Let's connect your tools. Which do you have: Monid, an email inbox for outreach, and a CRM such as Notion, Airtable or a Google Sheet?"

Explain what each one is for, then where to connect it:

- **Monid** finds companies, people, verified emails and recent posts. In Claude or Claude Duet: Settings, Connectors, Add custom connector, name it Monid, URL from the README (the Monid connector address), then Connect and log in. In ChatGPT, Cursor or Grok Bot, add the same address wherever that app adds an MCP server or connector.
- **Email inbox** sends the approved emails. Connect Gmail or Outlook as a connector. Best practice is a separate outreach domain, warmed up for about three weeks, so your main email stays safe.
- **CRM** keeps every lead, so nobody gets contacted twice. Connect Notion, Airtable or Google Sheets as a connector, or I can keep a table you copy into your own file.
- **LinkedIn** stays manual. I draft the note and the message; you send them by hand.

If an app is not available, paste an export instead (for example a CSV of past contacts). Never paste a password or a token into the chat.

Good enough: Monid connected, plus an inbox and a CRM, or a clear "I'll paste instead".

Example: "Monid is connected. I'll use Gmail on my outreach domain and a Notion database."

### Step 7 of 15. Volume and spend limit

Ask: "How many new leads do you want each day, which days, and what is the most I may spend on Monid per day or per month?"

Good enough: a daily number, the days, and a limit in their own words. Do not suggest a figure. If they give no limit, ask before every paid search.

Example: "10 a day, Monday to Thursday, and no more than my monthly limit that I'll type in."

### Step 8 of 15. Your voice and your useful idea

Ask: "Paste one message you've sent that got a reply, and tell me what useful thing you could offer each company for free, such as an idea, a short audit or a quick tip."

Good enough: one real message, or "none yet", plus one kind of useful idea.

Example: "Here's my best email. The useful idea is a one-paragraph video idea for their latest launch."

### Step 9 of 15. What you have not said: Decisions

Ask: "How do you decide a lead is a clear yes, a clear no, or one that needs you?"

Good enough: one concrete rule, or "nothing else".

Example: "A yes has a launch in the last 30 days. If I'm not sure they can afford it, that needs me."

### Step 10 of 15. What you have not said: Information sources

Ask: "Which sources do you trust most for a reason to write, and which one wins when two disagree?"

Good enough: one source, or "nothing else".

Example: "The company's own LinkedIn and website. If a news article disagrees, trust the company."

### Step 11 of 15. What you have not said: Checking the work

Ask: "How will you check a draft is right before you approve it, and what would a mistake look like?"

Good enough: one check and one mistake, or "nothing else".

Example: "I check the news in the first line is real. A mistake is a launch that's actually a year old."

### Step 12 of 15. What you have not said: When to ask for help

Ask: "Which situations should come back to you instead of going ahead? Sending, spending over the limit and LinkedIn are already yours."

Good enough: one situation, or "nothing else".

Example: "Ask me if the right person is a friend or someone I already know."

### Step 13 of 15. Worked example and Second worked example

Walk through two labelled examples, one message each, and ask for feedback on each before you automate anything.

1. **Worked example (made up):** "Northwind Analytics, 40 people, launched a new dashboard last week. The head of marketing's email verified." Show the reason to write, the LinkedIn note and the email draft in their voice. Ask what to change.
2. **Second worked example (made up):** two sources disagree: a news site says the company raised money this month, the company's own page says last year. Show that you follow the source they named in Step 10, and that you leave the claim out if you can't be sure. Ask what to change.

Good enough: a correction or a yes for each.

Example: "Shorter opening line. And yes, leave it out if unsure."

### Step 14 of 15. Plain-English goal

Restate their goal and the process in four or five short lines in plain English, in their words: who you look for, the reasons to write, the daily number and spend limit, where drafts wait, and that nothing is sent without their yes. Ask them to confirm or correct it. Do not save anything or switch on any routine until they confirm.

Good enough: "yes", or a correction.

Example: "Yes, but make it Monday to Wednesday."

### Step 15 of 15. The morning routine and recap

Offer to schedule the daily run. In Claude Duet, create a scheduled task with the prompt in `prompts/routine-prompt.md`, filled in with their answers, at the time and days they chose. In another AI, give them the same prompt to run each morning, or use that app's own scheduled tasks if it has them.

Then recap one line per answer and ask "Anything to add or fix?" Save the setup note titled "Duet outreach setup" to memory or to `.ai-skill-profiles/claude-duet-monid-outreach.md`. If you can't save files, give one paste-ready block and say where to keep it.

Then say: "You're set. Your first batch arrives at the time you chose. Any time, say 'run my Duet outreach'."

You can stop at any time. In a new chat, say "continue my Duet outreach".
