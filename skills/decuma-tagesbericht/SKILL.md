---
name: decuma-tagesbericht
description: Build the Tagesbericht of a Mandant in Decuma on demand, for a person or another agent, through the CLI, MCP or REST API - what was done on a day and by whom, what waits for a decision now, which Fristen come, what is overdue or stuck. Read-only. Use when asked for a Tagesbericht, a daily report, a status, "what happened today or yesterday", "what is open", or "what do I have to do next".
---

# Tagesbericht

Done when the report below is delivered, every line comes from a query of this run, and nothing was changed, released, filed, sent or paid.

Read `operate-decuma` first (access, paging). A key with read access is enough; a query the key may not use is named as "not readable with this key", never guessed. Default day: yesterday in the installation's time zone (`attention.list` returns `today`); default language: German.

## Read

```sh
decuma mandant.get --output json                                            # the Mandant: name it in the title
decuma attention.list --horizon-days 30 --output json                       # what waits, Fristen, notices; `today`
decuma history.list --von 2026-01-14 --bis 2026-01-14 --per-page 500 --output json   # what was done on the day; read every page
decuma inbox.count --output json                                            # the Eingang: open, and with a Rückfrage
decuma bank_transaction.list --filter '{"state":["offen","rueckfrage"]}' --per-page 1 --output json   # `total`
```

Hosted Decuma with bots also offers the query `daily_report_get` (look for it in the tool list or the command list of the instance): use its counts per bot and its Buchungen made on Autopilot, with the way to reverse each, in place of the bots' part of `history.list`. Refused or absent: leave that part out and say so in one line.

## Write

Sections in this order; leave an empty section out, except the first. No cost, model or provider figures. No advice and no tax judgement: the text of `attention.list` is the wording.

1. **Für dich** (`items` with `needs_person`): overdue first, then by `due_on`. One line each: `text`, due day, amount, `href`. Questions and Belege as counts with the five oldest, not as a list of all.
2. **Getan** (the day's `history.list` and the bots): grouped by kind of work with counts and by whom (person, API key, bot, rule). Name each one only where it booked on Autopilot, was reversed, was refused with a warning, or changed master data, access or settings. Use `satz`, never the command name.
3. **Fristen** of the next 30 days (`kind` `frist`, `filing`, `release`): day, Meldung, state, what is missing.
4. **Hängt**: the same step still waiting that a bot or a program could take (`needs_person` false, `overdue` true), open bank lines, failed runs.
5. **Nächster Schritt**: at most three, each with its `next_command` for an agent or `href` for a person.

Close with the read time and the pages that could not be read. Nothing done and nothing waiting: say it in one sentence, no sections.

## Never

- Never act on an item while reporting; offer the step and let the person or the skill that fits it do it.
- Never send the report by mail or to a third party unless the person asks for exactly that in this conversation.
- Payroll lines appear only if the key itself may read payroll; a person's private chat never appears.
