# CCAO-F Practice Exam

Phone-first practice exam for Nilanjan Ghosh's CCAO-F prep. Questions come from Mocks 1, 2, 3 and the 25-question set. Every submitted answer and the final score are written to the Supabase project `ccao-f-exam` (ref `nzqqvwbnytdexhobbcfp`).

This is a personal study tool, not an official Anthropic exam.

## Live app

https://ronnyghosh-bot.github.io/ccao-f-exam/

## Database

- Project name: ccao-f-exam
- Project id / ref: nzqqvwbnytdexhobbcfp
- Organization: ronnyghosh@gmail.com's Org
- Region: us-east-2
- API URL: https://nzqqvwbnytdexhobbcfp.supabase.co

Tables in `public`:

- `attempts(id, user_id, mock, started_at, finished_at, correct, total, scaled)`
- `answers(attempt_id, question_id, chosen, correct, domain, answered_at)`

Row Level Security is on. The unauthenticated `anon` role cannot read or write. A signed-in exam session can insert, select, and update only its own rows. Sessions are created with anonymous sign-in when that is enabled, or by the `exam-session` Edge Function otherwise.

## How Cert queries an attempt

Use the Supabase MCP `execute_sql` tool on project `nzqqvwbnytdexhobbcfp`:

```sql
select id, mock,
       started_at at time zone 'America/Chicago' as started_ct,
       finished_at at time zone 'America/Chicago' as finished_ct,
       correct, total, scaled
from attempts
order by started_at desc
limit 20;

select question_id, chosen, correct, domain, answered_at
from answers
where attempt_id = '<uuid>'
order by answered_at;
```

## Scoring

Estimated scaled score = 100 + (correct / N) x 900, with N = 60 or 25. Pass mark 720 (42 of 60 or 18 of 25). The real exam's scaling is not published.

## Limits

- GitHub Pages plus a Supabase free-tier project. The session function may be slow on a cold start.
- Reloading the Cursor mock Pages still clears on-screen state; use this app when results should be kept.
- The question bank, including answer keys, is in questions.json because this is a personal study tool.
