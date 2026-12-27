---
title: "Hello, Data Fossa"
date: 2026-12-21
tags: [data, salesforce, ai, marketing_cloud]
excerpt: "Why this blog exists, what will be dug up here, and a quick tour of how posts look."
---

Welcome to **Data Fossa**, a small dig site for notes on data engineering, Salesforce and AI.

Every dataset has layers. Some are fresh, some are fossilised: legacy objects nobody remembers creating, a `Custom_Field_7__c` that still powers a dashboard, a pipeline that runs every night "just in case". This blog is about digging through those layers carefully.

## What to expect

- **Data engineering**: pipelines, modelling, warehouses, orchestration.
- **Salesforce**: data model design, integrations, bulk loads, Apex.
- **AI**: putting LLMs and ML to work on messy, real business data.

## How code looks here

A bit of SQL:

```sql
-- accounts with no activity in the last year
SELECT a.id, a.name, MAX(t.activity_date) AS last_touch
FROM   account a
LEFT JOIN task t ON t.account_id = a.id
GROUP BY a.id, a.name
HAVING MAX(t.activity_date) < CURRENT_DATE - INTERVAL '365 days'
    OR MAX(t.activity_date) IS NULL;
```

The same idea in Apex:

```apex
List<Account> stale = [
    SELECT Id, Name
    FROM Account
    WHERE LastActivityDate < LAST_N_DAYS:365
];
System.debug(stale.size() + ' fossils found');
```

And some Python:

```python
def classify(note: str) -> str:
    """Tag a support note with a topic."""
    return "salesforce" if "opportunity" in note.lower() else "data"
```

> Tip: every post is a Markdown file in `_posts/`. Push it to GitHub and it appears here.

---

More soon. Grab a shovel.
