# Claude Duet + Monid Outreach

An AI sales assistant that finds warm leads for you every weekday morning, writes to each one with a real reason, and waits for your OK before anything goes out.

![Claude Duet + Monid outreach flow](flowchart.png)

## What it does

Every morning, Claude Duet uses Monid to:

1. Find companies that match your dream client and have a reason to hear from you this week (a launch, new funding, hiring).
2. Find the right person at each one and verify their work email.
3. Read their latest posts and news and write one reason to reach out.
4. Draft a LinkedIn note, a pitch message and an email in your voice.
5. Add every lead to your CRM and send you a short summary.

You approve the batch with "send all". LinkedIn goes first, sent by you by hand. The email follows on day 3 or 4, then two short follow-ups. Nothing is sent and no money is spent without your yes.

It works for any business: swap in your own dream clients, whether that's software companies, dentists, coaches or online shops.

## What you need

- **Claude with Claude Duet** (on paid Claude plans; check Anthropic's help centre for which plans and countries have it). Any AI that can use connectors works too, without the cloud routine.
- **A Monid account.** [Sign up for Monid here](https://monid.ai/?utm_source=twitter&utm_campaign=evergreen&utm_content=eeelistar&aid=CREATOR-EEELISTAR). You pay per search from one balance, with no subscription. Looking up a tool and its price is free.
- **An inbox for outreach** (Gmail or Outlook). A separate outreach domain, warmed up for about three weeks, keeps your main email safe.
- **A CRM**: a Notion database, Airtable or a Google Sheet.
- **LinkedIn**, used by hand.

## What's in the folder

| File | What it is |
|---|---|
| `SKILL.md` | The skill. It sets everything up with you in the chat, step by step, then runs the daily outreach. |
| `prompts/routine-prompt.md` | The morning routine prompt for a Claude Duet scheduled task, plus prompts to try by hand. |
| `templates/business-profile.md` | Your business details in one place, so you never repeat yourself. |
| `templates/crm-columns.md` | The columns for your CRM. |
| `flowchart.png`, `flowchart.mp4` | The workflow at a glance. |

## How to install it

Unzip the folder first. No Monid account yet? [Sign up here](https://monid.ai/?utm_source=twitter&utm_campaign=evergreen&utm_content=eeelistar&aid=CREATOR-EEELISTAR).

### Claude and Claude Duet

1. Connect Monid: Settings, Connectors, Add custom connector, name it Monid, URL `https://mcp.monid.ai/v1`, then Connect and log in.
2. Connect your email inbox and your CRM (Notion, Airtable or Google Sheets) as connectors.
3. Add `SKILL.md` as a skill, or drag it into a chat or a Project.

Then just say hi. It will walk you through setup.

### ChatGPT

Add Monid's address `https://mcp.monid.ai/v1` where ChatGPT adds connectors or MCP servers, then upload `SKILL.md` to the chat, a Project or a custom GPT.

Then just say hi. It will walk you through setup.

### Grok Bot

Add Monid as an MCP connector if your bot supports it, then upload `SKILL.md` in the chat and say "save this as a skill".

Then just say hi. It will walk you through setup.

### Cursor

Add Monid as an MCP server (`https://mcp.monid.ai/v1`), open this folder, and add `SKILL.md` as a rule.

Then just say hi. It will walk you through setup.

## Good to know

- Setup takes about 15 minutes, one question at a time. You can stop any time and say "continue my Duet outreach" in a new chat.
- Each day, say "run my Duet outreach", or let the scheduled routine run on its own.
- Set a Monid spend limit in setup. The skill shows the spend in every summary and never goes over it.
- LinkedIn is never automated. Bots can get your account restricted.
- Never paste a password or an API token into the chat.

## Licence

Free to use for your own business. Please don't resell or republish it. © 2026 ELISA COLLETE MARKETING MANAGEMENT SOC LLC
