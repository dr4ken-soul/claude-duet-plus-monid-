# Morning Routine Prompt

Use this as a scheduled task in Claude Duet (or paste it each morning in any AI). Fill in the parts in square brackets with your own answers from setup, or let the skill fill them in for you in Step 15.

```
Every [Monday to Thursday] at [8 AM my time], run my Duet outreach:

1. Use Monid to find [10] new companies that match my dream client: [what they do, size, where].
   Only keep companies with a reason to write this week: [your signals].
2. Skip anyone already in my CRM, anyone I've emailed before, and: [your exclusion list].
3. At each company, find one person in this order: [role 1], then [role 2], then [role 3].
   Find and verify their work email with Monid. Drop anyone whose email doesn't verify.
4. Read each company's latest LinkedIn posts and recent news and write one reason to write this week.
5. Draft a LinkedIn connection note, a pitch message for after they accept, and a plain-text email
   under 120 words with one link, opening with their news, offering [your useful idea],
   and ending with a line saying they can tell me to stop. Use my voice from my setup note.
6. Add every lead to my CRM as "Drafted".
7. Send me a short summary with the drafts numbered, today's Monid spend and this month's total.
8. Never send anything without my approval. Never spend more than [your limit] on Monid.
```

## Prompts to try by hand first

Find leads:

```
Use Monid to find 20 companies that [your dream client] and [your signal]. For each one, find the [role] and verify their work email. Show me the tool and the cost before you run anything.
```

Reason to write:

```
For each person, read their company's latest LinkedIn posts and recent news. Give me one reason to write to them this week.
```

Drafts:

```
Write a short email for each person. Open with their news, offer one useful idea for them, keep it under 120 words with one link, and add a line saying they can tell me to stop. Save them as drafts. Don't send anything.
```

Approve:

```
send all
```

or

```
send all except 2 and 5
```
